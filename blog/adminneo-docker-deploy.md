# Docker 部署 AdminNeo：轻松搭建多数据库 Web 管理平台

![Docker 部署 AdminNeo：轻松搭建多数据库 Web 管理平台](https://img.xuanyuan.cloud/docker/blog/adminneo/adminneo.webp)

*分类: Docker部署教程 | 标签: AdminNeo,Adminer,Docker,轩辕镜像,数据库管理,多数据库,私有化部署,部署教程 | 发布时间: 2026-12-21 21:55:20*

> AdminNeo 是一款面向开发者和运维人员的开源数据库管理工具，基于 Adminer 开发，采用 PHP 编写并以单个文件交付，支持通过浏览器管理 MySQL、MariaDB、PostgreSQL、SQL Server、SQLite 等数据库的结构与数据，以及执行 SQL、导入与导出。本文将介绍如何通过 Docker 快速部署 AdminNeo，搭建多数据库 Web 管理平台，帮助开发者和运维人员更高效地管理多种数据库，适合内网开发联调、临时查数及多引擎数据库管理等场景。

## AdminNeo 是什么

AdminNeo 是一款面向开发者和运维人员的开源数据库管理工具，基于 Jakub Vrána 的 Adminer 项目开发，使用 PHP 编写并以单个文件形式交付。它通过浏览器提供数据库结构与数据管理、SQL 执行、导入导出等能力，支持 MySQL、MariaDB、PostgreSQL、SQL Server、SQLite、Oracle、MongoDB、SimpleDB、Elasticsearch 和 ClickHouse（alpha）。

和按数据库类型分别部署 phpMyAdmin、pgAdmin 等管理后台的做法不同，AdminNeo 用同一个 Web 入口连接不同驱动，界面和操作方式保持一致。它本身不是数据库，也不存储业务数据，只负责把浏览器里的操作发送给你指定的数据库实例。

## AdminNeo 能做什么

- **一个入口管理多种数据库**：在登录页选择数据库类型，填写地址与账号，即可连接 MySQL、MariaDB、PostgreSQL、SQL Server、SQLite 等实例。
- **管理结构与数据**：查看和修改数据库、表、列、索引等结构，浏览、筛选、编辑和删除记录。
- **执行 SQL**：内置 SQL 命令窗口，支持自动补全，可一次执行多条语句。
- **导入与导出**：导出数据库或表的结构和数据，导入 SQL、CSV 等文件。
- **外观与插件扩展**：支持主题配色、自定义 CSS / JS，以及 JSON 预览、文件上传字段、OTP 登录等官方插件。

## 为什么要使用 AdminNeo

管理多种数据库时，常见做法是给 MySQL 装一套 phpMyAdmin、给 PostgreSQL 装一套 pgAdmin，或者每次通过 SSH 隧道和命令行排查。数据库类型越多，需要维护的面板越多；临时给同事开一个查询入口，也要额外部署 PHP 或 Web 服务。

AdminNeo 把这些日常操作收进一个轻量 Web 前端：镜像下载体积约 59 MB，不需要为它准备独立数据库，也不要求在宿主机安装 PHP。它适合内网开发联调、运维临时查数，以及同时维护多种数据库的小团队。由于它提供的是直接操作数据库的高权限入口，部署后必须限制访问来源，不建议直接暴露在公网。

## 使用 Docker 部署 AdminNeo

AdminNeo 官方提供了 Docker 镜像，把 PHP 运行环境和程序文件都打进了容器。部署前准备好 Docker 环境，以及一个容器网络能够访问到的数据库实例；如果需要从公网使用，还应准备域名、HTTPS 反向代理和访问控制。如果手头暂时没有可用数据库，下文会在 Compose 中同时启动一个 MySQL 测试库，部署完成后可直接用 AdminNeo 连接验证。

接下来用 Docker Compose 配置运行参数与访问入口，启动容器后在浏览器打开登录页，选择数据库类型并填写连接信息，就可以开始管理数据库。

---

## 环境要求

本文以 **`adminneoorg/adminneo:5.9.1`** 为部署版本，命令按 **Ubuntu 24.04** Linux 编写；使用 macOS 时，把正文的 `/www/wwwroot/adminneo` 换成 `~/docker/adminneo`。

| 项目     | 建议                                                                                                                                                          |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 系统     | Linux（正文按 Ubuntu 24.04 书写）或 macOS                                                                                                                           |
| 架构     | 镜像提供 `linux/amd64`、`linux/arm64`                                                                                                                            |
| Docker | Docker Engine 与 Compose V2（`docker compose`）                                                                                                                |
| 内存     | AdminNeo 容器只运行 Web 服务，按查询与并发规模准备；配套 MySQL 测试库按小型测试用途分配内存                                                                                                    |
| 磁盘     | Ubuntu 24.04 上 `docker images` 显示 AdminNeo DISK **234 MB** / CONTENT **59.4 MB**，MySQL DISK **1.1 GB** / CONTENT **247 MB**；另为自定义文件、MySQL 数据与 SQLite 数据预留空间 |
| 端口     | 宿主机 **8080** → 容器 **8080**；配套 MySQL 只在 Compose 网络内提供 **3306**，不向宿主机发布端口                                                                                     |
| 工作目录   | `/www/wwwroot/adminneo`                                                                                                                                     |
| 数据库    | 已有可访问的 MySQL、MariaDB、PostgreSQL、SQL Server、SQLite 等实例；没有现成实例时，下文配套启动 `library/mysql:8.4.13` 作为测试库并创建 `adminneo_demo`。AdminNeo 自身不需要数据库                      |
| 账号     | AdminNeo 无内置管理员账号，登录使用数据库自身的账号和密码；配套测试库使用 `adminneo_demo`                                                                                                   |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=adminneo-docker-deploy)。

