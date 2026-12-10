# Docker 部署股票智能分析系统：轻松搭建LLM驱动的A/H/美股智能分析平台

![Docker 部署股票智能分析系统：轻松搭建LLM驱动的A/H/美股智能分析平台](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis.webp)

*分类: Docker部署教程 | 标签: 股票智能分析系统,daily_stock_analysis,Docker,轩辕镜像,自选股,决策仪表盘,私有化部署,部署教程 | 发布时间: 2026-11-24 10:44:29*

> 股票智能分析系统是一款面向自选股的开源分析工具，旨在把行情、新闻和技术指标收成一份决策报告，并在网页工作台里查看、追问和回测。本文将介绍如何通过 Docker Compose 部署股票智能分析系统，搭建自选股分析服务，帮助个人在自己的服务器上查看报告，适合家用 NAS、云服务器，以及希望把分析留在本机的场景。

## 股票智能分析系统是什么

股票智能分析系统（daily_stock_analysis）是 ZhuLinsen 维护的开源项目，用大模型给自选股生成决策报告。它覆盖 A 股、港股、美股、日股、韩股、台股和 ETF，把行情、新闻和技术指标收成一份可在网页里查看的结果，也可以推送到企业微信、飞书、Telegram、Discord、Slack 或邮箱。

和只在行情软件里翻报价不同，分析结论和历史报告留在你自己的服务器上。换一台电脑，打开同一个地址还能看到。

## 股票智能分析系统能做什么

- **决策报告**：给出结论、评分、趋势、买卖点位、风险警报、催化因素和操作检查清单。
- **多市场数据**：汇总行情、K 线、技术指标、新闻、公告和基本面，覆盖上述股票市场与 ETF。
- **网页工作台**：在浏览器里改配置、手动分析、看历史报告、做回测和持仓管理。
- **策略问股**：用均线、缠论、波浪、趋势、热点等内置策略做多轮追问。
- **定时与推送**：按设定时间跑分析，并把结果发到已配置的消息渠道。

## 为什么要使用股票智能分析系统

自选股一多，报价、公告和新闻散在不同网站里，收盘后还要自己把结论记下来。

股票智能分析系统把一次分析留在本机目录。适合已经在用 Docker 的 NAS 或云服务器，也适合想先在网页里看结果、再按需推到群里的人。

报告只供学习研究，不构成投资建议。

## 使用 Docker 部署股票智能分析系统

用 Docker 跑股票智能分析系统，不必在宿主机单独安装 Python 依赖和前端构建工具。部署前准备好 Docker，并准备一个大模型密钥和自选股代码。

接下来用 Docker Compose 写入配置，启动网页服务，再在浏览器里打开工作台。

## 环境要求

本文使用 **`zhulinsen/daily_stock_analysis:v3.35.0`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。该标签发布于 2026-11-16。镜像提供 **linux/amd64** 与 **linux/arm64**，Docker Hub 上 amd64 约 **585 MB**，arm64 约 **573 MB**，基于 **Python 3.11**。`v3.35.0` 修复了 ARM64 上 OpenBLAS 非法指令崩溃，ARM 机器使用这一标签。

容器内网页听 **8000**。本文把宿主机 **8000** 映到容器 **8000**。宿主机 **8000** 已被占用时，只改左侧，例如 `18000:8000`。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/daily-stock-analysis`）；macOS 换成 `~/docker/daily-stock-analysis` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** |
| 内存 | 完整分析建议不少于 **1 GB**；**512 MB** 只适合打开页面、单只股票、低并发 |
| 磁盘 | 镜像约 **585 MB**（amd64），另加 `data`、`logs`、`reports` |
| 端口 | **8000→8000**（网页与 API） |
| 工作目录 | `/www/wwwroot/daily-stock-analysis` |
| 配置 | 至少一项模型密钥，以及 `STOCK_LIST` |
| 账号 | 默认不启用网页登录 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=daily-stock-analysis-docker-deploy)。

## 标签怎么选

新安装使用 **`v3.35.0`**。不要把 `latest` 或 `sha-` 开头的提交标签写进 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`v3.35.0`** | 2026-11-16 的发行标签 | **是** |
| `v3.34.0` 及更早 | 更早发行版 | 否 |
| `latest` | 浮动到当前发行版 | 否 |
| `sha-` 开头 | 某次提交的构建，不是发行标签 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis/tags?xy_from=daily-stock-analysis-docker-deploy)。发布说明见 [v3.35.0](https://github.com/ZhuLinsen/daily_stock_analysis/releases/tag/v3.35.0)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=daily-stock-analysis-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0
```

