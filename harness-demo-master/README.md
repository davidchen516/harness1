# EAGS 使用说明

企业架构治理系统（Enterprise Architecture Governance System, EAGS）是一个基于 Java 21 + Spring Boot 3 的后端治理平台，核心目标是支持企业级架构资产注册、治理评审、合规检测与生命周期管理。

## 项目定位

- **项目类型**: 企业级后端治理平台
- **技术栈**: Java 21, Spring Boot 3, Spring Data JPA, PostgreSQL, Redis, Kafka
- **架构风格**: 微服务 + 事件驱动 + CQRS/ES
- **文档入口**: `CLAUDE.md`（全局导航），`docs/`（架构与执行手册）

## 仓库导航

- `docs/architecture/`: 系统架构与技术选型
- `docs/domains/`: 业务域边界与职责模型
- `docs/specs/`: API、事件、认证与集成规格
- `docs/plans/`: roadmap 与阶段执行计划
- `docs/runbooks/`: 本地开发、部署、故障响应等操作手册
- `skills/eags-maintainer/`: issue 驱动的执行技能与参考流程
- `.github/ISSUE_TEMPLATE/`: issue 标准模板（bug/feature/custom）

## 推荐工作流（三步法）

### 第一步：校准设计文档与计划

先做文档基线评审，确认“架构设计、业务域、规格、计划”一致。

建议阅读顺序：

1. `docs/architecture/`
2. `docs/domains/`
3. `docs/specs/`
4. `docs/plans/`

输出结果建议包括：

- 当前版本边界（做什么、不做什么）
- 关键约束（安全、性能、兼容性）
- 需要落地的能力清单（按阶段）

### 第二步：从 plans 拆解 GitHub issues

基于 `docs/plans/` 的阶段目标，拆成可交付 issue，并按模板规范填写。

执行建议：

- 使用 `.github/ISSUE_TEMPLATE/` 对应模板创建 issue
- 每个 issue 明确：
  - 背景与目标
  - 验收标准（可测试）
  - 依赖关系与阻塞项
  - 对文档的影响范围
- 为 issue 打标签（建议）：
  - `type:*`（bug/feature/refactor/docs）
  - `priority:*`（p0/p1/p2）
  - `domain:*`（asset-registry/governance-review/compliance-engine/lifecycle-mgmt/notification-hub）

### 第三步：安装并执行维护技能处理 issues

将 `skills/eags-maintainer` 安装到你的 Agent 环境（如 Claude Code、OpenCode Codex）后，按 issue 驱动执行。

标准闭环：

1. 选择 issue 并标记状态（in progress）
2. 实现最小可交付改动
3. 运行验证命令（checkstyle / test）
4. 提交 PR 并关联 issue
5. 合并后关闭 issue，并记录结果

## 快速开始（本地开发基线）

以下命令来自 `docs/runbooks/local-dev-setup.md`，用于快速验证本地环境可用性。

```bash
# 1) 安装基础工具
# macOS: brew install temurin@21 maven
# Ubuntu: apt install openjdk-21-jdk maven

java -version   # 需要 Java 21+
mvn --version

# 2) 启动本地依赖
docker compose -f infra/docker/docker-compose.dev.yml up -d

# 3) 运行测试基线
mvn --no-transfer-progress checkstyle:check
mvn --no-transfer-progress verify
```

如需完整环境搭建、迁移和服务启动步骤，请阅读：

- `docs/runbooks/local-dev-setup.md`

## 变更同步约定（必须遵守）

- **API 变更**: 同步更新 `docs/specs/api-spec.md`
- **事件 Schema 变更**: 同步更新 `docs/specs/event-schema.md`
- **认证授权变更**: 同步更新 `docs/specs/auth-spec.md`
- **外部集成变更**: 同步更新 `docs/specs/integration-spec.md`
- **部署流程变更**: 同步更新 `docs/runbooks/deployment.md`

在提交 PR 前，确保代码、issue、文档三者一致。
