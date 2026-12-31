# Docker 部署呆呆面板：轻松搭建定时任务与脚本托管平台

![Docker 部署呆呆面板：轻松搭建定时任务与脚本托管平台](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel.webp)

*分类: Docker部署教程 | 标签: 呆呆面板,Daidai Panel,linzixuanzz/daidai-panel,Docker,轩辕镜像,定时任务,私有化部署,部署教程 | 发布时间: 2026-12-29 20:23:22*

> 呆呆面板（Daidai Panel）是一款面向个人与小团队的开源定时任务管理平台，旨在统一托管 Python、Node.js、Shell、TypeScript 与 Go 脚本，并通过 Cron 调度、环境变量、依赖管理和 Git 订阅简化自动化任务的运行与维护。本文将介绍如何通过 Docker Compose 快速部署呆呆面板，搭建私有定时任务与脚本托管平台，帮助个人开发者、NAS 用户和运维人员更高效地管理签到、数据同步与告警任务，适合家庭服务器、NAS 及单机 Docker 等场景。

## 呆呆面板是什么

呆呆面板（Daidai Panel）是由 linzixuanzz 开源维护的轻量级定时任务管理平台，采用 Go（Gin）+ Vue 3（Element Plus）+ SQLite 架构。它把脚本托管、Cron 调度、执行日志、环境变量、Git 订阅、依赖安装和消息通知放在同一套网页里，面板数据保存在一个目录中。

与把命令写进系统 crontab 不同，呆呆面板把脚本、变量和调度记录统一收进数据库，任务执行时自动注入环境变量并留存日志；它的功能设计参考了青龙面板，但后端用容器内的 Nginx 加 Go 二进制托管，数据直接落盘到 SQLite，不需要单独部署数据库。

## 呆呆面板能做什么

- **用 Cron 调度脚本**：按标准 Cron 表达式执行任务，支持重试、超时、定时停止、任务依赖、前后置钩子和多实例并发控制。
- **在线编写与调试脚本**：内置代码编辑器，支持 Python、Node.js（含 `.mjs`）、Shell、TypeScript 和 Go 脚本，可新建、上传、重命名、拖拽移动文件并查看调试输出。
- **集中管理环境变量与依赖**：变量支持分组、排序、敏感值遮蔽和批量导入导出（兼容青龙格式）；Python、Node.js 依赖与 Linux 系统包可以在面板里安装和卸载。
- **从 Git 仓库同步脚本**：通过订阅定期拉取脚本仓库或单文件，支持 SSH 密钥、Access Token、白名单、黑名单与依赖规则过滤。
- **通知、接口与系统安全**：内置 Bark、Telegram、Server酱、企业微信、钉钉、飞书等 22 种通知渠道，提供 Open API 与内置 MCP 服务，并支持 2FA、IP 白名单、登录日志、多设备会话和定时备份。

## 为什么要使用呆呆面板

在服务器上跑定时任务，常见做法是给每个脚本配一条 crontab。任务一多，脚本文件、解释器路径、依赖包、环境变量和执行日志分散在不同用户与目录里；换一台机器或者重装系统时，往往要先回想每条任务当时是怎么配的。签到类脚本需要频繁更新 Cookie，依赖装错版本要进容器排查，任务失败后又只能翻日志文件。

呆呆面板把这些内容集中到一个网页里：任务、脚本、变量、依赖与日志各有固定入口，数据落在 `Dumb-Panel` 目录，迁移时复制这个目录即可。

它适合在家庭服务器、NAS 或一台常开的云服务器上运行，管理签到、API 调用、数据抓取、备份、磁盘巡检和消息推送等任务。需要公网多人协作或高可用时，还要额外配置 HTTPS 反向代理、备份与监控。

## 使用 Docker 部署呆呆面板

呆呆面板提供官方容器镜像，镜像内已经包含 Nginx、Go 后端以及脚本运行时所需的基础组件，宿主机不需要单独安装 Python 或 Node.js。部署前准备好 Docker 环境和一个用于保存面板数据的目录；如果计划从公网访问，还要准备带 HTTPS 的反向代理。

接下来用 Docker Compose 配置运行参数并启动容器，首次进入面板创建管理员后，就可以添加脚本、配置定时任务并安装依赖。

---

## 环境要求

本文使用 **`linzixuanzz/daidai-panel:4.1.3`** 版本实测，测试平台为 **Ubuntu 24.04** Linux；使用 macOS 时，把工作目录换成 `~/docker/daidai-panel`。

| 项目     | 说明                                                                                                         |
| ------ | ---------------------------------------------------------------------------------------------------------- |
| 系统     | Linux（正文在 Ubuntu 24.04 实测）或 macOS                                                                          |
| 架构     | Alpine 标签支持 `linux/amd64`、`linux/arm64`、`linux/386`、`linux/arm/v7`；Debian 标签支持 `linux/amd64`、`linux/arm64` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                                                       |
| 端口     | 宿主机 **5700** → 容器 **5700**（容器内 Nginx）；容器内 Go 后端 **5701** 不对外                                               |
| 工作目录   | `/www/wwwroot/daidai-panel`（macOS 用 `~/docker/daidai-panel`）                                               |
| 数据卷    | `./Dumb-Panel` → `/app/Dumb-Panel`，数据库、脚本、依赖、日志与备份都在这个目录                                                   |
| 账号     | 无默认账号密码；首次访问时创建管理员                                                                                         |
| 依赖     | 不需要额外的数据库容器                                                                                                |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=daidai-panel-docker-deploy)。