Ubuntu 24.04 上拉取完成：

```text
v3.35.0: Pulling from zhulinsen/daily_stock_analysis
f299daadc43c: Pull complete
ad4f4ab10f7a: Pull complete
cb641ed601cc: Pull complete
5a0f61e409c4: Pull complete
35c9163bf2ba: Pull complete
4855ce9685bd: Pull complete
69a70fec71c8: Pull complete
b65e1ed5b057: Pull complete
4ab03984e59c: Pull complete
fd82f6d1cca8: Pull complete
b757f0804dec: Pull complete
793e0b70a696: Pull complete
ff4136d0abd2: Pull complete
d0d123cf3125: Pull complete
61b99f931816: Pull complete
7796acba2e3d: Pull complete
ed89d2d8d0f9: Pull complete
f4eacbced5f7: Pull complete
91952a81632a: Pull complete
e15e15a9be9b: Pull complete
dd051e1b8c92: Pull complete
44136fa355b3: Download complete
7cad8ffa79db: Download complete
Digest: sha256:0a62ca6e930a9c8fdac447d4306a9210166ca4b3eb8896b3a31f457361cf0d95
Status: Downloaded newer image for docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0
docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=daily-stock-analysis-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/daily-stock-analysis`**。macOS 用 **`~/docker/daily-stock-analysis`**。

本文只启动网页服务。镜像默认命令是定时任务，不打开网页，所以 Compose 的 `command` 改成 `--serve-only`。不要把宿主机 `.env` 挂进容器里的 `.env` 文件，保存配置时会报 `Device or resource busy`。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `data/` | `/app/data` | 数据库与运行时数据 |
| `logs/` | `/app/logs` | 日志 |
| `reports/` | `/app/reports` | 生成的报告 |

这三个目录由入口脚本交给容器内用户 `dsa`（UID/GID **1000**）。启动日志里的 `Permission denied` 见下面「启动」。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/daily-stock-analysis/data 
  /www/wwwroot/daily-stock-analysis/logs 
  /www/wwwroot/daily-stock-analysis/reports
```

macOS：

```bash
mkdir -p ~/docker/daily-stock-analysis/data 
  ~/docker/daily-stock-analysis/logs 
  ~/docker/daily-stock-analysis/reports
```

### 2. 写入 .env

至少填写一个模型密钥。下面用 DeepSeek：只填 `DEEPSEEK_API_KEY` 时，默认模型是 `deepseek-v4-flash`。密钥换成你自己的。自选股用英文逗号分隔，示例是贵州茅台、宁德时代、比亚迪。

定时分析先保持关闭。网页登录也先保持关闭。推送不是打开网页的前提；需要发到群里时，再取消对应行的注释并填入地址。

```bash
cd /www/wwwroot/daily-stock-analysis
cat > .env <<'EOF'
STOCK_LIST=600519,300750,002594

DEEPSEEK_API_KEY=替换成你的密钥

SCHEDULE_ENABLED=false
SCHEDULE_TIME=18:00

ADMIN_AUTH_ENABLED=false

DATABASE_PATH=/app/data/stock_analysis.db

