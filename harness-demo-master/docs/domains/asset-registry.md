# 业务域：架构资产注册（Asset Registry）

**服务名**: `svc-asset-registry`  
**端口**: 8001  
**数据库**: `eags_asset_registry`  
**领域专家**: 平台架构团队

---

## 1. 领域职责

Asset Registry 是整个 EAGS 系统的**基础数据来源**（Source of Truth），负责：

- 注册和管理所有架构资产（服务、数据库、消息队列、外部依赖等）
- 维护资产的版本历史和变更记录
- 管理资产间的依赖关系图
- 提供资产查询和搜索能力

---

## 2. 领域模型

### 2.1 聚合根：Asset

```rust
// svc-asset-registry/src/domain/models.rs
use serde::{Deserialize, Serialize};
use uuid::Uuid;
use chrono::{DateTime, Utc};

#[derive(Debug, Clone, Serialize, Deserialize, sqlx::FromRow)]
pub struct Asset {
    pub id: Uuid,
    pub name: String,
    pub asset_type: AssetType,
    pub description: Option<String>,
    pub owner_team: String,
    pub repository_url: Option<String>,
    pub tech_stack: serde_json::Value,  // Vec<TechStackEntry>
    pub tags: Vec<String>,
    pub lifecycle_status: LifecycleStatus,
    pub metadata: serde_json::Value,
    pub version: i64,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

#[derive(Debug, Clone, Serialize, Deserialize, sqlx::Type)]
#[sqlx(type_name = "text")]
pub enum AssetType {
    Service,
    Database,
    Queue,
    Storage,
    Gateway,
    External,
}

#[derive(Debug, Clone, Serialize, Deserialize, sqlx::Type)]
#[sqlx(type_name = "text")]
pub enum LifecycleStatus {
    Proposed,
    Active,
    Deprecated,
    Retired,
}
```

### 2.2 命令定义

```rust
// svc-asset-registry/src/domain/commands.rs
#[derive(Debug, Deserialize)]
pub struct RegisterAssetCommand {
    pub name: String,
    pub asset_type: AssetType,
    pub description: Option<String>,
    pub owner_team: String,
    pub repository_url: Option<String>,
    pub tech_stack: Vec<TechStackEntry>,
    pub tags: Vec<String>,
}

#[derive(Debug, Deserialize)]
pub struct UpdateAssetCommand {
    pub id: Uuid,
    pub description: Option<String>,
    pub tech_stack: Option<Vec<TechStackEntry>>,
    pub tags: Option<Vec<String>>,
    pub expected_version: i64,  // 乐观并发控制
}

#[derive(Debug, Deserialize)]
pub struct DeprecateAssetCommand {
    pub id: Uuid,
    pub reason: String,
    pub replacement_asset_id: Option<Uuid>,
    pub sunset_date: chrono::NaiveDate,
}
```

### 2.3 领域事件

```rust
// svc-asset-registry/src/domain/events.rs
#[derive(Debug, Serialize, Deserialize)]
#[serde(tag = "event_type")]
pub enum AssetEvent {
    AssetRegistered {
        asset_id: Uuid,
        name: String,
        asset_type: AssetType,
        owner_team: String,
        registered_by: String,
        timestamp: DateTime<Utc>,
    },
    AssetUpdated {
        asset_id: Uuid,
        changed_fields: Vec<String>,
        updated_by: String,
        timestamp: DateTime<Utc>,
    },
    AssetDeprecated {
        asset_id: Uuid,
        reason: String,
        replacement_id: Option<Uuid>,
        sunset_date: chrono::NaiveDate,
        deprecated_by: String,
        timestamp: DateTime<Utc>,
    },
    DependencyAdded {
        source_id: Uuid,
        target_id: Uuid,
        dependency_type: DependencyType,
        timestamp: DateTime<Utc>,
    },
}
```

---

## 3. API 端点

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| POST | `/api/v1/assets` | 注册新资产 | `asset:write` |
| GET | `/api/v1/assets` | 列举资产（分页+过滤） | `asset:read` |
| GET | `/api/v1/assets/:id` | 获取资产详情 | `asset:read` |
| PUT | `/api/v1/assets/:id` | 更新资产信息 | `asset:write` |
| POST | `/api/v1/assets/:id/deprecate` | 标记弃用 | `asset:write` |
| GET | `/api/v1/assets/:id/dependencies` | 获取依赖图 | `asset:read` |
| POST | `/api/v1/assets/:id/dependencies` | 添加依赖关系 | `asset:write` |
| GET | `/api/v1/assets/:id/history` | 获取变更历史 | `asset:read` |
| GET | `/api/v1/assets/search` | 全文搜索 | `asset:read` |

---

## 4. Handler 实现骨架

```rust
// svc-asset-registry/src/handlers/asset.rs
use axum::{
    extract::{Path, Query, State, Extension},
    Json, http::StatusCode,
    response::IntoResponse,
};
use uuid::Uuid;

pub async fn register_asset(
    Extension(claims): Extension<Claims>,
    State(svc): State<AssetService>,
    Json(payload): Json<RegisterAssetCommand>,
) -> Result<impl IntoResponse, AppError> {
    let asset = svc.register(payload, &claims.sub).await?;
    Ok((StatusCode::CREATED, Json(asset)))
}

pub async fn get_asset(
    Path(id): Path<Uuid>,
    State(svc): State<AssetService>,
) -> Result<Json<AssetResponse>, AppError> {
    let asset = svc.get_by_id(id).await?
        .ok_or(AppError::NotFound(format!("Asset {} not found", id)))?;
    Ok(Json(asset.into()))
}

pub async fn list_assets(
    Query(params): Query<ListAssetsQuery>,
    State(svc): State<AssetService>,
) -> Result<Json<PaginatedResponse<AssetSummary>>, AppError> {
    let result = svc.list(params).await?;
    Ok(Json(result))
}
```

---

## 5. 发布的 Kafka 事件

| Topic | 事件类型 | 消费方 |
|-------|---------|--------|
| `eags.assets.registered` | `AssetRegistered` | compliance-engine, lifecycle-mgmt |
| `eags.assets.updated` | `AssetUpdated` | compliance-engine |
| `eags.assets.deprecated` | `AssetDeprecated` | lifecycle-mgmt, notification-hub |
| `eags.assets.dependencies` | `DependencyAdded` | compliance-engine |

---

## 6. 错误处理

```rust
// svc-asset-registry/src/errors.rs
use axum::{response::{IntoResponse, Response}, http::StatusCode, Json};
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("Not found: {0}")]
    NotFound(String),
    
    #[error("Validation error: {0}")]
    Validation(String),
    
    #[error("Optimistic lock conflict - asset was modified concurrently")]
    OptimisticLockConflict,
    
    #[error("Forbidden: {0}")]
    Forbidden(String),
    
    #[error("Database error")]
    Database(#[from] sqlx::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, message) = match &self {
            AppError::NotFound(msg) => (StatusCode::NOT_FOUND, msg.clone()),
            AppError::Validation(msg) => (StatusCode::UNPROCESSABLE_ENTITY, msg.clone()),
            AppError::OptimisticLockConflict => (
                StatusCode::CONFLICT, 
                "Concurrent modification detected".to_string()
            ),
            AppError::Forbidden(msg) => (StatusCode::FORBIDDEN, msg.clone()),
            AppError::Database(_) => (
                StatusCode::INTERNAL_SERVER_ERROR,
                "Internal server error".to_string()
            ),
        };
        
        (status, Json(serde_json::json!({ "error": message }))).into_response()
    }
}
```
