# 业务域：治理评审（Governance Review）

**服务名**: `svc-governance-review`  
**端口**: 8002  
**数据库**: `eags_governance`

---

## 1. 领域职责

治理评审域管理**架构变更的决策流程**：

- RFC（Request for Comments）的创建和生命周期管理
- 多评审人工作流（状态机驱动）
- 架构决策记录（ADR）的创建和归档
- 评审意见收集和投票机制

---

## 2. RFC 工作流状态机

```
DRAFT ──提交──→ IN_REVIEW ──全票通过──→ APPROVED ──→ [实施]
  ↑               │                          │
  │          有人拒绝                   WITHDRAWN（撤回）
  │               ↓
  └──修改──── REJECTED
```

### 状态转换规则

| 从状态 | 到状态 | 条件 | 触发者 |
|-------|-------|------|-------|
| `DRAFT` | `IN_REVIEW` | 至少指定 1 名评审人 | RFC 作者 |
| `IN_REVIEW` | `APPROVED` | 所有评审人投票通过 | 系统（自动） |
| `IN_REVIEW` | `REJECTED` | 任意评审人拒绝 | 评审人 |
| `IN_REVIEW` | `DRAFT` | 作者请求修改 | RFC 作者 |
| `DRAFT/IN_REVIEW` | `WITHDRAWN` | 作者主动撤回 | RFC 作者 |

---

## 3. 领域模型

```rust
// svc-governance-review/src/domain/models.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Rfc {
    pub id: Uuid,
    pub title: String,
    pub description: String,       // Markdown 格式
    pub author_id: String,
    pub status: RfcStatus,
    pub affected_assets: Vec<Uuid>,
    pub reviewers: Vec<Reviewer>,
    pub due_date: Option<NaiveDate>,
    pub metadata: serde_json::Value,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Reviewer {
    pub user_id: String,
    pub vote: Option<ReviewVote>,
    pub comment: Option<String>,
    pub voted_at: Option<DateTime<Utc>>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ReviewVote {
    Approve,
    Reject,
    RequestChanges,
    Abstain,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ArchitectureDecision {
    pub id: Uuid,
    pub rfc_id: Option<Uuid>,
    pub title: String,
    pub context: String,           // 为什么需要做决策
    pub decision: String,          // 做了什么决策
    pub consequences: String,      // 决策的影响
    pub alternatives: Vec<String>, // 考虑过的其他方案
    pub status: AdrStatus,
    pub created_at: DateTime<Utc>,
}
```

---

## 4. API 端点

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| POST | `/api/v1/reviews/rfcs` | 创建 RFC | `rfc:submit` |
| GET | `/api/v1/reviews/rfcs` | 列举 RFC（过滤+分页） | `asset:read` |
| GET | `/api/v1/reviews/rfcs/:id` | 获取 RFC 详情 | `asset:read` |
| POST | `/api/v1/reviews/rfcs/:id/submit` | 提交评审 | `rfc:submit` |
| POST | `/api/v1/reviews/rfcs/:id/vote` | 投票 | `rfc:review` |
| POST | `/api/v1/reviews/rfcs/:id/withdraw` | 撤回 RFC | `rfc:submit` |
| POST | `/api/v1/reviews/adrs` | 创建 ADR | `rfc:review` |
| GET | `/api/v1/reviews/adrs` | 列举 ADR | `asset:read` |
| GET | `/api/v1/reviews/adrs/:id` | 获取 ADR 详情 | `asset:read` |

---

## 5. 核心业务逻辑

```rust
// svc-governance-review/src/services/rfc_service.rs

pub struct RfcService {
    repo: RfcRepository,
    event_publisher: EventPublisher,
    notification_client: NotificationClient,
}

impl RfcService {
    pub async fn submit_for_review(
        &self,
        rfc_id: Uuid,
        actor: &str,
    ) -> Result<Rfc, AppError> {
        let mut rfc = self.repo.find_by_id(rfc_id).await?
            .ok_or(AppError::NotFound(rfc_id.to_string()))?;

        // 状态机验证
        if rfc.status != RfcStatus::Draft {
            return Err(AppError::InvalidTransition {
                from: rfc.status.clone(),
                to: RfcStatus::InReview,
            });
        }

        if rfc.reviewers.is_empty() {
            return Err(AppError::Validation(
                "At least one reviewer required".to_string()
            ));
        }

        rfc.status = RfcStatus::InReview;

        // 持久化 + 发布事件
        self.repo.save(&rfc).await?;
        self.event_publisher.publish(RfcEvent::SubmittedForReview {
            rfc_id,
            author_id: actor.to_string(),
            reviewer_ids: rfc.reviewers.iter()
                .map(|r| r.user_id.clone())
                .collect(),
        }).await?;

        // 通知评审人
        self.notification_client.notify_reviewers(&rfc).await?;

        Ok(rfc)
    }

    pub async fn cast_vote(
        &self,
        rfc_id: Uuid,
        voter_id: &str,
        vote: ReviewVote,
        comment: Option<String>,
    ) -> Result<Rfc, AppError> {
        let mut rfc = self.repo.find_by_id(rfc_id).await?
            .ok_or(AppError::NotFound(rfc_id.to_string()))?;

        // 验证投票者是评审人
        let reviewer = rfc.reviewers.iter_mut()
            .find(|r| r.user_id == voter_id)
            .ok_or(AppError::Forbidden("Not a reviewer".to_string()))?;

        reviewer.vote = Some(vote.clone());
        reviewer.comment = comment;
        reviewer.voted_at = Some(Utc::now());

        // 检查是否触发状态转换
        let new_status = self.evaluate_votes(&rfc);
        rfc.status = new_status;

        self.repo.save(&rfc).await?;
        self.event_publisher.publish(RfcEvent::VoteCast {
            rfc_id,
            voter_id: voter_id.to_string(),
            vote,
            new_status: rfc.status.clone(),
        }).await?;

        Ok(rfc)
    }

    fn evaluate_votes(&self, rfc: &Rfc) -> RfcStatus {
        let total = rfc.reviewers.len();
        let voted = rfc.reviewers.iter().filter(|r| r.vote.is_some()).count();
        let rejected = rfc.reviewers.iter()
            .filter(|r| matches!(r.vote, Some(ReviewVote::Reject)))
            .count();
        let approved = rfc.reviewers.iter()
            .filter(|r| matches!(r.vote, Some(ReviewVote::Approve)))
            .count();

        if rejected > 0 {
            RfcStatus::Rejected
        } else if voted == total && approved == total {
            RfcStatus::Approved
        } else {
            RfcStatus::InReview
        }
    }
}
```

---

## 6. 发布的 Kafka 事件

| Topic | 事件类型 | 消费方 |
|-------|---------|--------|
| `eags.rfcs.submitted` | `RfcSubmittedForReview` | notification-hub |
| `eags.rfcs.approved` | `RfcApproved` | lifecycle-mgmt, notification-hub |
| `eags.rfcs.rejected` | `RfcRejected` | notification-hub |
| `eags.adrs.created` | `AdrCreated` | asset-registry |
