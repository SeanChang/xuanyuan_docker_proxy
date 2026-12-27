# Docker 部署 Calibre-Web 中文增强版：轻松搭建带格式转换的电子书管理平台

![Docker 部署 Calibre-Web 中文增强版：轻松搭建带格式转换的电子书管理平台](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong.webp)

*分类: Docker部署教程 | 标签: Calibre-Web,Docker,轩辕镜像,电子书管理,私有化部署,部署教程 | 发布时间: 2026-12-26 21:54:29*

> Calibre-Web 中文增强版（镜像 johngong/calibre-web）是基于开源 Calibre-Web 打包的电子书管理镜像，面向已有 Calibre 书库的个人用户与家庭用户，旨在把书库浏览、在线阅读、格式转换与自动导入集中在同一套服务中，并通过预置中文界面与转换工具路径减少初始配置。本文将介绍如何通过 Docker Compose 快速部署 johngong/calibre-web，搭建中文电子书管理平台，帮助读者更高效地管理书库、转换电子书格式并批量入库，适合家庭书库、NAS 自托管及下载目录自动归档等场景。

## Calibre-Web 中文增强版是什么

Calibre-Web 中文增强版是社区维护者 johngong 基于开源项目 Calibre-Web 打包的 Docker 镜像，构建脚本与使用说明放在 GitHub 仓库 gshang2017/docker。镜像把 Calibre-Web 0.6.28、完整 Calibre 8.16.2（含 ebook-convert 转换工具）、Kepubify 5.1.0 与 Unrar 集成在同一个容器里，让你通过浏览器管理磁盘上的 Calibre 书库，适合在群晖等 NAS 或 Linux 服务器上长期运行。

与只包含 Calibre-Web 网页前端的镜像不同，这个镜像首次启动时会自动创建空书库，并把书库路径、转换工具路径和中文界面写入初始配置；它还内置了监听自动导入目录的入库进程，以及可选的 calibre-server 服务。镜像仍然使用标准 Calibre 书库目录和数据库格式，可以与 Calibre 桌面、其他 Calibre-Web 镜像共用同一套书库，但同一时间只应让一个程序写入书库。

## Calibre-Web 中文增强版能做什么

- **管理书库与在线阅读**：按作者、标签、系列、语言等分类浏览和搜索书籍，编辑元数据、下载文件，也可以在浏览器里在线阅读 EPUB、PDF 等格式。
- **网页端格式转换**：镜像内置完整 Calibre 转换程序与 Kepubify，在书籍详情页就能发起 EPUB、MOBI、AZW3、PDF 等格式之间的转换。
- **监听目录自动入库**：默认开启自动导入监听，把电子书文件放进自动导入目录，容器会将其加入书库。
- **可选 calibre-server**：需要第二个书库入口时开启 calibre-server，它与 Calibre-Web 共用书库目录，可以单独设置访问账号和密码，也支持上传图书。
- **中文界面、多用户与 OPDS**：首次启动默认使用简体中文界面，可通过环境变量让 Calibre 使用中文书名与作者目录；支持多用户权限控制，并提供 OPDS 目录给阅读器 App 订阅。

## 为什么要使用 Calibre-Web 中文增强版

只用纯网页版 Calibre-Web 或只打包网页前端的镜像时，网页负责借阅和管理；想把 EPUB 转成 MOBI 或 PDF、把下载目录里的新书批量入库、让界面和目录默认中文，往往还要额外安装 Calibre 转换层、手工网页上传或逐项修改配置。Calibre 桌面以图形界面为主，不适合长期挂在 NAS 上，也不建议和网页端同时写同一个书库数据库。

这个镜像把转换工具、自动导入监听、中文初始化和 calibre-server 一起装好，首次启动就预设好书库路径与转换工具路径，适合已经在用 Calibre 书库、希望少配几步的家庭用户和小型团队。代价是镜像比纯 Web 前端大（amd64 约 583 MB，同站的 linuxserver/calibre-web 约 265 MB），而且自动导入会在入库后删除原文件；只需要最轻量网页借阅时，linuxserver/calibre-web 镜像已经够用。

## 使用 Docker 部署 Calibre-Web 中文增强版

镜像已经把 Calibre-Web、Calibre 转换工具和 calibre-server 打包在一起，宿主机只需要准备 Docker 运行环境，并为书库、配置和自动导入分别准备目录。如果要启用 calibre-server，还要提前确定访问账号和密码。

接下来用 Docker Compose 写入服务配置，设置运行用户、中文界面、自动导入等参数，启动容器后验证服务响应，再在浏览器里完成首次登录和上传设置。

---

## 环境要求

本文以 **`johngong/calibre-web:0.6.28-8.16.2`** 为部署版本，命令按 **Ubuntu 24.04** Linux 编写；使用 macOS 时，把正文的 `/www/wwwroot/calibre-web-johngong` 换成 `~/docker/calibre-web-johngong`。

| 项目     | 建议                                                                                                                          |
| ------ | --------------------------------------------------------------------------------------------------------------------------- |
| 系统     | Linux（正文按 Ubuntu 24.04 书写）或 macOS                                                                                           |
| 架构     | 镜像提供 `linux/amd64`、`linux/arm64`、`linux/arm/v7`；arm 版 ebook-convert 可能无法转换 PDF                                              |
| Docker | Docker Engine 与 Compose V2（`docker compose`）                                                                                |
| 内存     | 仅网页管理建议至少 1 GB；使用格式转换或 calibre-server 时建议 2 GB 以上                                                                           |
| 磁盘     | amd64 镜像下载约 583 MB，实测解压后磁盘占用 2.27 GB；书库与备份另计                                                                                |
| 端口     | 宿主机 **8083** → 容器 **8083**（Calibre-Web）；启用 calibre-server 时再发布宿主机 **8080** → 容器 **8080**                                    |
| 工作目录   | `/www/wwwroot/calibre-web-johngong`（macOS 用 `~/docker/calibre-web-johngong`）                                                |
| 数据目录   | `./config` → `/config`、`./library` → `/library`、`./autoaddbooks` → `/autoaddbooks`                                          |
| 默认账号   | `admin` / `admin123`，登录后立即修改                                                                                                |
| 书库初始化  | 首次启动自动生成空的 `metadata.db` 并预设书库路径 `/library`，无需手工下载空库                                                                        |
| 转换工具   | 内置 Calibre **8.16.2**（`/usr/local/bin/ebook-convert`）、Kepubify **5.1.0**（`/usr/local/bin/kepubify`）、Unrar（`/usr/bin/unrar`） |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=calibre-web-johngong-docker-deploy)。

