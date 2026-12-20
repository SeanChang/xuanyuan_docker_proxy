# Docker 部署 Flowise：轻松搭建可视化 AI 智能体平台

![Docker 部署 Flowise：轻松搭建可视化 AI 智能体平台](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai.webp)

*分类: Docker部署教程 | 标签: Flowise,flowiseai/flowise,Docker,轩辕镜像,AI 智能体,可视化编排,私有化部署,部署教程 | 发布时间: 2026-12-14 14:53:05*

> Flowise 是一款面向开发者和业务团队的开源可视化构建工具，旨在把大语言模型应用和智能体流程组织成可编辑的节点图，并通过拖放节点完成对话、检索和工具调用。本文将介绍如何通过 Docker 快速部署 Flowise，搭建可自托管的可视化 AI 智能体平台，帮助你在浏览器里编排并保存自己的流程，适合个人服务器及内网试用等场景。

## Flowise 是什么

Flowise 是 FlowiseAI 发布的开源可视化构建工具，用来在浏览器里编排大语言模型应用和 AI 智能体。它把模型、提示词、检索、记忆和工具放进同一张节点图，按连线顺序执行，并把流程保存下来供再次编辑和调用。

与把调用步骤写进代码的做法相比，Flowise 把编排过程放在画布上完成。节点之间的输入和输出可以直接看到，改一个节点后就能在界面里试运行，再决定是否对外提供接口。

## Flowise 能做什么

- **可视化编排流程**：用「Chatflows」和「Agentflows」把对话、分支和工具调用连成可执行的图。
- **接入模型和凭据**：在「Credentials」保存模型服务的密钥，供流程中的节点读取。
- **准备检索资料**：用「Document Stores」整理文档，供需要检索的流程使用。
- **配置可复用工具**：在「Tools」维护流程可以调用的工具，并在「Assistants」管理助手。
- **复用现成模板**：从「Marketplaces」选用已有流程，再按自己的节点改写。

## 为什么要使用 Flowise

从零编写对话应用时，模型调用、资料检索和工具执行往往分散在多处代码里，调整一个步骤就要重新改实现，也不方便给其他人一起看流程。

Flowise 把这些步骤收成可编辑的节点图，流程、凭据和上传文件可以留在自己的服务器上。适合希望在浏览器里试用可视化编排，并把数据放在个人服务器或内网机器上的人。

项目仓库已于 2026 年 8 月 13 日归档。官方说明里，2026 年 7 月 29 日之后不再接受新的功能开发，2026 年 8 月 31 日之后官方团队停止维护。现有镜像仍可拉取，后续安全修复需要自行评估。面向公网提供服务前，先限制访问范围。

## 使用 Docker 部署 Flowise

用 Docker 可以把 Flowise 的运行环境放进容器，不必在宿主机单独安装 Node.js。部署前准备好 Docker，并确认这台机器能够访问你准备接入的模型服务。

接下来用 Docker Compose 写入运行参数和数据目录，启动服务，再在浏览器里创建管理员并打开流程列表。

## 环境要求

本文使用 **`flowiseai/flowise:3.1.4`** 版本实测。这是当前最新的版本标签，发布日期为 2026 年 7 月 29 日。启动后，界面顶部的版本号显示 **3.1.2**。

容器内服务默认听 **3000**。本文把宿主机 **13300** 映到容器 **3000**，避免占用宿主机 **3000**。从其他电脑访问时，把地址里的主机换成服务器 IP。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/flowise`）；macOS 换成 `~/docker/flowise` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** |
| 磁盘 | 镜像压缩体积约 **1.44 GB**（linux/amd64），另留出数据目录空间 |
| 端口 | **13300→3000**（管理界面） |
| 工作目录 | `/www/wwwroot/flowise` |
| 数据 | `./data` 挂到容器 `/home/node/.flowise` |
| 账号 | 没有预置密码。首次打开时在「Setup Account」创建管理员 |
| 工具 | 生成会话密钥需要本机 `openssl` |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=flowise-docker-deploy)。

## 标签怎么选

新安装使用 **`3.1.4`**。命令里写这个版本标签。

`3.1.4` 是版本号标签。同一时期还发布过 `latest`，它会随发布改指向，本文命令使用 `3.1.4`。`3.1.3`、`3.1.2` 是更早的版本。`dev-` 开头和 `test-` 开头的标签用于开发或镜像构建检查。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`3.1.4`** | 当前最新版本标签 | **是** |
| `latest` | 浮动标签，会随发布改指向 | 否 |
| `3.1.3` | 上一版本 | 否 |
| `3.1.2` | 更早版本 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/flowiseai/flowise/tags?xy_from=flowise-docker-deploy)。源码发布说明见 [flowise@3.1.4](https://github.com/FlowiseAI/Flowise/releases/tag/flowise%403.1.4)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=flowise-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/flowiseai/flowise:3.1.4
```

