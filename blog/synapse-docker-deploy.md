# Docker 部署 Synapse：轻松搭建私有化 Matrix 聊天服务器

![Docker 部署 Synapse：轻松搭建私有化 Matrix 聊天服务器](https://img.xuanyuan.cloud/docker/blog/synapse/synapse.webp)

*分类: Docker部署教程 | 标签: Synapse,Matrix,Docker,轩辕镜像,即时通讯,私有化部署,部署教程 | 发布时间: 2026-12-21 22:47:05*

> Synapse 是由 Element 维护的开源 Matrix homeserver（主服务器）实现，面向需要自托管聊天服务的团队与个人，用于管理用户账号、房间、消息历史与媒体文件，并通过 Matrix 开放协议与其他服务器联邦互通。本文将介绍如何通过 Docker Compose 快速部署 Synapse，搭建私有化 Matrix 即时通讯平台，帮助团队和个人更高效地管理聊天数据与成员账号，适合团队内部沟通、社区协作及需要接入 Matrix 网络等场景。

## Synapse 是什么

Synapse 是 Element 维护的开源 Matrix homeserver（主服务器）实现，也是 Matrix 协议的参考实现，使用 Python 编写，以 AGPL-3.0 许可发布。它负责托管用户账号、房间、消息历史和媒体文件，让客户端通过 Matrix Client-Server API 收发消息，并让不同服务器之间通过 Server-Server API 联邦互通；每个用户都会获得 `@用户名:服务器域名` 形式的 Matrix ID。

与 Slack、微信等由厂商集中托管账号和数据的即时通讯服务不同，Synapse 可以部署在自己的服务器上，聊天数据与媒体文件保存在本地，并且能与 Matrix 网络中的其他 homeserver 互通。与只提供聊天界面的方案不同，Synapse 是纯服务端，需要搭配 Element 等 Matrix 客户端使用；语音视频所需的 TURN 服务也不包含在镜像内，需要时另行部署 coturn 等组件。

## Synapse 能做什么

- **托管账号与房间**：在自有域名下创建用户、房间与空间，保存消息历史、成员关系与房间别名。
- **联邦互通**：通过 Matrix 协议与其他 homeserver 交换消息，加入跨服务器房间，与其他 Matrix 用户聊天。
- **加密房间支持**：配合 Element 等客户端启用端到端加密，服务器转发密文并管理设备密钥与密钥查询。
- **媒体与文件存储**：保存聊天中上传的图片、文件与缩略图，默认写入本地数据目录，可替换存储位置。
- **管理与扩展能力**：提供 Admin API 与注册用户脚本，支持通过应用服务桥接其他聊天网络，并可拆分工作进程扩展容量。

## 为什么要使用 Synapse

团队沟通和社区协作往往依赖第三方即时通讯服务，聊天记录、文件和成员关系都存放在服务商一侧。想自建聊天服务器时，可选方案要么功能封闭，要么难以与外部网络互通；自己从零实现一套兼容 Matrix 协议的服务端，成本更高。

Synapse 是 Matrix 协议生态中使用最广的服务端实现之一，Element 官方客户端也以它为主要对接对象。账号、房间、媒体存储、联邦通信和管理接口都在同一套服务里，部署后既能当团队内部聊天服务器用，也能接入 Matrix 网络与其他服务器互通。如果你希望聊天记录和文件留在自己服务器上，或者需要与 Matrix 社区互联、搭建机器人或桥接服务，Synapse 都是现成的选择；个人用户用单机部署也能满足小规模使用。只在局域网内使用时，不开放公网入口即可；要对公网提供访问和联邦互通，再准备域名与 HTTPS 反向代理。

## 使用 Docker 部署 Synapse

Synapse 官方提供了 Docker 镜像，把服务端程序、配置生成工具和运行依赖打包在容器中。部署前需要准备 Docker 运行环境，提前确定服务器域名（即 `server_name`，创建后不能更改），并准备 PostgreSQL 数据库；如果要对公网提供客户端访问和联邦互通，还需要域名解析与 HTTPS 反向代理。

接下来用 Docker Compose 部署 Synapse 与 PostgreSQL，先准备配置文件，再启动服务、创建管理员账号，最后用 Matrix 客户端登录并验证消息收发。

---

## 环境要求

本文以 **`matrixdotorg/synapse:v1.167.1`** 与 **`library/postgres:17.12-alpine`** 为部署版本，命令按 **Ubuntu 24.04** Linux 编写；使用 macOS 时，把正文的 `/www/wwwroot/synapse` 换成 `~/docker/synapse`。

| 项目     | 建议                                                                                       |
| ------ | ---------------------------------------------------------------------------------------- |
| 系统     | Linux（正文按 Ubuntu 24.04 书写）或 macOS                                                        |
| 架构     | 镜像提供 `linux/amd64`、`linux/arm64`                                                         |
| Docker | Docker Engine 与 Compose V2（`docker compose`）                                             |
| 内存     | 建议至少 2 GB 可用，随房间数量、联邦流量与媒体上传量增加                                                          |
| 磁盘     | 建议预留 5 GB 以上；两个镜像实测共占约 1 GB 磁盘（Synapse 467 MB、PostgreSQL 439 MB），另需数据库与媒体文件空间            |
| 端口     | 宿主机 **8008** → 容器 **8008**（Client-Server 与 Federation API 共用）；公网使用建议只经 443 反向代理访问        |
| 工作目录   | `/www/wwwroot/synapse`                                                                   |
| 数据库    | 配套 PostgreSQL **17.12**（Compose 网络内 `postgres:5432`，不发布宿主机端口）；Synapse 也支持 SQLite，仅建议测试使用 |
| 域名     | 预先确定的 `server_name`，例如 `matrix.example.com`，创建后不能修改                                      |
| 账号     | 无默认账号，部署后用 `register_new_matrix_user` 创建管理员                                              |

```bash
docker --version
docker compose version
```

Linux 未装 Docker 可使用轩辕镜像一键安装脚本：

```bash
bash <(wget -qO- https://get.xuanyuan.cloud/docker.sh)
```

备用地址：

```bash
bash <(wget -qO- https://get.xuanyuan.me/docker.sh)
```

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=synapse-docker-deploy)。