先确认端口占用与当前用户 UID/GID：

```bash
ss -tlnp | grep -E ':(8083|8080)\b'
id
```

**8083** 或 **8080** 已被占用时，只改端口映射左侧的宿主机端口，例如把 `"8083:8083"` 改成 `"18083:8083"`、把 `"8080:8080"` 改成 `"18080:8080"`，访问地址也随之改变。容器内的 `CALIBRE_PORT` 默认 8083、`CALIBRE_SERVER_PORT` 默认 8080，映射右侧不要跟着改。把 `id` 输出中的 UID/GID 填入 Compose 的 `UID`、`GID`，并让三个数据目录属于同一用户；正文以 **1000:1000** 为例。

## 标签怎么选

镜像标签采用 `{Calibre-Web 版本}-{Calibre 版本}` 的命名方式。新部署使用 **`0.6.28-8.16.2`**，它是当前最新的具体版本，包含 Calibre-Web 0.6.28、Calibre 8.16.2 与 Kepubify 5.1.0。

| 标签                              | 说明                                                        | 用于本文命令 |
| ------------------------------- | --------------------------------------------------------- | ------ |
| `0.6.28-8.16.2`                 | 当前最新具体版本：Calibre-Web 0.6.28、Calibre 8.16.2、Kepubify 5.1.0 | 是      |
| `latest`                        | 目前与 `0.6.28-8.16.2` 指向同一组平台镜像，下次发版就会移动                    | 否      |
| `0.6.27-8.16.2`                 | 上一版本：Calibre-Web 0.6.27、Calibre 8.16.2                    | 否      |
| `0.6.26-8.16.2`                 | 更早的 8.16.2 配套版本                                           | 否      |
| `0.6.26-8.0.1`、`0.6.25-8.0.1` 等 | 历史版本，Calibre 为 8.0.x 或更早                                  | 否      |

`0.6.28-8.16.2` 与 `latest` 目前指向同一组镜像，但 `latest` 会随上游发版移动，写进 Compose 后执行 `docker compose pull` 可能带来未评估的升级，因此本文命令统一写 `0.6.28-8.16.2`。如果镜像页顶部的简介与标签列表不一致，以 [标签列表](https://xuanyuan.cloud/r/johngong/calibre-web/tags?xy_from=calibre-web-johngong-docker-deploy) 和镜像内实际组件版本为准。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=calibre-web-johngong-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
```

Ubuntu 24.04 实测输出：

```text
0.6.28-8.16.2: Pulling from johngong/calibre-web
dd79c0cbdbb9: Pull complete
74c614fb2c68: Pull complete
a35401d30789: Pull complete
44136fa355b3: Already exists
cf28bb800c9d: Download complete
Digest: sha256:c6228ba436c129c9d0ca381a5d1e1985da14a7f7636d13a4202ecd8dfd072372
Status: Downloaded newer image for docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
```

`44136fa355b3` 这一层在测试机上已经存在，所以显示 `Already exists`；干净机器上会正常下载，最终 Digest 与体积不变。

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
```

实测输出：

```text
IMAGE                                                    ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2   c6228ba436c1       2.27GB          583MB
```

`CONTENT SIZE` 583 MB 是下载体积，`DISK USAGE` 2.27 GB 是解压后占用磁盘的空间，书库与备份的空间另计。如果拉取时提示认证失败或权限不足，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=calibre-web-johngong-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=calibre-web-johngong-docker-deploy) 处理。

## Docker Compose 部署

工作目录使用 `/www/wwwroot/calibre-web-johngong`，macOS 用 `~/docker/calibre-web-johngong`。主路径启动一个 `calibre-web` 容器，默认不开启 calibre-server；需要 calibre-server 时按后文「可选：启用 calibre-server」调整。

### 创建目录

自动导入目录里的文件在入库后会被删除，而且启动脚本不检查入库是否成功就清空目录，所以只把待导入的副本放进 `autoaddbooks`，不要放唯一原件。不需要自动导入时，把后文 Compose 中的 `ENABLE_AUTOADDBOOKS` 改为 `"false"` 即可。

```bash
sudo mkdir -p /www/wwwroot/calibre-web-johngong/{config,library,autoaddbooks}
sudo chown -R 1000:1000 /www/wwwroot/calibre-web-johngong
cd /www/wwwroot/calibre-web-johngong
```

`id` 输出不是 1000 时，把 `chown` 的 `1000:1000` 和 Compose 里的 `UID`、`GID` 一起改成你的值。`library` 可以是空目录，容器首次启动会自行创建空的 `metadata.db`。已有 Calibre 书库时，把书库根目录下的 `metadata.db` 和作者子目录整体拷入 `./library`，或者把卷指向现有书库的绝对路径；同时停掉会写同一个书库的 Calibre 桌面或其他 Calibre-Web 容器。


### 写入 compose.yaml

```bash
cat > compose.yaml <<'EOF'
services:
  calibre-web:
    image: docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
    container_name: calibre-web
    restart: unless-stopped
    ports:
      - "8083:8083"
    environment:
      UID: "1000"
      GID: "1000"
      TZ: Asia/Shanghai
      CALIBRE_WEB_LANGUAGE: zh_Hans_CN
      CALIBRE_ASCII_FILENAME: "true"
      ENABLE_AUTOADDBOOKS: "true"
      ENABLE_CALIBRE_SERVER: "false"
    volumes:
      - ./config:/config
      - ./library:/library
      - ./autoaddbooks:/autoaddbooks
EOF
```

| 配置 | 作用 |
|------|------|
| `image` | 固定使用 `0.6.28-8.16.2` 版本 |
| `"8083:8083"` | 宿主机 **8083** → 容器 **8083**；宿主机端口被占用时只改左侧，如 `"18083:8083"` |
| `./config:/config` | 保存 Calibre-Web 的 `app.db`（容器内 `/config/calibre-web`）、calibre-server 配置（`/config/calibre-server`）与 PDF 转换字体（`/config/fonts`） |
| `./library:/library` | Calibre 书库，包含 `metadata.db` 与作者、书籍目录 |
| `./autoaddbooks:/autoaddbooks` | 自动导入监听目录，放入文件后由容器调用 `calibredb` 入库 |
| `UID` / `GID` | 容器内运行用户 `calibre` 的 UID 与 GID，默认 `1000`，要与目录属主一致 |
| `TZ` | 时区，默认 `Asia/Shanghai`，影响日志时间与 calibre-server 定时重启任务 |
| `CALIBRE_WEB_LANGUAGE` | 首次创建 `app.db` 时写入的默认界面语言，默认 `zh_Hans_CN`，可选 `en` 等 |
| `CALIBRE_ASCII_FILENAME` | `"true"` 时书库目录使用拼音式 ASCII 命名；设为 `"false"` 时允许中文书名与作者目录 |
| `ENABLE_AUTOADDBOOKS` | `"true"` 开启自动导入并监听 `/autoaddbooks`；设为 `"false"` 可关闭 |
| `ENABLE_CALIBRE_SERVER` | `"false"` 关闭 calibre-server；启用方式见后文 |

