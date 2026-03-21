# 生产部署手册

**目标环境**: Kubernetes 1.28+  
**工具**: Helm 3.14+, kubectl 1.28+  
**策略**: 滚动更新，零停机

---

## 部署前检查清单

在执行任何生产部署前，必须完成以下检查：

```
□ 变更已通过 RFC 评审并处于 APPROVED 状态
□ staging 环境部署验证通过（>30 分钟稳定运行）
□ 数据库迁移脚本已在 staging 验证
□ 回滚方案已准备并测试
□ 相关团队已收到变更通知（Slack #deployments 频道）
□ 监控告警已临时调整（避免部署期间误报）
□ 值班工程师已确认在线
```

---

## 镜像构建与发布

```bash
# CI/CD 自动触发（merge to main），也可手动执行

# 构建镜像（多阶段，最终镜像基于 distroless）
docker build \
  --build-arg SERVICE=svc-asset-registry \
  --build-arg GIT_SHA=$(git rev-parse --short HEAD) \
  -t registry.company.com/eags/svc-asset-registry:${VERSION} \
  -f infra/docker/Dockerfile.service \
  .

# 推送到私有镜像仓库
docker push registry.company.com/eags/svc-asset-registry:${VERSION}

# 验证镜像安全扫描（CI 中自动执行）
trivy image registry.company.com/eags/svc-asset-registry:${VERSION}
```

### Dockerfile（多阶段构建）

```dockerfile
# infra/docker/Dockerfile.service
ARG SERVICE

# ── Builder ──────────────────────────────────────────────
FROM rust:1.78-slim AS builder
WORKDIR /app

# 依赖缓存层（只有 Cargo.toml 变化时才重新下载）
COPY Cargo.toml Cargo.lock ./
COPY shared/ shared/
RUN cargo fetch

COPY ${SERVICE}/ ${SERVICE}/
ARG SERVICE
RUN cargo build --release -p ${SERVICE} \
    && mv target/release/${SERVICE} /app/service

# ── Runtime ──────────────────────────────────────────────
FROM gcr.io/distroless/cc-debian12
COPY --from=builder /app/service /service
EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["/service"]
```

---

## Helm 部署

### 首次安装

```bash
# 添加并更新 Helm 仓库
helm repo add eags https://helm.company.com/eags
helm repo update

# 安装到生产命名空间
helm install eags eags/eags-platform \
  --namespace eags-production \
  --create-namespace \
  --values infra/helm/values-production.yaml \
  --set global.imageTag=${VERSION} \
  --wait --timeout 10m
```

### 版本升级（Rolling Update）

```bash
# 升级前查看当前版本
helm list -n eags-production

# 执行升级（--atomic 确保失败时自动回滚）
helm upgrade eags eags/eags-platform \
  --namespace eags-production \
  --values infra/helm/values-production.yaml \
  --set global.imageTag=${NEW_VERSION} \
  --atomic \
  --timeout 15m \
  --cleanup-on-fail

# 验证升级后状态
kubectl rollout status deployment/eags-svc-asset-registry -n eags-production
kubectl get pods -n eags-production
```

### 数据库迁移（部署前执行）

```bash
# 使用 Kubernetes Job 执行数据库迁移
kubectl apply -f infra/k8s/jobs/db-migrate-${SERVICE}.yaml -n eags-production

# 等待迁移完成
kubectl wait --for=condition=complete \
  job/eags-db-migrate-asset-registry \
  -n eags-production \
  --timeout=300s

# 检查迁移日志
kubectl logs job/eags-db-migrate-asset-registry -n eags-production
```

---

## 部署验证

```bash
# 1. 检查所有 Pod 状态
kubectl get pods -n eags-production -l app.kubernetes.io/instance=eags

# 2. 健康检查
kubectl exec -n eags-production deploy/eags-svc-api-gateway \
  -- curl -s localhost:8080/health/ready | jq

# 3. 端到端冒烟测试
./scripts/smoke-test-production.sh

# 4. 查看关键指标（前5分钟）
# 在 Grafana EAGS Overview 仪表盘确认：
# - 错误率 < 0.1%
# - P99 延迟 < 200ms
# - 所有 Pod 就绪
```

---

## 回滚操作

### 快速回滚（Helm）

```bash
# 查看历史版本
helm history eags -n eags-production

# 回滚到上一个版本
helm rollback eags -n eags-production

# 回滚到指定版本号
helm rollback eags 5 -n eags-production

# 验证回滚完成
helm status eags -n eags-production
```

### 数据库迁移回滚

```bash
# 如果迁移包含破坏性变更，执行回滚迁移脚本
export DATABASE_URL="postgres://..."
sqlx migrate revert --source shared/db-migrations/svc-asset-registry

# 注意：仅 Down 迁移脚本存在时可执行
# 约定：所有迁移脚本必须提供对应的回滚脚本
```

---

## 生产配置（Helm Values）

```yaml
# infra/helm/values-production.yaml
global:
  imageRegistry: registry.company.com/eags
  imagePullPolicy: IfNotPresent
  environment: production

services:
  apiGateway:
    replicas: 3
    resources:
      requests: { cpu: "500m", memory: "512Mi" }
      limits:   { cpu: "1000m", memory: "1Gi" }
    hpa:
      enabled: true
      minReplicas: 3
      maxReplicas: 20
      targetCPU: 70

  assetRegistry:
    replicas: 2
    resources:
      requests: { cpu: "250m", memory: "256Mi" }
      limits:   { cpu: "500m", memory: "512Mi" }

  complianceEngine:
    replicas: 3            # CPU 密集型，多副本
    resources:
      requests: { cpu: "500m", memory: "512Mi" }
      limits:   { cpu: "2000m", memory: "1Gi" }

database:
  host: eags-postgres-rw.eags-production.svc.cluster.local
  readHost: eags-postgres-ro.eags-production.svc.cluster.local
  maxConnections: 20
  sslMode: require

kafka:
  brokers: "kafka-0.kafka:9092,kafka-1.kafka:9092,kafka-2.kafka:9092"
  securityProtocol: SASL_SSL

redis:
  host: eags-redis-master.eags-production.svc.cluster.local
  tls: true

ingress:
  enabled: true
  className: nginx
  hosts:
    - api.eags.company.com
  tls:
    - secretName: eags-tls-cert
      hosts: [api.eags.company.com]
```

---

## 部署后监控窗口

部署完成后，值班工程师需持续观察以下指标 **15 分钟**：

| 指标 | 告警阈值 | 观察方式 |
|------|---------|---------|
| HTTP 错误率（5xx）| > 0.1% | Grafana → EAGS Overview |
| P99 延迟 | > 300ms | Grafana → EAGS Overview |
| Kafka 消费延迟 | > 5000 条 | Grafana → EAGS Kafka |
| Pod 重启次数 | > 2 次 | `kubectl get pods` |
| 数据库连接池 | 使用率 > 80% | Grafana → EAGS Database |

如任何指标超过阈值，立即执行回滚并通知 #incidents 频道。