如果宿主机 **8008** 已被占用，把后文端口映射左侧改为空闲端口（例如 `18008:8008`），访问和反向代理配置也要同步使用新端口。**8008 是明文 HTTP 端口**，直接暴露到公网会明文传输登录密码与消息，生产环境应只监听本机并放在 HTTPS 反向代理之后，具体见「配置 HTTPS 反向代理」与「安全与生产建议」。

## 标签怎么选

### Synapse 标签

新部署使用 **`v1.167.1`**（2026-12-17 发布的最新稳定版，属于安全修复版本）。

| 标签         | 说明                                   | 用于本文命令 |
| ---------- | ------------------------------------ | ------ |
| `v1.167.1` | 当前最新稳定版，修复若干安全问题，官方建议尽快升级            | 是      |
| `v1.167.0` | 2026-12-08 发布的上一稳定版，建议升级到 `v1.167.1` | 否      |
| `latest`   | 目前指向 `v1.167.1`，会随发版移动               | 否      |
| `staging`  | 最新候选版或正式版，用于尝鲜和测试                    | 否      |
| `develop`  | `develop` 分支构建，属于未发布代码，可能不稳定         | 否      |

上游镜像标签带 `v` 前缀，具体版本应写成 `v1.167.1`，不是 `1.167.1`。`latest` 虽然当前与 `v1.167.1` 指向同一组平台镜像，但下一次发版就会移动，写进 Compose 后执行 `docker compose pull` 可能带来未评估的升级，因此本文命令统一使用 `v1.167.1`。Release 说明指出该版本修复了多个安全问题，开放联邦或存在不受信本地用户的服务器应尽快升级；完整标签与更新时间见 [标签列表](https://xuanyuan.cloud/r/matrixdotorg/synapse/tags?xy_from=synapse-docker-deploy)，版本变更见 [Release v1.167.1](https://github.com/element-hq/synapse/releases/tag/v1.167.1)。

### 配套 PostgreSQL 标签

配套数据库使用 Docker 官方 PostgreSQL 镜像 `library/postgres` 的 **`17.12-alpine`**，属于 17 大版本的具体小版本。`17-alpine`、`17`、`latest` 都会随上游更新改变指向，不写入本文命令；18 大版本不在本文验证范围内，因此也不写入命令。连接已有 PostgreSQL 时不需要部署这个配套服务，可以直接删除后文 `compose.yaml` 中的 `postgres` 服务，并把 `homeserver.yaml` 中的数据库地址改成已有实例。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=synapse-docker-deploy) **加速拉取** Synapse 与配套 PostgreSQL：

```bash
docker pull docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
docker pull docker.xuanyuan.run/library/postgres:17.12-alpine
```

Synapse 镜像的拉取输出：

```text
v1.167.1: Pulling from matrixdotorg/synapse
40748add9f4f: Pull complete
79c420e7edfd: Pull complete
0a69011ed158: Pull complete
3b257888febe: Pull complete
c088b11f575c: Pull complete
47192b9d6bf5: Pull complete
bbca2983332e: Pull complete
4f00dcb2322e: Pull complete
9c7035b94641: Pull complete
81fb470734d7: Pull complete
44136fa355b3: Download complete
e6181ed5ca39: Download complete
Digest: sha256:7349ce7195d8154b9aa1ba683cbae695d94b8eae172819bd3b372b94f2eb0550
Status: Downloaded newer image for docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
```

配套 PostgreSQL 镜像的拉取输出：

```text
17.12-alpine: Pulling from library/postgres
50fae9c942c2: Pull complete
eeddd9e6ccef: Pull complete
7246a447f5c5: Pull complete
da0a1c98e295: Pull complete
0acea3ff5eef: Pull complete
bb61f8e6075d: Pull complete
574f973f7101: Pull complete
70b1bfeec3f8: Pull complete
213527543bc1: Pull complete
ce171b17a857: Download complete
67093b58b34e: Download complete
Digest: sha256:84962f84a57fd2e6333de040999ad81cb6497e10bbf428579955fec06c5db325
Status: Downloaded newer image for docker.xuanyuan.run/library/postgres:17.12-alpine
docker.xuanyuan.run/library/postgres:17.12-alpine
```

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
docker images docker.xuanyuan.run/library/postgres:17.12-alpine
```

```text
IMAGE                                               ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1   7349ce7195d8        467MB          107MB
docker.xuanyuan.run/library/postgres:17.12-alpine   84962f84a57f        439MB          121MB
```

如果拉取时提示认证失败或权限不足，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=synapse-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=synapse-docker-deploy) 处理。

## Docker Compose 部署

工作目录使用 `/www/wwwroot/synapse`，macOS 用 `~/docker/synapse`。主路径会启动 `synapse` 与 `postgres` 两个容器，并由一次性容器生成 Synapse 配置文件，生成后再把数据库从默认的 SQLite 改为 PostgreSQL。

### 创建目录

```bash
sudo mkdir -p /www/wwwroot/synapse/data /www/wwwroot/synapse/postgres-data
sudo chown -R "$USER":"$USER" /www/wwwroot/synapse
sudo chown -R 991:991 /www/wwwroot/synapse/data
cd /www/wwwroot/synapse
```

`data` 目录映射到 Synapse 容器的 `/data`，用于保存配置、签名密钥、媒体文件等；镜像默认以 UID/GID `991` 运行 Synapse，所以要把 `data` 的属主改为 `991:991`。`postgres-data` 用于保存 PostgreSQL 数据文件，容器启动时会处理目录权限。先把整个工作目录交给当前用户，后续非 root 用户也能写入 `compose.yaml` 与 `.env`。

### 设置域名与数据库口令

```bash
cd /www/wwwroot/synapse
SYNAPSE_SERVER_NAME="matrix.example.com"
POSTGRES_PASSWORD="$(openssl rand -hex 16)"
umask 077
cat > .env <<EOF
SYNAPSE_SERVER_NAME=${SYNAPSE_SERVER_NAME}
POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
EOF
umask 022
unset POSTGRES_PASSWORD
```

把第一行的 `matrix.example.com` 换成你的实际域名。这个域名就是 `server_name`，会出现在用户 ID（如 `@admin:matrix.example.com`）中，创建后不能修改；本文按子域名 `matrix.example.com` 书写，使用根域名（如 `example.com`）作为 `server_name` 时需要额外的 `.well-known` 委派，见「配置 HTTPS 反向代理」与「常见问题」。`POSTGRES_PASSWORD` 随机生成并写入 `.env` 供 Compose 读取，`.env` 不要提交到公开仓库或发到聊天记录里。


### 写入 compose.yaml

```bash
cd /www/wwwroot/synapse
cat > compose.yaml <<'EOF'
name: synapse

