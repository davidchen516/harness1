# REST API 完整规格

**版本**: v1  
**Base URL**: `https://api.eags.company.com/api/v1`  
**认证**: `Authorization: Bearer <JWT>`  
**内容类型**: `application/json`

---

## 通用约定

### 分页响应格式

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 156,
    "total_pages": 8
  }
}
```

### 错误响应格式

```json
{
  "error": {
    "code": "ASSET_NOT_FOUND",
    "message": "Asset with id '018d...' not found",
    "details": {}
  }
}
```

### 通用错误码

| HTTP 状态码 | 错误码 | 描述 |
|-----------|-------|------|
| 400 | `VALIDATION_ERROR` | 请求体校验失败 |
| 401 | `UNAUTHORIZED` | JWT 缺失或过期 |
| 403 | `FORBIDDEN` | 权限不足 |
| 404 | `NOT_FOUND` | 资源不存在 |
| 409 | `OPTIMISTIC_LOCK_CONFLICT` | 并发修改冲突 |
| 422 | `INVALID_STATE_TRANSITION` | 非法状态转换 |
| 429 | `RATE_LIMITED` | 请求过于频繁 |
| 500 | `INTERNAL_ERROR` | 服务器内部错误 |

---

## Asset Registry API

### POST /assets — 注册资产

**请求体**:
```json
{
  "name": "payment-service",
  "asset_type": "SERVICE",
  "description": "处理支付交易的核心服务",
  "owner_team": "payments-team",
  "repository_url": "https://github.com/company/payment-service",
  "tech_stack": [
    { "name": "Rust", "version": "1.78", "category": "LANGUAGE" },
    { "name": "PostgreSQL", "version": "16", "category": "DATABASE" }
  ],
  "tags": ["payments", "critical", "pci-dss"]
}
```

**响应** (201 Created):
```json
{
  "id": "018d5f8a-1234-7890-abcd-ef1234567890",
  "name": "payment-service",
  "asset_type": "SERVICE",
  "lifecycle_status": "ACTIVE",
  "version": 1,
  "created_at": "2025-01-15T10:30:00Z"
}
```

### GET /assets — 列举资产

**查询参数**:

| 参数 | 类型 | 描述 |
|------|------|------|
| `page` | int | 页码（默认 1）|
| `page_size` | int | 每页数量（默认 20，最大 100）|
| `asset_type` | string | 过滤资产类型 |
| `lifecycle_status` | string | 过滤生命周期状态 |
| `owner_team` | string | 过滤所属团队 |
| `tag` | string | 过滤标签（多值 AND）|
| `q` | string | 全文搜索（名称+描述）|

### PUT /assets/:id — 更新资产

**请求体**:
```json
{
  "description": "更新后的描述",
  "tech_stack": [...],
  "tags": ["payments", "critical"],
  "expected_version": 3
}
```

> `expected_version` 用于乐观并发控制，版本不匹配时返回 409。

### POST /assets/:id/deprecate — 标记弃用

**请求体**:
```json
{
  "reason": "替换为新的支付网关服务",
  "replacement_asset_id": "018d5f8b-...",
  "sunset_date": "2025-06-30"
}
```

---

## Governance Review API

### POST /reviews/rfcs — 创建 RFC

**请求体**:
```json
{
  "title": "迁移 payment-service 到 gRPC 协议",
  "description": "# 背景\n当前 payment-service 使用 REST...",
  "affected_assets": ["018d5f8a-..."],
  "reviewers": ["alice@company.com", "bob@company.com"],
  "due_date": "2025-02-15"
}
```

### POST /reviews/rfcs/:id/vote — 投票

**请求体**:
```json
{
  "vote": "APPROVE",
  "comment": "技术方案可行，请确认迁移期间的向后兼容策略。"
}
```

> `vote` 枚举值: `APPROVE` | `REJECT` | `REQUEST_CHANGES` | `ABSTAIN`

---

## Compliance API

### POST /compliance/scan/:asset_id — 触发扫描

**响应** (200 OK):
```json
{
  "asset_id": "018d5f8a-...",
  "scanned_at": "2025-01-15T10:30:00Z",
  "policies_checked": 15,
  "compliance_score": 78.5,
  "violations": [
    {
      "id": "viol-001",
      "policy_name": "sec-001-require-tls",
      "severity": "HIGH",
      "message": "Service 'payment-service' must enforce TLS on all endpoints",
      "status": "OPEN"
    }
  ]
}
```

---

## Rust OpenAPI 生成（utoipa）

```rust
// 使用 utoipa 自动生成 OpenAPI 文档
use utoipa::{OpenApi, ToSchema};

#[derive(OpenApi)]
#[openapi(
    paths(
        handlers::asset::register_asset,
        handlers::asset::get_asset,
        handlers::asset::list_assets,
    ),
    components(schemas(
        RegisterAssetCommand,
        AssetResponse,
        PaginatedResponse<AssetSummary>,
        AppError,
    )),
    tags(
        (name = "assets", description = "Architecture Asset Management")
    ),
    security(
        ("bearer_auth" = [])
    )
)]
pub struct ApiDoc;

// 在路由中暴露 /docs 端点
use utoipa_swagger_ui::SwaggerUi;

Router::new()
    .merge(SwaggerUi::new("/docs")
        .url("/api-docs/openapi.json", ApiDoc::openapi()))
```