如果宿主机 **8080** 已被占用，将后文端口映射左侧改为空闲端口（例如 `18080:8080`），访问时使用新端口。部署完成后应通过防火墙或安全组只允许管理员 IP 访问。

## 标签怎么选

### AdminNeo 标签

新部署使用 **`5.9.1`**（2026-11-16 发布的最新稳定版）。

| 标签或版本范围     | 说明                             | 用于本文命令 |
| ----------- | ------------------------------ | ------ |
| `5.9.1`     | 当前最新稳定版                        | 是      |
| `latest`    | 目前指向 `5.9.1`，会随发版变化            | 否      |
| `devel`     | 当前开发版本                         | 否      |
| `5.5.0` 及更早 | 受 CVE-2026-96630 等一组漏洞影响，不应再部署 | 否      |

官方镜像的标签策略是 `devel` 为开发版本、`latest` 为最新稳定版、`x.y.z` 为具体稳定版本。`latest` 虽然目前与 `5.9.1` 指向同一组平台镜像，但下一次发布就会移动，写进 Compose 后 `docker compose pull` 可能带来未评估的升级，因此本文命令统一使用 `5.9.1`。

安全方面，5.5.1 之前的版本受 CVE-2026-96630 等一组高危漏洞影响，涉及已登录用户的代码执行、任意文件删除、Cookie 属性改写与页面脚本执行；这些漏洞在 5.5.1 修复，5.9.1 又包含后续披露的多项安全修复。旧环境应直接升级到 `5.9.1` 或更新版本，详情见 [AdminNeo 安全预警](https://xuanyuan.cloud/blog/adminneo-cve-2026-96630-security-advisory?xy_from=adminneo-docker-deploy)。完整标签与更新时间见 [标签列表](https://xuanyuan.cloud/r/adminneoorg/adminneo/tags?xy_from=adminneo-docker-deploy)。

### 配套 MySQL 标签

配套测试库使用 Docker 官方 MySQL 镜像 `library/mysql` 的 **`8.4.13`**，属于 8.4 长期支持线的具体版本，与 `8.4.13.1`、`8.4` 指向同一组 `linux/amd64`、`linux/arm64` 镜像；容器内实际运行的是 MySQL Server `8.4.13.1-1.el9`（`mysqld 8.4.13`）。`8.4`、`8`、`lts`、`latest` 都会随上游更新改变指向，其中 `latest` 当前指向 `26.10.0.1`，均不写入本文命令。

连接已有数据库时不需要部署这个测试库，可以直接删除后文 `compose.yaml` 中的 `mysql` 服务及相关步骤。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=adminneo-docker-deploy) **加速拉取** AdminNeo 与配套 MySQL 测试库：

```bash
docker pull docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
docker pull docker.xuanyuan.run/library/mysql:8.4.13
```

AdminNeo 镜像的拉取输出：

```text
5.9.1: Pulling from adminneoorg/adminneo
881fc932939e: Pull complete
9a0f39f51995: Pull complete
1d688cf5c42e: Pull complete
f31c99cf92df: Pull complete
ebb264c7de66: Pull complete
3a794b214b9e: Pull complete
28330d83a01a: Pull complete
0bd1a6d5b844: Pull complete
872822a58a0d: Pull complete
fd1b6896fd0b: Pull complete
8ff837388fe9: Pull complete
39089326204b: Pull complete
24499c3916f2: Pull complete
4f4fb700ef54: Pull complete
5e601c22c068: Pull complete
9965ec545fce: Pull complete
44136fa355b3: Download complete
9d09aab84d0a: Download complete
Digest: sha256:46e672fc1a1d23e40150b70df061573ceb25136167fb2927227456d4201f9f7e
Status: Downloaded newer image for docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
```

配套 MySQL 镜像的拉取输出：

```text
8.4.13: Pulling from library/mysql
4eb041f1c0c8: Pull complete
d0a06b14467a: Pull complete
6f8a7541e1c6: Pull complete
e44a902851f9: Pull complete
03d72ba1513a: Pull complete
5732e5d6f134: Pull complete
2e0bef96c96e: Pull complete
79bd3270d327: Pull complete
54c9de00c3e5: Pull complete
9994b4c57ac5: Pull complete
408ebbc0af28: Download complete
0ac4eec43f03: Download complete
Digest: sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac
Status: Downloaded newer image for docker.xuanyuan.run/library/mysql:8.4.13
docker.xuanyuan.run/library/mysql:8.4.13
```

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
docker images docker.xuanyuan.run/library/mysql:8.4.13
```

```text
IMAGE                                            ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/adminneoorg/adminneo:5.9.1   46e672fc1a1d        234MB         59.4MB    U
docker.xuanyuan.run/library/mysql:8.4.13         2eefa3710282        1.1GB          247MB
```

如果拉取时提示认证失败或权限不足，按 [登录认证方式](https://xuanyuan.cloud/usage/login?xy_from=adminneo-docker-deploy) 与 [免认证方式](https://xuanyuan.cloud/usage/nologin?xy_from=adminneo-docker-deploy) 处理。

## Docker Compose 部署

工作目录使用 `/www/wwwroot/adminneo`，macOS 用 `~/docker/adminneo`。AdminNeo 自身不保存业务数据，主路径只挂载自定义 CSS 与 JS 文件；使用 SQLite 时的文件挂载见「浏览器登录与使用」。主路径的 `compose.yaml` 会同时启动一个 MySQL 8.4 测试库，方便马上验证登录。

### 创建目录与自定义文件

```bash
sudo mkdir -p /www/wwwroot/adminneo/custom /www/wwwroot/adminneo/mysql-data
sudo chown -R "$USER":"$USER" /www/wwwroot/adminneo
cd /www/wwwroot/adminneo
touch custom/adminneo.css custom/adminneo.js
```

`custom/adminneo.css` 和 `custom/adminneo.js` 先创建为空文件，后续可按需填写；Compose 会以只读方式把它们挂载到 AdminNeo 的自动加载位置。`mysql-data` 用于保存配套 MySQL 的数据文件。先把目录所有者改为当前用户，后续非 root 用户也能直接写入 `compose.yaml`、`.env` 和自定义文件。

### 生成 MySQL 测试库口令

配套测试库的 root 口令和业务账号口令随机生成并写入 `.env`，供 Compose 读取；登录 AdminNeo 时要输入的是业务账号 `adminneo_demo` 的口令，另存一份到 `mysql_password.txt` 方便查看。

```bash
cd /www/wwwroot/adminneo
MYSQL_ROOT_PASSWORD="$(openssl rand -hex 16)"
MYSQL_PASSWORD="$(openssl rand -hex 16)"
umask 077
cat > .env <<EOF
MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
MYSQL_PASSWORD=${MYSQL_PASSWORD}
EOF
printf '%s
' "$MYSQL_PASSWORD" > mysql_password.txt
umask 022
unset MYSQL_ROOT_PASSWORD MYSQL_PASSWORD
```

`.env`、`mysql_password.txt` 和 `mysql-data` 都不要提交到公开仓库或发到聊天记录里。MySQL 官方镜像只在 `mysql-data` 为空的第一次启动时读取 `MYSQL_*` 变量创建库和账号；目录里已经有数据后，再生成新口令不会修改已有账号密码。


### 写入 compose.yaml

```bash
cd /www/wwwroot/adminneo
cat > compose.yaml <<'EOF'
name: adminneo