services:
  synapse:
    image: docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
    container_name: synapse
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    ports:
      - "8008:8008"
    environment:
      SYNAPSE_SERVER_NAME: ${SYNAPSE_SERVER_NAME}
      SYNAPSE_REPORT_STATS: "no"
      SYNAPSE_CONFIG_PATH: /data/homeserver.yaml
      TZ: Asia/Shanghai
    volumes:
      - ./data:/data

  postgres:
    image: docker.xuanyuan.run/library/postgres:17.12-alpine
    container_name: synapse-postgres
    restart: unless-stopped
    stop_grace_period: 60s
    environment:
      POSTGRES_USER: synapse
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: synapse
      POSTGRES_INITDB_ARGS: "--encoding=UTF-8 --lc-collate=C --lc-ctype=C"
      TZ: Asia/Shanghai
    volumes:
      - ./postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U synapse -d synapse"]
      interval: 5s
      timeout: 5s
      retries: 20
EOF
```

| 配置 | 作用 |
|------|------|
| `synapse` 的 `image` | 固定使用 `v1.167.1` 版本 |
| `"8008:8008"` | 宿主机 **8008** → 容器 **8008**；宿主机端口被占用时改左侧，如 `"18008:8008"` |
| `SYNAPSE_SERVER_NAME` | 生成配置与运行使用的服务器域名，从 `.env` 读取 |
| `SYNAPSE_REPORT_STATS: "no"` | 不向 Matrix.org 发送匿名使用统计 |
| `SYNAPSE_CONFIG_PATH` | 指定配置文件路径为 `/data/homeserver.yaml` |
| `./data:/data` | 保存 `homeserver.yaml`、签名密钥、媒体文件与注册共享密钥等 |
| `depends_on` + `healthcheck` | 等 PostgreSQL 可以接受连接后再启动 Synapse |
| `POSTGRES_INITDB_ARGS` | 首次初始化数据库时使用 UTF-8 编码与 C 排序规则，满足 Synapse 官方要求 |
| `./postgres-data` | PostgreSQL 数据目录，映射到容器内 `/var/lib/postgresql/data`；删除容器不会删除它 |
| `postgres` 没有 `ports` | 数据库只在 Compose 网络内以 `postgres:5432` 提供，不发布到宿主机 |
| `stop_grace_period: 60s` | 停止前留给 PostgreSQL 完成落盘 |

布尔值和环境变量中的数字在 Compose 里加引号写成字符串，避免 YAML 类型推断造成传参差异。

### 生成 Synapse 配置文件

```bash
cd /www/wwwroot/synapse
docker compose run --rm --no-deps synapse generate
```

生成输出：

```text
[+] run 2/2
 ✔ Network synapse_default                    Created
 ✔ Container synapse-synapse-run-bc7e7990645a Created
Creating log config /data/matrix.example.com.log.config
Setting ownership on /data to 991:991
Generating config file /data/homeserver.yaml
Generating signing key file /data/matrix.example.com.signing.key
A config file has been generated in '/data/homeserver.yaml' for server name 'matrix.example.com'. Please review this file and customise it to your needs.
```

`generate` 是一次性生成模式：容器读取 `.env` 中的域名与统计选项，在 `data/` 下生成 `homeserver.yaml`、日志配置文件、事件签名密钥，并在 `homeserver.yaml` 中写入随机的 `registration_shared_secret`（用于后续创建用户）。日志中的 `Setting ownership on /data to 991:991` 说明生成时也会把 `/data` 属主调整为 `991:991`；`--no-deps` 表示本次不启动 PostgreSQL。生成完成后可以查看 `data/` 目录确认这些文件已经出现，再继续修改数据库配置。

### 把数据库改为 PostgreSQL

`generate` 生成的配置默认使用 SQLite（数据库文件为 `/data/homeserver.db`）。生产环境应改用 PostgreSQL，下面命令会把 `database` 段替换为连接 Compose 中 `postgres` 服务的配置，密码取自 `.env`：

```bash
cd /www/wwwroot/synapse
sudo python3 - <<'EOF'
from pathlib import Path

