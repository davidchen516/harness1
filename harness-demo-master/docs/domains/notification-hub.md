# 业务域：通知中枢（Notification Hub）

**服务名**: `svc-notification-hub`  
**端口**: 8005  
**存储**: Redis（消息队列）+ PostgreSQL（订阅配置）

---

## 1. 领域职责

通知中枢是**所有领域事件的下游推送中心**：

- 订阅 Kafka 事件并路由到对应渠道
- 支持邮件、Slack、Webhook、站内消息等多渠道
- 用户/团队通知偏好管理
- 通知发送历史和重试机制

---

## 2. 支持的通知渠道

```rust
// svc-notification-hub/src/domain/models.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum NotificationChannel {
    Email {
        to: Vec<String>,
        template_id: String,
    },
    Slack {
        webhook_url: String,
        channel: String,
        mention_users: Vec<String>,
    },
    Webhook {
        url: String,
        headers: HashMap<String, String>,
        retry_count: u8,
    },
    InApp {
        user_ids: Vec<String>,
    },
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct NotificationSubscription {
    pub id: Uuid,
    pub subscriber_id: String,       // 用户ID 或 团队ID
    pub subscriber_type: SubscriberType,
    pub event_types: Vec<String>,    // 订阅的事件类型
    pub channels: Vec<NotificationChannel>,
    pub filter: Option<NotificationFilter>,  // 额外过滤条件
    pub enabled: bool,
}
```

---

## 3. 事件路由逻辑

```rust
// svc-notification-hub/src/services/router.rs

pub struct NotificationRouter {
    subscription_repo: SubscriptionRepository,
    channel_senders: HashMap<String, Box<dyn ChannelSender>>,
}

impl NotificationRouter {
    pub async fn route(&self, event: &DomainEvent) -> Result<(), AppError> {
        let subscriptions = self.subscription_repo
            .find_by_event_type(&event.event_type)
            .await?;

        let tasks: Vec<_> = subscriptions.iter()
            .filter(|sub| sub.enabled && self.matches_filter(sub, event))
            .flat_map(|sub| {
                sub.channels.iter().map(move |channel| {
                    let message = self.render_message(event, channel);
                    self.send_to_channel(channel, message)
                })
            })
            .collect();

        futures::future::join_all(tasks).await;
        Ok(())
    }
}
```

---

## 4. 内置通知模板

| 事件类型 | 通知内容 |
|---------|---------|
| `AssetDeprecated` | "资产 {name} 将于 {sunset_date} 弃用，请迁移至 {replacement}" |
| `RfcSubmittedForReview` | "RFC '{title}' 需要您的评审，截止日期: {due_date}" |
| `RfcApproved` | "RFC '{title}' 已通过评审，作者: {author}" |
| `ComplianceViolation` | "发现 {severity} 级合规违规: {policy_name} - {asset_name}" |
| `SunsetReminder` | "资产 {name} 将在 {days_left} 天后停止维护" |

---

## 5. API 端点

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| GET | `/api/v1/notifications/subscriptions` | 获取我的订阅 | `asset:read` |
| POST | `/api/v1/notifications/subscriptions` | 创建订阅 | `asset:read` |
| PUT | `/api/v1/notifications/subscriptions/:id` | 更新订阅 | `asset:read` |
| DELETE | `/api/v1/notifications/subscriptions/:id` | 删除订阅 | `asset:read` |
| GET | `/api/v1/notifications/history` | 通知发送历史 | `asset:read` |
| POST | `/api/v1/notifications/test` | 发送测试通知 | `asset:read` |

---

## 6. 重试策略

失败的通知使用指数退避重试：

```rust
pub async fn send_with_retry(
    &self,
    notification: &Notification,
    max_retries: u8,
) -> Result<(), AppError> {
    let mut attempt = 0;
    loop {
        match self.send(notification).await {
            Ok(_) => return Ok(()),
            Err(e) if attempt < max_retries => {
                let delay = Duration::from_secs(2_u64.pow(attempt as u32));
                tracing::warn!(
                    "Notification send failed (attempt {}), retrying in {:?}: {}", 
                    attempt + 1, delay, e
                );
                tokio::time::sleep(delay).await;
                attempt += 1;
            }
            Err(e) => {
                tracing::error!("Notification send failed after {} retries: {}", max_retries, e);
                return Err(e);
            }
        }
    }
}
```
