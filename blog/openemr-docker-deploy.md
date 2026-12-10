# Docker 部署 OpenEMR：轻松搭建开源电子病历与诊所管理平台

![Docker 部署 OpenEMR：轻松搭建开源电子病历与诊所管理平台](https://img.xuanyuan.cloud/docker/blog/openemr/openemr.webp)

*分类: Docker部署教程 | 标签: OpenEMR,openemr/openemr,Docker,轩辕镜像,电子病历,EMR,诊所管理,私有化部署,部署教程 | 发布时间: 2026-12-07 14:07:31*

> OpenEMR 是开源电子病历与医疗实践管理软件，用来在浏览器里管理患者档案、就诊记录、预约排班与计费。本文将通过 Docker Compose 部署 openemr/openemr 与 MariaDB，完成自动安装并登录管理台，适合诊所演示、教学实验与自托管评估。

## OpenEMR 是什么

OpenEMR 是社区维护的开源电子病历（EHR）与医疗实践管理软件。诊所在浏览器里维护患者资料、就诊记录、预约排班、处方与计费，数据保存在自己的服务器或私有环境中。

与把病历完全交给商业云 EMR 不同，OpenEMR 的应用和数据库都跑在你可控的环境里，备份、迁移和权限策略可以按自己的规范来做。

## OpenEMR 能做什么

- **电子病历**：维护患者档案、就诊记录、问题列表、用药与免疫接种。
- **预约排班**：按医生与时段安排预约，支持重复预约与到诊相关流程。
- **处方与计费**：开具处方，并处理与编码、理赔相关的计费流程。
- **实验室与决策支持**：对接检验流程，并可用临床决策规则做提醒。
- **多语言与权限**：界面支持多种语言；按角色控制菜单与数据访问范围。

## 为什么要使用 OpenEMR

商业云 EMR 用起来省事，但数据放哪、能不能完整导出、长期费用多少，往往不由诊所自己决定。若只靠表格或 Word 记患者信息，又很难把排班、就诊和计费串成一套流程。

OpenEMR 适合已经在跑 Docker、想先在内网或演示环境里评估开源电子病历的人。病历与配置留在本机命名卷里，确认流程合适后再按需要加固 HTTPS、备份和账号权限。

## 使用 Docker 部署 OpenEMR

官方镜像里已经带好 Web 服务与自动安装逻辑，再配一个 MariaDB 容器即可，宿主机不必单独安装 PHP 与 Apache。部署前准备好 Docker，并规划对外端口与管理员口令。

接下来用 Docker Compose 写好应用、数据库与命名卷，启动服务，等自动安装结束后在浏览器登录管理台。

## 环境要求

本文使用 **`openemr/openemr:8.5.0`** 版本实测，数据库使用 **`library/mariadb:12.3.4`**。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。实测日志为 **Apache/2.4.71**、**OpenSSL/3.5.10**。

镜像提供 **linux/amd64**、**linux/arm64**。容器内监听 **80**（HTTP）与 **443**（HTTPS，默认自签证书）。本文宿主机映射为 **`18080:80`**、**`18443:443`**。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文按 Ubuntu 目录书写）；macOS 用 `~/docker/openemr` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** |
| 内存 | 建议预留 **2 GB** 及以上可用内存 |
| 磁盘 | 应用镜像体积较大，另加命名卷数据增长空间 |
| 端口 | 宿主机 **18080** → 容器 **80**；宿主机 **18443** → 容器 **443** |
| 工作目录 | `/www/wwwroot/openemr`（只放 `compose.yaml`） |
| 账号 | 由 `OE_USER` / `OE_PASS` 创建首个管理员；下文演示为 `admin` / `ChangeMe_Admin_Pass` |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=openemr-docker-deploy)。

## 标签怎么选

