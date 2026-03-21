# 故障响应手册

**版本**: v1.0  
**更新频率**: 每季度演练后更新  
**值班联系**: #eags-oncall (Slack)

---

## 告警分级

| 级别 | 定义 | 响应时间 | 通知方式 |
|------|------|---------|---------|
| **P0 - 灾难** | 完全不可用，数据丢失风险 | **5 分钟内** | 电话 + PagerDuty |
| **P1 - 严重** | 核心功能不可用，无降级 | **15 分钟内** | Slack + PagerDuty |
| **P2 - 重要** | 非核心功能受损，有降级 | **1 小时内** | Slack |
| **P3 - 轻微** | 轻微影响，不影响核心流程 | **次工作日** | Jira Ticket |

---

## P0/P1 故障响应流程

```
收到告警
   ↓
5min: 确认告警真实性（排除误报）
   ↓
10min: 初步定位（日志/监控）→ 广播到 #incidents
   ↓
15min: 决定是否回滚
   ↓
30min: 执行修复或回滚
   ↓
恢复后: 撰写 Postmortem（24小时内）
```

---

## 常见故障排查

### 场景一：API 响应 5xx 错误率飙升

```bash
# Step 1: 确认影响范围
kubectl get pods -n eags-production

# Step 2: 查看错误日志（最近100条）
kubectl logs -n eags-production \
  deploy/eags-svc-api-gateway \
  --since=10m | grep -E '"level":"ERROR"' | tail -100

# Step 3: 检查上游服务健康
for svc in asset-registry governance-review compliance-engine; do
  echo "=== $svc ==="
  kubectl exec -n eags-production deploy/eags-svc-api-gateway \
    -- curl -s http://eags-svc-${svc}:8080/health/ready
done

# Step 4: 检查数据库连接
kubectl exec -n eags-production deploy/eags-svc-asset-registry \
  -- curl -s localhost:8080/health/ready | jq '.checks.database'

# Step 5: 如果是特定服务故障，重启该服务
kubectl rollout restart deploy/eags-svc-asset-registry -n eags-production
kubectl rollout status deploy/eags-svc-asset-registry -n eags-production
```

### 场景二：Kafka 消费积压（Consumer Lag 过大）

```bash
# 查看所有 Consumer Group 的积压情况
kubectl exec -n eags-production eags-kafka-0 \
  -- kafka-consumer-groups.sh \
    --bootstrap-server localhost:9092 \
    --describe --all-groups

# 检查消费者是否还在运行
kubectl get pods -n eags-production | grep compliance

# 如果消费者 Pod 正常但不消费，检查是否有 Rebalance 卡住
kubectl logs -n eags-production \
  deploy/eags-svc-compliance-engine \
  --since=30m | grep -i "rebalance\|partition\|offset"

# 必要时重启消费者服务（会触发 Rebalance，消费积压）
kubectl rollout restart deploy/eags-svc-compliance-engine -n eags-production
```

### 场景三：数据库连接池耗尽

```bash
# 查看当前连接数
kubectl exec -n eags-production eags-postgres-0 \
  -- psql -U eags -c \
    "SELECT count(*), state, wait_event_type 
     FROM pg_stat_activity 
     GROUP BY state, wait_event_type 
     ORDER BY count DESC;"

# 查看长时间运行的查询
kubectl exec -n eags-production eags-postgres-0 \
  -- psql -U eags -c \
    "SELECT pid, now() - pg_stat_activity.query_start AS duration, query
     FROM pg_stat_activity
     WHERE state != 'idle'
       AND (now() - pg_stat_activity.query_start) > interval '30 seconds'
     ORDER BY duration DESC;"

# 终止超时查询（谨慎操作）
# kubectl exec ... -- psql -U eags -c "SELECT pg_terminate_backend(pid) WHERE pid = <pid>;"

# 临时增加连接池大小（需 Helm 配置变更后重部署）
kubectl set env deploy/eags-svc-asset-registry \
  DATABASE_MAX_CONNECTIONS=30 \
  -n eags-production
```

### 场景四：内存泄漏（OOMKilled）

```bash
# 检查 OOMKilled 的 Pod
kubectl get events -n eags-production | grep OOMKilled

# 查看内存使用趋势
kubectl top pods -n eags-production --sort-by=memory

# 临时增加内存限制（应急措施，需同步修复代码）
kubectl patch deploy eags-svc-compliance-engine \
  -n eags-production \
  --patch '{"spec":{"template":{"spec":{"containers":[{
    "name":"svc-compliance-engine",
    "resources":{"limits":{"memory":"2Gi"}}
  }]}}}}'
```

---

## 关键 Prometheus 查询

```promql
# 错误率（过去5分钟）
sum(rate(http_request_duration_seconds_count{status_code=~"5.."}[5m]))
/ sum(rate(http_request_duration_seconds_count[5m])) * 100

# P99 延迟
histogram_quantile(0.99, 
  rate(http_request_duration_seconds_bucket[5m])
)

# Kafka 消费积压
sum(kafka_consumer_group_lag) by (consumer_group, topic)

# 数据库连接池使用率
active_db_connections / 20 * 100
```

---

## 事后分析（Postmortem）模板

```markdown
## 故障摘要
- **发生时间**: 
- **恢复时间**: 
- **影响时长**: 
- **影响用户/功能**: 
- **根本原因**: 

## 时间线
| 时间 | 事件 |
|------|------|
| HH:MM | 收到告警 |
| HH:MM | 开始排查 |
| HH:MM | 定位原因 |
| HH:MM | 执行修复 |
| HH:MM | 确认恢复 |

## 根本原因分析（5 Whys）
1. 为什么故障发生？
2. 为什么...？
3. ...

## 改进措施
| 措施 | 负责人 | 截止日期 | 优先级 |
|------|-------|---------|-------|
| | | | |

## 经验教训
```

---

## 升级路径

| 情况 | 升级对象 |
|------|---------|
| P0 故障无法15分钟内恢复 | 立即通知工程 VP + CTO |
| 涉及数据丢失 | 通知数据安全团队 + 法务 |
| 影响超过 100 个用户 | 通知客户成功团队 |
| 需要数据库紧急维护 | 联系 DBA 团队（#dba-oncall）|