Compose 中布尔值和数字都加引号写成字符串，避免 YAML 类型推断造成传参差异。

下面这些变量默认值已经适用，按需再加入 `environment`：

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `ENABLE_CHOWN_LIBRARY` | `true` | 每次启动把 `/library` 递归 chown 为运行用户；书库很大导致启动慢时，确认属主无误后可设为 `false` |
| `ENABLE_FIX_CONFIG_CONVERTERPATH` | `true` | 启动时把现有 `app.db` 中的 `config_converterpath` 与 Calibre 程序目录修正为 `/usr/local/bin/ebook-convert` 与 `/usr/local/bin` |
| `ENABLE_FIX_COVER_COLOR` | `false` | 设为 `true` 时修补封面颜色偏暗问题，会改动应用源码，默认关闭 |
| `CALIBRE_PORT` / `CALIBRE_SERVER_PORT` | `8083` / `8080` | 容器内监听端口；只改宿主机映射时不要动这两个变量 |
| `DISABLE_GOOGLE_SEARCH`、`DISABLE_SCHOLAR_SEARCH`、`DISABLE_AMAZON_SEARCH`、`DISABLE_COMICVINE_SEARCH`、`DISABLE_DOUBAN_SEARCH`、`DISABLE_LUBIMYCZYTAC_SEARCH` | `false` | 设为 `true` 时禁用对应元数据搜索源；海外源经常超时的时候可关闭，保留需要的那几个 |
| `CALIBREDB_OTHER_OPTION` | 空 | 给自动导入的 `calibredb add` 追加参数，例如 `-d` 用于检查重复书籍 |

### 启动与验证

```bash
cd /www/wwwroot/calibre-web-johngong
docker compose up -d
docker compose ps
docker compose logs --tail 80
```

Ubuntu 24.04 实测输出：

```text
[+] up 2/2
 ✔ Network calibre-web-johngong_default Created   1.5s
 ✔ Container calibre-web               Started   5.3s
```

```text
NAME          IMAGE                                                    COMMAND   SERVICE       CREATED          STATUS          PORTS
calibre-web   docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2   "/init"   calibre-web   32 seconds ago   Up 28 seconds   8080/tcp, 0.0.0.0:8083->8083/tcp, [::]:8083->8083/tcp
```

端口一栏里 `8083` 已发布到宿主机，`8080/tcp` 只是镜像声明的端口，没有映射出来，与默认关闭 calibre-server 的配置一致。

首次启动时，初始化脚本会在 `/library` 中创建空书库、在 `/config/calibre-web` 中生成 `app.db`。`docker compose logs --tail 80` 的完整初始化记录（节选，保留了原始行）：

```text
calibre-web  | /package/admin/s6-overlay/libexec/preinit: info: container permissions: uid=0 (root), euid=0, gid=0 (root), egid=0
calibre-web  | s6-rc-compile: warning: source /etc/s6-overlay/s6-rc.d is empty
calibre-web  | s6-rc: info: service s6rc-oneshot-runner: starting
calibre-web  | s6-rc: info: service fix-attrs: starting
calibre-web  | s6-rc: info: service legacy-cont-init: starting
calibre-web  | cont-init: info: running /etc/cont-init.d/calibre-web.sh
calibre-web  | Starting restoring preferences and column metadata ... 0%
calibre-web  | Cannot restore preferences. Backup file not found. ... 100%
calibre-web  | Restoring database succeeded
calibre-web  | old database saved as /library/metadata_pre_restore.db
calibre-web  | 
calibre-web  | *** Finished ***
calibre-web  | usermod: no changes
calibre-web  | 定时重启calibre-server任务已设定。
calibre-web  | /etc/cont-init.d/calibre-web.sh exited 0
calibre-web  | s6-rc: info: service legacy-services: starting
calibre-web  | services-up: info: copying legacy longrun calibre-server (no readiness notification)
calibre-web  | services-up: info: copying legacy longrun calibre-web (no readiness notification)
calibre-web  | services-up: info: copying legacy longrun inotify (no readiness notification)
calibre-web  | s6-rc: info: service legacy-services successfully started
calibre-web  | Setting up watches.  Beware: since -r was given, this may take a while!
calibre-web  | Watches established.
```

日志里有几条第一次看容易误判的记录：

- `s6-rc-compile: warning: source /etc/s6-overlay/s6-rc.d is empty` 和 `Cannot restore preferences. Backup file not found.` 都是正常提示：前者来自 s6-overlay 初始化，后者表示还没有可恢复的书库偏好备份，不影响书库和网页启动。
- `Restoring database succeeded` 表示空书库已经创建；`old database saved as /library/metadata_pre_restore.db` 是 `calibredb` 恢复流程的输出，实测 `library` 目录下只有 `metadata.db`，并没有留下这个备份文件。
- `定时重启calibre-server任务已设定。` 即使 `ENABLE_CALIBRE_SERVER=false` 也会出现，它只是写入 crontab 的定时项，不代表 calibre-server 已启用。
- `Watches established.` 表示自动导入的 inotify 监听已经就绪。之后 s6 才把控制权交给 Calibre-Web，**从 `docker compose up -d` 到 8083 能响应需要几十秒**。

首次启动期间直接执行 `curl`，会得到连接被重置和 `000` 两项输出，都属于服务还没起来：

```text
curl: (56) Recv failure: Connection reset by peer
000
```

等日志出现 `Watches established.` 后过几秒再试，返回 **302** 说明网页已经就绪：

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8083/
```

```text
302
```

所以看到 `000` 或 `Connection reset by peer` 时，不必急着改配置，先看日志是否已经出现 `Watches established.`；如果日志已经走完仍返回 `000`，再检查 `docker compose ps` 是否处于 `Up`、宿主机端口是否写错或被占用。

首次启动完成后，宿主机数据目录中会出现书库与配置文件：

```bash
ls -ln /www/wwwroot/calibre-web-johngong/library /www/wwwroot/calibre-web-johngong/config/calibre-web
```

实测输出：

```text
/www/wwwroot/calibre-web-johngong/config/calibre-web:
total 128
-rw-r--r-- 1 1000 1000 118784 Dec 26 13:31 app.db
-rw-r--r-- 1 1000 1000    229 Dec 26 13:31 calibre-web.log
-rw-r--r-- 1 1000 1000      3 Dec 26 13:31 client_secrets.json

