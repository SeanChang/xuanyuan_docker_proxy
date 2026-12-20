# Docker 部署 RSSHub：轻松搭建 RSS 订阅源生成服务

![Docker 部署 RSSHub：轻松搭建 RSS 订阅源生成服务](https://img.xuanyuan.cloud/docker/blog/rsshub/rsshub.webp)

*分类: Docker部署教程 | 标签: RSSHub,diygod/rsshub,Docker,轩辕镜像,RSS,订阅源,私有化部署,部署教程 | 发布时间: 2026-12-13 20:09:42*

> RSSHub 是一款面向 RSS 阅读场景的开源订阅源生成服务，旨在把网站、频道和仓库动态整理成标准订阅源，并通过路由地址把分散内容交给阅读器订阅。本文将介绍如何通过 Docker 快速部署 RSSHub，搭建自托管订阅源平台，帮助读者更高效地订阅原本没有 RSS 的内容，适合个人服务器及 NAS 等场景。

## RSSHub 是什么

RSSHub 是 DIYgod 发起、由社区维护的开源 RSS 订阅源生成服务。它按路由读取网站、频道和仓库等来源，把内容整理成阅读器能识别的订阅源。官方介绍称它为全球最大的 RSS 网络，公共实例和自己部署的实例都可以提供这些路由。

网站没有提供订阅地址时，可以把实例地址和路由路径拼成一条 URL，交给阅读器按这个地址拉取更新。路由路径决定读取哪个来源，以及按什么条件筛选。

## RSSHub 能做什么

- **按路由生成订阅源**：用路径指定来源和筛选条件，返回阅读器可订阅的内容。
- **覆盖多种来源**：社区维护的路由可以聚合站点更新、频道内容和仓库动态。
- **交给阅读器订阅**：生成的地址可以放进 RSS 阅读器，也可以配合 Folo 使用。
- **缓存路由结果**：路由结果可以放在内存或 Redis 中，减少对同一来源的重复抓取。
- **按需渲染页面**：需要浏览器渲染的路由，可以由 Browserless 或内置 Chromium 的镜像处理。

## 为什么要使用 RSSHub

不少站点只提供网页列表，阅读器无法直接订阅。逐个打开页面查看更新，容易漏掉新内容，也不方便集中阅读。

RSSHub 把这些来源转成订阅地址，由你自己的实例对外提供。适合已经在用 RSS 阅读器，并希望把订阅源放在个人服务器或 NAS 上的人。

## 使用 Docker 部署 RSSHub

用 Docker 可以把 RSSHub 和它依赖的缓存、浏览器服务一起跑起来，不必在宿主机单独安装 Node.js。部署前准备好 Docker，并确认这台机器能访问你打算订阅的来源站点。

接下来用 Docker Compose 写入配置，启动服务，再在浏览器里打开首页，并访问一条示例订阅地址。

## 环境要求

本文使用 **`diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。macOS 的工作目录换成 `~/docker/rsshub`。

容器内服务听 **1200**。本文把宿主机 **1200** 映到容器 **1200**。Compose 会同时启动 Redis 和 Browserless。Browserless 在容器内使用 **3000**，这个端口不发布到宿主机。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/rsshub`）；macOS 换成 `~/docker/rsshub` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** |
| 磁盘 | `redis/`，供 Redis 写入缓存数据 |
| 端口 | **1200→1200**（订阅服务） |
| 工作目录 | `/www/wwwroot/rsshub` |
| 配置 | `CACHE_TYPE`、`REDIS_URL`、`PLAYWRIGHT_CDP_ENDPOINT`、`BROWSERLESS_TOKEN` |
| 账号 | 无默认登录账号。未设置 `ACCESS_KEY` 时，能访问端口的人都可以请求路由 |
| 工具 | 生成 `BROWSERLESS_TOKEN` 需要本机 `openssl` |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=rsshub-docker-deploy)。

## 标签怎么选

新安装使用完整提交哈希 **`e71adaed39c1268c13be0dfe3030bc008d08f98e`**。不要把 `latest` 写进 Compose。

