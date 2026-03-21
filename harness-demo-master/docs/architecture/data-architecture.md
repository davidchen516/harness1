# 数据架构设计

**文档版本**: v1.0  
**关联 ADR**: ADR-001（CQRS + 事件溯源）

---

## 1. 数据架构总览

EAGS 采用 **CQRS（命令查询职责分离）+ 事件溯源（Event Sourcing）** 模式。每个有界上下文拥有独立的 PostgreSQL 数据库，禁止跨服务直接访问数据库。

```
Write Side (命令侧)                    Read Side (查询侧)
─────────────────────                  ─────────────────────────
Command → Domain Logic                 Query → Read Model (投影)
         ↓                                      ↑
    Event Store                        Projection Builder
    (PostgreSQL)                              ↑
         ↓                             Kafka Consumer
    Kafka Publish ─────────────────────────────┘
```

---

## 2. 事件存储表结构

每个服务都有一张 `domain_events` 表作为事件溯源的核心：

```sql
-- 通用事件存储（每个服务复制此结构）
CREATE TABLE domain_events (
    id          UUID        NOT NULL DEFAULT gen_random_uuid(),
    stream_id   UUID        NOT NULL,  -- 聚合根 ID
    stream_type TEXT        NOT NULL,  -- 聚合类型名称
    event_type  TEXT        NOT NULL,  -- 事件类名
    event_data  JSONB       NOT NULL,  -- 事件 payload
    metadata    JSONB       NOT NULL DEFAULT '{}',
    version     BIGINT      NOT NULL,  -- 聚合版本（乐观并发）
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    PRIMARY KEY (id),
    UNIQUE (stream_id, version)  -- 防止并发冲突
);

CREATE INDEX idx_domain_events_stream ON domain_events (stream_id, version);
CREATE INDEX idx_domain_events_type   ON domain_events (event_type, occurred_at);
```

---

## 3. 核心领域数据模型

### 3.1 Asset Registry 数据库

```sql
-- 架构资产主表（读模型投影）
CREATE TABLE assets (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT        NOT NULL,
    asset_type      TEXT        NOT NULL CHECK (asset_type IN (
                                    'SERVICE', 'DATABASE', 'QUEUE', 
                                    'STORAGE', 'GATEWAY', 'EXTERNAL')),
    description     TEXT,
    owner_team      TEXT        NOT NULL,
    repository_url  TEXT,
    tech_stack      JSONB       NOT NULL DEFAULT '[]',
    tags            TEXT[]      NOT NULL DEFAULT '{}',
    lifecycle_status TEXT       NOT NULL DEFAULT 'ACTIVE'
                                CHECK (lifecycle_status IN (
                                    'PROPOSED', 'ACTIVE', 
                                    'DEPRECATED', 'RETIRED')),
    metadata        JSONB       NOT NULL DEFAULT '{}',
    version         BIGINT      NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 依赖关系图
CREATE TABLE asset_dependencies (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    source_id       UUID        NOT NULL REFERENCES assets(id),
    target_id       UUID        NOT NULL REFERENCES assets(id),
    dependency_type TEXT        NOT NULL CHECK (dependency_type IN (
                                    'RUNTIME', 'BUILD', 'OPTIONAL')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (source_id, target_id, dependency_type)
);
```

### 3.2 Governance Review 数据库

