# 业务域：生命周期管理（Lifecycle Management）

**服务名**: `svc-lifecycle-mgmt`  
**端口**: 8004  
**数据库**: `eags_lifecycle`

---

## 1. 领域职责

生命周期管理域追踪**架构资产从诞生到退役的完整生命周期**：

- 弃用通知与时间线管理
- 迁移计划的创建和追踪
- 技术债评分和看板
- 弃用截止日期自动提醒

---

## 2. 领域模型

```rust
// svc-lifecycle-mgmt/src/domain/models.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DeprecationRecord {
    pub id: Uuid,
    pub asset_id: Uuid,
    pub reason: String,
    pub replacement_asset_id: Option<Uuid>,
    pub sunset_date: NaiveDate,        // 资产停止维护日期
    pub hard_removal_date: NaiveDate,  // 资产彻底删除日期
    pub migration_plan_id: Option<Uuid>,
    pub affected_consumers: Vec<Uuid>, // 依赖此资产的其他资产
    pub status: DeprecationStatus,
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum DeprecationStatus {
    Announced,        // 已公告
    InProgress,       // 迁移进行中
    Completed,        // 所有消费者已迁移
    HardRemoved,      // 已从系统彻底移除
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct MigrationPlan {
    pub id: Uuid,
    pub deprecation_id: Uuid,
    pub title: String,
    pub description: String,
    pub target_asset_id: Uuid,
    pub milestones: Vec<MigrationMilestone>,
    pub owner_team: String,
    pub start_date: NaiveDate,
    pub target_completion_date: NaiveDate,
    pub status: MigrationStatus,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TechDebtItem {
    pub id: Uuid,
    pub asset_id: Uuid,
    pub title: String,
    pub description: String,
    pub debt_type: TechDebtType,
    pub effort_estimate: EffortLevel,  // S/M/L/XL
    pub business_impact: ImpactLevel,
    pub priority_score: f32,           // 计算值 = impact * urgency / effort
    pub status: DebtStatus,
    pub created_at: DateTime<Utc>,
}
```

---

## 3. 技术债优先级算法

```rust
// svc-lifecycle-mgmt/src/services/debt_scoring.rs

pub fn calculate_priority_score(item: &TechDebtItem) -> f32 {
    let impact = match item.business_impact {
        ImpactLevel::Critical => 10.0,
        ImpactLevel::High => 7.0,
        ImpactLevel::Medium => 4.0,
        ImpactLevel::Low => 1.0,
    };

    let urgency = days_until_sunset(item).map(|d| {
        if d < 30 { 10.0 }
        else if d < 90 { 7.0 }
        else if d < 180 { 4.0 }
        else { 1.0 }
    }).unwrap_or(1.0);

    let effort = match item.effort_estimate {
        EffortLevel::Small => 1.0,
        EffortLevel::Medium => 2.0,
        EffortLevel::Large => 4.0,
        EffortLevel::ExtraLarge => 8.0,
    };

    (impact * urgency) / effort
}
```

---

## 4. API 端点

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| GET | `/api/v1/lifecycle/deprecations` | 列举弃用记录 | `asset:read` |
| GET | `/api/v1/lifecycle/deprecations/:id` | 弃用详情 | `asset:read` |
| POST | `/api/v1/lifecycle/migrations` | 创建迁移计划 | `asset:write` |
| PUT | `/api/v1/lifecycle/migrations/:id/milestone` | 更新迁移里程碑 | `asset:write` |
| GET | `/api/v1/lifecycle/tech-debt` | 技术债看板 | `asset:read` |
| POST | `/api/v1/lifecycle/tech-debt` | 登记技术债 | `asset:write` |
| GET | `/api/v1/lifecycle/dashboard` | 生命周期仪表盘 | `asset:read` |

---

## 5. 定时任务

```rust
// svc-lifecycle-mgmt/src/jobs/reminder_job.rs
use tokio_cron_scheduler::{JobScheduler, Job};

pub async fn start_scheduled_jobs(svc: LifecycleService) {
    let scheduler = JobScheduler::new().await.unwrap();

    // 每天早上 9:00 检查即将到期的弃用
    scheduler.add(
        Job::new_async("0 0 9 * * *", move |_uuid, _lock| {
            let svc = svc.clone();
            Box::pin(async move {
                if let Err(e) = svc.send_sunset_reminders().await {
                    tracing::error!("Failed to send sunset reminders: {}", e);
                }
            })
        }).unwrap()
    ).await.unwrap();

    // 每周一更新技术债优先级评分
    scheduler.add(
        Job::new_async("0 0 8 * * MON", move |_uuid, _lock| {
            let svc = svc.clone();
            Box::pin(async move {
                if let Err(e) = svc.recalculate_debt_scores().await {
                    tracing::error!("Failed to recalculate debt scores: {}", e);
                }
            })
        }).unwrap()
    ).await.unwrap();

    scheduler.start().await.unwrap();
}
```

---

## 6. 消费/发布的 Kafka 事件

**消费**：

| Topic | 触发动作 |
|-------|---------|
| `eags.assets.deprecated` | 创建弃用记录，通知消费方 |
| `eags.rfcs.approved` | 更新相关迁移计划状态 |

**发布**：

| Topic | 事件类型 |
|-------|---------|
| `eags.lifecycle.sunset-reminder` | `SunsetReminderTriggered` |
| `eags.lifecycle.migration-completed` | `MigrationCompleted` |
