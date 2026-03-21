# 本地开发环境搭建手册

**适用系统**: macOS 14+ / Ubuntu 22.04+
**预计时间**: 15–30 分钟（首次）

---

## 前置依赖安装

```bash
# 1. JDK 21（推荐 Eclipse Temurin）
# macOS（Homebrew）:
brew install --cask temurin@21
# Ubuntu:
sudo apt install -y wget apt-transport-https
wget -qO - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo apt-key add -
echo "deb https://packages.adoptium.net/artifactory/deb $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/adoptium.list
sudo apt update && sudo apt install -y temurin-21-jdk

# 2. 验证版本（需要 Java >= 21）
java -version
javac -version

# 3. Maven 3.9+
# macOS:
brew install maven
# Ubuntu:
sudo apt install -y maven

# 4. 验证 Maven
mvn --version

# 5. Docker Desktop（需要 v4.20+）
# macOS: https://www.docker.com/products/docker-desktop/
# Ubuntu:
sudo apt install docker.io docker-compose-plugin
```

---

## 克隆与初始化

```bash
# 克隆仓库
git clone https://github.com/your-org/eags.git
cd eags

# 复制环境变量配置
cp infra/docker/.env.example infra/docker/.env

# 查看并按需修改 .env 中的配置
cat infra/docker/.env
```

---

## 启动基础设施（Docker Compose）

```bash
# 启动所有基础服务（PostgreSQL、Redis、Kafka、Jaeger、Grafana）
docker compose -f infra/docker/docker-compose.dev.yml up -d

# 验证服务启动状态（所有 Status 应为 healthy）
docker compose -f infra/docker/docker-compose.dev.yml ps

# 预期输出：
# NAME                    STATUS
# eags-postgres           Up (healthy)
# eags-redis              Up (healthy)
# eags-kafka              Up (healthy)
# eags-zookeeper          Up (healthy)
# eags-jaeger             Up
# eags-prometheus         Up
# eags-grafana            Up
```

**服务访问地址**：

| 服务 | URL | 账号/密码 |
|------|-----|---------|
| Jaeger UI | http://localhost:16686 | - |
| Grafana | http://localhost:3000 | admin / eags-dev |
| Prometheus | http://localhost:9090 | - |
| Kafka UI | http://localhost:8080 | - |

---

## 运行数据库迁移

数据库迁移由 **Flyway** 管理，Spring Boot 启动时自动执行。也可以手动触发：

```bash
# 迁移单个服务的数据库（以 asset-registry 为例）
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/eags_asset_registry"
mvn -pl svc-asset-registry flyway:migrate

# 验证迁移状态
mvn -pl svc-asset-registry flyway:info
```

---

## 启动各微服务

### 方式一：全部编译后分别启动

```bash
# 编译整个 workspace
mvn --no-transfer-progress package -DskipTests

# 分别启动（多终端）
mvn -pl svc-api-gateway      spring-boot:run &
mvn -pl svc-identity         spring-boot:run &
mvn -pl svc-asset-registry   spring-boot:run &
mvn -pl svc-governance-review spring-boot:run &
mvn -pl svc-compliance-engine spring-boot:run &
mvn -pl svc-lifecycle-mgmt   spring-boot:run &
mvn -pl svc-notification-hub spring-boot:run &
```

### 方式二：Spring Boot DevTools 热重载（开发推荐）

在 `pom.xml` 已配置 `spring-boot-devtools` 时，`spring-boot:run` 会自动监听类变更并重启。

```bash
# 以 asset-registry 为例
mvn -pl svc-asset-registry spring-boot:run
```

### 方式三：仅启动单个服务

```bash
# 只开发 compliance-engine 时
docker compose -f infra/docker/docker-compose.dev.yml up -d
mvn -pl svc-compliance-engine spring-boot:run
```

---

## 验证本地环境

```bash
# 1. 健康检查
curl http://localhost:8000/actuator/health  # API Gateway
curl http://localhost:8001/actuator/health  # Asset Registry

# 2. 获取开发用 JWT（使用 dev 账号）
TOKEN=$(curl -s -X POST http://localhost:8010/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email":"dev@eags.local","password":"dev-password"}' \
  | jq -r '.access_token')

# 3. 注册一个测试资产
curl -X POST http://localhost:8000/api/v1/assets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "test-service",
    "assetType": "SERVICE",
    "ownerTeam": "dev-team",
    "techStack": []
  }'

# 预期返回 201 Created 及资产 ID
```

---

## 运行测试

```bash
# 单元测试
mvn --no-transfer-progress test

# 集成测试（需要 Docker 运行中）
mvn --no-transfer-progress verify

# 单个服务的测试
mvn -pl svc-asset-registry test

# 代码质量检查
mvn --no-transfer-progress checkstyle:check
```

---

## 常见问题

### 问题：`docker compose up` 后 Kafka 一直重启

```bash
# 清理 Kafka 数据卷重新初始化
docker compose -f infra/docker/docker-compose.dev.yml down -v
docker compose -f infra/docker/docker-compose.dev.yml up -d
```

### 问题：端口冲突

```bash
# 查找占用端口的进程
lsof -i :5432  # PostgreSQL
lsof -i :6379  # Redis
lsof -i :9092  # Kafka

# 修改 infra/docker/.env 中的端口映射
```

---

## 开发工作流建议

```bash
# 每日开始工作前
git pull --rebase origin main
docker compose -f infra/docker/docker-compose.dev.yml up -d
mvn --no-transfer-progress compile  # 确认无编译错误

# 提交前
mvn --no-transfer-progress checkstyle:check  # 格式/代码风格
mvn --no-transfer-progress verify            # 全量测试
```