```sql
-- RFC（Request for Comments）主表
CREATE TABLE rfcs (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    title           TEXT        NOT NULL,
    description     TEXT        NOT NULL,
    author_id       TEXT        NOT NULL,
    status          TEXT        NOT NULL DEFAULT 'DRAFT'
                                CHECK (status IN (
                                    'DRAFT', 'IN_REVIEW', 
                                    'APPROVED', 'REJECTED', 'WITHDRAWN')),
    affected_assets UUID[]      NOT NULL DEFAULT '{}',
    reviewers       TEXT[]      NOT NULL DEFAULT '{}',
    due_date        DATE,
    metadata        JSONB       NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 架构决策记录（ADR）
CREATE TABLE architecture_decisions (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    rfc_id          UUID        REFERENCES rfcs(id),
    title           TEXT        NOT NULL,
    context         TEXT        NOT NULL,
    decision        TEXT        NOT NULL,
    consequences    TEXT        NOT NULL,
    status          TEXT        NOT NULL DEFAULT 'PROPOSED'
                                CHECK (status IN (
                                    'PROPOSED', 'ACCEPTED', 
                                    'SUPERSEDED', 'DEPRECATED')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 3.3 Compliance Engine 数据库

```sql
-- 合规策略定义
CREATE TABLE compliance_policies (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT        NOT NULL UNIQUE,
    description     TEXT        NOT NULL,
    policy_type     TEXT        NOT NULL CHECK (policy_type IN (
                                    'SECURITY', 'PERFORMANCE',
                                    'ARCHITECTURE', 'OPERATIONS')),
    severity        TEXT        NOT NULL CHECK (severity IN (
                                    'CRITICAL', 'HIGH', 'MEDIUM', 'LOW')),
    rule_definition JSONB       NOT NULL,  -- CEL 或 Rego 规则
    enabled         BOOLEAN     NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 合规扫描结果
CREATE TABLE compliance_violations (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_id       UUID        NOT NULL REFERENCES compliance_policies(id),
    asset_id        UUID        NOT NULL,
    violation_data  JSONB       NOT NULL,
    status          TEXT        NOT NULL DEFAULT 'OPEN'
                                CHECK (status IN (
                                    'OPEN', 'ACKNOWLEDGED', 
                                    'RESOLVED', 'ACCEPTED_RISK')),
    detected_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at     TIMESTAMPTZ
);
```

---

## 4. SQLx 仓储层实现模式

```rust
// svc-asset-registry/src/repository/asset_repo.rs
use sqlx::{PgPool, query_as};
use uuid::Uuid;
use crate::domain::models::Asset;
use crate::errors::AppError;

pub struct AssetRepository {
    pool: PgPool,
}

impl AssetRepository {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    pub async fn find_by_id(&self, id: Uuid) -> Result<Option<Asset>, AppError> {
        let asset = sqlx::query_as!(
            Asset,
            r#"
            SELECT id, name, asset_type, description, owner_team,
                   repository_url, tech_stack, tags, lifecycle_status,
                   metadata, version, created_at, updated_at
            FROM assets
            WHERE id = $1
            "#,
            id
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(AppError::Database)?;

        Ok(asset)
    }

    pub async fn save_event(
        &self,
        stream_id: Uuid,
        event_type: &str,
        event_data: serde_json::Value,
        expected_version: i64,
    ) -> Result<(), AppError> {
        sqlx::query!(
            r#"
            INSERT INTO domain_events
                (stream_id, stream_type, event_type, event_data, version)
            VALUES ($1, 'Asset', $2, $3, $4)
            "#,
            stream_id,
            event_type,
            event_data,
            expected_version + 1
        )
        .execute(&self.pool)
        .await
        .map_err(|e| match e {
            sqlx::Error::Database(ref db_err)
                if db_err.constraint() == Some("domain_events_stream_id_version_key") =>
            {
                AppError::OptimisticLockConflict
            }
            _ => AppError::Database(e),
        })?;
        Ok(())
    }
}
```

---

## 5. 数据库连接配置

```rust
// shared/common-middleware/src/db.rs
use sqlx::postgres::PgPoolOptions;
use std::time::Duration;

pub async fn create_pool(database_url: &str) -> sqlx::PgPool {
    PgPoolOptions::new()
        .max_connections(20)
        .min_connections(2)
        .acquire_timeout(Duration::from_secs(5))
        .idle_timeout(Duration::from_secs(300))
        .max_lifetime(Duration::from_secs(1800))
        .connect(database_url)
        .await
        .expect("Failed to create database pool")
}
```

---

## 6. 数据库迁移策略

使用 `sqlx migrate` 管理版本化迁移脚本：

```
shared/db-migrations/
├── svc-asset-registry/
│   ├── 20240101000001_create_assets.sql
│   ├── 20240101000002_create_asset_dependencies.sql
│   └── 20240101000003_create_domain_events.sql
├── svc-governance-review/
│   ├── 20240101000001_create_rfcs.sql
│   └── 20240101000002_create_adrs.sql
└── svc-compliance-engine/
    ├── 20240101000001_create_policies.sql
    └── 20240101000002_create_violations.sql
```

迁移命令：
```bash
# 单个服务迁移
DATABASE_URL=postgres://... sqlx migrate run --source shared/db-migrations/svc-asset-registry

# CI 中验证迁移
sqlx migrate info --source shared/db-migrations/svc-asset-registry
```
