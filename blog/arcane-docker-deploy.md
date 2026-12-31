# Docker 部署 Arcane：轻松搭建容器与 Compose 管理平台

![Docker 部署 Arcane：轻松搭建容器与 Compose 管理平台](https://img.xuanyuan.cloud/docker/blog/arcane/arcane.webp)

*分类: Docker部署教程 | 标签: Arcane,Docker,轩辕镜像,Docker 管理面板,容器管理,Compose,私有化部署,部署教程 | 发布时间: 2026-12-29 23:44:04*

> Arcane 是一款面向自托管用户与服务器管理员的开源 Docker 管理平台，旨在用一个浏览器界面统一管理单机与多主机上的容器、Compose 项目、镜像、卷和网络，并内置镜像更新检查、漏洞扫描与加密备份。本文将介绍如何通过 Docker Compose 快速部署 Arcane，搭建容器与 Compose 项目管理平台，帮助运维人员更高效地管理多台服务器上的容器资源，适合家庭实验室、自托管服务器及团队运维等场景。

## Arcane 是什么

Arcane 是 getarcaneapp 开源的 Docker 管理平台，提供一个浏览器界面来管理 Docker 容器、Compose 项目、镜像、卷和网络，并可以通过 Agent 把其他 Docker 主机接入同一个面板。后端用 Go 编写，默认使用内置的 SQLite 数据库保存数据，部署时只需要一个容器。

与逐条输入 `docker` 命令、或为每台主机分别维护脚本相比，Arcane 把容器、Compose 项目和主机资源监控放进同一个界面，同时让 Compose 项目目录直接对应宿主机上的文件。习惯用 Git 或命令行修改 Compose 文件的用户，可以继续沿用原有工作流。

## Arcane 能做什么

- **管理容器与 Compose 项目**：启动、停止、重启容器，查看日志与资源占用；在浏览器里创建、编辑和部署 Compose 项目，也可以连接 Git 仓库同步项目文件。
- **管理镜像、卷与网络**：拉取和清理镜像，创建和管理数据卷与 Docker 网络，查看磁盘占用和可回收空间。
- **纳管远程 Docker 主机**：在其他主机上运行 Arcane Agent，把远程 Docker 主机接入同一台 Manager，统一查看和操作多台服务器。
- **自动更新与漏洞扫描**：按计划检查镜像更新并自动更新容器；调用 Trivy 扫描镜像漏洞，按风险分数、影响范围和可修复项排序。
- **备份、权限与集成**：把系统、数据卷和 Compose 项目备份为加密快照，支持本地目录与 S3 目的地；提供角色权限、OIDC 单点登录、通行密钥、通知、REST API 和命令行工具。

## 为什么要使用 Arcane

用 Docker 跑的服务一多，容器、Compose 项目、镜像、卷和网络就分散在终端和几个工具里：查看资源占用要敲一条命令，清理旧镜像要再敲一条，换一台机器或交接给同事时还要重新熟悉目录与脚本。同类面板不少，Arcane 的特点是把 Compose 项目目录保留在宿主机上，并内置镜像更新检查、漏洞扫描、加密备份和 Agent 多主机管理。

它适合在 NAS、家庭实验室或云服务器上管理 Docker 的自托管用户，也适合需要统一管理多台服务器的小团队。熟悉 Docker 基本概念后上手会更顺畅；需要外部 PostgreSQL、OIDC 登录和细粒度权限时也可以按需开启。

需要留意的是，Arcane 通过 Docker socket 管理本机容器，能够创建容器、执行命令和挂载宿主机目录，权限与宿主机管理员相当。把它暴露到公网之前，先按「安全与访问控制」配置强密码、HTTPS 和访问控制。

## 使用 Docker 部署 Arcane

Arcane 官方提供了 Docker 镜像，容器内同时运行后端服务和 Web 管理界面，通过挂载 Docker socket 管理宿主机上的容器，运行数据保存在独立的数据目录中。部署前准备好 Docker 与 Docker Compose，规划一个宿主机工作目录，并生成用于加密敏感数据的密钥。

接下来通过 Docker Compose 配置必要参数，启动服务后在浏览器里完成首次登录和改密，再按需接入远程主机、开启自动更新或漏洞扫描。

## 环境要求

本文使用 **`getarcaneapp/manager:v3.5.1`** 版本实测，测试平台 **Ubuntu 24.04**。`v3.5.1` 是 Docker Hub 上 2026-12-28 发布的最新稳定标签，版本差异见「标签怎么选」。测试机为 Ubuntu 24.04.5 LTS、4 核 CPU、1.76 GB 内存，Docker 29.10.1。

| 项目       | 建议                                                                                                    |
| -------- | ----------------------------------------------------------------------------------------------------- |
| 系统       | Linux（Ubuntu 24.04 测试）                                                                                |
| Docker   | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                                                  |
| 架构       | `linux/amd64`、`linux/arm64`、`linux/arm/v7`、`linux/riscv64`                                            |
| CPU / 内存 | 单容器 Go 服务与 Web 界面，建议 1 核 CPU、1 GB 内存起步；开启漏洞扫描或接入多台主机时按需增加                                             |
| 磁盘       | 镜像内容体积约 77.7 MB（`linux/amd64`，`docker images` 的 CONTENT SIZE），本地占盘 268 MB（DISK USAGE）；数据库、备份和项目文件另占空间 |
| 网络       | 需要拉取镜像、更新检查或扫描漏洞时，宿主机应能访问外网；接入远程 Agent 时 Agent 要能访问 Manager 地址                                        |
| 工作目录     | `/www/wwwroot/arcane`                                                                                 |
| 账号       | 默认管理员 `arcane`；初始密码在首次启动时写入 `/app/data/initial-admin-password`，登录后强制修改                                |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=arcane-docker-deploy)。

服务只使用一个 HTTP 端口，按需放行：

| 端口       | 用途                           | 暴露建议                                     |
| -------- | ---------------------------- | ---------------------------------------- |
| **3552** | Web 管理界面、REST API 与 Agent 连接 | 本机或内网访问；需要公网访问时走反向代理并启用 HTTPS，不建议直接映射到公网 |

## 标签怎么选

Arcane 3.0 起，Docker Hub 上的 Manager 镜像为 `getarcaneapp/manager`，Agent 镜像为 `getarcaneapp/agent`；官方标签带 `v` 前缀，没有 `3.5.1` 这种不带前缀的写法。本文使用 `v3.5.1`。

