# Docker 部署 PostfixAdmin：轻松搭建 Postfix 邮件服务器管理界面

![Docker 部署 PostfixAdmin：轻松搭建 Postfix 邮件服务器管理界面](https://img.xuanyuan.cloud/docker/blog/postfix/postfix.webp)

*分类: Docker部署教程 | 标签: PostfixAdmin,library/postfixadmin,Docker,轩辕镜像,Postfix,邮件管理,虚拟域,私有化部署,部署教程 | 发布时间: 2026-12-03 10:52:22*

> PostfixAdmin 是面向 Postfix 邮件服务器的 Web 管理界面，用来管理虚拟域、邮箱、别名与配额。本文将介绍如何通过 Docker Compose 部署官方 postfixadmin 镜像与 MySQL，在浏览器里完成 setup 初始化并管理邮件域，适合自建邮局、内网邮件系统，以及需要集中管理多域邮箱账号的场景。

## PostfixAdmin 是什么

PostfixAdmin 是面向 Postfix 邮件服务器的开源 Web 管理界面。管理员在浏览器里维护虚拟域、邮箱账号、别名、配额，以及休假自动回复等常见邮局能力。官方 Docker 镜像坐标是 `library/postfixadmin`（短名 `postfixadmin`）。

它管的是邮局账号与域数据，本身不是完整邮件栈。发信、收信仍要依赖已有或另外部署的 Postfix 等组件；本镜像提供带 Apache 的管理端，数据可放在 MySQL、PostgreSQL 或 SQLite。

## PostfixAdmin 能做什么

- **虚拟域管理**：在网页里添加、停用邮件域。
- **邮箱与别名**：为用户开邮箱、设置转发别名，并限制邮箱配额。
- **休假自动回复**：为邮箱配置 vacation / out-of-office。
- **管理员分级**：先创建超级管理员，再按域分配管理权限。
- **对接已有邮局**：把管理端连到现有数据库与 SMTP，与 MTA 共用账号数据。

## 为什么要使用 PostfixAdmin

自建 Postfix 时，域、邮箱和别名若都靠手改库表或配置，换人和排错成本都很高。

PostfixAdmin 把这些操作放到浏览器里，账号数据留在自己的数据库。适合已经在跑 Postfix、希望给运维或域管理员一个 Web 后台的人，也适合先把管理台与库在 Docker 里搭好，再对接真实邮件服务。

## 使用 Docker 部署 PostfixAdmin

官方 apache 镜像里已经带好 PHP 与 Apache，再加一个 MySQL 容器，本机不必单独装 PHP。部署前准备好 Docker，并规划数据目录、setup 口令与对外端口。

接下来用 Docker Compose 写好管理端与数据库，启动服务，再在浏览器打开 setup 页创建超级管理员。

## 环境要求

本文使用 **`library/postfixadmin:4.0.7`** 版本实测，数据库使用 **`library/mysql:8.4.11`**。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。未带后缀的 `4.0.7` 与 `4.0.7-apache` 同为带 Apache 的变体。`latest` 会随发版改指向，本文命令固定 `4.0.7`。

镜像提供多架构（含 **linux/amd64**、**linux/arm64** 等）。Docker Hub 上 amd64 压缩体积约 **203 MB**。容器内 HTTP 听 **80**。本文把宿主机 **18080** 映到容器 **80**，避免占用宿主机常见的 **80** / **8080**。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/postfixadmin`）；macOS 换成 `~/docker/postfixadmin` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | 两份镜像一起用时选 **linux/amd64** 或 **linux/arm64** |
| 磁盘 | PostfixAdmin 镜像约 **203 MB**，MySQL 另计；再加 `./mysql` 数据增长 |
| 端口 | **18080→80**（HTTP）；MySQL 只在 Compose 网络内访问，不映射到宿主机 |
| 工作目录 | `/www/wwwroot/postfixadmin` |
| 账号 | 无固定默认管理员；先用 setup 口令进入 `/setup.php`，再创建超级管理员 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=postfixadmin-docker-deploy)。

## 标签怎么选

新安装使用 **`4.0.7`**（apache 变体）。不要把 `latest`、`4`、`apache` 这类浮动标签写进 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`4.0.7`** | 当前补丁版；未带后缀即为 **apache** 变体 | **是** |
| `4.0.7-apache` | 与 `4.0.7` 同内容，显式写出 apache | 可等同理解；正文统一写 `4.0.7` |
| `4.0` / `4` / `apache` / `latest` | 浮动到当前稳定线 | 否 |
| `4.0.7-fpm` / `4.0.7-fpm-alpine` | 仅 PHP-FPM，需自备 Web 服务器 | 否 |

| 数据库标签 | 说明 | 是否写入本文命令 |
|------------|------|------------------|
| **`8.4.11`** | MySQL 8.4 的具体版本 | **是** |
| `8.4` / `8` / `lts` | 随小版本移动 | 否 |
| `8.0` | 官方旧示例仍可见；新装请改用上方具体版本 | 否 |

标签见 [postfixadmin 标签列表](https://xuanyuan.cloud/r/library/postfixadmin/tags?xy_from=postfixadmin-docker-deploy) 与 [mysql 标签列表](https://xuanyuan.cloud/r/library/mysql/tags?xy_from=postfixadmin-docker-deploy)。应用发行说明见 [PostfixAdmin v4.0.7](https://github.com/postfixadmin/postfixadmin/releases/tag/v4.0.7)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=postfixadmin-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/library/postfixadmin:4.0.7
docker pull docker.xuanyuan.run/library/mysql:8.4.11
```

Ubuntu 24.04 实测：

```text
4.0.7: Pulling from library/postfixadmin
393222b1a9c7: Pull complete
5d9f46ec1aa7: Pull complete
569279408678: Pull complete
9b900f3c8363: Pull complete
4fd7af741661: Pull complete
40748add9f4f: Pull complete
cebf76626b2c: Pull complete
4f4fb700ef54: Pull complete
a7e47aebb065: Pull complete
b1587f012b83: Pull complete
16bec74f05c3: Pull complete
039b999465ef: Pull complete
db3a8dece777: Pull complete
c5393af4ecea: Pull complete
ce43bab98dcf: Pull complete
3b11953a3b62: Pull complete
410abc29921d: Pull complete
c059b0977118: Pull complete
612f353a213c: Pull complete
26b2988c308f: Pull complete
1094c6740913: Pull complete
8120ffbc6e7a: Pull complete
76aca35fc003: Download complete
Digest: sha256:c673c44559bfc1290096839342beca76b7f1137a2cfbaacbc3261facbbe17ce6
Status: Downloaded newer image for docker.xuanyuan.run/library/postfixadmin:4.0.7
docker.xuanyuan.run/library/postfixadmin:4.0.7
```

```text
8.4.11: Pulling from library/mysql
97347cf073b1: Pull complete
9b52f53ddec8: Pull complete
14bd63617e6b: Pull complete
b110fcfe52b1: Pull complete
b6ce9cfb6944: Pull complete
20c0ff10f322: Pull complete
d0655aa7539d: Pull complete
030f700852e5: Pull complete
f46a6a1ad729: Pull complete
13f4feb2e08a: Pull complete
776e9ec3533d: Download complete
564cc934d6de: Download complete
Digest: sha256:0f51e63e537a1f176423fa03ef559aabe6fa4372a53160a44bc7e75da7d15364
Status: Downloaded newer image for docker.xuanyuan.run/library/mysql:8.4.11
docker.xuanyuan.run/library/mysql:8.4.11
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=postfixadmin-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/postfixadmin`**。macOS 用 **`~/docker/postfixadmin`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `mysql/` | `/var/lib/mysql` | MySQL 数据文件 |

`POSTFIXADMIN_SETUP_PASSWORD` 必须是 PHP `password_hash()` 生成的哈希。Compose 文件里 `$` 要写成 `$$`，否则会被当成变量展开。下文演示明文口令是 **`mysecretpassword`**（官方示例哈希）；上线前请改成自己的强口令。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/postfixadmin/mysql
sudo chown -R "$USER":"$USER" /www/wwwroot/postfixadmin
cd /www/wwwroot/postfixadmin
```

macOS：

```bash
mkdir -p ~/docker/postfixadmin/mysql
cd ~/docker/postfixadmin
```

`mysql/` 里已经有数据时，不要改 `MYSQL_PASSWORD` 等初始化变量，否则新口令与库内账号对不上。

### 2. 生成 setup 口令哈希（可选）

若要换掉演示口令，用已拉取的镜像生成哈希，不必在宿主机安装 `php`：

```bash
docker run --rm --entrypoint php docker.xuanyuan.run/library/postfixadmin:4.0.7 
  -r "echo password_hash('换成你的强口令', PASSWORD_DEFAULT), PHP_EOL;"
```

把输出里的每个 `$` 改成 `$$`，填进下面的 `POSTFIXADMIN_SETUP_PASSWORD`。

### 3. 写入 compose.yaml

`18080:80` 表示宿主机 **18080** 对应容器内 **80**。数据库服务名是 **`db`**，管理端在 Compose 网络内用主机名 `db` 连接，不必把 **3306** 映射到宿主机。

```bash
cd /www/wwwroot/postfixadmin
cat > compose.yaml <<'EOF'
services:
  db:
    image: docker.xuanyuan.run/library/mysql:8.4.11
    container_name: postfixadmin-db
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: postfixadmin
      MYSQL_USER: postfixadmin
      MYSQL_PASSWORD: ChangeMe_Db_Pass
      MYSQL_ROOT_PASSWORD: ChangeMe_Root_Pass
      TZ: Asia/Shanghai
    volumes:
      - ./mysql:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-pChangeMe_Root_Pass", "--silent"]
      interval: 10s
      timeout: 5s
      retries: 30
      start_period: 40s

  postfixadmin:
    image: docker.xuanyuan.run/library/postfixadmin:4.0.7
    container_name: postfixadmin
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "18080:80"
    environment:
      POSTFIXADMIN_DB_TYPE: mysqli
      POSTFIXADMIN_DB_HOST: db
      POSTFIXADMIN_DB_USER: postfixadmin
      POSTFIXADMIN_DB_NAME: postfixadmin
      POSTFIXADMIN_DB_PASSWORD: ChangeMe_Db_Pass
      POSTFIXADMIN_SETUP_PASSWORD: $$2y$$10$$8./sbCrwpLGeWv/6auLtC.ROq/pRpm573QNdISESNqZ9p0uoL3eq6
      POSTFIXADMIN_SMTP_SERVER: postfix
      POSTFIXADMIN_SMTP_PORT: "25"
      POSTFIXADMIN_ENCRYPT: md5crypt
EOF
```

把 `ChangeMe_Db_Pass`、`ChangeMe_Root_Pass` 换成强密码，并保证两处数据库密码一致。

| 配置 | 说明 |
|------|------|
| `image` | 管理端 `4.0.7`，数据库 `8.4.11` |
| `POSTFIXADMIN_DB_*` | 连接 Compose 内的 MySQL |
| `POSTFIXADMIN_SETUP_PASSWORD` | setup 口令的 bcrypt 哈希 |
| `POSTFIXADMIN_SMTP_SERVER` | SMTP 主机名；仅试用管理界面时可先保留 `postfix` |
| `POSTFIXADMIN_ENCRYPT` | 邮箱口令在库中的加密方式，需与 Postfix / Dovecot 约定一致 |
| `18080:80` | Web 入口 |
| `./mysql` | 数据库持久化 |

### 4. 启动

```bash
cd /www/wwwroot/postfixadmin
docker compose up -d
docker compose ps
docker compose logs -f postfixadmin
```

Ubuntu 24.04 实测：首次启动时 MySQL 大约 **90 秒** 才变 healthy，随后 PostfixAdmin 才启动。

```text
[+] up 3/3
 ✔ Network postfixadmin_default Created
 ✔ Container postfixadmin-db    Healthy
 ✔ Container postfixadmin       Started

NAME              IMAGE                                            COMMAND                  SERVICE        CREATED         STATUS                   PORTS
postfixadmin      docker.xuanyuan.run/library/postfixadmin:4.0.7   "/usr/local/bin/dock…"   postfixadmin   5 minutes ago   Up 4 minutes             0.0.0.0:18080->80/tcp, [::]:18080->80/tcp
postfixadmin-db   docker.xuanyuan.run/library/mysql:8.4.11         "docker-entrypoint.s…"   db             5 minutes ago   Up 5 minutes (healthy)   3306/tcp, 33060/tcp
```

入口脚本会先写配置并执行 `public/upgrade.php`，空库会从版本 **0** 升到 **1852**，可能要一两分钟。升级结束前容器内还没有进程听 **80**，此时访问 `18080` 会连接被拒绝。盯日志直到出现 Apache 就绪行：

```text
Postfixadmin not found in /var/www/html - copying now...
Complete! Postfixadmin has been successfully copied to /var/www/html
Write config to /var/www/html/config.local.php
...
 ** Running database / environment upgrade.php
<p>Updating database:</p><p>- old version: 0; target version: 1852</p>
...
<p>updating to version 1852 (MySQL)...
 &nbsp; done
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 172.24.0.3. Set the 'ServerName' directive globally to suppress this message
[Thu Dec 03 02:34:55.797121 2026] [mpm_prefork:notice] [pid 1:tid 1] AH00163: Apache/2.4.71 (Debian) PHP/8.4.28 configured -- resuming normal operations
[Thu Dec 03 02:34:55.797198 2026] [core:notice] [pid 1:tid 1] AH00094: Command line: 'apache2 -D FOREGROUND'
```

看到 `resuming normal operations` 后，再测：

```bash
curl -sI http://127.0.0.1:18080/setup.php
```

实测打开 `http://192.168.1.35:18080/setup.php` 返回 **200**。若仍连不上，见「常见问题」。

## 浏览器首次使用

浏览器访问：

```text
http://服务器IP:18080/setup.php
```

把 `服务器IP` 换成你的主机地址。实测为 `http://192.168.1.35:18080/setup.php`。

### 1. 用 setup 口令进入安装页

先看页面上的检查项：`setup_password configured`、数据库已连接、库表更新已应用。然后在「Login with setup_password」填入明文口令，演示是 **`mysecretpassword`**。这是安装口令，不是后台管理员密码。

Compose 里哈希已经写好时，直接登录即可。页面中部的「Generate setup_password」只在你要换口令、重新生成哈希时再用。

![PostfixAdmin setup：确认库连接与升级完成后，用 setup 口令进入安装](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-1.webp)

### 2. 创建超级管理员

进入后在同一页填写超级管理员。管理员名必须是**完整邮箱**（例如 `admin@example.com`），不能用 `Admin`。登录密码实测至少包含 **2 个数字**，否则会创建失败。

表单里的「Setup password」仍填安装口令 `mysecretpassword`；「Password」填管理员自己的登录密码。点「Add Admin」完成后，打开登录页：

```text
http://服务器IP:18080/login.php
```

![PostfixAdmin setup：用邮箱格式管理员名创建超级管理员](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-2.webp)

### 3. 登录管理后台

用刚创建的管理员邮箱与密码登录。界面语言可切换；实测可选「中文 - Chinese traditional」。页面下方「Users click here…」是普通邮箱用户入口，用来改自己的密码或休假回复，与管理员入口分开。

![PostfixAdmin 登录：用超级管理员邮箱进入后台](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-3.webp)

### 4. 主页与常用入口

登录后进入主页。顶部有「管理员」「域名」「虚拟」「发送」等菜单；中间按钮可新建别名、新建邮箱、发送邮件、修改密码和查看日志。

![PostfixAdmin 主页：从菜单或快捷按钮进入域名、邮箱与别名管理](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-4.webp)

### 5. 先添加邮件域

没有域时，别名和邮箱的域名下拉框是空的，应先建域。打开「域名」，列表最初为空，点「+ 新增」写入要托管的域名（例如 `example.com`）并保存。之后列表会显示别名数、邮箱数、是否生效等。

![PostfixAdmin 域名列表：首次为空，点「+ 新增」写入邮件域](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-5.webp)

### 6. 创建别名（转发）

域建好后，在主页点「新建别名」，或从「虚拟」进入。别名是源地址，可填完整邮箱；也可用 `*` 做 catch-all，或 `@domain.tld` 做域转发。「转到」每行一个目标地址。勾选「生效」后点「新建别名」。

![PostfixAdmin 新建别名：设置源地址与转发目标](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-6.webp)

### 7. 创建邮箱账号

点「新建邮箱」，选择域名，填写用户名、密码、姓名，按需设置配额（MB）和找回邮箱，勾选「生效」后点「新建邮箱」。这里写入的是账号记录；真正收信还需要 Postfix / Dovecot 等读取同一套库。

![PostfixAdmin 新建邮箱：在已有域下开账号并设置配额](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-7.webp)

### 8. 发送测试邮件（可选）

「发送邮件」可从面板试投，用来检查 SMTP。发件人默认是当前管理员。本文 Compose 里 `POSTFIXADMIN_SMTP_SERVER=postfix` 只是占位主机名；未部署同名服务时，发送会报 DNS 解析失败。接上真实 SMTP 后，把该变量改成可达主机名，再执行 `docker compose up -d`。

![PostfixAdmin 发送邮件：试投前需把 SMTP 指到真实邮件主机](https://img.xuanyuan.cloud/docker/blog/postfix/postfix-8.webp)

生产环境建议限制 `/setup.php` 的访问，或按官方文档关闭 setup。

## 备选：docker run

没有 Compose 时，可先建专用网络，再分别启动 MySQL 与 PostfixAdmin。目录、端口与镜像标签与上文相同。若 Compose 已在跑，先执行 `docker compose down`，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/postfixadmin/mysql
sudo chown -R "$USER":"$USER" /www/wwwroot/postfixadmin

docker network create postfixadmin-net

docker run -d 
  --name postfixadmin-db 
  --network postfixadmin-net 
  --restart unless-stopped 
  -e MYSQL_DATABASE=postfixadmin 
  -e MYSQL_USER=postfixadmin 
  -e MYSQL_PASSWORD=ChangeMe_Db_Pass 
  -e MYSQL_ROOT_PASSWORD=ChangeMe_Root_Pass 
  -e TZ=Asia/Shanghai 
  -v /www/wwwroot/postfixadmin/mysql:/var/lib/mysql 
  docker.xuanyuan.run/library/mysql:8.4.11
```

等数据库可接受连接后，再启动管理端。`-e` 里用单引号包住哈希，保留其中的 `$`：

```bash
docker run -d 
  --name postfixadmin 
  --network postfixadmin-net 
  --restart unless-stopped 
  -e POSTFIXADMIN_DB_TYPE=mysqli 
  -e POSTFIXADMIN_DB_HOST=postfixadmin-db 
  -e POSTFIXADMIN_DB_USER=postfixadmin 
  -e POSTFIXADMIN_DB_NAME=postfixadmin 
  -e POSTFIXADMIN_DB_PASSWORD=ChangeMe_Db_Pass 
  -e POSTFIXADMIN_SETUP_PASSWORD='$2y$10$8./sbCrwpLGeWv/6auLtC.ROq/pRpm573QNdISESNqZ9p0uoL3eq6' 
  -e POSTFIXADMIN_SMTP_SERVER=postfix 
  -e POSTFIXADMIN_SMTP_PORT=25 
  -e POSTFIXADMIN_ENCRYPT=md5crypt 
  -p 18080:80 
  docker.xuanyuan.run/library/postfixadmin:4.0.7
```

查看状态：

```bash
docker ps --filter name=postfixadmin
docker logs --tail 80 postfixadmin
```

## 常见问题

**Q1：为什么访问地址是 18080？**

容器内监听 **80**。本文映射宿主机 **18080**，减少和本机其他 Web 服务抢 **80** / **8080**。浏览器打开 `http://服务器IP:18080`。

**Q2：浏览器提示连接被拒绝？**

入口脚本会先跑完 `public/upgrade.php` 才启动 Apache。升级未完成时，映射端口已在，但容器内还没人听 **80**。

```bash
cd /www/wwwroot/postfixadmin
docker compose ps
docker compose logs -f postfixadmin
```

日志停在 `Running database / environment upgrade.php` 时继续等，直到出现 `resuming normal operations`。若状态反复 Restarting，查看最近错误；容器稳定后也可手动执行：

```bash
docker exec -u www-data postfixadmin php public/upgrade.php
```

**Q3：18080 已被占用怎么办？**

只改宿主机侧，例如 `"28080:80"`，浏览器改为 `http://服务器IP:28080`，再执行：

```bash
cd /www/wwwroot/postfixadmin
docker compose up -d
```

**Q4：setup 口令一直不对？**

确认明文与哈希配对。演示明文是 `mysecretpassword`，不要和管理员登录密码搞混。Compose 里 `$` 必须写成 `$$`。修改后重建：

```bash
cd /www/wwwroot/postfixadmin
docker compose up -d --force-recreate postfixadmin
```

**Q5：创建超级管理员失败？**

管理员名必须是邮箱格式；填 `Admin` 会被拒绝。登录密码实测至少含 **2 个数字**。「Setup password」填安装口令，「Password」填管理员密码。

**Q6：页面报数据库连接失败？**

先看 `postfixadmin-db` 是否 healthy，再核对主机名 `db`、库名、用户与密码是否与 MySQL 环境变量一致。`mysql/` 里已有旧数据时，改密码不会自动更新库内账号。

**Q7：apache、fpm、fpm-alpine 怎么选？**

本文用 **`4.0.7`**（apache），浏览器可直接访问。已有独立 Nginx / Apache 时再考虑 `4.0.7-fpm` 或 `4.0.7-fpm-alpine`。不要把 FPM 端口直接当网站入口发布。

**Q8：面板「发送邮件」失败？这套 Compose 能收发信吗？**

不能单靠这一组容器完成完整邮局。管理界面和账号库在这里；Postfix、Dovecot、DNS、证书与反垃圾需另外部署。

未部署 Postfix 时，发送会报 `getaddrinfo for postfix failed`，因为 `POSTFIXADMIN_SMTP_SERVER` 仍是占位名 `postfix`。改成真实 SMTP 主机后再 `docker compose up -d`。

**Q9：如何改用已有 MySQL / MariaDB？**

把 `POSTFIXADMIN_DB_HOST` 改成可达主机，填好库名、用户与密码，并可去掉 Compose 里的 `db` 服务。确认账号有建表权限。PostgreSQL 把 `POSTFIXADMIN_DB_TYPE` 设为 `pgsql`。

**Q10：如何使用自定义 config.local.php？**

把文件挂到容器内 `/var/www/html/config.local.php`。文件存在时，入口脚本不再用环境变量覆盖同名配置。新装可先按上文环境变量完成 setup。

**Q11：如何升级？**

先备份 `mysql/` 与 `compose.yaml`。把标签改成目标版本后执行：

```bash
cd /www/wwwroot/postfixadmin
docker compose pull
docker compose up -d
```

升级前看 [标签列表](https://xuanyuan.cloud/r/library/postfixadmin/tags?xy_from=postfixadmin-docker-deploy) 与对应 Release。异常时改回 `4.0.7` 与 `8.4.11`，再 `docker compose up -d`。

**Q12：如何停止？**

保留数据时不要删除 `mysql/`：

```bash
cd /www/wwwroot/postfixadmin
docker compose down
```

不再需要时再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/postfixadmin
```

**Q13：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=postfixadmin-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=postfixadmin-docker-deploy) 处理。其他见 [常见问题](https://xuanyuan.cloud/faq?xy_from=postfixadmin-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/library/postfixadmin:4.0.7
docker pull docker.xuanyuan.run/library/mysql:8.4.11

cd /www/wwwroot/postfixadmin
docker compose up -d
docker compose ps
docker compose logs -f postfixadmin
curl -I http://127.0.0.1:18080/setup.php
docker compose down
```

浏览器入口：`http://服务器IP:18080/setup.php`。演示 setup 明文口令：`mysecretpassword`。登录账号在 setup 页自行创建。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [library/postfixadmin 镜像页](https://xuanyuan.cloud/r/library/postfixadmin?xy_from=postfixadmin-docker-deploy) | [https://xuanyuan.cloud/r/library/postfixadmin](https://xuanyuan.cloud/r/library/postfixadmin?xy_from=postfixadmin-docker-deploy) |
| [library/postfixadmin 标签列表](https://xuanyuan.cloud/r/library/postfixadmin/tags?xy_from=postfixadmin-docker-deploy) | [https://xuanyuan.cloud/r/library/postfixadmin/tags](https://xuanyuan.cloud/r/library/postfixadmin/tags?xy_from=postfixadmin-docker-deploy) |
| [library/mysql 镜像页](https://xuanyuan.cloud/r/library/mysql?xy_from=postfixadmin-docker-deploy) | [https://xuanyuan.cloud/r/library/mysql](https://xuanyuan.cloud/r/library/mysql?xy_from=postfixadmin-docker-deploy) |
| [Docker Hub · postfixadmin](https://hub.docker.com/_/postfixadmin) | [https://hub.docker.com/_/postfixadmin](https://hub.docker.com/_/postfixadmin) |
| [GitHub · postfixadmin/docker](https://github.com/postfixadmin/docker) | [https://github.com/postfixadmin/docker](https://github.com/postfixadmin/docker) |
| [GitHub · postfixadmin/postfixadmin](https://github.com/postfixadmin/postfixadmin) | [https://github.com/postfixadmin/postfixadmin](https://github.com/postfixadmin/postfixadmin) |
| [Release v4.0.7](https://github.com/postfixadmin/postfixadmin/releases/tag/v4.0.7) | [https://github.com/postfixadmin/postfixadmin/releases/tag/v4.0.7](https://github.com/postfixadmin/postfixadmin/releases/tag/v4.0.7) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=postfixadmin-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=postfixadmin-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/postfixadmin-docker-deploy?xy_from=postfixadmin-docker-deploy)

*本文基于 [library/postfixadmin:4.0.7](https://xuanyuan.cloud/r/library/postfixadmin?xy_from=postfixadmin-docker-deploy) 与 [library/mysql:8.4.11](https://xuanyuan.cloud/r/library/mysql?xy_from=postfixadmin-docker-deploy)，实测引擎 **Apache/2.4.71**、**PHP/8.4.28**，以 **4.0.7**（apache 变体）版本实测，测试平台 **Ubuntu 24.04** Linux。*