services:
  adminneo:
    image: docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
    container_name: adminneo
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      NEO_COLOR_VARIANT: blue
      NEO_NAVIGATION_MODE: dual
      NEO_PREFER_SELECTION: "true"
      NEO_JSON_VALUES_DETECTION: "true"
      NEO_JSON_VALUES_AUTO_FORMAT: "true"
      NEO_HIDDEN_DATABASES: "__system"
      NEO_HIDDEN_SCHEMAS: "__system"
      NEO_RECORDS_PER_PAGE: "50"
      NEO_SQL_AUTOCOMPLETION: "true"
      NEO_VERSION_VERIFICATION: "true"
    volumes:
      - ./custom/adminneo.css:/var/www/html/adminneo.css:ro
      - ./custom/adminneo.js:/var/www/html/adminneo.js:ro

  mysql:
    image: docker.xuanyuan.run/library/mysql:8.4.13
    container_name: adminneo-mysql
    restart: unless-stopped
    stop_grace_period: 60s
    environment:
      TZ: Asia/Shanghai
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: adminneo_demo
      MYSQL_USER: adminneo_demo
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_0900_ai_ci
    volumes:
      - ./mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -uroot -p$$MYSQL_ROOT_PASSWORD --silent"]
      start_period: 30s
      interval: 5s
      timeout: 5s
      retries: 20
EOF
```

| 配置 | 作用 |
|------|------|
| `adminneo` 的 `image` | 固定使用 `5.9.1` 版本 |
| `"8080:8080"` | 宿主机 **8080** → 容器 **8080**；宿主机端口被占时改左侧，如 `"18080:8080"` |
| `NEO_COLOR_VARIANT` / `NEO_NAVIGATION_MODE` | 蓝色配色；左侧导航同时显示主操作与次入口 |
| `NEO_PREFER_SELECTION` | 点击表名时优先进入数据选择 |
| `NEO_JSON_VALUES_DETECTION` / `NEO_JSON_VALUES_AUTO_FORMAT` | 识别文本列中的 JSON 并高亮，编辑时自动格式化 |
| `NEO_HIDDEN_DATABASES` / `NEO_HIDDEN_SCHEMAS` | 界面隐藏系统库与系统 schema；仅隐藏，不限制访问 |
| `NEO_RECORDS_PER_PAGE` / `NEO_SQL_AUTOCOMPLETION` / `NEO_VERSION_VERIFICATION` | 每页 50 条；开启 SQL 自动补全与版本检查 |
| AdminNeo 的 `volumes` | 把自定义 CSS / JS 只读挂载到 `/var/www/html` 下，空文件不影响页面 |
| `mysql` 服务 | 配套 MySQL 8.4 测试库；不需要时整段删除，并把 `.env`、`mysql-data` 一并清理 |
| `MYSQL_ROOT_PASSWORD` / `MYSQL_PASSWORD` | 从同目录 `.env` 读取；只在数据目录为空的第一次初始化时写入数据库 |
| `MYSQL_DATABASE` / `MYSQL_USER` | 第一次初始化时创建库 `adminneo_demo` 和同名用户，该用户被授予这个库的全部权限 |
| `mysql` 的 `command` | 服务端默认字符集 `utf8mb4`、排序规则 `utf8mb4_0900_ai_ci` |
| `./mysql-data` | MySQL 数据目录，映射到容器内 `/var/lib/mysql`；删除容器不会删除它 |
| `healthcheck` | 用 `mysqladmin ping` 检查服务是否可登录；`docker compose ps` 显示 `healthy` 后再登录 |
| `stop_grace_period: 60s` | 停止前留给 InnoDB 完成落盘 |

布尔值与环境变量中的数字在 Compose 里加引号写成字符串，避免 YAML 类型推断造成传参差异。`mysql` 服务没有 `ports`，宿主机无法直接连接 3306，只有同一个 Compose 网络内的 AdminNeo 等容器可以访问 `mysql:3306`；需要从宿主机用客户端连接测试库时，再给 `mysql` 增加 `"127.0.0.1:13306:3306"`，不要发布到公网地址。

### 启动与验证

```bash
cd /www/wwwroot/adminneo
docker compose up -d
docker compose ps
docker compose logs --tail 80
```

`docker compose up -d` 的启动输出：

```text
[+] up 3/3
 ✔ Network adminneo_default Created 0.3s
 ✔ Container adminneo-mysql Started 3.3s
 ✔ Container adminneo       Started 5.2s
