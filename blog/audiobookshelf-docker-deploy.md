# Docker 部署 Audiobookshelf：轻松搭建自托管有声书与播客服务器

![Docker 部署 Audiobookshelf：轻松搭建自托管有声书与播客服务器](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf.webp)

*分类: Docker部署教程 | 标签: Audiobookshelf,Docker,轩辕镜像,有声书,播客,自托管,私有化部署,部署教程 | 发布时间: 2026-12-29 13:18:56*

> Audiobookshelf 是一款面向有声书、播客与电子书用户的开源媒体服务器，旨在把音频、电子书与播客节目整理到同一套媒体库中，并通过多用户权限、跨设备进度同步和元数据匹配简化收听与资料管理。本文将介绍如何通过 Docker Compose 部署 Audiobookshelf，搭建私有有声书与播客媒体库，帮助个人、家庭与小团队集中管理音频与电子书资料、同步收听进度，适合 NAS、家庭服务器及内网共享等场景。

## Audiobookshelf 是什么

Audiobookshelf 是由 advplyr 发起并开源的自托管有声书与播客服务器，采用 GPL-3.0 许可证，服务端与 Android、iOS 客户端（目前为测试版）都在 GitHub 上公开维护。它把存放在磁盘上的有声书、电子书和播客节目整理成媒体库，通过网页或移动端 App 浏览、收听与阅读，并为每个用户单独保存收听进度。

与 Plex、Jellyfin 这类以影视为主的通用媒体服务器不同，Audiobookshelf 围绕有声书常见的多文件结构来组织内容：一本书可以是一整个 m4b，也可以是几十个 mp3 放在同一个文件夹里，章节、作者、系列、朗读者和收听进度都按书的维度管理。3.0 版本换用了新的 React 网页客户端，界面、播放器与电子书阅读器都有调整。

## Audiobookshelf 能做什么

- **统一管理有声书与电子书**：按作者、系列、语言、标签等维度浏览和搜索媒体库，支持 EPUB、PDF、CBR、CBZ 等电子书格式，也能把电子书发送到 Kindle 等阅读设备。
- **跨设备同步收听进度**：网页客户端、PWA 与 Android、iOS App 共用同一账号，收听进度按用户保存并同步，换设备可以接着听。
- **整理音频与元数据**：支持从本地标签、目录结构和 OPF、NFO 文件读取信息，也可以手动匹配或快速匹配在线元数据源，补齐封面、简介、系列与章节。
- **播客订阅与下载**：按名称搜索、RSS 链接或 OPML 批量添加播客，按需下载剧集，也可以为单个播客设置定时检查新剧集与保留数量。
- **音频处理与内容备份**：内置章节编辑器、多文件合并为单个 m4b、把元数据与封面嵌入音频文件等工具，并提供内容备份页面与自动备份选项。

## 为什么要使用 Audiobookshelf

有声书和播客的文件往往很散：有的书是一整个 m4b，有的是几十个 mp3 放在一个文件夹里；手机、平板和电脑各装一个播放器，进度各记各的。把这类目录交给通用媒体服务器时，多文件书籍容易被识别成好几本，章节、作者和系列信息也不完整；商业有声书平台则把内容锁定在自家应用里，下载的文件常常带 DRM，没法直接纳入自己的资料库。

Audiobookshelf 直接挂载现有目录，不需要把文件导入数据库，书库仍然是普通文件夹。它按「一本书一个文件夹」识别内容，解析章节、作者和系列，支持多用户各自保存收听进度，也允许集中整理元数据和封面。家里每个人可以单独开账号，小团队或内网环境也能把它当作内部音频资料库和播客归档。

它本身不提供远程访问和 HTTPS，公网使用要自行配置 VPN 或反向代理；播客页面只展示已经下载到服务器的剧集，不负责在线流式聚合；带 DRM 的商业有声书也无法直接放入媒体库。这些限制需要在部署前确认。

## 使用 Docker 部署 Audiobookshelf

Audiobookshelf 官方推荐用 Docker 运行。镜像里已经包含 Node.js 运行环境、FFmpeg 与 FFprobe、SQLite 扩展以及新版网页客户端，宿主机只需要准备好 Docker 环境和几个存放配置、元数据、有声书、播客的目录。如果要从公网访问，还要提前规划好带 HTTPS 与 WebSocket 支持的反向代理。

接下来用 Docker Compose 写好服务配置并启动容器，再通过浏览器创建 Root 用户、添加第一个媒体库并完成扫描。

---

## 环境要求

本文使用 **`advplyr/audiobookshelf:3.0.1`** 版本实测，命令在 **Ubuntu 24.04** Linux 下执行；使用 macOS 时，把工作目录换成 `~/docker/audiobookshelf`。

