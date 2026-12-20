# Docker 部署 pretix：轻松搭建活动票务销售平台

![Docker 部署 pretix：轻松搭建活动票务销售平台](https://img.xuanyuan.cloud/docker/blog/pretix/pretix.webp)

*分类: Docker部署教程 | 标签: pretix,pretix/standalone,Docker,轩辕镜像,票务,活动售票,私有化部署,部署教程 | 发布时间: 2026-12-14 16:02:40*

> pretix 是一款面向会议、演出和展览主办方的开源票务系统，旨在把活动、商品、订单和入场核销放在同一套后台里管理，并通过网上商店完成售票。本文将介绍如何通过 Docker 快速部署 pretix，搭建自托管票务平台，帮助主办方更高效地管理活动售票和入场，适合自建服务器及内网试用等场景。

## pretix 是什么

pretix 是 pretix GmbH 维护的开源票务系统，用来为会议、音乐会、展览、研讨会等活动开设网上商店，并在后台管理商品、订单和入场。社区版可以部署在自己的服务器上，活动资料、订单和上传文件留在这台机器的数据库和数据目录里。

与把报名表、收款记录和入场名单分开存放的做法相比，pretix 把售票过程收进同一套系统。主办方先建立组织者和活动，再配置可售商品和配额，顾客在商店里下单，工作人员之后按订单处理付款、出票和核销。

## pretix 能做什么

- **开设活动商店**：为单个活动或持续开放的场馆发布售票页，并按活动设置商品分类。
- **组织可售商品**：把门票、附加商品和规格放进分类，再用配额限制可售数量。
- **收集报名信息**：在下单过程中询问自定义问题，必要时对报名做人工审核。
- **处理订单与出票**：记录订单、付款状态和发票，并向顾客发送订单相关邮件。
- **核销入场**：按入场名单核对票据，适合现场检票。

## 为什么要使用 pretix

活动售票如果分散在表格、收款记录和现场名单里，改一个价格或核对一名入场者，就要在几处资料之间来回查找。名额变化、退款和候补也很难对上同一笔订单。

pretix 把组织者、活动、商品、订单和入场放在同一后台，数据可以留在自己的服务器上。适合要为会议、演出或展览准备售票页，并希望把订单和入场记录放在个人服务器或内网机器上的主办方。

## 使用 Docker 部署 pretix

用 Docker 可以把 pretix 的网页服务、后台任务和静态文件放进同一个容器，不必在宿主机单独安装 Python 运行环境。部署前准备好 Docker，并确认这台机器能够运行数据库和缓存服务。

接下来用 Docker Compose 写入配置、启动服务，再在浏览器里登录后台并完成首次设置。

## 环境要求

本文使用 **`pretix/standalone:2026.10.1`** 版本实测。这是 2026 年 12 月 10 日发布的安全修复版本，也是当前最新的稳定版本号标签。

容器内服务默认听 **80**。本文把宿主机 **8345** 映到容器 **80**，与官方小规模部署示例使用的宿主机端口一致。从其他电脑访问时，把地址里的主机换成服务器 IP。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/pretix`）；macOS 换成 `~/docker/pretix` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | 镜像当前发布 **linux/amd64** |
| 磁盘 | `2026.10.1` 的 linux/amd64 压缩体积约 **776 MB**，另留出 PostgreSQL、Redis 和数据目录空间 |
| 端口 | **8345→80**（商店与管理后台） |
| 工作目录 | `/www/wwwroot/pretix` |
| 数据 | `./data` 挂到容器 `/data`；`./config` 挂到 `/etc/pretix` |
| 数据库 | PostgreSQL **14** 及以上。本文使用 `library/postgres:16.16` |
| 缓存 | Redis。本文使用 `library/redis:7.4.12` |
| 账号 | 首次登录邮箱 `admin@localhost`，密码 `admin`。登录后立即修改 |
| 工具 | 生成数据库密码需要本机 `openssl` |

未配置数据库时，pretix 使用 SQLite，官方说明这只适合评估和开发。生产环境使用 PostgreSQL。未配置 Redis 时也可以启动，同样只适合开发。本文同时启动 PostgreSQL 和 Redis。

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=pretix-docker-deploy)。

## 标签怎么选

新安装使用 **`2026.10.1`**。命令里写这个版本标签。

`2026.10.1` 是版本号标签。同一时期还发布过 `stable`，它会随稳定版发布改指向，本文命令使用 `2026.10.1`。`2026.10` 和 `2026.9` 是系列标签，会改指向同一系列里更新的修订号。`2026.10.0` 是上一版功能发布。`latest` 对应开发版本，接口可能在没有事先通知的情况下变化。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`2026.10.1`** | 当前最新稳定版本号，含安全修复 | **是** |
| `stable` | 浮动标签，指向当前稳定版 | 否 |
| `2026.10` | 系列标签，会改指向该系列的修订号 | 否 |
| `2026.10.0` | 上一版功能发布 | 否 |
| `latest` | 开发版本 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/pretix/standalone/tags?xy_from=pretix-docker-deploy)。发布说明见 [Security release 2026.10.1](https://pretix.eu/about/en/blog/20261210-release-2026-10-1/)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=pretix-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/pretix/standalone:2026.10.1
```

```text
2026.10.1: Pulling from pretix/standalone
133e21d3e00f: Pull complete
8dac6bb0b346: Pull complete
46f3dbeac618: Pull complete
64e316678842: Pull complete
12e9deb45e0f: Pull complete
59fc363defee: Pull complete
8ceccdb31c98: Pull complete
c42f75a65330: Pull complete
01d7280c2eb8: Pull complete
9c870ff80298: Pull complete
a442ff21ac5b: Pull complete
2049a0e3be9f: Pull complete
f0be6780dc18: Pull complete
6dcc32fce78b: Pull complete
c2acb1a7e244: Pull complete
54a0408b6d3e: Pull complete
4cf5cd995da7: Pull complete
c652ddd29deb: Pull complete
97cdccb1b4f8: Pull complete
d9cc159e2fb8: Pull complete
e75ca2a0f33b: Pull complete
39dc584f4179: Pull complete
799bb298e0bc: Pull complete
3fb9a07e4fbe: Pull complete
Digest: sha256:f897358806eb857ecaf19cc428b7533225d1d6ddb915e7bf287b4c0391bca9ad
Status: Downloaded newer image for docker.xuanyuan.run/pretix/standalone:2026.10.1
docker.xuanyuan.run/pretix/standalone:2026.10.1
```

```bash
docker pull docker.xuanyuan.run/library/postgres:16.16
```

```text
16.16: Pulling from library/postgres
111f378001d9: Pull complete
cfa3776983f1: Pull complete
1be8baae3c53: Pull complete
c362828e9ca3: Pull complete
40748add9f4f: Pull complete
9be9d0609035: Pull complete
cc2ed79b34db: Pull complete
34ff39ac908b: Pull complete
72bd85048465: Pull complete
91d82016f303: Pull complete
3b9319a24e33: Pull complete
e91b6b814ba6: Pull complete
46e4f78fd254: Pull complete
7aa47411d7c7: Download complete
636bc81cf18f: Download complete
Digest: sha256:ce81150802644ddfac1db4da9e63be6f2a3818aa6ee98a7a28838aeea65dc37a
Status: Downloaded newer image for docker.xuanyuan.run/library/postgres:16.16
docker.xuanyuan.run/library/postgres:16.16
```

```bash
docker pull docker.xuanyuan.run/library/redis:7.4.12
```

```text
7.4.12: Pulling from library/redis
817018563f08: Pull complete
fb36845717af: Pull complete
dcadfd589ed7: Pull complete
3ed90300cc1a: Pull complete
a13218a43344: Pull complete
4f4fb700ef54: Pull complete
b1dd3d113aab: Pull complete
592e13125349: Download complete
971ecd1c75ec: Download complete
Digest: sha256:6b645a37f49b0546582468706b32e71a8b7fbb5ba4583d0f9e27a8004716b738
Status: Downloaded newer image for docker.xuanyuan.run/library/redis:7.4.12
docker.xuanyuan.run/library/redis:7.4.12
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=pretix-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/pretix`**。macOS 用 **`~/docker/pretix`**，下文命令里的 `cd` 路径一并换成这个目录。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `data/` | `/data` | 上传文件、生成的票据、日志，以及未单独配置时的密钥文件 `.secret` |
| `config/` | `/etc/pretix` | 配置文件 `pretix.cfg` |
| `postgres/` | `/var/lib/postgresql/data` | PostgreSQL 数据 |
| `redis/` | `/data` | Redis 持久化文件 |

`8345:80` 表示宿主机 **8345** 对应容器内 **80**。容器以用户 ID **15371** 运行。`data/` 和 `config/pretix.cfg` 需要能被这个用户读写。

`url` 写成浏览器实际打开的地址，末尾不加斜杠。下面的配置默认写 `http://127.0.0.1:8345`。从其他电脑访问时，启动前改成 `http://服务器IP:8345`。当前教程使用 HTTP，适合本机或内网评估。对外提供服务时，在前面放置 HTTPS 反向代理，并把 `url` 改成对应的 HTTPS 地址。

### 1. 创建目录

数据目录需要能被容器内的用户 ID **15371** 写入。配置目录先留给当前用户，方便下一步写入 `pretix.cfg`。PostgreSQL 目录由数据库容器自行初始化。

```bash
sudo mkdir -p /www/wwwroot/pretix/data /www/wwwroot/pretix/config /www/wwwroot/pretix/postgres /www/wwwroot/pretix/redis
sudo chown -R "$USER":"$USER" /www/wwwroot/pretix
sudo chown -R 15371:15371 /www/wwwroot/pretix/data
cd /www/wwwroot/pretix
```

macOS：

```bash
mkdir -p ~/docker/pretix/data ~/docker/pretix/config ~/docker/pretix/postgres ~/docker/pretix/redis
cd ~/docker/pretix
```

macOS 上如果容器无法写入 `data/`，再按该环境调整目录权限，使容器内用户 ID **15371** 可以写入。

### 2. 写入数据库密码

在工作目录生成 `.env`。密码只写十六进制字符，后面写入配置文件时不必再处理特殊符号。

```bash
cd /www/wwwroot/pretix
POSTGRES_PASSWORD="$(openssl rand -hex 16)"
printf 'POSTGRES_PASSWORD=%s
' "$POSTGRES_PASSWORD" > .env
chmod 600 .env
```

不要把 `.env` 提交到公开仓库。已经生成过密码时，不要重新执行这一步。更换密码后，还要把 `config/pretix.cfg` 里的数据库密码改成同一个值，并让 PostgreSQL 使用新密码。

### 3. 写入配置文件

配置文件路径是容器内的 `/etc/pretix/pretix.cfg`。`datadir` 保持 `/data`，对应容器内的数据目录。

下面命令从 `.env` 读取数据库密码，并写入 `config/pretix.cfg`。本机访问时保留 `url=http://127.0.0.1:8345`。从其他电脑访问时，先把这一行改成 `http://服务器IP:8345`，再执行写入命令。

```bash
cd /www/wwwroot/pretix
POSTGRES_PASSWORD="$(sed -n 's/^POSTGRES_PASSWORD=//p' .env)"
cat > config/pretix.cfg <<EOF
[pretix]
instance_name=pretix
url=http://127.0.0.1:8345
currency=CNY
datadir=/data

[locale]
default=en
timezone=Asia/Shanghai

[database]
backend=postgresql
name=pretix
user=pretix
password=${POSTGRES_PASSWORD}
host=postgres
port=5432

[mail]
from=tickets@localhost
host=localhost
port=25

[redis]
location=redis://redis:6379/0
sessions=true

[celery]
backend=redis://redis:6379/1
broker=redis://redis:6379/2

[django]
debug=off
EOF
sudo chown -R 15371:15371 config
sudo chmod 600 config/pretix.cfg
```

| 配置 | 说明 |
|------|------|
| `instance_name` | 这套安装在界面上的名称 |
| `url` | 浏览器打开的地址，末尾不加斜杠 |
| `currency` | 默认货币的三位代码。本文使用 `CNY` |
| `datadir` | 容器内数据目录，保持 `/data` |
| `timezone` | 默认时区 |
| `backend` | `postgresql` |
| `host` | Compose 里的数据库服务名 `postgres` |
| `password` | 与 `.env` 中的 `POSTGRES_PASSWORD` 相同 |
| `mail` | 发信配置。未接入可用的 SMTP 时，订单邮件无法投递 |
| `redis` | Compose 里的缓存服务名 `redis` |
| `celery` | 后台任务使用的 Redis 库 |

配置写好后再改 `url` 时，保存文件，然后执行 `docker compose up -d --force-recreate pretix`。

### 4. 写入 compose.yaml

```bash
cd /www/wwwroot/pretix
cat > compose.yaml <<'EOF'
services:
  postgres:
    image: docker.xuanyuan.run/library/postgres:16.16
    container_name: pretix-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: pretix
      POSTGRES_USER: pretix
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - ./postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pretix -d pretix"]
      interval: 5s
      timeout: 5s
      retries: 12

  redis:
    image: docker.xuanyuan.run/library/redis:7.4.12
    container_name: pretix-redis
    restart: unless-stopped
    volumes:
      - ./redis:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 12

  pretix:
    image: docker.xuanyuan.run/pretix/standalone:2026.10.1
    container_name: pretix
    restart: unless-stopped
    command: ["all"]
    ports:
      - "8345:80"
    volumes:
      - ./data:/data
      - ./config:/etc/pretix
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    sysctls:
      net.core.somaxconn: "4096"

  cron:
    image: docker.xuanyuan.run/pretix/standalone:2026.10.1
    container_name: pretix-cron
    restart: unless-stopped
    entrypoint: ["/bin/sh", "-c"]
    command: ["while true; do pretix cron || true; sleep 1800; done"]
    environment:
      AUTOMIGRATE: skip
    volumes:
      - ./data:/data
      - ./config:/etc/pretix
    depends_on:
      - pretix
EOF
grep -E 'image:|8345:80' compose.yaml
```

`grep` 会列出各服务的镜像名，以及 `8345:80`。Ubuntu 24.04 实测输出如下：

```text
    image: docker.xuanyuan.run/library/postgres:16.16
    image: docker.xuanyuan.run/library/redis:7.4.12
    image: docker.xuanyuan.run/pretix/standalone:2026.10.1
      - "8345:80"
    image: docker.xuanyuan.run/pretix/standalone:2026.10.1
```

| 配置 | 说明 |
|------|------|
| `command: ["all"]` | 在同一容器里启动网页、后台任务和静态文件服务 |
| `8345:80` | 商店与管理后台入口 |
| `./data` | 上传文件、票据和日志 |
| `./config` | 读取 `pretix.cfg` |
| `cron` | 每 30 分钟执行一次 `pretix cron`，处理过期订单等周期性任务 |
| `AUTOMIGRATE` | 周期任务容器跳过数据库迁移，避免和主容器同时改表结构 |
| `sysctls` | 按官方小规模部署示例设置连接队列长度 |

PostgreSQL 和 Redis 不向宿主机发布端口，只在 Compose 网络内供 pretix 访问。

### 5. 启动

```bash
cd /www/wwwroot/pretix
docker compose up -d
docker compose ps
docker compose logs --tail 80 pretix
```

首次启动时，pretix 会执行数据库迁移。等下面的健康检查返回后再打开浏览器。容器反复退出时，先看 `docker compose logs --tail 120 pretix`。

Ubuntu 24.04 实测时，`docker compose up -d` 的输出如下：

```text
[+] up 5/5
 ✔ Network pretix_default    Created                                                                                                  0.8s
 ✔ Container pretix-redis    Healthy                                                                                                 14.2s
 ✔ Container pretix-postgres Healthy                                                                                                 18.2s
 ✔ Container pretix          Started                                                                                                 17.1s
 ✔ Container pretix-cron     Started                                                                                                 17.4s
```

随后 `docker compose ps` 显示四个容器都在运行，PostgreSQL 和 Redis 为 `healthy`：

```text
NAME              IMAGE                                             COMMAND                  SERVICE    CREATED          STATUS                    PORTS
pretix            docker.xuanyuan.run/pretix/standalone:2026.10.1   "pretix all"             pretix     41 seconds ago   Up 24 seconds             0.0.0.0:8345->80/tcp, [::]:8345->80/tcp
pretix-cron       docker.xuanyuan.run/pretix/standalone:2026.10.1   "/bin/sh -c 'while t…"   cron       39 seconds ago   Up 22 seconds             80/tcp
pretix-postgres   docker.xuanyuan.run/library/postgres:16.16        "docker-entrypoint.s…"   postgres   43 seconds ago   Up 37 seconds (healthy)   5432/tcp
pretix-redis      docker.xuanyuan.run/library/redis:7.4.12          "docker-entrypoint.s…"   redis      43 seconds ago   Up 35 seconds (healthy)   6379/tcp
```

启动后约 24 秒执行 `docker compose logs --tail 80 pretix` 时，终端没有打出日志行。这时以健康检查为准。容器状态不是 `Up` 时，再查看完整日志。

### 6. 检查服务

```bash
curl -sS -o /dev/null -w "%{http_code}
" http://127.0.0.1:8345/healthcheck/
```

数据库、缓存和 Redis 都可用时，这个地址返回状态码 `200`，响应正文为空。返回 `5xx` 时，服务还没有准备好，或数据库、缓存连接失败。稍后再查一次，并查看 pretix 日志。

Ubuntu 24.04 实测里，容器刚启动后立刻请求这个地址，连接被重置：

```text
curl: (56) Recv failure: Connection reset by peer
000
```

这表示网页服务还没有开始接受请求。等待后再执行同一条 `curl`。数据库、缓存和 Redis 都可用时，返回 `200`。随后打开浏览器，可以看到欢迎页。

也可以手动执行一次周期任务：

```bash
cd /www/wwwroot/pretix
docker compose exec pretix pretix cron
```

## 浏览器首次使用

用浏览器打开 `http://127.0.0.1:8345/`。从另一台电脑访问时，把地址换成 `http://服务器IP:8345/`，并确认 `config/pretix.cfg` 里的 `url` 与这个地址一致。改过 `url` 后执行 `docker compose up -d --force-recreate pretix`。

默认管理员密码是公开的。改完密码之前，不要把 **8345** 暴露到公网。

### 1. 打开配置入口

首次打开时，页面标题是「您好！」。要配置这套安装，点「如果你想配置此安装，请转到此处。」中的「此处」。

![pretix 首次打开：在欢迎页点「此处」进入配置](https://img.xuanyuan.cloud/docker/blog/pretix/pretix-1.webp)

### 2. 登录后台

登录页的字段是「Email」和「密码」。填写下面各项后，点「登录」。需要在这台浏览器里保持登录时，勾选「保持登录」。

| 字段 | 填写内容 |
|------|----------|
| Email | `admin@localhost` |
| 密码 | `admin` |

![pretix 登录后台：填写 admin@localhost 和默认密码后点登录](https://img.xuanyuan.cloud/docker/blog/pretix/pretix-2.webp)

「忘了密码？」需要已经配置发信。还没配置 SMTP 时，使用默认密码登录，再立刻修改。

### 3. 查看仪表板

登录成功后进入「Dashboard」。此时界面是英文。侧栏有「Dashboard」「Events」「Organizers」「Search」和「User settings」。右上角有「Admin mode」。还没有活动时，中间显示「Create a new event」。先不要创建活动，下一步先改默认密码。

![pretix 仪表板：登录后打开 User settings，准备修改默认密码](https://img.xuanyuan.cloud/docker/blog/pretix/pretix-3.webp)

### 4. 修改默认密码

点侧栏「User settings」，打开「Account settings」。在「Password」旁点「Change password」，设置新密码。新密码只保存在你自己的记录里。

同一页把「Language」设为「Chinese (simplified) (inofficial translation)」，把「Default timezone」设为「Asia/Shanghai」，然后点「Save」。

页面顶部会提示当前邮箱尚未确认，并提供「Send confirmation email」。还没配置可用的 SMTP 时，这封确认邮件发不出去。改密码和保存设置可以继续做。

![pretix 修改默认密码：在 Account settings 点 Change password，并保存语言和时区](https://img.xuanyuan.cloud/docker/blog/pretix/pretix-4.webp)

### 5. 确认账号设置已保存

保存成功后，页面提示「Your changes have been saved.」。语言设为简体中文后，这一页的标题变为「帐户设置」。之后用新密码登录。

![pretix 保存账户设置：确认页面提示更改已保存](https://img.xuanyuan.cloud/docker/blog/pretix/pretix-5.webp)

### 6. 回到仪表板

点侧栏「仪表板」。标题是「仪表板」，下方是「您即将举办的活动」。时区设为 Asia/Shanghai 后，页面底部按 Asia/Shanghai 显示时间。创建活动前，先建立组织者。

![pretix 中文仪表板：确认已回到仪表板，再去创建组织者](https://img.xuanyuan.cloud/docker/blog/pretix/pretix-6.webp)

### 7. 创建组织者

组织者代表举办活动的公司、机构或个人。先点右上角「管理模式」，再打开侧栏「组织者」，创建一个组织者。

1. 填写组织者名称。
2. 填写简称。简称会进入商店地址，只能包含字母、数字、点和连字符。简称创建后不能修改。
3. 保存组织者。

### 8. 创建活动

组织者保存后，回到「仪表板」，点「创建一个新活动」。把活动建在刚创建的组织者下，填写活动名称和开始时间后保存。有固定地点时，一并填写地点。

### 9. 创建商品分类

打开刚创建的活动，进入商品设置。只出售少量直接购买的商品、也不使用附加商品时，可以使用已有分类。需要分组时，再新建分类。

分类用来区分三类商品：可直接购买的普通商品、只能随其他商品一起购买的附加商品，以及结账时再推荐的商品。

### 10. 创建商品

在活动的商品列表中新建商品。商品可以是门票、周边或其他可售项目。填写名称和价格后保存。

### 11. 创建配额

在活动的配额列表中新建配额，并把要出售的商品加进去。每个商品至少属于一个配额后，才会出现在商店里。配额用来限制可售数量。

### 12. 打开商店页

活动商店地址包含组织者简称和活动简称。商品加入配额后，打开商店页，确认可售项目已经出现。正式公开前，先在后台设置支付方式。

未配置可用的 SMTP 时，订单可以在后台查看，订单邮件无法投递到顾客邮箱。接入发信服务时，修改 `config/pretix.cfg` 的 `[mail]`，然后重新创建 pretix 容器。

## 主界面与核心功能

中文界面里，侧栏「活动」列出活动，「组织者」列出组织者，「搜索」用于查找后台内容，「用户设置」用于修改当前账号。

进入某个活动后，可以继续维护商品、配额、订单和入场名单。顾客在商店页下单后，主办方在该活动的订单列表里查看付款状态。

入场名单用于现场核销。活动开始前，先确认要核销的商品已经加入对应名单。

周期性任务负责处理过期未付款订单。Compose 里的 `pretix-cron` 每 30 分钟执行一次。需要立刻执行时，使用「检查服务」里的 `docker compose exec pretix pretix cron`。

## 备选：docker run

没有 Compose 时可用下面的命令。先按「创建目录」「写入数据库密码」和「写入配置文件」准备好目录、`.env` 和 `config/pretix.cfg`。

Compose 已在运行时，先到工作目录执行 `docker compose down`，再运行这些命令，避免容器名和端口冲突。

```bash
cd /www/wwwroot/pretix
docker network create pretix-net

docker run -d 
  --name pretix-postgres 
  --restart unless-stopped 
  --network pretix-net 
  --network-alias postgres 
  -e POSTGRES_DB=pretix 
  -e POSTGRES_USER=pretix 
  -e POSTGRES_PASSWORD="$(sed -n 's/^POSTGRES_PASSWORD=//p' .env)" 
  -v /www/wwwroot/pretix/postgres:/var/lib/postgresql/data 
  docker.xuanyuan.run/library/postgres:16.16

docker run -d 
  --name pretix-redis 
  --restart unless-stopped 
  --network pretix-net 
  --network-alias redis 
  -v /www/wwwroot/pretix/redis:/data 
  docker.xuanyuan.run/library/redis:7.4.12
```

等 PostgreSQL 可以接受连接后，再启动 pretix。

```bash
docker exec pretix-postgres pg_isready -U pretix -d pretix
```

```bash
docker run -d 
  --name pretix 
  --restart unless-stopped 
  --network pretix-net 
  -p 8345:80 
  -v /www/wwwroot/pretix/data:/data 
  -v /www/wwwroot/pretix/config:/etc/pretix 
  --sysctl net.core.somaxconn=4096 
  docker.xuanyuan.run/pretix/standalone:2026.10.1 
  all
```

再启动周期任务容器：

```bash
docker run -d 
  --name pretix-cron 
  --restart unless-stopped 
  --network pretix-net 
  -e AUTOMIGRATE=skip 
  -v /www/wwwroot/pretix/data:/data 
  -v /www/wwwroot/pretix/config:/etc/pretix 
  --entrypoint /bin/sh 
  docker.xuanyuan.run/pretix/standalone:2026.10.1 
  -c "while true; do pretix cron || true; sleep 1800; done"
```

macOS 把卷路径换成 `~/docker/pretix/` 下的对应目录。

查看状态：

```bash
docker ps --filter name=pretix
docker logs --tail 80 pretix
curl -sS -o /dev/null -w "%{http_code}
" http://127.0.0.1:8345/healthcheck/
```

## 备份与升级

备份数据库和数据目录。Redis 里是缓存和临时数据，官方说明不必单独备份 Redis。

先停止对外写入，再导出数据库并复制数据目录和配置：

```bash
cd /www/wwwroot/pretix
docker compose exec -T postgres pg_dump -U pretix pretix > pretix-db.sql
sudo tar -czf pretix-files.tgz data config .env pretix-db.sql
```

`pretix-files.tgz` 里含有数据库密码和 `.secret`，只保存在自己的机器上。配置文件没有单独指定 `secret` 时，数据目录里的 `.secret` 用于会话和密码重置链接。丢失后，当前登录状态和这类链接会失效。`data/media` 里有上传文件、票据和发票文件。

升级前先完成备份。把 `compose.yaml` 里的 pretix 镜像标签改成新的版本号，然后执行：

```bash
cd /www/wwwroot/pretix
docker compose pull pretix cron
docker compose up -d
docker compose exec pretix pretix upgrade
```

启动后查看 `docker compose logs --tail 80 pretix`。升级前阅读目标版本以及中间版本的更新说明，特别是其中的运行环境要求。

## 常见问题

**Q1：为什么网页端口是 8345？**

容器内服务默认听 **80**。官方小规模部署把宿主机 **8345** 映到容器 **80**。本文沿用这个宿主机端口。浏览器访问 `http://127.0.0.1:8345/`，再从欢迎页进入配置。也可以直接打开 `http://127.0.0.1:8345/control/`。

**Q2：8345 已被占用怎么办？**

只改端口映射的左侧，例如 `"8346:80"`，容器内仍然是 **80**。同时把 `config/pretix.cfg` 里的 `url` 改成新的访问地址。然后执行：

```bash
cd /www/wwwroot/pretix
docker compose up -d --force-recreate pretix
```

浏览器改用新的宿主机端口，例如 `http://127.0.0.1:8346/`。

**Q3：登录后又回到登录页，或页面地址和配置不一致？**

先确认浏览器地址和 `config/pretix.cfg` 里的 `url` 一致，包括协议、主机和端口。改完后执行 `docker compose up -d --force-recreate pretix`，再重新登录。

**Q4：启动后数据目录没有写入权限？**

容器以用户 ID **15371** 运行。`./data` 不能被这个用户写入时，上传文件和日志无法保存。在 Linux 上执行：

```bash
sudo chown -R 15371:15371 /www/wwwroot/pretix/data /www/wwwroot/pretix/config
sudo chmod 600 /www/wwwroot/pretix/config/pretix.cfg
cd /www/wwwroot/pretix
docker compose up -d --force-recreate pretix cron
```

然后查看 `docker compose logs --tail 80 pretix`。

**Q5：健康检查连接被重置，或返回 5xx？**

容器刚启动、数据库还在迁移时，请求 `/healthcheck/` 可能出现 `Recv failure: Connection reset by peer`，状态码显示 `000`。先等一会儿再查。持续失败时，再看容器状态和日志。

**Q6：健康检查返回 5xx，或日志里有数据库连接失败？**

先查看状态：

```bash
cd /www/wwwroot/pretix
docker compose ps
docker compose logs --tail 120 postgres
docker compose logs --tail 120 pretix
```

确认 `config/pretix.cfg` 里的 `password` 与 `.env` 中的 `POSTGRES_PASSWORD` 相同，`host` 为 `postgres`。`postgres/` 已经初始化过时，只改 `.env` 不会改掉数据库里已有的密码。这时把配置文件中的密码改回数据库当前使用的值，或者在确认可以清空数据后，停止服务并重新初始化数据库目录。

**Q7：可以只用 SQLite 吗？**

未配置数据库时，pretix 会在数据目录写入 SQLite 文件。官方说明这只适合评估和开发，生产环境使用 PostgreSQL。本文使用 PostgreSQL。

**Q8：订单邮件没有发出？**

`[mail]` 里的 `host=localhost` 指向 pretix 容器自身。容器里没有可用的发信服务时，邮件无法投递。把 `host`、`port`、`user`、`password` 以及是否启用 `tls` 或 `ssl` 改成你的 SMTP 服务，然后重新创建 pretix 容器。

**Q9：容器启动时提示 sysctl 失败？**

`net.core.somaxconn` 在部分环境里不能由容器修改。日志明确指出这项设置无法写入时，从 `compose.yaml` 的 pretix 服务中删除 `sysctls` 一段，再执行 `docker compose up -d`。

**Q10：arm64 机器可以运行吗？**

`pretix/standalone` 当前发布的镜像架构是 linux/amd64。arm64 主机需要能够运行 amd64 容器，否则无法直接使用这个镜像。

**Q11：如何停止？**

还要保留订单和上传文件时，保留 `data/`、`config/`、`postgres/`、`redis/` 和 `.env`：

```bash
cd /www/wwwroot/pretix
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/pretix
```

**Q12：如何放到 HTTPS 后面？**

对外提供服务时，用反向代理终止 HTTPS，并把请求转到本机 **8345**。把 `url` 改成对外的 HTTPS 地址。代理会改写客户端地址和协议时，再按官方配置说明打开 `trust_x_forwarded_for` 和 `trust_x_forwarded_proto`。只有代理会先去掉并重新写入这些请求头时，才打开这两项。

**Q13：默认密码还能继续使用吗？**

`admin` 只用于首次登录。登录后立即改成自己的密码。仍使用默认密码时，不要把 **8345** 暴露到公网。已经改过密码后，用新密码登录。

## 命令速查

下面的命令假定工作目录里已经有 `.env`、`config/pretix.cfg` 和 `compose.yaml`。

```bash
docker pull docker.xuanyuan.run/pretix/standalone:2026.10.1
docker pull docker.xuanyuan.run/library/postgres:16.16
docker pull docker.xuanyuan.run/library/redis:7.4.12

cd /www/wwwroot/pretix
docker compose up -d
docker compose ps
docker compose logs --tail 80 pretix
curl -sS -o /dev/null -w "%{http_code}
" http://127.0.0.1:8345/healthcheck/
docker compose exec pretix pretix cron
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `http://127.0.0.1:8345/`。首次使用邮箱 `admin@localhost` 和密码 `admin` 登录，然后立即修改密码。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [pretix/standalone 镜像页](https://xuanyuan.cloud/r/pretix/standalone?xy_from=pretix-docker-deploy) | [https://xuanyuan.cloud/r/pretix/standalone](https://xuanyuan.cloud/r/pretix/standalone?xy_from=pretix-docker-deploy) |
| [pretix/standalone 中文页](https://xuanyuan.cloud/zh/r/pretix/standalone?xy_from=pretix-docker-deploy) | [https://xuanyuan.cloud/zh/r/pretix/standalone](https://xuanyuan.cloud/zh/r/pretix/standalone?xy_from=pretix-docker-deploy) |
| [pretix/standalone 标签列表](https://xuanyuan.cloud/r/pretix/standalone/tags?xy_from=pretix-docker-deploy) | [https://xuanyuan.cloud/r/pretix/standalone/tags](https://xuanyuan.cloud/r/pretix/standalone/tags?xy_from=pretix-docker-deploy) |
| [Docker Hub · pretix/standalone](https://hub.docker.com/r/pretix/standalone) | [https://hub.docker.com/r/pretix/standalone](https://hub.docker.com/r/pretix/standalone) |
| [Docker Hub · pretix/standalone 标签](https://hub.docker.com/r/pretix/standalone/tags) | [https://hub.docker.com/r/pretix/standalone/tags](https://hub.docker.com/r/pretix/standalone/tags) |
| [Docker Hub · postgres](https://hub.docker.com/_/postgres) | [https://hub.docker.com/_/postgres](https://hub.docker.com/_/postgres) |
| [Docker Hub · redis](https://hub.docker.com/_/redis) | [https://hub.docker.com/_/redis](https://hub.docker.com/_/redis) |
| [GitHub · pretix/pretix](https://github.com/pretix/pretix) | [https://github.com/pretix/pretix](https://github.com/pretix/pretix) |
| [pretix 项目介绍](https://pretix.eu/about/en/) | [https://pretix.eu/about/en/](https://pretix.eu/about/en/) |
| [Small-scale deployment with Docker](https://docs.pretix.eu/self-hosting/installation/docker_smallscale/) | [https://docs.pretix.eu/self-hosting/installation/docker_smallscale/](https://docs.pretix.eu/self-hosting/installation/docker_smallscale/) |
| [Configuration file](https://docs.pretix.eu/self-hosting/config/) | [https://docs.pretix.eu/self-hosting/config/](https://docs.pretix.eu/self-hosting/config/) |
| [Backups and monitoring](https://docs.pretix.eu/self-hosting/maintenance/) | [https://docs.pretix.eu/self-hosting/maintenance/](https://docs.pretix.eu/self-hosting/maintenance/) |
| [Update notes](https://docs.pretix.eu/self-hosting/updates/) | [https://docs.pretix.eu/self-hosting/updates/](https://docs.pretix.eu/self-hosting/updates/) |
| [Products](https://docs.pretix.eu/guides/products/) | [https://docs.pretix.eu/guides/products/](https://docs.pretix.eu/guides/products/) |
| [Security release 2026.10.1](https://pretix.eu/about/en/blog/20261210-release-2026-10-1/) | [https://pretix.eu/about/en/blog/20261210-release-2026-10-1/](https://pretix.eu/about/en/blog/20261210-release-2026-10-1/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=pretix-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=pretix-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/pretix-docker-deploy?xy_from=pretix-docker-deploy)

*本文基于 [pretix/standalone:2026.10.1](https://xuanyuan.cloud/r/pretix/standalone?xy_from=pretix-docker-deploy)，以 **2026.10.1** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


