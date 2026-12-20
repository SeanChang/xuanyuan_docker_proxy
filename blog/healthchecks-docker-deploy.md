# Docker 部署 Healthchecks：轻松搭建定时任务监控

![Docker 部署 Healthchecks：轻松搭建定时任务监控](https://img.xuanyuan.cloud/docker/blog/healthchecks/healthchecks.webp)

*分类: Docker部署教程 | 标签: Healthchecks,linuxserver/healthchecks,Docker,轩辕镜像,定时任务,心跳监控,私有化部署,部署教程 | 发布时间: 2026-12-13 18:06:50*

> Healthchecks 是一款面向定时任务的开源监控服务，旨在记录 cron 与计划任务是否按时报到，并通过网页看板把漏跑变成可见状态。本文将介绍如何通过 Docker 快速部署 Healthchecks，搭建定时任务监控平台，帮助管理员确认备份、同步和证书续期有没有按时跑完，适合自建服务器及 NAS 等场景。

## Healthchecks 是什么

Healthchecks 是 Healthchecks.io 维护的开源定时任务监控服务，容器镜像由 LinuxServer.io 构建。cron、备份脚本和计划任务跑完后，向它发一次 HTTP 请求，也可以发一封邮件。到了约定时间还没收到，它再按你配好的渠道告警。网页上能看到每条任务是正常、迟到还是已经失败。

脚本自己在失败时发信，盖不住另外几种情况：机器没开机、cron 没启动、任务根本没被调用。Healthchecks 要求任务按时来报到，过了宽限还没来，才发告警。这种做法也叫心跳监控。

## Healthchecks 能做什么

- **按时报到**：每次任务结束后请求专属的 Ping URL，也可以分别报告开始、成功和失败。
- **周期与宽限**：用固定间隔、Cron 或 OnCalendar 描述预期节奏，晚到后先进入宽限期。
- **状态看板**：在网页上区分 New、Up、Late、Down 和 Paused。
- **告警渠道**：邮件，以及 Slack、Telegram、Webhook 等集成。Apprise 需要单独打开。
- **状态徽章**：生成不好猜到的徽章地址，放进 README 或状态页。

## 为什么要使用 Healthchecks

备份、证书续期和同步脚本写在 crontab 里。失败、超时或整机已经关机时，往往没有一封信留下来。

Healthchecks 把每次有没有报到记在你自己的机器上，宽限期过了再通知。适合已经在用 Docker，要把这些定时任务留在服务器或 NAS 上的人。

## 使用 Docker 部署 Healthchecks

用 Docker 跑 Healthchecks，不必在宿主机单独安装 Python 和数据库。部署前准备好 Docker，并准备访问地址和管理员账号。

接下来用 Docker Compose 写入配置，启动服务，再在浏览器里登录，向一条检查发送报到请求。

## 环境要求

本文使用 **`linuxserver/healthchecks:5.0.3`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。容器版本为 **v5.0.3-ls375**，Build-date `2026-12-07T22:10:05+00:00`，gunicorn **27.0.1**。macOS 的工作目录换成 `~/docker/healthchecks`。

容器内网页听 **8000**。本文把宿主机 **8000** 映到容器 **8000**。数据在 SQLite 文件 `/config/hc.sqlite`。上游另有镜像 `healthchecks/healthchecks`，它的示例使用 PostgreSQL，变量不要套到本文。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/healthchecks`）；macOS 换成 `~/docker/healthchecks` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** |
| 磁盘 | `config/`，内含 `hc.sqlite` 与 `local_settings.py` |
| 端口 | **8000→8000**（网页） |
| 工作目录 | `/www/wwwroot/healthchecks` |
| 配置 | `SITE_ROOT`、`SECRET_KEY`、超级用户邮箱和密码 |
| 账号 | 无默认口令。启动前自己设置邮箱和密码，镜像在该邮箱不存在时创建超级用户 |
| 工具 | 生成 `SECRET_KEY` 需要本机 `openssl` |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=healthchecks-docker-deploy)。

## 标签怎么选

新安装使用 **`5.0.3`**。不要把 `latest` 写进 Compose。

应用版本 **v5.0.3** 发布于 2026-10-27。标签页上与 `5.0.3` 一起列出的构建标签是 `v5.0.3-ls375`。本次容器日志里的版本行与此一致。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`5.0.3`** | 应用版本 5.0.3，本文命令使用这一标签 | **是** |
| `version-v5.0.3` / `v5.0.3-ls375` | 同一版本线上的其他写法 | 否 |
| `amd64-5.0.3` / `arm64v8-5.0.3` | 只含一种架构 | 必须指定架构时再用 |
| `latest` | 浮动到当前稳定线 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/linuxserver/healthchecks/tags?xy_from=healthchecks-docker-deploy)。应用发布说明见 [v5.0.3](https://github.com/healthchecks/healthchecks/releases/tag/v5.0.3)。镜像构建说明见 [v5.0.3-ls375](https://github.com/linuxserver/docker-healthchecks/releases/tag/v5.0.3-ls375)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=healthchecks-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/linuxserver/healthchecks:5.0.3
```

Ubuntu 24.04 上拉取完成：

```text
5.0.3: Pulling from linuxserver/healthchecks
9665077e6986: Pull complete
f6b237a241d8: Pull complete
fad349cf8755: Pull complete
194e16d1399b: Pull complete
be397e6715bf: Pull complete
f6a4c3e338ed: Pull complete
f2d41645d54d: Pull complete
b23bc5ccf5f6: Pull complete
cbdf32aa6651: Pull complete
44136fa355b3: Download complete
25398c180e1e: Download complete
506cbbfc7588: Download complete
Digest: sha256:5cfd84cb977047ca79e7aab04ae7f622dcc6b7fa8cd7ea4fb8d1bf2018d35497
Status: Downloaded newer image for docker.xuanyuan.run/linuxserver/healthchecks:5.0.3
docker.xuanyuan.run/linuxserver/healthchecks:5.0.3
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=healthchecks-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/healthchecks`**。macOS 用 **`~/docker/healthchecks`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `config/` | `/config` | `hc.sqlite`、`local_settings.py` |

`SITE_ROOT` 是浏览器要打开的根地址，端口不是 80 或 443 时必须带上端口。未设置 `ALLOWED_HOSTS` 时，允许的主机名就是这个地址里的主机。两边不一致时，首页返回 **400**，`/health` 仍会返回 `OK`。

只在服务器本机打开时，用 `http://127.0.0.1:8000`。要从另一台电脑打开时，写入 Compose 之前就改成 `http://服务器IP:8000`。本次先留了 `127.0.0.1`，浏览器打开 `http://192.168.1.35:8000/` 得到 **400**。改成该地址后，登录页才能打开。截图里的 Ping URL 已经是这个局域网地址。已有数据时不要改 `SECRET_KEY`。改法和日志见「常见问题」。

镜像在 `SECRET_KEY` 为空、且配置文件里也没有这项时，会自己生成一把并写入 `/config/local_settings.py`。本文在写入 Compose 前生成一把，写进环境变量。LinuxServer 镜像里环境变量优先于 `local_settings.py`。已经有数据之后不要再换这把密钥。

上游默认 `DEBUG` 为 `True`。LinuxServer 说明生产实例应设为 `False`，否则会放宽 CSRF 保护并增加日志。本文设为 `False`。

上游默认允许自行注册。本文设 `REGISTRATION_OPEN` 为 `False`，登录只用你设置的超级用户。没有配发信参数时，登录页只有邮箱和密码，没有「Email Me a Link」。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/healthchecks/config
sudo chown -R 1000:1000 /www/wwwroot/healthchecks
cd /www/wwwroot/healthchecks
```

`id` 不是 `1000` 时，把这里的数字和后面 Compose 里的 `PUID`、`PGID` 改成同一个用户。macOS：

```bash
mkdir -p ~/docker/healthchecks/config
cd ~/docker/healthchecks
```

### 2. 设置变量并写入 compose.yaml

先改下面四行，再执行后面的 `cat`。要从别的电脑打开网页，把 `SITE_ROOT` 写成 `http://服务器IP:8000`，不要留 `127.0.0.1`。邮箱和密码不要包含单引号、双引号和反斜杠。`SITE_ROOT` 不要末尾斜杠。

`8000:8000` 表示宿主机 **8000** 对应容器内 **8000**。这里的 `EOF` 不加引号，是为了把刚才生成的密钥和你填的地址、账号写进文件。

```bash
cd /www/wwwroot/healthchecks
SECRET_KEY="$(openssl rand -base64 48 | tr -d '
')"
SITE_ROOT='http://127.0.0.1:8000'
SUPERUSER_EMAIL='you@example.com'
SUPERUSER_PASSWORD='replace-this-password'
printf '%s
' "$SITE_ROOT" "$SUPERUSER_EMAIL"
cat > compose.yaml <<EOF
services:
  healthchecks:
    image: docker.xuanyuan.run/linuxserver/healthchecks:5.0.3
    container_name: healthchecks
    restart: unless-stopped
    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: Asia/Shanghai
      SECRET_KEY: "${SECRET_KEY}"
      SITE_ROOT: "${SITE_ROOT}"
      SITE_NAME: "Healthchecks"
      SUPERUSER_EMAIL: "${SUPERUSER_EMAIL}"
      SUPERUSER_PASSWORD: "${SUPERUSER_PASSWORD}"
      DEBUG: "False"
      REGISTRATION_OPEN: "False"
    volumes:
      - ./config:/config
    ports:
      - "8000:8000"
EOF
grep -E 'SITE_ROOT:|SUPERUSER_EMAIL:' compose.yaml
```

`grep` 那两行应看到你填的地址和邮箱。若仍是 `${SITE_ROOT}` 或 `${SUPERUSER_EMAIL}`，说明 `EOF` 被加了引号，删掉 `compose.yaml` 后按上面的命令重写。`SUPERUSER_PASSWORD` 和 `SECRET_KEY` 也在这个文件里。不要把 `compose.yaml` 提交到公开仓库。

| 配置 | 说明 |
|------|------|
| `image` | 固定 `5.0.3` |
| `PUID` / `PGID` | 与 `config/` 属主一致 |
| `TZ` | 容器系统时区。应用内部时区保持 UTC，不要改成上海 |
| `SECRET_KEY` | 签名密钥。已有数据后不要更换 |
| `SITE_ROOT` | 网页和 Ping URL 的根地址，非 80 / 443 时带端口 |
| `SITE_NAME` | 页面标题。不设置时上游默认是 `Mychecks` |
| `SUPERUSER_EMAIL` / `SUPERUSER_PASSWORD` | 首次启动时创建超级用户。该邮箱已存在则跳过 |
| `DEBUG` | `False` |
| `REGISTRATION_OPEN` | `False`，关闭自行注册 |
| `./config` | SQLite 与 `local_settings.py` |
| `8000:8000` | 网页入口 |

### 3. 启动

```bash
cd /www/wwwroot/healthchecks
docker compose up -d
docker compose ps
docker compose logs --tail 80 healthchecks
```

首次启动会做数据库迁移。迁移还没结束时，网页端口还没监听，`curl` 会得到连接被重置。等日志里出现 `Listening at: http://[::]:8000` 之后再测。邮箱是第一次使用时，日志里有一行 `Superuser created.`。这个邮箱已经有过账号时，日志里是 `Superuser creation skipped. Already exists.`。

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network healthchecks_default Created
 ✔ Container healthchecks       Started

NAME           IMAGE                                                COMMAND   SERVICE        CREATED         STATUS         PORTS
healthchecks   docker.xuanyuan.run/linuxserver/healthchecks:5.0.3   "/init"   healthchecks   5 seconds ago   Up 2 seconds   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
```

迁移过程中：

```text
curl: (56) Recv failure: Connection reset by peer
```

这时 `docker compose logs --tail 80` 里是一行行 `Applying api.00xx_... OK`。不要把这一段当成启动失败。

迁移结束后的关键行：

```text
User UID:    1000
User GID:    1000
Linuxserver.io version: v5.0.3-ls375
Build-date: 2026-12-07T22:10:05+00:00
Superuser created.
[2026-12-13 17:23:06 +0800] [240] [INFO] Starting gunicorn 27.0.1
[2026-12-13 17:23:06 +0800] [240] [INFO] Listening at: http://[::]:8000 (240)
[2026-12-13 17:23:06 +0800] [240] [INFO] Using worker: sync
sendalerts is now running
sendreports is now running
[ls.io-init] done.
::ffff:192.168.16.1 - - [13/Dec/2026:09:23:15 +0000] "GET /health HTTP/1.1" 200 2 "-" "curl/8.5.0"
```

gunicorn 的启动时间带 `+0800`，这是容器时区 `Asia/Shanghai`。访问日志仍是 UTC。本次邮箱是 `you@example.com`。

接着在宿主机上检查进程和数据库：

```bash
curl -fsS http://127.0.0.1:8000/health
```

数据库查询成功时，正文是 `OK`，HTTP 状态为 **200**。正文末尾没有换行，shell 提示符会接在 `OK` 后面。Ubuntu 24.04 上这次就是这样。`/health` 不检查主机名，它返回 `OK` 只说明进程和数据库可用。浏览器要能打开登录页，主机名还得和 `SITE_ROOT` 一致，见「常见问题」。

## 浏览器首次使用

用浏览器打开 `SITE_ROOT`。未登录会转到 `/accounts/login/`。本次截图的地址是 `http://192.168.1.35:8000`，`SITE_ROOT` 已经改成这个地址。

### 1. 登录

页面标题是「Log In to Healthchecks」。说明是 Enter your email address and password。邮箱框里的占位文字是 `you@example.org`，不要照着占位文字提交，填 `compose.yaml` 里的邮箱。本次是 `you@example.com`。密码填同一文件里的 `SUPERUSER_PASSWORD`。

「Lost your password?」要靠邮件把重置链接送出去。还没配置 SMTP 时，用现在的密码登录。页脚版本是 Healthchecks v5.0.3。

点「Log In」。不要把 **8000** 直接暴露到公网。

![Healthchecks 登录页：填写邮箱和密码后点 Log In](https://img.xuanyuan.cloud/docker/blog/healthchecks/healthchecks-1.webp)

### 2. 查看已有检查

登录后进入检查列表。左上角项目名是超级用户的邮箱，本次是 `you@example.com`。顶栏可以进「CHECKS」「INTEGRATIONS」「BADGES」「SETTINGS」。

创建超级用户时会有一条「My First Check」。周期是 **1 day**，宽限是 **1 hour**，Last Ping 是 **Never**，这时还没有报到。Ping URL 以当前 `SITE_ROOT` 开头，本次是 `http://192.168.1.35:8000/ping/` 再接检查的 UUID。列标题旁的 uuid / slug 用来切换地址格式。Integrations 列已经挂上邮件渠道。要再加一条检查，点「Add Check」。

![Healthchecks 检查列表：复制 My First Check 的 Ping URL，周期 1 天、宽限 1 小时](https://img.xuanyuan.cloud/docker/blog/healthchecks/healthchecks-2.webp)

### 3. 发送一次报到

复制列表里的整段 Ping URL，在能访问这个地址的机器上执行：

```bash
curl -fsS "这里换成检查列表里的 Ping URL"
```

检查存在时，正文是 `OK`。地址不对时，正文是 `not found`。截图里 Last Ping 仍是 **Never**。这次请求返回 `OK` 后，再打开检查列表，这一列才会更新。

### 4. 查看通知渠道

点「INTEGRATIONS」。已有的邮件渠道名称是 unnamed，收件人是 `you@example.com`。Status 是 **Ready to deliver**，Assigned Checks 是 **2 of 2**，Last Notification 是 **Never**。没有配置 SMTP 时，这个状态不代表信已经发出去。HTTP 报到不依赖发信。

「Add More」里点「Add Integration」，可以加 Email、Webhook、Slack、Gotify 等渠道。

![Healthchecks 通知渠道：查看已有邮件集成，或点 Add Integration 增加渠道](https://img.xuanyuan.cloud/docker/blog/healthchecks/healthchecks-3.webp)

### 5. 生成状态徽章

点「BADGES」。徽章可以放进 README 或状态页。地址是公开的，但是一串不好猜的路径。Ping URL 才是报到密钥，不要把 Ping URL 贴进 README。

本次选「All checks in the project」，格式选 **SVG**，Badge states 选两种（up、down）。右侧复制 Markdown code。

![Healthchecks 状态徽章：选择项目范围和 SVG，复制 Markdown 代码](https://img.xuanyuan.cloud/docker/blog/healthchecks/healthchecks-4.webp)

### 6. 项目设置

点「SETTINGS」。Project Name 现在是 `you@example.com`。改名时改输入框，再点「Change Project Name」。

API key、只读 API key 和 Ping key 都是 **not set**。要用管理接口，或用 slug 形式的 Ping URL，点对应的「Create」。密钥只留在自己这边。

「Invite a Team Member」邀请别人看这些检查。「Transfer Project...」把项目交给已有成员。确认不再需要时，才点「Remove Project」。

![Healthchecks 项目设置：项目名是邮箱，可修改名称、创建 API key 或邀请成员](https://img.xuanyuan.cloud/docker/blog/healthchecks/healthchecks-5.webp)

## 把定时任务接上来

Ping URL 里的 UUID 和项目的 Ping key 都要当成密钥。公开之后，别人也可以向这条检查报到。

定时任务若不在这台服务器上，Ping URL 的主机必须是那台机器能访问的地址。先改 `SITE_ROOT`，执行 `docker compose up -d`，再回检查列表重新复制。旧地址不会跟着变。

### 1. 只在成功时报到

每天 06:08 跑备份时，备份成功后再报到。把引号里的地址换成检查列表中的 Ping URL：

```bash
8 6 * * * /home/me/backup.sh && curl -fsS -m 10 --retry 5 -o /dev/null "这里换成检查列表里的 Ping URL"
```

`&&` 表示前面的命令成功才发送这次报到。`-m 10` 把单次请求限制在 10 秒，`--retry 5` 失败后再试，`-o /dev/null` 不把正文打进 cron 的邮件。这行 curl 也可以写在脚本最后。

「My First Check」的周期是 1 天、宽限 1 小时，适合每天一次的任务。每小时或每周的任务，点检查列表上的「Add Check」另建一条。Simple 填间隔，Cron 填五段表达式，OnCalendar 填 systemd 日历表达式，再点「Save」。

### 2. 把退出码一并报上

在 Ping URL 后面加上 `/fail`，或加上 0 到 255 的退出码，可以主动报告失败。退出码 0 算成功，非 0 算失败。脚本里用 `$?` 时，成功和失败都会报到：

```bash
#!/bin/sh
/home/me/backup.sh
curl -fsS -m 10 --retry 5 -o /dev/null "这里换成检查列表里的 Ping URL/$?"
```

开始执行时可以先请求末尾带 `/start` 的地址，结束时再请求成功或失败。不报告开始也可以，只是看不出这一次跑了多久。

容器后台会跑告警和定期报告，不需要再手动执行这两个命令。检查进入 **Down** 之后才会按已配置的渠道通知。邮件渠道要能发信，见「常见问题」。

## 备选：docker run

没有 Compose 时可用下面的命令。目录、端口与镜像与上文相同。Compose 已在跑时，先到工作目录执行 `docker compose down`，再跑这些命令，避免容器名和端口冲突。

已经用 Compose 写过数据时，`SECRET_KEY`、`SITE_ROOT`、邮箱和密码要与 `compose.yaml` 里相同，不要重新生成 `SECRET_KEY`。还没有数据时，用下面的 `openssl` 命令新生成一把。

```bash
sudo mkdir -p /www/wwwroot/healthchecks/config
sudo chown -R 1000:1000 /www/wwwroot/healthchecks

SECRET_KEY="$(openssl rand -base64 48 | tr -d '
')"
SITE_ROOT='http://127.0.0.1:8000'
SUPERUSER_EMAIL='you@example.com'
SUPERUSER_PASSWORD='replace-this-password'

docker run -d 
  --name healthchecks 
  --restart unless-stopped 
  -e PUID=1000 
  -e PGID=1000 
  -e TZ=Asia/Shanghai 
  -e SECRET_KEY="$SECRET_KEY" 
  -e SITE_ROOT="$SITE_ROOT" 
  -e SITE_NAME=Healthchecks 
  -e SUPERUSER_EMAIL="$SUPERUSER_EMAIL" 
  -e SUPERUSER_PASSWORD="$SUPERUSER_PASSWORD" 
  -e DEBUG=False 
  -e REGISTRATION_OPEN=False 
  -p 8000:8000 
  -v /www/wwwroot/healthchecks/config:/config 
  docker.xuanyuan.run/linuxserver/healthchecks:5.0.3
```

查看状态：

```bash
docker ps --filter name=healthchecks
docker logs --tail 80 healthchecks
curl -fsS http://127.0.0.1:8000/health
```

## 常见问题

**Q1：为什么网页端口是 8000？**

容器内网页就听 **8000**。本文把宿主机 **8000** 映到容器 **8000**。`SITE_ROOT` 里的端口要和宿主机这一侧相同。

**Q2：8000 已被占用怎么办？**

只改端口映射的左侧，例如 `"18080:8000"`，容器内仍然是 **8000**。同时把 `SITE_ROOT` 改成同一个端口，例如 `http://127.0.0.1:18080`，再执行：

```bash
cd /www/wwwroot/healthchecks
docker compose up -d
```

改完后重新复制 Ping URL。旧地址里的端口不会跟着变。

**Q3：日志里有 `No SITE_ROOT provided, halting init`？**

`SITE_ROOT` 为空，而且 `/config/local_settings.py` 里也没有这项时，初始化会停住，网页打不开。补上 `SITE_ROOT` 后执行 `docker compose up -d`。

**Q4：`/health` 是 OK，浏览器打开首页却是 400？**

`/health` 不检查主机名。首页会检查。未设置 `ALLOWED_HOSTS` 时，允许的主机名就是 `SITE_ROOT` 里的主机。

本次 `SITE_ROOT` 曾是 `http://127.0.0.1:8000`。本机 `curl http://127.0.0.1:8000/health` 和 `http://192.168.1.35:8000/health` 都返回 `OK`。从 `192.168.1.21` 打开 `http://192.168.1.35:8000/` 得到 **400**，响应 **143** 字节。`DEBUG` 为 `False` 时，页面标题是 Bad Request。日志是：

```text
::ffff:192.168.1.21 - - [13/Dec/2026:09:23:18 +0000] "GET / HTTP/1.1" 400 143 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36"
```

把 `compose.yaml` 里的 `SITE_ROOT` 改成浏览器地址。本次改为 `http://192.168.1.35:8000`。不要改邮箱、密码和 `SECRET_KEY`。然后执行：

```bash
cd /www/wwwroot/healthchecks
docker compose up -d
```

改完后重新打开首页，并重新复制 Ping URL。要用多个主机名时，再设 `ALLOWED_HOSTS`，值为逗号分隔的主机名，不要带协议和端口。

**Q5：登录失败？**

主路径的登录页只有邮箱和密码。邮箱和密码必须与启动时的 `SUPERUSER_EMAIL`、`SUPERUSER_PASSWORD` 一致。日志里没有 `Superuser created.`，也没有 `Superuser creation skipped. Already exists.` 时，说明这两项当时是空的，超级用户没有创建。补上之后执行 `docker compose up -d`。该邮箱已经存在时，不会用新密码覆盖旧密码。

**Q6：可以重新生成 `SECRET_KEY` 吗？**

已有检查和登录会话之后不要换。这把密钥用于签名。需要备份时，复制整个 `config/`，并一起留下 `compose.yaml` 里的 `SECRET_KEY`。环境变量里的值优先于 `local_settings.py`。

**Q7：邮件渠道显示 Ready to deliver，但收不到告警？**

本文没有配置发信。只有设置了 `EMAIL_HOST`，应用才会建立发信配置。要发告警和登录链接时，在 `environment` 里增加下面几项，再执行 `docker compose up -d`。显式 TLS 用端口 `587`，`EMAIL_USE_TLS` 为 `True`，`EMAIL_USE_SSL` 保持默认 `False`：

```yaml
DEFAULT_FROM_EMAIL: "you@example.com"
EMAIL_HOST: "smtp.example.com"
EMAIL_PORT: "587"
EMAIL_HOST_USER: "you@example.com"
EMAIL_HOST_PASSWORD: "smtp-password"
EMAIL_USE_TLS: "True"
EMAIL_USE_SSL: "False"
```

端口 `465` 的隐式 TLS 则写成 `EMAIL_PORT` 为 `465`、`EMAIL_USE_TLS` 为 `False`、`EMAIL_USE_SSL` 为 `True`。这两项不要同时为 `True`。取值只接受 `True` 或 `False`。

设置 `EMAIL_PORT` 后，容器内的 smtpd 会在同一端口监听。出站发信不需要把该端口映射到宿主机，见下一问。

配好发信后，登录页会多出「Email Me a Link」。

**Q8：要不要映射 2525？**

HTTP 报到不需要。LinuxServer 的参数表把入站邮件报到写成可选端口 **2525**。当前镜像里的 smtpd 只在设置了 `EMAIL_PORT` 时，按 `EMAIL_PORT` 监听；没有这项时不监听。`EMAIL_PORT` 同时又是出站 SMTP 端口。出站发信不需要把该端口发布到宿主机。只发信、不收邮件报到时，不要把这个端口映射出去。

**Q9：时间怎么看？**

`TZ` 只影响容器里的系统时钟。应用要求内部 `TIME_ZONE` 保持 **UTC**，本文没有改它。Simple 周期按时间间隔计算。Cron 和 OnCalendar 的时区在添加检查时的「Time Zone」里选。

**Q10：要换成 PostgreSQL、MySQL 或 MariaDB？**

本文使用 SQLite，数据库文件是 `config/hc.sqlite`。要换库时，设置 `DB` 为 `postgres`、`mysql` 或 `mariadb`，并设置 `DB_HOST`、`DB_PORT`、`DB_NAME`、`DB_USER`、`DB_PASSWORD`。已有 SQLite 数据时，先备份 `config/`。换库不会自动把旧文件迁过去。

**Q11：如何升级？**

先备份 `config/`，并记下当前 `SECRET_KEY`。把 Compose 与 `docker pull` 中的标签改成目标版本，再执行：

```bash
cd /www/wwwroot/healthchecks
docker compose pull
docker compose up -d
```

启动时会执行数据库迁移。

**Q12：如何停止？**

还要保留检查和报到记录时，不要删除 `config/`：

```bash
cd /www/wwwroot/healthchecks
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/healthchecks
```

**Q13：要临时看详细报错？**

把 `DEBUG` 改成 `True`，执行 `docker compose up -d`，看完再改回 `False`。`True` 会放宽 CSRF 保护并增加日志，不要停在这个值上对外服务。上游建议公网访问前面加反向代理，由代理设置 `X-Forwarded-For`，并做 TLS。代理对外是 `https://域名` 时，把 `SITE_ROOT` 改成这个地址。端口是 443 时不用写端口。

## 命令速查

```bash
docker pull docker.xuanyuan.run/linuxserver/healthchecks:5.0.3

cd /www/wwwroot/healthchecks
docker compose up -d
docker compose ps
docker compose logs --tail 80 healthchecks
curl -fsS http://127.0.0.1:8000/health
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `SITE_ROOT`。登录邮箱和密码是你写进 Compose 的那一组。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [linuxserver/healthchecks 镜像页](https://xuanyuan.cloud/r/linuxserver/healthchecks?xy_from=healthchecks-docker-deploy) | [https://xuanyuan.cloud/r/linuxserver/healthchecks](https://xuanyuan.cloud/r/linuxserver/healthchecks?xy_from=healthchecks-docker-deploy) |
| [linuxserver/healthchecks 标签列表](https://xuanyuan.cloud/r/linuxserver/healthchecks/tags?xy_from=healthchecks-docker-deploy) | [https://xuanyuan.cloud/r/linuxserver/healthchecks/tags](https://xuanyuan.cloud/r/linuxserver/healthchecks/tags?xy_from=healthchecks-docker-deploy) |
| [LinuxServer · healthchecks 文档](https://docs.linuxserver.io/images/docker-healthchecks/) | [https://docs.linuxserver.io/images/docker-healthchecks/](https://docs.linuxserver.io/images/docker-healthchecks/) |
| [GitHub · linuxserver/docker-healthchecks](https://github.com/linuxserver/docker-healthchecks) | [https://github.com/linuxserver/docker-healthchecks](https://github.com/linuxserver/docker-healthchecks) |
| [GitHub · healthchecks/healthchecks](https://github.com/healthchecks/healthchecks) | [https://github.com/healthchecks/healthchecks](https://github.com/healthchecks/healthchecks) |
| [Release v5.0.3](https://github.com/healthchecks/healthchecks/releases/tag/v5.0.3) | [https://github.com/healthchecks/healthchecks/releases/tag/v5.0.3](https://github.com/healthchecks/healthchecks/releases/tag/v5.0.3) |
| [LinuxServer Release v5.0.3-ls375](https://github.com/linuxserver/docker-healthchecks/releases/tag/v5.0.3-ls375) | [https://github.com/linuxserver/docker-healthchecks/releases/tag/v5.0.3-ls375](https://github.com/linuxserver/docker-healthchecks/releases/tag/v5.0.3-ls375) |
| [Self-Hosted Healthchecks](https://healthchecks.io/docs/self_hosted/) | [https://healthchecks.io/docs/self_hosted/](https://healthchecks.io/docs/self_hosted/) |
| [配置参数](https://healthchecks.io/docs/self_hosted_configuration/) | [https://healthchecks.io/docs/self_hosted_configuration/](https://healthchecks.io/docs/self_hosted_configuration/) |
| [Configuring checks](https://healthchecks.io/docs/configuring_checks/) | [https://healthchecks.io/docs/configuring_checks/](https://healthchecks.io/docs/configuring_checks/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=healthchecks-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=healthchecks-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/healthchecks-docker-deploy?xy_from=healthchecks-docker-deploy)

*本文基于 [linuxserver/healthchecks:5.0.3](https://xuanyuan.cloud/r/linuxserver/healthchecks?xy_from=healthchecks-docker-deploy)，以 **5.0.3** 版本实测，容器 **v5.0.3-ls375**，gunicorn **27.0.1**，测试平台 **Ubuntu 24.04** Linux。*