| 项目     | 建议                                                                                                          |
| ------ | ----------------------------------------------------------------------------------------------------------- |
| 系统     | Linux（正文在 Ubuntu 24.04 实测）或 macOS                                                                           |
| 架构     | 镜像支持 `linux/amd64` 与 `linux/arm64`                                                                          |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                                                        |
| 端口     | 宿主机 **13378** → 容器 **80**                                                                                   |
| 工作目录   | `/www/wwwroot/audiobookshelf`（macOS 用 `~/docker/audiobookshelf`）                                            |
| 数据卷    | `./config` → `/config`、`./metadata` → `/metadata`、`./audiobooks` → `/audiobooks`、`./podcasts` → `/podcasts` |
| 账号     | 无默认账号密码；首次访问时创建 Root 用户                                                                                     |
| 媒体目录   | 有声书与电子书放 `./audiobooks`，播客放 `./podcasts`，目录可以按需增减                                                           |
| 依赖     | 不需要额外的数据库容器                                                                                                 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=audiobookshelf-docker-deploy)。

先确认宿主机 **13378** 端口没有被占用：

```bash
ss -tlnp | grep ':13378\b'
```

命令没有输出表示端口空闲。若已被占用，只改 Compose 端口映射冒号前的宿主机端口，例如 `"13379:80"`，访问地址也随之改为 `http://服务器IP:13379`。

> **`/config` 不要放在网络挂载上**：`/config` 里保存 SQLite 数据库，官方文档要求该目录必须位于运行容器的本机磁盘，放到 NFS、SMB 等网络共享上可能导致性能下降甚至数据库损坏。媒体目录可以使用 NAS 或外接存储。

## 标签怎么选

新部署使用 **`3.0.1`**。它于 2026-12-22 发布，修复了 3.0.0 写入路由基础路径时的服务启动崩溃。

| 标签       | 说明                                            | 用于本文命令 |
| -------- | --------------------------------------------- | ------ |
| `3.0.1`  | 当前最新稳定版                                       | 是      |
| `3.0.0`  | v3 首个版本，换用新版 React 网页客户端；存在启动崩溃问题，已在 3.0.1 修复 | 否      |
| `2.39.0` | 2.x 系列当前最新版，仍使用旧的 Vue 网页客户端；仅在必须留在 2.x 时选择    | 否      |
| `latest` | 指向最新稳定版，当前与 `3.0.1` 相同，发版后会移动                 | 否      |
| `edge`   | 跟随 master 分支构建，适合尝鲜和测试新功能，不用于生产               | 否      |

镜像的版本号标签不带 `v` 前缀，命令里写 `3.0.1`，不要写成 `v3.0.1`。`latest` 当前虽然与 `3.0.1` 指向同一份镜像，但写进 Compose 后执行 `docker compose pull` 会带来未评估的升级，因此本文命令统一写具体版本号。完整列表见 [标签列表](https://xuanyuan.cloud/r/advplyr/audiobookshelf/tags?xy_from=audiobookshelf-docker-deploy)。

3.0 是主版本升级，部署前需要知道这几处变化：

- **新版网页客户端**：3.0.0 起用 React 客户端替换原来的 Vue 客户端，前端文件已经包含在镜像内，不需要单独部署。
- **旧版用户 API Token 已移除**：依赖旧 Token 的脚本、第三方工具或老客户端需要改用 API 密钥，升级前先确认这些工具是否兼容 v3。
- **默认基础路径仍为 `/audiobookshelf`**：直接访问根路径时返回 307，由服务按该基础路径提供界面；放在反向代理子路径下时，子路径固定为 `/audiobookshelf`。
- **升级前先备份**：先在原版本下备份 `config` 与 `metadata`，再切换镜像标签；如果新版本改动了数据库结构，回退时需要用升级前的备份恢复。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=audiobookshelf-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1
```

拉取输出如下（Ubuntu 实测）：

```text
3.0.1: Pulling from advplyr/audiobookshelf
da0a1c98e295: Pull complete
bb13f0333d2b: Pull complete
353d859d6d6d: Pull complete
b2c0fd336fa5: Pull complete
89e571ab220e: Pull complete
83945018ef1d: Pull complete
0dbba63f40a1: Pull complete
7460345495af: Pull complete
5f6b83e4efe1: Pull complete
9307922f94ec: Pull complete
44136fa355b3: Download complete
234b4a546990: Download complete
Digest: sha256:75bb72d40f0bc36791f24c3a1aef95cd4ddab3e1e39ad5eab9ea4fca91a9ef69
Status: Downloaded newer image for docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1
```

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1
```

输出（Ubuntu 实测）：

```text
IMAGE                                              ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1   75bb72d40f0b        653MB          153MB
```

镜像 ID 为 `75bb72d40f0b`，磁盘占用 653 MB，镜像内容体积 153 MB。

如果拉取时提示认证失败或权限不足，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=audiobookshelf-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=audiobookshelf-docker-deploy) 处理。

## Docker Compose 部署

工作目录使用 `/www/wwwroot/audiobookshelf`，macOS 用 `~/docker/audiobookshelf`。主路径启动一个 `audiobookshelf` 容器，配置、元数据、有声书和播客各自使用独立目录。

### 创建目录

官方镜像不使用 PUID、PGID 这类环境变量，默认以 root 运行。先创建四个目录并把属主改为 1000:1000，为后面可选的非 root 运行方式预留；按默认配置启动时，容器仍可正常读写。

```bash
sudo mkdir -p /www/wwwroot/audiobookshelf/{config,metadata,audiobooks,podcasts}
sudo chown -R 1000:1000 /www/wwwroot/audiobookshelf
cd /www/wwwroot/audiobookshelf
```

