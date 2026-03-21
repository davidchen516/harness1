# CLAUDE.md — 项目导航地图

# 企业架构治理系统 (Enterprise Architecture Governance System)

> **本文件是整个 repo 的导航入口**。所有 AI Agent、开发者、架构师在开始任何任务前应首先阅读本文件，了解文档体系的布局与约定。

---

## 项目概述

**EAGS**（Enterprise Architecture Governance System）是一套基于 **Java 21 + Spring Boot 3** 构建的后端微服务系统，用于企业级架构资产的注册、评审、合规治理和生命周期管理。

| 属性     | 值                                                                          |
| -------- | --------------------------------------------------------------------------- |
| 技术栈   | Java 21, Spring Boot 3.3, Spring Data JPA, PostgreSQL 16, Redis 7, Kafka    |
| 架构风格 | 微服务 + 事件驱动 + CQRS/ES                                                  |
| 部署平台 | Kubernetes (Helm Chart)                                                     |
| API 规范 | OpenAPI 3.1 / gRPC (内部服务间)                                              |

---

## 文档目录索引

### 📐 架构设计 `docs/architecture/`

| 文件                                                                     | 说明                                         |
| ------------------------------------------------------------------------ | -------------------------------------------- |
| [system-overview.md](docs/architecture/system-overview.md)               | 系统整体架构图、技术选型、质量属性           |
| [microservices-topology.md](docs/architecture/microservices-topology.md) | 微服务拓扑、服务边界与通信矩阵               |
| [data-architecture.md](docs/architecture/data-architecture.md)           | 数据模型、数据库分片策略、CQRS 读写分离      |
| [security-architecture.md](docs/architecture/security-architecture.md)   | 认证授权、零信任网络、加密策略               |
| [observability.md](docs/architecture/observability.md)                   | 可观测性：Tracing / Metrics / Logging 三支柱 |

### 🏢 业务域详细文档 `docs/domains/`

| 文件                                                      | 说明                                               |
| --------------------------------------------------------- | -------------------------------------------------- |
| [asset-registry.md](docs/domains/asset-registry.md)       | 架构资产注册域：服务、组件、数据流的注册与版本管理 |
| [governance-review.md](docs/domains/governance-review.md) | 治理评审域：RFC 流程、架构决策记录（ADR）工作流    |
| [compliance-engine.md](docs/domains/compliance-engine.md) | 合规引擎域：策略定义、合规扫描、偏差检测           |
| [lifecycle-mgmt.md](docs/domains/lifecycle-mgmt.md)       | 生命周期管理域：弃用流程、迁移追踪、技术债管理     |
| [notification-hub.md](docs/domains/notification-hub.md)   | 通知中枢域：事件订阅、消息路由、多渠道推送         |

### 📋 执行计划 `docs/plans/`

| 文件                                              | 说明                                       |
| ------------------------------------------------- | ------------------------------------------ |
| [roadmap.md](docs/plans/roadmap.md)               | 版本路线图：v1.0 → v2.0 里程碑与特性清单   |
| [phase-1-mvp.md](docs/plans/phase-1-mvp.md)       | MVP 阶段执行计划（Sprint 1–6）详细任务分解 |
| [phase-2-scale.md](docs/plans/phase-2-scale.md)   | 扩展阶段执行计划：高可用、多租户、联邦架构 |
| [migration-plan.md](docs/plans/migration-plan.md) | 从单体迁移到微服务的渐进式迁移方案         |

### 📄 产品规格 `docs/specs/`

| 文件                                                  | 说明                                          |
| ----------------------------------------------------- | --------------------------------------------- |
| [api-spec.md](docs/specs/api-spec.md)                 | REST API 完整规格：端点定义、请求/响应 Schema |
| [event-schema.md](docs/specs/event-schema.md)         | 领域事件 Schema：Kafka Topic 定义与消息格式   |
| [auth-spec.md](docs/specs/auth-spec.md)               | 认证授权规格：JWT、RBAC、Scope 定义           |
| [integration-spec.md](docs/specs/integration-spec.md) | 外部系统集成规格：CMDB、ITSM、CI/CD 集成接口  |

### 📚 操作手册 `docs/runbooks/`

| 文件                                                       | 说明                                            |
| ---------------------------------------------------------- | ----------------------------------------------- |
| [local-dev-setup.md](docs/runbooks/local-dev-setup.md)     | 本地开发环境搭建：Docker Compose、数据库迁移    |
| [deployment.md](docs/runbooks/deployment.md)               | 生产部署手册：Helm Chart、K8s 配置、滚动升级    |
| [incident-response.md](docs/runbooks/incident-response.md) | 故障响应手册：告警分级、排查流程、升级路径      |
| [backup-recovery.md](docs/runbooks/backup-recovery.md)     | 备份与恢复：数据库快照、WAL 归档、灾难恢复 演练 |

---

## 微服务一览

```
eags/
├── svc-asset-registry/       # 架构资产注册服务
│   └── src/main/java/com/eags/assetregistry/
├── svc-governance-review/    # 治理评审服务
│   └── src/main/java/com/eags/governancereview/
├── svc-compliance-engine/    # 合规引擎服务
│   └── src/main/java/com/eags/complianceengine/
├── svc-lifecycle-mgmt/       # 生命周期管理服务
│   └── src/main/java/com/eags/lifecyclemgmt/
├── svc-notification-hub/     # 通知中枢服务
│   └── src/main/java/com/eags/notificationhub/
├── svc-api-gateway/          # API 网关 (Spring Cloud Gateway)
│   └── src/main/java/com/eags/apigateway/
├── svc-identity/             # 身份认证服务 (JWT/OIDC)
│   └── src/main/java/com/eags/identity/
├── shared/
│   ├── domain-events/        # 共享领域事件定义 (Protobuf)
│   ├── common-middleware/    # Spring 公共中间件
│   └── db-migrations/        # 共享数据库迁移脚本 (Flyway)
└── infra/
    ├── helm/                 # Helm Charts
    ├── terraform/            # 基础设施即代码
    └── docker/               # Dockerfile & Compose
```

---

## Agent 工作约定

1. **修改代码前**：先查阅对应业务域的 `docs/domains/` 文档，理解领域模型边界。
2. **新增服务前**：必须在 `docs/plans/` 创建或更新执行计划，并记录架构决策（ADR）。
3. **API 变更**：同步更新 `docs/specs/api-spec.md`，遵循向后兼容原则。
4. **生产变更**：严格按 `docs/runbooks/deployment.md` 执行，变更前在 staging 验证。
5. **事件 Schema 变更**：需通知下游消费服务，参考 `docs/specs/event-schema.md` 版本策略。

---

## 快速开始

```bash
# 克隆并初始化
git clone <repo-url> && cd eags

# 启动本地开发环境
docker compose -f infra/docker/docker-compose.dev.yml up -d

# 运行数据库迁移（Flyway，由 Spring Boot 自动执行）
mvn -pl shared/db-migrations flyway:migrate

# 启动单个服务（以 asset-registry 为例）
mvn -pl svc-asset-registry spring-boot:run

# 运行所有测试
mvn --no-transfer-progress verify
```

> 详细步骤见 [docs/runbooks/local-dev-setup.md](docs/runbooks/local-dev-setup.md)
