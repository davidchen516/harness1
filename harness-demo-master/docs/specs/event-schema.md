# 领域事件 Schema 规格

**版本策略**: 语义化版本，向后兼容  
**序列化格式**: JSON（Kafka 消息体）  
**Schema 注册中心**: Confluent Schema Registry

---

## Kafka Topic 命名约定

```
eags.<domain>.<entity>.<action>
示例:
  eags.assets.asset.registered
  eags.reviews.rfc.approved
  eags.compliance.violation.detected
```

---

## 通用事件信封（Envelope）

所有事件都包裹在统一信封中：

```json
{
  "envelope": {
    "event_id": "018d5f8a-0001-7000-0001-000000000001",
    "event_type": "AssetRegistered",
    "schema_version": "1.0.0",
    "source_service": "svc-asset-registry",
    "occurred_at": "2025-01-15T10:30:00.123Z",
    "correlation_id": "req-abc123",
    "causation_id": null
  },
  "payload": { /* 具体事件数据 */ }
}
```

---

## Asset Registry 事件

### AssetRegistered (v1.0.0)

```json
{
  "payload": {
    "asset_id": "018d5f8a-...",
    "name": "payment-service",
    "asset_type": "SERVICE",
    "owner_team": "payments-team",
    "registered_by": "user-alice",
    "tech_stack": [...]
  }
}
```

**消费方**: `svc-compliance-engine`（触发合规扫描）, `svc-lifecycle-mgmt`

### AssetDeprecated (v1.0.0)

```json
{
  "payload": {
    "asset_id": "018d5f8a-...",
    "reason": "替换为新服务",
    "replacement_asset_id": "018d5f8b-...",
    "sunset_date": "2025-06-30",
    "deprecated_by": "user-alice",
    "affected_consumer_count": 3
  }
}
```

**消费方**: `svc-lifecycle-mgmt`（创建弃用记录）, `svc-notification-hub`（通知受影响团队）

---

## Governance Review 事件

### RfcApproved (v1.0.0)

```json
{
  "payload": {
    "rfc_id": "018d5f9a-...",
    "title": "迁移到 gRPC 协议",
    "author_id": "user-bob",
    "reviewer_ids": ["user-alice", "user-charlie"],
    "affected_asset_ids": ["018d5f8a-..."],
    "approved_at": "2025-01-15T10:30:00Z"
  }
}
```

---

## Compliance 事件

### ComplianceScanCompleted (v1.0.0)

```json
{
  "payload": {
    "asset_id": "018d5f8a-...",
    "policies_checked": 15,
    "violation_count": 2,
    "critical_count": 0,
    "high_count": 1,
    "compliance_score": 78.5
  }
}
```

---

## 事件版本演进策略

**向后兼容变更**（无需升级版本）：
- 新增可选字段
- 扩展枚举值

**破坏性变更**（必须升级版本）：
- 删除字段
- 修改字段类型
- 修改字段语义

当发生破坏性变更时，必须：
1. 发布新版本 Topic（如 `eags.assets.asset.registered.v2`）
2. 双写新旧 Topic 至少 30 天
3. 通知所有消费方完成迁移后，停止写旧 Topic

---

## Rust 事件发布封装

```rust
// shared/domain-events/src/publisher.rs
use rdkafka::producer::{FutureProducer, FutureRecord};
use serde::Serialize;

pub struct EventPublisher {
    producer: FutureProducer,
    service_name: String,
}

impl EventPublisher {
    pub async fn publish<E: Serialize>(
        &self,
        topic: &str,
        key: &str,       // 通常为聚合根 ID（保证分区有序）
        event: E,
    ) -> Result<(), PublishError> {
        let envelope = EventEnvelope {
            event_id: Uuid::now_v7(),
            event_type: std::any::type_name::<E>().split("::").last().unwrap().to_string(),
            schema_version: "1.0.0".to_string(),
            source_service: self.service_name.clone(),
            occurred_at: Utc::now(),
            payload: serde_json::to_value(event)?,
        };

        let payload = serde_json::to_string(&envelope)?;

        self.producer
            .send(
                FutureRecord::to(topic)
                    .key(key)
                    .payload(&payload),
                std::time::Duration::from_secs(5),
            )
            .await
            .map_err(|(e, _)| PublishError::Kafka(e))?;

        Ok(())
    }
}
```