每个挂载点都应是独立目录，不要把 `audiobooks`、`podcasts` 放在 `config` 或 `metadata` 里面。

### 写入 compose.yaml

```bash
cat > compose.yaml <<'EOF'
services:
  audiobookshelf:
    image: docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1
    container_name: audiobookshelf
    restart: unless-stopped
    ports:
      - "13378:80"
    environment:
      TZ: Asia/Shanghai
    volumes:
      - ./config:/config
      - ./metadata:/metadata
      - ./audiobooks:/audiobooks
      - ./podcasts:/podcasts
    # 可选：以非 root 用户运行，需先把宿主机目录 chown 为对应用户
    # user: "1000:1000"
EOF
```

| 配置                         | 作用                                                                    |
| -------------------------- | --------------------------------------------------------------------- |
| `image`                    | 使用固定的 `3.0.1` 版本                                                      |
| `"13378:80"`               | 宿主机 **13378** → 容器 **80**；容器内固定监听 80，宿主机端口被占用时只改冒号前的端口，如 `"13379:80"` |
| `./config:/config`         | SQLite 数据库与数据库迁移脚本，保存用户、媒体库、设置与收听进度                                   |
| `./metadata:/metadata`     | 封面、作者图片、日志、缓存与备份，备份默认位于 `/metadata/backups`                           |
| `./audiobooks:/audiobooks` | 有声书与电子书目录；创建图书媒体库时填容器内路径 `/audiobooks`                                |
| `./podcasts:/podcasts`     | 播客目录；创建播客媒体库时填容器内路径 `/podcasts`                                       |
| `TZ`                       | 时区，设为 `Asia/Shanghai`，影响日志时间与定时任务                                     |
| `user`                     | 可选。默认注释掉；取消注释后容器以 `1000:1000` 运行，宿主机目录属主也要一致                          |

`/audiobooks` 与 `/podcasts` 只是容器内的挂载点名称，不是程序写死的路径。需要挂载更多书库目录时，在 `volumes` 里继续追加映射，然后在创建媒体库时填写对应的容器内路径。


### 启动与验证

```bash
cd /www/wwwroot/audiobookshelf
docker compose up -d
docker compose ps
docker compose logs --tail 80
```

`docker compose up -d` 的输出（Ubuntu 实测）：

```text
[+] up 2/2
 ✔ Network audiobookshelf_default Created
 ✔ Container audiobookshelf       Started
```

`docker compose ps` 中 `STATUS` 为 `Up`、`COMMAND` 以 `tini -- node dist-s…` 开头、端口一栏出现 `0.0.0.0:13378->80/tcp, [::]:13378->80/tcp`（Ubuntu 实测）：

```text
NAME             IMAGE                                              COMMAND                  SERVICE          CREATED          STATUS          PORTS
audiobookshelf   docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1   "tini -- node dist-s…"   audiobookshelf   20 seconds ago   Up 18 seconds   0.0.0.0:13378->80/tcp, [::]:13378->80/tcp
```

`docker compose logs --tail 80` 的关键输出（Ubuntu 实测，节选）：

```text
audiobookshelf  | Running in production mode.
audiobookshelf  | Options: CONFIG_PATH=/config, METADATA_PATH=/metadata, PORT=80, HOST=undefined, SOURCE=docker, ROUTER_BASE_PATH=/audiobookshelf
audiobookshelf  | [2026-12-29 12:58:23.264] INFO: [Server] Init v3.0.1
audiobookshelf  | [2026-12-29 12:58:23.264] INFO: [Server] Node.js Version: v24.24.0
audiobookshelf  | [2026-12-29 12:58:23.274] INFO: [Database] Initializing db at "/config/absdatabase.sqlite"
audiobookshelf  | [2026-12-29 12:58:23.900] INFO: [MigrationManager] Database is new. Skipping migrations.
audiobookshelf  | [2026-12-29 12:58:34.633] INFO: [Database] ANALYZE completed
audiobookshelf  | [2026-12-29 12:58:34.633] INFO: [Server] Serving from base path "/audiobookshelf"
audiobookshelf  | [2026-12-29 12:58:34.634] INFO: [TokenManager] JWT secret key not found, generating one
audiobookshelf  | [2026-12-29 12:58:34.839] INFO: [BackupManager] Auto Backups are disabled
audiobookshelf  | [2026-12-29 12:58:34.876] INFO: Using React client v1.1.0 at /app/client-react
audiobookshelf  | [2026-12-29 12:58:35.834] INFO: [Server] Next client basePath is "/audiobookshelf"
audiobookshelf  | [2026-12-29 12:58:36.485] INFO: Listening on port :80
```