/www/wwwroot/calibre-web-johngong/library:
total 388
-rw-r--r-- 1 0 0 397312 Dec 26 13:31 metadata.db
```

上面的输出抓于初始化脚本还没走完的时候：此时 `metadata.db` 由 `root` 在恢复书库时创建，属主仍显示 `0 0`；脚本末尾会执行 `chown -R calibre:calibre /library`，把书库交回 `UID`/`GID`（默认 1000:1000）。等日志出现 `calibre-web.sh exited 0` 后再执行同一条 `ls -ln`，确认 `library` 与 `config/calibre-web` 下的文件属主为 `UID:GID` 即可。这一步由容器自动完成，不需要像其他 Calibre-Web 镜像那样手工下载空库或进入网页填写数据库路径。

初始化脚本完成的工作包括：发现 `/library/metadata.db` 不存在时调用 `calibredb restore_database` 创建空书库；发现 `app.db` 不存在时创建数据库，并把书库路径设为 `/library`、默认语言设为 `CALIBRE_WEB_LANGUAGE`、转换工具设为 `/usr/local/bin/ebook-convert`、Calibre 程序目录设为 `/usr/local/bin`、Kepubify 设为 `/usr/local/bin/kepubify`、Unrar 设为 `/usr/bin/unrar`。如果 `/autoaddbooks` 在首次启动前已经有文件，初始化脚本还会先执行一次自动入库并清空该目录。

## 浏览器首次初始化

```text
http://服务器IP:8083
```

本机用 `http://127.0.0.1:8083`。在云服务器上使用时，记得在安全组和宿主机防火墙放行 **8083/tcp**；只在局域网使用时不需要公网入口。

### 登录并修改默认密码

| 项 | 值 |
|----|-----|
| 用户名 | `admin` |
| 密码 | `admin123` |
| 默认邮箱 | `admin@example.org` |

用浏览器打开 `http://服务器IP:8083`，看到的是中文登录页：填写用户名、密码后点「登录」，密码框右侧的图标可以切换明文显示。

![Calibre-Web 登录页：中文界面，用户名与密码输入框，下方为记住我和登录按钮](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-1.webp)

用上表账号登录。镜像已经在首次启动时预设了书库路径 `/library` 与中文界面，登录后直接进入书库主界面，不会再弹出 Database Configuration 页面。空书库时页面显示「发现（随机书籍）」，顶栏有搜索框、「高级搜索」、「任务列表」、「管理权限」、`admin 管理员` 与「注销」，页面顶部还有一条「您现在已以 'admin' 身份登录」的提示条。

![Calibre-Web 空书库主界面：顶栏为任务列表、管理权限、admin 管理员与注销](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-2.webp)

登录后先改密码。点右上角 `admin 管理员` 进入「admin 的用户配置」，核对「语言」为「中文 (简体, 中国)」，在「密码」输入框填入新密码后点页面底部的「保存」；密码框留空表示保留当前密码。改完重新登录一次确认生效，公网或家庭共用前先完成这一步。

![Calibre-Web 用户配置页：语言为中文（简体，中国），密码框留空则保留当前密码](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-4.webp)

改完密码回到书库，左侧按条件浏览的入口包括书籍、热门书籍、已下载书籍、最高评分书籍、已读书籍、未读书籍、发现、分类、丛书、作者、出版社、语言、评分与文件格式；书库为空时这些分类下都没有条目。顶栏的「高级搜索」可以按书名、作者、出版社、出版日期、阅读状态、标签、丛书、书架、扩展名、评分与简介组合筛选，适合书库多起来以后找书。

![Calibre-Web 高级搜索页：按书名、作者、出版社、日期、标签、丛书与扩展名等条件筛选](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-5.webp)

### 启用上传并添加书籍

顶栏默认没有「上传书籍」按钮，需要先在管理里打开上传开关。

1. 点顶栏「管理权限」进入管理页。上半部分是用户列表，此时只有 `admin 管理员` 一行，下方是「管理用户」「添加新用户」；中间「配置」区显示 Calibre 数据库路径 `library`、端口 `8083`，以及上传、匿名浏览、开放注册等开关的当前状态；配置区下方是「计划任务」，页面最下面的三个按钮是「编辑 Calibre 数据库配置」「编辑基本配置」「编辑界面配置」。

   ![Calibre-Web 管理权限页：用户列表、配置区显示数据库路径 library 与端口 8083，下方为计划任务与三个编辑按钮](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-3.webp)

2. 点「编辑基本配置」打开基本配置页。0.6.28 的配置页分成可折叠的小节：「服务器配置」里是服务器端口（`8083`）、SSL 证书与更新通道，「日志文件配置」里是日志级别与日志文件路径；向下找到「功能配置」小节，勾选「启用上传」并保存。选项下方的提示「请确保用户也有上传权限」需要留意，新建账号时还要单独给上传权限。同一小节里还能通过「允许上传的文件格式」限制可上传的格式。

   ![Calibre-Web 基本配置页：服务器配置与日志文件配置折叠小节，服务器端口为 8083，下方可找到功能配置](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-6.webp)

3. 新建账号默认允许上传：在「管理权限」页点「编辑界面配置」，在「新用户默认权限设置」里勾选「允许上传书籍」并保存；`admin` 账号一般已具备上传权限。

