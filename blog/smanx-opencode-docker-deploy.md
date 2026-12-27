# Docker 部署 OpenCode：轻松搭建浏览器端 AI 编程平台

![Docker 部署 OpenCode：轻松搭建浏览器端 AI 编程平台](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode.webp)

*分类: Docker部署教程 | 标签: OpenCode,smanx/opencode,Docker,轩辕镜像,AI 编程,AI 编码代理,私有化部署,部署教程 | 发布时间: 2026-12-26 22:28:06*

> OpenCode 是一款开源的 AI 编程代理，面向希望在浏览器里直接使用 AI 编程助手的开发者与运维人员，旨在把代码阅读、文件修改、命令执行和会话管理集中到同一个项目工作区，并通过 Web 界面与目录挂载简化远程开发。本文将介绍如何通过 Docker Compose 部署 OpenCode，搭建浏览器端 AI 编程平台，帮助开发者更高效地管理项目代码、模型接入和会话数据，适合远程开发、服务器排障及个人项目辅助编程等场景。

## OpenCode 是什么

OpenCode 是 Anomaly 团队开源的 AI 编程代理（coding agent），提供终端界面、桌面应用和 Web 界面，也有 IDE 扩展。它让开发者用自然语言描述任务，由模型在项目目录里阅读代码、修改文件和执行命令，再把结果直接写回工作区。

与只提供聊天窗口的 AI 助手相比，OpenCode 运行在真实项目目录旁：会话中可以调用文件读写、代码搜索、终端和 LSP 等工具，改动会落到项目文件里；与只能在终端里使用的做法相比，它可以把同一个服务端开放到浏览器，让远程服务器上的项目也能在图形界面里操作。

## OpenCode 能做什么

- **读写项目代码**：在会话里用 `@` 引用文件或路径，让 AI 搜索代码库、生成新文件或修改现有文件，并在会话中查看改动文件与命令执行记录。
- **切换构建与规划代理**：内置 `build` 与 `plan` 两个代理；规划代理只读分析、改动前先给方案，适合先摸清不熟悉的项目，再切到构建代理执行修改。
- **接入多种模型服务**：OpenCode 自带一组免费模型，部署后不填密钥就能先试跑；在设置的「提供商」里点「+ 连接」可接入 OpenAI、Anthropic、Google、GitHub Copilot 等 75 个以上提供商，或在配置文件中声明 OpenAI 兼容服务与本地模型。
- **扩展工具与项目规则**：支持 MCP 服务器、自定义命令、插件和 `AGENTS.md` 项目说明；在会话里执行 `/init`，可扫描项目结构并生成说明文件，帮助模型理解代码约定。
- **保留会话并支持撤销**：项目、会话记录、登录凭据和配置都能持久化保存；对话中的 `/undo` 与 `/redo` 可以撤回或重做刚才的修改。

## 为什么要使用 OpenCode

把代码贴进网页聊天窗口再复制回来，模型看不到完整项目结构，改几个文件就要反复搬运上下文；在每台机器上单独装命令行工具，又要在终端里操作，换一台电脑访问远程服务器并不方便。

OpenCode 把项目上下文、文件修改、命令执行和会话记录放进同一个工作环境，并提供了浏览器入口。`smanx/opencode` 镜像又把这套环境装进容器，模型凭据、会话数据库和项目目录都能通过挂载目录保留下来。它适合需要远程维护服务器项目的开发者、习惯在浏览器里处理代码的个人用户，以及想把 AI 编程环境集中部署在一台常开机器上的场景。

## 使用 Docker 部署 OpenCode

Docker 可以把 OpenCode 的运行环境、Web 服务和依赖一起打包进镜像，宿主机不必单独安装 OpenCode 及其依赖。部署前需要准备可用的 Docker 环境、想要交给 AI 处理的项目目录，以及要使用的模型服务凭据或本地模型地址。

接下来用 Docker Compose 配置访问端口、登录密码和需要持久化的目录，启动容器后在浏览器里完成基础认证、选择模型并新建会话。

## 环境要求

本文使用 **`smanx/opencode:2.6.6`** 版本，标签对应镜像内置的 OpenCode 2.6.6，该标签于 2026-12-22 发布。`2.6.6` 提供 **linux/amd64** 与 **linux/arm64** 两种构建，x86 服务器和 ARM 开发板、NAS 都能运行。

镜像入口脚本会把 `OPENCODE_HOSTNAME`、`OPENCODE_PORT` 转成实际启动命令，实测容器内运行的是 `opencode serve --port 4096 --hostname 0.0.0.0`，默认工作目录是 `/workspace`。本文保持容器端口 **4096**，并映射到宿主机 **4096**。模型推理在模型服务一侧完成，本机只运行 Web 服务与工具调用，1 核 CPU、1 GB 内存即可起步。

