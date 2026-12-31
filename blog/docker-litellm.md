# Docker 部署 LiteLLM：轻松搭建 LLM 统一网关平台

![Docker 部署 LiteLLM：轻松搭建 LLM 统一网关平台](https://img.xuanyuan.cloud/docker/blog/litellm/litellm.webp)

*分类: Docker部署教程 | 标签: LiteLLM,Docker,轩辕镜像,LLM网关,OpenAI,私有化部署,部署教程 | 发布时间: 2026-12-29 14:58:05*

> LiteLLM 是一款面向开发者和团队的开源 LLM 网关，旨在用统一的 OpenAI 兼容接口接入 OpenAI、Anthropic、DeepSeek、Ollama 等 100+ 模型 API，并通过模型别名、路由与密钥管理简化多模型调用。本文将介绍如何通过 Docker Compose 部署 LiteLLM 与 PostgreSQL，搭建团队共用的模型入口，帮助开发者和运维团队集中管理 API 密钥、访问权限与调用成本，适合多模型应用开发、内部 AI 网关及用量核算等场景。

## LiteLLM 是什么

LiteLLM 是由 BerriAI 开源的大模型网关项目，用来把不同厂商的模型 API 统一成 OpenAI 兼容格式。项目同时提供 Python SDK 和 Proxy Server，本文部署的 `litellm/litellm` 镜像运行的是 Proxy Server，也就是一个对外提供 HTTP 接口的 LLM 网关。

与在业务代码里分别对接各家 SDK、各自维护模型名和密钥的做法不同，LiteLLM 把模型接入集中到一份配置文件里：业务侧只面对一个兼容 OpenAI 的接口地址和一个 API Key，切换模型、增加供应商、做负载均衡或失败回退都在网关层完成。

## LiteLLM 能做什么

- **统一 OpenAI 兼容接口**：对外提供与 OpenAI 一致的对话、响应和嵌入接口，现有 OpenAI SDK 或客户端改接口地址即可接入。
- **多模型接入与别名**：用一份配置管理 OpenAI、Azure、Anthropic、Bedrock、Gemini、DeepSeek、Ollama 等 100+ 模型 API，对客户端暴露自定义模型名。
- **路由、重试与降级**：同一个模型名可以挂多个后端，按权重或 RPM 分流，请求失败时自动重试或切换到备用部署。
- **虚拟密钥与预算控制**：配合 PostgreSQL 生成 Virtual Key，限制可用模型、请求速率与预算，按 Key、用户和团队统计花费。
- **管理后台与用量观测**：浏览器打开管理后台即可添加模型、创建 Key、查看请求与花费，并支持日志、追踪、缓存等回调。

## 为什么要使用 LiteLLM

同时使用多家模型时，业务代码里往往会出现几套 SDK、几套鉴权逻辑和几张散落的密钥表。换一家供应商要改代码、发版；想知道哪个项目花了多少钱，只能逐个平台对账；某个模型接口抖动时，应用侧也没有统一的重试和降级入口。

LiteLLM 把这些事情放到网关层处理：业务只对接一个地址，模型和供应商在配置里增删；每个项目发独立的 Virtual Key，额度和模型权限单独设置；调用量与花费集中记录，排查和核算都更方便。它适合同时接入多家模型的开发团队、需要给成员分发 Key 的内部平台，以及想把本地 Ollama 与云端 API 放在同一个入口后面的用户。如果只是单个脚本调用一个模型，直接用官方 SDK 即可，不必额外部署网关。

## 使用 Docker 部署 LiteLLM

LiteLLM 官方提供了 Docker 镜像，可以把代理服务直接跑在容器里。部署前需要准备 Docker 运行环境，以及至少一个模型提供商的 API Key；如果需要管理后台、虚拟密钥和用量统计，还需要一个 PostgreSQL 数据库，本文的 Compose 配置会一并启动。

接下来通过 Docker Compose 配置数据库、模型和密钥，完成服务启动、后台初始化与调用验证。

## 环境要求

| 项目     | 建议                                                |
| ------ | ------------------------------------------------- |
| 操作系统   | Linux（本文 Ubuntu 24.04 实测）                         |
| Docker | Docker Engine 与 Docker Compose V2                 |
| 内存     | 建议 2 GB 以上；同时运行 PostgreSQL 或增加 worker 时建议 4 GB 以上 |
| 磁盘     | 5 GB 以上（镜像、数据库与日志）                                |
| 端口     | 宿主机 4000 → 容器 4000                                |
| 数据库    | PostgreSQL 16（由 Compose 启动）                       |
| 网络     | 容器能访问模型提供商 API；使用本机 Ollama 时需能访问宿主机               |

确认 Docker 与 Compose 可用：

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=litellm-docker-deploy)。

## 拉取镜像

截至 2026-12-29，`litellm/litellm` 在 Docker Hub 上的最新稳定版为 **1.115.1**，同时维护 **1.108.x LTS** 分支。镜像标签较多，部署时按下面的规则选择：

