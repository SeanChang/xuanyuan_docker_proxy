# Docker 部署 ONLYOFFICE 文档服务中文增强版：轻松搭建中文办公文档协作平台

![Docker 部署 ONLYOFFICE 文档服务中文增强版：轻松搭建中文办公文档协作平台](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn.webp)

*分类: Docker部署教程 | 标签: ONLYOFFICE,文档服务中文增强版,moqisoft/documentserver,Docker,轩辕镜像,在线文档协作,私有化部署,部署教程 | 发布时间: 2026-12-21 16:20:36*

> 文档服务中文增强版（moqisoft/documentserver）是基于 ONLYOFFICE 文档服务社区版源码编译的私有化文档服务，面向中文办公环境补充中文字体、界面汉化、防截图水印与内部剪切板等能力，并保留标准与轻量两种运行模式。本文将介绍如何通过 Docker Compose 快速部署文档服务中文增强版，搭建可嵌入业务系统的在线文档编辑与协作平台，帮助企业与开发者更高效地管理 Word、Excel、PPT 和 PDF 文档，适合企业内部文档协作、OA 与合同系统集成及低配单机部署等场景。

## 文档服务中文增强版是什么

文档服务中文增强版是 moqisoft 基于 ONLYOFFICE 文档服务社区版最新源码编译的私有化文档服务。它把文档转换与编辑后端运行在容器里，供浏览器或业务系统打开 Word、Excel、PPT 和 PDF 文档，完成在线查看、编辑与多人协同。

与直接使用 ONLYOFFICE 官方社区版镜像相比，文档服务中文增强版针对中文办公环境做了增强：内置中文办公常用字体、界面默认简体中文、提供防截图水印与内部剪切板，并保留了社区版已经移除的管理面板。镜像默认是标准版，需要更多能力时再通过授权升级到高级版。

## 文档服务中文增强版能做什么

- **在线编辑与协同**：在浏览器里打开并编辑 Word、Excel、PPT 和 PDF 文档，多人使用同一个文档标识进入协同编辑。
- **中文字体与界面汉化**：内置中文办公常用字体并调整字体下拉排序，界面默认简体中文，减少开档时的字体替换。
- **文档安全增强**：防截图水印叠加在展示层上做操作留痕，内部剪切板限制把内容直接粘贴到外部或其他文档。
- **两种运行模式**：标准模式保留 PostgreSQL 与 RabbitMQ；轻量模式把服务合并为单进程，适合单机、低配和资源受限环境。
- **集成与运维辅助**：通过 JSAPI 嵌入自有业务页面，高级版补充连接器与自动化 API；自带管理面板并支持子目录部署。

## 为什么要使用文档服务中文增强版

把 ONLYOFFICE 社区版直接用于中文办公时，常见的问题集中在几处：中文字体缺失导致开档慢或版式变化，界面需要逐项改成中文，社区版没有防截图水印和内部剪切板，合同、报表这类「用户只读但程序可改」的场景也难以表达。定制这些能力往往要自行改源码并长期维护。

文档服务中文增强版把这些改动放在镜像里，安装后仍是单容器部署；标准模式与轻量模式的切换只靠一个环境变量，小团队和单机环境不必常驻数据库与消息队列。它适合希望把在线文档编辑留在内网的企业与开发者，也适合需要给 OA、合同、报表系统接入编辑器的集成场景。

## 使用 Docker 部署文档服务中文增强版

文档服务中文增强版以 Docker 镜像分发，标准模式下数据库、消息队列、转换服务和 Web 服务都在容器内，不需要在宿主机逐个安装。部署前准备好 Docker 运行环境，并确认宿主机是 Linux；如果需要高级版功能，还要准备能稳定提供机器码的 Linux 主机与授权文件。

接下来用 Docker Compose 配置端口、数据卷和环境变量，启动容器后依次验证欢迎页与文档服务信息页，再按需要启动自带示例或管理面板。

## 环境要求

本文以 **`moqisoft/documentserver:10.0.0`** 为部署版本，同步 ONLYOFFICE 社区版 **10.0.0**，命令统一写 `10.0.0`，不要把 `latest` 写进配置。官方文档与版本比较页标注镜像提供 **AMD64** 与 **ARM64** 两种架构。

容器内编辑服务、欢迎页、示例页与管理面板都监听 **80**，`/info` 文档服务信息页监听 **8000**。本文把宿主机 **9000** 映到容器 **80**、宿主机 **9090** 映到容器 **8000**，与官方安装示例一致，也不占用容易与前端开发冲突的宿主机 **3000**。下文地址中的 `服务器IP` 换成你的主机地址，并确认云服务器安全组或系统防火墙已放行对应 TCP 端口。

