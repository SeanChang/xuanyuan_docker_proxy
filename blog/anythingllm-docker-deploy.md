# Docker 部署 AnythingLLM：轻松搭建私有化 AI 知识库与智能体平台

![Docker 部署 AnythingLLM：轻松搭建私有化 AI 知识库与智能体平台](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm.webp)

*分类: Docker部署教程 | 标签: AnythingLLM,mintplexlabs/anythingllm,Docker,轩辕镜像,AI 知识库,RAG,私有化部署,部署教程 | 发布时间: 2026-12-21 14:24:30*

> AnythingLLM 是 Mintplex Labs 开源的全栈 AI 应用，面向需要私有化知识问答的个人与团队，旨在把文档、对话和 AI 智能体集中到按工作区组织的环境中，并允许接入自有模型与向量数据库，让知识检索和问答留在自己的服务器上。本文将介绍如何通过 Docker Compose 部署 AnythingLLM，搭建能用自有文档回答问题的私有化 AI 问答与智能体平台，帮助个人和小团队更高效地管理和查询文档资料，适合个人知识管理、团队内部知识库及内部问答助手等场景。

## AnythingLLM 是什么

AnythingLLM 是 Mintplex Labs 开源（MIT 协议）的全栈 AI 应用，官方把它定位为可以私有化运行的「ChatGPT 替代品」。它把文档处理、向量检索、模型调用、对话界面和 AI 智能体整合在同一个应用里，按「工作区」组织资料和对话，让个人或团队在自己的服务器上完成知识问答与内容生成。

与只提供聊天窗口的客户端，或需要自行拼装向量数据库、嵌入模型、前端和权限系统的 RAG 方案相比，AnythingLLM 把这些环节做成了一个整体：默认使用 LanceDB 保存向量，也可以换成 Chroma、Qdrant、PGVector 等外部向量数据库；模型既可以接 OpenAI、Azure OpenAI、Anthropic、Gemini 的云端接口，也可以指向 Ollama、LM Studio、LocalAI 等本地或兼容 OpenAI 协议的服务。文档、向量和对话记录都保存在实例自己的存储目录里。

## AnythingLLM 能做什么

- **按工作区组织知识**：每个工作区有自己的文档、对话历史、系统提示词和模型设置，不同项目或部门的内容互不混淆。
- **把文档变成可检索的上下文**：上传 PDF、TXT、DOCX、CSV、电子表格和音频等文件，或抓取网页链接与数据源；嵌入后提问，回答会附带引用的文档片段。
- **接入多种模型服务**：在设置里切换云端模型 API、本地 Ollama、LM Studio、LocalAI 或任何兼容 OpenAI 协议的网关。
- **调用工具和 AI 智能体**：内置网页浏览、代码执行和 MCP 工具，让模型在回答前先检索、抓取或运行工具。
- **团队协作与嵌入网站**：支持多用户、自定义角色和限定权限范围的 API Key，还能生成嵌入式对话组件，把工作区问答挂到自己的网站上。

## 为什么要使用 AnythingLLM

把文档交给公有云 AI 服务处理时，资料会离开自己的机器；想自建检索问答，又往往要分别部署向量数据库、嵌入模型、前端界面和权限系统，组件之间的配置和升级都很费精力。

AnythingLLM 把这些环节收进一个应用，文档、向量数据库、账号和配置都保存在一个数据目录里，备份和迁移时打包这个目录即可。它适合希望把知识库和对话记录留在内网或自己的服务器上的个人、小团队，也适合需要给内部系统或客户网站增加问答入口的开发者。

## 使用 Docker 部署 AnythingLLM

Docker 可以把 AnythingLLM 运行所需的 Node.js、文档解析组件和浏览器依赖打进镜像，省去在宿主机逐项安装。部署前准备好 Docker，并确定实例要连接哪种模型服务：云端 API 需要准备密钥，本地 Ollama 或 LM Studio 需要确认服务地址可以从容器访问。

接下来用 Docker Compose 配置运行参数和数据目录，启动容器并确认接口就绪，再在浏览器里完成首次引导并上传文档。

## 环境要求