| 项目       | 建议                                                                                                          |
| -------- | ----------------------------------------------------------------------------------------------------------- |
| 系统       | Linux，本文路径按 Ubuntu 24.04；macOS 将工作目录换成 `~/docker/smanx-opencode`                                            |
| Docker   | 已安装 Docker Engine 与 Compose V2（`docker compose`）                                                            |
| 架构       | **linux/amd64**、**linux/arm64**                                                                             |
| CPU / 内存 | 1 核 / 1 GB 起                                                                                                |
| 磁盘       | 建议预留 2 GB 以上；镜像下载约 186 MB（amd64）                                                                            |
| 端口       | 宿主机 **4096** → 容器 **4096**                                                                                  |
| 工作目录     | `/www/wwwroot/smanx-opencode`                                                                               |
| 数据持久化    | `./workspace` → `/workspace`；`./config` → `/root/.config/opencode`；`./data` → `/root/.local/share/opencode` |
| 登录认证     | HTTP 基础认证；用户名默认 `opencode`，密码由部署时配置                                                                         |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=smanx-opencode-docker-deploy)。

## 标签怎么选

`smanx/opencode` 的标签直接对应镜像里安装的 OpenCode 版本，新安装选 **`2.6.6`**，下文命令统一写这个版本标签，不写 `latest`。

| 标签                | 说明                                          | 是否写入本文命令 |
| ----------------- | ------------------------------------------- | -------- |
| **`2.6.6`**       | 2.6 版本线的具体版本标签（2026-12-22 发布），amd64 与 arm64 | **是**    |
| `latest`          | 跟随最新一次构建，指向会随上游发布变化                         | 否        |
| `2.6.4`、`2.6.3`   | 2.6 版本线更早的版本标签                              | 否        |
| `2.5.1`、`2.4.6`   | 更早的版本标签                                     | 否        |
| `1.19.6`、`1.18.x` | OpenCode 1.x 版本线，镜像体积更小                     | 否        |

