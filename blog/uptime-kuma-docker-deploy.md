# Docker 部署 Uptime Kuma：轻松搭建自托管可用性监控平台

![Docker 部署 Uptime Kuma：轻松搭建自托管可用性监控平台](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma.webp)

*分类: Docker部署教程 | 标签: Uptime Kuma,louislam/uptime-kuma,Docker,轩辕镜像,可用性监控,状态页,自托管,部署教程 | 发布时间: 2026-12-07 11:14:37*

> Uptime Kuma 是一款自托管可用性监控工具，用来在浏览器里配置 HTTP(s)、TCP、Ping、DNS 等探测，并把结果与状态页留在自己的服务器上。本文将介绍如何通过 Docker Compose 部署 louislam/uptime-kuma，搭建私有化可用性监控，帮助你掌握告警与历史数据，适合家用 NAS、小团队内网服务等场景。

## Uptime Kuma 是什么

Uptime Kuma 是 louislam 维护的开源自托管可用性监控程序。它在浏览器里配置探测任务，按间隔检查网站、端口和主机是否可达，记录延迟与证书信息，异常时通过 Telegram、邮件等渠道通知，也可以单独做给访客看的状态页。

和把可用性交给第三方 SaaS 不同，探测任务、历史记录和通知配置都写在你自己的服务器上，数据目录可备份、可迁移。

## Uptime Kuma 能做什么

- **多种探测**：支持 HTTP(s)、关键字与 JSON 查询、TCP、Ping、DNS、WebSocket、Push，以及 Docker 容器等类型。
- **状态页**：把选定监控组成状态页，也可按域名映射给访客查看。
- **通知渠道**：对接 Telegram、Discord、Slack、SMTP 等常见通知方式。
- **延迟与证书**：查看响应时间曲线，并跟踪 HTTPS 证书到期信息。
- **访问保护**：管理账号可开启双因素认证；界面支持多语言。

## 为什么要使用 Uptime Kuma

网站或内网服务宕机时，若只靠人工打开页面，往往要等别人来报才知道。把监控完全交给云端服务，告警规则和历史数据又不在自己手里。

Uptime Kuma 适合已经在跑 Docker 的 NAS 或小主机：把探测留在本机，需要时再对外挂一张状态页。

## 使用 Docker 部署 Uptime Kuma

用 Docker 跑 Uptime Kuma，宿主机不必单独安装 Node.js。部署前准备好 Docker，并规划存放数据库与配置的本地目录。

接下来用 Docker Compose 写好镜像、端口与数据卷，启动服务，再在浏览器里完成安装向导并添加第一条监控。

## 环境要求

本文使用 **`louislam/uptime-kuma:2.5.13`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。实测日志为 **Uptime Kuma Version: 2.5.13**、**Node.js 22.23.5**。

镜像提供 **linux/amd64**、**linux/arm64** 等架构。容器内监听 **3001**，本文宿主机映射为 **`3001:3001`**。

官方说明：`/app/data` **不要**挂到 NFS 等网络文件系统，请用本机目录或 Docker volume。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文按 Ubuntu 目录书写）；macOS 把 `/www/wwwroot/uptime-kuma` 换成 `~/docker/uptime-kuma` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** 等（以标签页为准） |
| 内存 | 建议预留数百 MB 可用；启用浏览器类监控时再加大 |
| 磁盘 | 完整版镜像体积较大，另加 `data/` 空间 |
| 端口 | 宿主机 **3001** → 容器 **3001** |
| 工作目录 | `/www/wwwroot/uptime-kuma` |
| 账号 | 无默认管理员口令；安装向导里自行创建 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=uptime-kuma-docker-deploy)。

## 标签怎么选

新安装使用 **`2.5.13`**（2026-12-01 稳定版）。上游浮动标签 `2` 会随发版改指向；`latest` 已弃用且指向 v1。二者都不要写进本文命令。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`2.5.13`** | 当前 v2 具体版本号 | **是** |
| `2` | v2 线上最新的浮动标签 | 否 |
| `2.5.13-slim` / `2-slim` | 体积更小；无内嵌 Chromium / MariaDB | 否 |
| `*-rootless` | 非 root 运行；部分能力需额外配置 | 否 |
| `3.0.0-beta.*` / `beta` | v3 预发布，有破坏性变更 | 否 |
| `latest` | 已弃用，指向 v1 | 否 |
| `nightly` / `nightly3` | 日常构建，仅供测试 | 否 |