| 标签                       | 当前指向                        | 说明      | 适用              |
| ------------------------ | --------------------------- | ------- | --------------- |
| `v1.115.1`               | 1.115.1（2026-12-25 发布）      | 最新稳定版   | 新部署，希望使用最新功能与修复 |
| `v1.108.35-lts`          | 1.108.35 LTS（2026-12-23 发布） | LTS 维护线 | 生产环境，希望减少升级频率   |
| `latest` / `main-stable` | 随上游更新                       | 浮动标签    | 仅用于临时测试，不写入生产配置 |

Docker Hub 同时提供带 `v` 前缀和不带前缀的同版本标签，例如 `v1.115.1` 与 `1.115.1`，两者指向同一次构建。本文统一使用带 `v` 前缀的标签。

从 v1.111.0 开始，官方标准镜像默认以非 root 用户 `nonroot`（UID/GID `65532:65532`）运行，挂载的配置文件和目录要保证该用户可读。LiteLLM 迭代较快，生产环境使用带版本号的标签，升级前查看对应版本的发布说明。

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=litellm-docker-deploy) 加速拉取：

```bash
docker pull docker.xuanyuan.run/litellm/litellm:v1.115.1
```

Ubuntu 24.04 实测输出：

```text
v1.115.1: Pulling from litellm/litellm
bff36ab62637: Pull complete
8daa8d8a1aa2: Pull complete
ae8919c8ae37: Pull complete
c8610f6b4aed: Pull complete
3efec12af7a4: Pull complete
c269237dec89: Pull complete
b905e2244f7c: Pull complete
c8471765c6b3: Pull complete
1b76d5c6a861: Pull complete
cb82e24f7fdd: Pull complete
cd4875fb9f5f: Pull complete
f0cc98f4130b: Pull complete
4f4fb700ef54: Pull complete
80f8a6a94e40: Pull complete
2e38665bb8d4: Pull complete
78ead7bd5abd: Pull complete
d46041a75f9a: Pull complete
71721d8969cd: Pull complete
11fe3396aaed: Pull complete
472b84057050: Pull complete
4f32004d9781: Pull complete
6b8952c495e0: Pull complete
7674a3bd7653: Pull complete
56015fbe818f: Pull complete
c55460f0c684: Pull complete
7bee0ae8bad4: Pull complete
c3221b81bd97: Pull complete
615adbc7244d: Pull complete
459ce0da1953: Pull complete
57839db5fb57: Pull complete
44136fa355b3: Download complete
e268f4564ba4: Download complete
b6e67d684c4c: Download complete
Digest: sha256:77a5829661ef3bcf03ba661ce9e59668ceaab6e1d1dc6dc52b14811209c43110
Status: Downloaded newer image for docker.xuanyuan.run/litellm/litellm:v1.115.1
docker.xuanyuan.run/litellm/litellm:v1.115.1
```

如果准备使用 LTS 版本，把标签换成 `v1.108.35-lts` 即可，后续 Compose 配置中的 `image` 也同步修改。

## Docker Compose 部署

Compose 会同时启动 LiteLLM 和 PostgreSQL。前者负责网关与后台，后者保存模型配置、虚拟密钥和用量记录。宿主机 **4000** 映射到容器 **4000**。

### 创建工作目录

```bash
sudo mkdir -p /www/wwwroot/litellm
sudo chown -R $USER:$USER /www/wwwroot/litellm
cd /www/wwwroot/litellm
```

目录中最终会有三个文件：

```text
/www/wwwroot/litellm/
├── compose.yaml
├── .env
└── config.yaml
```

### 生成 .env

下面的命令会在首次部署时生成数据库密码、代理主密钥和加密盐值。**这些值只生成一次**，后续重启和升级都要沿用同一个 `.env`；重复执行会换掉数据库密码，导致已有数据卷无法登录。

```bash
cat > .env <<EOF
POSTGRES_USER=litellm
POSTGRES_PASSWORD=$(openssl rand -hex 16)
POSTGRES_DB=litellm
LITELLM_MASTER_KEY=sk-$(openssl rand -hex 32)
LITELLM_SALT_KEY=sk-$(openssl rand -hex 32)
DEEPSEEK_API_KEY=sk-你的DeepSeek密钥
EOF
chmod 600 .env
```

各变量含义：

| 变量                                                    | 说明                                                      |
| ----------------------------------------------------- | ------------------------------------------------------- |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | PostgreSQL 的库名、用户和密码，Compose 中的数据库服务与 `DATABASE_URL` 共用 |
| `LITELLM_MASTER_KEY`                                  | 代理管理员主密钥，必须以 `sk-` 开头，用于管理 API 和首次登录后台                  |
| `LITELLM_SALT_KEY`                                    | 加密保存在数据库中的提供商 API Key；部署后不要更换，否则已存凭证无法解密                |
| `DEEPSEEK_API_KEY`                                    | 模型提供商的 API Key，按实际使用的厂商填写                               |

