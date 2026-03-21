# 安全架构设计

**文档版本**: v1.0  
**合规标准**: ISO 27001 / SOC 2 Type II

---

## 1. 认证机制

### 1.1 JWT + OIDC 双轨认证

```
外部用户 ──OIDC──→ svc-identity ──JWT──→ API Gateway ──传递 Claims──→ 内部服务
内部服务 ──mTLS──────────────────────────────────────────────────────→ 内部服务
```

### 1.2 JWT 结构

```json
{
  "sub": "user-uuid",
  "iss": "https://identity.eags.internal",
  "aud": ["eags-api"],
  "exp": 1700000000,
  "iat": 1699996400,
  "jti": "unique-token-id",
  "roles": ["architect", "reviewer"],
  "teams": ["platform-team"],
  "permissions": ["asset:read", "asset:write", "rfc:submit"]
}
```

### 1.3 Axum 认证中间件

```rust
// shared/common-middleware/src/auth.rs
use axum::{
    extract::{Request, State},
    http::StatusCode,
    middleware::Next,
    response::Response,
};
use jsonwebtoken::{decode, DecodingKey, Validation};

#[derive(Clone)]
pub struct Claims {
    pub sub: String,
    pub roles: Vec<String>,
    pub permissions: Vec<String>,
}

pub async fn auth_middleware(
    State(keys): State<JwtKeys>,
    mut req: Request,
    next: Next,
) -> Result<Response, StatusCode> {
    let token = extract_bearer_token(req.headers())
        .ok_or(StatusCode::UNAUTHORIZED)?;

    let claims = decode::<Claims>(&token, &keys.decoding, &Validation::default())
        .map_err(|_| StatusCode::UNAUTHORIZED)?
        .claims;

    req.extensions_mut().insert(claims);
    Ok(next.run(req).await)
}
```

---

## 2. 授权模型（RBAC）

### 2.1 角色定义

| 角色 | 权限范围 |
|------|---------|
| `admin` | 所有资源的完全访问 |
| `architect` | 资产读写、RFC 提交、ADR 管理 |
| `reviewer` | RFC 评审、合规报告查看 |
| `developer` | 自己团队资产的读写 |
| `auditor` | 只读：所有资产、合规报告、审计日志 |
| `readonly` | 只读：公开资产信息 |

### 2.2 权限矩阵

| 权限 | admin | architect | reviewer | developer | auditor |
|------|-------|-----------|----------|-----------|---------|
| asset:read | ✓ | ✓ | ✓ | ✓ | ✓ |
| asset:write | ✓ | ✓ | - | 仅本团队 | - |
| rfc:submit | ✓ | ✓ | - | ✓ | - |
| rfc:review | ✓ | ✓ | ✓ | - | - |
| compliance:scan | ✓ | ✓ | ✓ | - | ✓ |
| policy:manage | ✓ | - | - | - | - |

### 2.3 权限检查宏

```rust
// shared/common-middleware/src/authorization.rs
use axum::extract::Extension;

pub fn require_permission(permission: &'static str) -> impl Fn(Extension<Claims>) 
    -> Result<(), AppError> 
{
    move |Extension(claims): Extension<Claims>| {
        if claims.permissions.contains(&permission.to_string()) {
            Ok(())
        } else {
            Err(AppError::Forbidden(format!(
                "Permission '{}' required", permission
            )))
        }
    }
}

// 在 Handler 中使用
pub async fn create_asset(
    Extension(claims): Extension<Claims>,
    Json(payload): Json<CreateAssetRequest>,
) -> Result<Json<AssetResponse>, AppError> {
    require_permission("asset:write")(&claims.into())?;
    // ... 业务逻辑
}
```

---

## 3. 服务间 mTLS

所有内部 gRPC 调用使用 mutual TLS：

```yaml
# infra/helm/cert-manager/certificates.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: eags-internal-tls
spec:
  secretName: eags-internal-tls-secret
  issuerRef:
    name: eags-internal-ca
    kind: ClusterIssuer
  dnsNames:
    - "*.eags.svc.cluster.local"
  duration: 24h
  renewBefore: 8h
```

---

## 4. 数据加密

### 4.1 传输加密

- 外部流量：TLS 1.3，禁用 TLS 1.0/1.1
- 内部流量：mTLS（Istio Service Mesh）

### 4.2 静态加密

```rust
// 敏感字段加密（API Token、Webhook Secret）
use aes_gcm::{Aes256Gcm, Key, Nonce, aead::{Aead, NewAead}};

pub fn encrypt_secret(plaintext: &str, key: &[u8; 32]) -> Vec<u8> {
    let cipher = Aes256Gcm::new(Key::from_slice(key));
    let nonce = Nonce::from_slice(b"unique nonce"); // 生产环境使用随机 nonce
    cipher.encrypt(nonce, plaintext.as_bytes()).expect("encryption failed")
}
```

### 4.3 PostgreSQL 行级安全（RLS）

```sql
-- 开启行级安全
ALTER TABLE assets ENABLE ROW LEVEL SECURITY;

-- 开发者只能看到自己团队的资产
CREATE POLICY team_isolation ON assets
    USING (owner_team = current_setting('app.current_team'));
```

---

## 5. 安全审计日志

```rust
// 所有敏感操作写入不可篡改审计日志
pub struct AuditEvent {
    pub actor_id: String,
    pub action: String,      // CREATE_ASSET, APPROVE_RFC, etc.
    pub resource_id: String,
    pub resource_type: String,
    pub before: Option<serde_json::Value>,
    pub after: Option<serde_json::Value>,
    pub ip_address: String,
    pub timestamp: DateTime<Utc>,
}
```

审计日志发送到 Elasticsearch，保留 365 天，禁止删除（ILM 策略）。

---

## 6. 安全扫描集成（CI/CD）

```yaml
# .github/workflows/security.yml
- name: cargo-audit
  run: cargo audit

- name: SAST 扫描
  uses: aquasecurity/trivy-action@master
  with:
    scan-type: 'fs'
    severity: 'CRITICAL,HIGH'

- name: 依赖许可证检查
  run: cargo deny check
```