base = Path("/www/wwwroot/synapse")
env = dict(
    line.split("=", 1)
    for line in (base / ".env").read_text().splitlines()
    if "=" in line
)
p = base / "data/homeserver.yaml"
s = p.read_text()
old = """database:
  name: sqlite3
  args:
    database: /data/homeserver.db
"""
new = f"""database:
  name: psycopg2
  args:
    user: synapse
    password: "{env['POSTGRES_PASSWORD']}"
    dbname: synapse
    host: postgres
    cp_min: 5
    cp_max: 10
"""
if old not in s:
    raise SystemExit("未找到默认 SQLite 配置，请手动编辑 database 段")
p.write_text(s.replace(old, new, 1))
print("database 段已改为 PostgreSQL")
EOF
```

脚本执行成功会输出 `database 段已改为 PostgreSQL`。如果提示未找到默认配置，用编辑器打开 `/www/wwwroot/synapse/data/homeserver.yaml`，按官方格式手动替换 `database` 段即可；`user`、`password`、`dbname` 要与 Compose 中 PostgreSQL 的环境变量一致，`host` 填 Compose 服务名 `postgres`。修改后不要删除 `homeserver.yaml` 中的 `registration_shared_secret`、`macaroon_secret_key`、`form_secret` 与签名密钥路径，它们与账号登录、会话校验和联邦身份相关。

### 启动与验证

```bash
cd /www/wwwroot/synapse
docker compose up -d
docker compose ps
docker compose logs --tail 80 synapse
```

`docker compose up -d` 的启动输出：

```text
[+] up 2/2
 ✔ Container synapse-postgres Healthy    14.3s
 ✔ Container synapse          Started    13.8s
```

`docker compose ps` 输出：

```text
NAME               IMAGE                                               COMMAND                  SERVICE    CREATED          STATUS                            PORTS
synapse            docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1   "/start.py"              synapse    17 seconds ago   Up 3 seconds (health: starting)   8448/tcp, 0.0.0.0:8008->8008/tcp, [::]:8008->8008/tcp, 19090/tcp
synapse-postgres   docker.xuanyuan.run/library/postgres:17.12-alpine   "docker-entrypoint.s…"   postgres   18 seconds ago   Up 14 seconds (healthy)           5432/tcp
```

`synapse-postgres` 已显示 `healthy`，`synapse` 刚启动时是 `health: starting`，此时日志只有一行：

```text
synapse  | Starting synapse with args -m synapse.app.homeserver --config-path /data/homeserver.yaml
```

服务启动需要几秒初始化，随后用本机接口验证：

```bash
curl -sS http://127.0.0.1:8008/_matrix/client/versions
```

刚 `up -d` 后立刻请求时 Synapse 尚未监听 8008，实测返回：

```text
curl: (56) Recv failure: Connection reset by peer
```

等待几秒后再次执行同一命令，返回 HTTP 200 和包含 `versions` 与 `unstable_features` 的 JSON：

```text
{"versions":["r0.0.1","r0.1.0","r0.2.0","r0.3.0","r0.4.0","r0.5.0","r0.6.0","r0.6.1","v1.1","v1.2","v1.3","v1.4","v1.5","v1.6","v1.7","v1.8","v1.9","v1.10","v1.11","v1.12","v1.13","v1.14","v1.15","v1.16","v1.17"],"unstable_features":{"org.matrix.label_based_filtering":true,"org.matrix.e2e_cross_signing":true,"org.matrix.msc2432":true,"uk.half-shot.msc2666.query_mutual_rooms.stable":true,"org.matrix.msc3026.busy_presence":false,"org.matrix.msc2285.stable":true,"org.matrix.msc3827.stable":true,"org.matrix.msc3440.stable":true,"org.matrix.msc3771":true,"org.matrix.msc3773":false,"fi.mau.msc2815":false,"fi.mau.msc2659.stable":true,"org.matrix.msc3882":false,"org.matrix.msc3881":false,"org.matrix.msc3874":false,"org.matrix.msc3912":false,"org.matrix.msc3981":true,"org.matrix.msc3391":false,"org.matrix.msc4069":false,"org.matrix.msc4028":false,"org.matrix.msc4108":false,"org.matrix.msc4140":false,"org.matrix.simplified_msc3575":true,"uk.tcpip.msc4133":false,"uk.tcpip.msc4133.stable":true,"org.matrix.msc4155":false,"org.matrix.msc4306":false,"com.beeper.msc4169":false,"org.matrix.msc4262":false,"org.matrix.msc4354":false,"org.matrix.msc4380.stable":true,"org.matrix.msc4429":false,"org.matrix.msc4445.initial_sync_timeline_topological_ordering":true,"uk.timedout.msc4491.create_room_invite_reasons":false,"org.matrix.msc4143":false,"org.matrix.msc4143.stable":true,"org.matrix.msc4195.stable":true,"com.beeper.msc4446":false,"io.element.msc4502":false,"org.matrix.msc4536":false,"io.element.e2ee_forced.public":false,"io.element.e2ee_forced.private":false,"io.element.e2ee_forced.trusted_private":false}}
```

返回包含 `versions` 数组的 JSON，说明 Synapse 的客户端接口已正常响应。在局域网内用浏览器打开 `http://服务器IP:8008`，可以看到 Synapse 的默认欢迎页：

![Synapse 启动验证：浏览器访问 8008 端口看到 It works! Synapse is running 页面](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-1.webp)

如果等待后仍然连接失败，先看 `docker compose ps` 与 `docker compose logs --tail 80` 的报错，再检查宿主机 8008 是否被占用、`.env` 中的域名是否填写，以及 `homeserver.yaml` 的 `database` 段是否已正确替换。

## 配置 HTTPS 反向代理

Synapse 的 8008 端口同时承载客户端 API 与联邦 API，本身只提供明文 HTTP。只在局域网内测试时可以先跳过本节，直接完成「注册管理员与客户端登录」，确认服务可用后再回来配置公网访问。