新安装使用 **`8.5.0`**（当前生产稳定版）。需要固定某次构建时，可改用带日期的不可变标签（如 `8.5.0-2026-12-06`）。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`8.5.0`** | 当前生产稳定版 | **是** |
| `8.5.0-YYYY-MM-DD` | 同版本某日构建的不可变标签 | 可选 |
| `latest` | 浮动到当前生产稳定版 | 否 |
| `8.4.1` / `8.3.0` / `8.2.0` 等 | 旧生产线 | 否 |
| `8.6.0` / `dev` / `next` | 开发 / 下一版本线 | 否 |
| `flex*` | 开发专用灵活镜像 | 否 |

| 数据库标签 | 说明 | 是否写入本文命令 |
|------------|------|------------------|
| **`12.3.4`** | 上游生产 Compose 示例使用的 MariaDB 版本 | **是** |
| `12.3` / `12` / `lts` / `latest` | 浮动标签 | 否 |

完整标签见[标签列表](https://xuanyuan.cloud/r/openemr/openemr/tags?xy_from=openemr-docker-deploy)。上游说明见 [Docker Hub · openemr/openemr](https://hub.docker.com/r/openemr/openemr) 与 [DOCKER_README.md](https://github.com/openemr/openemr/blob/master/DOCKER_README.md)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=openemr-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/openemr/openemr:8.5.0
docker pull docker.xuanyuan.run/library/mariadb:12.3.4
```

Ubuntu 24.04 上拉取完成：

```text
8.5.0: Pulling from openemr/openemr
af03afb84416: Pull complete
4f4fb700ef54: Pull complete
d8724afbf7b3: Pull complete
43388e5999b9: Pull complete
878a9b595651: Pull complete
69e80675d2ba: Pull complete
5ee27cab4d1a: Pull complete
81338263fccb: Pull complete
2d9f0f63ad9c: Pull complete
715c330fe8cb: Pull complete
b66e38689e85: Pull complete
e8fb6e07b0bd: Pull complete
881fc932939e: Pull complete
b7e7aab3c738: Pull complete
115bee2f5e02: Pull complete
7ccf20585d86: Pull complete
21fafedfe84a: Pull complete
292a0221488b: Pull complete
edefad718abb: Pull complete
0c6aa1e45ebd: Pull complete
35bc8280c4b4: Pull complete
c94e63011509: Pull complete
bf12d3e4dcc7: Pull complete
ec14235e4992: Download complete
44136fa355b3: Download complete
Digest: sha256:e64e81ef17082264fa89dfb76a14a809935b78a7f2a7b610e2a5f8d50b3264b2
Status: Downloaded newer image for docker.xuanyuan.run/openemr/openemr:8.5.0
docker.xuanyuan.run/openemr/openemr:8.5.0
```

```text
12.3.4: Pulling from library/mariadb
cbd1029b222f: Pull complete
c080fb2678bd: Pull complete
51e171ad7d8f: Pull complete
f03c85941e1c: Pull complete
93be7206dd90: Pull complete
35da259c4d79: Pull complete
245c91b0e5fd: Pull complete
fe9814022a71: Pull complete
e849f720162c: Download complete
67da08b5dbcf: Download complete
Digest: sha256:627879448e584e4483ca080e2278c504e222324a745185b4e313a4e9a5ae3bba
Status: Downloaded newer image for docker.xuanyuan.run/library/mariadb:12.3.4
docker.xuanyuan.run/library/mariadb:12.3.4
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=openemr-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/openemr`**。macOS 用 **`~/docker/openemr`**。

`sites`、数据库与日志使用 **Docker 命名卷**（与上游生产示例一致）。首次创建 `sitevolume` 时，Docker 会把镜像内自带的 `sites` 内容拷进卷。不要改成空的宿主机目录绑挂，否则启动脚本会误判成升级并循环退出，见「常见问题」。

| 命名卷 | 容器内路径 | 用途 |
|--------|------------|------|
| `databasevolume` | `/var/lib/mysql` | MariaDB 数据文件 |
| `sitevolume` | `/var/www/localhost/htdocs/openemr/sites` | 站点配置与文档（升级所必需） |
| `logvolume01` | `/var/log` | 容器日志 |

自动安装至少需要 `MYSQL_HOST` 与 `MYSQL_ROOT_PASS`（对应 MariaDB 侧的 `MYSQL_ROOT_PASSWORD`）。`MYSQL_USER`、`MYSQL_PASS`、`OE_USER`、`OE_PASS` 可省略；省略时默认分别为 `openemr`、`openemr`、`admin`、`pass`。下文显式写出，并把管理员口令改成演示强口令。

上线前改掉所有 `ChangeMe_*`。病历数据敏感，不要把管理口直接暴露到公网。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/openemr
sudo chown -R "$USER":"$USER" /www/wwwroot/openemr
cd /www/wwwroot/openemr
```

macOS：

```bash
mkdir -p ~/docker/openemr
cd ~/docker/openemr
```

### 2. 写入 compose.yaml

`18080:80`、`18443:443` 表示宿主机端口对应容器内 HTTP / HTTPS。数据库服务名是 **`mysql`**，应用在 Compose 网络内用该主机名连接，不必把 **3306** 映射到宿主机。

```bash
cd /www/wwwroot/openemr
cat > compose.yaml <<'EOF'
services:
  mysql:
    image: docker.xuanyuan.run/library/mariadb:12.3.4
    container_name: openemr-mysql
    restart: unless-stopped
    command: ['mariadbd', '--character-set-server=utf8mb4']
    volumes:
      - databasevolume:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: ChangeMe_Root_Pass
      MARIADB_AUTO_UPGRADE: '1'
    healthcheck:
      test: ['CMD', '/usr/local/bin/healthcheck.sh', '--su-mysql', '--connect', '--innodb_initialized']
      start_period: 1m
      start_interval: 10s
      interval: 1m
      timeout: 5s
      retries: 3

  openemr:
    image: docker.xuanyuan.run/openemr/openemr:8.5.0
    container_name: openemr
    restart: unless-stopped
    ports:
      - "18080:80"
      - "18443:443"
    volumes:
      - logvolume01:/var/log
      - sitevolume:/var/www/localhost/htdocs/openemr/sites
    environment:
      MYSQL_HOST: mysql
      MYSQL_ROOT_PASS: ChangeMe_Root_Pass
      MYSQL_USER: openemr
      MYSQL_PASS: ChangeMe_Db_Pass
      OE_USER: admin
      OE_PASS: ChangeMe_Admin_Pass
    depends_on:
      mysql:
        condition: service_healthy
    healthcheck:
      test: ['CMD', '/usr/bin/curl', '--fail', '--insecure', '--location', '--show-error', '--silent', 'https://localhost/meta/health/readyz']
      start_period: 3m
      start_interval: 10s
      interval: 1m
      timeout: 5s
      retries: 3

volumes:
  logvolume01: {}
  sitevolume: {}
  databasevolume: {}
EOF
```

把三处 `ChangeMe_*` 换成自己的强密码，并保证两处 root 口令一致。

| 配置 | 说明 |
|------|------|
| `image` | 应用 `8.5.0`，数据库 `12.3.4` |
| `MYSQL_HOST` / `MYSQL_ROOT_PASS` | 自动安装必填 |
| `OE_USER` / `OE_PASS` | 首个 OpenEMR 管理员 |
| `sitevolume` / `databasevolume` | 站点与数据库持久化 |
| `18080:80` / `18443:443` | Web 入口 |
| `restart: unless-stopped` | 异常退出或重启宿主机后自动拉起 |

### 3. 启动

```bash
cd /www/wwwroot/openemr
docker compose up -d
docker compose ps
docker compose logs -f openemr
```

Ubuntu 24.04 实测：MariaDB 先变为 healthy，再启动 OpenEMR；首次自动配置大约 **140** 秒。等到日志出现 `OpenEMR configured successfully`、`Setup Complete!`、`Starting Apache!`，健康检查请求 `/meta/health/readyz` 返回 **200** 后，再用 `Ctrl+C` 离开跟随日志。

```text
[+] up 6/6
 ✔ Volume openemr_sitevolume     Created
 ✔ Volume openemr_logvolume01    Created
 ✔ Network openemr_default       Created
 ✔ Volume openemr_databasevolume Created
 ✔ Container openemr-mysql       Healthy
 ✔ Container openemr             Started
```

```text
Running quick setup!
Running OpenEMR auto configuration...

OpenEMR configured successfully
[TIMING] Auto-configuration took 140.0s
Setup Complete!
Version marker created: 16
Starting Apache!
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.29.0.3. Set the 'ServerName' directive globally to suppress this message
[Mon Dec 07 05:54:16.851647 2026] [mpm_prefork:notice] [pid 1:tid 1] AH00163: Apache/2.4.71 (Unix) OpenSSL/3.5.10 configured -- resuming normal operations
::1 - - [07/Dec/2026:05:54:24 +0000] "GET /meta/health/readyz HTTP/1.1" 200 127 "-" "curl/8.23.0"
```

`AH00558` 与自签证书相关的 `ssl:warn` 可忽略。自动配置未结束前，不要反复 `compose down` 再重建。

## 访问与初始化

在浏览器打开：

```text
https://服务器IP:18443
```

本机可用 `https://127.0.0.1:18443`。自签证书会触发浏览器警告，按提示继续即可。也可用 `http://服务器IP:18080`。实测会重定向到 `/interface/login/login.php?site=default`。

### 1. 登录管理台

打开登录页。语言选 **Chinese (Simplified)**，再用 Compose 里的账号登录：

| 项目 | 值 |
|------|----|
| 用户名 | `admin` |
| 密码 | `ChangeMe_Admin_Pass`（以 Compose 中实际填写为准） |

![OpenEMR 登录页：语言选简体中文后填写管理员账号](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-1.webp)

填写用户名与密码，点「Login」。按钮出现转圈时表示正在提交。

![OpenEMR 登录：输入 admin 与口令后点 Login](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-2.webp)

### 2. 产品注册提示与日历

首次登录后，中间可能弹出 **OpenEMR Product Registration**。可填邮箱后点「提交」，或点「Ask again later」稍后再说。匿名用量数据勾选按需决定。

![OpenEMR 产品注册提示：提交邮箱或选 Ask again later](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-3.webp)

关闭提示后进入「日历」。左侧可选服务人员，右侧用「天 / 周 / 月」切换视图；右下角可见版本 **8.5.0**。左下角诊所名默认是占位文案，下一步再改。

![OpenEMR 日历：登录后查看排班主界面](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-4.webp)

### 3. 查找与新增患者

顶部点「客户」，打开「客户查找」。新安装时列表为空；点 **+ Add New Patient** 进入建档页。

![OpenEMR 客户查找：列表为空时可点 Add New Patient 建档](https://img.xuanyuan.cloud/docker/blog/openemr/5openemr-4.webp)

在「搜寻或新增客户」页填写「名字」「出生日期」等资料，再点「创造新的客户」保存。

![OpenEMR 新增患者：填写个人资料后点创造新的客户](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-5.webp)

### 4. 修改诊所名称

顶部打开「管理员」菜单，进入「设备」页（设施列表）。默认有一条 **Your Clinic Name**，点进去改成真实诊所名称与电话，再保存。

![OpenEMR 设备列表：修改默认诊所名称与电话](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-6.webp)

### 5. 调整外观

点右上角用户入口，打开「用户设置」，左侧选「外观」。可改主题、列表条数等，改完点「保存」。

![OpenEMR 用户设置外观：调整主题后保存](https://img.xuanyuan.cloud/docker/blog/openemr/openemr-7.webp)

建议同时修改管理员口令、按角色创建账号，并规划 `sitevolume` 与 `databasevolume` 的备份。

### 6. 可选：启用 Let's Encrypt

需要公网可信证书时，把宿主机 **80** / **443** 映到容器同名端口，并设置 `DOMAIN`（可选 `EMAIL`）。域名须已解析到该主机，且 80 / 443 可从公网访问。内网演示继续用 `18080` / `18443` 与自签证书即可。

## 备选：docker run

没有 Compose 时，可用同一套镜像、命名卷与端口。先建网络与卷，再依次启动数据库与应用。若 Compose 已在跑，先执行 `docker compose down`，避免容器名和端口冲突。

```bash
docker network create openemr-net
docker volume create openemr-databasevolume
docker volume create openemr-sitevolume
docker volume create openemr-logvolume01

docker run -d 
  --name openemr-mysql 
  --network openemr-net 
  --restart unless-stopped 
  -v openemr-databasevolume:/var/lib/mysql 
  -e MYSQL_ROOT_PASSWORD=ChangeMe_Root_Pass 
  -e MARIADB_AUTO_UPGRADE=1 
  docker.xuanyuan.run/library/mariadb:12.3.4 
  mariadbd --character-set-server=utf8mb4
```

等数据库就绪后再启动 OpenEMR：

```bash
docker run -d 
  --name openemr 
  --network openemr-net 
  --restart unless-stopped 
  -p 18080:80 
  -p 18443:443 
  -v openemr-logvolume01:/var/log 
  -v openemr-sitevolume:/var/www/localhost/htdocs/openemr/sites 
  -e MYSQL_HOST=openemr-mysql 
  -e MYSQL_ROOT_PASS=ChangeMe_Root_Pass 
  -e MYSQL_USER=openemr 
  -e MYSQL_PASS=ChangeMe_Db_Pass 
  -e OE_USER=admin 
  -e OE_PASS=ChangeMe_Admin_Pass 
  docker.xuanyuan.run/openemr/openemr:8.5.0
```

查看状态：

```bash
docker ps --filter name=openemr
docker logs --tail 80 openemr
```

## 常见问题

**Q1：为什么访问地址是 18080 / 18443？**

容器内默认监听 **80** 与 **443**。本文改映到 **18080**、**18443**，降低与本机 Web 服务抢端口的概率。若要改端口，只改 Compose 左侧宿主机端口，再用新端口访问。

**Q2：页面打不开或一直无法登录？**

先看 `docker compose ps` 两个服务是否都在运行，再看 `docker compose logs --tail 100 openemr`。首次自动安装未完成时，健康检查可能仍是 starting，等出现 `Setup Complete!` 与 `Starting Apache!` 再访问。同时确认防火墙与安全组放行宿主机端口；HTTPS 需接受自签证书提示。

**Q3：日志出现 `Upgrade detected: 0 -> …` 和 `Cannot upgrade - OpenEMR is not configured yet`，容器不断重启？**

这是把**空的宿主机目录**绑挂到 `sites` 导致的。启动脚本读不到 `sites/default/docker-version`，会把全新安装误判成升级。本文使用命名卷 `sitevolume`，首次创建会带上镜像内种子。

演示环境可连同旧卷清掉重来（会删除当前数据）：

```bash
cd /www/wwwroot/openemr
docker compose down -v
docker compose up -d
docker compose logs -f openemr
```

已有正式数据时，先备份，不要直接 `down -v`。

**Q4：可以只用 OpenEMR、不跑 MariaDB 吗？**

不可以。官方镜像需要配套 MySQL / MariaDB，并提供可用的 `MYSQL_HOST` 与 root 口令。

**Q5：为什么不要用 `latest` 或 `8.6.0`？**

`latest` 会随生产发版改指向；`8.6.0` / `dev` / `next` 属于开发线。主路径使用具体生产版本 **`8.5.0`**。

**Q6：如何升级？**

先备份 `databasevolume` 与 `sitevolume`。把 Compose 与 `docker pull` 中的应用标签改成目标生产版本，再执行：

```bash
cd /www/wwwroot/openemr
docker compose pull
docker compose up -d
```

官方支持从较旧生产标签升到新的生产标签，前提是 `sites` 使用独立卷，不要把整个 `/var/www/localhost/htdocs/openemr` 整目录挂死。部分补丁号升级路径可能不受支持，升级前阅读对应说明。`flex*` 不支持该自动升级路径。

**Q7：如何停止？**

保留数据时只停容器，不要加 `-v`：

```bash
cd /www/wwwroot/openemr
docker compose down
```

不再需要时再删容器、命名卷与工作目录：

```bash
cd /www/wwwroot/openemr
docker compose down -v
sudo rm -rf /www/wwwroot/openemr
```

**Q8：这能直接用于真实诊疗合规环境吗？**

本文只覆盖 Docker 部署与登录验证。真实诊疗还涉及可信证书、备份恢复、权限审计、主机加固和当地医疗数据合规，需要另行评估。

## 命令速查

```bash
docker pull docker.xuanyuan.run/openemr/openemr:8.5.0
docker pull docker.xuanyuan.run/library/mariadb:12.3.4

cd /www/wwwroot/openemr
docker compose up -d
docker compose ps
docker compose logs --tail 80 openemr
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器入口是 `https://服务器IP:18443` 或 `http://服务器IP:18080`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [openemr/openemr 镜像页](https://xuanyuan.cloud/r/openemr/openemr?xy_from=openemr-docker-deploy) | [https://xuanyuan.cloud/r/openemr/openemr](https://xuanyuan.cloud/r/openemr/openemr?xy_from=openemr-docker-deploy) |
| [openemr/openemr 中文镜像页](https://xuanyuan.cloud/zh/r/openemr/openemr?xy_from=openemr-docker-deploy) | [https://xuanyuan.cloud/zh/r/openemr/openemr](https://xuanyuan.cloud/zh/r/openemr/openemr?xy_from=openemr-docker-deploy) |
| [openemr/openemr 标签列表](https://xuanyuan.cloud/r/openemr/openemr/tags?xy_from=openemr-docker-deploy) | [https://xuanyuan.cloud/r/openemr/openemr/tags](https://xuanyuan.cloud/r/openemr/openemr/tags?xy_from=openemr-docker-deploy) |
| [library/mariadb 镜像页](https://xuanyuan.cloud/r/library/mariadb?xy_from=openemr-docker-deploy) | [https://xuanyuan.cloud/r/library/mariadb](https://xuanyuan.cloud/r/library/mariadb?xy_from=openemr-docker-deploy) |
| [Docker Hub · openemr/openemr](https://hub.docker.com/r/openemr/openemr) | [https://hub.docker.com/r/openemr/openemr](https://hub.docker.com/r/openemr/openemr) |
| [GitHub · openemr/openemr](https://github.com/openemr/openemr) | [https://github.com/openemr/openemr](https://github.com/openemr/openemr) |
| [DOCKER_README.md](https://github.com/openemr/openemr/blob/master/DOCKER_README.md) | [https://github.com/openemr/openemr/blob/master/DOCKER_README.md](https://github.com/openemr/openemr/blob/master/DOCKER_README.md) |
| [上游生产 Compose 示例](https://github.com/openemr/openemr/blob/master/docker/production/docker-compose.yml) | [https://github.com/openemr/openemr/blob/master/docker/production/docker-compose.yml](https://github.com/openemr/openemr/blob/master/docker/production/docker-compose.yml) |
| [OpenEMR 官网](https://www.open-emr.org/) | [https://www.open-emr.org/](https://www.open-emr.org/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=openemr-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=openemr-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/openemr-docker-deploy?xy_from=openemr-docker-deploy)

*本文基于 [openemr/openemr:8.5.0](https://xuanyuan.cloud/r/openemr/openemr?xy_from=openemr-docker-deploy)，配套 [library/mariadb:12.3.4](https://xuanyuan.cloud/r/library/mariadb?xy_from=openemr-docker-deploy)，以 **8.5.0** 版本实测，**Apache/2.4.71**、**OpenSSL/3.5.10**，测试平台 **Ubuntu 24.04** Linux。*