先确认宿主机 **5700** 端口没有被占用：

```bash
ss -tlnp | grep ':5700\b'
```

命令没有输出表示端口空闲。若已有输出，只改 Compose 端口映射冒号前的宿主机端口，例如 `"5701:5700"`，访问地址随之改为 `http://服务器IP:5701`。

> **镜像页的部署示例对应早期版本**：镜像页中文说明里的 Python + Flask 技术栈、`5700:7100` 端口映射、`/dd/*` 挂载和 `GUNICORN_*` 环境变量都属于旧架构，不适用于当前镜像；本文按 4.x 的 Nginx + Go 架构写，逐条差异见「常见问题 FAQ」Q4。

## 标签怎么选

新部署使用 **`4.1.3`**。它于 2026-12-29 发布，基于 Alpine、Python 3.12、精简工具档位，覆盖 `linux/amd64`、`linux/arm64`、`linux/386` 与 `linux/arm/v7`。`latest` 当前与 `4.1.3` 指向同一份镜像，下次发版后会移动，因此命令里写 `4.1.3`。

镜像标签由「版本号 + 可选后缀」组成：无后缀是 Alpine 精简版，`-full` 是带编译工具链的完整版，`-3.10`、`-3.11`、`-all` 指定镜像内置的 Python 版本，`debian` 前缀把基础系统换成 Debian。

| 固定版本标签                                                     | 基础系统   | Python             | 工具档位 | 适用场景                                        |
| ---------------------------------------------------------- | ------ | ------------------ | ---- | ------------------------------------------- |
| **`4.1.3`**                                                | Alpine | 3.12               | 精简   | 默认选择；Python、Node.js、Shell、TypeScript 常规脚本   |
| `4.1.3-full`                                               | Alpine | 3.12               | 完整   | 跑 Go 任务，或安装需要现场编译原生扩展的依赖                    |
| `4.1.3-3.10`、`4.1.3-3.11`                                  | Alpine | 3.10 / 3.11        | 精简   | 脚本或依赖要求固定 Python 版本                         |
| `4.1.3-all`                                                | Alpine | 3.10 / 3.11 / 3.12 | 精简   | 多个脚本分别需要不同 Python 版本                        |
| `4.1.3-debian`                                             | Debian | 3.12               | 精简   | Playwright / Chromium，或只发布 glibc 预编译包的科学计算库 |
| `4.1.3-debian-full`                                        | Debian | 3.12               | 完整   | 需要 Debian 运行时，同时需要 C/C++ 编译工具链              |
| `4.1.3-debian-3.10`、`4.1.3-debian-3.11`、`4.1.3-debian-all` | Debian | 3.10 / 3.11 / 三版本  | 精简   | Debian 上指定 Python 版本                        |

- 精简版包含目标 Python 与 pip/venv、Node.js/npm、`apk` 或 `apt`、Git/SSH、bash、curl、Nginx 和基础运行库；不含 Go、Docker CLI、wget、C/C++ 编译链、make、Linux 头文件与 pkg-config。
- 完整版在精简版基础上增加 Go/gofmt、Docker CLI、wget、C/C++ 编译链、make、Linux 头文件和 pkg-config。两个档位都不含 CMake，需要时在面板「依赖管理 → Linux」页签安装。
- 自 v3.0.0 起，Go 任务必须使用完整版标签，即 `4.1.3-full` 或 `4.1.3-debian-full`。
- `linux/386` 与 `linux/arm/v7` 只有 `4.1.3`、`4.1.3-full` 可选；`-3.10`、`-3.11`、`-all` 和 Debian 标签只发布 `linux/amd64`、`linux/arm64`。
- 官方还会同步推送 `latest`、`debian`、`latest-full` 等浮动标签；`latest3.10`、`debian3.10` 这类旧别名仅作兼容保留。新部署按上面的固定版本标签写。

完整标签见 [标签列表](https://xuanyuan.cloud/r/linzixuanzz/daidai-panel/tags?xy_from=daidai-panel-docker-deploy)，版本说明见 [Release v4.1.3](https://github.com/linzixuanzz/daidai-panel/releases/tag/v4.1.3)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=daidai-panel-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
```

拉取输出如下（Ubuntu 24.04 实测，逐层解压完成后以 `Digest` 与 `Status` 收尾）：

```text
4.1.3: Pulling from linzixuanzz/daidai-panel
74c614fb2c68: Pull complete
27508d47ed68: Pull complete
5a6992439023: Pull complete
75041fe5bdc1: Pull complete
7075751c2b8b: Pull complete
365267c81ecb: Pull complete
7dbe42de8980: Pull complete
5f7683cb92f7: Pull complete
4f4fb700ef54: Pull complete
3d74aa6e244c: Pull complete
980f51238bd9: Pull complete
f685bc715359: Pull complete
90bbd40f1f57: Pull complete
6a1004a0cdde: Pull complete
61b5c8335dea: Pull complete
44136fa355b3: Download complete
266c18a3b0e0: Download complete
Digest: sha256:20f007e3c1165d3bf8d0a4122f5496311e2704652984662af72bcc464ac33e0b
Status: Downloaded newer image for docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
```

`Digest` 前 12 位 `20f007e3c116` 即镜像 ID，与下面 `docker images` 显示的一致。

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
```

```text
IMAGE                                                ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3   20f007e3c116        567MB          160MB
```

镜像 ID 为 `20f007e3c116`。较新的 Docker Engine 把体积拆成两列：`DISK USAGE` 是镜像解压后在磁盘上占用的空间（567MB），`CONTENT SIZE` 是从仓库下载的压缩层大小（160MB）；旧版本只有一列 `SIZE`，对应磁盘占用。

如果拉取时提示认证失败或权限不足，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=daidai-panel-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=daidai-panel-docker-deploy) 处理。