本文使用 **`mintplexlabs/anythingllm:1.21.0`** 版本实测。`1.21.0` 是当前最新的版本标签，发布于 2026 年 12 月 11 日，新增自定义角色与权限、限定权限范围的 API Key，以及支持会话线程的新版嵌入式对话组件。该镜像同时提供 **linux/amd64** 与 **linux/arm64** 构建。

容器内服务监听 **3001**。本文把宿主机 **3001** 映到容器 **3001**，不占用容易与前端开发冲突的宿主机 **3000**。下文地址里的 `127.0.0.1` 换成服务器 IP 即可从其他电脑访问，同时要在云服务器安全组或系统防火墙放行 TCP **3001**。

| 项目     | 建议                                                                      |
| ------ | ----------------------------------------------------------------------- |
| 系统     | Linux（正文目录按 `/www/wwwroot/anythingllm`）；macOS 换成 `~/docker/anythingllm` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                    |
| 架构     | **linux/amd64**、**linux/arm64**                                         |
| CPU    | 建议 2 核；x86 处理器必须支持 **AVX2**（arm64 构建不受此限制）                              |
| 内存     | 建议 **2 GB** 起；启用内置 LLM 时按所选模型另行预留                                       |
| 磁盘     | 官方建议至少 **5 GB** 存储空间；镜像体积约 **1.16 GB**                                  |
| 数据库    | 默认使用内置 SQLite 与 LanceDB，无需另起数据库容器                                       |
| 端口     | **3001→3001**（管理界面）                                                     |
| 工作目录   | `/www/wwwroot/anythingllm`                                              |
| 数据     | `./data` 挂到容器 `/app/server/storage`；`./data/.env` 挂到 `/app/server/.env` |
| 账号     | 没有预置账号。首次打开时在引导页选择模型、用户模式和访问密码                                          |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=anythingllm-docker-deploy)。

## 标签怎么选

新安装使用 **`1.21.0`**，下文命令统一写这个版本标签，不写 `latest`。

`1.21.0` 是版本发布标签。`latest` 和 `master` 跟随 `master` 分支的提交构建，会随提交改指向；`1.21` 是 1.21 版本线的滚动标签，出现补丁版本后会跟着走。`pg-1.21.0` 与 `pg` 面向 PostgreSQL 部署，需要先准备好带 PGVector 扩展的 PostgreSQL 数据库。

| 标签                               | 说明                                             | 是否写入本文命令 |
| -------------------------------- | ---------------------------------------------- | -------- |
| **`1.21.0`**                     | 当前最新版本标签（2026-12-11 发布），amd64 与 arm64          | **是**    |
| `latest`                         | 跟随 master 提交构建，更新频繁，指向会变化                      | 否        |
| `master`                         | master 分支构建，与 `latest` 同类                      | 否        |
| `1.21`                           | 1.21 版本线滚动标签                                   | 否        |
| `1.20.0`、`1.19.0`                | 更早的版本标签                                        | 否        |
| `pg-1.21.0`、`pg`                 | PostgreSQL 版本，需要 PGVector 扩展并配置 `DATABASE_URL` | 否        |
| `render-1.21.0`、`railway-1.21.0` | 仅供 Render、Railway 平台使用，只有 amd64                | 否        |