日志显示应用版本为 v3.0.1，运行在 Node.js v24.24.0 上。首次启动时在 `/config/absdatabase.sqlite` 新建数据库（日志为 `Database is new. Skipping migrations.`），完成建表和触发器后执行 `ANALYZE`，随后生成 JWT 密钥；`Auto Backups are disabled` 表示自动备份默认关闭。出现 `Listening on port :80` 后即可访问，本次从启动到监听 80 端口约 13 秒。

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:13378/
```

实测返回 `307`，说明宿主机 13378 端口已转发到容器；日志中的 `Serving from base path "/audiobookshelf"` 与 `Next client basePath is "/audiobookshelf"` 表明界面挂在 `/audiobookshelf` 基础路径下。返回 `000` 或连接失败时，先确认 `docker compose ps` 为 `Up`，再看 `docker compose logs --tail 80`。

首次启动后，宿主机目录中会生成数据库与元数据文件：

```bash
ls -la /www/wwwroot/audiobookshelf/config /www/wwwroot/audiobookshelf/metadata
```

实测 `config` 下生成 `absdatabase.sqlite`（364544 字节）与 `migrations` 目录，`metadata` 下生成 `backups`、`cache`、`logs`、`streams` 四个子目录。这些文件由容器自行维护，不要手动放入同名文件。容器默认以 root 运行，新写入的文件属主是 `root`；如果之后要改用 `user: "1000:1000"`，切换前再执行一次 `sudo chown -R 1000:1000 /www/wwwroot/audiobookshelf`，把运行时生成的文件一起改属主。

## 浏览器首次初始化

```text
http://服务器IP:13378
```

本机访问用 `http://127.0.0.1:13378`。在云服务器上使用时，需要在安全组和宿主机防火墙放行 **13378/tcp**。只在内网使用时不必开放公网入口，也不建议把 13378 直接暴露到公网。

### 创建 Root 用户

Audiobookshelf 没有默认账号和密码，第一次打开会进入「服务器初始设置」页面。

![Audiobookshelf 首次访问：在服务器初始设置里选择简体中文，填写 root 用户名与密码](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-1.webp)

1. 在「默认服务器语言」中选择界面语言，例如「简体中文 (Simplified Chinese)」。
2. 在「创建 Root 用户」区域填写「用户名」「密码」「确认密码」。用户名默认填 `root`，可以改成你自己的管理员名称；密码留空会弹出无密码确认提示，不建议这样做。
3. 点击「提交」。创建完成后页面会跳到登录页，用刚才设置的账号登录。

提交后页面跳到登录页，输入用户名和密码，点「提交」登录：

![Audiobookshelf 登录页：填写用户名 root 与密码后点「提交」](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-2.webp)

登录后直接进入「设置 · 媒体库」页面，左侧可以切换通用、媒体库、用户、API 密钥、收听会话、备份等服务器设置，左下角显示版本 `v3.0.1`。首次使用会提示添加第一个媒体库：

![Audiobookshelf 设置 · 媒体库：首次登录后点「添加媒体库」或「添加第一个媒体库」](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-3.webp)

Root 用户拥有服务器管理权限，后续可在「用户」页创建普通账号并分配可访问的媒体库。首次登录后建议先到「备份」页手动创建一次备份，再按需开启自动备份。

### 创建媒体库并扫描

先把要整理的有声书或电子书放进宿主机的 `./audiobooks` 目录。Audiobookshelf 的规则是**一本书一个文件夹**：多文件组成的书必须单独放在一个文件夹里，单文件书籍可以直接放在媒体库根目录。示例：

```text
/www/wwwroot/audiobookshelf/audiobooks/
├── 三体/
│   ├── 01.mp3
│   └── 02.mp3
├── 人类简史.m4b
└── 银河帝国/
    ├── 基地/
    │   └── 基地.m4b
    └── 基地与帝国/
        └── 基地与帝国.m4b
```