## Docker Compose 部署

工作目录使用 `/www/wwwroot/daidai-panel`，macOS 用 `~/docker/daidai-panel`。主路径启动一个 `daidai-panel` 容器，面板数据统一放在 `./Dumb-Panel`，不需要额外的数据库容器。

### 创建目录

容器默认以 root 运行，写进 `Dumb-Panel` 的文件属主也是 root；把目录建在当前用户下只是为了在宿主机上查看和打包方便。需要降权时再按「常见问题 FAQ」Q11 设置 `PUID` 与 `PGID`。

```bash
sudo mkdir -p /www/wwwroot/daidai-panel/Dumb-Panel
sudo chown -R "$USER":"$USER" /www/wwwroot/daidai-panel
cd /www/wwwroot/daidai-panel
```

### 写入 compose.yaml

```bash
cat > compose.yaml <<'EOF'
services:
  daidai-panel:
    image: docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
    container_name: daidai-panel
    restart: unless-stopped
    ports:
      - "5700:5700"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./Dumb-Panel:/app/Dumb-Panel
    logging:
      driver: json-file
      options:
        max-size: "5m"
        max-file: "10"
EOF
```

| 配置                             | 作用                                                                  |
| ------------------------------ | ------------------------------------------------------------------- |
| `image`                        | 使用固定的 `4.1.3` 版本                                                    |
| `container_name`               | 容器名固定为 `daidai-panel`，后续 `docker exec` 与 `ddp` 命令都使用这个名称            |
| `"5700:5700"`                  | 宿主机 **5700** → 容器内 Nginx **5700**；宿主机端口被占用时只改冒号前的端口，如 `"5701:5700"` |
| `TZ`                           | 时区设为 `Asia/Shanghai`；Cron 计划时间按容器时区计算，务必显式设置                        |
| `./Dumb-Panel:/app/Dumb-Panel` | SQLite 数据库、脚本、依赖、日志与备份的保存目录                                         |
| `logging`                      | Docker 自身日志单文件 `5m`，保留 `10` 个，避免日志无限增长                              |

容器内 Nginx 的端口由 `PANEL_PORT` 控制，默认 `5700`；只改宿主机端口时保持 `-p` 右侧不变，不要把容器内的 `SERVER_PORT`（默认 `5701`）当成对外端口。


### 启动与查看日志

```bash
cd /www/wwwroot/daidai-panel
docker compose up -d
docker compose ps
docker compose logs --tail 80
```

`docker compose up -d` 会先创建默认网络，再启动容器（实测输出）：

```text
[+] up 2/2
 ✔ Network daidai-panel_default Created
 ✔ Container daidai-panel       Started
```

`docker compose ps` 中 `STATUS` 为 `Up`、端口一栏出现 `0.0.0.0:5700->5700/tcp, [::]:5700->5700/tcp` 即已启动：

```text
NAME           IMAGE                                                COMMAND                SERVICE        CREATED         STATUS                            PORTS
daidai-panel   docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3   "/app/entrypoint.sh"   daidai-panel   8 seconds ago   Up 5 seconds (health: starting)   0.0.0.0:5700->5700/tcp, [::]:5700->5700/tcp
```

括号里的 `health: starting` 是镜像自带健康检查仍在探测，不影响访问；`COMMAND` 为 `/app/entrypoint.sh`，即容器入口脚本。

`docker compose logs --tail 80` 打印入口脚本与 Go 后端的启动记录（关键行节选）：

```text
daidai-panel  | 2026/12/29 20:05:39 [entrypoint] 检测到 /app/config.yaml 含相对路径（database.path / data.dir 未指向绝对位置），重写为绝对路径以恢复数据访问
daidai-panel  | 2026/12/29 20:05:40 config loaded: path=/app/config.yaml db=/app/Dumb-Panel/daidai.db data_dir=/app/Dumb-Panel
daidai-panel  | [INFO] 2026/12/29 20:05:40 backup scheduler initialized
daidai-panel  | [INFO] 2026/12/29 20:05:40 log cleanup worker started (interval: 6h)
daidai-panel  | [INFO] 2026/12/29 20:05:40 panel auto update watcher started (interval: 1h)
daidai-panel  | [INFO] 2026/12/29 20:05:40 自动检测到前端目录: /app/web
daidai-panel  | [INFO] 2026/12/29 20:05:40 前端静态目录已挂载: /app/web
daidai-panel  | 呆呆面板已经启动
daidai-panel  | 访问地址：
daidai-panel  | http://127.0.0.1:5701
daidai-panel  | http://localhost:5701
daidai-panel  | http://172.19.0.2:5701
daidai-panel  | 请使用上面显示的宿主机访问地址，不要直接使用容器内端口 5700/5701。
```

几行日志分别对应：