`latest` 会随着上游发布改指向，把它写进 Compose 后，一次 `docker compose pull` 可能直接更换服务端版本。需要更新的修复时，把 Compose 里的 `2.6.6` 换成标签列表里的新版本即可。完整标签见 [smanx/opencode 标签列表](https://xuanyuan.cloud/r/smanx/opencode/tags?xy_from=smanx-opencode-docker-deploy)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=smanx-opencode-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/smanx/opencode:2.6.6
```

拉取完成后，`docker images` 中会出现 `docker.xuanyuan.run/smanx/opencode:2.6.6`。后续 Compose 与备选的 `docker run` 都使用这个镜像坐标，Docker 会按宿主机架构自动选择 amd64 或 arm64 镜像层。

Ubuntu 24.04 实测输出：

```text
2.6.6: Pulling from smanx/opencode
2ae3881dd104: Pull complete
6340c1e66d1b: Pull complete
a910c08802c0: Pull complete
340dca26561f: Pull complete
973cd1c1109b: Pull complete
f5272373e550: Pull complete
44136fa355b3: Download complete
a808f9529a06: Download complete
Digest: sha256:96832f3a33f5bd2a83188974b0d3d33e0de94e83fd9c9b3011245c2f074b6c17
Status: Downloaded newer image for docker.xuanyuan.run/smanx/opencode:2.6.6
docker.xuanyuan.run/smanx/opencode:2.6.6
```

输出里各层的状态会随本机缓存变化，可能显示 `Pull complete`、`Download complete` 或 `Already exists`，以最终的 `Digest` 与 `Status: Downloaded newer image` 为准。`44136fa355b3` 是空层（常见于仅声明元数据的镜像层），本机已存在时不会重新传输。本次拉取的 Digest 为 `sha256:96832f3a33f5bd2a83188974b0d3d33e0de94e83fd9c9b3011245c2f074b6c17`，排查版本问题时可以直接对照这一行；如果拉取时提示认证失败或权限不足，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=smanx-opencode-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=smanx-opencode-docker-deploy) 处理。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/smanx-opencode`**。macOS 用 **`~/docker/smanx-opencode`**，下文命令里的路径一并替换。

| 宿主机路径          | 容器内路径                         | 用途                                                       |
| -------------- | ----------------------------- | -------------------------------------------------------- |
| `./workspace/` | `/workspace`                  | 默认工作区与项目代码目录，控制台登录后直接停在这里                                |
| `./config/`    | `/root/.config/opencode`      | OpenCode 全局配置，包含 `opencode.jsonc` 等                      |
| `./data/`      | `/root/.local/share/opencode` | `auth.json`（模型凭据）、`opencode.db`（项目与会话）、`log/`、`storage/` |

三个目录都要挂载。缺少 `config` 或 `data` 时，重建容器会丢失模型凭据、会话记录和配置。镜像文档还列出可选的 `/root/.local/state/opencode` 与 `/root/.cache/opencode`，分别用于状态与缓存，需要时按同样方式追加挂载。容器以 `root` 用户运行，挂载目录的宿主机属主不影响容器写入；宿主机用普通用户编辑项目文件时可能遇到权限提示，处理方法见常见问题。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/smanx-opencode/{workspace,config,data}
cd /www/wwwroot/smanx-opencode
```

`workspace` 是默认工作区的挂载目录，登录控制台后会话直接停在这里，AI 生成或修改的文件也落在宿主机这个目录里。


### 2. 写入 compose.yaml

```bash
cd /www/wwwroot/smanx-opencode
cat > compose.yaml <<'EOF'
services:
  opencode:
    image: docker.xuanyuan.run/smanx/opencode:2.6.6
    container_name: opencode
    restart: unless-stopped
    ports:
      - "4096:4096"
    environment:
      OPENCODE_HOSTNAME: 0.0.0.0
      OPENCODE_PORT: "4096"
      OPENCODE_SERVER_USERNAME: opencode
      OPENCODE_SERVER_PASSWORD: "changeme"
      TZ: Asia/Shanghai
    volumes:
      - ./workspace:/workspace
      - ./config:/root/.config/opencode
      - ./data:/root/.local/share/opencode
EOF
grep -E 'image:|4096:4096|OPENCODE_' compose.yaml
```

`grep` 应看到镜像坐标、端口映射和认证变量：

```text
    image: docker.xuanyuan.run/smanx/opencode:2.6.6
      - "4096:4096"
      OPENCODE_HOSTNAME: 0.0.0.0
      OPENCODE_PORT: "4096"
      OPENCODE_SERVER_USERNAME: opencode
      OPENCODE_SERVER_PASSWORD: "changeme"
```

| 配置                                                      | 说明                            |
| ------------------------------------------------------- | ----------------------------- |
| `image`                                                 | 本文使用的 `2.6.6` 版本，使用轩辕镜像加速坐标   |
| `ports`                                                 | 宿主机 **4096** 对应容器 **4096**    |
| `OPENCODE_HOSTNAME`                                     | 容器内监听地址，保持 `0.0.0.0` 才能从容器外访问 |
| `OPENCODE_PORT`                                         | 容器内监听端口，与 `ports` 右侧保持一致      |
| `OPENCODE_SERVER_USERNAME` / `OPENCODE_SERVER_PASSWORD` | 开启 HTTP 基础认证；把示例密码换成自己的强密码    |
| `TZ`                                                    | 容器时区，影响日志与会话时间的显示             |
| `volumes`                                               | 项目、配置、凭据与会话数据分别落盘             |

示例里的 `"changeme"` 只用于跑通下面的启动检查，正式使用前换成只有你知道的强密码；改完保存后重新执行 `docker compose up -d`，容器会按新环境变量重建。

### 3. 启动并检查

```bash
cd /www/wwwroot/smanx-opencode
docker compose up -d
docker compose ps
docker compose logs --tail 50 opencode
```

Ubuntu 24.04 实测输出：

```text
[+] up 2/2
 ✔ Network smanx-opencode_default Created   0.3s
 ✔ Container opencode             Started   2.3s
```

```text
NAME       IMAGE                                      COMMAND            SERVICE    CREATED         STATUS         PORTS
opencode   docker.xuanyuan.run/smanx/opencode:2.6.6   "/entrypoint.sh"   opencode   5 seconds ago   Up 4 seconds   0.0.0.0:4096->4096/tcp, [::]:4096->4096/tcp
```

STATUS 为 `Up`、PORTS 列出现 `0.0.0.0:4096->4096/tcp`，说明容器已经起来并把 4096 发布到宿主机。再看启动日志：

```text
opencode  | [entrypoint] opencode 2.6.6 (V2) -> opencode serve --port 4096 --hostname 0.0.0.0
opencode  | server listening on http://0.0.0.0:4096
```

第一行是入口脚本打印的实际启动命令：OpenCode 2.6.6 的 Web 服务子命令是 `opencode serve`，`--port` 与 `--hostname` 取自 Compose 里的 `OPENCODE_PORT` 和 `OPENCODE_HOSTNAME`；第二行表示服务已在监听。日志只输出这两行就停下来属于正常现象，没有报错即可。

再用本机回环地址确认 HTTP 响应：

```bash
curl -I http://127.0.0.1:4096/
```

```text
HTTP/1.1 200 OK
content-type: text/html
cache-control: no-cache
etag: "K7s_gIFUZyT0gSsl"
content-security-policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https: blob:; font-src 'self' data:; media-src 'self' data: blob:; connect-src * data: blob:; worker-src 'self' blob:; frame-src 'self' blob:; object-src 'self' blob:
x-content-type-options: nosniff
vary: Origin
access-control-expose-headers: etag,vary
Date: Sat, 26 Dec 2026 14:01:20 GMT
Connection: keep-alive
Keep-Alive: timeout=60
```

看到 `HTTP/1.1 200 OK` 与 `content-type: text/html`，说明 Web 服务已经能返回页面。需要留意：实测中本机这个 `HEAD` 请求**不带账号密码也返回 200**，因此不要拿 `401` 当作启动成功的判断条件；密码认证是否生效，以浏览器访问时有没有弹出登录框为准。带上账号密码再请求一次：

```bash
curl -fsS -o /dev/null -w '%{http_code}\n' -u opencode:'changeme' http://127.0.0.1:4096/
```

输出 `200` 即可打开浏览器；如果已经把 `changeme` 换成自己的密码，命令里的密码一并替换。第一次请求若得到连接被重置或 `000` 之类的错误，等待几秒再执行一次。

## 浏览器首次初始化

在浏览器打开 `http://服务器IP:4096/`；本机用 `http://127.0.0.1:4096/`。在云服务器上使用时，记得在安全组和宿主机防火墙放行 TCP **4096**；只在局域网使用时可从内网地址访问。打开前先确认 `compose.yaml` 里的示例密码已经换成自己的密码。

### 1. 输入基础认证账号密码

打开地址后，浏览器会先弹出 HTTP 基础认证登录框。用户名填 `OPENCODE_SERVER_USERNAME` 的值（默认 `opencode`），密码填 `OPENCODE_SERVER_PASSWORD` 的值，点「登录」即可。点「取消」或填错凭据都会留在认证框，背后的页面是空白遮罩，看不到会话内容。

![OpenCode 首次访问：输入部署时设置的用户名和密码，通过基础认证](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-1.webp)

### 2. 进入 Web 控制台

认证通过后直接进入会话界面，默认工作区是 `workspace`（对应容器内 `/workspace`），还没有任何历史会话。要新建一个会话，点顶部「会话」标签右侧的 `+`；已有会话之间用顶部标签页切换。

![OpenCode 控制台：登录后停在默认工作区 workspace，可直接开始新会话](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-2.webp)

### 3. 选择模型

在输入框底部的模型选择入口点开列表。刚部署、没有填写任何 API Key 时，先从 OpenCode 自带的免费模型里挑一个，例如 Big Pickle、DeepSeek V4.1 Flash 1214、MiMo-V2.6-Flash，每项都带「免费」标签，可以直接用来跑通流程。

想换用自己的模型，在同一个弹窗下方按提供商添加：OpenAI、Anthropic、GitHub Copilot、Gemini API key 等，具体步骤见下文「设置面板 · 提供商」。本文实测用的是 `Big Pickle（免费）`。

![OpenCode 选择模型：先用免费模型跑通流程，需要时再添加自己的提供商](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-4.webp)

### 4. 新建会话并描述需求

选好模型后回到输入框，直接用自然语言描述任务。本文实测的提示词是：

```text
做一个介绍轩辕镜像的网页，参考轩辕镜像官网 https://xuanyuan.cloud
```

发送后，会话左上角显示 `workspace / 未命名会话`，输入框底部显示当前代理 `Build` 与模型 `Big Pickle 免费`。AI 先进入「思考」，随后输出计划并开始调用工具，界面显示「已运行 1 条命令 · 已探索 1 个页面」「工作中」。

![OpenCode 新建会话：在默认工作区里描述任务，Build 代理与免费模型开始执行](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-3.webp)

### 5. 等待任务完成并查看结果

任务完成后，会话里会给出最终说明和改动统计。实测这次生成了 `/workspace/index.html`，会话提示已编辑 `index.html`、已运行 3 条命令，正文列出品牌视觉、页面结构、交互功能等要点，并说明文件是包含内联 HTML/CSS/JS 的单页、不需要构建或外部依赖；底部标注模型 `Big Pickle`、耗时 `3 分钟 13 秒`、速度 `212 tok/s`。

![OpenCode 任务完成：AI 生成 index.html 并给出改动摘要、耗时与速度](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-11.webp)

对话里提到的 `/workspace/index.html` 对应宿主机上的 `workspace/index.html`，可以在宿主机确认文件已经落盘：

```bash
ls -la /www/wwwroot/smanx-opencode/workspace
```

### 6. 可选：在浏览器预览生成的页面

OpenCode 是 AI 编程代理，不会把工作区当作网站托管。要预览刚生成的 `index.html`，在宿主机另起一个临时静态文件服务：

```bash
cd /www/wwwroot/smanx-opencode/workspace
python3 -m http.server 8080 --bind 0.0.0.0
```

然后访问 `http://服务器IP:8080/`（本机用 `http://127.0.0.1:8080/`），安全组或防火墙需要放行 8080。预览结束后按 `Ctrl+C` 停止临时服务。

## 主界面与核心功能

日常使用围绕「工作区 → 会话」组织：会话默认在 `/workspace` 工作区里进行，一个工作区可以建多个会话，会话标签页在顶部切换；需要为某个项目单独配置时，到「设置 → 项目」里添加目录。

### 1. 项目与会话

控制台默认停在 `workspace` 工作区，AI 读写和执行的目录就是容器内挂载的 `/workspace`。会话记录保存在 `data` 目录下的 `opencode.db`（容器内 `/root/.local/share/opencode`），重启容器或重建容器后仍然保留。要处理其他项目，把目录放到挂载目录下，再到「设置 → 项目」添加对应的容器内路径，例如 `/workspace/another-project`。一个项目下可以开多个会话，每个会话有独立的上下文与记录。

### 2. 规划与构建代理

OpenCode 内置 `build` 与 `plan` 两个代理。`plan` 只读分析，不会直接改文件，适合先让 AI 阅读陌生项目并给出改动方案；确认方案后切换到 `build` 执行修改。终端界面用 `Tab` 切换代理，Web 界面在输入框底部的代理选择处切换，默认显示为 `Build`；偏好设置里的「显示智能体」开关控制这个入口是否显示。

### 3. 引用文件与上下文

输入框支持 `@` 引用：`@` 后跟文件名可以搜索项目里的文件，把相关代码加入当前问题的上下文；输入 `/` 会列出当前可用的斜杠命令。描述需求时给出具体文件、期望行为和约束条件，模型更容易一次改对。

### 4. 项目说明文件 AGENTS.md

在会话里执行 `/init`，OpenCode 会分析项目结构并在项目根目录生成 `AGENTS.md`。这个文件用来记录项目结构、构建命令和编码约定，建议提交到 Git；后续会话会读取它来理解项目。

### 5. 模型提供商与配置文件

在「设置 → 提供商」里连接账号或填入 API Key 后，凭据保存在 `data/auth.json`。全局配置位于挂载目录 `config/opencode.jsonc`（容器内 `/root/.config/opencode/opencode.jsonc`），项目级配置是项目根目录下的 `opencode.json`。自定义 OpenAI 兼容服务、本地模型和默认模型都在配置文件里声明，具体字段见 [OpenCode 文档 · 提供商](https://opencode.ai/docs/zh-cn/providers/)。

### 6. 撤销与重做

对修改结果不满意时，在会话里执行 `/undo` 可以撤销刚才的修改并回到上一条消息，调整提示词后重新生成；需要恢复时执行 `/redo`。多次修改可以连续使用 `/undo` 逐步撤回。

### 7. Context 面板：上下文占用与缓存命中

会话右上角的 Context 按钮（旁边显示当前 token 数）会打开右侧面板。实测生成那个介绍页之后，面板显示上下文占用 **50% · 80k / 160k**，缓存命中率 **86.81%**，来源拆分是 Code Mode 52%、Files 35%，其余为 Catalog 与 Thinking；「Added over time」的柱状图记录每轮对话后的上下文增长，「Session」与「Setup & rules」两块再列出 Code Mode（41k，52%）、Files（27k，35%）、Thinking（3.2k，4%）、Shell（855，1%）、Messages（91，0.1%），以及工具目录、系统提示、Skills、MCP 说明这些固定开销。任务越长、引用文件越多，占用越高；接近上限时开新会话或减少引用文件，比继续在长会话里追加更省 token。

![OpenCode Context 面板：查看上下文占用、缓存命中率与各类来源的 token 分布](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-12.webp)

### 8. 数据都保存在哪里

| 容器内路径 | 宿主机路径 | 内容 |
|------------|------------|------|
| `/workspace` | `./workspace` | 项目代码 |
| `/root/.config/opencode` | `./config` | 全局配置 `opencode.jsonc` |
| `/root/.local/share/opencode` | `./data` | `auth.json`、`opencode.db`、`log/`、`storage/` |

## 设置面板：界面、提供商与项目

从会话界面左侧栏的「设置」进入。设置页左侧列出偏好设置、外观、通知、快捷键、提供商、模型、扩展、项目、工作区、服务器、实验、关于；右上角「返回应用」回到会话界面。下面只说明部署后常用的几个分区。

### 1. 偏好设置

- **常规**：布局可选「标签页」或「Sidebar」，默认标签页；语言为「简体中文」；新会话启动位置为「当前项目」；工作树为「默认工作树」。
- **自动接受权限**：默认关闭。打开后，AI 执行需要授权的操作不再逐次询问；新部署或不熟悉的项目建议保持关闭，确认代理行为后再决定。
- **显示智能体**：默认开启。打开时输入框底部能看到 `Build` 智能体切换入口；关掉后会话默认使用 Build 智能体，不再显示选择器。

![OpenCode 偏好设置：调整布局、语言、自动接受权限与是否显示智能体](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-5.webp)

### 2. 外观

「外观」分区自定义界面主题与字体。默认配色方案为「系统」（跟随系统浅色/深色），主题为 OpenCode，界面字体 `Inter`，代码字体与终端字体为 `OpenHono`，缩放 `100%`，减弱动效为「系统」。这些选项只影响浏览器里的显示，不改变容器内的服务与数据。

![OpenCode 外观设置：调整配色方案、主题、字体与缩放](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-6.webp)

### 3. 通知

「通知」分区控制系统通知与提示音：默认关闭智能体完成通知与错误通知，打开权限、问题、Message previews 通知，提示音为 `Staplebops 01`。通知由浏览器发出，第一次使用时需要在浏览器里允许该站点的通知权限，否则开关打开也收不到桌面提醒。

![OpenCode 通知设置：按需开启系统通知与提示音](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-7.webp)

### 4. 提供商

刚部署完时，「已连接的提供商」一栏是空的，此时仍然可以使用前面选过的免费模型。要接入自己的账号或密钥，在下方「热门提供商」里找对应项，点右侧「+ 连接」，按提示完成授权或填入 API Key；连接成功后，该提供商的模型会出现在模型选择列表里。列表里默认有 OpenCode（推荐）、Google AI Ultra plan、OpenAI、Anthropic、GitHub Copilot、Gemini API key，下方还能展开更多提供商。

![OpenCode 提供商设置：在热门提供商列表里连接自己的模型服务](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-8.webp)

### 5. 模型

「模型」分区控制会话里能选到哪些模型。顶部「标题生成模型」默认为「自动」，用于生成和重命名会话标题；下方按提供商分组列出模型开关，OpenCode 分组下的 Big Pickle、DeepSeek V4.1 Flash 1214 Free、Flint 1.1 Free、Hy4.1Flash Free、Iceman Free、MiMo-V2.6-Flash Free、Muse Ember 1.1 Free 默认全部开启。接入更多提供商后这里会多出对应分组；关掉不常用的模型，模型选择列表会更短。

![OpenCode 模型设置：控制会话可选的模型，标题生成模型可设为自动](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-9.webp)

### 6. 项目

「项目」分区管理服务器上的项目设置，右上角是「+ 添加项目」。实测列表里已有默认的 `workspace`（对应挂载进去的 `/workspace`），以及「其他项目」分组下的 `opencode` 条目，每项右侧「…」可以查看或修改。要处理其他目录，先在宿主机挂载目录里建好，例如 `/www/wwwroot/smanx-opencode/workspace/another-project`，再回到这里添加容器内路径 `/workspace/another-project`。

![OpenCode 项目设置：管理 workspace 与其他项目目录，右上角可添加项目](https://img.xuanyuan.cloud/docker/blog/smanx-opencode/smanx-opencode-10.webp)


## 安全与生产加固

- **上线前改掉示例密码**：把 `compose.yaml` 里的 `OPENCODE_SERVER_PASSWORD` 换成只属于自己的强密码并重新执行 `docker compose up -d`，不要沿用 `changeme`，也不要把密码写进公开仓库。
- **不要把未加密的 4096 直接暴露到公网**：基础认证走的是明文 HTTP，公网访问请在前面加 HTTPS 反向代理（Nginx、Caddy 等），或通过 VPN、内网访问，并在安全组里只放行可信来源 IP。
- **配合反向代理时只监听本机**：把 `ports` 改为 `"127.0.0.1:4096:4096"`，让代理转发到 `http://127.0.0.1:4096`。代理需要支持 WebSocket / HTTP 升级头，并为流式响应设置较长的读取超时。
- **限制挂载范围**：AI 代理可以在容器内执行命令并修改挂载目录，只挂载需要处理的项目目录。不要挂载宿主机根目录、用户主目录、`/var/run/docker.sock` 或云账号凭据目录。
- **保护模型凭据**：`data/auth.json` 与 `config` 目录可能包含模型 API Key，备份文件要加密保存，不要把 `data`、`config` 提交到 Git。
- **升级前先备份**：保留当前可用的镜像标签，升级后确认页面、认证和会话数据正常，再清理旧镜像。

## 备选：docker run

没有 Compose 或只想临时运行时，可以用下面的命令。若 Compose 已经在运行，先执行 `docker compose down`，避免容器名和 4096 端口冲突。

```bash
sudo mkdir -p /www/wwwroot/smanx-opencode/{workspace,config,data}

docker run -d \
  --name opencode \
  --restart unless-stopped \
  -p 4096:4096 \
  -e OPENCODE_HOSTNAME=0.0.0.0 \
  -e OPENCODE_PORT=4096 \
  -e OPENCODE_SERVER_USERNAME=opencode \
  -e OPENCODE_SERVER_PASSWORD='changeme' \
  -e TZ=Asia/Shanghai \
  -v /www/wwwroot/smanx-opencode/workspace:/workspace \
  -v /www/wwwroot/smanx-opencode/config:/root/.config/opencode \
  -v /www/wwwroot/smanx-opencode/data:/root/.local/share/opencode \
  docker.xuanyuan.run/smanx/opencode:2.6.6
```

macOS 把 `/www/wwwroot/smanx-opencode` 换成 `~/docker/smanx-opencode`。启动后检查：

```bash
docker ps --filter name=opencode
docker logs --tail 50 opencode
curl -I http://127.0.0.1:4096/
```

返回 `200 OK`（日志出现 `server listening on http://0.0.0.0:4096`）后，按「浏览器首次初始化」的步骤登录。之后如果要换回 Compose，先执行 `docker rm -f opencode`，再用同一组数据目录执行 `docker compose up -d`。

## 常见问题

**Q1：`smanx/opencode` 和 OpenCode 官方镜像有什么区别？**

`smanx/opencode` 是社区维护的打包镜像，基于 Ubuntu 24.04，通过 OpenCode 官方安装脚本安装指定版本；容器入口脚本 `/entrypoint.sh` 读取环境变量后以 `opencode serve --port 4096 --hostname 0.0.0.0` 启动 Web 服务（2.6.6 实测日志可见），默认工作目录 `/workspace`，监听地址、端口和认证参数都通过环境变量传入。OpenCode 官方镜像 `ghcr.io/anomalyco/opencode` 的入口是 `opencode` 命令，默认进入终端界面，要用 Web 服务需要自行传入 `serve` 等子命令。本文按 [smanx/opencode 镜像页](https://xuanyuan.cloud/r/smanx/opencode?xy_from=smanx-opencode-docker-deploy) 的默认行为编写；如果机器上已经运行了其他教程创建的 `opencode` 容器，先停止再启动本文容器，避免同名和端口冲突。

**Q2：为什么用 `2.6.6` 而不用 `latest`？**

`smanx/opencode` 的每个版本标签对应一个内置 OpenCode 版本，`latest` 指向上游最新一次构建，会随发布变化。Compose 里写具体版本号，之后重新拉取不会意外换掉服务端版本，排查问题时也能确认对应当前版本。升级时把 `compose.yaml` 里的标签换成新版本，拉取后重新启动即可；从 1.x 跨到 2.x 时，先阅读 OpenCode 官方的升级说明。

**Q3：4096 端口被占用了怎么办？**

只改宿主机一侧即可，把 `ports` 改成 `"14096:4096"`，容器内仍监听 4096，`OPENCODE_PORT` 保持 `"4096"`。重新执行 `docker compose up -d` 后，浏览器访问 `http://服务器IP:14096/`。如果要连容器内监听端口一起换，把 `OPENCODE_PORT` 改为例如 `8080`，同时把 `ports` 写成 `"14096:8080"`，两处右侧端口必须一致。

**Q4：打开页面一直弹出认证框，或忘记密码怎么重置？**

用户名是 `OPENCODE_SERVER_USERNAME` 的值（未改动时为 `opencode`），密码是 `OPENCODE_SERVER_PASSWORD` 的值。修改 `compose.yaml` 里的密码后执行 `docker compose up -d`，容器会用新环境变量重建，原有项目与会话数据保留。浏览器会缓存旧的认证凭据，仍反复弹框时改用无痕窗口，或清除该站点的密码记录后再试。另外，本机 `curl` 探测即使不带账号密码也可能返回 `200`（见「启动并检查」），不要据此认定密码认证未生效，也不要把 4096 直接暴露到公网；是否弹出登录框以浏览器实际访问为准。

**Q5：在「设置 → 项目」里添加目录时提示不存在？**

Web 界面运行在容器里，只能看到挂载进去的路径。宿主机的 `/www/wwwroot/smanx-opencode/workspace/another-project` 在容器内是 `/workspace/another-project`，添加项目或切换工作区时要写容器内路径。默认的 `workspace` 项目指向 `/workspace`，把文件放进 `workspace` 目录即可直接处理。先用下面的命令确认目录在容器内可见：

```bash
docker exec opencode ls -la /workspace
```

**Q6：在宿主机编辑 `workspace` 里的文件提示 Permission denied？**

容器以 `root` 用户运行，它新建的文件在宿主机上属主是 `root`。用普通用户编辑前，把项目目录的属主改回当前用户即可：

```bash
sudo chown -R $USER:$USER /www/wwwroot/smanx-opencode/workspace
```

只需要调整 `workspace`，不要把 `config`、`data` 的属主改乱。

**Q7：模型 API Key、会话和项目数据存在哪里？怎么备份？**

配置在 `config/opencode.jsonc`，模型凭据在 `data/auth.json`，项目与会话数据库在 `data/opencode.db`，项目代码在 `workspace`。备份前先停止写入，再把三个目录一起打包：

```bash
cd /www/wwwroot/smanx-opencode
docker compose stop
sudo tar -czf smanx-opencode-backup.tgz workspace config data
docker compose start
```

恢复时把压缩包解回原目录，再执行 `docker compose up -d`。备份中包含模型凭据，请妥善保管。

**Q8：需要单独部署 MySQL、Redis 之类的数据库吗？**

不需要。项目与会话数据保存在内置的 SQLite 数据库 `data/opencode.db`，模型凭据保存在同目录下的 `auth.json`，单个容器即可运行，不用另配 MySQL 或 Redis。

**Q9：怎么接入宿主机上的 Ollama 或局域网里的模型服务？**

容器里的 `localhost` 指向容器自己，不能直接写 `http://localhost:11434`。模型服务在宿主机上时，在 `compose.yaml` 的 `opencode` 服务下增加 `extra_hosts`，并在 `config/opencode.jsonc` 的 `provider` 里声明一个 OpenAI 兼容提供商，把 `baseURL` 指向 `http://host.docker.internal:11434/v1`：

```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

模型服务在局域网其他机器上时，直接把 `baseURL` 写成那台机器的 IP 和端口。配置写法参考 [OpenCode 文档 · 提供商](https://opencode.ai/docs/zh-cn/providers/)，保存后重新打开模型选择就能看到对应模型。

**Q10：ARM 服务器或 NAS 能运行吗？**

可以。`smanx/opencode` 同时提供 **linux/amd64** 与 **linux/arm64** 构建，Docker 会按宿主机架构拉取对应镜像，Compose 和 `docker run` 命令不需要修改。建议至少 1 GB 内存；需要同时跑多个会话时再适当增加。

**Q11：启动后页面打不开，或容器反复重启，怎么排查？**

先看容器状态和最近日志：

```bash
cd /www/wwwroot/smanx-opencode
docker compose ps
docker compose logs --tail 100 opencode
```

如果日志提示端口已被占用，按 Q3 修改宿主机端口映射；如果容器没有启动，检查 `compose.yaml` 是否有缩进或引号错误，可以执行 `docker compose config` 验证。容器正常 `Up` 但外部打不开时，确认 `ports` 是 `4096:4096`、`OPENCODE_HOSTNAME` 是 `0.0.0.0`，并检查云服务器安全组或系统防火墙是否放行 TCP 4096。

**Q12：镜像怎么升级，升级失败怎么回退？**

先按 Q7 备份 `workspace`、`config`、`data`，再把 `compose.yaml` 的镜像标签改成新版本：

```bash
cd /www/wwwroot/smanx-opencode
docker compose pull opencode
docker compose up -d
docker compose ps
```

确认认证页面、默认工作区与历史会话正常即可。需要回退时，把标签改回 `2.6.6`，重新执行 `docker compose pull opencode` 与 `docker compose up -d`，并用备份恢复数据目录。

**Q13：mDNS、CORS 和日志级别怎么配置？**

这些参数既可以通过环境变量设置，也可以在追加给 `opencode serve` 的命令行参数里传入（镜像入口脚本已把 `OPENCODE_HOSTNAME`、`OPENCODE_PORT` 展开到实际启动命令中）：

| 环境变量 | 作用 |
|----------|------|
| `OPENCODE_MDNS=true` | 启用 mDNS 服务发现 |
| `OPENCODE_MDNS_DOMAIN` | 自定义 mDNS 域名，默认 `opencode.local` |
| `OPENCODE_CORS` | 允许跨源访问的来源，多个用逗号分隔 |
| `OPENCODE_LOG_LEVEL` | 日志级别：`DEBUG`、`INFO`、`WARN`、`ERROR` |
| `OPENCODE_PRINT_LOGS=true` | 在终端输出日志 |

Docker 默认桥接网络通常不会转发 mDNS 广播，跨机器访问建议直接使用 IP 加端口；`CORS` 只在其他网页需要调用 OpenCode API 时配置，日常浏览器访问不需要开启。修改环境变量后执行 `docker compose up -d` 生效。

**Q14：怎样放到 Nginx 或 Caddy 后面并启用 HTTPS？**

把 `compose.yaml` 的端口映射改成 `"127.0.0.1:4096:4096"`，让 4096 只监听本机，然后执行 `docker compose up -d`。在 Nginx 或 Caddy 里把域名反向代理到 `http://127.0.0.1:4096`，开启 WebSocket / HTTP 升级头，并为流式响应调大读取超时，只对外发布 443 端口。反向代理层可以再加一层访问控制，但不要因此省略 `OPENCODE_SERVER_PASSWORD`。

## 命令速查

下面的命令假定 `/www/wwwroot/smanx-opencode/compose.yaml` 已经写入，且示例密码已替换。

```bash
docker pull docker.xuanyuan.run/smanx/opencode:2.6.6

cd /www/wwwroot/smanx-opencode
docker compose up -d
docker compose ps
docker compose logs --tail 50 opencode
curl -I http://127.0.0.1:4096/
docker compose down
```

浏览器打开 `http://127.0.0.1:4096/`，用户名 `opencode`，密码为 `OPENCODE_SERVER_PASSWORD` 的值。没有 Compose 时使用「备选：docker run」里的命令。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [smanx/opencode 中文镜像页](https://xuanyuan.cloud/zh/r/smanx/opencode?xy_from=smanx-opencode-docker-deploy) | [https://xuanyuan.cloud/zh/r/smanx/opencode](https://xuanyuan.cloud/zh/r/smanx/opencode?xy_from=smanx-opencode-docker-deploy) |
| [smanx/opencode 镜像页](https://xuanyuan.cloud/r/smanx/opencode?xy_from=smanx-opencode-docker-deploy) | [https://xuanyuan.cloud/r/smanx/opencode](https://xuanyuan.cloud/r/smanx/opencode?xy_from=smanx-opencode-docker-deploy) |
| [smanx/opencode 标签列表](https://xuanyuan.cloud/r/smanx/opencode/tags?xy_from=smanx-opencode-docker-deploy) | [https://xuanyuan.cloud/r/smanx/opencode/tags](https://xuanyuan.cloud/r/smanx/opencode/tags?xy_from=smanx-opencode-docker-deploy) |
| [Docker Hub · smanx/opencode](https://hub.docker.com/r/smanx/opencode) | [https://hub.docker.com/r/smanx/opencode](https://hub.docker.com/r/smanx/opencode) |
| [GitHub · anomalyco/opencode](https://github.com/anomalyco/opencode) | [https://github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) |
| [OpenCode 官方文档](https://opencode.ai/docs/) | [https://opencode.ai/docs/](https://opencode.ai/docs/) |
| [OpenCode 文档 · Web](https://opencode.ai/docs/cli/web/) | [https://opencode.ai/docs/cli/web/](https://opencode.ai/docs/cli/web/) |
| [OpenCode 文档 · 提供商](https://opencode.ai/docs/zh-cn/providers/) | [https://opencode.ai/docs/zh-cn/providers/](https://opencode.ai/docs/zh-cn/providers/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=smanx-opencode-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=smanx-opencode-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/smanx-opencode-docker-deploy?xy_from=smanx-opencode-docker-deploy)

*本文基于 [smanx/opencode:2.6.6](https://xuanyuan.cloud/r/smanx/opencode?xy_from=smanx-opencode-docker-deploy)，以 **2.6.6** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