| 项目     | 建议                                                                                     |
| ------ | -------------------------------------------------------------------------------------- |
| 系统     | Linux（官方推荐 Ubuntu 或 CentOS）；正文按 **Ubuntu 24.04** 实测，工作目录为 `/www/wwwroot/onlyoffice-cn` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                                   |
| 架构     | **AMD64**、**ARM64**                                                                    |
| 内存     | 轻量模式对 2 核 4 GB 环境较友好；标准模式需常驻 PostgreSQL 与 RabbitMQ，建议按并发与文档大小预留更多资源                    |
| 磁盘     | 镜像压缩体积约 1.1 GB（`10.0.0`），另为数据目录与文档缓存预留空间                                               |
| 端口     | **9000→80**（编辑服务、欢迎页、示例页、管理面板）；**9090→8000**（`/info` 文档服务信息页）                          |
| 数据卷    | `./Data` → `/var/www/onlyoffice/Data`；`./App_Data` → `/var/www/onlyoffice/App_Data`    |
| 默认账号   | 无；欢迎页与示例页免登录；管理面板首次设置时以日志中的 Bootstrap code 初始化并设置密码                                    |
| 选择条件   | 标准版免费、最大连接数 20；高级版需授权，支持移动端完整编辑、连接器、用户只读模式等                                            |
| 宿主限制   | Windows 与 macOS 的 Docker Desktop 缺少 `/proc/cpuinfo` 与 `/sys/class`，官方不建议作为宿主，尤其是高级版授权  |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=onlyoffice-cn-docker-deploy)。

## 标签怎么选

新安装使用 **`10.0.0`**，下文拉取、Compose 与 `docker run` 都写这个版本标签。

`10.0.0` 是中文增强版跟随官方 10.0.0 发布的版本标签，更新日志记录的发布日期是 2026-10-24。官方同步节奏一般是社区版发版后两周左右，小版本可能跳过。

| 标签                      | 说明                                    | 是否写入本文命令 |
| ----------------------- | ------------------------------------- | -------- |
| **`10.0.0`**            | 当前版本，同步 ONLYOFFICE 社区版 10.0.0         | **是**    |
| `9.4.02`                | 上一系列版本（2026-10-08），新增 Word 中英文单独设置字体  | 否        |
| `9.4.0`                 | 开始支持 `MEMORY_MODE` 轻量模式切换（2026-07-02） | 否        |
| `9.3.x`、`9.2.x`、`9.1.x` | 更早的版本，部分提供 `-amd64` / `-arm64` 后缀标签   | 否        |
| `latest`                | 浮动标签，不推荐写入文中命令                        | 否        |