- `config loaded: ... db=/app/Dumb-Panel/daidai.db data_dir=/app/Dumb-Panel`：数据目录已按 `compose.yaml` 的卷落到宿主机 `./Dumb-Panel`，挂载生效。
- `自动检测到前端目录: /app/web` 与 `呆呆面板已经启动`：前端静态文件与 Go 后端都已就绪。
- 日志末尾的 `5701` 是容器内 Go 后端端口，`172.19.0.2` 是容器在默认网桥里的地址，两者都没有映射到宿主机。从浏览器或 `curl` 访问时一律走宿主机 **5700**，不需要因为日志里的数字改端口映射。
- 首行 `[entrypoint]` 是入口脚本把 `config.yaml` 里的相对路径改写为绝对路径，属正常启动流程，不需要处理。

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5700/
```

实测返回 `200`，表示 Nginx 已经能返回面板页面。返回 `000` 或连接失败时，先看 `docker compose ps` 是否为 `Up`，再看 `docker compose logs --tail 80` 的报错。首次启动后，宿主机的 `Dumb-Panel` 目录会生成数据库和运行文件：

```bash
ls -la /www/wwwroot/daidai-panel/Dumb-Panel
```

```text
total 1800
drwxr-xr-x 7 root root    4096 Dec 29 12:05 .
drwxr-xr-x 3 root root    4096 Dec 29 12:05 ..
drwxr-xr-x 2 root root    4096 Dec 29 12:05 backups
-rw-r--r-- 1 root root    4096 Dec 29 12:05 daidai.db
-rw-r--r-- 1 root root   32768 Dec 29 12:05 daidai.db-shm
-rw-r--r-- 1 root root 1767512 Dec 29 12:05 daidai.db-wal
drwxr-xr-x 5 root root    4096 Dec 29 12:05 deps
-rw------- 1 root root      64 Dec 29 12:05 .jwt_secret
drwxr-xr-x 2 root root    4096 Dec 29 12:05 logs
-rw-r--r-- 1 root root     331 Dec 29 12:05 panel.log
drwxr-xr-x 2 root root    4096 Dec 29 12:05 run
drwxr-xr-x 2 root root    4096 Dec 29 12:05 scripts
```

```text
Dumb-Panel/
├── daidai.db          # SQLite 数据库：账号、任务、变量与系统设置
├── daidai.db-shm      # SQLite WAL 模式的共享内存文件，随数据库自动生成
├── daidai.db-wal      # SQLite WAL 日志，随数据库自动生成
├── .jwt_secret        # 自动生成的 JWT 签名密钥（权限 600）
├── panel.log          # 面板运行日志
├── deps/              # 面板里安装的 Python / Node.js 依赖
├── scripts/           # 脚本文件
├── logs/              # 任务执行日志
├── run/               # 运行时文件
└── backups/           # 数据备份
```

容器默认以 root 运行，所以首次生成的这些文件属主都是 `root`；`daidai.db-shm` 与 `daidai.db-wal` 是 SQLite 开启 WAL 后的伴生文件，备份或迁移时与 `daidai.db` 一起复制即可。

这个目录是升级与迁移的核心：保留 `Dumb-Panel` 就保留了整个面板状态，删除它等同于重置面板。

## 浏览器首次初始化

```text
http://服务器IP:5700
```

本机访问用 `http://127.0.0.1:5700`。在云服务器上使用时，需要在安全组和宿主机防火墙放行 **5700/tcp**。面板默认只提供 HTTP，不建议把 5700 直接暴露到公网，公网访问按「安全、备份与升级」配置 HTTPS 反向代理。

### 创建管理员

呆呆面板没有默认账号和密码，第一次打开会进入「初始化管理员」页面，页面底部标注当前版本 `v4.1.3`。依次填写用户名、密码与确认密码，点击「初始化并登录」，账号创建完成后会直接进入面板。

![呆呆面板首次访问：初始化管理员页面，填写用户名、密码与确认密码](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-1.webp)

进入面板后，管理员可以在系统设置中继续添加账号、调整安全选项和查看面板版本。

## 主界面与核心功能

面板左侧导航分三组：运行（仪表板、定时任务、后台进程、执行日志）、资源（脚本管理、订阅管理、环境变量、配置文件、依赖管理）和其他（主题工坊、接口文档、个人设置）。系统设置、通知渠道、Open API 应用都在「配置文件」里，官方文档称这块为「系统设置」，下文沿用后者的叫法。

### 仪表板

登录后的首页是仪表板。顶部是任务健康分与任务总数、今日执行、成功率等统计，下方是执行趋势、需要关注的任务与未来 24 小时调度，另有实时的 CPU、内存、磁盘监控。卡片可以拖拽排序，并支持大屏模式；失败任务可以在「需要关注」里直接重跑。

![呆呆面板仪表板：健康分、任务总数、执行趋势、需要关注与左侧功能导航](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-2.webp)

### 定时任务与脚本

「脚本管理」是在线代码编辑器，支持 Python、Node.js（含 `.mjs`）、Shell、TypeScript 和 Go 脚本，可以新建、重命名、删除、上传文件，也能把文件拖进目录移动，并保留脚本版本。

「定时任务」负责调度。新建任务时先在「基本信息」里填写任务名称与执行命令：执行命令写脚本文件名（如 `hello.sh`）即可，面板按扩展名自动选择解释器，也可以填 `python3 script.py` 这样的完整命令。定时规则同时接受 6 段（秒 分 时 日 月 周）和 5 段（分 时 日 月 周）两种 Cron 写法，页面会实时显示下次执行时间，并提供「每5分钟」等快捷规则与可视化编辑；不支持 `@daily`、`@every 1h` 这类简写。重试、超时、任务依赖、前后置脚本在弹窗的其他页签里配置，「定时停止」留空表示不自动停止。

