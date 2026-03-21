# 扩展阶段执行计划（v1.5 Governance）

**版本**: Sprint 7–12  
**前置条件**: v1.0 GA 发布完成

---

## 阶段目标

v1.5 的核心目标是将系统从"可用"升级为"生产就绪"：
引入**自动化合规扫描**、**外部系统集成**、**高可用部署**。

---

## Sprint 7–8：合规引擎增强

### 自定义策略（OPA/Rego 支持）

```rust
// svc-compliance-engine/src/evaluators/rego_evaluator.rs
use opa_wasm::Policy;

pub struct RegoEvaluator {
    policy_cache: HashMap<Uuid, Policy>,
}

impl RegoEvaluator {
    pub async fn evaluate(
        &self,
        policy: &CompliancePolicy,
        asset: &Asset,
    ) -> Result<Vec<Violation>, AppError> {
        let compiled = self.policy_cache.get(&policy.id)
            .ok_or(AppError::PolicyNotCompiled)?;
        
        let input = serde_json::to_value(asset)?;
        let result = compiled.evaluate(&input).await?;
        
        Ok(result.violations.into_iter()
            .map(|v| Violation::from_rego(v, policy))
            .collect())
    }
}
```

### 合规 CI/CD 质量门禁

提供 GitHub Actions / GitLab CI 集成插件，在 PR 阶段检查资产合规性：

```yaml
# .github/workflows/architecture-gate.yml
- name: EAGS Compliance Check
  uses: your-org/eags-action@v1
  with:
    api_url: ${{ secrets.EAGS_URL }}
    api_token: ${{ secrets.EAGS_TOKEN }}
    asset_id: ${{ vars.SERVICE_ASSET_ID }}
    fail_on_severity: CRITICAL
```

---

## Sprint 9–10：外部系统集成

### CMDB 双向同步

```rust
// svc-asset-registry/src/integrations/cmdb_sync.rs

pub struct CmdbSyncJob {
    cmdb_client: CmdbClient,
    asset_repo: AssetRepository,
    event_publisher: EventPublisher,
}

impl CmdbSyncJob {
    /// CMDB → EAGS：拉取 CMDB 中的 CI 条目并更新资产
    pub async fn pull_from_cmdb(&self) -> Result<SyncReport, AppError> {
        let cmdb_items = self.cmdb_client.list_configuration_items().await?;
        let mut report = SyncReport::default();

        for item in cmdb_items {
            let existing = self.asset_repo.find_by_external_id(&item.id).await?;
            match existing {
                Some(asset) => {
                    if self.needs_update(&asset, &item) {
                        self.asset_repo.update_from_cmdb(asset.id, &item).await?;
                        report.updated += 1;
                    }
                }
                None => {
                    self.asset_repo.create_from_cmdb(&item).await?;
                    report.created += 1;
                }
            }
        }
        Ok(report)
    }
}
```

### Slack 通知集成

```rust
// svc-notification-hub/src/channels/slack.rs
use reqwest::Client;

pub struct SlackSender {
    client: Client,
}

impl SlackSender {
    pub async fn send(
        &self,
        webhook_url: &str,
        message: &SlackMessage,
    ) -> Result<(), AppError> {
        let payload = serde_json::json!({
            "blocks": [
                {
                    "type": "section",
                    "text": {
                        "type": "mrkdwn",
                        "text": &message.text
                    }
                },
                {
                    "type": "context",
                    "elements": [{
                        "type": "mrkdwn",
                        "text": format!("*EAGS* | {}", &message.source_event)
                    }]
                }
            ]
        });

        self.client
            .post(webhook_url)
            .json(&payload)
            .send()
            .await?
            .error_for_status()?;

        Ok(())
    }
}
```

---

## Sprint 11–12：高可用与生产化

### Kubernetes 高可用配置

```yaml
# infra/helm/values-production.yaml
replicaCount:
  apiGateway: 3
  assetRegistry: 2
  governanceReview: 2
  complianceEngine: 3   # CPU 密集，多副本
  lifecycleMgmt: 1
  notificationHub: 2

resources:
  assetRegistry:
    requests: { cpu: "250m", memory: "256Mi" }
    limits:   { cpu: "500m", memory: "512Mi" }

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

podDisruptionBudget:
  minAvailable: 1
```

### 数据库高可用

```yaml
# PostgreSQL 主从配置（CloudNativePG）
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: eags-postgres
spec:
  instances: 3          # 1 主 + 2 只读副本
  primaryUpdateStrategy: unsupervised
  
  postgresql:
    parameters:
      max_connections: "200"
      shared_buffers: "256MB"
      effective_cache_size: "1GB"
  
  backup:
    retentionPolicy: "30d"
    barmanObjectStore:
      destinationPath: "s3://eags-backups/postgres"
```

---

## v1.5 验收标准

| 指标 | 目标 |
|------|------|
| 可用性 | 99.9%（滚动 30 天）|
| P99 延迟 | < 200ms（读操作）|
| 合规扫描吞吐 | > 1000 资产/分钟 |
| CMDB 同步延迟 | < 15 分钟 |
| 零停机部署 | 100% 滚动更新成功率 |