标签见 [标签列表](https://xuanyuan.cloud/r/mintplexlabs/anythingllm/tags?xy_from=anythingllm-docker-deploy)。各标签用途见 [AnythingLLM 官方文档 · Available Images](https://docs.anythingllm.com/installation-docker/available-images)，版本发布说明见 [v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=anythingllm-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0
```

```text
1.21.0: Pulling from mintplexlabs/anythingllm
83dec181106d: Pull complete
a681876ef21b: Pull complete
4f4fb700ef54: Pull complete
b08c49fd2917: Pull complete
3af760f7c99a: Pull complete
081ad955f70c: Pull complete
7b8acfb5208e: Pull complete
34511f239521: Pull complete
995c5e858db6: Pull complete
20043066d3d5: Pull complete
d3238c903acb: Pull complete
8913fe2b21fd: Pull complete
fd4b1a355442: Pull complete
44136fa355b3: Download complete
accb43d76a40: Download complete
cd55d4a01ac8: Download complete
Digest: sha256:7e2815041a52827b60144367091d8d1277548e8ecfb5accd88b1b81f70f26f86
Status: Downloaded newer image for docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0
docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0
```

拉取完成后，`docker images` 中会出现 `docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0`。后续 Compose 和备选的 `docker run` 都使用这个镜像坐标。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/anythingllm`**。macOS 用 **`~/docker/anythingllm`**，下文命令里的 `cd` 路径一并换成这个目录。

| 宿主机路径         | 容器内路径                 | 用途                                |
| ------------- | --------------------- | --------------------------------- |
| `./data/`     | `/app/server/storage` | SQLite 数据库、向量数据库、上传文档、模型与配置       |
| `./data/.env` | `/app/server/.env`    | 实例配置与密钥，界面上保存的模型、嵌入器和向量数据库设置也写在这里 |

`3001:3001` 表示宿主机 **3001** 对应容器内 **3001**。容器以用户 ID **1000**、组 ID **1000** 运行，所以数据目录需要让这个用户可写。

`./data/.env` 以单个文件挂载，启动前必须先创建成普通文件。如果它不存在，Docker 会把挂载点建成目录，导致实例无法读取配置。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/anythingllm/data
sudo touch /www/wwwroot/anythingllm/data/.env
sudo chown -R 1000:1000 /www/wwwroot/anythingllm/data
cd /www/wwwroot/anythingllm
```

macOS：

```bash
mkdir -p ~/docker/anythingllm/data
touch ~/docker/anythingllm/data/.env
cd ~/docker/anythingllm
```

### 2. 写入 compose.yaml

```bash
cd /www/wwwroot/anythingllm
cat > compose.yaml <<'EOF'
services:
  anythingllm:
    image: docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0
    container_name: anythingllm
    restart: unless-stopped
    ports:
      - "3001:3001"
    cap_add:
      - SYS_ADMIN
    environment:
      - STORAGE_DIR=/app/server/storage
      - TZ=Asia/Shanghai
    volumes:
      - ./data:/app/server/storage
      - ./data/.env:/app/server/.env
EOF
grep -E 'image:|3001:3001' compose.yaml
```

`grep` 应看到镜像坐标 `docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0` 和端口 `3001:3001`：

```text
    image: docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0
      - "3001:3001"
```

| 配置            | 说明                                            |
| ------------- | --------------------------------------------- |
| `image`       | 本文实测版本 `1.21.0`，使用轩辕镜像加速坐标                    |
| `ports`       | 宿主机 **3001** 对应容器 **3001**，浏览器通过宿主机端口访问       |
| `cap_add`     | 赋予 `SYS_ADMIN`，让内置 Chromium 启用沙箱，网页抓取和页面加载会用到 |
| `STORAGE_DIR` | 指定容器内持久化存储目录，不设置会在日志里提示数据丢失风险                 |
| `TZ`          | 设置容器时区，用于日志与计划任务的时间显示                         |
| `./data`      | 数据库、向量数据库、文档、模型都落在这个目录                        |
| `./data/.env` | 把实例配置保存到宿主机，重建容器不会丢失模型密钥等设置                   |

### 3. 启动并检查

```bash
cd /www/wwwroot/anythingllm
docker compose up -d
docker compose ps
docker compose logs --tail 80 anythingllm
```

`docker compose up -d` 会创建网络并启动容器：

```text
[+] up 2/2
 ✔ Network anythingllm_default Created
 ✔ Container anythingllm Started
```

刚启动时 `docker compose ps` 的 STATUS 是 `Up 5 seconds (health: starting)`，`PORTS` 显示 `0.0.0.0:3001->3001/tcp, [::]:3001->3001/tcp`。镜像自带健康检查并设置了 1 分钟启动宽限期，服务完全就绪前会保持 `health: starting`，属于正常启动过程；就绪后状态变为 `healthy`。

日志先出现文档收集器：

```text
[collector] info: Document processor app listening on port 8888
```

随后出现后端监听行：

```text
[backend] info: Primary server in HTTP mode listening on port 3001
```

监听行出现前，请求 3001 可能得到 `curl: (56) Recv failure: Connection reset by peer`，稍等片刻重试即可。日志里的 `OPENAI_API_KEY ... missing or empty` 和 `Error syncing remote pricing data ... timeout` 不影响服务启动，原因见常见问题。

```bash
curl -fsS http://127.0.0.1:3001/api/ping
```

返回 `{"online":true}` 表示服务已就绪，可以打开浏览器完成首次初始化。容器应保持运行；容器反复重启时，先看 `docker compose logs` 的最新输出。

## 浏览器首次初始化

用浏览器打开 `http://127.0.0.1:3001/`。从其他电脑访问时，把地址换成 `http://服务器IP:3001/`。镜像没有预置账号，首次访问直接进入引导页，由第一个完成引导的人决定模型服务、用户模式和访问密码；如果实例要给其他电脑长期使用，建议设置实例密码，或直接选择「我的团队」启用多用户模式。初始化完成前，不要把 **3001** 直接暴露到公网。

### 1. 欢迎页

首次打开显示「欢迎」页，点「开始」进入模型设置。

![AnythingLLM 首次初始化：在欢迎页点「开始」进入模型设置](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-1.webp)


### 2. 选择模型服务

在「LLM 偏好」选择实例用来回答问题的模型服务。页面顶部有搜索框，列表里可以看到 OpenAI、Azure OpenAI、Anthropic、Gemini、NVIDIA NIM、Ollama 等选项。不同提供商需要填写的内容不同，云端服务通常填 API Key，本地服务填服务地址；选中某一项后，下方会显示对应的输入框。

![AnythingLLM LLM 偏好：在搜索框筛选或从列表中选择要接入的模型提供商](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-2.webp)

选好提供商后，按页面提示填写凭据，并在「Chat Model Selection」里选择模型。例如在搜索框输入 `deep` 可以筛出 DeepSeek，填入 API Key 后，「Chat Model Selection」选择 `deepseek-flash`。选好后点右侧的箭头按钮进入下一步；这一步选中的服务之后可以在「设置 → 人工智能提供商 → 大语言模型（LLM）」里更换。

![AnythingLLM LLM 偏好：搜索并选择 DeepSeek，填入 API Key 后选择 deepseek-flash 模型](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-3.webp)

### 3. 设置用户

在「用户设置」选择使用人数。选「只有我」时，下方会出现「你想要设置密码吗？」，「是」「否」按需要选择：

| 选项       | 需要填写             | 说明                                        |
| -------- | ---------------- | ----------------------------------------- |
| **只有我**  | 可选实例密码           | 不设密码时打开地址就能使用；设置密码后需用密码进入，密码至少 8 位，没有找回入口 |
| **我的团队** | 管理员账户用户名、管理员账户密码 | 启用多用户模式，初始化后只有你是管理员，可在设置里创建其他用户           |

![AnythingLLM 用户设置：选择「只有我」或「我的团队」，单用户模式再决定是否设置密码](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-4.webp)

管理员用户名要求 2–64 个字符，以小写字母开头，只能包含小写字母、数字、下划线、连字符和句点。管理员密码至少 8 位，设置后请妥善保存。

### 4. 数据处理与隐私

在「数据处理与隐私」确认是否发送使用数据。页面会列出当前选择的 LLM 提供商、嵌入器和向量数据库（下图为 DeepSeek、AnythingLLM Embedder、LanceDB），下方的「启用匿名遥测」默认开启；页面说明它只记录使用了哪些功能和提供商等匿名事件，不会发送聊天内容、文档、API Key 或 IP 地址。这些选项之后可以在设置里重新调整，按自己的偏好选择后点右侧箭头继续。

![AnythingLLM 数据处理与隐私：确认模型、嵌入器和向量数据库，按需关闭匿名遥测](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-5.webp)

### 5. 跳过调查进入主页

最后一步是可选的使用调查「欢迎使用 AnythingLLM」，填写邮箱、用途等即可继续，不想填写时点底部的「跳过调查」。

![AnythingLLM 使用调查：填写邮箱和用途，或点「跳过调查」继续](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-6.webp)

点「跳过调查」或提交调查后进入主页，空实例会自动创建一个名为「我的工作区」的工作区。主页中央显示一句问候语和消息输入框，输入框下方有「创建代理」「编辑工作区」「上传文件」三个快捷按钮；左侧栏列出「我的工作区」和对话线程。

![AnythingLLM 主页：用「上传文件」等快捷按钮开始，左侧列出工作区和对话线程](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-7.webp)

### 6. 再次访问

如果单用户实例设置了实例密码，再次打开同一地址时要先输入密码；选择「我的团队」的实例要用管理员用户名和密码登录；没有设置密码的单用户实例会直接进入主页。

## 主界面与核心功能

完成引导后，日常使用围绕工作区展开：先在工作区里放文档，再在对话区提问。多用户、嵌入式对话和模型配置等入口在设置页面里。

### 1. 创建工作区

工作区是文档、对话和设置的归属单位。引导完成后实例里已经有一个「我的工作区」。需要给不同项目或部门分开放资料时，点左侧栏顶部搜索框右侧的「+」按钮，悬停提示为「新工作区」；在弹出的「新工作区」弹窗里填写名称，点「Save」保存。名称输入框的提示文字为「我的工作区」，可以改成「产品文档」等容易辨认的名称。创建完成后会进入新工作区，之后在左侧栏点击对应名称即可切换。

### 2. 上传文档并嵌入

在主页快捷按钮里点「上传文件」，或者把鼠标移到左侧「我的工作区」上点上传图标，都能打开上传弹窗。弹窗里会提示「点击上传或拖放文件」，选择文件或把文件拖进去。可上传文本、PDF、DOCX、CSV、电子表格、音频等文件；同一个弹窗里也可以提交网页地址，点「获取网站」抓取页面内容。

文件上传后先进入待处理列表，确认要嵌入的文件后点「保存并嵌入」，实例会切分文本并写入向量数据库；只有嵌入完成的文件才会参与问答。

工作区里的「文档」入口管理当前工作区引用的资料，旁边的「数据连接器」可以接入 GitHub、Confluence 等外部数据源，抓取的内容可以在文档选择器里嵌入工作区。已经嵌入的文件支持置顶、移动到文件夹和从工作区移除。

### 3. 对话与查询模式

工作区里的输入框用于提问。发送后，回答显示在对话区，下方标注模型名称和用时；回答可以展开引用的文档片段，核对内容出处。

![AnythingLLM 对话：在工作区提问后查看回答、模型名称和用时](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-8.webp)

点左侧栏工作区名称右侧的齿轮打开工作区设置，在「聊天设置 → 聊天模式」里可以看到三种模式：

| 模式     | 回答依据                                         |
| ------ | -------------------------------------------- |
| **聊天** | 使用模型自身的通用知识，同时参考已嵌入的文档                       |
| **查询** | 只根据已嵌入的文档回答，找不到相关内容时使用设定的拒绝回复                |
| **代理** | 面向智能体和工具调用；模型支持原生工具调用时自动使用，否则用 `@agent` 指令触发 |

日常查内部资料用「查询」，需要模型结合常识补充说明时用「聊天」。切到「代理」后，模型可以调用「设置 → 代理技能」里开启的能力，包括检索增强生成和长期记忆、查看和总结文档、抓取网站、实时网络搜索和浏览、文件系统访问、文档创建、生成图表、生成图像、SQL 连接器、创建计划任务，以及 Gmail、Google 日历等应用集成。不用的能力保持关闭，减少误操作。

![AnythingLLM 代理技能：在设置里按需开关检索、文档总结、网页抓取、SQL 连接器与应用集成](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-10.webp)

### 4. 嵌入式对话

在「设置 → 嵌入式对话」里点「创建嵌入式对话」，可以为指定工作区生成可挂到网站的对话组件，并查看、导出访客与它的聊天记录。`1.21.0` 的新版组件支持会话线程，方便访客在同一个窗口里连续追问。

### 5. 多用户与权限

在「设置 → 用户与安全 → 多用户模式」点「启用多用户模式」，按提示创建管理员账户后，就可以为团队成员创建账号，并指定谁能访问哪些工作区。`1.21.0` 在设置里增加了「角色」管理，可以新建角色并按角色分配权限；「开发者API」用于创建限定权限范围和工作区的 API Key，供外部系统调用。

### 6. 设置界面与模型配置

从左侧栏底部的设置入口进入设置后，左侧菜单包含「人工智能提供商」「管理员」「代理技能」「社区中心」「外观」「频道」「工具」「用户与安全」等入口，底部显示当前版本。在「外观 → 界面偏好」里可以调整主题、调色板和显示语言。

![AnythingLLM 界面偏好：在设置的外观菜单里调整主题、调色板和显示语言](https://img.xuanyuan.cloud/docker/blog/anythingllm/anythingllm-9.webp)

「人工智能提供商」下管理对话模型、嵌入器和向量数据库。「大语言模型（LLM）」用来选择对话模型，可以设置系统默认模型，也可以为单个工作区覆盖；「嵌入器（Embedder）」决定把文本转成向量的方式，默认使用内置的 AnythingLLM Embedder；「向量数据库」默认是 LanceDB，也可以改为 Chroma、Qdrant、Pinecone、Milvus、PGVector 等外部向量数据库。更改这些选项前，先确认对应服务已经部署并可从容器访问。

## 备选：docker run

没有 Compose 时可用下面的命令。Compose 已在运行时，先在工作目录执行 `docker compose down`，再运行这些命令，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/anythingllm/data
sudo touch /www/wwwroot/anythingllm/data/.env
sudo chown -R 1000:1000 /www/wwwroot/anythingllm/data

docker run -d 
  --name anythingllm 
  --restart unless-stopped 
  -p 3001:3001 
  --cap-add SYS_ADMIN 
  -e STORAGE_DIR=/app/server/storage 
  -e TZ=Asia/Shanghai 
  -v /www/wwwroot/anythingllm/data:/app/server/storage 
  -v /www/wwwroot/anythingllm/data/.env:/app/server/.env 
  docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0
```

macOS 把数据目录换成 `~/docker/anythingllm/data`。启动后检查：

```bash
docker ps --filter name=anythingllm
docker logs --tail 80 anythingllm
curl -fsS http://127.0.0.1:3001/api/ping
```

返回 `{"online":true}` 后，打开 `http://127.0.0.1:3001/` 完成引导。后续要换回 Compose 时，先执行 `docker rm -f anythingllm`，再用同一份 `data` 目录启动即可。

## 常见问题

**Q1：为什么访问地址是 3001，而不是 3000？**

AnythingLLM 容器内监听的是 **3001**，不是前端项目常用的 **3000**。本文按原端口映射为宿主机 **3001**，访问地址是 `http://127.0.0.1:3001/`；如果宿主机 3001 已被占用，按 Q2 改映射即可。

**Q2：3001 已被其他程序占用怎么办？**

只改 Compose 端口映射的左侧，例如 `"13001:3001"`，容器内仍然是 **3001**。改完执行：

```bash
cd /www/wwwroot/anythingllm
docker compose up -d
```

浏览器改用 `http://127.0.0.1:13001/`。数据目录不变，不需要重新初始化。

**Q3：启动时报错，`data/.env` 变成了目录？**

单文件挂载前没有创建这个文件时，Docker 会把挂载点建成目录。先停止容器，确认该目录为空后删除空目录并重新创建文件：

```bash
cd /www/wwwroot/anythingllm
docker compose down
ls -ld data/.env
rmdir data/.env
touch data/.env
sudo chown 1000:1000 data/.env
docker compose up -d
```

如果目录里已有内容，先备份再按实际情况处理，不要直接删除。

**Q4：容器反复重启，日志出现 `Illegal instruction`？**

默认向量数据库 LanceDB 要求 CPU 支持 **AVX2**。在宿主机执行：

```bash
lscpu | grep -o avx2
```

没有任何输出时，系统或虚拟机没有向容器暴露 AVX2，服务端加载 LanceDB 时会直接退出。虚拟机的 CPU 类型可能屏蔽了 AVX2，如果物理机支持 AVX2，把虚拟机 CPU 类型改为 `host` 后重启；或者把向量数据库换成外部服务（例如 pgvector、Chroma、Qdrant），避免加载 LanceDB。

**Q5：启动后提示存储目录没有写入权限？**

容器以 UID **1000**、GID **1000** 运行，`data` 目录必须让这个用户可写：

```bash
sudo chown -R 1000:1000 /www/wwwroot/anythingllm/data
cd /www/wwwroot/anythingllm
docker compose up -d
```

**Q6：如何连接宿主机上的 Ollama 或 LM Studio？**

容器内的 `localhost` 指向容器自己，不能直接写 `http://localhost:11434`。以 Ollama 为例，在模型配置里填 `http://host.docker.internal:11434`；LM Studio 换成它实际监听的端口。同时在 `compose.yaml` 的 `anythingllm` 服务下补上：

```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

然后执行 `docker compose up -d`。Docker 20.10 及以上版本支持 `host-gateway`；旧版本或无法解析时，Linux 可直接使用 `http://172.17.0.1:11434`。模型服务在局域网其他机器上时，直接填那台机器的 IP 和端口。

**Q7：怎么启用内置 LLM，不依赖外部模型服务？**

在 `compose.yaml` 的 `environment` 里增加 `- ENABLE_BUILT_IN_LLM=true`，再执行 `docker compose up -d` 让新变量生效。首次启动会把引擎下载到 `data/engines/embedded-lemonade`，模型下载到 `data/models/embedded-lemonade`，需要额外内存和磁盘；不挂显卡时模型在 CPU 上运行，速度较慢。

**Q8：`pg` 版本和默认版本有什么区别？**

`pg-1.21.0` 把数据存到 PostgreSQL，并默认用 PGVector 存向量，需要先准备安装好 PGVector 扩展的数据库，再通过 `DATABASE_URL` 指定连接。本文的默认版本使用 SQLite 与内置 LanceDB，不需要额外的数据库容器，适合单机和小团队起步。

**Q9：必须保留 `SYS_ADMIN` 权限吗？**

`cap_add: [SYS_ADMIN]` 用于让内置 Chromium 启用沙箱，网页抓取和网页加载会用到。不想授予该权限时，可以从 `compose.yaml` 删除 `cap_add`，并在 `environment` 里加入 `- ANYTHINGLLM_CHROMIUM_ARGS=--no-sandbox,--disable-setuid-sandbox`，让 Chromium 以无沙箱方式运行；不依赖网页抓取功能时也可以直接移除 `cap_add`。

**Q10：如何备份和升级？**

备份前先停止写入，再把整个 `data` 目录打包。目录里包含 SQLite 数据库、向量数据库、`.env` 配置和模型密钥：

```bash
cd /www/wwwroot/anythingllm
docker compose stop
sudo tar -czf anythingllm-backup.tgz data
docker compose start
```

升级时先备份，再把 `compose.yaml` 里的镜像标签改成新版本（例如把 `1.21.0` 换成更新版本），拉取新镜像后执行 `docker compose up -d`。启动时入口脚本会自动执行数据库迁移，数据继续使用 `data` 目录。

**Q11：忘记密码怎么办？**

单用户实例的密码没有找回入口，设置时请妥善保存。多用户模式下，管理员可以在「设置 → 用户与安全」里为其他成员重置密码；管理员忘记自己的密码时，可以在登录页点「忘记密码」，输入恢复代码重置；恢复代码只显示一次，需要提前下载或复制保存。

**Q12：启动后第一次 `curl` 失败，或日志里出现 `OPENAI_API_KEY` 报错？**

容器刚启动时后端还没开始监听，此时 `curl` 可能返回 `curl: (56) Recv failure: Connection reset by peer`。等 `docker compose logs --tail 80 anythingllm` 出现 `Primary server in HTTP mode listening on port 3001` 后再执行一次，就会返回 `{"online":true}`。日志里的 `OPENAI_API_KEY ... missing or empty` 是还没在引导页配置 OpenAI 密钥时请求模型列表的提示，`Error syncing remote pricing data ... timeout` 是同步在线模型价格数据超时，两者都不影响服务运行。

**Q13：本机能访问，其他电脑打不开 3001？**

先看 `docker compose ps` 的 PORTS 列，应该包含 `0.0.0.0:3001->3001/tcp`；再检查云服务器安全组或系统防火墙是否放行 TCP 3001。浏览器访问 `http://服务器IP:3001/`；如果服务器前面还有反向代理，确认代理目标指向 `http://127.0.0.1:3001`。

## 命令速查

下面的命令假定工作目录里已经有 `compose.yaml`，`data/.env` 也已经创建为普通文件。

```bash
docker pull docker.xuanyuan.run/mintplexlabs/anythingllm:1.21.0

cd /www/wwwroot/anythingllm
docker compose up -d
docker compose ps
docker compose logs --tail 80 anythingllm
curl -fsS http://127.0.0.1:3001/api/ping
docker compose down
```

若 `curl` 返回 `Connection reset by peer`，等日志出现 `Primary server in HTTP mode listening on port 3001` 后再执行一次。

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `http://127.0.0.1:3001/`，首次访问在引导页完成模型、用户和隐私设置，然后在工作区上传文档。


## 延伸阅读

| 资源                                                                                                                        | 链接                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| [mintplexlabs/anythingllm 中文镜像页](https://xuanyuan.cloud/zh/r/mintplexlabs/anythingllm?xy_from=anythingllm-docker-deploy)  | [https://xuanyuan.cloud/zh/r/mintplexlabs/anythingllm](https://xuanyuan.cloud/zh/r/mintplexlabs/anythingllm?xy_from=anythingllm-docker-deploy)     |
| [mintplexlabs/anythingllm 镜像页](https://xuanyuan.cloud/r/mintplexlabs/anythingllm?xy_from=anythingllm-docker-deploy)       | [https://xuanyuan.cloud/r/mintplexlabs/anythingllm](https://xuanyuan.cloud/r/mintplexlabs/anythingllm?xy_from=anythingllm-docker-deploy)           |
| [mintplexlabs/anythingllm 标签列表](https://xuanyuan.cloud/r/mintplexlabs/anythingllm/tags?xy_from=anythingllm-docker-deploy) | [https://xuanyuan.cloud/r/mintplexlabs/anythingllm/tags](https://xuanyuan.cloud/r/mintplexlabs/anythingllm/tags?xy_from=anythingllm-docker-deploy) |
| [Docker Hub · mintplexlabs/anythingllm](https://hub.docker.com/r/mintplexlabs/anythingllm)                                | <https://hub.docker.com/r/mintplexlabs/anythingllm>                                                                                                |
| [GitHub · Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)                                      | <https://github.com/Mintplex-Labs/anything-llm>                                                                                                    |
| [Release v1.21.0](https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0)                                     | <https://github.com/Mintplex-Labs/anything-llm/releases/tag/v1.21.0>                                                                               |
| [官方文档 · Docker Quickstart](https://docs.anythingllm.com/installation-docker/quickstart)                                   | <https://docs.anythingllm.com/installation-docker/quickstart>                                                                                      |
| [官方文档 · Available Images](https://docs.anythingllm.com/installation-docker/available-images)                              | <https://docs.anythingllm.com/installation-docker/available-images>                                                                                |
| [官方文档 · System Requirements](https://docs.anythingllm.com/installation-docker/system-requirements)                        | <https://docs.anythingllm.com/installation-docker/system-requirements>                                                                             |
| [官方文档 · Built-in LLM](https://docs.anythingllm.com/installation-docker/built-in-llm)                                      | <https://docs.anythingllm.com/installation-docker/built-in-llm>                                                                                    |
| [官方文档 · Connecting to localhost](https://docs.anythingllm.com/installation-docker/localhost)                              | <https://docs.anythingllm.com/installation-docker/localhost>                                                                                       |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=anythingllm-docker-deploy)                                                | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=anythingllm-docker-deploy)                                                     |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/anythingllm-docker-deploy?xy_from=anythingllm-docker-deploy)

*本文基于 [mintplexlabs/anythingllm:1.21.0](https://xuanyuan.cloud/r/mintplexlabs/anythingllm?xy_from=anythingllm-docker-deploy)，以 **1.21.0** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


