# 外部系统集成规格

**版本**: v1.0  
**覆盖集成**: CMDB、ITSM (ServiceNow)、CI/CD (GitHub Actions / GitLab CI)

---

## 1. CMDB 集成

### 集成模式：双向同步

```
EAGS Asset Registry ←──── 定时拉取（每15分钟）────→ 企业 CMDB
                    ────── 资产创建/更新事件推送 ───→
```

### CMDB Adapter 接口

```rust
// svc-asset-registry/src/integrations/cmdb_adapter.rs
use async_trait::async_trait;

#[async_trait]
pub trait CmdbAdapter: Send + Sync {
    async fn list_configuration_items(&self) -> Result<Vec<CmdbItem>, IntegrationError>;
    async fn get_item_by_id(&self, cmdb_id: &str) -> Result<Option<CmdbItem>, IntegrationError>;
    async fn push_asset_update(&self, asset: &Asset) -> Result<(), IntegrationError>;
}

// ServiceNow 实现
pub struct ServiceNowAdapter {
    client: reqwest::Client,
    base_url: String,
    auth_token: String,
}

#[async_trait]
impl CmdbAdapter for ServiceNowAdapter {
    async fn list_configuration_items(&self) -> Result<Vec<CmdbItem>, IntegrationError> {
        let response = self.client
            .get(format!("{}/api/now/table/cmdb_ci", self.base_url))
            .header("Authorization", format!("Bearer {}", self.auth_token))
            .query(&[
                ("sysparm_fields", "sys_id,name,category,owned_by"),
                ("sysparm_limit", "1000"),
            ])
            .send()
            .await?
            .json::<ServiceNowResponse>()
            .await?;

        Ok(response.result.into_iter().map(CmdbItem::from).collect())
    }

    async fn push_asset_update(&self, asset: &Asset) -> Result<(), IntegrationError> {
        // 将 EAGS 资产状态同步回 CMDB
        let payload = serde_json::json!({
            "u_eags_lifecycle_status": asset.lifecycle_status.to_string(),
            "u_eags_last_sync": Utc::now().to_rfc3339(),
            "u_eags_compliance_score": asset.latest_compliance_score,
        });

        self.client
            .patch(format!(
                "{}/api/now/table/cmdb_ci/{}", 
                self.base_url, 
                asset.external_id.as_deref().unwrap_or("")
            ))
            .header("Authorization", format!("Bearer {}", self.auth_token))
            .json(&payload)
            .send()
            .await?
            .error_for_status()?;

        Ok(())
    }
}
```

### 字段映射表

| EAGS 字段 | CMDB (ServiceNow) 字段 | 同步方向 |
|----------|----------------------|--------|
| `name` | `name` | 双向 |
| `owner_team` | `owned_by.name` | CMDB → EAGS |
| `lifecycle_status` | `u_eags_lifecycle_status` | EAGS → CMDB |
| `asset_type` | `category` | CMDB → EAGS（需映射）|
| `description` | `short_description` | 双向 |

---

## 2. GitHub Actions CI/CD 集成

### EAGS Quality Gate Action

当 PR 修改与已注册资产相关的服务时，自动触发合规检查：

```yaml
# .github/workflows/eags-gate.yml
name: EAGS Architecture Gate

on:
  pull_request:
    branches: [main, release/**]

jobs:
  architecture-compliance:
    runs-on: ubuntu-latest
    steps:
      - name: Run EAGS Compliance Check
        uses: company/eags-github-action@v1
        with:
          eags_url: ${{ secrets.EAGS_API_URL }}
          api_key: ${{ secrets.EAGS_API_KEY }}
          asset_id: ${{ vars.SERVICE_ASSET_ID }}
          fail_on_severity: CRITICAL    # CRITICAL | HIGH | MEDIUM | LOW
          report_format: github         # 在 PR 中显示合规报告评论

      - name: Post Compliance Report
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const report = require('./eags-report.json');
            await github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: formatComplianceReport(report)
            });
```

### Webhook 集成（推送事件到外部系统）

EAGS 可以将架构事件通过 Webhook 推送给外部系统：