```text
3.1.4: Pulling from flowiseai/flowise
4feea04c1543: Pull complete
23bafd1d7ad3: Pull complete
b2cbbfe903b0: Pull complete
c014e3c5de05: Pull complete
994c0e0aca2f: Pull complete
9da716b2f8c3: Pull complete
fff4e2c1b189: Pull complete
6a0ac1617861: Pull complete
93534f5f7317: Download complete
Digest: sha256:3922767afb52a5777759fd8b28a3c9eee864daea96018a791f2429eae2a76571
Status: Downloaded newer image for docker.xuanyuan.run/flowiseai/flowise:3.1.4
docker.xuanyuan.run/flowiseai/flowise:3.1.4
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=flowise-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/flowise`**。macOS 用 **`~/docker/flowise`**，下文命令里的 `cd` 路径一并换成这个目录。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `data/` | `/home/node/.flowise` | SQLite 数据库、加密密钥、日志和上传文件 |

`13300:3000` 表示宿主机 **13300** 对应容器内 **3000**。容器以 `node` 用户运行，用户 ID 为 **1000**。

`APP_URL` 写成浏览器实际打开的地址。本机访问用 `http://127.0.0.1:13300`。从其他电脑访问时，启动前改成 `http://服务器IP:13300`。当前教程使用 HTTP，因此把 `SECURE_COOKIES` 设为 `false`。改用 HTTPS 对外提供访问时，把 `APP_URL` 改成对应的 HTTPS 地址，并把 `SECURE_COOKIES` 设为 `true`。

`flowiseai/flowise:3.1.4` 自带的 `connect-sqlite3` 版本是 `0.9.17`。直接用这个镜像启动时，进程会在会话存储初始化时退出，日志出现 `TypeError: this.db.exec is not a function`，容器随后反复重启，**13300** 无法访问。下面先基于已拉取的 `3.1.4` 生成本地镜像 `flowise-local:3.1.4-sqlite`，把 `connect-sqlite3` 换成 `0.9.16`，再启动。

### 1. 创建目录

数据目录需要能被容器内的用户 ID **1000** 写入。

```bash
sudo mkdir -p /www/wwwroot/flowise/data
sudo chown -R "$USER":"$USER" /www/wwwroot/flowise
sudo chown -R 1000:1000 /www/wwwroot/flowise/data
cd /www/wwwroot/flowise
```

macOS：

```bash
mkdir -p ~/docker/flowise/data
cd ~/docker/flowise
```

### 2. 写入运行参数

在工作目录生成 `.env`。会话密钥留空时，Flowise 会把随机值写到数据目录。这里预先生成，重启后仍使用同一组密钥。

```bash
cd /www/wwwroot/flowise
JWT_AUTH_TOKEN_SECRET="$(openssl rand -hex 32)"
JWT_REFRESH_TOKEN_SECRET="$(openssl rand -hex 32)"
EXPRESS_SESSION_SECRET="$(openssl rand -hex 32)"
TOKEN_HASH_SECRET="$(openssl rand -hex 32)"
cat > .env <<EOF
PORT=3000
APP_URL=http://127.0.0.1:13300
SECURE_COOKIES=false
DATABASE_TYPE=sqlite
DATABASE_PATH=/home/node/.flowise
SECRETKEY_PATH=/home/node/.flowise
LOG_PATH=/home/node/.flowise/logs
BLOB_STORAGE_PATH=/home/node/.flowise/storage
JWT_AUTH_TOKEN_SECRET=${JWT_AUTH_TOKEN_SECRET}
JWT_REFRESH_TOKEN_SECRET=${JWT_REFRESH_TOKEN_SECRET}
EXPRESS_SESSION_SECRET=${EXPRESS_SESSION_SECRET}
TOKEN_HASH_SECRET=${TOKEN_HASH_SECRET}
DISABLE_FLOWISE_TELEMETRY=true
TZ=Asia/Shanghai
EOF
chmod 600 .env
```