公网使用时，让 Synapse 只监听宿主机回环地址，由 Caddy 或 Nginx 在 443 端口提供 HTTPS 并把请求转发到 8008，登录密码和消息就不会明文传输，Element Web 这类 HTTPS 页面也能正常连接。

先把 `compose.yaml` 的端口映射改为只监听本机：

```yaml
    ports:
      - "127.0.0.1:8008:8008"
```

```bash
cd /www/wwwroot/synapse
docker compose up -d
```

把域名 `matrix.example.com` 的 A/AAAA 记录解析到服务器，在云安全组和宿主机防火墙放行 **80** 与 **443**（80 用于申请和续期 HTTPS 证书），无需放行 8448。

### 使用 Caddy（推荐）

Caddy 会自动申请并续期 HTTPS 证书。先按 [Caddy 官方文档](https://caddyserver.com/docs/install) 在宿主机安装 Caddy，再把下面内容写入 `/etc/caddy/Caddyfile`（把域名换成你的实际域名），然后执行 `sudo systemctl reload caddy`：

```caddyfile
matrix.example.com {
    reverse_proxy /_matrix/* 127.0.0.1:8008
    reverse_proxy /_synapse/client/* 127.0.0.1:8008

    header /.well-known/matrix/* Content-Type application/json
    header /.well-known/matrix/* Access-Control-Allow-Origin *
    respond /.well-known/matrix/server `{"m.server": "matrix.example.com:443"}`
    respond /.well-known/matrix/client `{"m.homeserver": {"base_url": "https://matrix.example.com"}}`
}
```

前两条 `reverse_proxy` 把 Matrix 客户端接口、联邦接口和管理客户端接口转发给 Synapse；`/.well-known/matrix/server` 告诉其他 Matrix 服务器通过 443 端口访问本服务器，`/.well-known/matrix/client` 告诉客户端本服务器的 HTTPS 地址。`/.well-known` 的两个响应由 Caddy 直接返回，不需要转发给 Synapse。

### 使用 Nginx（备选）

已有 Nginx 和证书时，可使用下面的站点配置，把证书路径与域名换成实际值：

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name matrix.example.com;

    ssl_certificate /etc/letsencrypt/live/matrix.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/matrix.example.com/privkey.pem;

    location ~ ^(/_matrix|/_synapse/client) {
        proxy_pass http://127.0.0.1:8008;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
        proxy_http_version 1.1;
        client_max_body_size 50M;
    }

    location = /.well-known/matrix/server {
        default_type application/json;
        return 200 '{"m.server":"matrix.example.com:443"}';
    }

    location = /.well-known/matrix/client {
        default_type application/json;
        add_header Access-Control-Allow-Origin *;
        return 200 '{"m.homeserver":{"base_url":"https://matrix.example.com"}}';
    }
}
```

`proxy_pass` 后不要添加路径，`client_max_body_size` 要与 `homeserver.yaml` 中默认的 `max_upload_size: 50M` 保持一致；如果修改了上传上限，Nginx 与 Caddy 的请求体限制也要同步调整。生成的 `homeserver.yaml` 中 8008 监听已带 `x_forwarded: true`，反向代理按上面配置传入 `X-Forwarded-For` 与 `X-Forwarded-Proto` 即可正确记录客户端 IP 与协议。

### 验证反向代理

```bash
curl -sS https://matrix.example.com/_matrix/client/versions
curl -sS https://matrix.example.com/.well-known/matrix/server
```

第一条应返回与 8008 相同的 `versions` JSON，第二条应返回 `{"m.server": "matrix.example.com:443"}`。两条都正常后，客户端和联邦入口即可使用 HTTPS 地址。


## 注册管理员与客户端登录

Synapse 没有 Web 管理界面，账号用镜像内的注册脚本创建，聊天界面使用 Element 等 Matrix 客户端。公开注册默认关闭，因此先创建管理员账号。

### 创建管理员

```bash
cd /www/wwwroot/synapse
docker compose exec synapse register_new_matrix_user 
  -c /data/homeserver.yaml http://localhost:8008 -u admin -a
```

命令会提示输入新密码并再次确认，创建成功输出：

```text
Password:
Confirm password:
Sending registration request...
Success!
```

创建出的管理员账号为 `@admin:matrix.example.com`；`-a` 表示管理员账号。脚本通过 `/data/homeserver.yaml` 中的 `registration_shared_secret` 调用本地 8008 接口完成注册，因此要在容器内执行，`http://localhost:8008` 指向 Synapse 容器自身。创建普通用户时去掉 `-a`，例如把用户名换成 `alice`；也可以用 `-p` 直接指定密码，但密码会留在 shell 历史里，不建议这样做。

### 用 Element 桌面版登录

实测环境在局域网内，未配置反向代理，用 Element 桌面版直接连接 `http://服务器IP:8008` 完成登录。Element Web 是 HTTPS 页面，无法连接明文地址；公网使用或改用浏览器访问前，先完成「配置 HTTPS 反向代理」，把下面填写的地址换成 `https://matrix.example.com`。

打开 Element 桌面版，在首页点击「登录」：

![Element 桌面版登录首页：点击登录进入账户提供者选择](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-2.webp)

登录页的「账户提供者」默认是 `matrix.org`，点击右侧的「编辑」切换为自建服务器：

![Element 登录页：账户提供者默认为 matrix.org，点击右侧编辑](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-3.webp)

在「选择你的账户提供者」里选中自定义地址，填入 `http://服务器IP:8008`（配置反向代理后填 `https://matrix.example.com`），点击「继续」：