把 `DEEPSEEK_API_KEY` 换成你自己的密钥。如果同时使用 OpenAI，可以在文件末尾追加一行 `OPENAI_API_KEY=sk-...`，并在下一步的配置里取消对应注释。

### 写入 config.yaml

```bash
cat > config.yaml <<'EOF'
model_list:
  - model_name: deepseek-chat
    litellm_params:
      model: deepseek/deepseek-chat
      api_key: os.environ/DEEPSEEK_API_KEY

  # 需要时取消注释，并在 .env 中补充 OPENAI_API_KEY
  # - model_name: gpt-4o-mini
  #   litellm_params:
  #     model: openai/gpt-4o-mini
  #     api_key: os.environ/OPENAI_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/DATABASE_URL
EOF
chmod 644 config.yaml
```

`model_name` 是对外暴露的模型名，客户端请求时填这个值；`litellm_params.model` 是 LiteLLM 实际调用的提供商和模型。密钥通过 `os.environ/变量名` 从环境变量读取，不直接写进配置文件。

`chmod 644` 是为了让容器内的非 root 用户能够读取配置文件。不要把 `config.yaml` 设成只有当前用户可读的 `600`，否则容器启动时会读不到配置。

### 写入 compose.yaml

```bash
cat > compose.yaml <<'EOF'
services:
  litellm:
    image: docker.xuanyuan.run/litellm/litellm:v1.115.1
    container_name: litellm
    restart: unless-stopped
    ports:
      - "4000:4000"
    volumes:
      - ./config.yaml:/app/config.yaml:ro
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY}
      LITELLM_SALT_KEY: ${LITELLM_SALT_KEY}
      DATABASE_URL: postgresql://litellm:${POSTGRES_PASSWORD}@db:5432/litellm
      STORE_MODEL_IN_DB: "True"
      DEEPSEEK_API_KEY: ${DEEPSEEK_API_KEY}
    command: ["--config", "/app/config.yaml", "--port", "4000"]
    depends_on:
      db:
        condition: service_healthy

  db:
    image: docker.xuanyuan.run/library/postgres:16-alpine
    container_name: litellm-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  postgres_data:
EOF
```

`DATABASE_URL` 中的主机名 `db` 必须与 Compose 里的数据库服务名一致；如果要修改 `POSTGRES_USER` 或 `POSTGRES_DB`，连接串里的用户名和库名也要一起改。`STORE_MODEL_IN_DB` 允许在管理后台添加和修改模型。`depends_on` 配合数据库健康检查，让 LiteLLM 等到 PostgreSQL 就绪后再启动。


### 启动与验证

```bash
docker compose up -d
docker compose ps
docker compose logs -f litellm
```

如果宿主机上已有较多 Docker 网络，首次启动可能因默认地址池耗尽而无法创建 `litellm_default` 网络，先按常见问题 Q11 清理未使用的网络。

`docker compose up -d` 的实测输出：

```text
[+] up 3/3
 ✔ Network litellm_default Created
 ✔ Container litellm-db    Healthy
 ✔ Container litellm       Started
```

`docker compose ps` 中两个容器均为运行状态，数据库显示 `healthy`：

```text
NAME         IMAGE                                            COMMAND                  SERVICE   CREATED          STATUS                    PORTS
litellm      docker.xuanyuan.run/litellm/litellm:v1.115.1     "/app/docker-entrypo…"   litellm   31 seconds ago   Up 17 seconds             3000/tcp, 4001/tcp, 0.0.0.0:4000->4000/tcp, [::]:4000->4000/tcp
litellm-db   docker.xuanyuan.run/library/postgres:16-alpine   "docker-entrypoint.s…"   db        33 seconds ago   Up 29 seconds (healthy)   5432/tcp
```

容器内还暴露了 3000 与 4001 端口，但没有发布到宿主机；外部只通过 4000 访问网关。

首次启动时 LiteLLM 会先对 PostgreSQL 执行迁移。实测从容器启动到 `Application startup complete.` 约 1 分 20 秒，日志显示 286 个迁移依次应用，完成后加载 `deepseek-chat` 并启动 Uvicorn，等待出现 `Uvicorn running on http://0.0.0.0:4000` 后再做健康检查。关键行如下：

```text
litellm  | LiteLLM Proxy: Postgres connection budget per pod = 1 worker(s) x (writer connection_limit 8 + rust writer pool 2) = up to 10 connections
litellm  | 2026-12-29 06:33:09,982 - litellm_proxy_extras - INFO - Found 286 migrations at /app/.venv/lib/python3.13/site-packages/litellm_proxy_extras
litellm  | Applying migration `20250326162113_baseline`
...
litellm  | All migrations have been successfully applied.
litellm  | LiteLLM: Proxy initialized with Config, Set models:
litellm  |     deepseek-chat
litellm  | INFO:     Application startup complete.
litellm  | INFO:     Uvicorn running on http://0.0.0.0:4000 (Press CTRL+C to quit)
```

启动日志中还会出现 `trusted_proxy_ranges is not set` 与 `Destructive migration ... is waiting` 两条警告，分别对应登录限流来源识别和数据库迁移等待窗口；服务随后正常启动，说明见生产环境加固与常见问题 Q12。