不要把 `.env` 提交到公开仓库。已经生成过密钥时，不要重新执行这一步。更换 `JWT_AUTH_TOKEN_SECRET`、`JWT_REFRESH_TOKEN_SECRET`、`EXPRESS_SESSION_SECRET` 或 `TOKEN_HASH_SECRET` 后，已登录的会话需要重新登录。

### 3. 写入 compose.yaml

```bash
cd /www/wwwroot/flowise
cat > compose.yaml <<'EOF'
services:
  flowise:
    image: flowise-local:3.1.4-sqlite
    container_name: flowise
    restart: unless-stopped
    ports:
      - "13300:3000"
    env_file:
      - .env
    volumes:
      - ./data:/home/node/.flowise
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/v1/ping"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
EOF
grep -E 'image:|13300:3000' compose.yaml
```

`grep` 应看到镜像名 `flowise-local:3.1.4-sqlite`，以及 `13300:3000`。这个本地镜像在后面两步生成。此时还不要启动容器。

| 配置 | 说明 |
|------|------|
| `image` | 使用本地镜像 `flowise-local:3.1.4-sqlite`，由 `3.1.4` 生成 |
| `PORT` | 容器内监听 **3000** |
| `APP_URL` | 浏览器打开的地址 |
| `SECURE_COOKIES` | HTTP 访问时为 `false` |
| `DATABASE_TYPE` | `sqlite` |
| `DATABASE_PATH` | 数据库目录，文件名为 `database.sqlite` |
| `SECRETKEY_PATH` | 凭据加密密钥所在目录，文件名为 `encryption.key` |
| `LOG_PATH` | 日志目录 |
| `BLOB_STORAGE_PATH` | 上传文件目录 |
| `./data` | 数据库、密钥、日志和上传文件都落在这个宿主机目录 |
| `13300:3000` | 管理界面入口 |

### 4. 下载 connect-sqlite3

在工作目录下载 `connect-sqlite3` `0.9.16`。下一步只把这个包复制进镜像，不重新安装镜像里的其他依赖。

```bash
cd /www/wwwroot/flowise
curl -fL --retry 3 -o connect-sqlite3-0.9.16.tgz https://registry.npmmirror.com/connect-sqlite3/-/connect-sqlite3-0.9.16.tgz
ls -l connect-sqlite3-0.9.16.tgz
```

下载成功时，文件大小为 `24815` 字节。

### 5. 生成本地镜像

写入构建文件，并生成 `flowise-local:3.1.4-sqlite`。构建使用本机已有的 `docker.xuanyuan.run/flowiseai/flowise:3.1.4`。

```bash
cd /www/wwwroot/flowise
cat > Dockerfile <<'EOF'
FROM docker.xuanyuan.run/flowiseai/flowise:3.1.4
USER root
COPY connect-sqlite3-0.9.16.tgz /tmp/connect-sqlite3-0.9.16.tgz
RUN tar -xzf /tmp/connect-sqlite3-0.9.16.tgz -C /tmp 
 && cp -a /tmp/package/. /usr/local/lib/node_modules/flowise/node_modules/connect-sqlite3/ 
 && chown -R node:node /usr/local/lib/node_modules/flowise/node_modules/connect-sqlite3 
 && rm -rf /tmp/package /tmp/connect-sqlite3-0.9.16.tgz
USER node
EOF
docker build -t flowise-local:3.1.4-sqlite .
```

构建结束后，确认本地镜像里的版本已经是 `0.9.16`：

```bash
docker run --rm --entrypoint cat flowise-local:3.1.4-sqlite /usr/local/lib/node_modules/flowise/node_modules/connect-sqlite3/package.json | grep '"version"'
```

输出应为 `"version": "0.9.16"`。

替换这个包时使用上面的解压和复制命令。`npm install connect-sqlite3@0.9.16` 会重新整理依赖并编译 `better-sqlite3`，编译需要下载 Node 头文件，下载失败时构建会中断。

### 6. 启动

```bash
cd /www/wwwroot/flowise
docker compose up -d
docker compose ps
docker compose logs --tail 80 flowise
```

刚启动时，健康检查显示 `health: starting`。日志出现监听行，并且下一步的 `curl` 返回 `pong` 后，再打开浏览器。

启动日志里如果出现 `@langchain/core` 的 `./utils/uuid`，或缺少 `@smithy/eventstream-codec`，服务仍会继续初始化。就绪时日志包含：

```text
Flowise Server is listening at :3000
```

容器应保持运行，状态为 `Up`。容器反复重启时，先看日志里是否还有 `this.db.exec is not a function`。

### 7. 检查管理端口