```

`docker compose ps` 输出（刚启动时两个容器都在健康检查阶段）：

```text
NAME             IMAGE                                            COMMAND                  SERVICE    CREATED         STATUS                            PORTS
adminneo         docker.xuanyuan.run/adminneoorg/adminneo:5.9.1   "/usr/bin/supervisor…"   adminneo   9 seconds ago   Up 5 seconds (health: starting)   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp
adminneo-mysql   docker.xuanyuan.run/library/mysql:8.4.13         "docker-entrypoint.s…"   mysql      9 seconds ago   Up 6 seconds (health: starting)   3306/tcp, 33060/tcp
```

`docker compose logs --tail 80` 关键行（节选，已合并两容器的启动过程）：

```text
adminneo        | 2026-12-21 12:08:26,889 INFO supervisord started with pid 1
adminneo        | 2026-12-21 12:08:27,892 INFO spawned: 'nginx' with pid 7
adminneo        | 2026-12-21 12:08:27,895 INFO spawned: 'php-fpm' with pid 8
adminneo        | 2026-12-21 12:08:28,898 INFO success: nginx entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
adminneo        | 2026-12-21 12:08:28,898 INFO success: php-fpm entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
adminneo-mysql  | 2026-12-21 20:08:20+08:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13.1-1.el9 started.
adminneo-mysql  | 2026-12-21 20:08:26+08:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
adminneo-mysql  | 2026-12-21 20:08:27+08:00 [Note] [Entrypoint]: Initializing database files
adminneo-mysql  | 2026-12-21T12:08:27.277984Z 0 [System] [MY-013169] [Server] /usr/sbin/mysqld (mysqld 8.4.13) initializing of server in progress as process 87
adminneo-mysql  | 2026-12-21T12:08:27.277989Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.1'
adminneo-mysql  | 2026-12-21 20:09:15+08:00 [Note] [Entrypoint]: Database files initialized
adminneo-mysql  | 2026-12-21 20:09:15+08:00 [Note] [Entrypoint]: Starting temporary server
adminneo-mysql  | 2026-12-21T12:09:23.571865Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.13'  socket: '/var/run/mysqld/mysqld.sock'  port: 0  MySQL Community Server - GPL.
adminneo-mysql  | 2026-12-21 20:09:37+08:00 [Note] [Entrypoint]: Creating database adminneo_demo
adminneo-mysql  | 2026-12-21 20:09:37+08:00 [Note] [Entrypoint]: Creating user adminneo_demo
adminneo-mysql  | 2026-12-21 20:09:38+08:00 [Note] [Entrypoint]: Giving user adminneo_demo access to schema adminneo_demo
adminneo-mysql  | 2026-12-21 20:09:40+08:00 [Note] [Entrypoint]: MySQL init process done. Ready for start up.
adminneo-mysql  | 2026-12-21T12:09:47.938436Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.13'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
```

日志显示 AdminNeo 的 nginx 与 php-fpm 已进入 RUNNING 状态；MySQL 首次启动会初始化数据目录，启动临时服务创建库 `adminneo_demo` 与同名用户并授予该库权限，关闭临时服务后正式监听 3306 并输出 `ready for connections. Version: '8.4.13' ... port: 3306`。本次从 Entrypoint 启动到正式就绪约 1 分半钟，在 `docker compose ps` 状态变为 `Up (healthy)` 之前先不要登录；运行 2 小时后核对，两容器均为 `healthy`：

```text
NAME             IMAGE                                            COMMAND                  SERVICE    CREATED       STATUS                 PORTS
adminneo         docker.xuanyuan.run/adminneoorg/adminneo:5.9.1   "/usr/bin/supervisor…"   adminneo   2 hours ago   Up 2 hours (healthy)   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp
adminneo-mysql   docker.xuanyuan.run/library/mysql:8.4.13         "docker-entrypoint.s…"   mysql      2 hours ago   Up 2 hours (healthy)   3306/tcp, 33060/tcp
```

看到 `adminneo` 与 `mysql` 都是 `Up (healthy)` 且日志没有报错后，在浏览器打开：

```text
http://服务器IP:8080
```

只查看 MySQL 日志可执行 `docker compose logs --tail 80 mysql`。本机访问用 `http://127.0.0.1:8080`。如果页面打不开，先检查云服务器安全组或宿主机防火墙是否放行 8080，再看后文「常见问题」。

