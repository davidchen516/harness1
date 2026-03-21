# 可观测性设计

**文档版本**: v1.0  
**三支柱**: Tracing + Metrics + Logging

---

## 1. 链路追踪（Distributed Tracing）

使用 **OpenTelemetry** + **Jaeger** 实现全链路追踪。

### 1.1 初始化

```rust
// shared/common-middleware/src/telemetry.rs
use opentelemetry::global;
use opentelemetry_otlp::WithExportConfig;
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt};

pub fn init_telemetry(service_name: &str, otlp_endpoint: &str) {
    let tracer = opentelemetry_otlp::new_pipeline()
        .tracing()
        .with_exporter(
            opentelemetry_otlp::new_exporter()
                .tonic()
                .with_endpoint(otlp_endpoint),
        )
        .install_batch(opentelemetry_sdk::runtime::Tokio)
        .expect("Failed to initialize tracer");

    let telemetry_layer = tracing_opentelemetry::layer().with_tracer(tracer);

    tracing_subscriber::registry()
        .with(tracing_subscriber::EnvFilter::from_default_env())
        .with(tracing_subscriber::fmt::layer().json())
        .with(telemetry_layer)
        .init();
}
```

### 1.2 Span 注入

```rust
use tracing::{instrument, info_span, Instrument};

// 自动追踪函数调用
#[instrument(skip(repo), fields(asset_id = %id))]
pub async fn get_asset(
    repo: &AssetRepository, 
    id: Uuid
) -> Result<Asset, AppError> {
    let asset = repo.find_by_id(id)
        .instrument(info_span!("db.query"))
        .await?;
    Ok(asset)
}
```

---

## 2. 指标监控（Metrics）

使用 **Prometheus** + **Grafana** 收集和可视化指标。

### 2.1 核心指标定义

```rust
// shared/common-middleware/src/metrics.rs
use prometheus::{
    register_histogram_vec, register_counter_vec, 
    register_gauge_vec, HistogramVec, CounterVec, GaugeVec
};
use once_cell::sync::Lazy;

pub static HTTP_REQUEST_DURATION: Lazy<HistogramVec> = Lazy::new(|| {
    register_histogram_vec!(
        "http_request_duration_seconds",
        "HTTP request duration in seconds",
        &["method", "route", "status_code"],
        vec![0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
    ).unwrap()
});

pub static DOMAIN_EVENTS_TOTAL: Lazy<CounterVec> = Lazy::new(|| {
    register_counter_vec!(
        "domain_events_total",
        "Total number of domain events published",
        &["service", "event_type"]
    ).unwrap()
});

pub static ACTIVE_CONNECTIONS: Lazy<GaugeVec> = Lazy::new(|| {
    register_gauge_vec!(
        "active_db_connections",
        "Number of active database connections",
        &["service"]
    ).unwrap()
});
```

### 2.2 指标中间件

```rust
pub async fn metrics_middleware(req: Request, next: Next) -> Response {
    let method = req.method().to_string();
    let path = req.uri().path().to_string();
    let start = std::time::Instant::now();
    
    let response = next.run(req).await;
    
    let duration = start.elapsed().as_secs_f64();
    let status = response.status().as_u16().to_string();
    
    HTTP_REQUEST_DURATION
        .with_label_values(&[&method, &path, &status])
        .observe(duration);
    
    response
}
```

---

## 3. 结构化日志（Structured Logging）

所有日志输出 **JSON 格式**，便于 ELK Stack 解析。

### 3.1 日志字段规范

```json
{
  "timestamp": "2024-01-15T10:30:00.123Z",
  "level": "INFO",
  "target": "svc_asset_registry::handlers::asset",
  "message": "Asset created successfully",
  "service": "asset-registry",
  "trace_id": "a1b2c3d4e5f6",
  "span_id": "1234567890abcdef",
  "asset_id": "018d5f8a-1234-7890-abcd-ef1234567890",
  "owner_team": "platform-team",
  "duration_ms": 45
}
```

### 3.2 日志级别规范

| 级别 | 使用场景 |
|------|---------|
| `ERROR` | 需要立即关注的系统错误、数据丢失风险 |
| `WARN` | 可恢复的异常、降级、重试 |
| `INFO` | 关键业务操作（创建资产、审批 RFC、触发合规扫描） |
| `DEBUG` | 开发调试信息，生产禁用 |
| `TRACE` | 详细内部状态，仅本地使用 |

---

## 4. 告警规则（AlertManager）

```yaml
# infra/monitoring/alerts/eags-alerts.yaml
groups:
  - name: eags.slo
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_request_duration_seconds_count{status_code=~"5.."}[5m]))
          / sum(rate(http_request_duration_seconds_count[5m])) > 0.01
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Error rate exceeds 1% SLO"

      - alert: SlowResponseTime
        expr: |
          histogram_quantile(0.99, 
            rate(http_request_duration_seconds_bucket[5m])
          ) > 0.2
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "P99 latency exceeds 200ms target"

      - alert: KafkaConsumerLag
        expr: kafka_consumer_group_lag > 10000
        for: 15m
        labels:
          severity: warning
```

---

## 5. Grafana 仪表盘

预置仪表盘列表（存储于 `infra/monitoring/dashboards/`）：

| 仪表盘 | 说明 |
|-------|------|
| `eags-overview.json` | 系统整体健康、RPS、错误率、延迟 |
| `eags-services.json` | 各微服务独立指标对比 |
| `eags-kafka.json` | Kafka 消费延迟、吞吐量、分区状态 |
| `eags-database.json` | PostgreSQL 连接池、查询时间、锁等待 |
| `eags-business.json` | 业务指标：资产增长、RFC 审批率、合规分数 |