```bash
curl -fsS http://127.0.0.1:13300/api/v1/ping
```

服务就绪时，这个地址返回正文 `pong`。

## 浏览器首次使用

用浏览器打开 `http://127.0.0.1:13300/`。从另一台电脑访问时，把地址换成 `http://服务器IP:13300/`。如果启动后才改 `.env` 里的 `APP_URL`，再执行 `docker compose up -d --force-recreate`，让容器重新读取运行参数。页面顶部会出现「We're sunsetting Flowise.」和「Learn more」。不要把 **13300** 在未加访问控制的情况下直接暴露到公网。

### 1. 创建管理员

首次打开时，页面标题是「Setup Account」。说明文字为：Account setup does not make any external connections, your data stays securely on your locally hosted server.

填写下面各项后，点「Sign Up」。

| 字段 | 填写内容 |
|------|----------|
| Administrator Name | 界面上显示的名称 |
| Administrator Email | 之后登录用的邮箱 |
| Password | 至少 8 位，并同时包含小写字母、大写字母、数字和特殊字符 |
| Confirm Password | 与 Password 相同 |

![Flowise 创建管理员：填写名称、邮箱和密码后点 Sign Up](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-1.webp)

注册成功后，页面会用这组邮箱和密码登录，并进入管理界面。

### 2. 再次登录

之后打开同一地址时，页面标题是「Sign In」。在「Email」填管理员邮箱，在「Password」填密码，点「Login」。

「Forgot password?」需要已经配置发信。还没配置 SMTP 时，使用创建管理员时的密码登录。

### 3. 查看流程列表

登录后，侧栏可以看到「Chatflows」「Agentflows」「Executions」「Assistants」「Marketplaces」「Tools」「Credentials」「Variables」「API Keys」和「Document Stores」。顶部版本号显示 **3.1.2**。

「Chatflows」列表为空时，页面显示「No Chatflows Yet」。点「Add New」打开画布，再添加节点并连线。模型密钥先放到「Credentials」，再在对应节点里选用。

![Flowise 流程列表：打开 Chatflows，空列表时点 Add New 新建流程](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-2.webp)

## 主界面与核心功能

「Chatflows」用来编排对话流程。「Agentflows」用来编排智能体流程。列表为空时显示「No Agents Yet」，点「Add New」新建智能体流程。

![Flowise 智能体流程：打开 Agentflows，空列表时点 Add New](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-3.webp)

「Executions」打开后，页面标题是「Agent Executions」，用来查看已经执行过的记录。可以按「State」「Start Date」「End Date」「Agentflow」和「Session ID」筛选，再点「Apply」。点「Reset」清空筛选条件。还没有执行记录时，页面显示「No Executions Yet」。

![Flowise 执行记录：打开 Executions，按状态和日期筛选后点 Apply](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-4.webp)

「Assistants」管理助手。新建时选择「Custom Assistant」，用自己的模型、工具和文件回复问题。「OpenAI Assistant」标有「Deprecating」，页面建议改用「Custom Assistant」。

![Flowise 助手：打开 Assistants，选择 Custom Assistant 创建助手](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-5.webp)

「Marketplaces」打开后，页面标题是「Marketplace」，用来选用流程模板。在「Community Templates」里按名称、说明或节点搜索，也可以用「Tag」「Type」和「Framework」筛选，再打开模板改写节点。「My Templates」查看自己保存的模板。

![Flowise 模板市场：打开 Marketplaces，从 Community Templates 选用模板](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-6.webp)

「Tools」保存流程可调用的工具。还没有自定义工具时，页面显示「No Tools Created Yet」。点「Create」添加工具，或点「Load」导入已有工具。旁边的「Custom MCP Servers」用来接入 MCP 服务。