完整标签见[标签列表](https://xuanyuan.cloud/r/louislam/uptime-kuma/tags?xy_from=uptime-kuma-docker-deploy)。这一版说明见 [GitHub Release 2.5.13](https://github.com/louislam/uptime-kuma/releases/tag/2.5.13)。标签策略见上游 [Docker Tags](https://github.com/louislam/uptime-kuma/wiki/Docker-Tags) 维基。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=uptime-kuma-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/louislam/uptime-kuma:2.5.13
```

Ubuntu 24.04 上拉取完成：

```text
2.5.13: Pulling from louislam/uptime-kuma
aa8340eb347a: Pull complete
5dd16e95d31e: Pull complete
c9a78f3bb6b3: Pull complete
dd051e1b8c92: Pull complete
e82bdafc81fb: Pull complete
076cba098ace: Pull complete
10137e1bd11b: Pull complete
0c4023204e5b: Pull complete
9154acfb7f6b: Pull complete
aa4e89108622: Pull complete
72f3c2dd1b0c: Pull complete
cce880541c96: Pull complete
7d8de081ecaa: Pull complete
96b2c12db395: Pull complete
9e776a6cbb56: Pull complete
44136fa355b3: Already exists
973905d408e1: Download complete
Digest: sha256:d4cc60d8f4f2b103425ae4206ddbb2f2cc8f01b3280c7b9f9b4f1a5dc9eb279e
Status: Downloaded newer image for docker.xuanyuan.run/louislam/uptime-kuma:2.5.13
docker.xuanyuan.run/louislam/uptime-kuma:2.5.13
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=uptime-kuma-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/uptime-kuma`**。macOS 用 **`~/docker/uptime-kuma`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `data/` | `/app/data` | 数据库、配置与监控历史 |

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/uptime-kuma/data
cd /www/wwwroot/uptime-kuma
```

macOS：

```bash
mkdir -p ~/docker/uptime-kuma/data
cd ~/docker/uptime-kuma
```

`data/` 必须落在本地磁盘。

### 2. 写入 compose.yaml

`3001:3001` 表示宿主机 **3001** 对应容器内 **3001**。若该宿主机端口已被占用，把左侧改成空闲端口（例如 `"13001:3001"`），访问时用新的宿主机端口。

```bash
cd /www/wwwroot/uptime-kuma
cat > compose.yaml <<'EOF'
services:
  uptime-kuma:
    image: docker.xuanyuan.run/louislam/uptime-kuma:2.5.13
    container_name: uptime-kuma
    restart: unless-stopped
    volumes:
      - ./data:/app/data
    ports:
      - "3001:3001"
EOF
```

| 配置 | 说明 |
|------|------|
| `image` | 固定 `2.5.13` |
| `./data` | 持久化数据库与配置 |
| `3001:3001` | Web 管理入口 |
| `restart: unless-stopped` | 异常退出或重启宿主机后自动拉起 |

### 3. 启动

```bash
cd /www/wwwroot/uptime-kuma
docker compose up -d
docker compose ps
docker compose logs --tail 80 uptime-kuma
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network uptime-kuma_default Created
 ✔ Container uptime-kuma       Started

NAME          IMAGE                                             COMMAND                  SERVICE       CREATED          STATUS                            PORTS
uptime-kuma   docker.xuanyuan.run/louislam/uptime-kuma:2.5.13   "/usr/bin/dumb-init …"   uptime-kuma   14 seconds ago   Up 9 seconds (health: starting)   0.0.0.0:3001->3001/tcp, [::]:3001->3001/tcp
```

刚启动时 `STATUS` 可能是 `health: starting`。日志里会先出现多条数据库补丁记录，补丁结束后可见：

```text
Welcome to Uptime Kuma
Your Node.js version: 22.23.5
[SERVER] INFO: Env: production
[SERVER] INFO: Uptime Kuma Version: 2.5.13
[DB] INFO: Database Patched Successfully
[SERVER] INFO: No user, need setup
[SERVER] INFO: Listening on:
[SERVER] INFO: -  http://localhost:3001
[SERVER] INFO: Redirect to setup page
```

出现 `Listening` 与 `Redirect to setup page` 后，再打开浏览器。

## 访问与初始化

在浏览器打开：

```text
http://服务器IP:3001
```

本机可用 `http://127.0.0.1:3001`。

### 1. 选择数据库

首次进入安装向导。语言可先选「简体中文」。数据库有三项：**Embedded MariaDB**、**MariaDB/MySQL**、**SQLite**。家用或小规模部署选 **SQLite**，再点「下一步」。

![Uptime Kuma 安装向导：选择 SQLite 并进入下一步](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-1.webp)

点「下一步」后，页面提示「正在配置数据库中」。这是向导在初始化你刚选的库，与容器启动时日志里的补丁不是同一步；等进度结束即可。

![Uptime Kuma 选择数据库后等待配置完成](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-2.webp)

### 2. 创建管理员

配置结束后进入「创建管理员账户」。填写用户名与密码（实测用户名为 `xuanyuan-cloud`），再点「创建」。该账号即管理员，没有官方默认口令。

![Uptime Kuma 创建管理员账户：填写用户名与密码后点创建](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-3.webp)

需要双因素认证时，登录后在设置里开启。

### 3. 进入仪表盘

创建成功后进入「仪表盘」。左侧提示还没有监控项，右侧「状态速览」均为 0。接下来点左侧「添加监控项」。

![Uptime Kuma 仪表盘：尚无监控项，点添加监控项开始配置](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-4.webp)

### 4. 添加第一条监控

监控类型选 **HTTP(s)**。填写「友好名称」与 URL，心跳间隔可用默认 **60** 秒，再点「保存」。实测使用名称「百度官网」、URL `https://baidu.com`。部分站点会对探测返回 **403**，见「常见问题」。

![Uptime Kuma 添加 HTTP(s) 监控：填写友好名称、URL 与间隔后保存](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-5.webp)

保存后打开该监控详情。首次心跳完成前，状态可能仍是「未知」，响应与在线率显示 N/A：

![Uptime Kuma 监控刚保存：等待首次心跳，状态仍为未知](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-6.webp)

探测成功后状态变为「正常」，可查看当前响应时间、在线率，以及证书与域名到期信息。事件里会出现 `200 - OK` 一类记录。

![Uptime Kuma 监控详情：状态正常，查看响应时间、在线率与证书信息](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-7.webp)

### 5. 可选：常规设置

点右上角用户菜单，进入「设置」→「常规」。确认显示时区与服务器时区（实测为 `Asia/Shanghai`），按需改入口页、主站 URL，再点「保存」。

![Uptime Kuma 设置常规：确认时区并保存](https://img.xuanyuan.cloud/docker/blog/uptime-kuma/uptime-kuma-8.webp)

需要对外展示时，在顶部「状态页面」里挑选监控并发布。通知渠道在「设置」→「通知」里按需添加。

## 备选：docker run

没有 Compose 时可用下面命令。目录、端口与镜像与上文相同。若 Compose 已在跑，先到工作目录执行 `docker compose down`，再跑这些命令，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/uptime-kuma/data

docker run -d 
  --name uptime-kuma 
  --restart unless-stopped 
  -p 3001:3001 
  -v /www/wwwroot/uptime-kuma/data:/app/data 
  docker.xuanyuan.run/louislam/uptime-kuma:2.5.13
```

查看状态：

```bash
docker ps --filter name=uptime-kuma
docker logs --tail 80 uptime-kuma
```

## 常见问题

**Q1：为什么访问地址是 3001？**

容器内默认监听 **3001**，本文宿主机也用 **3001**。若与本机其他服务冲突，把 Compose 左侧端口改成空闲值后再 `docker compose up -d`，并用新端口访问。

**Q2：页面打不开？**

看 `docker compose ps` 是否在运行。马上退出时看 `docker compose logs --tail 80 uptime-kuma`。刚启动时可能是 `health: starting`，等日志出现 `Listening` 再访问。同时确认防火墙与安全组放行宿主机端口。

**Q3：可以把 data 放到 NFS 吗？**

不可以。官方不支持把数据目录挂到 NFS 等网络文件系统。请映射到本机目录或 Docker volume。

**Q4：监控显示故障，日志是 403？**

目标站点可能拦截容器发出的探测。实测对部分站点会得到 `Request failed with status code 403`。可换一个允许探测的 URL，或在该监控的 HTTP 选项里按站点要求调整请求头后再保存。

**Q5：为什么不要用 `latest`？**

上游标明 `latest` 已弃用，且指向 v1。v2 请用具体版本如 `2.5.13`。从 v1 升到 v2 前，先阅读上游迁移说明。

**Q6：slim 和完整版怎么选？**

完整版带内嵌 Chromium（浏览器引擎类监控）等能力，体积更大。不需要这些能力时可改用 `2.5.13-slim`，但须自行评估是否还要外接数据库或 Chromium。本文主路径使用完整版 `2.5.13`。

**Q7：如何升级？**

先备份整个 `data/` 目录，把 Compose 与 `docker pull` 中的标签改成目标版本，再执行：

```bash
cd /www/wwwroot/uptime-kuma
docker compose pull
docker compose up -d
```

跨大版本（例如 v2 → v3 beta）前，先阅读对应 Release 与迁移指南。

**Q8：如何停止？**

还要保留监控数据时，不要删除 `data/`：

```bash
cd /www/wwwroot/uptime-kuma
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/uptime-kuma
```

## 命令速查

```bash
docker pull docker.xuanyuan.run/louislam/uptime-kuma:2.5.13

cd /www/wwwroot/uptime-kuma
docker compose up -d
docker compose ps
docker compose logs --tail 80 uptime-kuma
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器入口是 `http://服务器IP:3001`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [louislam/uptime-kuma 镜像页](https://xuanyuan.cloud/r/louislam/uptime-kuma?xy_from=uptime-kuma-docker-deploy) | [https://xuanyuan.cloud/r/louislam/uptime-kuma](https://xuanyuan.cloud/r/louislam/uptime-kuma?xy_from=uptime-kuma-docker-deploy) |
| [louislam/uptime-kuma 中文镜像页](https://xuanyuan.cloud/zh/r/louislam/uptime-kuma?xy_from=uptime-kuma-docker-deploy) | [https://xuanyuan.cloud/zh/r/louislam/uptime-kuma](https://xuanyuan.cloud/zh/r/louislam/uptime-kuma?xy_from=uptime-kuma-docker-deploy) |
| [louislam/uptime-kuma 标签列表](https://xuanyuan.cloud/r/louislam/uptime-kuma/tags?xy_from=uptime-kuma-docker-deploy) | [https://xuanyuan.cloud/r/louislam/uptime-kuma/tags](https://xuanyuan.cloud/r/louislam/uptime-kuma/tags?xy_from=uptime-kuma-docker-deploy) |
| [Docker Hub · louislam/uptime-kuma](https://hub.docker.com/r/louislam/uptime-kuma) | [https://hub.docker.com/r/louislam/uptime-kuma](https://hub.docker.com/r/louislam/uptime-kuma) |
| [GitHub · louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | [https://github.com/louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) |
| [Release 2.5.13](https://github.com/louislam/uptime-kuma/releases/tag/2.5.13) | [https://github.com/louislam/uptime-kuma/releases/tag/2.5.13](https://github.com/louislam/uptime-kuma/releases/tag/2.5.13) |
| [Wiki · Docker Tags](https://github.com/louislam/uptime-kuma/wiki/Docker-Tags) | [https://github.com/louislam/uptime-kuma/wiki/Docker-Tags](https://github.com/louislam/uptime-kuma/wiki/Docker-Tags) |
| [Wiki · Environment Variables](https://github.com/louislam/uptime-kuma/wiki/Environment-Variables) | [https://github.com/louislam/uptime-kuma/wiki/Environment-Variables](https://github.com/louislam/uptime-kuma/wiki/Environment-Variables) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=uptime-kuma-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=uptime-kuma-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/uptime-kuma-docker-deploy?xy_from=uptime-kuma-docker-deploy)

*本文基于 [louislam/uptime-kuma:2.5.13](https://xuanyuan.cloud/r/louislam/uptime-kuma?xy_from=uptime-kuma-docker-deploy)，以 **2.5.13** 版本实测，**Node.js 22.23.5**，测试平台 **Ubuntu 24.04** Linux。*