# WECHAT_WEBHOOK_URL=https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=你的key
# FEISHU_WEBHOOK_URL=https://open.feishu.cn/open-apis/bot/v2/hook/你的key
EOF
chmod 600 .env
```

Gemini、Claude、OpenAI 兼容接口或其他平台，换成对应的密钥变量即可，名称见 [`.env.example`](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/.env.example)。不要把这份 `.env` 提交到公开仓库。

### 3. 写入 compose.yaml

`8000:8000` 表示宿主机 **8000** 对应容器内 **8000**。内存上限 **1 GB** 与上游 Compose 一致；完整分析建议不少于这个数。

```bash
cd /www/wwwroot/daily-stock-analysis
cat > compose.yaml <<'EOF'
services:
  daily-stock-analysis:
    image: docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0
    container_name: daily-stock-analysis
    restart: unless-stopped
    command: ["python", "main.py", "--serve-only", "--host", "0.0.0.0", "--port", "8000"]
    env_file:
      - .env
    environment:
      TZ: Asia/Shanghai
      WEBUI_HOST: 0.0.0.0
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
      - ./reports:/app/reports
    ports:
      - "8000:8000"
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
EOF
```

| 配置 | 说明 |
|------|------|
| `image` | 固定 `v3.35.0` |
| `command` | 只启动网页和 API，启动时不立刻分析 |
| `env_file` | 把 `.env` 注入为进程环境变量，不是单文件挂载 |
| `./data`、`./logs`、`./reports` | 数据库、日志、报告 |
| `8000:8000` | 网页入口 |
| `memory: 1G` | 容器内存上限 |

多只股票再加上大盘复盘、新闻或图片报告时，把内存上限调到 **2 GB** 以上。不要再挂 `./strategies:/app/strategies`。宿主机若是空目录，会盖住镜像里自带的策略文件。

### 4. 启动

```bash
cd /www/wwwroot/daily-stock-analysis
docker compose up -d
docker compose ps
docker compose logs --tail 80 daily-stock-analysis
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network daily-stock-analysis_default Created
 ✔ Container daily-stock-analysis       Started

NAME                   IMAGE                                                        COMMAND                  SERVICE                CREATED          STATUS                            PORTS
daily-stock-analysis   docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0   "/usr/local/bin/dock…"   daily-stock-analysis   11 seconds ago   Up 5 seconds (health: starting)   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
```

这时健康状态还是 `starting`。日志关键行如下。开头四行是写入探测失败，随后进程继续初始化：

```text
sh: 3: cannot create /app/data/.dsa-write-check.11: Permission denied
sh: 3: cannot create /app/logs/.dsa-write-check.27: Permission denied
sh: 3: cannot create /app/reports/.dsa-write-check.43: Permission denied
sh: 3: cannot create /home/dsa/.longbridge/.dsa-write-check.59: Permission denied
2026-11-24 09:52:15 | INFO     | root | src/logging_config.py:188 | 日志系统初始化完成，日志目录: logs
2026-11-24 09:52:15 | INFO     | __main__ | main.py:1735 | A股自选股智能分析系统 启动
2026-11-24 09:52:15 | WARNING  | __main__ | main.py:1741 | 未配置 Tushare Token，将使用其他数据源
2026-11-24 09:52:15 | WARNING  | __main__ | main.py:1741 | 未配置搜索引擎能力 (Bocha/MiniMax/Tavily/Brave/SerpAPI/SearXNG)，新闻搜索功能将不可用
2026-11-24 09:52:15 | WARNING  | __main__ | main.py:1741 | 未配置通知渠道，将不发送推送通知
2026-11-24 09:52:15 | WARNING  | __main__ | main.py:133 | WEBUI_HOST=0.0.0.0 binds the Web UI to a public interface while ADMIN_AUTH_ENABLED=false. Keep this service behind a trusted network boundary or enable admin authentication before exposing it.
2026-11-24 09:52:15 | INFO     | src.webui_frontend | src/webui_frontend.py:314 | 检测到可直接复用的前端静态产物，跳过运行时自动构建: /app/static/index.html
```

这四行 `Permission denied` 是入口脚本探测目录时打出的，出现在改属主之前。后面已经有「日志系统初始化完成」和「A股自选股智能分析系统 启动」，不用再 `chown`。未配置 Tushare、搜索引擎和通知渠道不影响打开网页：没配搜索密钥时不做新闻搜索，没配 Webhook 时不推送。

日志已经打出之后，端口仍可能暂时拒绝连接。立刻探测会得到 `Connection reset by peer`。再执行：

```bash
curl -sS -D - http://127.0.0.1:8000/api/health
```

本次在 09:53:05 得到 **200**：

```text
HTTP/1.1 200 OK
date: Tue, 24 Nov 2026 01:53:05 GMT
server: uvicorn
content-length: 56
content-type: application/json
vary: Origin