一个最小示例如下：

1. 打开「脚本管理」，新建一个名为 `hello.sh` 的脚本，内容保存为：

```bash
#!/bin/sh
echo "hello daidai-panel $(date '+%F %T')"
```

2. 打开「定时任务」，点「新建任务」，任务名称填 `hello`，执行命令填 `hello.sh`，定时类型保持「常规定时」，定时规则填 `0 */5 * * * *`（6 段写法，每 5 分钟执行一次）。
3. 保存后在任务列表里手动运行一次，执行日志会实时输出；也可以到「执行日志」查看历史记录与耗时。

定时规则按容器时区（`TZ`）解释，时区不对会整体偏 8 小时，排查方法见「常见问题 FAQ」Q3。

![呆呆面板新建定时任务：在「基本信息」填写任务名称、执行命令与定时规则](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-3.webp)

![呆呆面板脚本管理：左侧脚本文件列表，右侧在线编辑器，可新建脚本并调试运行](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-4.webp)

如果要运行 Go 脚本，需要按「标签怎么选」换成 `4.1.3-full` 或 `4.1.3-debian-full`；默认的 `4.1.3` 精简版不带 Go 工具链。

### 环境变量与依赖管理

「环境变量」用来保存脚本运行时要用的配置，支持分组、拖拽排序、敏感值默认遮蔽，以及兼容青龙格式的批量导入导出。任务执行时，变量会自动注入到脚本环境中，签到类任务更新 Cookie 时不必再修改脚本文件。

「依赖管理」分 Node.js、Python3 与 Linux 三个页签：Python 依赖走 pip/venv，Node.js 依赖走 npm，Linux 系统包由面板自动识别容器内的包管理器（Alpine 上是 `apk`，Debian 上是 `apt`）。点「新增依赖」填包名即可安装，依赖落在 `Dumb-Panel/deps`，升级镜像时保留。需要直接在网页里执行命令时，管理员可到「系统设置 → 任务运行」开启「系统命令行」（默认关闭，开启时需验证密码）。

![呆呆面板依赖管理：按 Node.js、Python3、Linux 页签查看并安装脚本依赖](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-5.webp)

安装依赖遇到编译错误时，先在「标签怎么选」里确认当前镜像档位与基础系统，再按「常见问题 FAQ」Q5、Q6 处理。

### 订阅管理与通知

「订阅管理」可以从 Git 仓库或单个文件拉取脚本，并支持 Cron 定期同步、SSH 密钥或 Access Token 鉴权、白名单与黑名单过滤，以及对应青龙 `ql repo` 第 2、3、4 个参数的依赖规则。订阅拉取到的脚本在文件头声明了 cron 时按声明建任务，未声明时按订阅设置的默认 Cron 规则建任务。

「通知渠道」内置 Bark、Telegram、Server酱、企业微信、钉钉、飞书等 22 种渠道，既可以把通知统一绑定到全局，也可以为单个任务单独指定渠道；`4.1.3` 支持在批量设置通知时一起修改通知渠道。脚本执行成功、失败或超时时，结果可以主动推送到手机或群里，不必一直盯着面板。

### 开放接口、MCP 与系统设置

「接口文档」把面板的 Open API 按分组列在一个页面里，当前版本共 137 个接口：左侧选接口，右侧看请求示例、响应字段与返回示例，页面开头给出了对接流程——先在「系统设置」的 Open API 页面创建应用，拿到 App Key 与 App Secret，再用它换取 Token 调接口。内置 MCP 服务默认关闭，开启后 Claude、Cursor 等 AI 客户端可以查询任务、查看日志和巡检失败任务，写入权限需管理员显式放开。

![呆呆面板接口文档：左侧按分组列出 Open API 接口，右侧为请求示例与响应字段](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-7.webp)

「配置文件」里的系统设置还提供 2FA 双因素认证、IP 白名单、登录日志、多设备会话管理、数据备份与恢复、任务运行规则与日志清理。

界面外观由左侧的「主题工坊」管理：内置经典、极光、晨雾、终端、纸墨、呆呆、素白 7 套主题，各有明暗两版，还能调主色、背景、圆角、密度与动效强度，管理员可将当前配置设为全站默认，也能导出、导入主题配置。

