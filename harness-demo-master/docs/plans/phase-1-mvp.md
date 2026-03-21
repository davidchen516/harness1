# MVP 阶段执行计划（v1.0 Foundation）

**版本**: Sprint 1–6（12 周）  
**开始日期**: 2025-01-06  
**预计交付**: 2025-03-28  
**负责人**: 工程负责人

---

## Sprint 1（第 1–2 周）：基础设施搭建

### 目标
建立 Maven Multi-Module Workspace、CI/CD 流水线、本地开发环境。

### 任务清单

| ID | 任务 | 负责人 | 故事点 | 状态 |
|----|------|-------|-------|------|
| S1-01 | 初始化 Maven Multi-Module，建立所有服务骨架 | 后端 | 3 | ⬜ |
| S1-02 | Docker Compose：PostgreSQL + Redis + Kafka | 基础设施 | 2 | ⬜ |
| S1-03 | 建立 GitHub Actions CI：checkstyle + test + build | DevOps | 3 | ⬜ |
| S1-04 | 共享库：`common-middleware`（日志、健康检查、指标） | 后端 | 5 | ⬜ |
| S1-05 | 数据库迁移框架（Flyway）+ 初始 schema | 后端 | 2 | ⬜ |
| S1-06 | OpenTelemetry 集成（Jaeger 本地）| 后端 | 3 | ⬜ |

**Sprint 1 验收条件**：`mvn --no-transfer-progress verify` 全绿；`docker compose up` 启动全栈环境。

---

## Sprint 2（第 3–4 周）：身份认证与 API 网关

### 目标
实现 JWT 认证、RBAC 授权、API 网关路由。

### 任务清单

| ID | 任务 | 故事点 |
|----|------|-------|
| S2-01 | `svc-identity`：JWT 签发与验证（Spring Security） | 8 |
| S2-02 | `svc-identity`：RBAC 角色和权限定义 | 5 |
| S2-03 | `svc-api-gateway`：路由代理（Spring Cloud Gateway）| 5 |
| S2-04 | 认证过滤器：JWT 校验 + Claims 注入 | 3 |
| S2-05 | 限流过滤器（RequestRateLimiter + Redis）| 3 |
| S2-06 | 集成测试：端到端认证流程 | 3 |

**Sprint 2 验收条件**：未认证请求返回 401；无权限操作返回 403；限流超出返回 429。

---

## Sprint 3（第 5–6 周）：资产注册服务

### 目标
完成 `svc-asset-registry` 的核心 CRUD 和事件发布。

### 任务清单

| ID | 任务 | 故事点 |
|----|------|-------|
| S3-01 | Asset 领域模型 + 数据库迁移 | 3 |
| S3-02 | Asset Repository（Spring Data JPA）| 5 |
| S3-03 | Asset Service（注册、更新、弃用）| 8 |
| S3-04 | REST API Handler（CRUD）| 5 |
| S3-05 | 事件溯源（domain_events 表写入）| 5 |
| S3-06 | Kafka 事件发布（Spring Kafka）| 5 |
| S3-07 | 依赖关系图 API | 5 |
| S3-08 | 变更历史 API | 3 |

**Sprint 3 验收条件**：资产 CRUD 全量集成测试通过；事件成功写入 Kafka。

---

## Sprint 4（第 7–8 周）：治理评审服务

### 目标
完成 `svc-governance-review`：RFC 工作流 + ADR 管理。

### 任务清单

| ID | 任务 | 故事点 |
|----|------|-------|
| S4-01 | RFC 领域模型 + 状态机 | 5 |
| S4-02 | RFC Repository + 数据库 Schema | 3 |
| S4-03 | RFC Service：提交、投票、状态转换 | 13 |
| S4-04 | REST API Handler（RFC CRUD + 工作流操作）| 8 |
| S4-05 | ADR 模型 + CRUD API | 5 |
| S4-06 | 邮件通知（评审人通知）| 5 |

**Sprint 4 验收条件**：完整 RFC 生命周期端到端测试通过（草稿→评审→批准）。

---

## Sprint 5（第 9–10 周）：合规引擎

### 目标
完成 `svc-compliance-engine`：策略管理 + 合规扫描。

### 任务清单

| ID | 任务 | 故事点 |
|----|------|-------|
| S5-01 | Policy 领域模型 + 数据库 Schema | 3 |
| S5-02 | 内置 10 条合规策略实现 | 13 |
| S5-03 | 合规扫描引擎（资产 → 策略评估 → 违规记录）| 13 |
| S5-04 | REST API（策略管理 + 扫描触发）| 5 |
| S5-05 | Kafka 消费：资产事件触发扫描 | 5 |
| S5-06 | 合规报告 API | 3 |

**Sprint 5 验收条件**：注册新资产自动触发合规扫描；违规记录正确生成。

---

## Sprint 6（第 11–12 周）：集成测试与生产就绪

### 目标
端到端集成测试、性能测试、文档完善、部署准备。

### 任务清单

| ID | 任务 | 故事点 |
|----|------|-------|
| S6-01 | 端到端集成测试套件 | 8 |
| S6-02 | 负载测试（k6）：目标 1000 RPS | 5 |
| S6-03 | OpenAPI 文档生成（springdoc-openapi）| 3 |
| S6-04 | 安全扫描（OWASP Dependency-Check + Trivy）| 3 |
| S6-05 | Helm Chart 初版 | 5 |
| S6-06 | Runbook 完善 | 3 |
| S6-07 | UAT（用户验收测试）| 5 |

**Sprint 6 验收条件**：所有 S1–S5 验收条件通过；P99 延迟 < 200ms；安全扫描无高危漏洞。

---

## 风险登记册

| 风险 | 概率 | 影响 | 缓解措施 |
|------|------|------|---------|
| Kafka 集成复杂度超预期 | 中 | 高 | S1 中先做 PoC |
| RBAC 需求变更 | 低 | 中 | 保持权限粒度可配置 |
| 合规规则引擎性能 | 中 | 中 | 规则并行执行 + 缓存 |
| 团队 Java/Spring 学习曲线 | 低 | 低 | 前 2 Sprint 加强代码审查 |
