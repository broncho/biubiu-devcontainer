# biubiu-devcontainer

基于 Docker Compose 的本地开发依赖环境，通过 `.env` 中的 `COMPOSE_PROFILES` 按需启停服务。

## 支持的服务

| 服务 | Profile | 用途 | 宿主机端口 |
|------|---------|------|------------|
| Nacos | `nacos` | 注册中心 / 配置中心 | `8848`（API）、`9848`、`8080`（控制台） |
| Redis Stack | `redis` | 缓存（含 RedisInsight） | `6379`、`8001`（Insight） |
| MySQL | `mysql` | 关系型数据库 | `3306` |
| EMQX | `emqx` | MQTT 消息中间件 | `1883`、`8083`、`8084`、`8883`、`18083`（Dashboard） |
| DBX | `dbx` | DBX 服务 | `4224` |
| TDengine | `tdb` | 时序数据库 | `6030`、`6041`、`6043`、`6060`、`6044-6049`、`6050`、`6055` |
| TimescaleDB | `timescaledb` | PostgreSQL 时序扩展 | `5432` |
| RabbitMQ | `rabbitmq` | AMQP 消息队列（含 Management） | `5672`、`15672`（管理控制台） |

### 默认访问信息

| 服务 | 地址 / 账号 |
|------|-------------|
| Nacos | 控制台 http://127.0.0.1:8080 ，`nacos` / `nacos` |
| Redis | `127.0.0.1:6379`，密码见 `REDIS_ARGS`（默认 `redis`）；Insight http://127.0.0.1:8001 |
| MySQL | `127.0.0.1:3306`，root 密码见 `MYSQL_ROOT_PASSWORD`；业务库/用户/密码默认均为 `biubiu` |
| EMQX | MQTT `127.0.0.1:1883`；Dashboard http://127.0.0.1:18083 ，`admin` / `public` |
| DBX | `127.0.0.1:4224` |
| TDengine | Native `6030` / REST `6041`，`root` / `taosdata` |
| TimescaleDB | `127.0.0.1:5432`，`postgres` / `postgres`，库 `tsdb` |
| RabbitMQ | AMQP `127.0.0.1:5672`；管理控制台 http://127.0.0.1:15672 ，`biubiu` / `biubiu`，vhost `/` |

完整变量见 `.env.example`。

---

## 使用说明

### 前置要求

- Docker Desktop 或 Docker Engine
- Docker Compose v2（`docker compose`）

### 快速启动

```bash
cp .env.example .env
# 编辑 COMPOSE_PROFILES，按需启停（逗号分隔，勿加空格）
docker compose up -d
docker compose ps
```

`COMPOSE_PROFILES` 示例：

```env
# 全部
COMPOSE_PROFILES=nacos,redis,mysql,emqx,dbx,tdb,timescaledb,rabbitmq

# 仅部分
COMPOSE_PROFILES=nacos,redis,mysql
```

### 常用命令

```bash
docker compose up -d
docker compose --profile redis --profile mysql up -d   # 临时覆盖 .env 中的 profiles
docker compose stop
docker compose down                                    # 删容器，保留 data/
docker compose logs -f redis
docker compose restart mysql
```

### 目录约定

```
biubiu-devcontainer/
├── .env                 # 本地配置（勿提交）
├── .env.example         # 环境变量模板
├── docker-compose.yml
├── conf/<服务>/         # 配置
└── data/<服务>/         # 数据与日志（gitignore）
    ├── data/
    └── logs/
```

### 注意

- 修改 `COMPOSE_PROFILES` 后需 `down` 再 `up`，已运行服务不会自动停止。
- MySQL 的库名/用户等仅在**首次初始化** `data/mysql/data` 时生效。
- RabbitMQ 的默认用户、密码、vhost 仅在**首次初始化** `data/rabbitmq/data` 时生效。镜像标签使用 `4.4.1-management`（代理版本 4.4.1，并启用管理插件）。节点名依赖 `hostname: rabbitmq`，数据目录已持久化时不要改主机名。
- 自定义配置放入 `conf/<服务>/` 后，在 `docker-compose.yml` 中**按文件**挂载；勿将空目录挂到容器默认 `etc/conf` 路径。

---

## 新增服务规范

新增中间件时按下列步骤，保持与现有服务一致。

### 1. 命名与目录

| 项 | 约定 |
|----|------|
| Compose 服务名 / profile 名 | 小写短名，如 `redis`、`tdb` |
| `container_name` | 与服务名一致 |
| 配置目录 | `conf/<服务>/` |
| 数据 / 日志 | `data/<服务>/data`、`data/<服务>/logs` |

### 2. 在 `docker-compose.yml` 中声明

必备项：

- `profiles: ["<服务名>"]` — 必须挂 profile，禁止无 profile 的常驻服务
- `restart: unless-stopped`
- 版本与敏感项走环境变量，并提供合理默认值
- volumes：配置 → `./conf/<服务>/...`；数据/日志 → `./data/<服务>/...`
- ports：宿主机端口尽量用官方默认；冲突时只改左侧宿主机端口

模板示例：

```yaml
  foo:
    image: ${FOO_IMAGE:-example/foo}:${FOO_VERSION:-latest}
    container_name: foo
    profiles: ["foo"]
    restart: unless-stopped
    environment:
      - FOO_PASSWORD=${FOO_PASSWORD:-foo}
    volumes:
      # 自定义配置放入 conf/foo/ 后按文件挂载，勿挂空目录覆盖镜像默认 conf
      # - ./conf/foo/foo.conf:/etc/foo/foo.conf
      - ./data/foo/data:/var/lib/foo
      - ./data/foo/logs:/var/log/foo
    ports:
      - "9000:9000"
```

### 3. 在 `.env.example` 中登记

- 在文件头注释的「可选值」中追加 profile 名
- 增加该服务的镜像、版本、账号等变量（含注释）
- 不要提交真实 `.env`

### 4. 更新本文档

- 「支持的服务」表：补充 Profile、用途、端口
- 「默认访问信息」：补充连接方式与默认账号（若有）

### 5. 可选

- 在 `conf/<服务>/README.md` 说明如何放置自定义配置
- 需要健康检查时参考 `timescaledb` 的 `healthcheck` 写法
- 国内拉取慢的镜像可在 `.env.example` 中预留镜像加速地址注释

### 检查清单

- [ ] `profiles` 已配置，且名称与服务名一致
- [ ] `conf/`、`data/` 目录约定已落实
- [ ] 变量已写入 `.env.example`，compose 中有默认值
- [ ] README「支持的服务」与访问信息已更新
- [ ] 本地 `docker compose --profile <服务> up -d` 可正常启动
