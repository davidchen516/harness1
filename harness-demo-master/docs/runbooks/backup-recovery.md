# 备份与恢复手册

**版本**: v1.0  
**RPO（恢复点目标）**: 5 分钟  
**RTO（恢复时间目标）**: 30 分钟

---

## 备份策略总览

| 数据类型 | 备份方式 | 频率 | 保留期 | 存储位置 |
|---------|---------|------|-------|---------|
| PostgreSQL 全量 | pg_basebackup | 每日凌晨2:00 | 30天 | S3 `eags-backups/postgres/full/` |
| PostgreSQL WAL | 持续 WAL 归档 | 实时（5秒间隔）| 7天 | S3 `eags-backups/postgres/wal/` |
| Redis 数据 | RDB Snapshot | 每小时 | 48小时 | PVC 本地 + S3 |
| Kafka 消息 | 内置副本（3x）| 实时 | 7天（Topic retention）|  Kafka PVC |
| Elasticsearch 索引 | Snapshot API | 每日凌晨3:00 | 14天 | S3 `eags-backups/elasticsearch/` |

---

## PostgreSQL 备份

### 自动备份（CloudNativePG 托管）

```yaml
# infra/helm/postgres-cluster.yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: eags-postgres
spec:
  backup:
    retentionPolicy: "30d"
    barmanObjectStore:
      destinationPath: "s3://eags-backups/postgres"
      s3Credentials:
        accessKeyId:
          name: backup-s3-credentials
          key: ACCESS_KEY_ID
        secretAccessKey:
          name: backup-s3-credentials
          key: SECRET_ACCESS_KEY
      wal:
        compression: gzip
        maxParallel: 4
      data:
        compression: gzip
        jobs: 4

  # 定时全量备份
  scheduledBackups:
    - name: daily-backup
      schedule: "0 2 * * *"    # 每天凌晨 2:00
      backupOwnerReference: self
      immediate: true
```

### 手动触发全量备份

```bash
# 立即创建一个全量备份（发布前执行）
kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: manual-backup-$(date +%Y%m%d-%H%M%S)
  namespace: eags-production
spec:
  method: barmanObjectStore
  cluster:
    name: eags-postgres
EOF

# 查看备份状态
kubectl get backup -n eags-production
```

---

## 数据库恢复

### 场景一：恢复到特定时间点（PITR）

```bash
# 恢复到具体时间点（例如：数据误删前5分钟）
kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: eags-postgres-recovery
  namespace: eags-production
spec:
  instances: 1
  bootstrap:
    recovery:
      source: eags-postgres
      recoveryTarget:
        targetTime: "2025-01-15 10:25:00.000000+00"  # 目标时间点
  externalClusters:
    - name: eags-postgres
      barmanObjectStore:
        destinationPath: "s3://eags-backups/postgres"
        s3Credentials:
          # ... 同上
EOF

# 等待恢复集群就绪
kubectl wait --for=condition=Ready \
  cluster/eags-postgres-recovery \
  -n eags-production \
  --timeout=30m
```

### 场景二：从全量备份恢复

```bash
# 1. 列出可用备份
kubectl get backup -n eags-production --sort-by=.metadata.creationTimestamp

# 2. 从指定备份恢复
kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: eags-postgres-restored
spec:
  bootstrap:
    recovery:
      backup:
        name: daily-backup-20250115   # 备份名称
EOF
```

---

## Redis 备份与恢复

```bash
# 手动触发 RDB 快照
kubectl exec -n eags-production eags-redis-master-0 \
  -- redis-cli BGSAVE

# 查看快照状态
kubectl exec -n eags-production eags-redis-master-0 \
  -- redis-cli LASTSAVE

# 从 RDB 恢复（停服恢复场景）
kubectl cp \
  backup/redis-dump.rdb \
  eags-production/eags-redis-master-0:/data/dump.rdb

kubectl rollout restart statefulset/eags-redis-master \
  -n eags-production
```

---

## 灾难恢复演练

### 演练计划（每季度执行）

```bash
# 演练脚本：模拟完整 DR 场景
#!/bin/bash
# scripts/dr-drill.sh

set -euo pipefail

DRILL_DATE=$(date +%Y%m%d)
DR_NAMESPACE="eags-dr-drill-${DRILL_DATE}"

echo "=== 灾难恢复演练开始: $(date) ==="

# 1. 创建独立命名空间（不影响生产）
kubectl create namespace ${DR_NAMESPACE}

# 2. 从最新备份恢复 PostgreSQL
echo "步骤 1/4: 恢复 PostgreSQL..."
# ... 恢复逻辑

# 3. 部署服务连接到恢复的数据库
echo "步骤 2/4: 部署服务..."
helm install eags-dr eags/eags-platform \
  --namespace ${DR_NAMESPACE} \
  --set global.environment=dr-drill \
  --set database.host=eags-postgres-dr.${DR_NAMESPACE}.svc

# 4. 执行数据完整性校验
echo "步骤 3/4: 数据校验..."
./scripts/verify-data-integrity.sh ${DR_NAMESPACE}

# 5. 功能冒烟测试
echo "步骤 4/4: 功能测试..."
./scripts/smoke-test.sh ${DR_NAMESPACE}

echo "=== 演练完成: $(date) ==="
echo "RTO 实际耗时: $SECONDS 秒"

# 清理演练资源
kubectl delete namespace ${DR_NAMESPACE}
```

### 演练验收标准

| 指标 | 目标 |
|------|------|
| RTO（恢复时间）| < 30 分钟 |
| RPO（数据丢失量）| < 5 分钟 |
| 数据完整性 | 100% 校验通过 |
| 服务健康检查 | 全部通过 |

---

## 备份监控告警

```yaml
# infra/monitoring/alerts/backup-alerts.yaml
- alert: PostgresBackupMissing
  expr: |
    (time() - postgres_backup_last_success_timestamp) > 86400
  for: 30m
  labels:
    severity: critical
  annotations:
    summary: "PostgreSQL 备份超过24小时未成功执行"

- alert: WALArchiveLagging
  expr: |
    postgres_wal_archive_pending_files > 100
  for: 15m
  labels:
    severity: warning
  annotations:
    summary: "WAL 归档积压超过100个文件，PITR 能力受损"
```
