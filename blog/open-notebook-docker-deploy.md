# Docker 部署 Open Notebook：轻松搭建私有化 AI 笔记本平台

![Docker 部署 Open Notebook：轻松搭建私有化 AI 笔记本平台](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook.webp)

*分类: Docker部署教程 | 标签: Open Notebook,lfnovo/open_notebook,Docker,轩辕镜像,Notebook LM,AI 笔记本,SurrealDB,私有化部署,部署教程 | 发布时间: 2026-12-04 11:49:26*

> Open Notebook 是开源、可私有化部署的 AI 研究笔记本，用来整理 PDF、网页、音视频等资料，并基于你选定的模型做检索与对话，也可生成多说话人播客。本文将介绍如何通过 Docker Compose 部署 lfnovo/open_notebook 与 SurrealDB，在浏览器里接入模型并创建笔记本，适合希望把 Notebook LM 类工作流留在自己机器上的研究者与团队。

## Open Notebook 是什么

Open Notebook 是开源的私有化 AI 研究笔记本。你把 PDF、网页、音视频等资料放进笔记本，再基于这些内容做检索、对话、笔记和播客生成。它的能力接近 Google Notebook LM，镜像坐标是 `lfnovo/open_notebook`，项目主页见 [open-notebook.ai](https://www.open-notebook.ai/)。

和 Notebook LM 不同，资料与数据库留在你自己的机器上，模型也不绑死一家：可选 OpenAI、Anthropic、Google、Ollama 等二十多家提供商，也可接 OpenAI 兼容接口。

## Open Notebook 能做什么

- **多类型资料入库**：把 PDF、Office、网页、音视频等加入笔记本，由后台 worker 处理并做嵌入。
- **带出处的对话**：在笔记本里提问，回答会引用用到的来源、笔记与见解。
- **全文与向量检索**：跨笔记本搜索已入库内容；需要先配好默认嵌入模型。
- **多说话人播客**：按配置生成 1～4 人播客，说话人数量比 Notebook LM 的双人格式更灵活。
- **REST API**：同容器提供 HTTP API，便于脚本与自动化对接。

## 为什么要使用 Open Notebook

研究笔记和客户材料往往不适合上传到第三方 Notebook 服务；只绑定一家云端模型，成本和可用性也不好控。

Open Notebook 把应用与数据放在本机或内网，提供商密钥经加密后保存在你的数据卷里。适合个人研究者、需要资料不出域的小团队，以及已经在用 Ollama / LM Studio、想把「资料 + 对话」收成一套 Web 服务的人。

## 使用 Docker 部署 Open Notebook

官方推荐用 Docker Compose 同时启动 SurrealDB 与 Open Notebook。应用容器内已带 Web UI、API 和后台 worker，不必再单独起 worker。

部署前准备好 Docker、数据目录，以及用来加密提供商密钥的随机串。接下来写入 Compose 与 `.env`，启动后打开浏览器，在「模型」页接入提供商，再创建笔记本验证。

## 环境要求

本文使用 **`lfnovo/open_notebook:1.16.0`** 版本实测，数据库使用 **`surrealdb/surrealdb:v2.7.0`**（对应官方 Compose 示例中的 `v2` 线）。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。该应用标签与 GitHub [v1.16.0](https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0) 一致；Docker Hub 上它与浮动标签 `v1-latest` 同版。`v1-latest`、`latest`、SurrealDB 的 `v2` 会随发版改指向，本文命令固定上述具体标签。

镜像提供 **linux/amd64**、**linux/arm64**。Docker Hub 上 `1.16.0` 的 amd64 压缩体积约 **567 MB**，`v2.7.0` 约 **31 MB**。官方建议至少约 **4 GB** 可用内存。局域网实测地址是 **`http://192.168.1.35:8502`**，请换成你的主机 IP。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/open-notebook`）；macOS 换成 `~/docker/open-notebook` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64** 或 **linux/arm64** |
| 内存 | 建议 **4 GB** 及以上可用 |
| 磁盘 | 两份镜像约 **600 MB**；再加 `notebook_data/`、`surreal_data/` 随资料增长 |
| 端口 | **8502→8502**（Web UI）；**5055→5055**（API）；**127.0.0.1:8000→8000**（SurrealDB，仅本机调试） |
| 工作目录 | `/www/wwwroot/open-notebook` |
| 账号 | 登录密码来自 `.env` 的 `OPEN_NOTEBOOK_PASSWORD`；未设置则无登录页 |
| 模型 | 启动后在「模型」页配置云端 API Key，或本机 / 旁路 Ollama 等 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=open-notebook-docker-deploy)。

## 标签怎么选

新安装使用 **`1.16.0`**（应用）与 **`v2.7.0`**（SurrealDB）。不要把 `v1-latest`、`latest`、`v2` 这类浮动标签写进 Compose。带 `-single` 后缀的是把 SurrealDB 打进同一容器的旧方案，上游已标注弃用，新装不要选。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`1.16.0`** | 当前稳定应用版（与 `v1-latest` 同版） | **是**（Compose 主路径） |
| **`surrealdb/surrealdb:v2.7.0`** | 官方 Compose 所用 `v2` 线的具体补丁 | **是** |
| `v1-latest` | 浮动到 1.x 最新 | 否 |
| `1.15.1` | 上一稳定线 | 否；新装优先 `1.16.0` |
| `1.16.0-single` / `v1-latest-single` | 单容器，计划在 v2 移除 | 否；仅备选 `docker run` |
| `v1-dev` / `v1-dev-single` | 开发构建 | 否 |

应用标签见 [open_notebook 标签列表](https://xuanyuan.cloud/r/lfnovo/open_notebook/tags?xy_from=open-notebook-docker-deploy)。发行说明见 [Open Notebook v1.16.0](https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=open-notebook-docker-deploy) **加速拉取**。Compose 主路径需要两份镜像：

```bash
docker pull docker.xuanyuan.run/lfnovo/open_notebook:1.16.0
docker pull docker.xuanyuan.run/surrealdb/surrealdb:v2.7.0
```

Ubuntu 24.04 实测：

```text
1.16.0: Pulling from lfnovo/open_notebook
30cf67d7101c: Pull complete
4e58e9ce13d5: Pull complete
e3e428093f5e: Pull complete
286d8c291daa: Pull complete
a34dca4c4ad5: Pull complete
40748add9f4f: Pull complete
45f6b0f8abb0: Pull complete
8a5d6106e249: Pull complete
8bc696a6995a: Pull complete
5862dd6db2c8: Pull complete
ea933ac95961: Pull complete
550b694e7c86: Pull complete
27ddab39824f: Pull complete
4f4fb700ef54: Pull complete
4c08dd0991f0: Pull complete
44136fa355b3: Download complete
7f5b836390cd: Download complete
Digest: sha256:c68615cc01ce2c6fc1b57ef368e114bd9dc7eff8ff555f3100e3e9986dc356a6
Status: Downloaded newer image for docker.xuanyuan.run/lfnovo/open_notebook:1.16.0
docker.xuanyuan.run/lfnovo/open_notebook:1.16.0
```

```text
v2.7.0: Pulling from surrealdb/surrealdb
f18c1d441b4d: Pull complete
9201e51fe8c1: Pull complete
7aa0603da132: Pull complete
0dff3cedfc4b: Pull complete
be42b23d0328: Pull complete
5f9b5fc2f59e: Pull complete
74f0e7ef7545: Pull complete
4b0cf376f6b1: Pull complete
d5617bd2d68d: Pull complete
a7b629aba961: Pull complete
44136fa355b3: Already exists
e76040de3b19: Download complete
Digest: sha256:e5d7387e3727bbe2f7cd6d869e48cd34777272258572ead37c9656b25f745723
Status: Downloaded newer image for docker.xuanyuan.run/surrealdb/surrealdb:v2.7.0
docker.xuanyuan.run/surrealdb/surrealdb:v2.7.0
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=open-notebook-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/open-notebook`**。macOS 用 **`~/docker/open-notebook`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `notebook_data/` | `/app/data` | 上传资料、应用数据、可选抽取引擎缓存 |
| `surreal_data/` | `/mydata` | SurrealDB（RocksDB）数据 |

`.env` 与 `compose.yaml` 放在同一目录。Compose 只从 `.env` 插值读取 `OPEN_NOTEBOOK_ENCRYPTION_KEY`、`OPEN_NOTEBOOK_PASSWORD`、`SURREAL_USER`、`SURREAL_PASSWORD`；其它变量须写进 `environment:`。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/open-notebook/notebook_data 
  /www/wwwroot/open-notebook/surreal_data
sudo chown -R "$USER:$USER" /www/wwwroot/open-notebook
cd /www/wwwroot/open-notebook
```

macOS：

```bash
mkdir -p ~/docker/open-notebook/notebook_data ~/docker/open-notebook/surreal_data
cd ~/docker/open-notebook
```

### 2. 生成 .env

还没有 `.env` 时才执行下面这段。已经保存过提供商密钥后再改 `OPEN_NOTEBOOK_ENCRYPTION_KEY`，旧密钥解不开，只能在「模型」页删掉配置后重新录入。

```bash
cd /www/wwwroot/open-notebook
if [ ! -f .env ]; then
  umask 077
  printf '%s
' 
    "OPEN_NOTEBOOK_ENCRYPTION_KEY=$(openssl rand -hex 32)" 
    "OPEN_NOTEBOOK_PASSWORD=$(openssl rand -hex 16)" 
    "SURREAL_USER=root" 
    "SURREAL_PASSWORD=$(openssl rand -hex 16)" 
    > .env
  chmod 600 .env
fi
test -s .env && echo ".env 已就绪"
```

Ubuntu 24.04 实测输出：`.env 已就绪`。

把 `.env` 备份到密码管理器。局域网或公网能访问本机时，`OPEN_NOTEBOOK_PASSWORD` 必须非空。仅本机访问、且把 UI / API 端口改绑到 `127.0.0.1` 时，才可把该行留空以关闭登录页。

### 3. 写入 compose.yaml

`8502:8502` 是 Web UI，`5055:5055` 是 API。SurrealDB 映射为 `127.0.0.1:8000:8000`，只给本机调试；应用经 Compose 网络访问 `ws://surrealdb:8000/rpc`，不必对局域网开放 **8000**。

实测用 `http://192.168.1.35:8502` 打开时，前端自动把 API 定为 `http://192.168.1.35:5055`，因此客户端需要能同时访问 **8502** 与 **5055**。若只想对外开一个端口，见本节末的 `API_URL`。

```bash
cd /www/wwwroot/open-notebook
cat > compose.yaml <<'EOF'
services:
  surrealdb:
    image: docker.xuanyuan.run/surrealdb/surrealdb:v2.7.0
    container_name: open-notebook-surrealdb
    restart: unless-stopped
    user: root
    command:
      - start
      - --log
      - info
      - --user
      - ${SURREAL_USER:-root}
      - --pass
      - ${SURREAL_PASSWORD:-root}
      - rocksdb:/mydata/mydatabase.db
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - ./surreal_data:/mydata
    environment:
      SURREAL_EXPERIMENTAL_GRAPHQL: "true"
      TZ: Asia/Shanghai

  open_notebook:
    image: docker.xuanyuan.run/lfnovo/open_notebook:1.16.0
    container_name: open-notebook
    restart: unless-stopped
    depends_on:
      - surrealdb
    ports:
      - "8502:8502"
      - "5055:5055"
    environment:
      OPEN_NOTEBOOK_ENCRYPTION_KEY: ${OPEN_NOTEBOOK_ENCRYPTION_KEY:-change-me-to-a-secret-string}
      OPEN_NOTEBOOK_PASSWORD: ${OPEN_NOTEBOOK_PASSWORD:-}
      SURREAL_URL: ws://surrealdb:8000/rpc
      SURREAL_USER: ${SURREAL_USER:-root}
      SURREAL_PASSWORD: ${SURREAL_PASSWORD:-root}
      SURREAL_NAMESPACE: open_notebook
      SURREAL_DATABASE: open_notebook
      TZ: Asia/Shanghai
    volumes:
      - ./notebook_data:/app/data
EOF
```

| 配置 | 说明 |
|------|------|
| `image`（应用） | 标签 `1.16.0` |
| `image`（库） | 标签 `v2.7.0` |
| `8502:8502` | Web UI |
| `5055:5055` | API；局域网默认由前端直连 |
| `./notebook_data`、`./surreal_data` | 持久化目录 |
| `OPEN_NOTEBOOK_PASSWORD` | 来自 `.env`；共享网络必填 |

只对外暴露 **8502** 时：在 `open_notebook` 的 `environment:` 增加一行 `API_URL: http://服务器IP:8502`（换成你的地址，不要带 `/api`），再执行 `docker compose up -d`。

### 4. 启动

```bash
cd /www/wwwroot/open-notebook
docker compose up -d
docker compose ps
docker compose logs -f open_notebook
```

Ubuntu 24.04 实测：

```text
[+] up 3/3
 ✔ Network open-notebook_default     Created
 ✔ Container open-notebook-surrealdb Started
 ✔ Container open-notebook           Started

NAME                      IMAGE                                             COMMAND                  SERVICE         CREATED         STATUS         PORTS
open-notebook             docker.xuanyuan.run/lfnovo/open_notebook:1.16.0   "/app/scripts/docker…"   open_notebook   6 seconds ago   Up 3 seconds   0.0.0.0:5055->5055/tcp, [::]:5055->5055/tcp, 0.0.0.0:8502->8502/tcp, [::]:8502->8502/tcp
open-notebook-surrealdb   docker.xuanyuan.run/surrealdb/surrealdb:v2.7.0    "/surreal start --lo…"   surrealdb       7 seconds ago   Up 4 seconds   127.0.0.1:8000->8000/tcp
```

首次启动会跑数据库迁移（实测迁移到版本 **28**）。迁移未完成时，`curl` 可能出现 `Connection reset by peer`。等到日志出现迁移完成、Uvicorn 监听 **5055**、前端 Ready，再探测：

```text
open-notebook  | [entrypoint] Starting Open Notebook.
open-notebook  | 2026-12-04 11:34:52.762 | INFO     | api.main:_run_database_migrations:211 - Current database version: 0
open-notebook  | 2026-12-04 11:34:52.850 | WARNING  | api.main:_run_database_migrations:214 - Database migrations are pending. Running migrations...
open-notebook  | 2026-12-04 11:35:00.892 | INFO     | open_notebook.database.async_migrate:run_migration_up:246 - Migration successful. New version: 28
open-notebook  | 2026-12-04 11:35:00.981 | SUCCESS  | api.main:_run_database_migrations:217 - Migrations completed successfully. Database is now at version 28
open-notebook  | 2026-12-04 11:35:00.982 | SUCCESS  | api.main:lifespan:270 - API initialization completed successfully
open-notebook  | INFO:     Application startup complete.
open-notebook  | INFO:     Uvicorn running on http://0.0.0.0:5055 (Press CTRL+C to quit)
open-notebook  | INFO:     127.0.0.1:35190 - "GET /health HTTP/1.1" 200 OK
open-notebook  | API is ready! Starting frontend...
open-notebook  | ▲ Next.js 16.4.5
open-notebook  | - Local:         http://localhost:8502
open-notebook  | - Network:       http://0.0.0.0:8502
open-notebook  | ✓ Ready in 0ms
open-notebook  | [runtime-config] Auto-detected API URL: http://192.168.1.35:5055 (proto=http, host=192.168.1.35:8502)
```

本机探测：

```bash
curl -sS http://127.0.0.1:5055/health
```

就绪后应返回 `{"status":"healthy"}`。实测日志里已有 `GET /health` **200**。确认两个容器均为 **Up** 后再打开浏览器。

改过 `environment:` 或 `.env` 后，用 `docker compose up -d` 重建容器；`docker compose restart` 不会带上新环境变量。

## 浏览器首次使用

浏览器访问：

```text
http://服务器IP:8502
```

把 `服务器IP` 换成你的主机地址。实测为 `http://192.168.1.35:8502`。侧栏可切换语言；本文截图为中文界面。

### 1. 登录

设置了 `OPEN_NOTEBOOK_PASSWORD` 时，先进入登录页。密码取自工作目录 `.env` 中该变量的值，输入后点「登录」。页脚会显示版本 **1.16.0** 与后端地址（实测为 `http://192.168.1.35:5055`）。

![登录页：输入密码后点「登录」进入应用](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-1.webp)

### 2. 创建笔记本

登录后进入「笔记本」列表。空库时提示「未找到结果」，可点「创建笔记本」。

![笔记本列表为空：点「创建笔记本」开始](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-2.webp)

在「创建新笔记本」对话框填写「名称」与「描述」，再点「创建新笔记本」。实测示例名称为「轩辕镜像」。

![创建新笔记本：填写名称与描述后创建](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-3.webp)

进入笔记本后是三栏：「来源」「笔记」「与笔记本对话」。尚未配置聊天模型时，对话区会提示到「模型」页设置，再回来聊天。

![笔记本三栏：未配聊天模型时，对话区提示先去「模型」页](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-4.webp)

### 3. 接入 AI 提供商

侧栏「管理」下打开「模型」。至少需要一个**聊天模型**才能对话；要做全文 / 向量检索和来源嵌入，还要再配**嵌入模型**。

1. 找到提供商（实测用 DeepSeek），点「添加配置」。
2. 填写「配置名称」与「API 密钥」。本地 Ollama 等可留空密钥，并填写「基础 URL」（Compose 旁路容器常用 `http://ollama:11434`；宿主机上的 Ollama 常用 `http://host.docker.internal:11434`，Linux 需在 `open_notebook` 服务上加 `extra_hosts: ["host.docker.internal:host-gateway"]`）。
3. 点「添加配置」，再点该配置上的「测试」，确认提示连接成功。

![「模型」页：为 DeepSeek 填写配置名称与 API 密钥](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-5.webp)

![配置显示「已配置」：点「测试」确认连接成功](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-6.webp)

4. 点该配置上的「模型」，打开「发现模型」。先选「模型类型」（例如「语言」），勾选要加入的模型，再点「添加」。
5. 回到「默认模型分配」，点「自动分配默认值」，或手动指定「聊天模型」与「嵌入模型」。

![「发现模型」：勾选语言模型后点「添加」](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-7.webp)

![已指定聊天模型后，若仍缺嵌入模型，顶部会继续提示](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-8.webp)

DeepSeek、Anthropic 等只提供语言模型：聊天可以先跑起来，但嵌入仍要另配一家（如 OpenAI、Google、Ollama）。缺嵌入时，「添加来源」后的向量处理与「提问与搜索」会受限。

### 4. 回到笔记本验证对话

返回刚才的笔记本。底部模型选择器应显示已选聊天模型（实测为 `deepseek-flash`）。在「与笔记本对话」输入框提问并发送；也可用 **Ctrl+Enter**（macOS 为 **⌘+Enter**）。

![对话区已显示聊天模型：输入问题后发送](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-9.webp)

![模型返回回复：聊天可用](https://img.xuanyuan.cloud/docker/blog/open-notebook/open-notebook-10.webp)

能收到回复，说明 Web UI、API、数据库与聊天模型已可用。补齐嵌入模型后，再在左侧「添加来源」上传 PDF 或粘贴文本，即可继续试用检索与带出处的问答。

## 备选：docker run

无 Compose、或托管平台只允许单容器时，可临时用 **`1.16.0-single`**。上游已标注弃用，计划在 v2 移除；新装优先 Compose。单容器内嵌 SurrealDB，必须同时挂载 `/app/data` 与 `/mydata`，且 `SURREAL_USER` / `SURREAL_PASSWORD` 只能是 `root` / `root`。

先拉镜像：

```bash
docker pull docker.xuanyuan.run/lfnovo/open_notebook:1.16.0-single
```

再启动（把密钥换成你自己生成的值；局域网只暴露 **8502** 时再加 `-e API_URL=http://服务器IP:8502`）：

```bash
sudo mkdir -p /www/wwwroot/open-notebook/notebook_data 
  /www/wwwroot/open-notebook/surreal_data
cd /www/wwwroot/open-notebook

docker run -d 
  --name open-notebook 
  --restart unless-stopped 
  -p 8502:8502 
  -p 5055:5055 
  -e OPEN_NOTEBOOK_ENCRYPTION_KEY=换成你的长随机串 
  -e OPEN_NOTEBOOK_PASSWORD=换成你的密码 
  -e SURREAL_URL=ws://localhost:8000/rpc 
  -e SURREAL_USER=root 
  -e SURREAL_PASSWORD=root 
  -e SURREAL_NAMESPACE=open_notebook 
  -e SURREAL_DATABASE=open_notebook 
  -e TZ=Asia/Shanghai 
  -v /www/wwwroot/open-notebook/notebook_data:/app/data 
  -v /www/wwwroot/open-notebook/surreal_data:/mydata 
  docker.xuanyuan.run/lfnovo/open_notebook:1.16.0-single
```

查看状态：

```bash
docker ps --filter name=open-notebook
docker logs --tail 80 open-notebook
curl -sS http://127.0.0.1:5055/health
```

## 常见问题

**Q1：为什么要同时映射 8502 和 5055？**

浏览器打开 UI 后，默认会向同一主机的 **5055** 发 API（实测自动探测为 `http://192.168.1.35:5055`）。两边都映射最省事。只想对外开一个端口时，设置 `API_URL` 为你打开 UI 的地址（不要带 `/api`）。

**Q2：刚启动时 curl /health 报 Connection reset？**

首次启动要跑迁移，API 尚未就绪。看日志等到 `Migrations completed` 与 `Uvicorn running on http://0.0.0.0:5055` 后再执行 `curl`。此前前端日志里的 `Attempt n/60: API not ready yet` 是在等待 API。

**Q3：UI 能打开，但提示连不上 API？**

执行 `docker compose logs --tail 100 open_notebook`，确认迁移结束且 `/health` 正常。从其它机器访问时，检查防火墙是否放行 **5055**，或按上文配置 `API_URL`。

**Q4：改加密密钥后「模型」里出现 Decryption Error？**

`OPEN_NOTEBOOK_ENCRYPTION_KEY` 必须与当初保存密钥时一致。换密钥后只能删除旧配置再添加。升级前先备份 `.env`。

**Q5：SurrealDB 日志出现 Permission denied / Failed to create RocksDB directory？**

Linux 上使用 bind mount 时，`surrealdb` 服务需要 `user: root`（本文 Compose 已写）。确认后执行：

```bash
cd /www/wwwroot/open-notebook
docker compose up -d --force-recreate
```

**Q6：来源一直停在排队？**

worker 跑在 `open_notebook` 容器内：

```bash
cd /www/wwwroot/open-notebook
docker compose logs --tail 100 open_notebook
```

本地大模型并行压力大时，可在 `environment:` 增加 `OPEN_NOTEBOOK_WORKER_MAX_TASKS=1`，再执行 `docker compose up -d`。

**Q7：对话区提示尚未选择聊天模型，或顶部提示缺少嵌入模型？**

打开「模型 → 默认模型分配」，指定「聊天模型」与「嵌入模型」，或点「自动分配默认值」。DeepSeek 这类只有语言模型的提供商，还要再配一家带嵌入能力的服务。

**Q8：单容器和 Compose 怎么选？**

新装用 Compose（`1.16.0` + `v2.7.0`）。`*-single` 仅适合临时试玩或只能跑一个容器的平台，上游计划在 v2 移除。

**Q9：如何升级？**

先备份 `notebook_data/`、`surreal_data/` 与 `.env`。自 **1.15.0** 起，已保存（或迁移）的 API Key 使用新加密格式，降级到更早版本可能读不出来。改标签后：

```bash
cd /www/wwwroot/open-notebook
docker compose pull
docker compose up -d
```

升级前看 [标签列表](https://xuanyuan.cloud/r/lfnovo/open_notebook/tags?xy_from=open-notebook-docker-deploy) 与对应 Release。

**Q10：如何停止与备份？**

保留数据时不要删除两个数据目录：

```bash
cd /www/wwwroot/open-notebook
docker compose down
```

备份示例：

```bash
cd /www/wwwroot/open-notebook
docker compose down
sudo tar czf open-notebook-backup.tgz notebook_data surreal_data .env compose.yaml
docker compose up -d
```

**Q11：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=open-notebook-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=open-notebook-docker-deploy) 处理。其他见 [常见问题](https://xuanyuan.cloud/faq?xy_from=open-notebook-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/lfnovo/open_notebook:1.16.0
docker pull docker.xuanyuan.run/surrealdb/surrealdb:v2.7.0

cd /www/wwwroot/open-notebook
docker compose up -d
docker compose ps
docker compose logs -f open_notebook
curl -sS http://127.0.0.1:5055/health
docker compose down
```

浏览器：`http://服务器IP:8502`。健康检查：`http://服务器IP:5055/health`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [lfnovo/open_notebook 镜像页](https://xuanyuan.cloud/r/lfnovo/open_notebook?xy_from=open-notebook-docker-deploy) | [https://xuanyuan.cloud/r/lfnovo/open_notebook](https://xuanyuan.cloud/r/lfnovo/open_notebook?xy_from=open-notebook-docker-deploy) |
| [lfnovo/open_notebook 标签列表](https://xuanyuan.cloud/r/lfnovo/open_notebook/tags?xy_from=open-notebook-docker-deploy) | [https://xuanyuan.cloud/r/lfnovo/open_notebook/tags](https://xuanyuan.cloud/r/lfnovo/open_notebook/tags?xy_from=open-notebook-docker-deploy) |
| [surrealdb/surrealdb 镜像页](https://xuanyuan.cloud/r/surrealdb/surrealdb?xy_from=open-notebook-docker-deploy) | [https://xuanyuan.cloud/r/surrealdb/surrealdb](https://xuanyuan.cloud/r/surrealdb/surrealdb?xy_from=open-notebook-docker-deploy) |
| [Docker Hub · lfnovo/open_notebook](https://hub.docker.com/r/lfnovo/open_notebook) | [https://hub.docker.com/r/lfnovo/open_notebook](https://hub.docker.com/r/lfnovo/open_notebook) |
| [GitHub · lfnovo/open-notebook](https://github.com/lfnovo/open-notebook) | [https://github.com/lfnovo/open-notebook](https://github.com/lfnovo/open-notebook) |
| [官方文档 · Docker Compose](https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md) | [https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md](https://github.com/lfnovo/open-notebook/blob/main/docs/1-INSTALLATION/docker-compose.md) |
| [Release v1.16.0](https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0) | [https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0](https://github.com/lfnovo/open-notebook/releases/tag/v1.16.0) |
| [项目官网](https://www.open-notebook.ai/) | [https://www.open-notebook.ai/](https://www.open-notebook.ai/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=open-notebook-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=open-notebook-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/open-notebook-docker-deploy?xy_from=open-notebook-docker-deploy)

*本文基于 [lfnovo/open_notebook:1.16.0](https://xuanyuan.cloud/r/lfnovo/open_notebook?xy_from=open-notebook-docker-deploy)，以 **1.16.0** 版本实测，配套 SurrealDB **v2.7.0**，测试平台 **Ubuntu 24.04** Linux。*