{"status":"ok","timestamp":"2026-11-24T09:53:05.357429"}
```

看到 `"status":"ok"` 后再打开浏览器。

## 浏览器访问

浏览器访问：

```text
http://服务器IP:8000
```

把 `服务器IP` 换成你的主机地址。本机调试用 `http://127.0.0.1:8000`。接口文档在同一地址的 `/docs`。

`ADMIN_AUTH_ENABLED=false` 时直接进入工作台，没有登录页。启动日志会警告网页绑在 `0.0.0.0` 且未开启登录。只放在可信内网。要对公网开放，先把 `ADMIN_AUTH_ENABLED` 改为 `true`，再执行 `docker compose up -d`。首次打开时在页面设置密码，之后在「系统设置 > 修改密码」里更改。

左侧有「首页」「问股」「选股」「持仓」「AI 建议」「回测」「告警」「数据中心」「用量」「设置」和「主题」。本次没有点「分析」，历史记录、回测结果和用量都还是 0。先看「设置」，确认密钥和自选股已经被读到。

### 1. 确认系统设置

打开「设置」里的「基础设置」。「首次启动配置检查」的结果是「基础配置已满足最小可用分析」。

LLM 主渠道为已配置，页面写着 `legacy provider: deepseek/deepseek-v4-flash`。Agent 渠道为已就绪，未单独配置时继承这个主渠道。自选股已配置 **3** 只。通知渠道显示为可选。数据库路径为 `/app/data/stock_analysis.db`。

![股票智能分析系统设置页：基础配置已满足最小可用分析，主渠道为 deepseek-v4-flash，自选股 3 只](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-10.webp)

### 2. 首页

回到「首页」。搜索框占位是「输入股票代码或名称，如 600519、贵州茅台、AAPL」。这行是示例，不是已经写入的自选股。旁边是「策略」「服务器默认」，「推送通知」默认勾着，然后是「大盘复盘」和「分析」。

没填 Webhook 时，勾着「推送通知」也不会发出去，对应启动日志里的「未配置通知渠道，将不发送推送通知」。

「历史」写着「暂无个股记录」，下面一行是「完成首次分析后，这里将按股票显示最新分析记录。」中间卡片标题是「开始分析」，说明是「输入股票代码进行分析，或从左侧选择历史报告查看。」

![股票智能分析系统首页：历史页暂无个股记录，中间卡片为开始分析](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-1.webp)

要出报告，在搜索框输入代码后点「分析」。本次实测停在这一步，没有等待报告生成。

### 3. 问股

「问股」左侧「历史对话」是「暂无历史对话」。右侧说明可以输入「分析 600519」或「茅台现在能买吗」。策略默认勾着「默认多头趋势」。输入框示例是「分析 600519 / 茅台现在适合买入吗？」，并提示当前讨论对象尚未确认。

![股票智能分析系统问股页：暂无历史对话，默认多头趋势已勾选](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-2.webp)

### 4. 选股

「选股」顶部提示「选股未开启」，右边是「开启选股」。运行选股的市场是「A 股」，自定义策略 ID 显示 `dual_low`，返回数量是 **3**。下方是「暂无历史选股记录」。

![股票智能分析系统选股页：选股未开启，策略 ID 为 dual_low，返回数量 3](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-3.webp)

### 5. 持仓

「持仓」页面上方提示还没有可用账户，要先创建账户再录入交易或导入 CSV。新建账户的占位是名称 `Demo`、货币 `CNY`、市场「A股 (cn)」。总权益、总市值、总现金都是 `CNY 0.00`。

![股票智能分析系统持仓页：尚无账户，新建账户占位为 Demo，总权益 CNY 0.00](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-4.webp)

### 6. AI 建议

「AI 建议」里能看到「暂无已复盘样本」「暂无决策信号」和「共 0 条信号」。页面写着：完成一次普通个股分析后，系统会从报告中沉淀可咨询的结构化建议。

![股票智能分析系统 AI 建议页：暂无已复盘样本，暂无决策信号，共 0 条信号](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-5.webp)