### 常用环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `NEO_THEME` | `default` | 主题，可选 `default`、`dune` |
| `NEO_COLOR_VARIANT` | `blue` | 配色：`blue`、`green`、`orange`、`purple`、`red` |
| `NEO_NAVIGATION_MODE` | `simple` | 左侧导航：`simple`、`dual`、`hover`、`reversed` |
| `NEO_PREFER_SELECTION` | `false` | 将数据选择作为表链接的默认操作 |
| `NEO_JSON_VALUES_DETECTION` | `false` | 检测文本列中的 JSON 对象和数组 |
| `NEO_JSON_VALUES_AUTO_FORMAT` | `false` | 编辑时自动格式化 JSON 值 |
| `NEO_ENUM_AS_SELECT_THRESHOLD` | `5` | 选项数超过该值时，`enum` 字段改用下拉框 |
| `NEO_RELATION_LINKS` | `false` | 显示指向引用当前行的表的链接 |
| `NEO_RECORDS_PER_PAGE` | `50` | 每页显示的记录数 |
| `NEO_SQL_AUTOCOMPLETION` | `true` | SQL 输入框启用自动补全 |
| `NEO_VERSION_VERIFICATION` | `true` | 启用新版本检查 |
| `NEO_HIDDEN_DATABASES` / `NEO_HIDDEN_SCHEMAS` | `null` | 界面隐藏的库 / schema，逗号分隔；`__system` 展开为全部系统对象 |
| `NEO_VISIBLE_COLLATIONS` | `null` | 编辑库表时保留下拉框中的排序规则，支持通配符 |
| `NEO_DEFAULT_DRIVER` | `null` | 登录页默认驱动代码，如 `mysql`、`pgsql`、`sqlite` |
| `NEO_DEFAULT_SERVER` | `null` | 登录页默认服务器地址，如 `192.168.1.20:3306` |
| `NEO_DEFAULT_DATABASE` | `null` | 登录页默认数据库名 |
| `NEO_DEFAULT_PASSWORD_HASH` | `null` | 无密码数据库的默认访问密码哈希；设为空字符串才允许无密码连接 |
| `NEO_CSS_URLS` / `NEO_JS_URLS` | `null` | 额外自定义 CSS / JS 文件列表，逗号分隔 |
| `NEO_SSL_KEY` / `NEO_SSL_CERTIFICATE` / `NEO_SSL_CA_CERTIFICATE` | `null` | MySQL 客户端密钥、证书与 CA 在容器内的路径 |
| `NEO_SSL_TRUST_SERVER_CERTIFICATE` | `null` | MySQL / SQL Server 是否信任服务器证书（`true` / `false`） |
| `NEO_SSL_MODE` | `null` | PostgreSQL 的 `sslmode` 值 |
| `NEO_SSL_ENCRYPT` | `null` | SQL Server 是否加密通信（`true` / `false`） |