这个标签对应当前源码发布 **`v2026.12.13-8861.ge71adae`**。同一构建还带有日期标签 `2026-12-13`。日期标签在当天再次构建后可能改指向新的提交，所以命令使用完整提交哈希。

默认镜像不包含 Chromium。需要页面渲染的路由，由 Browserless 提供浏览器。若改用镜像内的 Chromium，把 RSSHub 标签换成 **`chromium-bundled-e71adaed39c1268c13be0dfe3030bc008d08f98e`**，并删掉 `browserless` 服务、`PLAYWRIGHT_CDP_ENDPOINT`，以及 `depends_on` 里的 `browserless`。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`e71adaed39c1268c13be0dfe3030bc008d08f98e`** | 指定提交，不含 Chromium，本文 Compose 使用这一标签 | **是** |
| `2026-12-13` | 当天构建的日期标签，当天后续构建可能覆盖 | 否 |
| `latest` | 浮动到当前构建，不含 Chromium | 否 |
| `chromium-bundled-e71adaed39c1268c13be0dfe3030bc008d08f98e` | 同一提交，镜像内带 Chromium | 仅在不用 Browserless 时改用 |
| `chromium-bundled` | 浮动到当前带 Chromium 的构建 | 否 |
| `chromium-bundled-2026-12-13` | 带 Chromium 的日期标签，当天后续构建可能覆盖 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/diygod/rsshub/tags?xy_from=rsshub-docker-deploy)。源码发布说明见 [v2026.12.13-8861.ge71adae](https://github.com/DIYgod/RSSHub/releases/tag/v2026.12.13-8861.ge71adae)。

Redis 使用 **`library/redis:8.12.2-alpine`**。Browserless 使用 **`ghcr.io/browserless/chromium:v2.66.0`**。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=rsshub-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e
docker pull docker.xuanyuan.run/library/redis:8.12.2-alpine
```

Browserless 来自 GHCR。把 `***` 换成个人中心里的专属域前缀后再拉取。对 `***-ghcr.xuanyuan.run` 不要用 GitHub PAT 执行 `docker login`。

```bash
docker pull ***-ghcr.xuanyuan.run/browserless/chromium:v2.66.0
```

Ubuntu 24.04 上，RSSHub 拉取完成：

```text
e71adaed39c1268c13be0dfe3030bc008d08f98e: Pulling from diygod/rsshub
28cb80aaaf3e: Pull complete
3364cad20f3a: Pull complete
3dd1d3820488: Pull complete
9cbaf127c706: Pull complete
fc44198d3723: Pull complete
477a148251e5: Pull complete
b2cfa146ffc5: Pull complete
067f5ae20a42: Pull complete
2c1ce468d9f3: Pull complete
44136fa355b3: Download complete
cee7c55efeaf: Download complete
Digest: sha256:287e672fd6c457cf0c8977d394473f6690d8afe9dbf6fbc4740e4cda00bec6f5
Status: Downloaded newer image for docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e
docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e
```

Redis 拉取完成：

```text
8.12.2-alpine: Pulling from library/redis
ca5e9f77f69e: Pull complete
be6911281b58: Pull complete
f576f7c3a9cf: Pull complete
541e7115be5c: Pull complete
74c614fb2c68: Pull complete
fab26aba83d9: Pull complete
4f4fb700ef54: Pull complete
a17ebae9b79a: Download complete
6a889b3d127b: Download complete
Digest: sha256:7c001f908c1ff6b7cb87fabf75dce17abea4de0f4a4a1e26d94a43a7c2a4ddb2
Status: Downloaded newer image for docker.xuanyuan.run/library/redis:8.12.2-alpine
docker.xuanyuan.run/library/redis:8.12.2-alpine
```

Browserless 拉取完成：

```text
v2.66.0: Pulling from browserless/chromium
07873f573b71: Pull complete
061e132f6062: Pull complete
51f97ab9224e: Pull complete
c3c5d1177376: Pull complete
4f4fb700ef54: Pull complete
4b1df38a814e: Pull complete
27ebd24306c0: Pull complete
683db2db89a9: Pull complete
19770c776e6e: Pull complete
34c2a97614ef: Pull complete
3a7b3e08d59e: Pull complete
2cc7a7838b33: Pull complete
6b8bed2aba78: Pull complete
e2d934edeacb: Pull complete
35752b36f5e2: Pull complete
9fa3205fa136: Pull complete
e621dc99167f: Pull complete
245e2fc49aa0: Pull complete
1718de7c7033: Pull complete
8c2cf409cbe3: Pull complete
296d380cec22: Pull complete
ccac091d0094: Pull complete
3c7aff99627d: Pull complete
6e998fae14bd: Pull complete
561b96e56283: Pull complete
44136fa355b3: Already exists
5b0a7e21bb46: Download complete
Digest: sha256:8682b53d1709109055daa0a9f55e3d9253210c902749d696469ed90fcf357429
Status: Downloaded newer image for ***-ghcr.xuanyuan.run/browserless/chromium:v2.66.0
***-ghcr.xuanyuan.run/browserless/chromium:v2.66.0
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=rsshub-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/rsshub`**。macOS 用 **`~/docker/rsshub`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `redis/` | `/data` | Redis 缓存数据 |

`1200:1200` 表示宿主机 **1200** 对应容器内 **1200**。Browserless 只在 Compose 网络内给 RSSHub 使用。

`BROWSERLESS_TOKEN` 同时写给 RSSHub 的 `PLAYWRIGHT_CDP_ENDPOINT` 和 Browserless 的 `TOKEN`，两边必须相同。下面用 `openssl` 生成一串十六进制字符，避免令牌里出现需要转义的符号。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/rsshub/redis
cd /www/wwwroot/rsshub
```

macOS：

```bash
mkdir -p ~/docker/rsshub/redis
cd ~/docker/rsshub
```

### 2. 写入令牌

在工作目录生成 `.env`。后面的 Compose 文件会读取其中的 `BROWSERLESS_TOKEN`。

```bash
cd /www/wwwroot/rsshub
BROWSERLESS_TOKEN="$(openssl rand -hex 24)"
printf 'BROWSERLESS_TOKEN=%s
' "$BROWSERLESS_TOKEN" > .env
```

不要把 `.env` 提交到公开仓库。已经生成过令牌时，不要重新执行这一步。正在运行的 Browserless 仍使用旧令牌时，RSSHub 会连不上浏览器。

### 3. 写入 compose.yaml

把下面命令里的 `***` 换成与拉取时相同的专属域前缀。这里的 `EOF` 加了引号，`${BROWSERLESS_TOKEN}` 会原样写入文件，启动时再由 Compose 从 `.env` 代入。

```bash
cd /www/wwwroot/rsshub
cat > compose.yaml <<'EOF'
services:
  rsshub:
    image: docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e
    container_name: rsshub
    restart: unless-stopped
    ports:
      - "1200:1200"
    environment:
      NODE_ENV: production
      CACHE_TYPE: redis
      REDIS_URL: redis://redis:6379/
      CACHE_EXPIRE: "300"
      PLAYWRIGHT_CDP_ENDPOINT: ws://browserless:3000?token=${BROWSERLESS_TOKEN}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:1200/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3
    depends_on:
      redis:
        condition: service_healthy
      browserless:
        condition: service_healthy

  browserless:
    image: ***-ghcr.xuanyuan.run/browserless/chromium:v2.66.0
    container_name: rsshub-browserless
    restart: unless-stopped
    environment:
      TOKEN: ${BROWSERLESS_TOKEN}
    ulimits:
      core:
        hard: 0
        soft: 0
    healthcheck:
      test: ["CMD-SHELL", "curl -f "http://localhost:3000/pressure?token=$$TOKEN""]
      interval: 30s
      timeout: 10s
      retries: 3

  redis:
    image: docker.xuanyuan.run/library/redis:8.12.2-alpine
    container_name: rsshub-redis
    restart: unless-stopped
    volumes:
      - ./redis:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 5s
EOF
grep -E 'image:|1200:1200' compose.yaml
```

`grep` 应看到三个镜像坐标，以及 `1200:1200`。Browserless 那一行应是你的专属域前缀。

| 配置 | 说明 |
|------|------|
| `image` | RSSHub 固定为提交哈希标签 |
| `NODE_ENV` | `production` |
| `CACHE_TYPE` | `redis`，缓存写入 Redis |
| `REDIS_URL` | 指向同一 Compose 网络中的 `redis` 服务 |
| `CACHE_EXPIRE` | 路由缓存秒数，默认也是 300 |
| `PLAYWRIGHT_CDP_ENDPOINT` | 通过 Chrome DevTools Protocol 连接 Browserless |
| `./redis` | Redis 数据目录 |
| `1200:1200` | 订阅服务入口 |

### 4. 启动

```bash
cd /www/wwwroot/rsshub
docker compose up -d
docker compose ps
docker compose logs --tail 80 rsshub
```

Redis 和 Browserless 的健康检查通过后，RSSHub 才会启动。工作目录里没有 `.env` 时，Compose 会提示 `The "BROWSERLESS_TOKEN" variable is not set. Defaulting to a blank string.`，处理方式见「常见问题」。

Ubuntu 24.04 实测：

```text
[+] up 4/4
 ✔ Network rsshub_default       Created             0.2s
 ✔ Container rsshub-redis       Healthy             10.1s
 ✔ Container rsshub-browserless Healthy             37.6s
 ✔ Container rsshub             Started             36.3s
```

```text
NAME                 IMAGE                                                                        COMMAND                  SERVICE       CREATED          STATUS                            PORTS
rsshub               docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e   "dumb-init -- npm ru…"   rsshub        39 seconds ago   Up 3 seconds (health: starting)   0.0.0.0:1200->1200/tcp, [::]:1200->1200/tcp
rsshub-browserless   ***-ghcr.xuanyuan.run/browserless/chromium:v2.66.0                          "./scripts/start.sh"     browserless   41 seconds ago   Up 36 seconds (healthy)           3000/tcp
rsshub-redis         docker.xuanyuan.run/library/redis:8.12.2-alpine                              "docker-entrypoint.s…"   redis         41 seconds ago   Up 37 seconds (healthy)           6379/tcp
```

刚启动时 RSSHub 的健康状态是 `health: starting`。Browserless 的端口列是 `3000/tcp`，没有写成宿主机映射。

```text
rsshub  | 
rsshub  | > rsshub@1.0.0 start
rsshub  | > cross-env NODE_ENV=production NODE_OPTIONS='--max-http-header-size=32768' node dist/index.mjs
rsshub  | 
```

### 5. 检查订阅端口

```bash
curl -fsS -o /dev/null -w "%{http_code}
" http://127.0.0.1:1200/healthz
curl -fsS http://127.0.0.1:1200/ | head
```

Ubuntu 24.04 上，`/healthz` 输出 **200**：

```text
200
```

首页 HTML 的标题是 `Welcome to RSSHub!`，正文里有 `If you see this page, the RSSHub is successfully installed and working.`。若设置了 `ACCESS_KEY`，健康检查地址需要带上 `key` 参数，见「常见问题」。

## 浏览器首次使用

用浏览器打开 `http://127.0.0.1:1200/`。从另一台电脑访问时，把地址换成 `http://服务器IP:1200/`。本次截图地址是 `http://192.168.1.35:1200/`。不要把 **1200** 在未加访问控制的情况下直接暴露到公网。

### 1. 打开首页

页面显示 **Welcome to RSSHub!** 和 **The world's largest RSS Network.**。看到 **If you see this page, the RSSHub is successfully installed and working.** 时，说明实例已经在响应请求。

「Home」打开官方文档。「Try Folo」打开 Folo。「GitHub」打开 RSSHub 仓库。

![RSSHub 首页：打开 1200 端口，确认出现 Welcome to RSSHub!](https://img.xuanyuan.cloud/docker/blog/rsshub/rsshub-1.webp)

### 2. 查看调试信息

`DEBUG_INFO` 默认开启。点开首页下方的 **Debug Info**，可以查看 **Git Hash**、**Git Date**、**Cache Duration** 和 **Uptime**。

本次 **Git Hash** 显示为 `e71adaed`，是完整提交哈希的前 8 位。**Git Date** 为 `Sun, 13 Dec 2026 07:21:50 GMT`。**Cache Duration** 为 `300s`。**Hot Routes** 里可以看到 `/healthz`。

![RSSHub 调试信息：展开 Debug Info，核对 Git Hash 和 Cache Duration](https://img.xuanyuan.cloud/docker/blog/rsshub/rsshub-2.webp)

### 3. 打开一条订阅

路由 `/github/issue/DIYgod/RSSHub/open` 返回该仓库处于打开状态的 Issue。在浏览器打开：

```text
http://192.168.1.35:1200/github/issue/DIYgod/RSSHub/open
```

本机访问时把主机换成 `127.0.0.1`。本次请求成功后，浏览器按 XML 显示订阅源，并提示这份 XML 没有关联样式表。订阅源标题是 **DIYgod/RSSHub Open Issues**。未认证的 GitHub API 有频率限制，失败时的处理见「常见问题」。

![RSSHub 示例订阅：打开 GitHub Issue 路由，确认浏览器返回订阅源 XML](https://img.xuanyuan.cloud/docker/blog/rsshub/rsshub-3.webp)

### 4. 把地址交给阅读器

复制地址栏里的完整 URL，填进 RSS 阅读器。阅读器之后按这个地址拉取更新。

默认输出格式是 RSS。地址后加上 `?format=atom` 或 `?format=json`，可以改用 Atom 或 JSON。

官方入门示例使用 Telegram 频道：`/telegram/channel/awesomeRSSHub`。只有这台机器能访问对应来源时，这条路由才会返回订阅内容。

也可以在宿主机请求示例地址：

```bash
curl -fsS "http://127.0.0.1:1200/github/issue/DIYgod/RSSHub/open"
```

## 备选：docker run

没有 Compose 时可用下面的命令。单容器方式不包含 Redis 和 Browserless。未设置 `CACHE_TYPE` 时，缓存留在内存中，容器重建后缓存清空。需要页面渲染的路由，把镜像换成带 Chromium 的提交标签。

Compose 已在跑时，先到工作目录执行 `docker compose down`，再跑这些命令，避免容器名和端口冲突。

不需要浏览器渲染时：

```bash
docker run -d 
  --name rsshub 
  --restart unless-stopped 
  -p 1200:1200 
  -e NODE_ENV=production 
  -e CACHE_EXPIRE=300 
  docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e
```

需要镜像内 Chromium 时，先拉取对应标签，再启动：

```bash
docker pull docker.xuanyuan.run/diygod/rsshub:chromium-bundled-e71adaed39c1268c13be0dfe3030bc008d08f98e

docker run -d 
  --name rsshub 
  --restart unless-stopped 
  -p 1200:1200 
  -e NODE_ENV=production 
  -e CACHE_EXPIRE=300 
  docker.xuanyuan.run/diygod/rsshub:chromium-bundled-e71adaed39c1268c13be0dfe3030bc008d08f98e
```

查看状态：

```bash
docker ps --filter name=rsshub
docker logs --tail 80 rsshub
curl -fsS -o /dev/null -w "%{http_code}
" http://127.0.0.1:1200/healthz
```

## 常见问题

**Q1：为什么网页端口是 1200？**

容器内服务默认听 **1200**。本文把宿主机 **1200** 映到容器 **1200**。

**Q2：1200 已被占用怎么办？**

只改端口映射的左侧，例如 `"11200:1200"`，容器内仍然是 **1200**。然后执行：

```bash
cd /www/wwwroot/rsshub
docker compose up -d
```

浏览器和订阅地址改用新的宿主机端口，例如 `http://127.0.0.1:11200/`。

**Q3：为什么不把 Browserless 的 3000 映射出来？**

Browserless 只给同一 Compose 网络里的 RSSHub 使用。宿主机 **3000** 也容易和本机前端开发服务冲突。排查浏览器服务时，看 `docker compose logs browserless`。

**Q4：启动时提示 `BROWSERLESS_TOKEN` 未设置？**

工作目录里没有 `.env`，或者 `.env` 里没有 `BROWSERLESS_TOKEN` 时，`docker compose up -d` 和 `docker compose ps` 会提示：

```text
WARN[0000] The "BROWSERLESS_TOKEN" variable is not set. Defaulting to a blank string.
```

这时 Compose 把令牌当成空字符串。先按「写入令牌」生成 `.env`，再执行 `docker compose up -d`。已经启动过时，补上 `.env` 后再执行同一条启动命令。

**Q5：RSSHub 一直停在等待启动？**

先看 Redis 和 Browserless 的状态：

```bash
cd /www/wwwroot/rsshub
docker compose ps
docker compose logs --tail 80 redis
docker compose logs --tail 80 browserless
```

`depends_on` 要求这两个服务先通过健康检查。Browserless 未进入 healthy 时，先看它的日志，并确认 `.env` 里的 `BROWSERLESS_TOKEN` 与当前容器使用的令牌一致。然后执行 `docker compose up -d`。

**Q6：示例订阅返回错误？**

先确认首页和 `/healthz` 可以访问。再确认容器能访问 GitHub API。未设置 `GITHUB_ACCESS_TOKEN` 时，GitHub 可能因频率限制拒绝请求。可以在 `rsshub` 的 `environment` 中增加自己的令牌，然后执行 `docker compose up -d`：

```yaml
GITHUB_ACCESS_TOKEN: "你的 GitHub 令牌"
```

令牌只留在自己的 `compose.yaml` 中，不要提交到公开仓库。某一来源站点从这台机器访问失败时，对应路由也不会返回订阅内容。

**Q7：如何限制谁能访问这个实例？**

设置 `ACCESS_KEY` 后，请求需要带上 `key`，或带上按路由计算出的 `code`。在 `rsshub` 的 `environment` 中增加：

```yaml
ACCESS_KEY: "换成你自己的访问密钥"
```

健康检查也要带上密钥。把 `rsshub` 的健康检查改成：

```yaml
test: ["CMD", "curl", "-f", "http://localhost:1200/healthz?key=换成你自己的访问密钥"]
```

然后执行 `docker compose up -d`。阅读器订阅地址同样需要带上 `?key=`。`code` 是路由路径和访问密钥直接拼接后的 MD5，例如路径 `/github/issue/DIYgod/RSSHub/open` 后面接上你设置的访问密钥。

**Q8：路由需要登录 Cookie 怎么办？**

部分路由读取专用环境变量，例如站点 Cookie 或 API 令牌。变量名以该路由的文档为准，写进 `rsshub` 的 `environment` 后执行 `docker compose up -d`。不要把这些值写进公开仓库。

**Q9：如何升级？**

先查看新的源码发布说明，记下对应的完整提交哈希。把 Compose 与 `docker pull` 中的 RSSHub 标签改成新的提交哈希；若使用带 Chromium 的变体，标签前保留 `chromium-bundled-`。然后执行：

```bash
cd /www/wwwroot/rsshub
docker compose pull
docker compose up -d
```

Redis 数据留在 `redis/`。升级 RSSHub 时保留这个目录，缓存可以继续使用。

**Q10：如何停止？**

还要保留 Redis 缓存时，保留 `redis/`：

```bash
cd /www/wwwroot/rsshub
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/rsshub
```

**Q11：只用内存缓存可以吗？**

可以。把 `CACHE_TYPE` 改成 `memory`，并去掉对 Redis 的依赖后，缓存只留在进程内。本文使用 Redis，缓存写到 `redis/`。单容器的内存缓存见「备选：docker run」。

## 命令速查

```bash
docker pull docker.xuanyuan.run/diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e
docker pull docker.xuanyuan.run/library/redis:8.12.2-alpine
docker pull ***-ghcr.xuanyuan.run/browserless/chromium:v2.66.0

cd /www/wwwroot/rsshub
docker compose up -d
docker compose ps
docker compose logs --tail 80 rsshub
curl -fsS -o /dev/null -w "%{http_code}
" http://127.0.0.1:1200/healthz
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `http://127.0.0.1:1200/`。示例订阅地址是 `/github/issue/DIYgod/RSSHub/open`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [diygod/rsshub 镜像页](https://xuanyuan.cloud/r/diygod/rsshub?xy_from=rsshub-docker-deploy) | [https://xuanyuan.cloud/r/diygod/rsshub](https://xuanyuan.cloud/r/diygod/rsshub?xy_from=rsshub-docker-deploy) |
| [diygod/rsshub 中文页](https://xuanyuan.cloud/zh/r/diygod/rsshub?xy_from=rsshub-docker-deploy) | [https://xuanyuan.cloud/zh/r/diygod/rsshub](https://xuanyuan.cloud/zh/r/diygod/rsshub?xy_from=rsshub-docker-deploy) |
| [diygod/rsshub 标签列表](https://xuanyuan.cloud/r/diygod/rsshub/tags?xy_from=rsshub-docker-deploy) | [https://xuanyuan.cloud/r/diygod/rsshub/tags](https://xuanyuan.cloud/r/diygod/rsshub/tags?xy_from=rsshub-docker-deploy) |
| [browserless/chromium 镜像页](https://xuanyuan.cloud/ghcr.io/browserless/chromium?xy_from=rsshub-docker-deploy) | [https://xuanyuan.cloud/ghcr.io/browserless/chromium](https://xuanyuan.cloud/ghcr.io/browserless/chromium?xy_from=rsshub-docker-deploy) |
| [Docker Hub · diygod/rsshub](https://hub.docker.com/r/diygod/rsshub) | [https://hub.docker.com/r/diygod/rsshub](https://hub.docker.com/r/diygod/rsshub) |
| [GitHub · DIYgod/RSSHub](https://github.com/DIYgod/RSSHub) | [https://github.com/DIYgod/RSSHub](https://github.com/DIYgod/RSSHub) |
| [Release v2026.12.13-8861.ge71adae](https://github.com/DIYgod/RSSHub/releases/tag/v2026.12.13-8861.ge71adae) | [https://github.com/DIYgod/RSSHub/releases/tag/v2026.12.13-8861.ge71adae](https://github.com/DIYgod/RSSHub/releases/tag/v2026.12.13-8861.ge71adae) |
| [RSSHub 部署文档](https://docs.rsshub.app/deploy/) | [https://docs.rsshub.app/deploy/](https://docs.rsshub.app/deploy/) |
| [RSSHub 配置说明](https://docs.rsshub.app/deploy/config) | [https://docs.rsshub.app/deploy/config](https://docs.rsshub.app/deploy/config) |
| [RSSHub 入门](https://docs.rsshub.app/guide/) | [https://docs.rsshub.app/guide/](https://docs.rsshub.app/guide/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=rsshub-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=rsshub-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/rsshub-docker-deploy?xy_from=rsshub-docker-deploy)

*本文基于 [diygod/rsshub:e71adaed39c1268c13be0dfe3030bc008d08f98e](https://xuanyuan.cloud/r/diygod/rsshub?xy_from=rsshub-docker-deploy)，以提交 **e71adaed39c1268c13be0dfe3030bc008d08f98e** 版本实测，配套 Redis **8.12.2-alpine** 与 Browserless **v2.66.0**，测试平台 **Ubuntu 24.04** Linux。*