### 7. 回测

「回测」左侧是「暂无指标」，右侧是「暂无结果」。有历史分析之后，点「运行回测」才会生成指标。

![股票智能分析系统回测页：左侧暂无指标，右侧暂无结果](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-6.webp)

### 8. 告警

页面标题是「告警中心」。右侧是「暂无告警规则」。左侧表单的标的示例是 `600519`，规则类型是「价格突破」，方向是「上破」。

![股票智能分析系统告警中心：暂无告警规则，标的示例 600519，类型为价格突破](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-7.webp)

### 9. 数据中心

「数据中心」在 2026-11-24 09:55 的三张摘要卡是：已配置 Provider **6** 个，健康数据集 **1** 个，待关注数据集 **8** 个。

画面里 YFinance 为 `ok`。Efinance、AkShare、Tencent、PyTDX、Baostock 为 `unknown`，旁边是 `runtime_probe_not_performed`。Tushare、TickPlus、TickFlow、Longbridge、Futu OpenD、Finnhub、Alpha Vantage 为 `unconfigured`。Tushare 这一项和启动日志里的「未配置 Tushare Token」是同一件事。

![股票智能分析系统数据中心：摘要为 6 个 Provider、1 个健康数据集，YFinance 为 ok](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-8.webp)

### 10. 用量

「Token 用量监控」统计区间是 2026-11-01 至 2026-11-24。调用次数、Prompt 和 Completion 都是 **0**，中间写着「暂无 Token 用量记录」。完成一次分析、大盘复盘或问股之后，这里才会有数字。