完整变量与默认值见 [adminneoorg/adminneo 镜像页](https://xuanyuan.cloud/r/adminneoorg/adminneo?xy_from=adminneo-docker-deploy) 的 Configuration 表。

### 自定义样式与插件

AdminNeo 会自动加载 `/var/www/html` 下与入口文件同级的 `adminneo.css`、`adminneo-light.css`、`adminneo-dark.css` 和 `adminneo.js`。主路径已经通过只读挂载接入 `custom/adminneo.css` 与 `custom/adminneo.js`，需要修改界面时直接编辑这两个文件并刷新浏览器即可，无需重建镜像。

官方镜像已经包含全部官方插件，默认并未启用。需要启用时，按 [插件文档](https://www.adminneo.org/plugins) 的格式准备 `adminneo-plugins.php`，再把该文件绑定挂载到 `/var/www/html/adminneo-plugins.php`；插件源码位于 `/var/www/html/adminneo-plugins/`。修改挂载后执行 `docker compose up -d` 使配置生效。

## 浏览器登录与使用

在浏览器打开 `http://服务器IP:8080` 后，看到的是数据库登录页。AdminNeo 本身不创建管理员账号，登录页填写的是要连接的数据库凭据（使用登录类插件时可额外要求 OTP 等验证）。

![AdminNeo 登录页：系统默认选中 MySQL，等待填写服务器地址与数据库账号](https://img.xuanyuan.cloud/docker/blog/adminneo/adminneo-1.webp)

1. 在「系统」下拉框选择数据库类型，例如 MySQL、PostgreSQL 或 SQLite。
2. 在服务器一栏填写数据库地址与端口，例如 `192.168.1.20:3306`。
3. 填写数据库用户名和密码，它们由数据库本身管理，AdminNeo 没有默认账号。
4. 如只管理某个数据库，填写数据库名；不确定时可留空，登录后从列表中选择。
5. 提交登录后，左侧会列出可见的数据库和表；点击表可以浏览记录，按界面上的 SQL、导入、导出入口完成对应操作。

数据库地址要从 AdminNeo 容器内部能够访问。容器内的 `127.0.0.1` 是 AdminNeo 容器自己，不是宿主机：数据库在宿主机上时填宿主机局域网 IP；数据库是同一个 Compose 项目里的服务时，填服务名加端口，例如 `mysql:3306`；数据库在另一台服务器时，确认数据库监听地址、防火墙和白名单允许容器所在宿主机访问。

使用 SQLite 时，AdminNeo 需要读取容器内的数据库文件。先在宿主机创建 `data/` 目录，在 `compose.yaml` 的 `volumes` 下增加一行 `- ./data:/var/www/html/data`，然后重新执行 `docker compose up -d`，登录页选择 SQLite 并填写 `/var/www/html/data/your.db`；同时确保容器进程对该目录有读写权限。SQLite 属于无密码数据库，AdminNeo 默认拒绝无密码连接，处理方式见「常见问题」。


### 连接配套 MySQL 测试库

按主路径启动后，在登录页用下面的信息连接配套测试库：

| 登录项 | 填写内容 |
|--------|----------|
| 数据库类型 | MySQL |
| 服务器 | `mysql:3306` |
| 用户名 | `adminneo_demo` |
| 密码 | 在宿主机执行 `cat /www/wwwroot/adminneo/mysql_password.txt` 查看 |
| 数据库 | `adminneo_demo` |

![AdminNeo 登录配套 MySQL 测试库：服务器填 mysql:3306，用户名和数据库填 adminneo_demo，密码取自 mysql_password.txt](https://img.xuanyuan.cloud/docker/blog/adminneo/adminneo-2.webp)

`mysql` 是 `compose.yaml` 里的服务名，AdminNeo 与它在同一个 Compose 网络内，可以直接解析。服务器栏不能填 `127.0.0.1:3306` 或 `localhost:3306`，它们都指向 AdminNeo 容器自己；实测填 `localhost:3306` 时登录请求返回 403，改成 `mysql:3306` 后正常进入。

提交登录后进入 `adminneo_demo` 数据库，顶部路径显示 `mysql:3306 » adminneo_demo`，左侧出现该库与「SQL 命令」「导入」「导出」「创建表」入口，初始没有任何表：

![AdminNeo 已登录 adminneo_demo 测试库：界面提示没有表，可创建表或打开 SQL 命令](https://img.xuanyuan.cloud/docker/blog/adminneo/adminneo-3.webp)

用上面的信息可以正常登录并看到该页面，nginx 访问日志中 `GET /?mysql=mysql%3A3306&username=adminneo_demo&db=adminneo_demo` 返回 200。

接下来可以按界面上的「创建表」新建测试表并插入几条记录，再打开「SQL 命令」执行 `SELECT VERSION();` 与 `SELECT DATABASE(), CURRENT_USER();`，确认连接到的版本、当前库与账号。不再需要测试库时，先执行 `docker compose down`，从 `compose.yaml` 中删除 `mysql` 服务，再执行 `docker compose up -d` 重新启动 AdminNeo；确认不需要测试数据后，可删除 `.env`、`mysql_password.txt` 与 `mysql-data`。

## 安全与生产建议

AdminNeo 是直接操作数据库的入口，拿到页面访问权并掌握数据库凭据的人可以执行任意 SQL。官方建议通过 IP 白名单、Web 服务器访问密码或安全插件（例如 OTP 登录）限制访问；官方镜像已内置全部驱动与插件，无法像单文件下载那样只编译需要的驱动，因此更需要网络与身份层的限制。

- **限制来源**：在云安全组和宿主机防火墙中只放行管理员 IP 访问宿主机 8080；需要公网访问时，把 AdminNeo 放在 Nginx、Caddy 等 HTTPS 反向代理之后，并在代理层增加认证与白名单。由同机反向代理转发时，可以把端口映射改为 `"127.0.0.1:8080:8080"`，只监听本机回环地址。
- **使用最小权限数据库账号**：为 AdminNeo 单独创建管理账号，只授予需要的数据库与操作权限；不要长期使用 root、sa 等高权限账号，也不要将数据库端口对公网开放。
- **测试库不要暴露**：配套 `mysql` 服务没有发布宿主机端口，只在 Compose 网络内可访问。不要为远程连接添加 `3306:3306` 公网映射；需要从宿主机客户端连入时，使用 `"127.0.0.1:13306:3306"`。
- **理解隐藏选项的边界**：`NEO_HIDDEN_DATABASES` 与 `NEO_HIDDEN_SCHEMAS` 只从界面隐藏对象，官方文档明确说明它们不会限制通过 URL 参数访问，不能当作访问控制。
- **谨慎信任证书**：`NEO_SSL_TRUST_SERVER_CERTIFICATE=true` 会接受 MySQL / SQL Server 的自签名证书，仅在受信任的内网且确有需要时开启；其他情况应配置正确的 CA 证书。
- **持续更新**：保持 `5.9.1` 或更高的安全版本，升级前查看 Release Notes，不要回退到 5.5.1 之前的标签。

## 备选：docker run

没有 Compose 或只想临时体验时，可以用 `docker run`。若按上文已经启动了 Compose，先在工作目录执行 `docker compose down`，避免容器名和 8080 端口冲突。

先创建网络，让 AdminNeo 与 MySQL 测试库能够通过容器名互通（若已按上文创建过目录，可跳过前两行）：

```bash
sudo mkdir -p /www/wwwroot/adminneo/custom /www/wwwroot/adminneo/mysql-data
sudo chown -R "$USER":"$USER" /www/wwwroot/adminneo
docker network create adminneo-net
```

启动 AdminNeo：

```bash
docker run -d 
  --name adminneo 
  --network adminneo-net 
  --restart unless-stopped 
  -p 8080:8080 
  -e NEO_COLOR_VARIANT=blue 
  -e NEO_NAVIGATION_MODE=dual 
  -e NEO_PREFER_SELECTION=true 
  -e NEO_JSON_VALUES_DETECTION=true 
  -e NEO_JSON_VALUES_AUTO_FORMAT=true 
  -e NEO_HIDDEN_DATABASES=__system 
  -e NEO_HIDDEN_SCHEMAS=__system 
  -e NEO_RECORDS_PER_PAGE=50 
  -e NEO_SQL_AUTOCOMPLETION=true 
  -e NEO_VERSION_VERIFICATION=true 
  -v /www/wwwroot/adminneo/custom/adminneo.css:/var/www/html/adminneo.css:ro 
  -v /www/wwwroot/adminneo/custom/adminneo.js:/var/www/html/adminneo.js:ro 
  docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
```

需要配套 MySQL 测试库时，再执行下面的命令生成口令并启动：

```bash
MYSQL_ROOT_PASSWORD="$(openssl rand -hex 16)"
MYSQL_PASSWORD="$(openssl rand -hex 16)"
printf '%s
' "$MYSQL_PASSWORD" > /www/wwwroot/adminneo/mysql_password.txt
chmod 600 /www/wwwroot/adminneo/mysql_password.txt
docker run -d 
  --name adminneo-mysql 
  --network adminneo-net 
  --network-alias mysql 
  --restart unless-stopped 
  --stop-timeout 60 
  -e TZ=Asia/Shanghai 
  -e MYSQL_ROOT_PASSWORD="$MYSQL_ROOT_PASSWORD" 
  -e MYSQL_DATABASE=adminneo_demo 
  -e MYSQL_USER=adminneo_demo 
  -e MYSQL_PASSWORD="$MYSQL_PASSWORD" 
  -v /www/wwwroot/adminneo/mysql-data:/var/lib/mysql 
  docker.xuanyuan.run/library/mysql:8.4.13
unset MYSQL_ROOT_PASSWORD MYSQL_PASSWORD
```

`--network-alias mysql` 让这个容器在 `adminneo-net` 内同时以 `mysql` 这个名字被解析，登录页服务器仍填 `mysql:3306`。MySQL 镜像只在数据目录为空的第一次启动时读取 `MYSQL_*` 变量；如果 `mysql-data` 已被前文的 Compose 步骤初始化，新生成的口令不会生效，请沿用原来的 `.env` 与 `mysql_password.txt`，或在确认不需要旧数据后清空 `mysql-data` 再启动。

- 挂载自定义 CSS / JS 前，宿主机上的 `/www/wwwroot/adminneo/custom/adminneo.css` 与 `/www/wwwroot/adminneo/custom/adminneo.js` 必须已经存在，否则 Docker 会把文件路径创建成目录。
- `--stop-timeout 60` 让 MySQL 在停止前有时间写完数据。`docker run` 没有 Compose 的 `healthcheck` 状态，可用 `docker logs -f adminneo-mysql` 看到包含 `ready for connections` 的日志后再登录。
- 浏览器访问地址仍是 `http://服务器IP:8080`。临时体验可去掉 `--restart unless-stopped` 与挂载项；需要长期运行时仍建议使用 Compose 管理配置。

## 升级与回退

1. 备份要保留的数据：数据库用 `mysqldump` 等工具导出；SQLite 文件和自定义 CSS / JS 从挂载目录复制；配套测试库可先 `docker compose stop mysql`，再备份 `mysql-data` 目录或用 `mysqldump` 导出。
2. 在 [标签列表](https://xuanyuan.cloud/r/adminneoorg/adminneo/tags?xy_from=adminneo-docker-deploy) 或 Release Notes 确认目标版本标签，修改 `compose.yaml` 中 `image:` 的版本号；使用 `docker run` 时修改命令里的镜像标签。升级配套 MySQL 时同样修改 `mysql` 服务的 `image:` 标签，并先核对其 Release Notes。
3. 执行升级：

```bash
cd /www/wwwroot/adminneo
docker compose pull
docker compose up -d
```

4. 查看 `docker compose ps` 与 `docker compose logs --tail 80`，再打开登录页连接数据库，用一条只读查询确认正常。
5. 升级异常时把标签改回 `5.9.1`，重新执行 `docker compose up -d`。AdminNeo 容器不保存业务数据，但数据库结构变更无法靠回退镜像撤销，操作前先备份数据库。

## 常见问题

**Q1：页面打不开或提示连接被拒绝？**

先看 `docker compose ps` 中容器是否为 `Up`，再看 `docker compose logs --tail 80` 是否有启动报错；确认云安全组或宿主机防火墙已放行宿主机 8080，并且访问的 IP 和端口正确。

**Q2：登录数据库失败，应该先查什么？**

先核对「服务器」填写的是容器能够访问到的地址：AdminNeo 容器内的 `127.0.0.1` 指向容器自身，不是宿主机；数据库在宿主机时填宿主机局域网 IP，在同一个 Compose 项目里时填服务名与端口（如 `mysql:3306`），在远端时检查远端防火墙和数据库白名单。使用配套测试库时，服务器填 `mysql:3306`、用户名和数据库都填 `adminneo_demo`、密码取自 `mysql_password.txt`，并确认 `docker compose ps` 中 `mysql` 已经是 `healthy`；登录请求返回 403 时，先检查「服务器」是否误填成 `localhost:3306`。随后核对端口、用户名、密码、数据库名，以及该账号是否允许从容器所在网络登录；也可以查看 `docker compose logs --tail 80` 或 `docker compose logs --tail 80 mysql` 中的错误信息。

**Q3：连接 SQLite 等无密码数据库时被拒绝？**

AdminNeo 默认不允许连接没有密码的数据库。可以在 `environment` 中设置 `NEO_DEFAULT_PASSWORD_HASH` 为密码哈希，由 AdminNeo 自己校验登录密码；只有明确了解风险时，才把它设为空字符串放开无密码连接。官方说明见 [无密码数据库](https://www.adminneo.org/password)。SQLite 数据库文件还需要放在容器内可读写的挂载目录里，并在登录页填写容器内路径。

**Q4：看不到某些数据库或 schema？**

主路径的 `NEO_HIDDEN_DATABASES: "__system"` 与 `NEO_HIDDEN_SCHEMAS: "__system"` 会把系统库和系统 schema 从界面隐藏。需要显示时，删掉这两项或改成具体名称后重新 `docker compose up -d`。注意隐藏只影响界面展示，不会限制通过 URL 访问。

**Q5：为什么不用 `latest`？**

`latest` 会随上游发版移动，下一次 `docker compose pull` 可能换到未验证的版本；`devel` 则是开发构建。本文命令固定使用 AdminNeo `5.9.1` 与 MySQL `8.4.13`，旧版本的漏洞风险见「标签怎么选」。

**Q6：宿主机 8080 已被占用怎么办？**

把 `compose.yaml` 中的 `"8080:8080"` 改为 `"18080:8080"` 或其他空闲端口，执行 `docker compose up -d`，访问 `http://服务器IP:18080`。容器内的 AdminNeo 仍监听 8080，不需要修改镜像配置。

**Q7：重建容器会丢数据吗？**

AdminNeo 不保存业务数据，数据库内容与账号都不在容器里，重建容器不会影响它们。需要长期保留的是宿主机上的自定义 CSS / JS（以及启用插件时的 PHP 文件）、SQLite 数据库文件和配套 MySQL 的 `mysql-data` 目录，它们位于绑定挂载的目录中。容器内的 PHP 会话在重建后失效，重新登录即可。

**Q8：如何让登录页预填服务器地址？**

在 `environment` 中设置 `NEO_DEFAULT_DRIVER`、`NEO_DEFAULT_SERVER`、`NEO_DEFAULT_DATABASE`，例如分别填 `mysql`、`192.168.1.20:3306`、`app_db`。这些变量只预填驱动、地址和库名，不保存数据库密码，登录时仍需输入账号密码。

**Q9：AdminNeo 与 Adminer 的配置能直接混用吗？**

AdminNeo 基于 Adminer 开发，界面、配置与插件体系已有自己的文档，版本号从 5.x 演进，并做过向后不兼容的重构。部署 AdminNeo 请参考本文及 [官方配置文档](https://www.adminneo.org/configuration)，不要直接套用 Adminer 的旧配置说明。

**Q10：配套 MySQL 测试库登录失败，或修改 `.env` 后口令不生效？**

先看 `docker compose ps` 中 `mysql` 是否为 `healthy`，未就绪时用 `docker compose logs --tail 80 mysql` 查看初始化报错。再核对服务器 `mysql:3306`、用户名 `adminneo_demo`、数据库 `adminneo_demo`，密码取自 `mysql_password.txt`。

MySQL 官方镜像只在 `mysql-data` 为空的第一次初始化时读取 `MYSQL_*` 变量；数据目录已有内容后，重新生成 `.env` 或修改口令不会更新库里的账号。需要重来时，确认不需要旧数据后先执行 `docker compose down`，删除 `mysql-data` 目录中的内容，再按「生成 MySQL 测试库口令」重新生成并启动。MySQL 8.4 默认使用 `caching_sha2_password` 认证插件，实测本文官方 AdminNeo 镜像（基于 PHP 8.5 并带有 `mysqli` 扩展）可按上文信息正常登录，不需要在测试库里启用旧的认证插件；如果使用的是自行构建的 AdminNeo 镜像，确认其中包含 `mysqli` 扩展。

## 命令速查

```bash
docker pull docker.xuanyuan.run/adminneoorg/adminneo:5.9.1
docker pull docker.xuanyuan.run/library/mysql:8.4.13

cd /www/wwwroot/adminneo
docker compose up -d
docker compose ps
docker compose logs --tail 80
# 等 mysql 状态变为 healthy；浏览器打开 http://服务器IP:8080
# 测试库登录：MySQL / mysql:3306 / adminneo_demo / 密码见 mysql_password.txt / adminneo_demo

docker compose down
```

没有 Compose 时使用「备选：docker run」中的命令。浏览器入口是 `http://服务器IP:8080`。


## 延伸阅读

| 资源 | 链接 |
|------|------|
| [adminneoorg/adminneo 镜像页](https://xuanyuan.cloud/zh/r/adminneoorg/adminneo?xy_from=adminneo-docker-deploy) | [https://xuanyuan.cloud/zh/r/adminneoorg/adminneo](https://xuanyuan.cloud/zh/r/adminneoorg/adminneo?xy_from=adminneo-docker-deploy) |
| [adminneoorg/adminneo 概览](https://xuanyuan.cloud/r/adminneoorg/adminneo?xy_from=adminneo-docker-deploy) | [https://xuanyuan.cloud/r/adminneoorg/adminneo](https://xuanyuan.cloud/r/adminneoorg/adminneo?xy_from=adminneo-docker-deploy) |
| [adminneoorg/adminneo 标签列表](https://xuanyuan.cloud/r/adminneoorg/adminneo/tags?xy_from=adminneo-docker-deploy) | [https://xuanyuan.cloud/r/adminneoorg/adminneo/tags](https://xuanyuan.cloud/r/adminneoorg/adminneo/tags?xy_from=adminneo-docker-deploy) |
| [library/mysql 镜像页](https://xuanyuan.cloud/r/library/mysql?xy_from=adminneo-docker-deploy) | [https://xuanyuan.cloud/r/library/mysql](https://xuanyuan.cloud/r/library/mysql?xy_from=adminneo-docker-deploy) |
| [Docker Hub · library/mysql](https://hub.docker.com/_/mysql) | [https://hub.docker.com/_/mysql](https://hub.docker.com/_/mysql) |
| [AdminNeo 官方网站](https://www.adminneo.org/) | [https://www.adminneo.org/](https://www.adminneo.org/) |
| [AdminNeo 配置文档](https://www.adminneo.org/configuration) | [https://www.adminneo.org/configuration](https://www.adminneo.org/configuration) |
| [AdminNeo 插件文档](https://www.adminneo.org/plugins) | [https://www.adminneo.org/plugins](https://www.adminneo.org/plugins) |
| [AdminNeo 无密码数据库说明](https://www.adminneo.org/password) | [https://www.adminneo.org/password](https://www.adminneo.org/password) |
| [GitHub · adminneo-org/adminneo](https://github.com/adminneo-org/adminneo) | [https://github.com/adminneo-org/adminneo](https://github.com/adminneo-org/adminneo) |
| [Release v5.9.1](https://github.com/adminneo-org/adminneo/releases/tag/v5.9.1) | [https://github.com/adminneo-org/adminneo/releases/tag/v5.9.1](https://github.com/adminneo-org/adminneo/releases/tag/v5.9.1) |
| [Docker Hub · adminneoorg/adminneo](https://hub.docker.com/r/adminneoorg/adminneo) | [https://hub.docker.com/r/adminneoorg/adminneo](https://hub.docker.com/r/adminneoorg/adminneo) |
| [AdminNeo 安全预警（CVE-2026-96630）](https://xuanyuan.cloud/blog/adminneo-cve-2026-96630-security-advisory?xy_from=adminneo-docker-deploy) | [https://xuanyuan.cloud/blog/adminneo-cve-2026-96630-security-advisory](https://xuanyuan.cloud/blog/adminneo-cve-2026-96630-security-advisory?xy_from=adminneo-docker-deploy) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=adminneo-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=adminneo-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/adminneo-docker-deploy?xy_from=adminneo-docker-deploy)

*本文基于 [adminneoorg/adminneo:5.9.1](https://xuanyuan.cloud/zh/r/adminneoorg/adminneo?xy_from=adminneo-docker-deploy)，以 **5.9.1** 版本实测，配套 MySQL **8.4.13**，测试平台 **Ubuntu 24.04** Linux。*


