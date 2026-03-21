# 单体迁移到微服务渐进式迁移方案

**适用场景**: 企业已有单体架构治理工具，需逐步迁移到 EAGS 微服务架构。

---

## 迁移策略：绞杀者模式（Strangler Fig Pattern）

```
阶段 1：并行运行            阶段 2：流量切分           阶段 3：单体下线
─────────────────          ─────────────────          ─────────────────
旧系统 ←─ 100% ─── 用户     旧系统 ←─ 20% ─── 用户     旧系统（只读）
                           EAGS   ←─ 80% ─── 用户     EAGS   ←─ 100% ─ 用户
```

---

## 迁移阶段计划

### 阶段 1（第 1–4 周）：数据迁移与同步

**目标**：将旧系统数据导入 EAGS，建立双写机制保持同步。

```rust
// migration/src/importer.rs

pub struct LegacyDataImporter {
    legacy_db: LegacyDbPool,
    asset_client: AssetRegistryClient,
}

impl LegacyDataImporter {
    pub async fn import_assets(&self) -> Result<ImportReport, Error> {
        let legacy_assets = sqlx::query!(
            "SELECT * FROM old_architecture_components"
        )
        .fetch_all(&self.legacy_db)
        .await?;

        let mut report = ImportReport::default();

        for legacy in legacy_assets {
            let command = RegisterAssetCommand {
                name: legacy.component_name,
                asset_type: map_legacy_type(&legacy.component_type),
                owner_team: legacy.team_name,
                description: legacy.description,
                // ... 映射其他字段
            };

            match self.asset_client.register(command).await {
                Ok(_) => report.success += 1,
                Err(e) => {
                    report.failures.push((legacy.id, e.to_string()));
                }
            }
        }

        Ok(report)
    }
}
```

### 阶段 2（第 5–8 周）：流量切分

使用 API 网关路由规则，按百分比切分流量：

```nginx
# nginx 流量切分配置（过渡期）
upstream legacy_backend {
    server legacy-system:8080 weight=2;
}

upstream eags_backend {
    server eags-api-gateway:8000 weight=8;
}

location /api/architecture/ {
    proxy_pass http://eags_backend;   # 80% 新系统
}
```

### 阶段 3（第 9–12 周）：旧系统下线

检查清单：
- [ ] 所有数据已完整迁移（数据校验脚本通过）
- [ ] 旧系统流量降至 0%
- [ ] EAGS 中所有功能对等测试通过
- [ ] 用户培训完成
- [ ] 旧系统数据备份存档（保留 12 个月）
- [ ] 旧系统基础设施释放

---

## 数据校验脚本

```bash
#!/bin/bash
# migration/scripts/validate_migration.sh

echo "=== 数据迁移校验 ==="

LEGACY_COUNT=$(psql $LEGACY_DB -t -c "SELECT count(*) FROM architecture_components")
EAGS_COUNT=$(psql $EAGS_DB -t -c "SELECT count(*) FROM assets WHERE migration_source = 'legacy'")

echo "旧系统资产数: $LEGACY_COUNT"
echo "EAGS 资产数:  $EAGS_COUNT"

if [ "$LEGACY_COUNT" -eq "$EAGS_COUNT" ]; then
    echo "✅ 数据条数一致"
else
    echo "❌ 数据条数不一致！差异: $((LEGACY_COUNT - EAGS_COUNT))"
    exit 1
fi
```

---

## 回滚计划

每个阶段都有明确的回滚触发条件和操作步骤：

| 阶段 | 回滚触发 | 回滚操作 | 恢复时间目标 |
|------|---------|---------|------------|
| 阶段 1 | 数据校验失败 | 停止双写，清理 EAGS 数据 | < 30 分钟 |
| 阶段 2 | EAGS 错误率 > 1% | 将流量 100% 切回旧系统 | < 5 分钟 |
| 阶段 3 | 旧系统未完全下线时发现问题 | 恢复旧系统，临时双运行 | < 2 小时 |