文件夹名称可以带上作者、系列、卷号、出版年份与朗读者，例如 `作者/系列/1 - 书名 {朗读者}`，Audiobookshelf 会按目录结构解析这些信息；完整的目录与命名规则见 [目录结构文档](https://www.audiobookshelf.org/docs/documentation/libraries/book-library/directory-structure)。

1. 在媒体库设置页点击「添加媒体库」（首次使用也可以点「添加第一个媒体库」），打开「新建媒体库」窗口。
2. 在「详情」页签把「媒体类型」选为「图书」，填写「媒体库名称」，例如 `有声书`。图标可按需点选，「元数据提供商」默认为 Google Books，可以换成其他来源。
3. 在「文件夹」处填入容器内路径 `/audiobooks`，或者点「浏览文件夹」选择该目录。这里必须填容器内路径，不能填宿主机的 `/www/wwwroot/audiobookshelf/audiobooks`。

![Audiobookshelf 新建媒体库 · 详情：媒体类型选图书，填写媒体库名称，文件夹填 /audiobooks](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-4.webp)

4. 切到「设置」页签，按书库情况调整选项：「使用方形图书封面」把封面裁成方形，「自动扫描媒体库中的更改」在文件变动后自动入库；只放音频的书库可以打开「仅有声读物」；「匹配时跳过已有 ASIN 的图书」「匹配时跳过已有 ISBN 的图书」用于在线匹配时跳过已有对应编号的图书；「隐藏单书系列」「跳过“在追系列”中较早的图书」按系列展示习惯选择；需要阅读 epub 内嵌脚本时再开启「允许 epub 中包含脚本内容」。底部「剩余时间少于（秒）」默认为 `30`，剩余时间少于 30 秒时把项目记为已完成。

![Audiobookshelf 新建媒体库 · 设置：调整自动扫描、有声读物、匹配跳过规则与完成判定](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-5.webp)

5. 切到「扫描器」页签查看「元数据优先级」：列表从上到下依次是 Audiobookshelf metadata file、OPF file、desc.txt & reader.txt files、NFO file、Audio file meta tags OR ebook metadata、Folder structure。排在前面的来源优先级更高，会覆盖后面的来源；书库目录规范时保持默认顺序即可。

![Audiobookshelf 新建媒体库 · 扫描器：查看并调整元数据来源的优先顺序](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-6.webp)

6. 需要定时扫描时切到「计划任务」页签，勾选「启用」，选择间隔与时间，例如「每周」星期一 `00:00`。窗口下方会显示计划表达式和下次运行时间；不需要定时扫描时保持未勾选。

![Audiobookshelf 新建媒体库 · 计划任务：按周定时扫描并查看下次运行时间](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-7.webp)

7. 确认后点击「创建」。创建完成后媒体库会扫描该目录，书籍出现在书架或列表视图中。没有自动扫描时，在媒体库菜单里点「扫描」或「重新扫描」；扫描进度和结果可在任务列表中查看。

需要管理播客时，用同样的方法再建一个媒体类型为「播客」的媒体库，文件夹填 `/podcasts`。之后在播客媒体库里通过搜索、RSS 链接或 OPML 添加节目，再把需要的剧集下载到服务器。

## 主界面与核心功能

### 浏览、播放与进度同步

登录后进入媒体库主页，可以按媒体库、合集、系列、作者与播放列表切换视图，并用搜索框按书名、作者、系列等信息检索。点开一本书进入详情页，可以看到封面、简介、章节、音频文件列表与收听进度；点击播放后，网页播放器支持章节跳转、倍速播放、定时关闭与书签。

收听进度按用户保存在数据库中。用同一账号登录其他浏览器、手机 App 或 PWA，会从上次的位置继续播放；移动端连接服务器时填写服务器地址与账号密码即可。

### 元数据匹配与封面

扫描阶段只会读取本地信息：文件夹结构、音频标签、`metadata.json`、OPF、NFO、`desc.txt` 与 `reader.txt` 等，不会自动联网补全。需要在线元数据时，在书籍详情页发起「匹配」或「快速匹配」，选择搜索结果并勾选要采用的字段；也可以在媒体库设置里对整库执行「匹配图书」。

匹配得到的封面与元数据保存在 `./metadata` 与 SQLite 数据库中，每个媒体库项目还会在 `/metadata/items` 下保存一份 `metadata.json`。编辑界面里可以批量修改多本书的字段，也可以把元数据、封面嵌入音频文件；嵌入操作会改写原文件，工具提供备份选项，备份文件放在 `/metadata/cache/items`，不会自动清理，需要定期处理。

### 上传、自动扫描与播客

除了直接把文件拷进宿主机目录，也可以在媒体库页面点击上传，把电子书或音频文件上传到指定的媒体库文件夹；上传文件夹时会按「一本书一个文件夹」的规则落盘。「自动扫描媒体库中的更改」在服务器「通用」设置与新建媒体库的「设置」页签里都处于开启状态，由文件监听器发现新增或变动的文件；也可以关闭它，改用「计划任务」页签配置定时扫描。文件监听不适用于所有文件系统（例如 NFS），这类挂载需要改用定时扫描。

播客媒体库只显示已经下载到服务器的剧集。添加播客后不会默认自动下载新节目，需要在播客的菜单里手动选择剧集下载，或者进入「计划」设置检查频率、每次抓取数量与保留集数。保留集数与 RSS 抓取失败的处理规则见「常见问题 FAQ」。

### 音频工具与电子书

音频书籍的详情页提供章节编辑、章节查找、合并音频文件为单个 m4b 等工具；合并与嵌入元数据会占用 CPU，执行前确保磁盘空间充足并保留原文件备份。电子书方面，Audiobookshelf 支持基础的 EPUB、PDF、CBR、CBZ 阅读，支持把电子书发送到 Kindle 等设备；电子书元数据不支持像音频那样嵌入改写。

### 多用户与权限

在服务器设置的「用户」页可以创建管理员或普通用户，为每个用户单独选择可访问的媒体库和权限。普通用户只能看到被授权的媒体库，收听进度互不影响；管理员可以管理媒体库、用户、备份与 API 密钥。需要给第三方工具或脚本授权时，在用户设置里创建 API 密钥。

## 安全、备份与升级

### 安全建议

- **不要直接暴露 13378**：Audiobookshelf 只提供 HTTP，没有内置 HTTPS。公网访问请放在 Nginx、Caddy 等反向代理后面并启用 HTTPS；反向代理与容器在同一台机器时，把端口映射改为 `"127.0.0.1:13378:80"`，只监听回环地址。
- **反向代理必须支持 WebSocket**：Audiobookshelf 用 WebSocket 推送播放与同步事件，代理未转发 `Upgrade` 与 `Connection` 头时，页面可能能打开，但播放进度、实时状态等功能会异常。登录后日志会出现客户端连接 `/audiobookshelf/socket.io` 的 `[SocketAuthority]` 记录，可用来确认 WebSocket 是否通畅。
- **子路径固定为 `/audiobookshelf`**：使用独立域名或根路径最简单；如果必须挂在子路径下，路径只能是 `/audiobookshelf`，不要改成其他名称。
- **收紧账密与权限**：Root 用户使用强密码；给家人或同事单独开普通账号，不要共用管理员账号。镜像默认以 root 运行，需要更低权限时可以设置 `user: "1000:1000"` 并把四个数据目录 `chown` 给同一用户。
- **保护数据库目录**：定期备份 `config` 与 `metadata`；`/config` 保持在本机磁盘，媒体目录如果放在网络共享上，共享中断时扫描与播放会失败。

### 反向代理示例

以下片段来自官方 Nginx 文档，放到已配置好 HTTPS 证书的 `server` 块中；容器与 Nginx 在同一台机器时保持 `proxy_pass` 的地址，不在同一台机器时把它换成运行容器的主机 IP 与端口，并保留 WebSocket 相关的请求头：

```nginx
location / {
    proxy_pass http://127.0.0.1:13378;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    client_max_body_size 10240M;
}
```

`client_max_body_size` 用来避免上传大体积音频时出现 `413 Request Entity Too Large`。使用其他反向代理时，同样需要开启 WebSocket 转发与足够大的请求体上限。

### 备份与恢复

Audiobookshelf 在页面内提供备份管理，入口在服务器设置的「备份」。备份位置默认是 `/metadata/backups`，备份内容包含用户、用户进度、媒体库项目详细信息、服务器设置，以及 `metadata/items` 与 `metadata/authors` 中的图片，**不包含有声书、电子书和播客等媒体文件**，媒体文件需要另外备份。

自动备份默认关闭（启动日志为 `Auto Backups are disabled`）。需要时打开「自动备份」并设置要保留的备份个数与最大备份大小，页面默认显示 `2` 与 `1`；这两项填 `0` 表示不限制。也可以随时点「创建备份」手动备份，或点「上传备份」把本地备份文件传到服务器：

![Audiobookshelf 设置 · 备份：查看备份位置 /metadata/backups，开启自动备份或手动创建备份](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-8.webp)

在不停止服务的情况下做整目录备份可能得到不一致的文件，建议先停容器再打包：

```bash
cd /www/wwwroot/audiobookshelf
docker compose stop
sudo tar -czf /www/wwwroot/audiobookshelf-backup-$(date +%Y%m%d).tar.gz config metadata
docker compose start
```

需要从页面备份恢复时，打开服务器设置的备份页面，选择对应日期的备份执行恢复；恢复会覆盖当前数据库与封面，操作前先额外保留一份当前备份。如果页面无法恢复，可以按官方文档手动解压备份文件，把其中的 `absdatabase.sqlite` 复制回 `config`，再把 `metadata-authors`、`metadata-items` 分别放回 `metadata/authors` 与 `metadata/items`，操作期间保持容器停止。v3 的备份包只接受 `absdatabase.sqlite`，旧版 `audiobookshelf.sqlite` 命名的备份需要先在旧版本恢复并升级。

### 通用设置

服务器设置的「通用」页面集中了运行偏好。「存储」决定封面、元数据是否与项目文件放在一起；「扫描器」控制是否解析副标题、查找封面、首选匹配的元数据与自动扫描媒体库中的更改；「网页客户端」提供 Chromecast 支持与 iframe 嵌入开关；「显示」可选首页与媒体库是否使用书架视图、排序时是否忽略前缀；此外可以设置日期格式、时间格式、界面语言与允许的跨域来源：

![Audiobookshelf 设置 · 通用：存储、扫描器、网页客户端、显示与语言、跨域来源](https://img.xuanyuan.cloud/docker/blog/audiobookshelf/audiobookshelf-9.webp)

这些选项按需调整，界面语言也可以在创建 Root 用户时选择，后续在 Language 里修改。「允许的跨域来源」只在有其他站点需要调用接口时填写，留空表示不额外放行。


### 升级与回退

升级前先按「备份与恢复」完成备份，然后把 `compose.yaml` 中的 `image:` 改为新的版本标签，再执行官方给出的升级命令：

```bash
cd /www/wwwroot/audiobookshelf
docker compose pull
docker compose down
docker compose up --detach
docker compose logs --tail 100
```

升级后如果启动异常，把 `image:` 改回原来的版本标签并重新 `docker compose up -d`；如果新版本已经迁移了数据库，先恢复升级前的 `config` 与 `metadata` 备份再启动旧版本。从 2.x 升到 3.x 前还要确认依赖旧版 API Token 的工具已经改用 API 密钥，旧版前端书签会跳转到新版对应页面。

## 备选：docker run

没有 Compose 或只想临时体验时，可以用 `docker run`。目录、端口与版本都与 Compose 主路径保持一致；已经用 Compose 启动过同名容器时，先在 Compose 工作目录执行 `docker compose down`，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/audiobookshelf/{config,metadata,audiobooks,podcasts}
sudo chown -R 1000:1000 /www/wwwroot/audiobookshelf

docker run -d \
  --name audiobookshelf \
  --restart unless-stopped \
  -p 13378:80 \
  -e TZ=Asia/Shanghai \
  -v /www/wwwroot/audiobookshelf/config:/config \
  -v /www/wwwroot/audiobookshelf/metadata:/metadata \
  -v /www/wwwroot/audiobookshelf/audiobooks:/audiobooks \
  -v /www/wwwroot/audiobookshelf/podcasts:/podcasts \
  docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1
```

启动后访问 `http://服务器IP:13378`，首次访问同样会进入创建 Root 用户的页面。长期运行建议改用 Compose 管理配置与升级。

## 常见问题 FAQ

**Q1：浏览器打不开 `http://服务器IP:13378`？**

先在本机执行 `curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:13378/`。返回 `307` 说明服务已在运行，再从安全组、防火墙与访问地址排查；返回 `000` 时先执行 `docker compose ps`，确认容器为 `Up`、端口一栏有 `13378->80/tcp`，再看 `docker compose logs --tail 80` 是否有报错。宿主机 13378 被占用时，把端口映射改成 `"13379:80"` 再执行 `docker compose up -d`。浏览器能打开页面但接口报错时，检查反向代理是否转发了 WebSocket 请求头。

**Q2：默认账号密码是什么？忘记 Root 密码怎么办？**

没有默认账号密码，首次访问时自行创建 Root 用户。普通用户的密码可以由管理员在「用户」页重置；Root 密码忘记时，官方做法是停止容器，用 SQLite 工具打开 `config/absdatabase.sqlite`，在 `users` 表中找到 Root 用户记录，把 `pash` 列改为 `NULL`，保存后启动容器，即可用空密码登录并重设密码。修改数据库前先复制一份 `config` 目录。

**Q3：为什么扫描后书籍被合并成了一本，或者一直不显示？**

常见原因是目录结构不符合「一本书一个文件夹」的规则，例如把某本书的 mp3 直接放在作者目录下，和该目录下的其他书混在了一起。先按 [目录结构文档](https://www.audiobookshelf.org/docs/documentation/libraries/book-library/directory-structure) 整理文件；已经错误合并的书需要在界面里从媒体库移除，再重新扫描。还要确认媒体库文件夹填的是容器内路径 `/audiobooks`，而不是宿主机路径。

**Q4：匹配不到封面和元数据，或者匹配结果不对？**

扫描只读取本地文件与目录信息，联网补全需要手动触发「匹配」或「快速匹配」。先在书籍详情页尝试手动匹配，换一个「元数据提供商」再搜索；批量匹配可以在媒体库设置菜单里执行「匹配图书」。如果本地标签或目录名和实际书籍不一致，先在详情页修正书名、作者、ASIN 等信息再匹配。匹配前了解媒体库的元数据优先级，避免 `metadata.json` 或目录结构覆盖刚匹配到的字段。

**Q5：上传或扫描时报权限错误，或文件无法读取？**

默认配置下容器以 root 运行，通常不会遇到宿主机目录权限问题；如果启用了 `user: "1000:1000"`，宿主机四个数据目录以及媒体文件都要让 UID 1000 可读写：

```bash
sudo chown -R 1000:1000 /www/wwwroot/audiobookshelf
```

如果你的宿主机用户不是 1000，把 `chown` 数字和 Compose 里的 `user:` 一起改成实际值。使用 NAS 挂载时还要确认共享目录对容器运行用户可读。

**Q6：怎么从公网访问，或者挂到已有域名下？**

Audiobookshelf 本身不提供远程访问和证书管理，需要自己配 VPN 或反向代理。反向代理要开启 HTTPS 与 WebSocket，并设置足够大的上传体积上限，配置见「安全、备份与升级」中的「反向代理示例」。子路径部署只支持 `/audiobookshelf` 这一个固定路径，建议直接用独立子域名指向宿主机 13378 端口。

**Q7：播客添加后为什么看不到剧集，或者没有自动下载新节目？**

Audiobookshelf 只展示并播放已经下载到服务器的剧集，未下载的节目不会出现在媒体库里。添加播客后需要在节目菜单里手动选择剧集下载，或到「计划」里配置检查频率、每次抓取数量与保留集数；自动抓取默认关闭。保留集数设为正数后，每次检查最多删除一集最旧的本地剧集，且不考虑是否已收听。连续 24 次无法访问 RSS 源时，该播客的计划会自动停用，需要重新开启。

**Q8：自建 RSS 播客或局域网里的播客源添加失败？**

出于 SSRF 防护，Audiobookshelf 默认不允许添加指向本机或内网 IP 的播客源。自建播客需要给容器加上环境变量 `DISABLE_SSRF_REQUEST_FILTER=1`；如果只想放行个别域名，可以用 `SSRF_REQUEST_FILTER_WHITELIST` 配置白名单。前者会放宽安全限制，只在明确需要时开启。

**Q9：升级后启动报 `Cannot find module '/index.js'` 或 `MODULE_NOT_FOUND`？**

这类错误常见于群晖 Container Manager、Portainer 等管理器缓存了旧容器配置。让管理器重新创建容器即可：Portainer 里对 stack 执行 Recreate 或重新部署，群晖里停止容器后执行重置操作。注意重置会删除容器内没有挂载到宿主机的文件，四个数据目录已按本文挂载时不受影响。

**Q10：备份文件里为什么没有有声书？**

页面备份只包含 SQLite 数据库和 `metadata` 中的封面等元数据，不包含媒体文件，也不包含媒体库项目文件夹里的封面。有声书、电子书与播客文件需要单独备份，或者依赖你的 NAS 快照、存储备份方案。

**Q11：需要给容器加 healthcheck 吗？**

官方文档不建议在没有外部监控时添加健康检查，`restart: unless-stopped` 已经能在进程异常退出后拉起容器，反复探测只会增加日志噪声。如果确实要加，镜像里只有 `wget`，没有 `curl`，健康检查命令要用 `wget` 并指向容器内的 80 端口。

**Q12：拉取镜像返回 401、402、403 或 429？**

401 表示未认证或凭证失败，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=audiobookshelf-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=audiobookshelf-docker-deploy) 处理；402 表示流量用尽，见 [充值](https://xuanyuan.cloud/recharge?xy_from=audiobookshelf-docker-deploy)；429 表示请求次数达到当前版本上限；其他错误见 [常见问题](https://xuanyuan.cloud/faq?xy_from=audiobookshelf-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1

cd /www/wwwroot/audiobookshelf
# macOS：cd ~/docker/audiobookshelf
docker compose up -d
docker compose ps
docker compose logs -f --tail 100
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:13378/

# 浏览器访问 http://服务器IP:13378
# 首次访问创建 Root 用户，登录后在「媒体库」添加图书媒体库，文件夹填 /audiobooks

docker compose down
```

备选：

```bash
docker run -d --name audiobookshelf --restart unless-stopped \
  -p 13378:80 \
  -e TZ=Asia/Shanghai \
  -v /www/wwwroot/audiobookshelf/config:/config \
  -v /www/wwwroot/audiobookshelf/metadata:/metadata \
  -v /www/wwwroot/audiobookshelf/audiobooks:/audiobooks \
  -v /www/wwwroot/audiobookshelf/podcasts:/podcasts \
  docker.xuanyuan.run/advplyr/audiobookshelf:3.0.1
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [advplyr/audiobookshelf 镜像页](https://xuanyuan.cloud/zh/r/advplyr/audiobookshelf?xy_from=audiobookshelf-docker-deploy) | [https://xuanyuan.cloud/zh/r/advplyr/audiobookshelf](https://xuanyuan.cloud/zh/r/advplyr/audiobookshelf?xy_from=audiobookshelf-docker-deploy) |
| [advplyr/audiobookshelf 概览](https://xuanyuan.cloud/r/advplyr/audiobookshelf?xy_from=audiobookshelf-docker-deploy) | [https://xuanyuan.cloud/r/advplyr/audiobookshelf](https://xuanyuan.cloud/r/advplyr/audiobookshelf?xy_from=audiobookshelf-docker-deploy) |
| [advplyr/audiobookshelf 标签列表](https://xuanyuan.cloud/r/advplyr/audiobookshelf/tags?xy_from=audiobookshelf-docker-deploy) | [https://xuanyuan.cloud/r/advplyr/audiobookshelf/tags](https://xuanyuan.cloud/r/advplyr/audiobookshelf/tags?xy_from=audiobookshelf-docker-deploy) |
| [GitHub · audiobookshelf/audiobookshelf](https://github.com/audiobookshelf/audiobookshelf) | [https://github.com/audiobookshelf/audiobookshelf](https://github.com/audiobookshelf/audiobookshelf) |
| [Audiobookshelf 官方文档](https://www.audiobookshelf.org/docs/) | [https://www.audiobookshelf.org/docs/](https://www.audiobookshelf.org/docs/) |
| [Docker 安装文档](https://www.audiobookshelf.org/docs/documentation/install/docker) | [https://www.audiobookshelf.org/docs/documentation/install/docker](https://www.audiobookshelf.org/docs/documentation/install/docker) |
| [媒体库目录结构](https://www.audiobookshelf.org/docs/documentation/libraries/book-library/directory-structure) | [https://www.audiobookshelf.org/docs/documentation/libraries/book-library/directory-structure](https://www.audiobookshelf.org/docs/documentation/libraries/book-library/directory-structure) |
| [备份与恢复文档](https://www.audiobookshelf.org/docs/documentation/server-management/backups) | [https://www.audiobookshelf.org/docs/documentation/server-management/backups](https://www.audiobookshelf.org/docs/documentation/server-management/backups) |
| [v3.0.1 发布说明](https://github.com/audiobookshelf/audiobookshelf/releases/tag/v3.0.1) | [https://github.com/audiobookshelf/audiobookshelf/releases/tag/v3.0.1](https://github.com/audiobookshelf/audiobookshelf/releases/tag/v3.0.1) |
| [Docker Hub · advplyr/audiobookshelf](https://hub.docker.com/r/advplyr/audiobookshelf) | [https://hub.docker.com/r/advplyr/audiobookshelf](https://hub.docker.com/r/advplyr/audiobookshelf) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=audiobookshelf-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=audiobookshelf-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/audiobookshelf-docker-deploy?xy_from=audiobookshelf-docker-deploy)

*本文基于 [advplyr/audiobookshelf:3.0.1](https://xuanyuan.cloud/zh/r/advplyr/audiobookshelf?xy_from=audiobookshelf-docker-deploy)，以 **3.0.1** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


