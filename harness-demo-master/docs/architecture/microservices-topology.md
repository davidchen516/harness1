# 微服务拓扑与服务边界

**文档版本**: v1.0  
**关联 ADR**: ADR-001, ADR-002

---

## 1. 服务边界定义

每个微服务遵循**领域驱动设计（DDD）有界上下文**原则划分。服务间通信优先通过领域事件解耦，仅在强一致性必要时使用同步调用。

### 服务清单

| 服务名 | 端口 | 数据库 | 职责 |
|-------|------|-------|------|
| `svc-api-gateway` | 8000 | Redis（会话） | 统一入口、认证代理、限流、路由 |
| `svc-identity` | 8010 | PostgreSQL | JWT 签发、OIDC 联邦、RBAC 策略 |
| `svc-asset-registry` | 8001 | PostgreSQL | 架构资产的 CRUD、版本管理、依赖图 |
| `svc-governance-review` | 8002 | PostgreSQL | RFC 提交、评审工作流、ADR 管理 |
| `svc-compliance-engine` | 8003 | PostgreSQL + ES | 策略定义、合规扫描、偏差报告 |
| `svc-lifecycle-mgmt` | 8004 | PostgreSQL | 弃用追踪、迁移计划、技术债评分 |
| `svc-notification-hub` | 8005 | Redis（队列） | 事件订阅、消息路由、多渠道推送 |

---

## 2. 服务通信矩阵

```
调用方 →               API-GW  Identity  Asset-Reg  Gov-Review  Compliance  Lifecycle  Notif-Hub
─────────────────────────────────────────────────────────────────────────────────────────────────
svc-api-gateway          -      gRPC      HTTP       HTTP        HTTP        HTTP       -
svc-asset-registry       -      gRPC      -          Event       Event       Event      Event
svc-governance-review    -      gRPC      gRPC       -           Event       Event      Event
svc-compliance-engine    -      gRPC      gRPC       gRPC        -           Event      Event
svc-lifecycle-mgmt       -      gRPC      gRPC       -           gRPC        -          Event
svc-notification-hub     -      -         -          -           -           -          -

图例: gRPC = 同步 gRPC, HTTP = REST HTTP, Event = Kafka 事件, - = 无直接调用
```

---

## 3. 每个服务的 Cargo 结构

所有服务遵循统一项目结构：

```
svc-<name>/
├── Cargo.toml
├── src/
│   ├── main.rs              # 服务启动、DI 组装
│   ├── config.rs            # 配置结构（envy + dotenv）
│   ├── routes/
│   │   ├── mod.rs           # Router 组装
│   │   └── <resource>.rs    # 按资源拆分的 Handler
│   ├── handlers/
│   │   └── <resource>.rs    # 处理逻辑（薄层，委托 domain）
│   ├── domain/
│   │   ├── mod.rs
│   │   ├── models.rs        # 领域模型（纯 Rust 结构体）
│   │   ├── commands.rs      # 写操作命令
│   │   ├── queries.rs       # 读操作查询
│   │   └── events.rs        # 领域事件定义
│   ├── repository/
│   │   ├── mod.rs
│   │   └── <resource>_repo.rs  # SQLx 数据访问层
│   ├── services/
│   │   └── <resource>_svc.rs   # 业务逻辑编排
│   ├── events/
│   │   ├── publisher.rs     # Kafka 事件发布
│   │   └── consumer.rs      # Kafka 事件消费
│   └── errors.rs            # 服务错误类型
└── tests/
    ├── integration/         # 集成测试（需要数据库）
    └── unit/                # 单元测试
```

---

## 4. API 网关路由规则

```
外部请求路径                          → 内部服务
─────────────────────────────────────────────────────
GET/POST /api/v1/assets/**           → svc-asset-registry:8001
GET/POST /api/v1/reviews/**          → svc-governance-review:8002
GET/POST /api/v1/compliance/**       → svc-compliance-engine:8003
GET/POST /api/v1/lifecycle/**        → svc-lifecycle-mgmt:8004
GET/POST /api/v1/notifications/**    → svc-notification-hub:8005
POST     /api/v1/auth/**             → svc-identity:8010
```

### 网关 Axum 代码骨架

```rust
// svc-api-gateway/src/main.rs
use axum::{Router, middleware};
use tower_http::trace::TraceLayer;

pub fn build_router(state: AppState) -> Router {
    Router::new()
        .nest("/api/v1/assets", asset_proxy_router())
        .nest("/api/v1/reviews", review_proxy_router())
        .nest("/api/v1/compliance", compliance_proxy_router())
        .nest("/api/v1/lifecycle", lifecycle_proxy_router())
        .nest("/api/v1/auth", auth_router())
        .layer(middleware::from_fn_with_state(
            state.clone(),
            auth_middleware,
        ))
        .layer(middleware::from_fn(rate_limit_middleware))
        .layer(TraceLayer::new_for_http())
        .with_state(state)
}
```

---

## 5. 健康检查与就绪探针

每个服务暴露标准端点：

```
GET /health/live   → HTTP 200 if process alive
GET /health/ready  → HTTP 200 if DB + Kafka connections healthy
GET /metrics       → Prometheus text format metrics
```

```rust
// shared/common-middleware/src/health.rs
use axum::{Json, http::StatusCode};
use serde_json::json;

pub async fn liveness() -> StatusCode {
    StatusCode::OK
}

pub async fn readiness(
    State(db): State<PgPool>,
    State(kafka): State<KafkaProducer>,
) -> Result<Json<serde_json::Value>, StatusCode> {
    db.acquire().await.map_err(|_| StatusCode::SERVICE_UNAVAILABLE)?;
    Ok(Json(json!({ "status": "ready" })))
}
```

---

## 6. 服务间 gRPC 契约（Proto 定义）

```protobuf
// shared/domain-events/proto/asset.proto
syntax = "proto3";
package eags.asset.v1;

service AssetService {
  rpc GetAsset (GetAssetRequest) returns (AssetResponse);
  rpc ListDependencies (ListDepsRequest) returns (ListDepsResponse);
}

message GetAssetRequest {
  string asset_id = 1; // UUID v7
}

message AssetResponse {
  string id = 1;
  string name = 2;
  string asset_type = 3;  // SERVICE | DATABASE | QUEUE | EXTERNAL
  string owner_team = 4;
  string lifecycle_status = 5;  // ACTIVE | DEPRECATED | RETIRED
  int64 created_at = 6;  // Unix timestamp
}
```