4. 回到书库主界面，顶栏会出现「上传书籍」按钮。点击后选择电子书文件上传，上传完成的书籍会出现在书库中，文件存入 `/library`，记录写入 `metadata.db`。后台任务的状态、进度和开始时间在顶栏「任务列表」里查看，还没有任务时显示「没有找到匹配的记录」。

   ![Calibre-Web 任务列表页：顶栏多出上传书籍按钮（红箭头处），列表暂无任务](https://img.xuanyuan.cloud/docker/blog/calibre-web-johngong/calibre-web-johngong-7.webp)

不要直接往 `./library` 目录里丢电子书文件，那样不会写入 `metadata.db`，网页里看不到；批量投放请使用自动导入目录，见下文「自动添加图书」。

上传后点开书籍封面，可以修改书名、作者、标签、出版社等元数据并保存，然后选择下载或在线阅读。若需要给 KOReader、Moon+ 等阅读器提供书库目录，使用 Calibre-Web 自带的 OPDS 地址：

```text
http://服务器IP:8083/opds
```

## 自动导入、格式转换与 calibre-server

### 自动添加图书

镜像默认开启 `ENABLE_AUTOADDBOOKS=true`，并在两个时机把文件加入书库：容器启动时扫描 `/autoaddbooks`，以及运行期间通过 `inotifywait` 监听该目录。监听进程检测到文件写入完成或移入后，会等目录安静约 30 秒，再递归调用 `calibredb add -r` 入库，最后清空 `/autoaddbooks` 里的文件。

使用时把待导入的电子书复制到宿主机目录（把 `example.epub` 换成实际文件名）：

```bash
cp example.epub /www/wwwroot/calibre-web-johngong/autoaddbooks/
```

等半分钟左右，文件会从 `autoaddbooks` 中消失，并出现在书库页面里。使用前先了解两个风险：

- **原文件会被删除**：导入完成后脚本会清空 `autoaddbooks`，且不检查 `calibredb` 是否成功，失败时文件同样会消失。只放副本，并保留自己的原件备份。
- **监听可以关闭**：自动导入了不需要的目录时，把 Compose 里的 `ENABLE_AUTOADDBOOKS` 改为 `"false"`，执行 `docker compose up -d` 重建容器即可停止监听。

如果文件没有出现在书库中，先执行 `docker compose logs --tail 100` 看 `calibredb` 相关报错，再检查文件权限与格式。

需要给 `calibredb add` 增加参数时，在 `environment` 中设置 `CALIBREDB_OTHER_OPTION`，例如 `-d` 让 `calibredb` 检查重复书籍。


### 格式转换与 PDF 字体

镜像已经装好完整 Calibre 与 Kepubify，初始化脚本在首次启动时写好了各项路径。登录后在「管理权限」→「编辑基本配置」→「扩展程序配置」中核对以下字段：

| 界面字段 | 镜像写入的初始值 | 作用 |
|----------|------------------|------|
| `Calibre 程序的路径` | `/usr/local/bin` | Calibre 程序所在目录，`ebook-convert`、`calibredb` 等从该目录查找 |
| `Calibre 电子书转换器设置` | 空 | 追加给 `ebook-convert` 的额外参数，一般留空 |
| `KEpubify 电子书转换器路径` | `/usr/local/bin/kepubify` | Kepubify 转换器位置 |
| `Unrar 程序的位置` | `/usr/bin/unrar` | 解压 RAR 格式的工具 |

0.6.28 的「扩展程序配置」里没有单独的 `ebook-convert` 路径字段；保存基本配置时，Calibre-Web 会用「Calibre 程序的路径」拼出 `ebook-convert`（即 `/usr/local/bin/ebook-convert`）并写回配置，所以这一项填对 `/usr/local/bin` 即可。

字段正常时，打开任意书籍详情页，在「书籍格式转换」里选择「转换从」的源格式和「转换到」的目标格式，点「转换书籍」提交。转换在后台执行，进度可以在「任务列表」查看；完成后新的格式会出现在书籍详情中，可以直接下载或在线阅读。修改字段后点页面底部「保存」，提示需要重启时再执行 `docker compose restart calibre-web`。

ebook-convert 把其他格式转换成 PDF 时需要中文字体。把 `.ttf` 或 `.otf` 字体文件复制到宿主机的 `./config/fonts`，然后执行 `docker compose restart calibre-web`；容器启动时会把 `/config/fonts` 链接到系统字体目录并刷新字体缓存。ARM 平台的 ebook-convert 可能无法转换 PDF，遇到失败时先确认平台限制。从 0.6.26 之前的版本升级过来时，Calibre 程序改到了 `/usr/local/bin`，如果转换提示找不到工具，按上表重新核对「扩展程序配置」中的路径。

### 可选：启用 calibre-server

calibre-server 是 Calibre 自带的书库服务，开启后会与 Calibre-Web 共用 `/library`，在另一个端口提供书库浏览与上传入口。它默认关闭；需要时用下面完整的 `compose.yaml` 覆盖原文件，增加了 `8080` 端口映射、启用开关，以及访问账号和密码：

```bash
cd /www/wwwroot/calibre-web-johngong
cat > compose.yaml <<'EOF'
services:
  calibre-web:
    image: docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
    container_name: calibre-web
    restart: unless-stopped
    ports:
      - "8083:8083"
      - "8080:8080"
    environment:
      UID: "1000"
      GID: "1000"
      TZ: Asia/Shanghai
      CALIBRE_WEB_LANGUAGE: zh_Hans_CN
      CALIBRE_ASCII_FILENAME: "true"
      ENABLE_AUTOADDBOOKS: "true"
      ENABLE_CALIBRE_SERVER: "true"
      CALIBRE_SERVER_USER: calibre
      CALIBRE_SERVER_PASSWORD: "换成你的强密码"
      CALIBRE_SERVER_WEB_LANGUAGE: zh_CN
      ENABLE_CALIBRE_SERVER_OPDS: "false"
      ENABLE_CALIBREDB_URLLIBRARYPATH: "true"
      CALIBRE_SERVER_RESTART_AUTO: "true"
    volumes:
      - ./config:/config
      - ./library:/library
      - ./autoaddbooks:/autoaddbooks
EOF
docker compose up -d
docker compose ps
```

`CALIBRE_SERVER_USER` 和 `CALIBRE_SERVER_PASSWORD` 必须同时填写。两者都非空时，初始化脚本会在 `server-users.sqlite` 中创建账号，calibre-server 带 `--enable-auth` 启动；只要有一项为空，calibre-server 会在没有鉴权的情况下运行，8080 端口就变成无需登录即可访问，因此不要省略这两项。密码建议使用字母、数字与 `-`、`_` 组成的随机串（例如 `openssl rand -hex 16` 生成），避免 `$`、`:` 等字符被 Compose 解析。修改 Compose 后需要执行 `docker compose up -d` 重建容器，端口映射与环境变量才会生效。

启用后访问 `http://服务器IP:8080`，使用上面设置的账号登录。其余相关变量：

| 变量 | 说明 |
|------|------|
| `CALIBRE_SERVER_PORT` | calibre-server 容器内端口，默认 `8080`；只改宿主机映射时不要动 |
| `CALIBRE_SERVER_WEB_LANGUAGE` | calibre-server 界面语言，默认 `zh_CN` |
| `ENABLE_CALIBRE_SERVER_OPDS` | 设为 `"true"` 时让 calibre-server 以 `--auth-mode basic` 启动以配合 OPDS 客户端；默认关闭，ARM 平台可能不可用 |
| `ENABLE_CALIBREDB_URLLIBRARYPATH` | 设为 `"true"` 时启用 calibre-server 与 Calibre-Web 共存补丁，默认开启；同时使用「下载时嵌入元数据」功能与 calibre-server 时必须保持开启 |
| `CALIBRE_SERVER_RESTART_AUTO` | 设为 `"true"` 时每天 0 点自动重启 calibre-server，默认开启；不需要时设为 `"false"` |

Calibre-Web 自己在 8083 端口提供的 `/opds` 与 calibre-server 是两套入口，阅读器订阅书库可以继续使用 `http://服务器IP:8083/opds`。启用 calibre-server 后，自动导入会改为通过本机 calibre-server 接口入库，日常使用不需要额外操作。和 Calibre-Web 一样，calibre-server 不要直接裸露在公网，需要远程访问时在前方加 HTTPS 反向代理。

## 安全、备份与升级

### 安全建议

- **改掉默认密码**：`admin / admin123` 是公开的默认账号，首次登录立即修改；需要给家人使用时，在「管理权限」中按人创建账号并限制下载、上传等权限。
- **不要公网明文暴露 8083 与 8080**：在局域网或 VPN 内可以直接访问；要对公网开放时，使用 Nginx、Caddy 或 Traefik 提供 HTTPS，并把 Compose 端口改为只监听回环地址，例如 `"127.0.0.1:8083:8083"`。
- **收紧防火墙**：只放行需要的端口，不需要 calibre-server 时不要映射 `8080:8080`。
- **保护书库数据**：不要同时让 Calibre 桌面、其他 Calibre-Web 实例或第二个 calibre-server 写同一份 `metadata.db`；自动导入目录只放副本。
- **谨慎修改书库目录命名**：切换 `CALIBRE_ASCII_FILENAME` 前先备份书库，它只影响之后新增或重命名的书籍，不会自动整理已有目录。

### 备份与恢复

需要备份的是 `./config` 与 `./library` 两个目录。备份前先停止容器，避免 SQLite 正在写入时文件不一致：

```bash
cd /www/wwwroot/calibre-web-johngong
docker compose stop
sudo tar -czf /www/wwwroot/calibre-web-johngong-backup-$(date +%Y%m%d).tar.gz config library
docker compose start
```

恢复时先 `docker compose down`，把备份解压覆盖回工作目录（把文件名换成实际备份），确认目录属主为 `UID:GID`，再执行 `docker compose up -d`：

```bash
cd /www/wwwroot/calibre-web-johngong
docker compose down
sudo tar -xzf /www/wwwroot/calibre-web-johngong-backup-20261226.tar.gz
sudo chown -R 1000:1000 /www/wwwroot/calibre-web-johngong
docker compose up -d
```

### 升级与回退

升级前先完成上面的备份，然后把 `compose.yaml` 中的 `image:` 改为新的具体版本标签，再执行：

```bash
cd /www/wwwroot/calibre-web-johngong
docker compose pull calibre-web
docker compose up -d
docker compose logs --tail 100
```

升级前查看上游 README 的版本注意事项：0.6.26-8.16.2 起 Calibre 程序安装在 `/usr/local/bin`，旧版本升级后可在「扩展程序配置」中核对路径；0.6.16-5.35.0 起，旧版本里的 `USER`、`PASSWORD`、`WEBLANGUAGE` 已分别更名为 `CALIBRE_SERVER_USER`、`CALIBRE_SERVER_PASSWORD`、`CALIBRE_SERVER_WEB_LANGUAGE`，从更早版本迁移时记得同步修改变量名。

升级后如果启动异常或功能不对，把 `image:` 改回原标签并重新 `docker compose up -d`；如果 `app.db` 已被新版本改动，再恢复升级前的 `config` 备份。

### 忘记登录密码

忘记 Calibre-Web 登录密码时，可以在容器内直接重置指定账号：

```bash
cd /www/wwwroot/calibre-web-johngong
docker compose exec calibre-web python3 /usr/local/calibre-web/app/cps.py -p /config/calibre-web/app.db -s admin:新密码
```

把 `admin:新密码` 换成实际用户名和新密码；必须指定 `/config/calibre-web/app.db`，路径写错时命令可能看似成功，但网页仍然使用旧密码。

## 备选：docker run

没有 Compose 或只想临时体验时，可以用 `docker run`，目录、端口与镜像版本都与 Compose 主路径一致。如果已经用 Compose 启动过同名容器，先在工作目录执行 `docker compose down`，避免容器名与端口冲突。

```bash
sudo mkdir -p /www/wwwroot/calibre-web-johngong/{config,library,autoaddbooks}
sudo chown -R 1000:1000 /www/wwwroot/calibre-web-johngong

docker run -d \
  --name calibre-web \
  --restart unless-stopped \
  -p 8083:8083 \
  -e UID=1000 \
  -e GID=1000 \
  -e TZ=Asia/Shanghai \
  -e CALIBRE_WEB_LANGUAGE=zh_Hans_CN \
  -e CALIBRE_ASCII_FILENAME=true \
  -e ENABLE_AUTOADDBOOKS=true \
  -e ENABLE_CALIBRE_SERVER=false \
  -v /www/wwwroot/calibre-web-johngong/config:/config \
  -v /www/wwwroot/calibre-web-johngong/library:/library \
  -v /www/wwwroot/calibre-web-johngong/autoaddbooks:/autoaddbooks \
  docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
```

访问地址同样是 `http://服务器IP:8083`，默认账号 `admin / admin123`。需要启用 calibre-server 时，在上面的命令中再加 `-p 8080:8080`、`-e ENABLE_CALIBRE_SERVER=true`、`-e CALIBRE_SERVER_USER=calibre`、`-e CALIBRE_SERVER_PASSWORD=换成你的强密码`；长期运行仍建议改用 Compose 管理配置。


## 常见问题 FAQ

**Q1：浏览器打不开 `http://服务器IP:8083`？**

先在本机执行 `curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8083/`。刚执行完 `docker compose up -d` 的几十秒内，命令可能返回 `000` 或 `curl: (56) Recv failure: Connection reset by peer`，这是容器还在执行初始化，等日志出现 `Watches established.` 后再试即可。返回 **302** 说明服务已响应，问题在安全组、防火墙或访问地址；初始化完成后仍返回 `000` 时，看 `docker compose ps` 是否处于 `Up`、`docker compose logs --tail 80` 是否有报错。若宿主机 8083 被占用，把端口映射改成 `"18083:8083"` 后执行 `docker compose up -d`，访问 `http://服务器IP:18083`。

**Q2：还需要自己准备 metadata.db 或填写书库路径吗？**

不需要。初始化脚本在 `/library/metadata.db` 不存在时会创建空书库，并在首次生成 `app.db` 时把书库路径设为 `/library`。如果登录后仍进入 Database Configuration 页面（例如使用了旧的 `app.db`），Location of Calibre Database 填 `/library`，不要勾选 Separate Book Files from Library 和 Use Google Drive，保存即可；同时确认 `library/metadata.db` 存在且属主为运行用户。

**Q3：和 linuxserver/calibre-web 有什么区别，应该选哪个？**

两者都能挂载标准 Calibre 书库，但打包内容不同：

| 项目 | johngong/calibre-web（本文） | linuxserver/calibre-web |
|------|------------------------------|-------------------------|
| 格式转换 | 内置 Calibre 8.16.2 的 ebook-convert 与 Kepubify 5.1.0，无需另装 | 纯网页前端，转换要另加 `DOCKER_MODS`（x86-64） |
| 自动导入 | 内置 `autoaddbooks` 监听，入库后删除原文件 | 不支持，需要网页上传或外部工具 |
| 书库初始化 | 首次启动自动创建空库并预设 `/library` | 需要自备 `metadata.db` 并在网页填写路径 |
| 中文默认 | 中文界面与 Calibre 程序路径已预置 | 需要手工切换语言 |
| calibre-server | 可在 8080 端口启用 | 不包含 |
| 体积 | amd64 约 583 MB，解压后 2.27 GB | 约 265 MB（不含转换层） |
| 适合 | 需要转换、自动入库、中文目录或 calibre-server | 只需要轻量网页借阅 |

不要同时把同一份书库挂载给两个镜像并写入；切换镜像时先停掉原来的容器。已有的 linuxserver/calibre-web 教程见延伸阅读。

**Q4：默认账号密码是什么？改完密码忘了怎么办？**

默认 `admin / admin123`。忘记密码时按「安全、备份与升级」→「忘记登录密码」中的命令重置，再重新登录。

**Q5：放进 `autoaddbooks` 的书不见了，书库里也没有？**

自动导入的脚本在 `calibredb` 执行后无论成功与否都会清空 `autoaddbooks`，所以原文件消失不代表已经入库。先执行 `docker compose logs --tail 100` 查看 `calibredb` 的报错，再检查文件是否损坏、是否受权限限制、磁盘是否已满；原文件只能从你自己的备份恢复。后续只把副本放进该目录，或者在不需要自动导入时把 `ENABLE_AUTOADDBOOKS` 设为 `"false"`。

**Q6：上传或自动导入报数据库只读、`attempt to write a readonly database` 或权限错误？**

`/library`、`/config`、`/autoaddbooks` 对运行用户 `calibre`（`UID`/`GID`）必须可写。在宿主机执行：

```bash
sudo chown -R 1000:1000 /www/wwwroot/calibre-web-johngong/{config,library,autoaddbooks}
```

如果你的 `UID`/`GID` 不是 1000，把命令中的数字和 Compose 里的值一起改。`ENABLE_CHOWN_LIBRARY` 保持默认 `true` 时容器启动也会修正 `/library` 属主；如果之前把它设为 `false`，需要自己保证权限。如果日志已经出现 `calibre-web.sh exited 0`、`metadata.db` 的属主仍是 `0 0`，再执行一次上面的 `chown` 并 `docker compose restart calibre-web`。SQLite 还需要在书库目录中写入临时文件，目录本身也要可写。另外确认没有 Calibre 桌面或其他程序同时占用同一个 `metadata.db`。

**Q7：书籍详情页没有可用的格式转换，或提示找不到 ebook-convert？**

先在「管理权限」→「编辑基本配置」→「扩展程序配置」核对：「Calibre 程序的路径」是否为 `/usr/local/bin`、「KEpubify 电子书转换器路径」是否为 `/usr/local/bin/kepubify`、「Unrar 程序的位置」是否为 `/usr/bin/unrar`。0.6.28 没有单独的 `ebook-convert` 路径字段，它由「Calibre 程序的路径」拼出，保存时会重新计算；改完目录仍提示找不到时，在宿主机执行 `docker compose exec calibre-web ls -l /usr/local/bin/ebook-convert`，确认程序文件存在。从 0.6.26 之前的版本升级时，旧配置里的 Calibre 路径可能还是旧位置，镜像默认的 `ENABLE_FIX_CONFIG_CONVERTERPATH=true` 会在启动时自动修正，但手工改过配置时仍要检查。转 PDF 失败时，确认 `./config/fonts` 中已放中文字体并重启过容器，同时留意 ARM 平台可能无法转换 PDF 的限制。

**Q8：开启 calibre-server 后 8080 打不开，或者不需要密码就能访问？**

确认 Compose 中同时设置了 `ENABLE_CALIBRE_SERVER: "true"`、端口映射 `"8080:8080"`，并且执行过 `docker compose up -d` 重建容器。若 8080 可以直接打开书库且没有要求登录，说明 `CALIBRE_SERVER_USER` 或 `CALIBRE_SERVER_PASSWORD` 有一项为空，补齐两项后重建容器。修改 calibre-server 密码后如果仍能用旧密码登录，可能是已有用户没有被初始化脚本覆盖，可进入容器执行 `calibre-server --userdb /config/calibre-server/server-users.sqlite --manage-users` 手工管理用户。

**Q9：书库目录是拼音，怎么改成中文书名和作者目录？**

默认 `CALIBRE_ASCII_FILENAME=true`，Calibre 会把书名和作者转成拼音式 ASCII 目录名。把它设为 `"false"` 后，镜像中打过补丁的 Calibre 会使用中文书名与作者作为目录名。只影响之后新增或重命名的书籍，已有目录不会自动改名；切换前先备份书库，并停掉会写同一书库的 Calibre 桌面或其他实例。

**Q10：修改 `CALIBRE_WEB_LANGUAGE` 后界面语言没有变化？**

`CALIBRE_WEB_LANGUAGE` 只在首次创建 `app.db` 时写入默认语言和管理员语言，已有 `app.db` 时不会覆盖。首次启动后再想改语言，登录后点右上角 `admin 管理员` 进入用户配置，在「语言」里修改；新建用户的语言在「编辑界面配置」中设置默认值。

**Q11：可以挂在 Nginx 子路径 `/calibre/` 下吗？**

Calibre-Web 的子路径部署需要同时调整应用根路径或反向代理配置，只写一个 `location /calibre/` 通常会出现静态资源与跳转地址错误。更省事的做法是使用独立域名或独立端口，再由反向代理转发到 `127.0.0.1:8083`。

**Q12：拉取镜像返回 401、402、403 或 429？**

401 表示未认证或凭证失败，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=calibre-web-johngong-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=calibre-web-johngong-docker-deploy) 处理；402 表示流量用尽，见 [充值](https://xuanyuan.cloud/recharge?xy_from=calibre-web-johngong-docker-deploy)；429 表示请求次数达到当前版本上限；其他错误见 [常见问题](https://xuanyuan.cloud/faq?xy_from=calibre-web-johngong-docker-deploy)。

**Q13：首次启动日志里的 `s6-rc-compile: warning`、`Cannot restore preferences. Backup file not found.` 要处理吗？**

不用。这两条在首次启动时都会出现，容器随后正常启动：`s6-rc-compile` 的 warning 来自 s6-overlay 初始化阶段，`Cannot restore preferences` 只表示没有可恢复的偏好备份。同样，日志中的 `定时重启calibre-server任务已设定。` 在 `ENABLE_CALIBRE_SERVER=false` 时也会打印，只是写入了 crontab，并不代表 calibre-server 已启用；是否启用看 `docker compose ps` 的端口列有没有 `8080` 映射。

## 命令速查

```bash
docker pull docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2

cd /www/wwwroot/calibre-web-johngong
# macOS：cd ~/docker/calibre-web-johngong
docker compose up -d
docker compose ps
docker compose logs -f --tail 100
curl -sS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8083/

# 浏览器访问 http://服务器IP:8083
# 默认账号 admin / admin123，首次登录后改密
# 书库路径已预设为 /library

docker compose down
```

备选：

```bash
docker run -d --name calibre-web --restart unless-stopped \
  -p 8083:8083 \
  -e UID=1000 -e GID=1000 -e TZ=Asia/Shanghai \
  -e CALIBRE_WEB_LANGUAGE=zh_Hans_CN \
  -e CALIBRE_ASCII_FILENAME=true \
  -e ENABLE_AUTOADDBOOKS=true \
  -e ENABLE_CALIBRE_SERVER=false \
  -v /www/wwwroot/calibre-web-johngong/config:/config \
  -v /www/wwwroot/calibre-web-johngong/library:/library \
  -v /www/wwwroot/calibre-web-johngong/autoaddbooks:/autoaddbooks \
  docker.xuanyuan.run/johngong/calibre-web:0.6.28-8.16.2
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [johngong/calibre-web 镜像页](https://xuanyuan.cloud/zh/r/johngong/calibre-web?xy_from=calibre-web-johngong-docker-deploy) | [https://xuanyuan.cloud/zh/r/johngong/calibre-web](https://xuanyuan.cloud/zh/r/johngong/calibre-web?xy_from=calibre-web-johngong-docker-deploy) |
| [johngong/calibre-web 概览](https://xuanyuan.cloud/r/johngong/calibre-web?xy_from=calibre-web-johngong-docker-deploy) | [https://xuanyuan.cloud/r/johngong/calibre-web](https://xuanyuan.cloud/r/johngong/calibre-web?xy_from=calibre-web-johngong-docker-deploy) |
| [johngong/calibre-web 标签列表](https://xuanyuan.cloud/r/johngong/calibre-web/tags?xy_from=calibre-web-johngong-docker-deploy) | [https://xuanyuan.cloud/r/johngong/calibre-web/tags](https://xuanyuan.cloud/r/johngong/calibre-web/tags?xy_from=calibre-web-johngong-docker-deploy) |
| [GitHub · gshang2017/docker（镜像构建仓库）](https://github.com/gshang2017/docker) | [https://github.com/gshang2017/docker](https://github.com/gshang2017/docker) |
| [GitHub · janeczku/calibre-web](https://github.com/janeczku/calibre-web) | [https://github.com/janeczku/calibre-web](https://github.com/janeczku/calibre-web) |
| [Calibre-Web 0.6.28 发布说明](https://github.com/janeczku/calibre-web/releases/tag/0.6.28) | [https://github.com/janeczku/calibre-web/releases/tag/0.6.28](https://github.com/janeczku/calibre-web/releases/tag/0.6.28) |
| [Calibre-Web Wiki](https://github.com/janeczku/calibre-web/wiki) | [https://github.com/janeczku/calibre-web/wiki](https://github.com/janeczku/calibre-web/wiki) |
| [Calibre 官网](https://calibre-ebook.com/) | [https://calibre-ebook.com/](https://calibre-ebook.com/) |
| [Docker Hub · johngong/calibre-web](https://hub.docker.com/r/johngong/calibre-web) | [https://hub.docker.com/r/johngong/calibre-web](https://hub.docker.com/r/johngong/calibre-web) |
| [linuxserver/calibre-web 镜像页](https://xuanyuan.cloud/zh/r/linuxserver/calibre-web?xy_from=calibre-web-johngong-docker-deploy) | [https://xuanyuan.cloud/zh/r/linuxserver/calibre-web](https://xuanyuan.cloud/zh/r/linuxserver/calibre-web?xy_from=calibre-web-johngong-docker-deploy) |
| [同站教程：Docker 部署 Calibre-Web（linuxserver 镜像）](https://xuanyuan.cloud/blog/calibre-web-docker-deploy?xy_from=calibre-web-johngong-docker-deploy) | [https://xuanyuan.cloud/blog/calibre-web-docker-deploy](https://xuanyuan.cloud/blog/calibre-web-docker-deploy?xy_from=calibre-web-johngong-docker-deploy) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=calibre-web-johngong-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=calibre-web-johngong-docker-deploy) |

同站的 `linuxserver/calibre-web` 镜像也能挂载同一份 Calibre 书库，但默认不包含转换工具与自动导入，与本镜像的功能差异见「常见问题」Q3。

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/calibre-web-johngong-docker-deploy?xy_from=calibre-web-johngong-docker-deploy)

*本文基于 [johngong/calibre-web:0.6.28-8.16.2](https://xuanyuan.cloud/zh/r/johngong/calibre-web?xy_from=calibre-web-johngong-docker-deploy)，以 **0.6.28-8.16.2** 版本实测，内置 Calibre-Web **0.6.28**、Calibre **8.16.2**、Kepubify **5.1.0**，测试平台 **Ubuntu 24.04** Linux。*


