# 业务域：合规引擎（Compliance Engine）

**服务名**: `svc-compliance-engine`  
**端口**: 8003  
**数据库**: `eags_compliance`

---

## 1. 领域职责

合规引擎提供**自动化的架构合规检查**能力：

- 定义和管理合规策略（Policy as Code）
- 对注册的架构资产执行合规扫描
- 检测和追踪合规偏差（Violation）
- 生成合规报告和合规评分

---

## 2. 策略定义模型

策略使用 **OPA/Rego** 或 **CEL（Common Expression Language）** 定义规则：

```rust
// svc-compliance-engine/src/domain/models.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CompliancePolicy {
    pub id: Uuid,
    pub name: String,
    pub description: String,
    pub policy_type: PolicyType,
    pub severity: Severity,
    pub rule_language: RuleLanguage,  // Rego | Cel | JsonSchema
    pub rule_definition: String,      // 规则源代码
    pub applies_to: Vec<AssetType>,   // 适用的资产类型
    pub enabled: bool,
    pub tags: Vec<String>,
    pub created_at: DateTime<Utc>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum PolicyType {
    Security,       // 安全策略（必须使用 TLS、禁止 public DB）
    Performance,    // 性能策略（必须配置超时、熔断）
    Architecture,   // 架构策略（禁止循环依赖、必须有 owner）
    Operations,     // 运维策略（必须有监控、日志、健康检查）
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum Severity {
    Critical,  // 阻塞性，必须修复才能上线
    High,      // 高危，需在下个版本修复
    Medium,    // 中危，需在季度内修复
    Low,       // 低危，技术债记录
}
```

---

## 3. 内置策略示例

### 3.1 禁止缺少 Owner（Rego）

```rego
# policies/arch-001-require-owner.rego
package eags.compliance.architecture

deny[msg] {
    input.owner_team == ""
    msg := sprintf("Asset '%v' must have an owner team", [input.name])
}

deny[msg] {
    not input.owner_team
    msg := sprintf("Asset '%v' is missing owner_team field", [input.name])
}
```

### 3.2 服务必须声明技术栈（CEL）

```
// policies/arch-002-require-tech-stack.cel
size(asset.tech_stack) > 0 && 
asset.asset_type == "SERVICE"
  ? true
  : error("Service must declare at least one technology in tech_stack")
```

### 3.3 禁止弃用资产被新服务依赖

```rust
// 内置 Rust 规则
pub fn check_no_deprecated_dependency(
    asset: &Asset,
    dependencies: &[Asset],
) -> Vec<Violation> {
    dependencies.iter()
        .filter(|dep| dep.lifecycle_status == LifecycleStatus::Deprecated)
        .map(|dep| Violation {
            policy_name: "arch-003-no-deprecated-dependency".to_string(),
            severity: Severity::High,
            message: format!(
                "Asset '{}' depends on deprecated asset '{}'",
                asset.name, dep.name
            ),
            affected_asset_id: asset.id,
            evidence: serde_json::json!({ "deprecated_dep": dep.id }),
        })
        .collect()
}
```

---

## 4. 合规扫描引擎

```rust
// svc-compliance-engine/src/services/scan_engine.rs

pub struct ScanEngine {
    policy_repo: PolicyRepository,
    asset_client: AssetServiceClient,
    violation_repo: ViolationRepository,
    event_publisher: EventPublisher,
}

impl ScanEngine {
    /// 扫描单个资产的所有合规策略
    pub async fn scan_asset(&self, asset_id: Uuid) -> Result<ScanReport, AppError> {
        let asset = self.asset_client.get_asset(asset_id).await?;
        let policies = self.policy_repo.list_enabled().await?;

        let mut violations = Vec::new();

        for policy in &policies {
            if !policy.applies_to.contains(&asset.asset_type) {
                continue;
            }

            match policy.rule_language {
                RuleLanguage::Rego => {
                    let result = self.evaluate_rego(policy, &asset).await?;
                    violations.extend(result);
                }
                RuleLanguage::Cel => {
                    let result = self.evaluate_cel(policy, &asset)?;
                    violations.extend(result);
                }
            }
        }

        // 持久化违规记录
        for violation in &violations {
            self.violation_repo.upsert(violation).await?;
        }

        let score = self.calculate_compliance_score(&violations, policies.len());

        let report = ScanReport {
            asset_id,
            scanned_at: Utc::now(),
            policies_checked: policies.len(),
            violations: violations.clone(),
            compliance_score: score,
        };

        self.event_publisher.publish(ComplianceEvent::ScanCompleted {
            asset_id,
            violation_count: violations.len(),
            compliance_score: score,
        }).await?;

        Ok(report)
    }

    fn calculate_compliance_score(&self, violations: &[Violation], total: usize) -> f32 {
        if total == 0 { return 100.0; }
        
        let penalty: f32 = violations.iter().map(|v| match v.severity {
            Severity::Critical => 25.0,
            Severity::High => 10.0,
            Severity::Medium => 5.0,
            Severity::Low => 1.0,
        }).sum();

        (100.0_f32 - penalty).max(0.0)
    }
}
```

---

## 5. API 端点

| 方法 | 路径 | 描述 | 权限 |
|------|------|------|------|
| GET | `/api/v1/compliance/policies` | 列举所有策略 | `compliance:scan` |
| POST | `/api/v1/compliance/policies` | 创建策略 | `policy:manage` |
| PUT | `/api/v1/compliance/policies/:id` | 更新策略 | `policy:manage` |
| DELETE | `/api/v1/compliance/policies/:id/disable` | 禁用策略 | `policy:manage` |
| POST | `/api/v1/compliance/scan/:asset_id` | 触发单资产扫描 | `compliance:scan` |
| POST | `/api/v1/compliance/scan/all` | 全量扫描 | `compliance:scan` |
| GET | `/api/v1/compliance/violations` | 列举违规记录 | `compliance:scan` |
| PUT | `/api/v1/compliance/violations/:id/acknowledge` | 确认知晓违规 | `compliance:scan` |
| PUT | `/api/v1/compliance/violations/:id/accept-risk` | 接受风险 | `policy:manage` |
| GET | `/api/v1/compliance/report/summary` | 合规总结报告 | `compliance:scan` |

---

## 6. 消费的 Kafka 事件

| Topic | 触发动作 |
|-------|---------|
| `eags.assets.registered` | 自动触发新资产合规扫描 |
| `eags.assets.updated` | 重新扫描更新后的资产 |
| `eags.assets.dependencies` | 检查新依赖关系合规性 |