检查进程存活与数据库连接：

```bash
curl http://127.0.0.1:4000/health/liveliness
curl http://127.0.0.1:4000/health/readiness
```

实测返回：

```text
"I'm alive!"
{"status":"healthy","db":"connected"}
```

两个接口分别确认进程存活和数据库连接正常。API 文档的 Health 分组也提供了同一个存活探针，路径写作 `/health/liveness`，与 `/health/liveliness` 等价。

![LiteLLM API 文档的 Health Liveliness 页面：可用 Test Request 检查网关存活](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-6.webp)

## 浏览器首次初始化

管理后台地址是 `http://服务器IP:4000/ui`，界面为中文。如果服务器在公网，建议先用安全组或防火墙限制来源，或者通过 SSH 隧道访问，初始化完成后再决定是否对外开放。

打开 `http://服务器IP:4000/` 会先进入 API 文档页，页面顶部提供 `LiteLLM Admin Panel on /ui` 入口，点击即可进入管理后台；右上角的 Authentication 用于选择请求鉴权方式。

![LiteLLM API 文档首页：顶部提供 Admin Panel on /ui 入口，Server 地址指向当前网关](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-1.webp)

以下步骤和截图来自 v1.115.1 的中文后台。

### 登录后台

打开 `http://服务器IP:4000/ui`，用户名填 `admin`，密码填 `.env` 中的 `LITELLM_MASTER_KEY` 完整值（含 `sk-` 前缀）。没有单独设置 `UI_PASSWORD` 时，LiteLLM 会把主密钥当作初始登录密码，登录框上方的 Default Credentials 提示也写明了这一点。

![LiteLLM 管理后台登录页：Default Credentials 提示用户名为 admin，密码为 LITELLM_MASTER_KEY](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-7.webp)

登录后进入「首页」，页面上方汇总费用、请求总数、Token 总数与平均每次请求成本，并提供「创建虚拟密钥」快捷入口。顶部横幅「已启用环境变量凭据登录」说明当前仍允许 `admin` 加主密钥登录，按后面的步骤关闭后该提示会消失。

![LiteLLM 管理后台首页：费用与请求统计、创建虚拟密钥入口，顶部提示已启用环境变量凭据登录](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-8.webp)

### 创建虚拟密钥

在首页点击「创建虚拟密钥」打开创建窗口，左侧「虚拟密钥」菜单用于查看已创建的 Key。窗口中需要填写：

- **密钥归属**：可选「自己」「服务账户」「其他用户」或「智能体」，个人使用保持默认的「自己」。
- **组织 / 团队 / 项目**：按需选择归属范围，不选表示不限定。
- **密钥详情**：填写必填的「密钥名称」，在「模型」中勾选该 Key 可以调用的模型，例如只选 `deepseek-chat`。弹窗下方还有预算、速率限制与过期时间等字段，按需填写。

创建完成后复制生成的 `sk-...`，完整 Key 只在创建时显示一次，关闭窗口后无法再次查看。

![LiteLLM 创建密钥窗口：密钥归属可选自己、服务账户、其他用户或智能体，密钥名称必填，模型决定该 Key 的可用范围](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-9.webp)

### 查看模型与 Playground 调试

左侧「模型管理」的「已部署模型」列表显示 `config.yaml` 中定义的模型。实测环境中可以看到 `deepseek-chat`，凭据一栏为「手动」，表示该模型来自配置文件的静态定义；表格同时给出模型的输入、输出单价。需要新增模型时可以点击右上角「+ 添加模型」填写提供商与 API Key，也可以继续编辑 `config.yaml` 后重启。

![LiteLLM 模型管理页面：已部署模型 deepseek-chat，凭据为手动，显示输入输出单价](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-11.webp)

左侧进入「Playground」，在底部输入框选择模型和路由（默认 `chat/completions`），输入内容后点击发送测试请求；右侧面板可在「调用链」与「代码」之间切换，查看每次回复的部署、路由、护栏、耗时和成本。首页的请求总数、成功率与平均延迟会随调用更新。

![LiteLLM Playground 页面：选择模型与 chat/completions 路由发送测试请求，右侧展示调用链与代码](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-10.webp)

实测时 `.env` 中的 `DEEPSEEK_API_KEY` 还是占位值，首页显示请求总数 2、失败 2、成功率 0.0%，Playground 也没有留下成功对话。换成真实密钥后执行 `docker compose up -d` 让新变量生效，再发送一次测试请求，确认能收到模型回复。

### 关闭环境变量登录

后台默认允许 `admin` 加主密钥登录，生产环境建议换成数据库里的个人管理员账号：