| 标签                     | 说明                                                       | 本文是否使用 |
| ---------------------- | -------------------------------------------------------- | ------ |
| `v3.5.1`               | 2026-12-28 发布，当前最新稳定版；与 `v3.5`、`v3`、`latest` 指向同一 Digest | **是**  |
| `v3.5`、`v3`            | 大版本 / 次版本浮动标签，会随修复版本移动                                   | 否      |
| `v3.6.0-next.8`、`next` | 开发分支预览构建，只用于非生产实例试用                                      | 否      |

`latest` 当前虽然指向 `v3.5.1`，不建议写进 Compose：重新拉取时可能在不改配置的情况下跳到新版本。生产环境使用具体版本标签，升级时先看 GitHub Release 说明，改标签再重建容器。完整的标签与更新时间见 [标签列表](https://xuanyuan.cloud/r/getarcaneapp/manager/tags?xy_from=arcane-docker-deploy)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=arcane-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/getarcaneapp/manager:v3.5.1
```

拉取输出如下（Ubuntu 24.04 实测）：

```text
v3.5.1: Pulling from getarcaneapp/manager
2cc7ee286bf3: Pull complete
777e9d0975e4: Pull complete
c172f21841df: Pull complete
fc4330146a1c: Pull complete
52630fc75a18: Pull complete
b839dfae01f6: Pull complete
d6b1b89eccac: Pull complete
3214acf345c0: Pull complete
ed8f93afcc73: Pull complete
c3c9c2f21e6c: Pull complete
2780920e5dbf: Pull complete
5106a759977a: Pull complete
dd64bf2dd177: Pull complete
ec1b04bf2eb2: Pull complete
7c12895b777b: Pull complete
9369b6731500: Pull complete
307e8c177143: Download complete
0b83d61c3a7f: Download complete
Digest: sha256:94f04120be27ade4df7897c34aa90f125b8330956c0a3d415140fe49bf971131
Status: Downloaded newer image for docker.xuanyuan.run/getarcaneapp/manager:v3.5.1
```

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/getarcaneapp/manager:v3.5.1
```

输出（Ubuntu 24.04 实测）：

```text
IMAGE                                              ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/getarcaneapp/manager:v3.5.1   94f04120be27        268MB         77.7MB
```

镜像 ID 为 `94f04120be27`，磁盘占用 268 MB，镜像内容体积 77.7 MB；Digest 与 Docker Hub 上 `v3.5.1`、`v3.5`、`v3`、`latest` 标签一致。

## Docker Compose 部署

工作目录：**`/www/wwwroot/arcane`**。

| 宿主机                            | 容器内                    | 用途                                            |
| ------------------------------ | ---------------------- | --------------------------------------------- |
| **3552**                       | **3552**               | Web 管理界面、REST API 与 Agent 连接                  |
| `/www/wwwroot/arcane/data`     | `/app/data`            | SQLite 数据库、初始密码文件、加密数据等                       |
| `/www/wwwroot/arcane/projects` | `/opt/docker`          | Compose 项目目录，与 `ARCANE_PROJECTS_DIRECTORY` 对应 |
| `/var/run/docker.sock`         | `/var/run/docker.sock` | 连接宿主机 Docker，管理容器、镜像与项目                       |

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/arcane/data /www/wwwroot/arcane/projects
sudo chown -R 1000:1000 /www/wwwroot/arcane
cd /www/wwwroot/arcane
```

后面的 `PUID` 和 `PGID` 都设为 `1000`，与这两个目录的属主保持一致；如果服务器上的常用用户不是 `1000`，把 `chown` 和下文两个变量一起改成对应 UID / GID。

### 2. 生成加密密钥

```bash
docker run --rm docker.xuanyuan.run/getarcaneapp/manager:v3.5.1 /app/arcane generate secret
```

输出（Ubuntu 24.04 实测，密钥中段已打码）：

```text
BASE64
------
ARCANE_ENCRYPTION_KEY=ccK6L9vS...T68bg=
```

命令会输出密钥格式和一行 `ARCANE_ENCRYPTION_KEY=…` 的随机密钥，复制等号后面的值，填到下一步 `compose.yaml` 的 `ARCANE_ENCRYPTION_KEY`。没有 Docker 临时容器的环境也可以用 `openssl rand -hex 32` 生成 64 位十六进制字符串。密钥至少要 32 个字符；官方也支持用 `hex:` 或 `base64:` 前缀指定精确的 32 字节密钥。密钥用于加密 Arcane 保存的敏感数据，请和备份一起妥善保存，不要丢失或泄露。

### 3. 写入 compose.yaml

```bash
cd /www/wwwroot/arcane
cat > compose.yaml <<'EOF'
services:
  arcane:
    image: docker.xuanyuan.run/getarcaneapp/manager:v3.5.1
    container_name: arcane
    restart: unless-stopped
    ports:
      - "3552:3552"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /www/wwwroot/arcane/data:/app/data
      - /www/wwwroot/arcane/projects:/opt/docker
    environment:
      - ARCANE_APP_URL=http://192.168.1.35:3552
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Shanghai
      - ARCANE_ENCRYPTION_KEY=<你的加密密钥>
      - ARCANE_PROJECTS_DIRECTORY=/opt/docker
    cgroup: host
    healthcheck:
      test: ["CMD", "./arcane", "health", "--timeout", "2s"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 15s
EOF
```

把 `ARCANE_APP_URL` 里的 `192.168.1.35` 换成你访问 Arcane 时使用的服务器 IP 或域名，把 `<你的加密密钥>` 换成上一步生成的密钥。

| 配置                          | 作用                                                                                       |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| `image`                     | `getarcaneapp/manager:v3.5.1` 的轩辕镜像坐标                                                    |
| `ports`                     | 宿主机 **3552** → 容器 **3552**；只改左侧端口时，`ARCANE_APP_URL` 里的端口也要同步改                            |
| `/var/run/docker.sock`      | 连接宿主机 Docker；权限说明见「安全与访问控制」                                                              |
| `/app/data`                 | 保存数据库、初始密码文件和加密数据；容器重建后数据仍在                                                              |
| `/opt/docker`               | Compose 项目目录；容器内路径需与 `ARCANE_PROJECTS_DIRECTORY` 一致，项目文件里的相对路径在 Arcane 和 Docker 两侧才能解析一致 |
| `ARCANE_APP_URL`            | 浏览器访问 Arcane 的地址。用 IP 访问填 `http://服务器IP:3552`；走域名反向代理后填 `https://你的域名`                   |
| `ARCANE_ENCRYPTION_KEY`     | 加密密钥，至少 32 个字符；首次启动前生成并妥善保存                                                              |
| `PUID`、`PGID`               | 容器写文件使用的宿主机 UID / GID，官方镜像默认 `65532:65532`；本文统一为 `1000:1000`                             |
| `ARCANE_PROJECTS_DIRECTORY` | Compose 项目目录在容器内的路径，默认 `/app/data/projects`，本文设为挂载的 `/opt/docker`                        |
| `cgroup: host`              | 官方安装示例中的设置，Docker 中对应 `--cgroupns=host`                                                  |
| `healthcheck`               | 用内置 `arcane health` 检查 `/api/health`；`start_period` 给首次启动的数据库迁移留出时间                      |


### 4. 启动服务

```bash
cd /www/wwwroot/arcane
docker compose up -d
docker compose ps
docker compose logs --tail 50
```

`docker compose up -d` 的输出（Ubuntu 24.04 实测）：

```text
[+] up 2/2
 ✔ Network arcane_default Created   0.3s
 ✔ Container arcane       Started   2.5s
```

`docker compose ps` 的输出（Ubuntu 24.04 实测）：

```text
NAME      IMAGE                                             COMMAND      SERVICE   CREATED          STATUS                    PORTS
arcane    docker.xuanyuan.run/getarcaneapp/manager:v3.5.1   "./arcane"   arcane    31 seconds ago   Up 29 seconds (healthy)   0.0.0.0:3552->3552/tcp, [::]:3552->3552/tcp
```

`docker compose logs --tail 50` 的关键输出（Ubuntu 24.04 实测，节选）：

```text
arcane  | Dec 29 22:55:06.867 INF Performing SQLite database migration migration=09-join-tokens-retain-until-expiry.sql
arcane  | Dec 29 22:55:06.868 INF Performing migration component=migrations level=9
arcane  | Dec 29 22:55:06.868 INF Performing SQLite database migration migration=10-alarm-lease-retain-id-on-deactivation.sql
arcane  | Dec 29 22:55:06.868 INF Performing migration component=migrations level=10
arcane  | Dec 29 22:55:06.868 INF Performing SQLite database migration migration=11-alarm-kind-unique-index.sql
arcane  | Dec 29 22:55:06.869 INF Performing migration component=migrations level=11
arcane  | Dec 29 22:55:06.869 INF Performing SQLite database migration migration=12-feature-level.sql
arcane  | Dec 29 22:55:07.138 INF Cluster feature floor raised scope=francis.arcane.internal hostId=01a2c24c-4143-7a81-8865-d9b80e1c257e floor=1
arcane  | Dec 29 22:55:07.143 INF Host certificate switched to ML-DSA-87 scope=francis.arcane.internal hostId=01a2c24c-4143-7a81-8865-d9b80e1c257e
arcane  | Dec 29 22:55:07.143 INF Peer WebTransport server started scope=francis.arcane.internal bind=127.0.0.1:3551
arcane  | Dec 29 22:55:07.177 INF Starting scheduler timezone=Asia/Shanghai utcOffset=+08:00
arcane  | Dec 29 22:55:07.278 WRN Projects filesystem watcher is monitoring directories recursively; very deep trees may require increasing fs.inotify.max_user_watches paths=[/opt/docker] sysctl=fs.inotify.max_user_watches
arcane  | Dec 29 22:55:07.350 INF sending analytics heartbeat version=3.5.1 instanceId=883bf956-f2b9-48df-952b-b6b5a4b2345d serverType=manager heartbeatUrl=https://checkin.getarcane.app/heartbeat env=production
arcane  | Dec 29 22:55:07.353 INF Starting HTTP server addr=[::]:3552 agentOnly=false tlsEnabled=false
arcane  | Dec 29 22:55:07.368 INF Docker API versions detected clientApiVersion=1.57 serverApiVersion=1.57 effectiveApiVersion=1.57
arcane  | Dec 29 22:55:09.373 INF image scan run started
arcane  | Dec 29 22:55:09.948 INF analytics heartbeat sent successfully version=3.5.1 instanceId=883bf956-f2b9-48df-952b-b6b5a4b2345d serverType=manager
arcane  | Dec 29 22:55:12.450 WRN Workflow task attempt failed scope=workflow workflow=image-check … step=check index=0 attempt=1 duration=2.938988133s error="job failed permanently: distribution inspect of docker.xuanyuan.run/getarcaneapp/manager:v3.5.1 failed: Error response from daemon: Head \"https://docker.xuanyuan.run/v2/getarcaneapp/manager/manifests/v3.5.1\": unauthorized: {…\"message\":\"您好，拉取镜像前请先登录。……\"}}"
arcane  | Dec 29 22:55:12.589 INF Image update check completed totalImages=1 failedImages=1 failedContainers=0
arcane  | Dec 29 22:55:13.106 INF image scan run completed status=partial message="Image update check completed: 1 checked, 1 errors"
```

日志中的数据库迁移、`Starting scheduler` 和 `Starting HTTP server addr=[::]:3552` 表示服务已启动；`docker compose ps` 的状态变成 `healthy` 后即可继续。Arcane 同时创建默认管理员 `arcane` 与初始密码文件。`bind=127.0.0.1:3551` 是容器内回环地址上的 Agent 隧道监听，不需要映射到宿主机。

启动约 2 秒后，Arcane 自动执行了一次镜像更新检查：它向 `docker.xuanyuan.run` 查询 `v3.5.1` 的 manifest 时返回 `unauthorized`，所以日志末尾出现 `image-check` 失败与 `status=partial`。容器运行不受影响，这条错误只影响「检查更新」功能，处理方法见「常见问题」Q11；日志里的匿名心跳和 `fs.inotify.max_user_watches` 提示见 Q12。

### 5. 确认初始密码与数据目录

```bash
ls -la /www/wwwroot/arcane/data
cat /www/wwwroot/arcane/data/initial-admin-password
```

`ls -la` 的输出（Ubuntu 24.04 实测）：

```text
total 5680
drwxr-xr-x 4 sean sean    4096 Dec 29 14:55 .
drwxr-xr-x 4 sean sean    4096 Dec 29 14:54 ..
-rw-r--r-- 1 sean sean    4096 Dec 29 14:55 arcane.db
-rw-r--r-- 1 sean sean   32768 Dec 29 14:55 arcane.db-shm
-rw-r--r-- 1 sean sean 2954072 Dec 29 14:55 arcane.db-wal
-rw-r--r-- 1 sean sean  143360 Dec 29 14:55 arcane.francis.db
-rw------- 1 sean sean       0 Dec 29 14:55 arcane.francis.db.lock
-rw-r--r-- 1 sean sean   32768 Dec 29 14:55 arcane.francis.db-shm
-rw-r--r-- 1 sean sean 2624472 Dec 29 14:55 arcane.francis.db-wal
drwxr-xr-x 2 sean sean    4096 Dec 29 14:55 .docker
-rw------- 1 sean sean      27 Dec 29 14:55 initial-admin-password
drwxr-xr-x 2 sean sean    4096 Dec 29 14:55 templates
```

`cat` 的输出（密码已打码）：

```text
AQ4TVS5LNJDIPUVHWZVUT******
```

`data` 目录中 `arcane.db` 是主 SQLite 数据库，`.db-wal` 与 `.db-shm` 是 WAL 模式的日志与共享内存文件；`arcane.francis.db` 是启动日志中 `francis.arcane.internal` 内部组件使用的第二个 SQLite 数据库；`initial-admin-password` 保存默认管理员 `arcane` 的初始密码，内容为 26 位随机字母与数字；`templates` 与 `.docker` 是容器写入的目录。不要把密码留在截图或终端记录里。

### 6. 放行防火墙端口

如果宿主机启用了防火墙，放行 TCP 3552；云服务器还需要在安全组中放行同一端口。

```bash
sudo ufw allow 3552/tcp
```

## 浏览器首次初始化

### 1. 打开登录页

浏览器访问 `http://192.168.1.35:3552`（换成你的服务器 IP 或域名）。Arcane 的界面语言跟随浏览器语言；浏览器为中文时，登录页显示「登录 Arcane」和「登录以管理您的容器」，右侧标注版本 v3.5.1。

![Arcane 登录页：输入用户名或邮箱与初始密码后登录管理面板](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-1.webp)

### 2. 用初始账号登录

在「用户名或邮箱」填入 `arcane`，在「密码」填入上一步读到的初始密码，点击「登录 Arcane」。

### 3. 更改默认密码

首次登录后会弹出「更改默认密码」对话框，提示「出于安全原因，您必须在继续之前更改默认密码。」依次填写「当前密码」（初始密码）、「新密码」和「确认新密码」，点击「更改密码」。

![Arcane 更改默认密码对话框：填写当前密码与新密码，满足默认密码策略后点击「更改密码」](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-2.webp)

新密码需要符合密码策略，默认要求至少 12 个字符，并包含一个大写字母、一个小写字母、一个数字和一个符号；之后可以在「系统 → 身份验证」的「密码策略」里调整。改密成功后进入仪表盘，初始密码文件中的密码随之失效。

## 主界面与核心功能

### 仪表盘

登录后进入「仪表盘」。顶部四张汇总卡片是在线代理、需要关注、更新和风险评分；中间是 Agent 列表，显示各主机的版本、状态、容器与镜像数量、可回收空间、温度、CPU、内存和磁盘使用率；下方是「需要关注」、可回收空间、最近的活动、即将执行的任务、内存占用最高和顶级网络等组件。每个用户的布局单独保存，可以拖动和调整组件大小、隐藏内置组件，也可以添加资源、容器统计、容器日志、Agent、筛选资源等自定义组件。

![Arcane 仪表盘：查看在线代理、需要关注、更新、风险评分，以及各主机的容器、资源占用与可回收空间](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-3.webp)

![Arcane 仪表盘下方：最近的活动、即将执行的任务、内存占用最高与顶级网络](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-4.webp)

测试环境的「需要关注」中有一条镜像更新检查失败提示，与容器页、镜像页上的提示相同，原因与处理见「常见问题」Q11。

### Agent 监控

「Agent」页面列出已接入的 Docker 主机。本文只部署了 Manager 本身，列表里只有运行 Arcane 的测试机 `ikuai-ubuntu2404`，状态「在线」，版本 v3.5.1。点击主机名进入详情，可以切换「功能」「指标」「引擎」「历史」四个页签：功能页签控制该 Agent 的漏洞管理、指标历史数据、Docker 磁盘使用情况、容器统计信息等开关，历史页签记录后台任务与操作的执行步骤，后面会用到。

「指标」页签展示平均负载、CPU 使用率、内存使用率、磁盘使用率、温度和网络入站的曲线，时间窗口可选 1 小时、6 小时、24 小时和 7 天。

![Arcane Agent 指标页：查看 1 小时窗口内的平均负载、CPU、内存与磁盘使用率曲线](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-6.webp)

「引擎」页签显示系统与 Docker 信息。测试机为 Ubuntu 24.04.5 LTS、内核 6.8.0-151-generic、Docker 29.10.1、API 1.57、Go 1.27.4，当前 1 个容器、4 核 CPU、总内存 1.76 GB。

![Arcane Agent 引擎页：查看 Ubuntu 24.04.5 LTS、Docker 29.10.1 与系统资源信息](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-7.webp)

### 容器管理

左侧「容器」页面列出当前接入的容器，可以创建、启动、停止、重启和删除容器，查看状态、镜像、资源占用、端口与日志；进入容器详情可查看实时指标、日志和健康检查等页签，需要时可以直接打开终端或查看容器配置。

![Arcane 容器页：查看容器状态与端口，并通过「重新检查更新」处理仓库凭据提示](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-13.webp)

测试环境列表里只有 Arcane 自身的 `arcane` 容器，状态「正在运行」，端口 3552。点击「检查更新失败」弹出的提示就是 Q11 里的轩辕镜像仓库未登录报错。

### Compose 项目

「项目」页面用于创建、编辑和部署 Compose 项目，项目文件保存在挂载的 `projects` 目录，对应容器内 `/opt/docker`。首次打开时没有项目，页面显示「目前尚无项目」，可以点击右上角「新建项目」，或用「导入」导入已有的 Compose 项目和归档。

![Arcane 项目页：从「新建项目」或「导入」开始创建 Compose 项目](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-9.webp)

新建项目后进入工作区，左侧是项目文件列表，右侧是带语法高亮的编辑器，可以直接编辑 `compose.yaml` 并部署；示例项目包含一个 `nginx:alpine` 服务、端口映射、命名卷 `nginx_data` 和重启策略。宿主机 `projects` 目录中已有 Compose 文件时，Arcane 会直接识别并纳入管理，也可以继续用编辑器或 Git 修改这些文件。

![Arcane 项目工作区：在编辑器中修改 compose.yaml 并部署 nginx 示例服务](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-10.webp)

项目还可以连接 Git 仓库保持同步。先在「Git 同步 → Git 仓库」中添加仓库名称、URL 和认证方式，再回到「Git 同步」页面点击右上角「添加同步」，选择「拉取」「推送」或「拉取并推送」，填写同步名称、目标类型（项目）、Git 仓库与分支、Compose 文件路径（默认 `docker-compose.yml`），按需填写 Compose 覆盖文件和环境变量。

![Arcane Git 同步页：通过右上角「添加同步」把 Git 仓库与项目关联](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-11.webp)

![Arcane 添加 Git 同步对话框：选择拉取、推送或拉取并推送，并填写仓库与分支](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-12.webp)

### 镜像、卷与网络

「镜像」页面用于拉取、查看和清理镜像，并展示可回收的磁盘空间；「数据卷」页面用于创建和管理数据卷，可以打开卷浏览器或为卷创建备份；「网络」页面用于创建和配置 Docker 网络，并提供「端口」与「网络拓扑」两个视图。这些页面同时提供批量清理入口。

点开一个镜像可以查看概览、历史、证明和安全漏洞等页签。概览显示标签、镜像 ID、大小、工作目录、环境变量，以及正在使用该镜像的容器；因为 Arcane 自身是在宿主机用 Compose 启动的，所属项目显示「未在 Arcane 中注册」。概览显示的大小为 256 MB，与 `docker images` 中 268 MB 的 DISK USAGE 统计口径不同。「历史」页签按层列出构建指令、每层大小和标签。

![Arcane 镜像概览：查看 manager:v3.5.1 的镜像 ID、大小、工作目录、环境变量与正在使用的容器](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-14.webp)

![Arcane 镜像历史：按层查看 manager:v3.5.1 的构建指令、大小与标签](https://img.xuanyuan.cloud/docker/blog/arcane/5arcane-14.webp)

「网络」页面实测有 `arcane_default`、`bridge`、`host`、`none` 四个网络；`arcane_default` 由 Compose 创建并处于「使用中」状态，子网为 `172.22.0.0/16`。「网络拓扑」视图把网络与容器的连接关系画成节点图，本机只有 `arcane_default` 连接 `arcane` 容器。

![Arcane 网络页：查看 arcane_default、bridge、host、none 四个网络及驱动与子网](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-16.webp)

![Arcane 网络拓扑：查看 arcane_default 与 arcane 容器的连接关系](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-17.webp)

### 漏洞扫描

「安全设置」页面汇总所有 Agent 上镜像的漏洞扫描结果，扫描由 Trivy 执行。首次使用需要确认两个开关已打开：在「Agent」中进入对应 Agent，打开「功能」页签，启用「漏洞管理」；在「设置 → 自动化」中启用漏洞扫描任务，默认计划为 `0 0 * * *`，即每天零点执行。

![Arcane Agent 功能页签：开启漏洞管理、指标历史数据、Docker 磁盘使用情况和容器统计信息](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-5.webp)

开关就绪后，在「安全设置」点击「扫描所有镜像」即可扫描全部镜像；也可以打开某个镜像的详情，在「安全漏洞」页签单独触发扫描。扫描时活动中心会显示任务进度与输出，测试环境中点击扫描后页面显示「正在扫描…」，输出为 `Preparing vulnerability scanner`。

![Arcane 镜像安全漏洞页签：在镜像详情中单独触发漏洞扫描并查看活动输出](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-15.webp)

按官方文档，扫描完成后结果页会汇总可见 Agent 的优先级评分，给出「最高优先级的修复」「优先处理的高风险镜像」等入口并列出「主要漏洞」；漏洞列表可以只看「可修复」项，也可以用「导出 CSV」保存当前结果。


### 自动化与通知

「设置 → 自动化」中每个后台任务都有独立的开关和计划。开启「镜像更新监视器」后按计划检查新镜像；「自动更新」按计划更新容器，依赖前一个任务开启；「更新后进行修剪」默认关闭，开启后会清理不再使用的旧镜像。更新范围可选「除列表中的容器外全部」或「仅列表中的容器」，带 `com.getarcaneapp.arcane.updater=true` 标签的容器会包含在后一种模式中。通知在「系统 → 通知」中配置。

![Arcane 设置页：进入自动化、安全设置、存储与限制等 Agent 级设置](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-18.webp)

每个 Agent 的「历史」页签记录这些任务的运行步骤。实测日志里的镜像更新检查失败也会出现在这里：任务状态为「部分」，「检查镜像」步骤 0/1 失败，右侧「目标执行情况」中显示 `unauthorized` 报错原文。

![Arcane Agent 历史页签：查看镜像更新监视器运行记录与失败步骤](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-8.webp)

### 内置备份

备份功能位于「系统 → 备份」。备份是加密的 Rustic 快照，可以写到容器内 `/backups` 挂载的本地目录，也可以配置 S3 兼容存储。使用前需要创建恢复密钥（8 组 6 个字符），密钥只显示一次，必须保存在 Arcane 之外；丢失恢复密钥后快照无法恢复。想使用本地备份时，在主 Compose 的 `volumes` 中增加一行，再执行 `docker compose up -d` 重建容器：

```yaml
      - /www/wwwroot/arcane/backups:/backups
```

没有挂载 `/backups` 时，Arcane 会改用名为 `arcane-backups` 的命名卷并在界面中提示；备份留在同一台机器上无法抵御磁盘或主机故障，重要数据建议同时配置 S3 或把备份目录复制到其他机器。

### 权限、登录方式与集成

「系统 → 用户」与「系统 → 角色」管理用户和角色，权限按操作划分（如 `containers:start`），可以按 Agent 分配角色，也可以细化到单个资源；「系统」页面下还有组、连接、品牌设置、身份验证、通知、诊断、API 密钥与 Webhook 等入口。登录方式除用户名密码外，还支持 OIDC 单点登录、通行密钥（Passkey）/ MFA、SCIM 和 LDAP 用户同步。自动化场景可以使用 REST API 和 `arcane-cli`，接口文档见官方文档站。

![Arcane 系统页：管理用户、组、角色、API 密钥、身份验证、通知与 Webhook](https://img.xuanyuan.cloud/docker/blog/arcane/arcane-19.webp)

## 管理远程 Docker 主机（Agent）

Arcane 可以把其他 Docker 主机接入同一个面板，远程主机上运行 Arcane Agent，由 Agent 主动连接 Manager，自身不开放端口，适合 NAT 或防火墙后的服务器。

1. 在 Manager 左侧「Agent」页面点击「创建新 Agent」，填写名称；需要客户端证书保护时打开「启用管理端 mTLS」。
2. 创建完成后，页面显示一次性注册令牌（以 `arc_etkn_` 开头）和对应的部署代码片段，令牌只显示一次，复制下来。
3. 在远程主机上创建目录并写入 Compose 文件，把 `ARCANE_AGENT_TOKEN` 换成第 2 步生成的令牌；Agent 版本与 Manager 保持一致。

```bash
mkdir -p ~/arcane-agent
cd ~/arcane-agent
cat > compose.yaml <<'EOF'
services:
  arcane-agent:
    image: docker.xuanyuan.run/getarcaneapp/agent:v3.5.1
    container_name: arcane-agent
    restart: unless-stopped
    environment:
      - ARCANE_AGENT=true
      - ARCANE_AGENT_TRANSPORT=auto
      - ARCANE_AGENT_TOKEN=arc_etkn_替换为你的注册令牌
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - arcane-agent-data:/app/data

volumes:
  arcane-agent-data:
EOF
```

4. 在远程主机上启动 Agent，然后回到「Agent」页面查看状态。

```bash
docker compose up -d
```

界面显示「在线」表示隧道已建立，「待处理」表示还没有 Agent 用注册令牌完成注册，「离线」表示 Manager 无法使用该 Agent。Agent 没有开放端口，不要用 `curl` 访问 Agent；需要检查容器健康时使用内置的 `arcane-agent health` 命令。

新生成的注册令牌会带上 Manager 的 `ARCANE_APP_URL`（或单独设置的 `ARCANE_AGENT_URL`），远程主机需要能访问这个地址；如果令牌里没有地址，或使用已有的 Agent API Key，再在 Agent 环境变量中设置 `ARCANE_MANAGER_API_URL`。

Agent 首次启动会用注册令牌换取自己的密钥并加密保存在 `/app/data`，因此必须持久化这个目录。缺少该目录时，每次重启都会重新注册，而一次性令牌已被使用后会拒绝再次注册。

如果这台 Manager 不需要管理宿主机本地容器、只管理远程 Agent，可以在环境变量中加 `- ARCANE_LOCAL_DOCKER_ENABLED=false` 并去掉 `/var/run/docker.sock` 的挂载。此时无需 socket，也不需要 socket proxy。

## 安全与访问控制

### 保护 Docker socket 与面板入口

挂载 `/var/run/docker.sock` 后，Arcane 可以创建容器、在容器内执行命令、挂载宿主机目录，任何能登录 Arcane 的人实际上都拥有宿主机管理员权限。对外提供访问前至少做到：

- 不要直接把 3552 端口映射到公网；需要外网访问时通过反向代理提供 HTTPS，并限制来源 IP。
- 使用强密码，按需启用通行密钥（Passkey）/ MFA 或 OIDC，并为不同使用者分配最小权限角色。
- 定期升级到包含安全修复的版本。旧版本曾受三条高危问题影响（CVE-2026-96626、CVE-2026-96627 与 GHSA-577w-5mcf-3wc9），修复线最高为 v2.16.0；本文使用的 `v3.5.1` 已高于修复线，仍在运行旧版本的实例建议先升级，详情见「延伸阅读」中的安全预警。

### 用 socket proxy 限制 Docker API

如果只想允许 Arcane 调用必要的 Docker API 路由，可以在 Arcane 前面放一个 socket proxy（官方安装文档推荐 `wollomatic/socket-proxy`）。配置分三步：

1. 在 `compose.yaml` 中新增 `docker-socket-proxy` 服务，镜像用 `wollomatic/socket-proxy:1.13.1`，把 `/var/run/docker.sock:/var/run/docker.sock:ro` 挂给代理；`command` 中的允许路由按官方「Socket Proxy」文档的示例填写，`-allowfrom` 填 Arcane 的容器名 `arcane`。
2. 把 Arcane 和代理放进同一个自定义 Docker 网络（官方示例的网络名为 `arcane-internal`）。
3. 去掉 Arcane 对 `/var/run/docker.sock` 的挂载，在环境变量中增加：

```yaml
      - DOCKER_HOST=tcp://docker-socket-proxy:2375
```

代理的完整允许路由列表和 `arcane-upgrader` 授权较长，直接复制官方文档的 compose 示例即可。需要注意，socket 挂载加 `:ro` 并不会让 API 调用变成只读；被允许创建容器的人仍然可以挂载宿主机根目录或运行特权容器。socket proxy 只缩小可调用的 API 范围，不能替代对面板本身的访问控制。

### 反向代理与 HTTPS

用 Nginx 等反向代理对外提供 HTTPS 时，需要转发 WebSocket（用于实时更新），并在 Arcane 一侧设置公网访问地址与可信代理网段。Nginx 配置片段如下，域名和证书路径换成自己的：

```nginx
server {
    listen 80;
    server_name arcane.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    ssl_certificate     /etc/letsencrypt/live/arcane.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/arcane.example.com/privkey.pem;
    server_name arcane.example.com;

    location / {
        proxy_pass http://127.0.0.1:3552;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_cache_bypass $http_upgrade;
    }
}
```

`proxy_http_version 1.1`、`Upgrade`、`Connection "upgrade"` 和 `proxy_cache_bypass` 这几行为 WebSocket 转发所需。然后在 `compose.yaml` 的环境变量中修改或新增：

```yaml
      - ARCANE_APP_URL=https://arcane.example.com
      - ARCANE_TRUSTED_PROXIES=172.22.0.0/16
```

`ARCANE_APP_URL` 填浏览器打开的公网地址，不要带内部端口。`ARCANE_TRUSTED_PROXIES` 填代理访问 Arcane 时使用的源地址或网段，示例中的 `172.22.0.0/16` 是测试环境 `arcane_default` 网络的子网：Nginx 与 Arcane 在同一个 Docker 网络时填该网络子网，Nginx 装在宿主机上时填容器看到的宿主机网关地址。子网和网关分别可以用下面的命令查询，单个地址加 `/32`：

```bash
docker network inspect <网络名> --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
docker network inspect <网络名> --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'
```

不设置可信代理时，登录、令牌刷新和 OIDC 回调会把所有请求按代理 IP 计数，某个客户端触发限流后，代理后面的其他用户也可能被一起锁定。改完环境变量执行 `docker compose up -d` 重建容器生效。

## 备份与升级

### 手动备份

需要手动备份的内容有三部分：`/www/wwwroot/arcane/data`（数据库、加密数据等）、`/www/wwwroot/arcane/projects`（Compose 项目）以及 `compose.yaml` 和自定义的 `.env` 文件。SQLite 数据库在运行中直接复制可能得到不一致的文件，稳妥的做法是停容器后打包：

```bash
cd /www/wwwroot/arcane
docker compose down
sudo tar czf arcane-backup-$(date +%F).tar.gz data projects compose.yaml
docker compose up -d
```

如果使用了内置备份功能，还需要一并保存恢复密钥；只把快照放在同一台机器上不算完整备份。

### 升级

1. 按「手动备份」一节保存数据目录、`projects` 目录和 Compose 配置。
2. 查看 GitHub Release 说明，修改 `compose.yaml` 的 `image` 为新的具体版本标签（例如把 `v3.5.1` 换成新版本号）。
3. 拉取镜像并重建容器：

```bash
cd /www/wwwroot/arcane
docker compose pull
docker compose up -d
docker compose ps
```

4. 查看启动日志，确认数据库迁移完成、状态变为 `healthy`。

需要回滚时，把标签改回旧版本，恢复备份的数据目录后重新执行 `docker compose up -d`。

从 2.x 升级到 3.0 及以上版本时，官方要求先升级到 `2.17.3` 并启动一次，再升级到 3.x；3.0 起环境变量必须以 `ARCANE_` 开头（旧变量名会导致启动失败），`JWT_SECRET`、`EDGE_MUX_DISABLED` 等变量被移除，Manager、Agent 和 `arcane-cli` 需要保持同一版本。旧数据库启动时可能提示 `upgrade to Arcane v2.17.1 first`，按上述路径先完成 2.x 内的升级即可。本文是全新部署，不涉及从 2.x 迁移。

## 备选：docker run

没有 Compose 或只想临时试玩时，可以用 `docker run` 启动。下面的命令与上面的 Compose 使用相同的目录、容器名和端口，执行前先停掉 Compose 中的容器（`docker compose down`），并确认目录已创建、密钥已生成：

```bash
docker run -d \
  --name arcane \
  --restart unless-stopped \
  -p 3552:3552 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /www/wwwroot/arcane/data:/app/data \
  -v /www/wwwroot/arcane/projects:/opt/docker \
  -e ARCANE_APP_URL=http://192.168.1.35:3552 \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Asia/Shanghai \
  -e ARCANE_ENCRYPTION_KEY=你的加密密钥 \
  -e ARCANE_PROJECTS_DIRECTORY=/opt/docker \
  --cgroupns=host \
  docker.xuanyuan.run/getarcaneapp/manager:v3.5.1
```

`--cgroupns=host` 对应 Compose 中的 `cgroup: host`。`docker run` 方式没有配置健康检查，首次初始化、初始密码位置和后续操作与 Compose 方式一致。查看日志用 `docker logs --tail 50 arcane`。


## 常见问题 FAQ

**Q1：浏览器打不开 `http://服务器IP:3552`，怎么排查？**

先在服务器上执行 `docker compose ps`，确认 `arcane` 容器状态为 `Up` 或 `healthy`、端口映射存在；再执行 `docker compose logs --tail 50` 查看启动日志，以及 `docker exec arcane ./arcane health --timeout 2s` 检查内部健康状态。容器正常时，检查宿主机防火墙和云服务器安全组是否放行 TCP 3552，并确认浏览器访问的是服务器的实际 IP 或 `ARCANE_APP_URL` 对应的地址。

**Q2：`initial-admin-password` 文件不存在，或者初始密码登录失败？**

初始密码只在空数据库首次启动时生成，写入 `/app/data/initial-admin-password`。用 `cat /www/wwwroot/arcane/data/initial-admin-password` 确认内容；如果曾经修改过密码，文件里的旧密码已经失效。如果设置了 `ARCANE_DEFAULT_ADMIN_PASSWORD`，Arcane 不会写这个文件，也不会要求首次改密。

忘记管理员密码时，按官方文档的账号恢复流程处理：在 Compose 环境变量中临时加入 `- ARCANE_ALLOW_CLI_PASSWORD_RESET=true`，执行 `docker compose up -d` 重建容器，再执行 `docker exec -it arcane arcane admin reset-password` 按提示输入两次新密码；完成后删除该变量并再次重建容器。

**Q3：必须挂载 `/var/run/docker.sock` 吗？**

管理本机 Docker 就必须让 Arcane 访问 Docker Engine API，官方方式就是挂载 socket。不挂载时 Arcane 看不到本机容器，需要设置 `ARCANE_LOCAL_DOCKER_ENABLED=false` 并只通过远程 Agent 管理其他主机。挂载 socket 等于授予宿主机管理员权限，相关风险与隔离办法见「安全与访问控制」。

**Q4：能自己指定首个管理员账号和密码吗？**

可以。首次启动前在环境变量中设置 `ARCANE_DEFAULT_ADMIN_USERNAME`（默认 `arcane`）和 `ARCANE_DEFAULT_ADMIN_PASSWORD`，或者用 `ARCANE_DEFAULT_ADMIN_PASSWORD_FILE` 从文件读取密码。这些变量只在空数据库创建管理员时读取，不会修改已有账号。手动设置的密码必须符合密码策略（默认至少 12 位并包含大小写字母、数字和符号），不符合时 Arcane 会记录警告并且不创建管理员，需要修正后重启。设置 `ARCANE_DEFAULT_ADMIN_DISABLED=true` 可以不创建默认管理员，但那样需要先配好 OIDC 等登录方式，否则无人能登录。

**Q5：`ARCANE_ENCRYPTION_KEY` 有什么用？丢了会怎样？**

它用于加密 Arcane 保存在数据库中的敏感数据；官方备份文档也说明，在设置恢复密钥之前创建的卷备份使用由 `ARCANE_ENCRYPTION_KEY` 派生的密码。迁移、恢复或重建环境时要沿用同一个密钥，否则已加密的数据无法解密。把密钥和 `compose.yaml` 一起离线保存，不要只留在服务器上。

**Q6：可以用 PostgreSQL 替代内置 SQLite 吗？**

可以。在环境变量中设置 `ARCANE_DATABASE_URL` 为 `postgres://<用户名>:<密码>@<主机>:<端口>/<数据库名>`，Arcane 就会把数据存到外部 PostgreSQL。切回 SQLite 时把它设回默认值 `file:data/arcane.db?_pragma=journal_mode(WAL)&_pragma=busy_timeout(10000)&_txlock=immediate`。切换数据库前先做好备份，并确保目标数据库可访问。

**Q7：反向代理后登录异常或实时状态不更新？**

常见原因是 WebSocket 没有转发，或者 `ARCANE_APP_URL` 仍写成内部地址。按「反向代理与 HTTPS」一节转发 `Upgrade` 与 `Connection`，把 `ARCANE_APP_URL` 改为 `https://你的域名`，并设置 `ARCANE_TRUSTED_PROXIES`。缺少可信代理设置时，限速按代理 IP 计算，可能触发登录限流甚至锁住所有用户；反向代理的头大小限制也要放得下会话 Cookie。

**Q8：远程 Agent 一直显示「待处理」或「离线」？**

「待处理」表示还没有 Agent 用注册令牌完成注册，先在远程主机上检查 `docker compose ps` 与 Agent 日志，并确认它能否访问 `ARCANE_APP_URL`。「离线」表示 Manager 当前无法使用该 Agent：检查令牌是否已使用过、`/app/data` 是否持久化，以及远程主机到 Manager 地址的网络连接，必要时重新创建 Agent。

**Q9：`ARCANE_APP_URL` 填 `localhost` 可以吗？**

只在服务器本机浏览器访问时可以。如果用局域网其他设备或公网访问，要填对方实际能打开的地址（如 `http://192.168.1.35:3552` 或 `https://arcane.example.com`），否则首次生成的 Agent 注册令牌里会带上不可达的地址，登录后的跳转和链接也会指向错误位置。

**Q10：升级后启动失败，日志提示要升级到 v2.17.x 或变量名错误？**

说明当前数据目录来自更旧的 2.x 版本，或者 `compose.yaml` 里仍保留了 2.x 的旧环境变量，新装环境不会遇到。旧数据库启动时报 `upgrade to Arcane v2.17.1 first` 时，按「升级」一节先升级到 `2.17.3` 并启动一次，再升级到 3.x；3.x 要求所有 Arcane 变量带 `ARCANE_` 前缀，并删除 `JWT_SECRET`、`EDGE_MUX_DISABLED` 等已移除变量。

**Q11：容器和镜像页提示「检查更新失败」，日志里是 `unauthorized`，怎么处理？**

启动后日志出现 `image-check` 失败、`Image update check completed totalImages=1 failedImages=1`，仪表盘的「需要关注」、容器页与镜像页显示「检查更新失败」，弹窗和日志里的报错为 `distribution inspect of docker.xuanyuan.run/getarcaneapp/manager:v3.5.1 failed` 与 `unauthorized`，并提示 `请运行 docker login docker.xuanyuan.run`。

原因是镜像更新检查会调用 Docker 引擎的 `distribution inspect` 直接查询镜像仓库的 manifest。本文实测时 `docker pull` 与容器运行都正常，但 `docker.xuanyuan.run` 对未登录的 manifest 查询返回 `unauthorized`，所以检查记为失败。这条错误只影响「检查更新」和依赖它的自动更新判断，不影响已经拉取的镜像运行和面板其他功能。

处理办法：在面板左侧「镜像 → Registry」中添加轩辕镜像仓库，Registry URL 填 `docker.xuanyuan.run`，「用户名/密钥」填轩辕镜像官网用户名，密码框填官网密码，保存后回到容器或镜像页点击「重新检查更新」。按官方文档，更新检查会使用保存的仓库凭据，3.5.1 源码里 `distribution inspect` 也会把匹配主机名的凭据编码进请求。暂时不配置也可以忽略提示，但「镜像更新监视器」对这类镜像会一直记为失败。

**Q12：启动日志里的 `analytics heartbeat`、`fs.inotify.max_user_watches` 和 `127.0.0.1:3551` 需要处理吗？**

这三条都是启动日志中的正常提示，按需处理即可：

- `sending analytics heartbeat ... heartbeatUrl=https://checkin.getarcane.app/heartbeat`：Arcane 默认发送匿名使用心跳，对应环境变量 `ARCANE_ANALYTICS_ENABLED`，默认开启。不想发送时在 `compose.yaml` 的环境变量中加一行 `- ARCANE_ANALYTICS_ENABLED=false`，再执行 `docker compose up -d` 重建容器。
- `WRN Projects filesystem watcher is monitoring directories recursively ... sysctl=fs.inotify.max_user_watches`：Arcane 递归监视 `projects` 目录，目录层级很深或文件很多时可能超出 inotify 上限，按日志提示调大 `fs.inotify.max_user_watches` 即可；项目不多时可以忽略。
- `Peer WebTransport server started ... bind=127.0.0.1:3551` 与 `Host certificate switched to ML-DSA-87`：Agent 隧道在容器内回环地址 3551 上的监听与主机证书记录，3551 不需要映射到宿主机，对外只需要放行 3552。

## 命令速查

```bash
# 拉取镜像
docker pull docker.xuanyuan.run/getarcaneapp/manager:v3.5.1

# 生成加密密钥
docker run --rm docker.xuanyuan.run/getarcaneapp/manager:v3.5.1 /app/arcane generate secret

# Compose 启停
cd /www/wwwroot/arcane
docker compose up -d
docker compose ps
docker compose logs --tail 50
docker compose restart
docker compose pull
docker compose up -d
docker compose down

# 内部健康检查
docker exec arcane ./arcane health --timeout 2s

# 查看数据目录与初始密码
ls -la /www/wwwroot/arcane/data
cat /www/wwwroot/arcane/data/initial-admin-password

# 重置管理员密码（需先临时开启 ARCANE_ALLOW_CLI_PASSWORD_RESET=true）
docker exec -it arcane arcane admin reset-password

# 浏览器访问
# http://192.168.1.35:3552
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [getarcaneapp/manager 镜像页](https://xuanyuan.cloud/r/getarcaneapp/manager?xy_from=arcane-docker-deploy) | [https://xuanyuan.cloud/r/getarcaneapp/manager](https://xuanyuan.cloud/r/getarcaneapp/manager?xy_from=arcane-docker-deploy) |
| [getarcaneapp/manager 标签列表](https://xuanyuan.cloud/r/getarcaneapp/manager/tags?xy_from=arcane-docker-deploy) | [https://xuanyuan.cloud/r/getarcaneapp/manager/tags](https://xuanyuan.cloud/r/getarcaneapp/manager/tags?xy_from=arcane-docker-deploy) |
| [Arcane 官方文档](https://getarcane.app/docs) | [https://getarcane.app/docs](https://getarcane.app/docs) |
| [GitHub · getarcaneapp/arcane](https://github.com/getarcaneapp/arcane) | [https://github.com/getarcaneapp/arcane](https://github.com/getarcaneapp/arcane) |
| [Docker Hub · getarcaneapp/manager](https://hub.docker.com/r/getarcaneapp/manager) | [https://hub.docker.com/r/getarcaneapp/manager](https://hub.docker.com/r/getarcaneapp/manager) |
| [Arcane 安全预警（CVE-2026-96626 / 96627）](https://xuanyuan.cloud/blog/arcane-cve-2026-96626-96627-security-advisory?xy_from=arcane-docker-deploy) | [https://xuanyuan.cloud/blog/arcane-cve-2026-96626-96627-security-advisory](https://xuanyuan.cloud/blog/arcane-cve-2026-96626-96627-security-advisory?xy_from=arcane-docker-deploy) |
| [官方文档 · Socket Proxy](https://getarcane.app/docs/security/socket-proxy) | [https://getarcane.app/docs/security/socket-proxy](https://getarcane.app/docs/security/socket-proxy) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=arcane-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=arcane-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/arcane-docker-deploy?xy_from=arcane-docker-deploy)

*本文基于 [getarcaneapp/manager:v3.5.1](https://xuanyuan.cloud/r/getarcaneapp/manager?xy_from=arcane-docker-deploy)，以 **v3.5.1** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