![Flowise 工具：打开 Tools，点 Create 新建工具或点 Load 导入工具](https://img.xuanyuan.cloud/docker/blog/flowiseai/flowiseai-7.webp)

「Credentials」保存模型和其他服务的密钥。「Variables」保存流程可读取的变量。「API Keys」用于从外部调用已发布的流程。「Document Stores」整理需要检索的文档。

右上角齿轮打开「Account Settings」，用于查看和修改当前账号。

## 备选：docker run

没有 Compose 时可用下面的命令。先准备数据目录，生成与 Compose 相同的 `.env`，并按「生成本地镜像」得到 `flowise-local:3.1.4-sqlite`。

Compose 已在运行时，先到工作目录执行 `docker compose down`，再运行这些命令，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/flowise/data
sudo chown -R 1000:1000 /www/wwwroot/flowise/data
cd /www/wwwroot/flowise

docker run -d 
  --name flowise 
  --restart unless-stopped 
  -p 13300:3000 
  --env-file .env 
  -v /www/wwwroot/flowise/data:/home/node/.flowise 
  flowise-local:3.1.4-sqlite
```

macOS 把数据目录换成 `~/docker/flowise/data`，并在该工作目录执行，`--env-file` 指向同一目录下的 `.env`。

查看状态：

```bash
docker ps --filter name=flowise
docker logs --tail 80 flowise
curl -fsS http://127.0.0.1:13300/api/v1/ping
```

## 常见问题

**Q1：为什么网页端口是 13300？**

容器内服务默认听 **3000**。宿主机 **3000** 容易和本机前端开发服务冲突，所以本文把宿主机 **13300** 映到容器 **3000**。浏览器访问 `http://127.0.0.1:13300/`。

**Q2：13300 已被占用怎么办？**

只改端口映射的左侧，例如 `"13301:3000"`，容器内仍然是 **3000**。同时把 `.env` 里的 `APP_URL` 改成新的访问地址。然后执行：

```bash
cd /www/wwwroot/flowise
docker compose up -d --force-recreate
```

浏览器改用新的宿主机端口，例如 `http://127.0.0.1:13301/`。

**Q3：启动后容器反复重启，13300 无法访问？**

先查看状态和日志：

```bash
cd /www/wwwroot/flowise
docker compose ps -a
docker inspect flowise --format 'status={{.State.Status}} restarts={{.RestartCount}} health={{if .State.Health}}{{.State.Health.Status}}{{end}}'
docker compose logs --tail 120 flowise
```

日志出现 `TypeError: this.db.exec is not a function` 时，当前容器仍在使用 `connect-sqlite3` `0.9.17`。按「生成本地镜像」生成 `flowise-local:3.1.4-sqlite`，确认 `compose.yaml` 里的 `image` 是这个本地镜像，再执行：

```bash
cd /www/wwwroot/flowise
docker compose up -d --force-recreate
curl -fsS http://127.0.0.1:13300/api/v1/ping
```

服务就绪时返回 `pong`。启动初期访问 **13300** 时，连接可能被重置，这时以日志是否出现 `Flowise Server is listening at :3000` 为准。

**Q4：启动后数据目录没有写入权限？**

容器以用户 ID **1000** 运行。`./data` 不能被这个用户写入时，数据库和加密密钥无法保存。在 Linux 上执行：

```bash
sudo chown -R 1000:1000 /www/wwwroot/flowise/data
cd /www/wwwroot/flowise
docker compose up -d
```

然后查看 `docker compose logs --tail 80 flowise`。

**Q5：登录后又回到「Sign In」？**

先确认浏览器地址和 `.env` 里的 `APP_URL` 一致，包括协议、主机和端口。

当前用 HTTP 访问时，`SECURE_COOKIES` 应为 `false`。浏览器不会在 HTTP 页面保存带 Secure 标记的登录 Cookie。通过 HTTPS 访问时，把 `APP_URL` 改成 HTTPS 地址，并把 `SECURE_COOKIES` 设为 `true`。

改完 `.env` 后执行 `docker compose up -d --force-recreate`，再重新登录。

**Q6：重建容器后，已保存的凭据无法使用？**

凭据用数据目录里的 `encryption.key` 加密。这个文件在 `./data/encryption.key`。删除或更换它之后，原先保存的凭据无法按原来的密钥解开。备份和恢复时，把整个 `data/` 一起保留。

**Q7：如何备份？**

先停止服务，再复制数据目录和 `.env`：

```bash
cd /www/wwwroot/flowise
docker compose stop
sudo tar -czf flowise-backup.tgz data .env
docker compose start
```

`flowise-backup.tgz` 里含有密钥，只保存在自己的机器上。

**Q8：如何升级？**

当前最新版本标签是 `3.1.4`。以后如果出现更新的版本标签，先备份 `data/` 和 `.env`，再拉取新标签。新镜像如果仍会因 `this.db.exec is not a function` 退出，就按「生成本地镜像」的方法，把构建文件里的基础镜像改成新标签，重新生成 `flowise-local:3.1.4-sqlite`，并把 `compose.yaml` 的 `image` 保持为这个本地镜像。然后执行：

```bash
cd /www/wwwroot/flowise
docker compose up -d
```

数据留在 `data/`。升级时保留这个目录。

**Q9：如何停止？**

还要保留流程和凭据时，保留 `data/` 和 `.env`：

```bash
cd /www/wwwroot/flowise
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/flowise
```

**Q10：可以改用 PostgreSQL 或 MySQL 吗？**

可以。把 `DATABASE_TYPE` 改成 `postgres` 或 `mysql`，并补上 `DATABASE_HOST`、`DATABASE_PORT`、`DATABASE_NAME`、`DATABASE_USER` 和 `DATABASE_PASSWORD`。本文使用 SQLite，数据库文件是 `data/database.sqlite`。

**Q11：旧版本用过 `FLOWISE_USERNAME` 和 `FLOWISE_PASSWORD` 怎么办？**

从 3.0.1 起，登录改为邮箱和密码。以前用用户名密码保护的实例，需要先用原来的 `FLOWISE_USERNAME` 和 `FLOWISE_PASSWORD` 完成校验，再创建新的管理员账号。新安装按「创建管理员」操作即可。

## 命令速查

下面的命令假定工作目录里已经有 `.env`、`compose.yaml`，以及「生成本地镜像」写出的 `Dockerfile`。

```bash
docker pull docker.xuanyuan.run/flowiseai/flowise:3.1.4

cd /www/wwwroot/flowise
curl -fL --retry 3 -o connect-sqlite3-0.9.16.tgz https://registry.npmmirror.com/connect-sqlite3/-/connect-sqlite3-0.9.16.tgz
docker build -t flowise-local:3.1.4-sqlite .
docker compose up -d
docker compose ps
docker compose logs --tail 80 flowise
curl -fsS http://127.0.0.1:13300/api/v1/ping
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `http://127.0.0.1:13300/`。首次访问在「Setup Account」创建管理员。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [flowiseai/flowise 镜像页](https://xuanyuan.cloud/r/flowiseai/flowise?xy_from=flowise-docker-deploy) | [https://xuanyuan.cloud/r/flowiseai/flowise](https://xuanyuan.cloud/r/flowiseai/flowise?xy_from=flowise-docker-deploy) |
| [flowiseai/flowise 中文页](https://xuanyuan.cloud/zh/r/flowiseai/flowise?xy_from=flowise-docker-deploy) | [https://xuanyuan.cloud/zh/r/flowiseai/flowise](https://xuanyuan.cloud/zh/r/flowiseai/flowise?xy_from=flowise-docker-deploy) |
| [flowiseai/flowise 标签列表](https://xuanyuan.cloud/r/flowiseai/flowise/tags?xy_from=flowise-docker-deploy) | [https://xuanyuan.cloud/r/flowiseai/flowise/tags](https://xuanyuan.cloud/r/flowiseai/flowise/tags?xy_from=flowise-docker-deploy) |
| [Docker Hub · flowiseai/flowise](https://hub.docker.com/r/flowiseai/flowise) | [https://hub.docker.com/r/flowiseai/flowise](https://hub.docker.com/r/flowiseai/flowise) |
| [Docker Hub · flowiseai/flowise 标签](https://hub.docker.com/r/flowiseai/flowise/tags) | [https://hub.docker.com/r/flowiseai/flowise/tags](https://hub.docker.com/r/flowiseai/flowise/tags) |
| [GitHub · FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) | [https://github.com/FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) |
| [Release flowise@3.1.4](https://github.com/FlowiseAI/Flowise/releases/tag/flowise%403.1.4) | [https://github.com/FlowiseAI/Flowise/releases/tag/flowise%403.1.4](https://github.com/FlowiseAI/Flowise/releases/tag/flowise%403.1.4) |
| [The Future of Flowise](https://github.com/FlowiseAI/Flowise/discussions/6727) | [https://github.com/FlowiseAI/Flowise/discussions/6727](https://github.com/FlowiseAI/Flowise/discussions/6727) |
| [Flowise Docker 说明](https://github.com/FlowiseAI/Flowise/blob/flowise%403.1.4/docker/README.md) | [https://github.com/FlowiseAI/Flowise/blob/flowise%403.1.4/docker/README.md](https://github.com/FlowiseAI/Flowise/blob/flowise%403.1.4/docker/README.md) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=flowise-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=flowise-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/flowise-docker-deploy?xy_from=flowise-docker-deploy)

*本文基于 [flowiseai/flowise:3.1.4](https://xuanyuan.cloud/r/flowiseai/flowise?xy_from=flowise-docker-deploy)，以 **3.1.4** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