标签见 [标签列表](https://xuanyuan.cloud/r/moqisoft/documentserver/tags?xy_from=onlyoffice-cn-docker-deploy)，版本变化见 [官方更新日志](https://onlyoffice.moqisoft.com/docs/product/changelog)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=onlyoffice-cn-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/moqisoft/documentserver:10.0.0
```

实测输出（12 层拉取，Digest 为 `sha256:09634e04a1bbd055d7203ccd9155c398ceeb045451f8a2115ace0012a50524b7`）：

```text
10.0.0: Pulling from moqisoft/documentserver
a60ef8ec184e: Pull complete
d659b80c89f0: Pull complete
0977972c9d23: Pull complete
7b3e18fa2f39: Pull complete
647bf83c3884: Pull complete
449bfb7b4da1: Pull complete
779801bb3c97: Pull complete
a639df3407be: Pull complete
eb46d303c137: Pull complete
358effddb32b: Pull complete
77fdabb68fda: Pull complete
3dd38b359a65: Pull complete
Digest: sha256:09634e04a1bbd055d7203ccd9155c398ceeb045451f8a2115ace0012a50524b7
Status: Downloaded newer image for docker.xuanyuan.run/moqisoft/documentserver:10.0.0
```

Compose 执行 `up -d` 时如果本地没有该镜像，会按 `image:` 自动拉取；先执行上面的 pull 可以提前确认拉取成功并核对 Digest。拉取失败时先核对命令中的镜像坐标与版本标签，并查看终端返回的错误码。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/onlyoffice-cn`**；macOS 本地试用改为 **`~/docker/onlyoffice-cn`**。

| 宿主机目录       | 容器内路径                          | 用途                         |
| ----------- | ------------------------------ | -------------------------- |
| `Data/`     | `/var/www/onlyoffice/Data`     | 授权文件、WOPI 密钥与持久化数据，高级版必须挂载 |
| `App_Data/` | `/var/www/onlyoffice/App_Data` | 应用数据与文档转换缓存目录              |

`9000:80` 表示宿主机 **9000** 对应容器内 **80**；`9090:8000` 表示宿主机 **9090** 对应容器内 **8000**。如果宿主机这两个端口已被占用，只改冒号左边的宿主机端口，冒号右边的容器端口保持 **80** 与 **8000** 不变。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/onlyoffice-cn/Data /www/wwwroot/onlyoffice-cn/App_Data
cd /www/wwwroot/onlyoffice-cn
```

### 2. 写入 compose.yaml

```bash
cd /www/wwwroot/onlyoffice-cn
cat > compose.yaml <<'EOF'
services:
  documentserver:
    image: docker.xuanyuan.run/moqisoft/documentserver:10.0.0
    container_name: onlyoffice-cn
    restart: unless-stopped
    ports:
      - "9000:80"
      - "9090:8000"
    environment:
      - JWT_ENABLED=false
      - ALLOW_PRIVATE_IP_ADDRESS=true
      - DS_LOG_LEVEL=INFO
      # 轻量模式（9.4.0+）：取消下一行注释后不启动 PostgreSQL 与 RabbitMQ
      # - MEMORY_MODE=true
    volumes:
      - ./Data:/var/www/onlyoffice/Data
      - ./App_Data:/var/www/onlyoffice/App_Data
      # 高级版授权必须同时启用下面两项挂载与 privileged（仅 Linux 宿主机）
      # - /proc/cpuinfo:/host/proc/cpuinfo
      # - /sys/class:/host/sys/class
    # privileged: true
EOF
```

| 配置                              | 说明                                               |
| ------------------------------- | ------------------------------------------------ |
| `image`                         | 固定 `10.0.0`，不使用 `latest`                         |
| `9000:80`                       | 编辑服务与欢迎页；宿主机端口可按需改，容器端口保持 `80`                   |
| `9090:8000`                     | `/info` 文档服务信息页；容器端口保持 `8000`                    |
| `JWT_ENABLED=false`             | 按官方安装示例关闭 JWT，方便本地接入调试；公网使用前建议按「反向代理与 HTTPS」一节开启 |
| `ALLOW_PRIVATE_IP_ADDRESS=true` | 允许容器下载内网地址上的文档，缺少时打开内网文件容易提示「下载失败」               |
| `DS_LOG_LEVEL=INFO`             | 日志级别，默认 `WARN`，排查问题时可临时调为 `INFO`                 |
| `MEMORY_MODE=true`              | 可选。启用轻量模式，适合单机与低配环境                              |
| `./Data`、`./App_Data`           | 持久化授权与应用数据                                       |
| `privileged` 与两项挂载              | 仅高级版需要，标准版保持注释                                   |

### 3. 启动服务

```bash
cd /www/wwwroot/onlyoffice-cn
docker compose up -d
docker compose ps
docker compose logs --tail 80 documentserver
```

实测启动输出：

```text
[+] up 2/2
 ✔ Network onlyoffice-cn_default Created   0.3s
 ✔ Container onlyoffice-cn       Started  14.3s
```

`docker compose ps` 应看到状态为 `Up`，并同时映射 IPv4 与 IPv6 端口：

```text
NAME            IMAGE                                                COMMAND                  SERVICE          CREATED          STATUS         PORTS
onlyoffice-cn   docker.xuanyuan.run/moqisoft/documentserver:10.0.0   "/app/ds/run-documen…"   documentserver   18 seconds ago   Up 5 seconds   443/tcp, 0.0.0.0:9000->80/tcp, [::]:9000->80/tcp, 0.0.0.0:9090->8000/tcp, [::]:9090->8000/tcp
```

首次启动日志按顺序出现这些关键行，说明数据库、消息队列、WOPI 密钥与 Web 服务依次就绪：

```text
find: ‘/var/www/onlyoffice/Data/certs’: No such file or directory
Generating WOPI private key...Done
Generating WOPI public key...Done
 * Starting PostgreSQL 16 database server ...done.
 * Starting RabbitMQ Messaging Server rabbitmq-server ...done.
The table does not exist. Creating table structure now....
Done
Connection to localhost (::1) 5432 port [tcp/postgresql] succeeded!
Connection to localhost (::1) 5672 port [tcp/amqp] succeeded!
Starting supervisor: supervisord.
 * Starting periodic command scheduler cron ...done.
 * Starting nginx nginx ...done.
```

第一行 `Data/certs` 不存在是首次启动时目录为空导致的提示，生成 WOPI 密钥后不影响使用。容器首次启动需要初始化内部服务，耗时约十几秒（实测 `Started` 14.3s），看到 `Starting nginx nginx ...done.` 后再访问。若日志提示启动异常，先确认端口没有被占用；官方说明某些启动报错也可尝试为容器启用 `privileged`。

### 4. 确认服务就绪

```bash
curl -I http://127.0.0.1:9000/welcome/
curl -s http://127.0.0.1:9090/info
```

第一条实测返回：

```text
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
Content-Length: 79077
Connection: keep-alive
Cache-Control: no-cache
Accept-Ranges: bytes
```

看到 `HTTP/1.1 200 OK` 说明欢迎页已可访问。第二条返回 `Document Server information` 页面（HTML），说明 info 服务正常。文档服务刚启动时第二条可能返回空，等日志出现 `Generating AllFonts.js, please wait...Done` 与 `Cut fonts, please wait...` 后再试一次；处理方式见常见问题「`/info` 没有输出」。两条都正常后，再用浏览器打开欢迎页进行下一步。

## 浏览器访问与验证

### 1. 打开欢迎页

浏览器访问：

```text
http://服务器IP:9000/welcome/
```

这里建议用服务器 IP 或域名访问，不要写 `localhost` 或 `127.0.0.1`：后续打开文档时，容器需要按这个地址回源下载文档，写成回环地址会指向容器自身，容易报下载失败。

打开后先确认页面显示「ONLYOFFICE Docs 已安装成功」与「版本 10.0.0 · 社区版 · 可开始集成」，说明中文增强版标准版已经启动。启动示例后，点「测试示例」区块里的「打开测试示例」即可验证编辑功能；示例初始为「未运行」，验证完成后点「停止测试示例」。页面上的「管理面板」按钮用于进入管理面板，示例仅供测试，投入生产前请修改或关闭。

![ONLYOFFICE Docs 欢迎页：确认版本 10.0.0 社区版以及管理面板、测试示例入口](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-1.webp)


### 2. 查看文档服务信息

```text
http://服务器IP:9090/info
```

页面标题为「Document Server information」，展示文档服务的构建、授权与连接数信息：

- **Build**：Type 为 `Open source`，Version 为 `10.0.0.10`，Release date 为 `2026/10/23`
- **License**：未放置授权文件时显示 `No license` 与获取授权入口
- **Connections limit**：Editors 20、Live Viewer 20

下方还有 Current connections、Peaks 与 Average 三组连接统计。若刚启动时页面为空，等日志出现 `Generating AllFonts.js` 完成信息后再刷新，详见常见问题。高级版授权所需的机器码在 `/getConfig` 查询，见「高级版授权」。

![ONLYOFFICE 文档服务信息页：核对版本 10.0.0.10 与 20 个连接上限](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-6.webp)

### 3. 可选：启动官方示例 example

示例页只用于验证编辑器能否正常打开和编辑文档，生产环境建议关闭。如果当前用户不在 `docker` 组，在下面的命令前加 `sudo`：

```bash
docker exec onlyoffice-cn sudo supervisorctl start ds:example
```

返回 `ds:example: started` 后，刷新欢迎页，「测试示例」区块的状态会变成「运行中」，可点「打开测试示例」进入示例页：

![ONLYOFFICE 测试示例：状态变为运行中，可打开或停止测试示例](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-3.webp)

也可以直接访问：

```text
http://服务器IP:9000/example/
```

在示例页上传本地文档或打开内置示例后，会进入在线编辑器。实测打开的是内置英文示例 `sample.docx`：编辑器顶部菜单为中文（文件、开始、插入、绘图、布局、引用、协作、保护、视图、插件），文档正文仍为英文介绍，说明中文界面、文档加载与渲染都正常。

![ONLYOFFICE 示例编辑器：中文菜单打开 sample.docx 验证在线编辑](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-4.webp)

验证完成后停止示例：

```bash
docker exec onlyoffice-cn sudo supervisorctl stop ds:example
```

### 4. 可选：启动并登录管理面板 AdminPanel

官方社区版自 9.3.0 已移除管理面板，中文增强版保留了这个功能。管理面板默认关闭，按需启动；当前用户不在 `docker` 组时，同样在命令前加 `sudo`：

```bash
docker exec onlyoffice-cn sudo supervisorctl start ds:adminpanel
```

返回 `ds:adminpanel: started`。随后在日志里找到首次设置用的引导令牌（Bootstrap code）：

```bash
docker compose logs --tail 30 documentserver | grep -i bootstrap
```

实测日志中会出现这样一行：

```text
AdminPanel SETUP REQUIRED | Bootstrap code: 15CY6XQZDBN8 | Expires: 2026-12-21T08:00:00.000Z | Open: http://host/adminpanel
```

拿到 Bootstrap code 后，用浏览器打开：

```text
http://服务器IP:9000/adminpanel/
```

也可以直接点欢迎页上的「管理面板」按钮，在弹窗里查看启动与开机自启命令，再点「打开管理面板」进入同一设置页。弹窗里提到的 `document-server-admin create-admin` 是创建管理员账号的命令；首次初始化用日志里的 Bootstrap code 完成即可，不需要再执行它。

![ONLYOFFICE 管理面板弹窗：查看启动与开机自启命令后打开管理面板](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-2.webp)

首次打开是「ONLYOFFICE 管理面板 · 首次设置」页，需要填写三项：

1. **引导令牌**：填入日志里的 Bootstrap code，例如 `15CY6XQZDBN8`。
2. **密码**：为管理面板设置登录密码。
3. **再次输入密码**：确认密码后点「完成设置」。

![ONLYOFFICE 管理面板首次设置：填入日志中的引导令牌并设置登录密码](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-5.webp)

完成设置后即可进入管理面板；以后再访问 `/adminpanel/` 时用刚才设置的密码登录，不再需要 Bootstrap code。

登录后默认打开「统计信息」页，顶部三栏分别是：

- **版本信息**：类型「社区版」、版本 `10.0.0.10`、发布日期 `2026/10/23`
- **授权信息**：当前「暂无授权」，并提供获取授权的入口
- **连接数限制**：编辑用户 20、实时查看用户 20

下方「数据库」区块显示类型 `postgres`、主机 `localhost`、端口 `5432`、名称 `onlyoffice`，与标准模式下容器内置的 PostgreSQL 16 对应。

![ONLYOFFICE 管理面板统计信息：核对版本、授权状态与连接数限制](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-7.webp)

几个注意事项：

- **引导令牌有时效**：日志中 `Expires` 为 UTC 时间，`2026-12-21T08:00:00.000Z` 即北京时间当天 16:00。过期后重启 `ds:adminpanel` 重新生成，再执行一次 `grep -i bootstrap` 取新令牌：`docker exec onlyoffice-cn sudo supervisorctl restart ds:adminpanel`。
- **开机自启**：欢迎页弹窗给出了把 `/etc/supervisor/conf.d/ds-adminpanel.conf` 中的 `autostart=false` 改为 `autostart=true` 的命令，适合希望容器重启后自动拉起面板的场景；`ds:example` 默认同样不自动启动。
- **容器日志里的两类提示不用处理**：`ADMINPANEL_BOOTSTRAP_SECRET not set. Bootstrap codes will not work in cluster mode!`（日志级别为 INFO）只影响集群模式；`china-lic-failed: License parsing failed.` 是尚未放置授权文件时的正常提示。
- 管理面板与编辑服务共用容器 **80** 端口绑定的宿主机端口，路径是 `/adminpanel`。若把面板暴露到公网，请配合「反向代理与 HTTPS」做访问控制。

## 管理面板常用设置

登录管理面板后，左侧菜单依次为统计信息、AI 集成、示例、文件限制、IP 过滤、过期与清理、请求过滤、WOPI 设置、通知设置、日志配置、设置、未保存文件、健康检查、修改密码与退出登录。下面三处最常用，改完点页面底部的「保存更改」。

### AI 集成

进入「AI 配置」页，可为聊天机器人、摘要、翻译、文本分析、图像生成、OCR（光学字符识别）与智能视觉处理分别选择模型；点「编辑 AI 模型」先配置可用模型。实测未配置模型时各任务下拉为空。

![ONLYOFFICE 管理面板 AI 配置：为聊天机器人、摘要、翻译等任务选择模型](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-8.webp)

### 文件限制

「文件大小限制」页分两块。「下载限制」可改最大下载字节数，实测默认值为 `1073741824`（即 1 GB，说明文字举例 `104857600 = 100 MB`）；「输入文件大小限制」按文档类型设置 ZIP 解压后的上限，实测 Word 文档与 Excel 文档均显示 `1GB`。

![ONLYOFFICE 管理面板文件限制：调整最大下载字节数与 Word、Excel 输入上限](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-9.webp)

### 过期与清理

「过期与清理设置」页分「文件清理」与「会话管理」两个标签。文件清理页可改缓存清理 Cron 表达式（实测 `00 00 */1 * * *`）、自动保存及在线状态清理 Cron 表达式（实测 `0 */2 * * * *`）、缓存文件保留时间（秒，实测 `86400`，即 24 小时）与单次清理文件数（实测 `100`）。Cron 为 6 字段格式，依次是秒、分、时、日、月、星期。

![ONLYOFFICE 管理面板过期与清理：设置文件清理 Cron、缓存保留时间与单次清理数量](https://img.xuanyuan.cloud/docker/blog/onlyoffice-cn/onlyoffice-cn-10.webp)

## 接入自己的业务系统

文档服务本身只提供编辑与转换能力，文档列表、权限、保存回调由你的业务系统负责。最小接入方式是在业务页面引入文档服务提供的 `api.js`，再调用 `DocsAPI.DocEditor` 打开文档。

下面是一个最小示例，把 `服务器IP` 换成你的文档服务地址，把 `file.example.com` 换成能提供待编辑文档的地址：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <title>在线编辑示例</title>
</head>
<body>
  <div id="placeholder" style="height: 80vh"></div>
  <script src="http://服务器IP:9000/web-apps/apps/api/documents/api.js"></script>
  <script>
    new DocsAPI.DocEditor("placeholder", {
      document: {
        fileType: "docx",
        key: "demo-20261221-1",
        title: "demo.docx",
        url: "http://file.example.com/demo.docx"
      },
      documentType: "word",
      editorConfig: {
        lang: "zh-CN",
        mode: "edit",
        user: { id: "1", name: "演示用户" }
      },
      height: "100%",
      type: "desktop",
      width: "100%"
    });
  </script>
</body>
</html>
```

接入时注意几处运行规则：

- **`document.url` 必须能被容器下载**：不能是 `127.0.0.1` 或 `localhost`，内网地址需要保持 `ALLOW_PRIVATE_IP_ADDRESS=true`，HTTPS 地址需要是受信任的正式证书。下载失败时查看容器日志，日志会写明失败原因。
- **`document.key` 对应文档版本**：同一份未修改的文档重复打开使用同一个 `key` 才能进入协同编辑；文档内容变化后要换新的 `key`，否则会提示「版本已更新」。
- **保存靠回调**：编辑结束或强制保存时，文档服务向 `callbackUrl` 发送 `status=2` 或 `status=6` 的回调，回调接口需要下载 `output.docx` 覆盖原始文件并更新版本号。上面的示例为便于先跑通编辑，没有写 `callbackUrl`；需要回写文件时在 `editorConfig` 中补上。
- **权限字段显式传递**：需要控制复制、下载、打印等行为时，在 `document.permissions` 中明确写出对应字段。
- **关闭 JWT 时 `token` 留空**：`JWT_ENABLED=false` 与不传 `token` 需要同时满足，否则会提示「安全令牌格式不正确」。

## 轻量模式与标准模式

中文增强版在 9.4.0 开始支持用环境变量 `MEMORY_MODE` 切换两种运行模式。官方社区版自 9.4.0 起强制使用轻量模式，不再提供原有的标准模式；中文增强版在保留轻量模式的同时，也保留了标准模式。

| 对比项 | 标准模式 | 轻量模式 |
|--------|----------|----------|
| 依赖组件 | Nginx、PostgreSQL、RabbitMQ 与多个进程 | 单进程单体化 |
| 资源占用 | 较高，数据库与消息队列常驻内存 | 较低，官方说明内存占用约下降 30% |
| 适用场景 | 集群、高可用、横向扩展、大规模协同 | 中小企业单机、POC 验证、NAS、低配主机 |

如需轻量模式，在 `compose.yaml` 的 `environment` 中取消 `- MEMORY_MODE=true` 注释，然后重新创建容器使环境变量生效：

```bash
cd /www/wwwroot/onlyoffice-cn
docker compose up -d --force-recreate
```

如果业务需要集群或大规模并发协同，保持默认的标准模式。

## 反向代理与 HTTPS

官方不建议在文档服务容器内部配置证书开启 HTTPS，建议在最前端的 Nginx 或负载均衡上终止 TLS，再反向代理到宿主机的 **9000** 端口。

### 1. 根路径反向代理

把 `docs.example.com` 换成你的域名，证书路径换成实际位置：

```nginx
server {
    listen 443 ssl;
    server_name docs.example.com;

    ssl_certificate     /etc/nginx/cert/docs.example.com.pem;
    ssl_certificate_key /etc/nginx/cert/docs.example.com.key;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_http_version 1.1;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_buffering off;
        proxy_redirect off;
    }
}
```

文档编辑依赖 WebSocket，`Upgrade`、`Connection` 与 `proxy_http_version 1.1` 三项必须保留，超时时间也要放大。反代完成后，前端引用的 `api.js` 与 `document.url` 都改用 `https://docs.example.com` 域名，避免页面是 HTTPS 而资源仍是 HTTP。若使用 CDN，回源协议要和源站访问协议一致，否则可能出现部分请求仍走 HTTP。

### 2. 子目录部署

中文增强版支持把服务挂在子目录下，例如部署到 `/myeditor`。先在浏览器访问的入口 Nginx 上配置转发规则并携带 `X-Forwarded-Prefix`：

```nginx
location /myeditor/ {
    proxy_pass http://127.0.0.1:9000/;
    proxy_set_header X-Forwarded-Prefix /myeditor;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_http_version 1.1;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    proxy_buffering off;
    proxy_redirect off;
}
```

集成时 `api.js` 的地址也要带上子目录前缀：

```html
<script src="https://docs.example.com/myeditor/web-apps/apps/api/documents/api.js"></script>
```

## 高级版授权

镜像安装后默认是标准版，最大连接数为 20，中文增强功能都在标准版内。高级版把最大连接数提高到 9999，并增加移动端完整编辑、连接器与自动化 API、WebSocket 强制降级长轮询、用户只读模式、动态切换权限、PPT 视频播放、本地字体等功能。官方目前提供 60 天免费试用，具体获取方式见 [官方高级版文档](https://onlyoffice.moqisoft.com/docs/product/vip) 与 [版本比较](https://onlyoffice.moqisoft.com/docs/product/compare)。

高级版授权依赖宿主机机器码，需要同时满足以下条件：

1. 在 `compose.yaml` 中启用 `privileged: true`，并挂载 `/proc/cpuinfo:/host/proc/cpuinfo` 与 `/sys/class:/host/sys/class`，然后 `docker compose up -d --force-recreate` 重建容器。
2. 访问 `http://服务器IP:9090/getConfig`，在返回体中核对 `machineCode`；多次重启容器后机器码应保持不变，若发生变化先不要继续授权。
3. 把获得的 `license.lic` 放入宿主机 `/www/wwwroot/onlyoffice-cn/Data/`，容器会自动加载；未生效时重启一次容器。
4. 访问 `http://服务器IP:9090/info` 确认授权状态与连接数限制。

宿主机硬件信息变化（主板、CPU、网卡）或云服务器部分配置操作都可能导致机器码变动。官方明确不支持 Docker Desktop 这类缺少 `/proc/cpuinfo` 与 `/sys/class` 的环境，请使用 Linux 服务器；标准版不受此限制，但官方同样建议用 Linux 作为宿主机。

## 备选：docker run

没有 Compose 时，可用下面命令临时启动，目录与端口含义与上文一致。Compose 版本已在运行时，先在工作目录执行 `docker compose down`，避免容器名与端口冲突。

```bash
sudo mkdir -p /www/wwwroot/onlyoffice-cn/Data /www/wwwroot/onlyoffice-cn/App_Data

docker run -d 
  --name onlyoffice-cn 
  --restart unless-stopped 
  -p 9000:80 
  -p 9090:8000 
  -e JWT_ENABLED=false 
  -e ALLOW_PRIVATE_IP_ADDRESS=true 
  -e DS_LOG_LEVEL=INFO 
  -v /www/wwwroot/onlyoffice-cn/Data:/var/www/onlyoffice/Data 
  -v /www/wwwroot/onlyoffice-cn/App_Data:/var/www/onlyoffice/App_Data 
  docker.xuanyuan.run/moqisoft/documentserver:10.0.0
```

需要轻量模式时在命令中追加 `-e MEMORY_MODE=true`；需要高级版时追加 `--privileged`、`-v /proc/cpuinfo:/host/proc/cpuinfo`、`-v /sys/class:/host/sys/class`。

查看状态：

```bash
docker ps --filter name=onlyoffice-cn
docker logs --tail 80 onlyoffice-cn
```

正式长期使用请回到上文 Compose 主路径。


## 备份与升级

`Data` 目录存放授权与持久化数据，`App_Data` 存放应用数据，备份时连同 `compose.yaml` 一起打包：

```bash
cd /www/wwwroot/onlyoffice-cn
docker compose stop
tar -czf onlyoffice-cn-backup.tar.gz Data App_Data compose.yaml
docker compose start
```

升级时先阅读目标版本的更新日志，再修改 `compose.yaml` 中的镜像标签并重新拉取、创建容器：

```bash
cd /www/wwwroot/onlyoffice-cn
docker compose pull
docker compose up -d
```

镜像还把 `/var/lib/onlyoffice` 声明为卷。未显式挂载时，该目录由 Docker 以匿名卷管理，重建容器后转换缓存会清空并重新生成；需要保留缓存时，在 `volumes` 中追加 `./lib/onlyoffice:/var/lib/onlyoffice`。

## 常见问题

### 和 onlyoffice/documentserver 是什么关系，该用哪个

文档服务中文增强版基于 ONLYOFFICE 文档服务社区版源码编译，镜像坐标 `moqisoft/documentserver`，不是官方发布。它补充中文字体、界面汉化、防截图水印、内部剪切板与管理面板等能力，版本一般比官方晚两周左右。想紧跟官方版本、或需要官方商业支持，用 `onlyoffice/documentserver`；希望中文开箱即用并保留社区版单容器部署方式，用本文镜像。两者端口、数据目录与 JSAPI 基本一致。

### 打开文档提示「下载失败」

按顺序检查：容器是否设置了 `ALLOW_PRIVATE_IP_ADDRESS=true`；打开文档的页面和 `document.url` 是否使用了 `localhost` 或 `127.0.0.1`；文件地址在容器内部能否下载；HTTPS 文件是否使用正式证书；使用 CDN 时回源协议与访问协议是否一致。查看容器日志通常会给出具体失败原因。

### 提示「安全令牌格式不正确」

文档服务默认开启 JWT。两种处理方式选一种：本地联调按官方建议设置 `JWT_ENABLED=false` 并让前端 `token` 留空，两条同时满足；需要认证时参考 ONLYOFFICE 官方签名文档生成令牌，注意过期时间配置。

### 可以编辑，保存时提示「无法保存」

先看浏览器控制台是否有报错，再看容器日志中保存回调的返回情况，并检查业务系统是否实现了 `callbackUrl` 接口、能否下载 `output.docx` 并覆盖原文件。

### 授权不生效

先确认 `license.lic` 是否已放入 `Data` 挂载目录。未放置授权文件时，日志里也可能出现 `china-lic-failed: License parsing failed.`，实测无授权时即有两行，属正常提示。放入授权后仍不生效时再看日志：`License does not exist` 表示文件不存在，核对文件名与路径；`License parsing failed` 表示文件内容损坏；`License is illegal` 表示机器码不匹配或已过期。机器码不匹配时检查是否启用特权模式、三项挂载是否齐全，以及宿主机硬件信息是否变化。

### 为什么用 9000 和 9090 端口

官方安装示例就是 `9000:80` 与 `9090:8000`：容器 **80** 承载编辑服务、欢迎页、示例页和管理面板，容器 **8000** 提供 `/info` 文档服务信息页。宿主机 **3000** 常与前端开发服务冲突，本文不使用。

### 能装在 Windows 或 macOS 的 Docker Desktop 上吗

容器端口映射本身可用，但官方强烈建议宿主机用 Ubuntu 或 CentOS：高级版机器码依赖 `/proc/cpuinfo` 与 `/sys/class`，Docker Desktop 环境缺少这两个目录，机器码会变动，不要用于授权。标准版也建议部署在 Linux 主机上。

### 标准版能直接用吗，连接数是多少

标准版免费，最大连接数 20，中文增强常用功能都在标准版内。官方页面注明该软件仅供学习交流、商用请支持正版，需要更多并发或高级能力时再升级授权。

### 为什么要避免把 JWT 关着直接暴露公网

`JWT_ENABLED=false` 方便联调，但任何人都能构造文档打开参数。只在可信内网或临时排障时关闭；对公网提供访问时，按「反向代理与 HTTPS」在入口做访问控制，并把 `JWT_ENABLED` 改为 `true`、按 ONLYOFFICE 官方签名文档配置密钥、让前端携带 `token`。

### 文档缓存在哪里，重建容器会丢吗

转换缓存位于容器内 `/var/lib/onlyoffice/documentserver/App_Data`，属于镜像声明的 `/var/lib/onlyoffice` 匿名卷。未显式挂载时，重建容器后缓存清空并重新生成；需要保留时按「备份与升级」追加挂载。`license.lic` 放在 `Data` 目录不受影响。

### 可以使用 latest 吗

不要。本文使用 **`moqisoft/documentserver:10.0.0`**，见「标签怎么选」。

### `curl -s http://127.0.0.1:9090/info` 没有输出

实测刚启动时该地址可能暂时返回空。先看日志是否出现 `Generating AllFonts.js, please wait...Done`，出现后重试；仍为空时依次确认：`docker compose port documentserver 8000` 返回了宿主机映射端口；`curl -v http://127.0.0.1:9090/info` 能看到 HTTP 状态码；`9090` 未被其它进程占用。再用浏览器直接打开 `http://服务器IP:9090/info`，区分是服务本身还是本地转发问题。

### 日志开头提示 `Data/certs` 不存在

首次启动时 `./Data` 为空，容器会先报这一行再生成 WOPI 公私钥，后续使用不受影响。若多次重启后仍持续报错，检查挂载目录是否可写、`./Data` 是否被意外改成文件。

### AdminPanel 忘记密码或引导令牌过期

首次设置只能使用当前日志里的 Bootstrap code，有效期 1 小时，过期后重启 `ds:adminpanel` 获取新码。忘记密码时，欢迎页的管理面板弹窗提示在宿主机执行 `document-server-admin create-admin` 重新创建管理员，具体以官方 [管理面板指南](https://onlyoffice.moqisoft.com/docs/feature/adminpanel) 为准。

### 数据如何备份和迁移

按「备份与升级」打包 `Data`、`App_Data` 与 `compose.yaml`，在新机器恢复后启动 Compose。若把服务地址写进了上游系统，再同步更新业务系统里的文档服务地址。

## 命令速查

```bash
docker pull docker.xuanyuan.run/moqisoft/documentserver:10.0.0

cd /www/wwwroot/onlyoffice-cn
# 写入 compose.yaml 后：
docker compose up -d
docker compose ps
docker compose logs --tail 80 documentserver
curl -I http://127.0.0.1:9000/welcome/
curl -s http://127.0.0.1:9090/info

# 浏览器打开 http://服务器IP:9000/welcome/
# 可选示例：docker exec onlyoffice-cn sudo supervisorctl start ds:example
# 可选面板：docker exec onlyoffice-cn sudo supervisorctl start ds:adminpanel
# 面板引导令牌：docker compose logs --tail 30 documentserver | grep -i bootstrap

docker compose down
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [moqisoft/documentserver 镜像页](https://xuanyuan.cloud/r/moqisoft/documentserver?xy_from=onlyoffice-cn-docker-deploy) | [https://xuanyuan.cloud/r/moqisoft/documentserver](https://xuanyuan.cloud/r/moqisoft/documentserver?xy_from=onlyoffice-cn-docker-deploy) |
| [moqisoft/documentserver 中文镜像页](https://xuanyuan.cloud/zh/r/moqisoft/documentserver?xy_from=onlyoffice-cn-docker-deploy) | [https://xuanyuan.cloud/zh/r/moqisoft/documentserver](https://xuanyuan.cloud/zh/r/moqisoft/documentserver?xy_from=onlyoffice-cn-docker-deploy) |
| [moqisoft/documentserver 标签列表](https://xuanyuan.cloud/r/moqisoft/documentserver/tags?xy_from=onlyoffice-cn-docker-deploy) | [https://xuanyuan.cloud/r/moqisoft/documentserver/tags](https://xuanyuan.cloud/r/moqisoft/documentserver/tags?xy_from=onlyoffice-cn-docker-deploy) |
| [官方文档 · 安装部署](https://onlyoffice.moqisoft.com/docs/install/docker) | [https://onlyoffice.moqisoft.com/docs/install/docker](https://onlyoffice.moqisoft.com/docs/install/docker) |
| [官方文档 · 产品介绍](https://onlyoffice.moqisoft.com/docs/product/summary) | [https://onlyoffice.moqisoft.com/docs/product/summary](https://onlyoffice.moqisoft.com/docs/product/summary) |
| [官方文档 · 版本比较](https://onlyoffice.moqisoft.com/docs/product/compare) | [https://onlyoffice.moqisoft.com/docs/product/compare](https://onlyoffice.moqisoft.com/docs/product/compare) |
| [官方文档 · 更新日志](https://onlyoffice.moqisoft.com/docs/product/changelog) | [https://onlyoffice.moqisoft.com/docs/product/changelog](https://onlyoffice.moqisoft.com/docs/product/changelog) |
| [官方文档 · 常见问题](https://onlyoffice.moqisoft.com/docs/product/faq) | [https://onlyoffice.moqisoft.com/docs/product/faq](https://onlyoffice.moqisoft.com/docs/product/faq) |
| [官方文档 · 轻量模式](https://onlyoffice.moqisoft.com/docs/feature/lite) | [https://onlyoffice.moqisoft.com/docs/feature/lite](https://onlyoffice.moqisoft.com/docs/feature/lite) |
| [官方文档 · 子目录部署](https://onlyoffice.moqisoft.com/docs/feature/basepath) | [https://onlyoffice.moqisoft.com/docs/feature/basepath](https://onlyoffice.moqisoft.com/docs/feature/basepath) |
| [官方文档 · 管理面板](https://onlyoffice.moqisoft.com/docs/feature/adminpanel) | [https://onlyoffice.moqisoft.com/docs/feature/adminpanel](https://onlyoffice.moqisoft.com/docs/feature/adminpanel) |
| [Docker Hub · moqisoft/documentserver](https://hub.docker.com/r/moqisoft/documentserver) | [https://hub.docker.com/r/moqisoft/documentserver](https://hub.docker.com/r/moqisoft/documentserver) |
| [onlyoffice/documentserver 镜像页](https://xuanyuan.cloud/zh/r/onlyoffice/documentserver?xy_from=onlyoffice-cn-docker-deploy) | [https://xuanyuan.cloud/zh/r/onlyoffice/documentserver](https://xuanyuan.cloud/zh/r/onlyoffice/documentserver?xy_from=onlyoffice-cn-docker-deploy) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=onlyoffice-cn-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=onlyoffice-cn-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/onlyoffice-cn-docker-deploy?xy_from=onlyoffice-cn-docker-deploy)

*本文基于 [moqisoft/documentserver:10.0.0](https://xuanyuan.cloud/r/moqisoft/documentserver?xy_from=onlyoffice-cn-docker-deploy)，以 **10.0.0** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