![股票智能分析系统用量页：2026-11-01 至 2026-11-24 的 Token 统计为 0](https://img.xuanyuan.cloud/docker/blog/daily-stock-analysis-1/daily-stock-analysis-9.webp)

## 打开定时分析

网页服务可以按 `.env` 里的时间恢复定时任务，启动本身不会立刻跑分析。非交易日默认跳过。先确认模型密钥和自选股已经写好，再打开开关。

### 1. 改为启用

```bash
cd /www/wwwroot/daily-stock-analysis
sed -i 's/^SCHEDULE_ENABLED=false/SCHEDULE_ENABLED=true/' .env
```

确认 `.env` 里这一行已是 `SCHEDULE_ENABLED=true`。要改钟点，把 `SCHEDULE_TIME` 写成 24 小时制，例如 `18:00`。macOS 的 `sed -i` 参数与 Linux 不同，可直接改这一行。

### 2. 重新启动

```bash
cd /www/wwwroot/daily-stock-analysis
docker compose up -d
```

多个时间用 `SCHEDULE_TIMES`，英文逗号分隔，例如 `09:20,15:10`。它非空时优先于 `SCHEDULE_TIME`。

推送到企业微信或飞书时，在 `.env` 写入对应 Webhook 后再执行一次 `docker compose up -d`。不配置推送时，报告仍可在网页里查看。

不要再另起一个定时容器。两份进程共用同一个数据库时，会各有一个调度入口。

## 可选：让网页保存写到 data 目录

网页里保存的配置默认写在容器内部。删除或重建容器后，仍以启动时的 `.env` 为准。日常改自选股或密钥，直接改宿主机 `.env`，再执行 `docker compose up -d`。

若要让网页里的修改留在 `data/runtime.env`，用下面这份 Compose 覆盖上一份，并从 `.env` 删掉准备在网页里改的同名变量。同名变量还留在 `.env` 里时，重启会盖过网页中的值。

```bash
cd /www/wwwroot/daily-stock-analysis
cat > compose.yaml <<'EOF'
services:
  daily-stock-analysis:
    image: docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0
    container_name: daily-stock-analysis
    restart: unless-stopped
    command: ["python", "main.py", "--serve-only", "--host", "0.0.0.0", "--port", "8000"]
    env_file:
      - .env
    environment:
      TZ: Asia/Shanghai
      WEBUI_HOST: 0.0.0.0
      ENV_FILE: /app/data/runtime.env
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
      - ./reports:/app/reports
    ports:
      - "8000:8000"
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
EOF
docker compose up -d
```

## 备选：docker run

没有 Compose 时用下面的命令。目录、端口、镜像与上文相同。Compose 已在跑时，先到工作目录执行 `docker compose down`，再运行这些命令，避免容器名和 **8000** 端口冲突。

`.env` 和三个目录需要已经存在。没有的话，先完成「Docker Compose 部署」里的创建目录和写入 `.env`。

```bash
docker run -d 
  --name daily-stock-analysis 
  --restart unless-stopped 
  --env-file /www/wwwroot/daily-stock-analysis/.env 
  -e TZ=Asia/Shanghai 
  -e WEBUI_HOST=0.0.0.0 
  -p 8000:8000 
  -v /www/wwwroot/daily-stock-analysis/data:/app/data 
  -v /www/wwwroot/daily-stock-analysis/logs:/app/logs 
  -v /www/wwwroot/daily-stock-analysis/reports:/app/reports 
  docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0 
  python main.py --serve-only --host 0.0.0.0 --port 8000
```

查看状态：

```bash
docker ps --filter name=daily-stock-analysis
docker logs --tail 80 daily-stock-analysis
curl -sS -D - http://127.0.0.1:8000/api/health
```

`Permission denied` 和随后的 `Connection reset by peer`，处理方式与「启动」相同。看到 `"status":"ok"` 再打开浏览器。

## 只要定时、不要网页

不需要浏览器时，可以只跑定时任务。镜像不带额外命令时会执行 `python main.py --schedule`，默认在启动时先分析一次。下面关掉这次立即分析，并启用定时。不要在网页服务已经打开定时的同时再跑这个容器。

先把 `.env` 里的 `SCHEDULE_ENABLED` 设为 `true`。网页服务已在跑时，先停掉，避免两份进程一起调度。

```bash
cd /www/wwwroot/daily-stock-analysis
docker compose down
docker run -d 
  --name daily-stock-analysis 
  --restart unless-stopped 
  --env-file /www/wwwroot/daily-stock-analysis/.env 
  -e TZ=Asia/Shanghai 
  -e SCHEDULE_ENABLED=true 
  -e SCHEDULE_RUN_IMMEDIATELY=false 
  -v /www/wwwroot/daily-stock-analysis/data:/app/data 
  -v /www/wwwroot/daily-stock-analysis/logs:/app/logs 
  -v /www/wwwroot/daily-stock-analysis/reports:/app/reports 
  docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0
```

这个容器没有发布端口，浏览器打不开工作台。日志用 `docker logs --tail 80 daily-stock-analysis`。

## 常见问题

**Q1：为什么命令里写 `v3.35.0`，不写 `latest`？**

`latest` 会在下次发版后指向新镜像，页面和环境变量可能与本文不一致。升级时只改「拉取镜像」和 Compose 里的标签，再执行 `docker compose pull` 与 `docker compose up -d`。

**Q2：8000 端口已被占用？**

只改宿主机端口，容器内仍是 **8000**。把 Compose 的 `"8000:8000"` 改成 `"18000:8000"`，`command` 里的 `--port` 保持 `8000`。然后执行 `docker compose up -d`。浏览器改为 `http://服务器IP:18000`。`docker run` 同样只改 `-p` 的左侧。

**Q3：网页打不开，或 `curl` 报 `Connection reset by peer`？**

`docker compose ps` 还是 `health: starting` 时，按「启动」再请求一次 `/api/health`，看到 `"status":"ok"` 再开浏览器。容器反复退出时，看 `docker compose logs --tail 80 daily-stock-analysis`。

**Q4：日志写未配置 Tushare，数据中心里很多源是 unknown？**

没填 `TUSHARE_TOKEN` 时，Tushare 显示 `unconfigured`，Efinance、AkShare 等在还没探测时是 `unknown`。本次 YFinance 为 `ok`。免费源可能被限流。要新闻搜索，再配置 SerpAPI、Tavily 等密钥。

**Q5：在网页里改了配置，重建容器后又变回去？**

网页保存不会回写宿主机 `.env`。按「可选：让网页保存写到 data 目录」设置 `ENV_FILE`，并删掉 `.env` 里的同名项。不要使用 `-v /path/.env:/app/.env`，否则保存时会报 `Device or resource busy`。

**Q6：忘记网页密码？**

仅在 `ADMIN_AUTH_ENABLED=true` 时需要密码。容器默认用户是 `dsa`，重置时指定这个用户，避免以 root 写入数据文件：

```bash
docker exec -it -u dsa daily-stock-analysis python -m src.auth reset_password
```

**Q7：自选股里写了指数代码，为什么没有按指数分析？**

这份 Docker 配置里的 `STOCK_LIST` 按股票代码处理。`sh000016` 不会自动按指数分析。要分析指数，使用一次性 `--stocks`，或改走 GitHub Actions。

**Q8：如何把 Ollama 接进容器？**

容器内的 `127.0.0.1` 是容器自己，不是宿主机。Ollama 跑在宿主机时，地址写成 `http://host.docker.internal:11434`。Linux 还要在服务 `daily-stock-analysis:` 下、与 `ports` 同级增加：

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

然后执行 `docker compose up -d`。

**Q9：如何升级？**

先备份 `data/`。把 Compose 和 `docker pull` 里的标签改成新的发行标签，再执行：

```bash
cd /www/wwwroot/daily-stock-analysis
docker compose pull
docker compose up -d
```

`v3.35.0` 起，`MARKET_REVIEW_REGION=both` 包含台股。若要保持以前的五个市场，写成 `cn,hk,us,jp,kr`。新安装的默认区域是 `cn`，不受这条变化影响。

**Q10：如何停止？**

还要保留数据库和报告时，不要删除 `data/`：

```bash
cd /www/wwwroot/daily-stock-analysis
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/daily-stock-analysis
```

## 命令速查

```bash
docker pull docker.xuanyuan.run/zhulinsen/daily_stock_analysis:v3.35.0

cd /www/wwwroot/daily-stock-analysis
docker compose up -d
docker compose ps
docker compose logs --tail 80 daily-stock-analysis
curl -sS -D - http://127.0.0.1:8000/api/health
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器入口是 `http://服务器IP:8000`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [zhulinsen/daily_stock_analysis 镜像页](https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis?xy_from=daily-stock-analysis-docker-deploy) | [https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis](https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis?xy_from=daily-stock-analysis-docker-deploy) |
| [zhulinsen/daily_stock_analysis 中文镜像页](https://xuanyuan.cloud/zh/r/zhulinsen/daily_stock_analysis?xy_from=daily-stock-analysis-docker-deploy) | [https://xuanyuan.cloud/zh/r/zhulinsen/daily_stock_analysis](https://xuanyuan.cloud/zh/r/zhulinsen/daily_stock_analysis?xy_from=daily-stock-analysis-docker-deploy) |
| [zhulinsen/daily_stock_analysis 标签列表](https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis/tags?xy_from=daily-stock-analysis-docker-deploy) | [https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis/tags](https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis/tags?xy_from=daily-stock-analysis-docker-deploy) |
| [Docker Hub · zhulinsen/daily_stock_analysis](https://hub.docker.com/r/zhulinsen/daily_stock_analysis) | [https://hub.docker.com/r/zhulinsen/daily_stock_analysis](https://hub.docker.com/r/zhulinsen/daily_stock_analysis) |
| [GitHub · ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | [https://github.com/ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) |
| [完整配置与部署指南](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/full-guide.md) | [https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/full-guide.md](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/full-guide.md) |
| [Release v3.35.0](https://github.com/ZhuLinsen/daily_stock_analysis/releases/tag/v3.35.0) | [https://github.com/ZhuLinsen/daily_stock_analysis/releases/tag/v3.35.0](https://github.com/ZhuLinsen/daily_stock_analysis/releases/tag/v3.35.0) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=daily-stock-analysis-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=daily-stock-analysis-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/daily-stock-analysis-docker-deploy?xy_from=daily-stock-analysis-docker-deploy)

*本文基于 [zhulinsen/daily_stock_analysis:v3.35.0](https://xuanyuan.cloud/r/zhulinsen/daily_stock_analysis?xy_from=daily-stock-analysis-docker-deploy)，以 **v3.35.0** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