![呆呆面板主题工坊：切换经典、极光、晨雾、终端、纸墨、呆呆、素白 7 套主题与明暗模式](https://img.xuanyuan.cloud/docker/blog/daidai-panel/daidai-panel-6.webp)

## 安全、备份与升级

### 安全建议

- **不要直接暴露 5700**：面板本身只提供 HTTP，没有内置 HTTPS。公网访问请放在 Nginx、Caddy 等反向代理后面并启用 HTTPS；反向代理与容器在同一台机器时，可以把端口映射改为 `"127.0.0.1:5700:5700"`，只监听回环地址。
- **只代理容器内 Nginx 的 5700**：宿主机反向代理的目标是 `http://127.0.0.1:5700`，不要绕过 Nginx 直接代理 Go 后端 `5701`，否则 SSE 日志流会中断、鉴权信息也会丢失。
- **反向代理必须关闭缓冲**：SSE 实时日志依赖流式响应，Nginx 需要设置 `proxy_buffering off`，并适当加长 `proxy_read_timeout`。
- **配置可信代理**：面板默认只信任本机转发的 `X-Forwarded-For`。放在 Nginx、宝塔或 Lucky 后面时，到「系统设置 → 代理设置 → 可信代理 CIDR」填入反向代理访问面板时的来源地址（Docker 默认网桥通常是 `172.17.0.1`，不确定时填 `172.16.0.0/12`），否则登录日志和限流看到的都是反向代理地址。
- **收紧账号与入口**：给管理员设置强密码，在系统设置里开启 2FA，必要时配置 IP 白名单；不要把 `Dumb-Panel` 目录、Open API 密钥或 MCP 写权限交给不受信任的人。
- **保护数据目录**：`Dumb-Panel` 里有 SQLite 数据库与 `.jwt_secret`，目录权限不要放开到其他用户；定期备份并保留多份历史副本。

### 反向代理示例

以下配置以宿主机 Nginx 反向代理到本机 5700 端口为例，证书路径按实际替换：

```nginx
server {
    listen 443 ssl http2;
    server_name panel.example.com;

    ssl_certificate     /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:5700;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_buffering off;          # SSE 实时日志必须关闭缓冲
        proxy_read_timeout 300s;
    }
}
```

面板内的「接口文档」「实时日志」等请求需要长连接，`proxy_buffering off` 与 `proxy_read_timeout` 不要省略。

### 备份与迁移

整个面板的状态都在 `Dumb-Panel` 目录里。在不停止服务的情况下打包可能得到不一致的数据库文件，建议先停容器再打包：

```bash
cd /www/wwwroot/daidai-panel
docker compose stop
sudo tar -czf /www/wwwroot/daidai-panel-backup-$(date +%Y%m%d).tar.gz Dumb-Panel
docker compose start
```

面板内也提供数据备份与恢复页面，支持手动备份以及每天、每周、每月的定时备份；习惯命令行时可以使用容器内的 `ddp`：

```bash
docker exec -it daidai-panel ddp backup create --name nightly
docker exec -it daidai-panel ddp backup list
docker exec -it daidai-panel ddp backup restore nightly
```

迁移到另一台机器时，把 `Dumb-Panel` 目录复制到目标机器的 `/www/wwwroot/daidai-panel/`，按本文写好 `compose.yaml` 后执行 `docker compose up -d` 即可沿用原账号、任务与脚本。目标机器的镜像标签建议与源机器保持一致。

### 升级

先按「备份与迁移」备份 `Dumb-Panel`，再把 `compose.yaml` 中的 `image:` 改为新的版本标签，然后拉取并重建容器：

```bash
cd /www/wwwroot/daidai-panel
docker compose pull daidai-panel
docker compose up -d daidai-panel
docker compose logs --tail 80 daidai-panel
```

`Dumb-Panel` 目录不会因重建容器被删除，账号、任务、脚本与已装依赖都会保留。升级后启动异常时，把 `image:` 改回原来的版本标签并重新执行 `docker compose up -d`；如果新版本改动过数据库结构，用升级前的 `Dumb-Panel` 备份恢复。使用 `docker run` 启动的，先停止并删除容器，再用同一数据目录与新标签重新执行「备选：docker run」中的命令。

面板「系统设置 → 概览」里的「检查系统更新」要靠 Watchtower 提供更新接口：精简版镜像不含 Docker CLI，需要在 Compose 里再加一个 **v1.20.0 或更新版本**的 Watchtower 服务，并配置 `PANEL_UPDATE_MANAGER=watchtower`、`CONTAINER_NAME`、`IMAGE_NAME` 与 `WATCHTOWER_*` 变量，面板内一键更新才可用。本文主路径只跑单个面板容器，按上面的命令手动升级即可，排查见 FAQ Q8。


## 备选：docker run

没有 Compose 或只想临时体验时，可以使用 `docker run`。目录、端口与版本都与 Compose 主路径保持一致；已经用 Compose 启动过同名容器时，先在 Compose 工作目录执行 `docker compose down`，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/daidai-panel/Dumb-Panel
sudo chown -R "$USER":"$USER" /www/wwwroot/daidai-panel

docker run -d \
  --name daidai-panel \
  --restart unless-stopped \
  -p 5700:5700 \
  -e TZ=Asia/Shanghai \
  -v /www/wwwroot/daidai-panel/Dumb-Panel:/app/Dumb-Panel \
  --log-driver json-file \
  --log-opt max-size=5m \
  --log-opt max-file=10 \
  docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
```

查看状态、日志并确认端口：

```bash
docker ps --filter name=daidai-panel
docker logs --tail 80 daidai-panel
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5700/
```

然后访问 `http://服务器IP:5700`，按「浏览器首次初始化」创建管理员。用 `docker run` 启动的容器没有 Watchtower 联动，面板内一键更新不可用；长期运行建议改用 Compose 管理配置与升级。

## 常见问题 FAQ

**Q1：浏览器打不开 `http://服务器IP:5700`？**

先在服务器本机执行 `curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5700/`。返回 `200` 说明服务已启动，再从云服务器安全组、宿主机防火墙和访问地址排查；返回 `000` 或连接失败时，执行 `docker compose ps` 确认容器为 `Up` 且端口一栏有 `5700->5700/tcp`，再看 `docker compose logs --tail 80` 是否有报错。宿主机 5700 被占用时，把端口映射改成 `"5701:5700"` 后执行 `docker compose up -d`。

**Q2：没有默认账号密码，忘记管理员密码或用户名怎么办？**

首次访问时自行创建管理员，没有预置账号。忘记用户名或密码时，在容器运行中执行：

```bash
docker exec -it daidai-panel ddp list-users
docker exec -it daidai-panel ddp reset-password 用户名 新密码
```

用户名也要改时用 `docker exec -it daidai-panel ddp reset-username 原用户名 新用户名`；开启两步验证后无法登录时，可用 `docker exec -it daidai-panel ddp disable-2fa 用户名` 临时关闭 2FA，再重新绑定。

**Q3：定时任务的时间比北京时间差 8 小时？**

Cron 计划按容器内时区计算。先确认容器时区：

```bash
docker exec daidai-panel date
```

如果输出不是 `CST` 或不是本地时间，检查 `compose.yaml` 是否保留了 `- TZ=Asia/Shanghai`，改完后执行 `docker compose up -d` 让容器按新环境变量重建。用 `docker run` 启动的同样要带 `-e TZ=Asia/Shanghai`。

**Q4：镜像页里的 `5700:7100`、`/dd/data`、`GUNICORN_WORKERS` 还能用吗？**

那些是早期版本镜像文档的内容，不适用于当前 `4.x` 镜像，按本文的 `5700:5700` 与 `./Dumb-Panel:/app/Dumb-Panel` 配置即可。`GUNICORN_WORKERS`、`GUNICORN_THREADS` 在当前版本中没有作用；如果确实想让容器内的 Nginx 监听 7100 并映射出去，需要同时改两处：`-p 7100:7100` 与 `-e PANEL_PORT=7100`。`SERVER_PORT`（默认 `5701`）是容器内 Go 后端端口，不要修改。

**Q5：在面板里装 pip 包报 `Failed building wheel`、`gcc: not found` 或 `CMake must be installed`？**

这类报错说明该包在当前平台没有可直接使用的预编译 wheel，pip 回退到下载源码编译，而镜像缺少编译工具。优先把镜像换成 Debian 标签 `4.1.3-debian` 或 `4.1.3-debian-full`，多数科学计算包在 Debian 上可直接下载预编译 wheel；仍要现场编译时，到面板「依赖管理 → Linux」页签安装编译工具链（Alpine 装 `build-base`、`linux-headers`、`cmake`；Debian 装 `build-essential`、`cmake`），再重装 pip 包。注意 `4.1.3` 与 `4.1.3-full` 都不含 CMake。

**Q6：安装 Playwright 或在 Alpine 上装包报 `No matching distribution found` / `from versions: none`？**

Playwright 的 Python 包和它下载的 Chromium 都只认 glibc，在 Alpine 镜像上无法运行，换源或重试都没用，请使用 `4.1.3-debian`（或 `4.1.3-debian-full`）。其它包在 Alpine 上报这两句、包名和网络又没问题时，也多半是只发布了 glibc 预编译包，例如 `ddddocr` 依赖的 `onnxruntime`。

**Q7：Go 脚本跑不起来，或者 `.mjs` 脚本无法执行？**

从 v3.0.0 起 Go 任务必须使用完整版标签 `4.1.3-full` 或 `4.1.3-debian-full`，默认的 `4.1.3` 精简版不带 Go 工具链；切换标签后保留 `Dumb-Panel` 目录重建容器即可。Node.js（含 `.mjs`）由基础运行时直接支持，不需要额外标签。

**Q8：面板里的「检查系统更新」点不动或报 `connection refused`？**

本文主路径没有安装 Watchtower，精简版镜像也不含 Docker CLI，所以面板内一键更新不可用。需要这个功能时，按项目 README 的 Compose 方案增加 Watchtower 服务，并确认其版本不低于 v1.20.0（`WATCHTOWER_HTTP_API_ENDPOINTS` 从该版本才生效，旧版本会静默忽略，日志也不报错）。平时按「安全、备份与升级」的手动升级步骤操作即可。

**Q9：IP 白名单把自己锁在外面，或者反向代理后登录日志里全是同一个 IP？**

IP 白名单填错时，在宿主机执行下面的命令清空白名单，登录页就会恢复所有 IP 可访问，再回面板重新添加：

```bash
docker exec -it daidai-panel ddp ip-whitelist clear
```

反向代理后登录日志、限流看到的都是代理地址，需要在「系统设置 → 代理设置 → 可信代理 CIDR」填写反向代理来源网段（Docker 网桥一般为 `172.17.0.1`，也可填 `172.16.0.0/12`）。

**Q10：反向代理后页面能打开，但实时日志不动或 SSE 断流？**

检查反向代理是否关闭了缓冲并设置了升级头：Nginx 需要 `proxy_buffering off`、`proxy_read_timeout 300s`，以及 `Upgrade` / `Connection "upgrade"` 请求头；`proxy_pass` 要指向容器内 Nginx 的宿主机映射端口 `5700`，不要直接指向 `5701`。如果把映射改成 `"127.0.0.1:5700:5700"`，确认反向代理与容器在同一台机器上；跨机器时改为监听内网地址。

**Q11：NAS 上文件属主不对，`PUID` 与 `PGID` 怎么设置？**

在 `compose.yaml` 的 `environment` 里同时设置 `PUID` 与 `PGID`（只设 `PGID` 时 `PUID` 会取到 0，等于没有降权），宿主机用 `id` 命令查看当前用户的 UID 与 GID；改完用 `docker compose up -d --force-recreate` 重建容器。降权后，面板里通过 `apt-get` 或 `apk` 安装 Linux 系统包会失败（包管理器需要 root），Python 与 Node.js 依赖不受影响；宿主机目录的属主也要与 `PUID` / `PGID` 一致。需要安装系统包时，可以在宿主机用 `docker exec -u 0 daidai-panel apk add ...`（Debian 版为 `apt-get install -y ...`）执行。

**Q12：升级或换标签后 Python 依赖加载失败，报 `libc.musl-x86_64.so.1: cannot open shared object file`？**

Alpine 与 Debian 的 C 库不同（musl 与 glibc），沿用同一个 `Dumb-Panel` 目录在两种镜像间切换时，之前装好的原生扩展可能加载失败。v3.3.3 起面板启动时会自动找出链接到另一种 C 库的 Python 包并按原版本重装，`4.1.3` 在面板里点「重装」也会强制重装；仍失败时停止容器，删除 `Dumb-Panel/deps/python/3.12`（按实际 Python 版本）后重启，面板会重建环境并自动重装已登记的依赖。

**Q13：拉取镜像返回 401、402、403 或 429？**

401 表示未认证或凭证失败，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=daidai-panel-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=daidai-panel-docker-deploy) 处理；402 表示流量用尽，见 [充值](https://xuanyuan.cloud/recharge?xy_from=daidai-panel-docker-deploy)；429 表示请求次数达到当前版本上限；其他错误见 [常见问题](https://xuanyuan.cloud/faq?xy_from=daidai-panel-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3

cd /www/wwwroot/daidai-panel
# macOS：cd ~/docker/daidai-panel
docker compose up -d
docker compose ps
docker compose logs -f --tail 100
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5700/

# 浏览器访问 http://服务器IP:5700，首次访问创建管理员

docker exec -it daidai-panel ddp status
docker exec -it daidai-panel ddp list-users
docker exec -it daidai-panel ddp backup create --name nightly

docker compose down
```

不使用 Compose 时：

```bash
docker run -d --name daidai-panel --restart unless-stopped \
  -p 5700:5700 \
  -e TZ=Asia/Shanghai \
  -v /www/wwwroot/daidai-panel/Dumb-Panel:/app/Dumb-Panel \
  --log-driver json-file --log-opt max-size=5m --log-opt max-file=10 \
  docker.xuanyuan.run/linzixuanzz/daidai-panel:4.1.3
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [linzixuanzz/daidai-panel 镜像页](https://xuanyuan.cloud/zh/r/linzixuanzz/daidai-panel?xy_from=daidai-panel-docker-deploy) | [https://xuanyuan.cloud/zh/r/linzixuanzz/daidai-panel](https://xuanyuan.cloud/zh/r/linzixuanzz/daidai-panel?xy_from=daidai-panel-docker-deploy) |
| [linzixuanzz/daidai-panel 概览](https://xuanyuan.cloud/r/linzixuanzz/daidai-panel?xy_from=daidai-panel-docker-deploy) | [https://xuanyuan.cloud/r/linzixuanzz/daidai-panel](https://xuanyuan.cloud/r/linzixuanzz/daidai-panel?xy_from=daidai-panel-docker-deploy) |
| [linzixuanzz/daidai-panel 标签列表](https://xuanyuan.cloud/r/linzixuanzz/daidai-panel/tags?xy_from=daidai-panel-docker-deploy) | [https://xuanyuan.cloud/r/linzixuanzz/daidai-panel/tags](https://xuanyuan.cloud/r/linzixuanzz/daidai-panel/tags?xy_from=daidai-panel-docker-deploy) |
| [GitHub · linzixuanzz/daidai-panel](https://github.com/linzixuanzz/daidai-panel) | [https://github.com/linzixuanzz/daidai-panel](https://github.com/linzixuanzz/daidai-panel) |
| [Release v4.1.3](https://github.com/linzixuanzz/daidai-panel/releases/tag/v4.1.3) | [https://github.com/linzixuanzz/daidai-panel/releases/tag/v4.1.3](https://github.com/linzixuanzz/daidai-panel/releases/tag/v4.1.3) |
| [项目文档目录](https://github.com/linzixuanzz/daidai-panel/tree/main/docs) | [https://github.com/linzixuanzz/daidai-panel/tree/main/docs](https://github.com/linzixuanzz/daidai-panel/tree/main/docs) |
| [在线演示](https://linzixuanzz.github.io/daidai-panel/) | [https://linzixuanzz.github.io/daidai-panel/](https://linzixuanzz.github.io/daidai-panel/) |
| [Docker Hub · linzixuanzz/daidai-panel](https://hub.docker.com/r/linzixuanzz/daidai-panel) | [https://hub.docker.com/r/linzixuanzz/daidai-panel](https://hub.docker.com/r/linzixuanzz/daidai-panel) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=daidai-panel-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=daidai-panel-docker-deploy) |

> 在线演示站点是面板前端的模拟环境，没有后端，不会真的执行脚本，所有操作只保存在浏览器里；体验界面即可，不要在演示站里填写真实 Cookie、密码或推送密钥。

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/daidai-panel-docker-deploy?xy_from=daidai-panel-docker-deploy)

*本文基于 [linzixuanzz/daidai-panel:4.1.3](https://xuanyuan.cloud/zh/r/linzixuanzz/daidai-panel?xy_from=daidai-panel-docker-deploy)，以 **4.1.3** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


