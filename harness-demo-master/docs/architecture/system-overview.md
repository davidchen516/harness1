# 系统整体架构设计

**文档版本**: v1.0  
**最后更新**: 2025-01  
**负责人**: 架构委员会

---

## 1. 系统定位与目标

EAGS（Enterprise Architecture Governance System）是面向大型企业的架构治理平台，核心目标：

- **可见性**：统一注册和追踪所有架构资产（服务、数据库、消息队列、外部依赖）
- **治理性**：标准化架构评审流程，强制执行架构决策记录（ADR）
- **合规性**：自动化合规检查，检测技术栈偏差和安全策略违规
- **可演进性**：追踪技术债、管理弃用路径，驱动有序的架构演进

---

## 2. 质量属性目标（QAR）

| 质量属性 | 目标 | 度量方式 |
|---------|------|---------|
| 可用性 | 99.9% SLA | 月度停机时间 < 43.8 分钟 |
| 响应时间 | P99 < 200ms（读）| Prometheus histogram |
| 吞吐量 | 5,000 RPS 峰值 | 负载测试基准 |
| 数据一致性 | 最终一致（事件源） | 事件重放验证 |
| 安全性 | OWASP Top 10 全覆盖 | 季度安全审计 |

---

## 3. 架构全景图

```
┌────────────────────────────────────────────────────────────────────────┐
│                          客户端层                                        │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────────────┐ │
│  │  Web UI     │  │  CLI Tool    │  │  第三方系统 (CMDB/ITSM/CI-CD)  │ │
│  └──────┬──────┘  └──────┬───────┘  └──────────────┬─────────────────┘ │
└─────────┼────────────────┼───────────────────────────┼──────────────────┘
          │                │                           │
          ▼                ▼                           ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     API 网关层 (svc-api-gateway)                         │
│     Spring Cloud Gateway                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────────────────┐│
│  │ 限流     │  │ 认证鉴权  │  │ 路由     │  │ 请求日志 / Tracing      ││
│  └──────────┘  └──────────┘  └──────────┘  └─────────────────────────┘│
└──────────────────────────────┬──────────────────────────────────────────┘
                               │ HTTP/gRPC
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│ svc-asset-       │ │ svc-governance-  │ │ svc-compliance-  │
│ registry         │ │ review           │ │ engine           │
│ :8001            │ │ :8002            │ │ :8003            │
└────────┬─────────┘ └────────┬─────────┘ └────────┬─────────┘
         │                    │                    │
         └──────────┬─────────┘                    │
                    │                              │
          ┌─────────▼─────────┐         ┌──────────▼────────┐
          │ svc-lifecycle-    │         │ svc-notification- │
          │ mgmt  :8004       │         │ hub   :8005       │
          └─────────┬─────────┘         └──────────┬────────┘
                    │                              │
          ┌─────────┴──────────────────────────────┘
          │
          ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         基础设施层                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────┐  ┌────────────────┐ │
│  │ PostgreSQL  │  │    Redis    │  │  Kafka   │  │ Elasticsearch  │ │
│  │ (主存储)    │  │ (缓存/会话) │  │ (事件总线)│  │ (搜索/审计日志)│ │
│  └─────────────┘  └─────────────┘  └──────────┘  └────────────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 4. 技术选型决策

### 4.1 Java 21 + Spring Boot 3

**选择理由**：
- 虚拟线程（Project Loom）：零改造获得高并发能力，无需响应式编程范式
- 成熟生态：Spring Data JPA、Spring Kafka、Spring Data Redis 开箱即用
- 类型安全：强类型领域模型，编译期捕获业务逻辑错误
- 可观测性：Micrometer + OpenTelemetry 自动埋点

**核心依赖栈（pom.xml 摘要）**：
```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.3.5</version>
</parent>

<!-- Web + JPA + Validation -->
<dependency>spring-boot-starter-web</dependency>
<dependency>spring-boot-starter-data-jpa</dependency>
<dependency>spring-boot-starter-validation</dependency>
<!-- Redis / Kafka / Elasticsearch -->
<dependency>spring-boot-starter-data-redis</dependency>
<dependency>spring-kafka</dependency>
<dependency>spring-data-elasticsearch</dependency>
<!-- Observability -->
<dependency>spring-boot-starter-actuator</dependency>
```

### 4.2 数据存储

| 存储 | 用途 | 选型理由 |
|------|------|---------|
| PostgreSQL 16 | 主数据存储、事件溯源 | JSONB、行级安全、逻辑复制 |
| Redis 7 | 分布式缓存、会话、分布式锁 | 低延迟、Lua 脚本事务 |
| Kafka 3.6 | 领域事件总线、CDC | 持久化消息、回放能力 |
| Elasticsearch 8 | 全文搜索、审计日志 | 复杂查询、Kibana 可视化 |

### 4.3 服务间通信

- **同步调用**：gRPC（内部服务）、REST（外部 API）
- **异步事件**：Kafka Topic，每个域独立 Consumer Group
- **服务发现**：Kubernetes Service + CoreDNS

---

## 5. 架构约束与决策记录

### ADR-001：采用 CQRS + 事件溯源

**决策**：读写操作走不同路径，使用 Event Store 作为单一事实来源。
**理由**：治理数据需要完整审计历史；合规查询模式与写入模式差异显著。
**权衡**：最终一致性；增加实现复杂度。

### ADR-002：Maven Multi-Module 单仓库

**决策**：所有微服务在同一 Git 仓库，Maven multi-module 管理。
**理由**：共享类型（父 POM 依赖管理）、统一 CI/CD、跨服务重构安全。
**权衡**：仓库体积增长；需要精细的权限管控。

### ADR-003：API 网关使用 Spring Cloud Gateway

**决策**：基于 Spring Cloud Gateway 构建 API 网关，而非引入 Kong/APISIX。
**理由**：与 Spring 生态深度集成；Java 原生路由过滤器；统一可观测性。
**权衡**：需自行维护限流（Resilience4j）、熔断逻辑。

---

## 6. 非功能性需求

### 6.1 可扩展性

- 每个微服务独立水平扩展
- 数据库读副本分担查询压力
- Kafka 分区数随负载动态调整

### 6.2 安全性

- 服务间 mTLS（证书由 cert-manager 管理）
- 数据库密码通过 Vault 动态注入
- 敏感字段（Token、密钥）在传输和存储时加密

### 6.3 可维护性

- 统一异常体系（`@ControllerAdvice` + 自定义 `ErrorCode`）
- OpenTelemetry 标准链路追踪（Micrometer Tracing）
- Structured JSON 日志（Logback + logstash-logback-encoder）