```rust
// svc-notification-hub/src/channels/webhook.rs
pub struct WebhookSender {
    client: reqwest::Client,
}

impl WebhookSender {
    pub async fn send(
        &self,
        config: &WebhookConfig,
        event: &DomainEvent,
    ) -> Result<(), ChannelError> {
        let signature = self.sign_payload(&event, &config.secret);

        let response = self.client
            .post(&config.url)
            .headers(config.headers.clone())
            .header("X-EAGS-Signature", signature)
            .header("X-EAGS-Event-Type", &event.event_type)
            .header("X-EAGS-Delivery", Uuid::now_v7().to_string())
            .json(event)
            .timeout(Duration::from_secs(10))
            .send()
            .await?;

        if !response.status().is_success() {
            return Err(ChannelError::WebhookFailed {
                status: response.status().as_u16(),
                body: response.text().await.unwrap_or_default(),
            });
        }

        Ok(())
    }

    fn sign_payload(&self, event: &DomainEvent, secret: &str) -> String {
        use hmac::{Hmac, Mac};
        use sha2::Sha256;

        let payload = serde_json::to_string(event).unwrap();
        let mut mac = Hmac::<Sha256>::new_from_slice(secret.as_bytes()).unwrap();
        mac.update(payload.as_bytes());
        hex::encode(mac.finalize().into_bytes())
    }
}
```

---

## 3. ITSM 集成（ServiceNow Change Management）

当 RFC 被批准时，自动在 ServiceNow 创建变更请求（Change Request）：

```rust
// svc-governance-review/src/integrations/itsm_bridge.rs

pub struct ItsmBridge {
    servicenow_client: ServiceNowClient,
}

impl ItsmBridge {
    pub async fn create_change_request(
        &self,
        rfc: &Rfc,
    ) -> Result<String, IntegrationError> {
        let payload = serde_json::json!({
            "short_description": format!("[EAGS] RFC Approved: {}", rfc.title),
            "description": rfc.description,
            "type": "normal",
            "category": "software",
            "u_eags_rfc_id": rfc.id.to_string(),
            "u_eags_rfc_url": format!("https://eags.internal/rfcs/{}", rfc.id),
            "assignment_group": rfc.author_id,
            "requested_by": rfc.author_id,
        });

        let response = self.servicenow_client
            .post("/api/now/table/change_request")
            .json(&payload)
            .send()
            .await?;

        let change_number = response["result"]["number"].as_str()
            .ok_or(IntegrationError::ParseError)?
            .to_string();

        tracing::info!(
            rfc_id = %rfc.id,
            change_number = %change_number,
            "Created ITSM change request for approved RFC"
        );

        Ok(change_number)
    }
}
```

---

## 4. Grafana / Observability 平台集成

EAGS 将业务指标暴露给企业 Grafana 实例，支持以下数据源：

- **Prometheus**: 技术指标（延迟、错误率、吞吐量）
- **Elasticsearch**: 审计日志、合规事件查询
- **PostgreSQL Plugin**: 直接查询合规评分趋势、资产注册统计

```yaml
# infra/monitoring/grafana/datasources/eags.yaml
apiVersion: 1
datasources:
  - name: EAGS-Prometheus
    type: prometheus
    url: http://prometheus:9090
    jsonData:
      httpMethod: POST

  - name: EAGS-Elasticsearch
    type: elasticsearch
    url: http://elasticsearch:9200
    jsonData:
      index: "eags-audit-*"
      timeField: "@timestamp"

  - name: EAGS-PostgreSQL
    type: postgres
    url: eags-postgres-read:5432
    database: eags_asset_registry
    user: grafana_readonly
    jsonData:
      sslmode: require
```

---

## 5. 集成认证配置

所有外部集成的凭证通过 **Vault** 动态注入，禁止硬编码：

```yaml
# infra/helm/values.yaml（集成凭证配置示例）
vault:
  role: eags-integrations
  secrets:
    - path: secret/eags/integrations/servicenow
      key: api_token
      env: SERVICENOW_API_TOKEN
    - path: secret/eags/integrations/slack
      key: webhook_url
      env: SLACK_WEBHOOK_URL
    - path: secret/eags/integrations/cmdb
      key: sync_token
      env: CMDB_SYNC_TOKEN
```

---

## 6. 集成错误处理策略

| 集成 | 失败策略 | 告警阈值 |
|------|---------|---------|
| CMDB 同步 | 跳过本次同步，下次重试 | 连续 3 次失败触发告警 |
| GitHub Webhook | 指数退避重试 3 次 | PR 检查标记为失败 |
| ServiceNow 变更 | 写入死信队列，人工处理 | 立即告警 |
| Slack 通知 | 重试 3 次后丢弃（非关键）| 每日汇总失败日志 |