1. 进入「Internal Users」页面，点击「+ Invite User」，创建一个属于自己的管理员账号，全局角色选择 `proxy_admin`，打开邀请链接设置密码。该页面的中文名称与按钮在不同版本中可能略有差异。
2. 退出登录，用刚才创建的邮箱和密码重新登录，确认新账号可以正常进入后台。
3. 编辑 `config.yaml`，在 `general_settings` 下增加一行 `disable_env_credential_login: true`，然后执行 `docker compose restart litellm`。重启后 `admin` 加主密钥不能再登录后台，只能用数据库里的管理员账号登录；主密钥仍然可以作为 Bearer Token 调用 API。
4. 配置生效后刷新后台首页，顶部不再出现「已启用环境变量凭据登录」提示，说明环境变量登录已经关闭。

完成这一步后，日常管理使用个人管理员账号，业务调用使用 Virtual Key。

### 智能体与 MCP 服务器

后台左侧还有「智能体」和「MCP 服务器」两个独立菜单，用于给智能体分配虚拟密钥、接入外部工具，跑通模型调用并不需要先配置它们。实测环境中「智能体」列表为空，需要时再点击「+ 添加智能体」创建，认证方式可使用虚拟密钥或 JWT。

![LiteLLM 智能体页面：默认没有智能体，可按需添加并选择虚拟密钥或 JWT 认证](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-12.webp)

「MCP 服务器」页面列出已登记的 MCP 服务，实测默认有 1 个名为 `artifacts` 的 HTTP 服务，状态为 Healthy。没有接入外部工具的需求时保持默认即可。

![LiteLLM MCP 服务器页面：默认登记 1 个 artifacts HTTP 服务，状态 Healthy](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-13.webp)

## 客户端接入与调用验证

LiteLLM 对外是 OpenAI 兼容接口，业务侧只需要 `base_url` 和 Key。下面的示例假设 `.env` 中已填入真实的 `DEEPSEEK_API_KEY`，并在后台创建了可以调用 `deepseek-chat` 的 Virtual Key。

用 curl 调用：

```bash
curl http://服务器IP:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-你的VirtualKey" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [
      {"role": "user", "content": "用一句话介绍 LiteLLM"}
    ]
  }'
```

用 OpenAI Python SDK 调用：

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-你的VirtualKey",
    base_url="http://服务器IP:4000/v1"
)

response = client.chat.completions.create(
    model="deepseek-chat",
    messages=[{"role": "user", "content": "你好"}]
)
print(response.choices[0].message.content)
```

### 在 API 文档中调试

浏览器打开 `http://服务器IP:4000/`，在左侧选择「chat/completions」，页面会给出 curl 与 Python 请求示例；右侧选择语言后点击「Test Request」可以直接发起测试请求。实测环境中该页面返回 HTTP `200` 与 `Successful Response`，表示请求到达了网关；模型是否返回内容，还取决于上游密钥是否有效。

![LiteLLM Chat Completion 页面：POST /chat/completions 路由的请求示例与 Test Request 返回 200](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-2.webp)

LiteLLM 同时提供多种兼容路由。常用的 OpenAI 兼容路径是 `/v1/chat/completions`，OpenAI SDK 默认使用的就是这一条：

![LiteLLM Chat Completion 页面：POST /v1/chat/completions 路由，与 OpenAI SDK 默认路径一致](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-3.webp)

需要兼容 Azure OpenAI 风格的客户端，可以使用把模型名放在路径里的 `/openai/deployments/{model}/chat/completions`：

![LiteLLM Chat Completion 页面：POST /openai/deployments/{model}/chat/completions 路由，模型名放在路径参数中](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-4.webp)

旧版引擎路径 `/engines/{model}/chat/completions` 也保留，用于只认这种格式的客户端：

