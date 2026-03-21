# 认证授权规格

**认证协议**: JWT (RS256) + OIDC  
**授权模型**: RBAC + 资源级权限

---

## JWT 配置

```rust
// svc-identity/src/config.rs
pub struct JwtConfig {
    pub issuer: String,             // "https://identity.eags.internal"
    pub audience: Vec<String>,      // ["eags-api"]
    pub access_token_ttl: u64,      // 3600 秒（1小时）
    pub refresh_token_ttl: u64,     // 604800 秒（7天）
    pub algorithm: Algorithm,       // RS256（非对称，公钥可分发）
}
```

## OIDC 联邦登录

支持与企业 IdP（Okta、Azure AD、Google Workspace）通过 OIDC 联邦认证：

```
用户 → 企业 IdP (OIDC) → svc-identity (Token Exchange) → EAGS JWT
```

---

## RBAC 角色层级

```
admin
 ├── architect
 │    ├── reviewer
 │    └── developer
 └── auditor
      └── readonly
```

子角色继承父角色的权限。

---

## Permission Scope 定义

| Scope | 描述 |
|-------|------|
| `asset:read` | 读取所有架构资产 |
| `asset:write` | 创建和更新架构资产 |
| `asset:delete` | 删除（仅 RETIRED 状态）|
| `rfc:submit` | 提交 RFC |
| `rfc:review` | 参与 RFC 评审和投票 |
| `compliance:scan` | 触发合规扫描、查看报告 |
| `policy:manage` | 创建和管理合规策略 |
| `admin:all` | 所有操作的超级权限 |

---

## API Key 支持（CI/CD 集成）

CI/CD 场景使用 API Key 而非用户 JWT：

```bash
# 生成 CI API Key
POST /api/v1/auth/api-keys
{
  "name": "github-actions-ci",
  "permissions": ["asset:read", "compliance:scan"],
  "expires_at": "2026-01-01"
}

# 使用 API Key
curl -H "X-API-Key: eags_k_xxxxxxxx" https://api.eags.internal/api/v1/assets
```