![Element 选择账户提供者：填入自建 Synapse 地址 http://192.168.1.35:8008](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-4.webp)

回到登录页后，账户提供者已变为刚填的地址，输入用户名 `admin` 和创建管理员时设置的密码，点击「登录」：

![Element 输入管理员用户名 admin 与密码登录自建 Synapse](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-5.webp)

登录成功后进入 Element 主界面，显示当前账号 `admin`，还没有房间与聊天：

![Element 登录成功：欢迎 admin，左侧显示暂无聊天](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-6.webp)

如果提示无法连接，先确认上面填写的地址能正常返回 `/_matrix/client/versions`，再检查地址是否带了多余路径；其他情况见「常见问题」Q3。

### 添加用户与私聊

只有一个管理员时也能创建房间验证收发；要测试多用户聊天，再创建一个普通用户（去掉 `-a`）：

```bash
cd /www/wwwroot/synapse
docker compose exec synapse register_new_matrix_user 
  -c /data/homeserver.yaml http://localhost:8008 -u alice
```

创建后在另一台设备或另一个 Matrix 客户端上用 `alice` 登录，创建房间后再邀请对方加入。

在 Element 主页点击「发送私聊」会打开私聊窗口，可以按 Matrix ID 搜索用户，也可以把窗口底部的邀请链接 `https://matrix.to/#/@admin:matrix.example.com` 发给对方，让对方在 Element 中打开并加入：

![Element 私聊窗口：按 Matrix ID 搜索用户或复制 matrix.to 邀请链接](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-7.webp)

### 创建房间与发送消息

在 Element 主页点击「创建群聊」，会打开「创建私有房间」窗口。填写房间名称（示例为「测试房间」），按需选择「仅限邀请」等访问方式；「启用端到端加密」默认打开，开启后无法关闭，部分桥接器与机器人会不可用：

![Element 创建私有房间：填写房间名称、选择仅限邀请并启用端到端加密](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-8.webp)

点击「创建房间」后进入房间，顶部提示「加密已启用」，表示该房间的消息会端到端加密；需要邀请成员时点击「邀请到此房间」，输入对方用户名或 Matrix ID：

![Element 房间创建完成：顶部提示加密已启用，可邀请成员](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-9.webp)

在底部输入框发送一条消息，消息会立即出现在房间时间线中：

![Element 房间内发送消息：管理员发送「你好，管理员」并显示在时间线](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-10.webp)

日常查看运行日志用 `docker compose logs -f synapse`；账号和房间管理通过注册脚本与 Admin API 完成。

### 客户端设置

打开 Element 的「设置 → 账户」，可以核对当前登录账号的显示名称与完整 Matrix ID `@admin:matrix.example.com`，后半部分就是创建配置时确定的 `server_name`：

![Element 设置账户：显示名称 admin 与完整 Matrix ID @admin:matrix.example.com](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-11.webp)

「设置 → 外观」可切换主题与消息布局（现代 / 消息气泡），只影响客户端显示，不改变服务端数据：

![Element 设置外观：切换主题与消息布局](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-12.webp)

「设置 → 实验室」列出客户端 Beta 功能，例如视频房间；语音视频通话还需要服务端另行部署 TURN、LiveKit 等组件，Synapse 镜像本身不包含：

![Element 设置实验室：查看视频房间等 Beta 功能](https://img.xuanyuan.cloud/docker/blog/synapse/synapse-13.webp)

## 安全与生产建议

- **不要公网暴露 8008**：主路径为了便于首次验证发布了 `"8008:8008"`，正式使用应按「配置 HTTPS 反向代理」改为 `"127.0.0.1:8008:8008"`，只经 443 访问。8008 是明文 HTTP，直接暴露会泄露登录凭据与消息内容。
- **限制安全组与防火墙**：只放行 80、443（以及管理用的 22）；数据库服务没有发布宿主机端口，不要为远程连接添加 `5432:5432` 映射。
- **保护密钥与备份**：`data/` 中的签名密钥、`registration_shared_secret` 和 `postgres-data/` 决定服务器身份与全部数据，备份要加密保存；注册共享密钥在账号创建完成后如不再需要，可删除 `homeserver.yaml` 中的 `registration_shared_secret` 并重启 Synapse，官方文档也建议不再使用时移除。
- **谨慎开放注册**：`enable_registration` 默认为 `false`，本文通过脚本创建账号。确需开放注册时，应同时配置验证码、注册令牌或第三方验证等限制，不要开启无验证注册，避免被批量注册。
- **保持版本更新**：`v1.167.1` 是安全修复版本，应保持在该版本或更新版本；升级前查看 Release Notes 并先备份数据库与 `data/`。
- **仅内网使用时关闭公网入口**：不配置反向代理与 `.well-known`、不开放 443，即可只在局域网内使用；需要联邦互通时再开放公网入口并验证 `.well-known`。
- **规模扩展**：用户量和联邦流量增长后，可参考官方 Workers 文档拆分工作进程，并单独规划媒体存储与 PostgreSQL 资源。

## 数据备份、升级与回退

需要备份的内容有两处：`/www/wwwroot/synapse/data`（配置、签名密钥、媒体文件等）与 `/www/wwwroot/synapse/postgres-data`（数据库数据文件）。备份前先停止服务，保证数据库文件一致：

```bash
cd /www/wwwroot/synapse
docker compose stop
sudo tar -czf /www/wwwroot/synapse-backup-$(date +%Y%m%d).tar.gz data postgres-data
docker compose start
```

如果只想导出数据库逻辑备份，可以不停服直接执行：

```bash
cd /www/wwwroot/synapse
docker compose exec -T postgres pg_dump -U synapse synapse > /www/wwwroot/synapse-db-$(date +%Y%m%d).sql
```

逻辑备份不包含 `data/` 里的签名密钥与媒体文件，两者需要分别保存。

升级时先完成上面的备份，再修改 `compose.yaml` 中 `synapse` 的 `image:` 标签，执行：

```bash
cd /www/wwwroot/synapse
docker compose pull synapse
docker compose up -d
docker compose logs --tail 80 synapse
```

Synapse 启动时会自动执行数据库结构迁移。升级异常时把 `image:` 改回升级前的版本（例如 `v1.167.1`）并重新 `docker compose up -d`，如果数据库结构已经迁移，需要同时还原升级前的 `postgres-data` 备份。配套 PostgreSQL 的大版本升级涉及数据目录格式变化，不在本文范围内；升级前同样要先备份。

## 备选：docker run

没有 Compose 或只想临时体验时，可以用 `docker run`。下面的流程使用 `generate` 生成的默认 SQLite 配置，适合临时试用；若已按上文用 Compose 部署，先在工作目录执行 `docker compose down`，避免容器名与 8008 端口冲突。生产环境仍建议使用 Compose 与 PostgreSQL。

创建数据目录并生成配置（把域名换成你的实际域名）：

```bash
sudo mkdir -p /www/wwwroot/synapse/data
sudo chown -R 991:991 /www/wwwroot/synapse/data
docker run -it --rm 
  -v /www/wwwroot/synapse/data:/data 
  -e SYNAPSE_SERVER_NAME=matrix.example.com 
  -e SYNAPSE_REPORT_STATS=no 
  docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1 generate
```

启动 Synapse：

```bash
docker run -d 
  --name synapse 
  --restart unless-stopped 
  -p 8008:8008 
  -v /www/wwwroot/synapse/data:/data 
  -e TZ=Asia/Shanghai 
  docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
```

注册管理员：

```bash
docker exec -it synapse register_new_matrix_user 
  -c /data/homeserver.yaml http://localhost:8008 -u admin -a
```

`docker run` 方式默认使用 SQLite 数据库文件 `/data/homeserver.db`，与 Compose 的 PostgreSQL 数据不通用；浏览器访问地址仍是 `http://服务器IP:8008`，公网使用时同样要加 HTTPS 反向代理。临时体验可以去掉 `--restart unless-stopped`；需要长期运行时请改用 Compose 管理配置。

## 常见问题

**Q1：`server_name` 之后还能修改吗？**

不能。`server_name` 决定用户 ID 的域名部分、房间别名和事件签名身份，Synapse 官方文档明确要求安装前确定。修改它相当于换一台新服务器，已有账号与房间无法直接沿用；需要更换域名时应迁移数据或重新部署。

**Q2：`curl http://127.0.0.1:8008/_matrix/client/versions` 连接失败？**

刚执行完 `docker compose up -d` 时 Synapse 还没开始监听 8008，实测第一次请求返回 `curl: (56) Recv failure: Connection reset by peer`，等几秒后重试即可正常返回 `versions` JSON。如果等待后仍然失败，先看 `docker compose ps` 中 `synapse` 与 `synapse-postgres` 是否都在运行，再用 `docker compose logs --tail 80 synapse` 查看启动报错。常见原因包括：PostgreSQL 尚未就绪或密码不一致、`homeserver.yaml` 的 `database` 段没有替换成功、宿主机 8008 被占用。若改过端口映射，本机探测也要换成新端口。

**Q3：Element 登录时提示无法连接或页面一直转圈？**

先确认服务地址可用：本机测试用 `curl -sS http://127.0.0.1:8008/_matrix/client/versions`，配置反向代理后用 `curl -sS https://matrix.example.com/_matrix/client/versions`，两者都应返回 JSON。再核对 Element 中「账户提供者」里填写的地址：配置反向代理后应为 `https://matrix.example.com`，不要带 `/_matrix` 等路径；未配置反向代理时只有 Element 桌面版等非浏览器客户端可以直接连 `http://服务器IP:8008`，Element Web 的 HTTPS 页面会阻止明文请求。如果使用自签证书，客户端还需要信任对应证书。

**Q4：注册用户时报 `registration_shared_secret` 相关错误或返回 403？**

`register_new_matrix_user` 需要读取 `homeserver.yaml` 中的 `registration_shared_secret`，该值由 `generate` 自动生成。确认命令在 `synapse` 容器内执行、`-c /data/homeserver.yaml` 路径正确，并且 `homeserver.yaml` 中仍然保留这个配置项；如果刚刚添加或修改过该配置，先执行 `docker compose restart synapse` 再试。脚本报错时也可以查看 `docker compose logs --tail 80 synapse` 中的对应请求记录。

**Q5：如何添加更多用户或开放注册？**

保持默认的 `enable_registration: false`，用 `docker compose exec synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008 -u 用户名` 创建用户（去掉 `-a` 即为普通用户）。如果确实需要让用户自助注册，在 `homeserver.yaml` 中设置 `enable_registration: true`，并同时配置 `registration_requires_token`、验证码或第三方验证等限制；官方不建议启用无验证注册。修改配置后执行 `docker compose restart synapse`。

**Q6：联邦互通不生效，应该检查什么？**

先确认 `server_name` 域名解析到本机、443 端口可从公网访问、证书有效；再检查 `https://matrix.example.com/.well-known/matrix/server` 是否返回 `{"m.server": "matrix.example.com:443"}`，以及 `https://matrix.example.com/_matrix/client/versions` 是否正常。反向代理需要把 `/_matrix/*` 转发到 Synapse，并且不能改写或解码请求路径；Nginx 配置中 `proxy_pass` 后不要加路径。还可以用 Matrix 官方联邦测试工具检查域名配置。

**Q7：为什么不用 `latest` 或 SQLite？**

`latest` 会随上游发版移动，`docker compose pull` 可能拉到未评估的版本；本文固定使用 `v1.167.1`，它是当前的安全修复版本。SQLite 适合临时试用，官方 Docker 说明明确建议生产环境连接独立的 PostgreSQL；本文主路径已经配套 PostgreSQL 17.12，并在生成配置后把数据库改为 `psycopg2`。

**Q8：忘记管理员密码怎么办？**

Synapse 的 Admin API 提供密码重置接口，需要管理员账号的 access token。如果还有其他可用管理员，可按官方 Admin API 文档调用重置接口；如果已经没有可登录的管理员账号，检查 `homeserver.yaml` 中是否还保留 `registration_shared_secret`，用「创建管理员」一节的命令换个用户名重新创建一个管理员账号，再用它登录。

**Q9：修改了 `homeserver.yaml` 后如何生效？**

在 `/www/wwwroot/synapse` 执行 `docker compose restart synapse` 重启 Synapse 容器即可，不需要重建容器。修改 `compose.yaml` 或 `.env` 后则执行 `docker compose up -d` 让配置生效；改动端口映射时 Compose 会重建容器。

## 命令速查

```bash
docker pull docker.xuanyuan.run/matrixdotorg/synapse:v1.167.1
docker pull docker.xuanyuan.run/library/postgres:17.12-alpine

cd /www/wwwroot/synapse
docker compose run --rm --no-deps synapse generate
# 生成后先按「把数据库改为 PostgreSQL」修改 data/homeserver.yaml 的 database 段
docker compose up -d
docker compose ps
docker compose logs --tail 80 synapse
curl -sS http://127.0.0.1:8008/_matrix/client/versions

docker compose exec synapse register_new_matrix_user 
  -c /data/homeserver.yaml http://localhost:8008 -u admin -a
# 客户端登录：https://matrix.example.com

docker compose down
```

没有 Compose 时使用「备选：docker run」中的命令。客户端入口是 `https://matrix.example.com`（配置反向代理后）或本机测试用的 `http://服务器IP:8008`。


## 延伸阅读

| 资源 | 链接 |
|------|------|
| [matrixdotorg/synapse 镜像页](https://xuanyuan.cloud/zh/r/matrixdotorg/synapse?xy_from=synapse-docker-deploy) | [https://xuanyuan.cloud/zh/r/matrixdotorg/synapse](https://xuanyuan.cloud/zh/r/matrixdotorg/synapse?xy_from=synapse-docker-deploy) |
| [matrixdotorg/synapse 概览](https://xuanyuan.cloud/r/matrixdotorg/synapse?xy_from=synapse-docker-deploy) | [https://xuanyuan.cloud/r/matrixdotorg/synapse](https://xuanyuan.cloud/r/matrixdotorg/synapse?xy_from=synapse-docker-deploy) |
| [matrixdotorg/synapse 标签列表](https://xuanyuan.cloud/r/matrixdotorg/synapse/tags?xy_from=synapse-docker-deploy) | [https://xuanyuan.cloud/r/matrixdotorg/synapse/tags](https://xuanyuan.cloud/r/matrixdotorg/synapse/tags?xy_from=synapse-docker-deploy) |
| [library/postgres 镜像页](https://xuanyuan.cloud/r/library/postgres?xy_from=synapse-docker-deploy) | [https://xuanyuan.cloud/r/library/postgres](https://xuanyuan.cloud/r/library/postgres?xy_from=synapse-docker-deploy) |
| [Synapse 官方安装文档（Element 维护版）](https://element-hq.github.io/synapse/latest/setup/installation.html) | [https://element-hq.github.io/synapse/latest/setup/installation.html](https://element-hq.github.io/synapse/latest/setup/installation.html) |
| [Synapse 官方安装文档（Matrix.org 旧文档）](https://matrix-org.github.io/synapse/latest/setup/installation.html) | [https://matrix-org.github.io/synapse/latest/setup/installation.html](https://matrix-org.github.io/synapse/latest/setup/installation.html) |
| [Synapse 使用 PostgreSQL](https://element-hq.github.io/synapse/latest/postgres.html) | [https://element-hq.github.io/synapse/latest/postgres.html](https://element-hq.github.io/synapse/latest/postgres.html) |
| [Synapse 反向代理配置](https://element-hq.github.io/synapse/latest/reverse_proxy.html) | [https://element-hq.github.io/synapse/latest/reverse_proxy.html](https://element-hq.github.io/synapse/latest/reverse_proxy.html) |
| [Caddy 安装文档](https://caddyserver.com/docs/install) | [https://caddyserver.com/docs/install](https://caddyserver.com/docs/install) |
| [Synapse 联邦委派文档](https://element-hq.github.io/synapse/latest/delegate.html) | [https://element-hq.github.io/synapse/latest/delegate.html](https://element-hq.github.io/synapse/latest/delegate.html) |
| [GitHub · element-hq/synapse](https://github.com/element-hq/synapse) | [https://github.com/element-hq/synapse](https://github.com/element-hq/synapse) |
| [Release v1.167.1](https://github.com/element-hq/synapse/releases/tag/v1.167.1) | [https://github.com/element-hq/synapse/releases/tag/v1.167.1](https://github.com/element-hq/synapse/releases/tag/v1.167.1) |
| [Docker Hub · matrixdotorg/synapse](https://hub.docker.com/r/matrixdotorg/synapse) | [https://hub.docker.com/r/matrixdotorg/synapse](https://hub.docker.com/r/matrixdotorg/synapse) |
| [Element 客户端下载](https://element.io/download) | [https://element.io/download](https://element.io/download) |
| [Matrix 协议官网](https://matrix.org/) | [https://matrix.org/](https://matrix.org/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=synapse-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=synapse-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/synapse-docker-deploy?xy_from=synapse-docker-deploy)

*本文基于 [matrixdotorg/synapse:v1.167.1](https://xuanyuan.cloud/zh/r/matrixdotorg/synapse?xy_from=synapse-docker-deploy)，以 **v1.167.1** 版本实测，配套 PostgreSQL **17.12**，测试平台 **Ubuntu 24.04** Linux。*