![LiteLLM Chat Completion 页面：POST /engines/{model}/chat/completions 路由，兼容旧版引擎路径](https://img.xuanyuan.cloud/docker/blog/litellm/litellm-5.webp)

业务接入优先使用 `/v1/chat/completions` 或 SDK 默认路径；只有已有客户端固定使用 Azure 或旧版引擎路径时，才需要选择后面两种路由。服务启用鉴权后，在文档页发起请求前要先在右上角选择认证方式并填入 Key。

常见客户端的填写方式：

| 客户端 | base_url / 地址 | API Key |
|--------|------------------|---------|
| OpenAI Python SDK | `http://服务器IP:4000/v1` | Virtual Key |
| OpenAI JS SDK | `http://服务器IP:4000/v1` | Virtual Key |
| LangChain `ChatOpenAI` | `openai_api_base="http://服务器IP:4000/v1"` | Virtual Key |
| Cursor / Continue 等 | `http://服务器IP:4000/v1` | Virtual Key |
| curl | `http://服务器IP:4000/v1/chat/completions` | `Authorization: Bearer sk-...` |

需要流式输出时，在请求体里加 `"stream": true`。

## 生产环境加固

- **限制访问来源**：不要将 4000 端口直接暴露到公网。可以把 Compose 的端口改成 `127.0.0.1:4000:4000`，再用 Nginx 或 Caddy 提供 HTTPS；也可以只在安全组中放行内网网段。
- **设置代理来源范围**：启动日志中的 `trusted_proxy_ranges is not set` 警告说明后台登录限流只能按来源地址加用户名统计。LiteLLM 直接对外时，在 `config.yaml` 的 `general_settings` 中加 `trusted_proxy_ranges: []`；前面有 Nginx 或负载均衡时填其网段，例如 `trusted_proxy_ranges: ["10.0.0.0/8"]`，让限流能按真实客户端地址生效。
- **分层使用密钥**：`LITELLM_MASTER_KEY` 只留在管理员手里，业务方一律使用 Virtual Key，并按项目设置可用模型和预算。
- **备份 .env 与数据库**：`.env` 中的 `LITELLM_SALT_KEY` 一旦丢失或更换，数据库里保存的提供商密钥将无法解密。定期备份 `.env` 和 PostgreSQL 数据卷。
- **按并发调整 worker**：需要提高并发时，在 Compose 的 `command` 中追加 `"--num_workers", "4"`，并同步评估 PostgreSQL 连接数和内存占用。实测启动日志给出的预算是 1 个 worker 最多 10 个数据库连接（writer 连接上限 8 加 rust writer 连接池 2），增加到 4 个 worker 时约为 40 个连接。多实例部署或更高并发时，再接入 Redis 共享限流与缓存状态。

备份数据库示例：

```bash
cd /www/wwwroot/litellm
docker compose exec -T db pg_dump -U litellm litellm > backup-$(date +%F).sql
```

## 备选：docker run 快速体验

没有数据库时，LiteLLM 仍然可以读取 `config.yaml` 提供模型代理，适合临时测试或单机个人使用。此时没有完整的后台、Virtual Key 和预算控制，请求直接用主密钥认证。

创建配置目录与 `config.yaml`。这里单独使用 `litellm-run` 目录，避免覆盖 Compose 部署的配置文件：

```bash
sudo mkdir -p /www/wwwroot/litellm-run
cd /www/wwwroot/litellm-run
cat > config.yaml <<'EOF'
model_list:
  - model_name: deepseek-chat
    litellm_params:
      model: deepseek/deepseek-chat
      api_key: os.environ/DEEPSEEK_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
EOF
chmod 644 config.yaml
```

在当前终端导出密钥并启动容器。重新执行这段导出命令会生成新的主密钥，用旧密钥发起的请求会返回 401。如果宿主机上已经运行了 Compose 部署，容器名 `litellm` 和 4000 端口都被占用，先执行 `docker compose down`，或把下面的 `--name` 和端口改成其他值：

```bash
export LITELLM_MASTER_KEY="sk-$(openssl rand -hex 32)"
export DEEPSEEK_API_KEY="sk-你的DeepSeek密钥"

docker run -d \
  --name litellm \
  --restart unless-stopped \
  -p 4000:4000 \
  -v /www/wwwroot/litellm-run/config.yaml:/app/config.yaml:ro \
  -e LITELLM_MASTER_KEY \
  -e DEEPSEEK_API_KEY \
  -e TZ=Asia/Shanghai \
  docker.xuanyuan.run/litellm/litellm:v1.115.1 \
  --config /app/config.yaml --port 4000
```

验证并调用：

```bash
docker logs -f litellm
curl http://127.0.0.1:4000/health/liveliness
curl http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

无数据库模式下，携带 Virtual Key 的请求会返回 `No connected db.`，预算限制也不会生效；需要管理后台、虚拟密钥和用量统计时，回到前面的 Docker Compose 部署。


## 升级与迁移

升级镜像时修改 `compose.yaml` 中的 `image` 标签，然后重新拉取并重建容器：

```bash
cd /www/wwwroot/litellm
docker compose pull litellm
docker compose up -d
docker compose logs -f litellm
```

LiteLLM 启动时会自动执行数据库迁移，升级前建议先执行前面的 `pg_dump` 备份。数据保存在 `postgres_data` 卷中，只重建容器不会丢失后台保存的模型、Virtual Key 与用量记录。

从无数据库的单容器迁移到 Compose 时，把原来的 `config.yaml` 和模型密钥放进 Compose 目录，在 `.env` 中补上 `POSTGRES_PASSWORD`、`LITELLM_MASTER_KEY` 和 `LITELLM_SALT_KEY`；`DATABASE_URL` 由 `compose.yaml` 按数据库密码拼接，不需要写进 `.env`。启动后，后台保存的模型、虚拟密钥与用量记录由数据库接管，原来的 `docker run` 容器可以停止后删除。

停止与清理：

```bash
# 停止并删除容器，保留数据库卷
docker compose down

# 连同数据库卷一起删除，慎用
docker compose down -v
```

## 常见问题 FAQ

**Q1：拉取镜像很慢或超时？**

先确认命令中的镜像坐标 `docker.xuanyuan.run/litellm/litellm:v1.115.1` 与标签拼写无误，再用 `df -h` 查看磁盘余量。单独执行 `docker pull` 重试，排除网络抖动后再运行 `docker compose up -d`。

**Q2：容器启动后日志报找不到 `/app/config.yaml` 或权限不足？**

确认 `config.yaml` 已放在 `/www/wwwroot/litellm` 并与 `compose.yaml` 同级，且权限为 `644`。v1.111.0 之后的镜像默认以 UID `65532` 的非 root 用户运行，权限为 `600` 的文件容器读不到。`docker compose logs litellm` 中会给出具体的文件路径和错误。

**Q3：`/ui` 打不开、返回 404 或提示需要数据库？**

管理后台需要同时满足三个条件：配置了 `LITELLM_MASTER_KEY`、配置了可用的 `DATABASE_URL`、启用了 `STORE_MODEL_IN_DB`。按本文的 Compose 配置启动即可满足。如果仍返回 404，确认镜像标签为 `v1.115.1`，并查看 `docker compose logs litellm` 的启动日志。

**Q4：登录后台提示 `Invalid credentials` 或 API 返回 401？**

后台初始登录的用户名是 `admin`，密码是 `LITELLM_MASTER_KEY` 的完整值，包含 `sk-` 前缀。如果已经设置了 `disable_env_credential_login: true`，环境变量登录会被拒绝，改用创建的 `proxy_admin` 邮箱和密码。API 调用需要在请求头带 `Authorization: Bearer sk-...`，并确认 Key 没有多余空格或换行。

**Q5：创建 Virtual Key 或请求时提示 `No connected db.`？**

当前使用的是不带数据库的单容器模式。Virtual Key、预算和用量统计都依赖 PostgreSQL，改用 Docker Compose 部署并检查 `/health/readiness` 返回的 `db` 字段是否为 `connected`。

**Q6：`/health/readiness` 返回 503 或 `db` 为 `disconnected`？**

先执行 `docker compose ps` 看数据库容器是否健康，再执行 `docker compose logs db` 查看启动报错。常见原因是 `.env` 被重复生成导致密码变化，或者 `DATABASE_URL` 中的主机名不是 `db`。确认 `DATABASE_URL` 带有密码；镜像内置的 PgBouncer 不接受空密码。

**Q7：容器里的 LiteLLM 访问不到宿主机上的 Ollama？**

在 Compose 的 `litellm` 服务中增加 `extra_hosts: ["host.docker.internal:host-gateway"]`，然后把 Ollama 模型的 `api_base` 写成 `http://host.docker.internal:11434`。同时确认 Ollama 监听的是 `0.0.0.0:11434`，而不是只监听 `127.0.0.1`。使用 Docker 默认网桥时，也可以直接写 `http://172.17.0.1:11434`。

**Q8：为什么不能直接用 `latest`？**

`latest` 和 `main-stable` 会随上游发布变化，今天拉到的版本和下周拉到的版本可能不同，配置项、数据库迁移和界面都可能跟着变。教程和 Compose 使用 `v1.115.1` 这样的具体版本标签，升级时再显式改标签并核对发布说明。希望长期少升级，可以使用 `v1.108.35-lts`。

**Q9：如何修改宿主机访问端口？**

把 `compose.yaml` 中的 `"4000:4000"` 改成需要的端口，例如 `"14000:4000"`，然后执行 `docker compose up -d`。容器内 LiteLLM 仍监听 4000，后台地址相应改为 `http://服务器IP:14000/ui`。

**Q10：升级或误删 `.env` 后，后台里保存的模型密钥无法使用？**

`LITELLM_SALT_KEY` 用于加密数据库中的提供商密钥，部署后不能更换。如果盐值变化，之前通过后台保存的 Key 将无法解密，需要在后台重新填写。升级和迁移前备份 `.env` 可以避免这个问题。

**Q11：`docker compose up -d` 报 `all predefined address pools have been fully subnetted`？**

这是 Docker 的桥接网络地址池耗尽，不是 LiteLLM 配置问题。宿主机上创建过的 Docker 网络较多时，默认地址池分配不出新的子网，Compose 无法创建 `litellm_default` 网络。本次实测的宿主机已有 30 多个 Docker 网络，执行清理后删除了 29 个未使用网络，再次启动即成功创建 `litellm_default`。

先查看现有网络数量：

```bash
docker network ls
```

如果其中有大量已停止项目的残留网络，可以清理未被容器使用的网络，然后重试：

```bash
docker network prune
cd /www/wwwroot/litellm
docker compose up -d
```

`docker network prune` 只删除当前没有容器使用的网络，不会删除正在运行的容器。如果清理后仍报同样的错误，说明需要扩大 Docker 的默认地址池。编辑 `/etc/docker/daemon.json` 前先查看现有内容，保留其中的镜像加速、日志驱动等配置，只追加 `default-address-pools`：

```bash
sudo cat /etc/docker/daemon.json
```

下面的脚本会读取已有 JSON 并合并地址池配置，不会覆盖其他字段。`10.200.0.0/16` 与 `10.201.0.0/16` 各划分 256 个 `/24` 子网；如果宿主机或内网已占用这两个网段，换成其他未使用的私有网段。

```bash
sudo python3 - <<'PY'
import json

path = "/etc/docker/daemon.json"
try:
    with open(path) as f:
        cfg = json.load(f)
except FileNotFoundError:
    cfg = {}

cfg["default-address-pools"] = [
    {"base": "10.200.0.0/16", "size": 24},
    {"base": "10.201.0.0/16", "size": 24},
]

with open(path, "w") as f:
    json.dump(cfg, f, indent=2)
PY
sudo systemctl restart docker
```

重启 Docker 会短暂停止宿主机上的容器，设置了 `restart` 策略的容器会随后自动启动。重启完成后回到 `/www/wwwroot/litellm` 再次执行 `docker compose up -d`。

**Q12：启动日志出现 `Destructive migration ... is waiting` 是什么意思？**

从日志看，LiteLLM 对破坏性数据库迁移设置了等待窗口，需要等所有 worker 都报告已处于同一最新迁移后再执行。本次实测日志中出现 `Destructive migration 20261210013000_restore_daily_team_spend_key is waiting`，随后服务正常启动，`/health/readiness` 返回 `healthy`。看到该提示不必中断启动；如果长时间没有消失，或者正在跨版本升级，先备份数据库并查看对应版本的发布说明，不要手动修改迁移记录表。

## 命令速查

| 操作 | 命令 |
|------|------|
| 拉取镜像 | `docker pull docker.xuanyuan.run/litellm/litellm:v1.115.1` |
| 启动 Compose | `cd /www/wwwroot/litellm && docker compose up -d` |
| 查看状态 | `docker compose ps` |
| 查看日志 | `docker compose logs -f litellm` |
| 存活检查 | `curl http://127.0.0.1:4000/health/liveliness` |
| 就绪检查 | `curl http://127.0.0.1:4000/health/readiness` |
| 管理后台 | `http://服务器IP:4000/ui` |
| API 文档 | `http://服务器IP:4000/` |
| 备份数据库 | `docker compose exec -T db pg_dump -U litellm litellm > backup-$(date +%F).sql` |
| 升级镜像 | `docker compose pull litellm && docker compose up -d` |
| 停止服务 | `docker compose down` |

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [litellm/litellm 镜像页](https://xuanyuan.cloud/zh/r/litellm/litellm?xy_from=litellm-docker-deploy) | [https://xuanyuan.cloud/zh/r/litellm/litellm](https://xuanyuan.cloud/zh/r/litellm/litellm?xy_from=litellm-docker-deploy) |
| [litellm/litellm 概览](https://xuanyuan.cloud/r/litellm/litellm?xy_from=litellm-docker-deploy) | [https://xuanyuan.cloud/r/litellm/litellm](https://xuanyuan.cloud/r/litellm/litellm?xy_from=litellm-docker-deploy) |
| [litellm/litellm 标签列表](https://xuanyuan.cloud/r/litellm/litellm/tags?xy_from=litellm-docker-deploy) | [https://xuanyuan.cloud/r/litellm/litellm/tags](https://xuanyuan.cloud/r/litellm/litellm/tags?xy_from=litellm-docker-deploy) |
| [GitHub · BerriAI/litellm](https://github.com/BerriAI/litellm) | [https://github.com/BerriAI/litellm](https://github.com/BerriAI/litellm) |
| [Docker Hub · litellm/litellm](https://hub.docker.com/r/litellm/litellm) | [https://hub.docker.com/r/litellm/litellm](https://hub.docker.com/r/litellm/litellm) |
| [LiteLLM 官方文档](https://docs.litellm.ai/) | [https://docs.litellm.ai/](https://docs.litellm.ai/) |
| [LiteLLM Docker 快速开始](https://docs.litellm.ai/docs/proxy/docker_quick_start) | [https://docs.litellm.ai/docs/proxy/docker_quick_start](https://docs.litellm.ai/docs/proxy/docker_quick_start) |
| [LiteLLM 配置参考](https://docs.litellm.ai/docs/proxy/configs) | [https://docs.litellm.ai/docs/proxy/configs](https://docs.litellm.ai/docs/proxy/configs) |
| [LiteLLM Admin UI](https://docs.litellm.ai/docs/proxy/ui) | [https://docs.litellm.ai/docs/proxy/ui](https://docs.litellm.ai/docs/proxy/ui) |
| [LiteLLM Virtual Keys](https://docs.litellm.ai/docs/proxy/virtual_keys) | [https://docs.litellm.ai/docs/proxy/virtual_keys](https://docs.litellm.ai/docs/proxy/virtual_keys) |
| [LiteLLM 生产部署建议](https://docs.litellm.ai/docs/proxy/prod) | [https://docs.litellm.ai/docs/proxy/prod](https://docs.litellm.ai/docs/proxy/prod) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=litellm-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=litellm-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/docker-litellm?xy_from=litellm-docker-deploy)

*本文基于 [litellm/litellm:v1.115.1](https://xuanyuan.cloud/zh/r/litellm/litellm?xy_from=litellm-docker-deploy)，实测版本 **v1.115.1**，测试平台 **Ubuntu 24.04** Linux。*


