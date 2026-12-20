# Docker 部署 netboot.xyz：轻松搭建网络启动与装机菜单

![Docker 部署 netboot.xyz：轻松搭建网络启动与装机菜单](https://img.xuanyuan.cloud/docker/blog/netboot.xyz/netboot-xyz.webp)

*分类: Docker部署教程 | 标签: netboot.xyz,netbootxyz/netbootxyz,Docker,轩辕镜像,PXE,iPXE,网络启动,私有化部署,部署教程 | 发布时间: 2026-12-20 11:43:55*

> netboot.xyz 是一款面向系统装机与故障救援的开源网络启动菜单，基于 iPXE 把操作系统安装介质、Live 环境与运维工具集中到一个可从 Legacy BIOS 或 UEFI 进入的菜单里，不必每次刻录光盘或制作 U 盘。本文将介绍如何通过 Docker Compose 快速部署 netbootxyz/netbootxyz，搭建可在浏览器编辑菜单并通过 TFTP 向局域网客户端提供启动文件的本地服务，帮助运维人员更高效地管理内网装机与救援入口，适合实验室、家庭机房与内网批量装机等场景。

## netboot.xyz 是什么

netboot.xyz 是一套开源的网络启动菜单系统，基于 iPXE 构建。客户端在 Legacy BIOS 或 UEFI 阶段通过 PXE 或链式加载进入统一菜单，从中选择操作系统安装介质、Live 环境与运维工具，不必每次刻录光盘或制作 U 盘。

与只提供单一安装镜像的传统 PXE 目录不同，netboot.xyz 把常见发行版与工具收进一份可更新的菜单。官方也提供现成的启动镜像，写入 U 盘后直接连接官方服务即可使用；本文部署的 Docker 镜像则在本地运行菜单服务与 TFTP，方便修改菜单、缓存资源，并让装机流量走内网。

## netboot.xyz 能做什么

- **集中启动菜单**：在固件启动阶段选择常见 Linux 发行版、BSD、Live 环境与内存测试等工具。
- **在线编辑菜单**：通过容器自带的 Web 界面修改 `.ipxe` 菜单文件，修改结果保存在数据卷里。
- **提供 TFTP 启动文件**：向 DHCP 指向的客户端下发 `netboot.xyz.efi`、`netboot.xyz.kpxe` 等引导文件。
- **缓存启动资源**：把 Live 镜像等大文件下载到本机，减少每次启动从外网重复下载的时间。
- **适配多种固件**：提供 Legacy BIOS、x86_64 UEFI、ARM64 UEFI 与树莓派 4 等启动文件。

## 为什么要使用 netboot.xyz

实验室和机房里经常要重装系统或进入救援环境。为每台机器单独准备介质成本高，U 盘里的版本也容易过时；路由器或现有 DHCP 往往已经能下发 PXE 选项，却缺少一套好维护的菜单与启动文件服务。

把 netboot.xyz 放进 Docker 后，菜单、TFTP 与可选的本地资源目录都保存在本机数据卷里。它适合局域网里已有 DHCP、希望集中维护装机入口与工具菜单的运维人员，也适合需要修改菜单或做本地资源缓存的场景；如果只想临时试用，也可以先用官方启动镜像连接官方服务。

## 使用 Docker 部署 netboot.xyz

netboot.xyz 提供了 Docker 镜像，Web 配置界面、Nginx 资源服务与 TFTP 都放在同一个容器里，不必在宿主机分别安装这些组件。部署前需要准备好 Docker 运行环境，并确认局域网里已有可用的 DHCP 服务，稍后把 next-server 与启动文件名指向这台机器。

接下来用 Docker Compose 配置镜像、端口与数据卷，完成服务启动与访问验证，再在 Web 界面核对菜单版本，并按客户端固件类型设置 DHCP。

## 环境要求

本文使用 **`netbootxyz/netbootxyz:0.7.6-nbxyz29`** 版本实测，测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。该标签构建于 2026-12-10，下文命令固定写 `0.7.6-nbxyz29`，不要写 `latest`。镜像提供 **linux/amd64**、**linux/arm64**。未设置 `MENU_VERSION` 时，本次初始化下载的菜单版本为 **3.0.3**。

容器内 Web 配置界面默认监听 **3000**，Nginx 资源服务默认监听 **80**，TFTP 使用 **69/udp**。本文把宿主机 **13300** 映到 **3000**、**8080** 映到 **80**，并映射 **69/udp**，避免占用宿主机 **3000**。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（主路径工作目录 `/www/wwwroot/netbootxyz`）；macOS 用 `~/docker/netbootxyz` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64** |
| 磁盘 | 镜像压缩层约 60 MB；缓存 Live 镜像时另为 `assets/` 预留空间 |
| 端口 | **13300→3000**（Web 配置）；**69/udp**（TFTP）；**8080→80**（本地资源） |
| 工作目录 | `/www/wwwroot/netbootxyz` |
| 数据 | `./config` → `/config`；`./assets` → `/assets` |
| DHCP | **需要**现有 DHCP；本镜像**不**内置 DHCP 服务 |
| 访问控制 | Web 配置界面没有登录验证，打开即用；不要把 **13300** 直接暴露到公网 |
| 客户端 | 有线网卡；官方建议至少约 **4 GB** 内存（Live 镜像可能需要更多） |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=netbootxyz-docker-deploy)。

## 标签怎么选

新安装使用 **`0.7.6-nbxyz29`**。不要把 `latest` 写进 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`0.7.6-nbxyz29`** | 当前具体版本标签（2026-12-10） | **是** |
| `0.7.6-nbxyz28` 及更早 | 同系列更早构建 | 否 |
| `latest` | 浮动到当前构建 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/netbootxyz/netbootxyz/tags?xy_from=netbootxyz-docker-deploy)。容器仓库见 [docker-netbootxyz](https://github.com/netbootxyz/docker-netbootxyz)。

说明：LinuxServer.io 曾维护 `linuxserver/netbootxyz`，现已弃用，官方建议改用本文的 `netbootxyz/netbootxyz`。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=netbootxyz-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29
```

Ubuntu 24.04 上拉取完成：

```text
0.7.6-nbxyz29: Pulling from netbootxyz/netbootxyz
bf6c67b783f7: Pull complete
36f8c8142343: Pull complete
916b0eb93fde: Pull complete
4e45275890cd: Pull complete
52f960a36030: Pull complete
44136fa355b3: Download complete
26975f26bfab: Download complete
Digest: sha256:ecfaeaf347ef75b5e7bc6103a51050e18f6f764c4bb53b15aeff4bf810d8b9d5
Status: Downloaded newer image for docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29
docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=netbootxyz-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/netbootxyz`**。macOS 用 **`~/docker/netbootxyz`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `config/` | `/config` | 菜单文件与 Web 应用配置 |
| `assets/` | `/assets` | 可选的本地启动资源（Live 镜像等） |

`13300:3000` 表示宿主机 **13300** 对应容器内 Web 配置 **3000**；`8080:80` 对应 Nginx 资源口 **80**。`WEB_APP_PORT` / `NGINX_PORT` 保持与容器内监听一致，不要改成宿主机端口号。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/netbootxyz/config /www/wwwroot/netbootxyz/assets
sudo chown -R 1000:1000 /www/wwwroot/netbootxyz
cd /www/wwwroot/netbootxyz
```

macOS：

```bash
mkdir -p ~/docker/netbootxyz/config ~/docker/netbootxyz/assets
cd ~/docker/netbootxyz
```

本机用户不是 `1000:1000` 时，先执行 `id`，把下面 Compose 里的 `PUID` / `PGID` 改成你的 uid / gid，并对目录执行对应的 `chown`。

### 2. 写入 compose.yaml

```bash
cd /www/wwwroot/netbootxyz
cat > compose.yaml <<'EOF'
services:
  netbootxyz:
    image: docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29
    container_name: netbootxyz
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - WEB_APP_PORT=3000
      - NGINX_PORT=80
      # - MENU_VERSION=2.0.84
      # - TFTPD_OPTS=--tftp-single-port
    ports:
      - "13300:3000"
      - "69:69/udp"
      - "8080:80"
    volumes:
      - ./config:/config
      - ./assets:/assets
EOF
```

| 配置 | 说明 |
|------|------|
| `image` | 固定 `0.7.6-nbxyz29` |
| `13300:3000` | Web 配置界面；勿占宿主机 **3000** |
| `69:69/udp` | TFTP |
| `8080:80` | 本地资源（可选使用） |
| `./config`、`./assets` | 持久化菜单与资源 |
| `PUID` / `PGID` | 卷权限，需与宿主机目录所有者一致 |
| `MENU_VERSION` | 可选。本次注释掉，初始化下载的是 **3.0.3**。`2.0.84` 只是上游示例里的旧菜单号，不要直接取消注释 |

### 3. 启动

```bash
cd /www/wwwroot/netbootxyz
docker compose up -d
docker compose ps
docker compose logs --tail 80 netbootxyz
```

Ubuntu 24.04 上启动后：

```text
[+] up 2/2
 ✔ Network netbootxyz_default Created
 ✔ Container netbootxyz       Started
```

```text
NAME         IMAGE                                                     COMMAND       SERVICE      CREATED          STATUS                            PORTS
netbootxyz   docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29   "/start.sh"   netbootxyz   12 seconds ago   Up 6 seconds (health: starting)   0.0.0.0:69->69/udp, [::]:69->69/udp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp, 0.0.0.0:13300->3000/tcp, [::]:13300->3000/tcp
```

容器 ID 为 `01c5d0094bc1`。端口已映上 **69/udp**、**8080→80**、**13300→3000**；若 **69/udp** 绑定失败，先检查宿主机是否已有其他 TFTP 服务占用该端口。此时 `STATUS` 仍是 `health: starting`，日志只有两行：

```text
[init] Setting up user nbxyz with PUID=1000 and PGID=1000
[netbootxyz-init] Downloading netboot.xyz at 3.0.3
```

菜单还在下载时，本机探测会失败：

```bash
curl -I http://127.0.0.1:13300
```

```text
curl: (56) Recv failure: Connection reset by peer
```

约一分钟后再看，`docker ps` 仍是 `Up` 且 `health: starting`，日志没有新增，连续三次 `curl -I` 都返回同一条 `Connection reset by peer`。等下载结束、初始化完成后再执行同一命令，返回 `200 OK`：

```text
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: text/html; charset=utf-8
Content-Length: 4494
ETag: W/"118e-9MW2VYVGd7QRrXphdjpDpD/rNUs"
Date: Sun, 20 Dec 2026 03:26:39 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

返回 `200 OK` 说明 Web 配置界面已经可以访问，下一步在浏览器中打开首页并核对版本。

## 打开 Web 配置并完成 DHCP

### 1. 打开 Web 配置首页

浏览器访问：

```text
http://服务器IP:13300
```

把 `服务器IP` 换成你的主机地址。首页为 **Software and Services** 面板，**Versions** 栏列出 **Webapp Version** 与 **Menus Version**：本次分别显示 **0.7.6** 与 **3.0.3**，与初始化日志下载的 **3.0.3** 一致，镜像标签 `0.7.6-nbxyz29` 里的 `0.7.6` 即 Webapp Version。「Upgrade Menus to latest」一行显示「Up to Date」，说明当前菜单已是最新版本。

**Services** 栏列出容器内运行的服务：**TFTP** 显示 `Dnsmasq version 2.93`，**WebServer** 显示 `nginx version: nginx/1.30.8`。下方 **System Stats** 显示 CPU 与内存占用；缓存大量 Live 镜像前，可以先在这里看内存余量。

![netboot.xyz Web 配置首页：Versions 显示 Webapp 0.7.6、Menus 3.0.3 与 Up to Date，Services 显示 dnsmasq 2.93 与 nginx 1.30.8](https://img.xuanyuan.cloud/docker/blog/netboot.xyz/netboot-xyz-1.webp)

确认 **Menus Version** 与初始化日志一致、**TFTP** 与 **WebServer** 都显示了版本号，再继续编辑菜单或配置 DHCP。Web 配置界面没有登录验证，请只在内网使用，或放在带认证的反向代理之后，不要把 **13300** 直接暴露到公网。

### 2. 在「Menus」里查看与编辑菜单文件

点顶部导航的「Menus」。左侧列出当前菜单版本里的 `.ipxe` 文件，如 `4mlinux.ipxe`、`about.ipxe`、`almalinux.ipxe`、`alpine.ipxe`、`archlinux.ipxe` 等；右侧提示「Please choose a file to edit」。

- 改现有菜单：在左侧点选对应的 `.ipxe` 文件，右侧进入编辑区。
- 新建菜单文件：在输入框填写文件名（示例里的 `myfile.ipxe`），点「Create New」。
- 页面下方的「Menu Development Versions」面向菜单开发测试，常规部署用不到。

![netboot.xyz Menus 页面：左侧点选 .ipxe 菜单文件进入编辑，或用输入框加 Create New 新建](https://img.xuanyuan.cloud/docker/blog/netboot.xyz/netboot-xyz-2.webp)

菜单文件保存在容器内 `/config/menus/`，对应宿主机 `./config/menus/`。修改前先按「备份与升级」打包一份；改完菜单后，需要用客户端从网卡启动才能看到效果。

### 3. 在 DHCP 中指向本机

本容器**不会**代替路由器发 DHCP。你需要在现有 DHCP（路由器、dnsmasq、Windows DHCP 等）里设置：

- **next-server / tftp-server**：运行容器的主机局域网 IP
- **boot-file-name**：按客户端固件选择启动文件

常见启动文件名（镜像内置）：

| 启动文件 | 适用场景 |
|----------|----------|
| `netboot.xyz.kpxe` | Legacy BIOS |
| `netboot.xyz-undionly.kpxe` | Legacy，网卡驱动异常时试用 |
| `netboot.xyz.efi` | x86_64 UEFI |
| `netboot.xyz-snp.efi` / `netboot.xyz-snponly.efi` | UEFI + SNP |
| `netboot.xyz-arm64.efi` | ARM64 UEFI |
| `netboot.xyz-rpi4-snp.efi` | 树莓派 4 UEFI |

下面是一份 **dnsmasq** 示例。把 `SERVER_IP_ADDRESS` 换成运行容器的主机局域网 IP，并把 `dhcp-range`、网关和 DNS 改成你的网段值。

```bash
sudo tee /etc/dnsmasq.d/netbootxyz.conf >/dev/null <<'EOF'
# 按实际网段修改
dhcp-range=192.168.1.100,192.168.1.200,255.255.255.0,12h
dhcp-option=option:router,192.168.1.1
dhcp-option=option:dns-server,8.8.8.8,8.8.4.4

# Legacy BIOS
dhcp-match=set:bios,60,PXEClient:Arch:00000
dhcp-boot=tag:bios,netboot.xyz.kpxe,,SERVER_IP_ADDRESS

# 64-bit x86 EFI
dhcp-match=set:efi64,60,PXEClient:Arch:00007
dhcp-boot=tag:efi64,netboot.xyz.efi,,SERVER_IP_ADDRESS

# 64-bit x86 EFI（旧编码）
dhcp-match=set:efi64-2,60,PXEClient:Arch:00009
dhcp-boot=tag:efi64-2,netboot.xyz.efi,,SERVER_IP_ADDRESS

# ARM64 UEFI
dhcp-match=set:efi64-3,60,PXEClient:Arch:0000B
dhcp-boot=tag:efi64-3,netboot.xyz-arm64.efi,,SERVER_IP_ADDRESS
EOF
```

若局域网里**已经有** DHCP 在分配地址，不要再运行带地址池的 dnsmasq，以免出现双 DHCP 冲突。优先在现有路由器或 DHCP 服务里直接填写 next-server 与启动文件名；现有设备不支持按固件架构区分启动文件时，再考虑改用 dnsmasq 的 proxy-DHCP 模式。

改完后重载或重启对应 DHCP 服务，再用一台测试机从网卡启动，确认能否进入 netboot.xyz 菜单。

### 4. 可选：本地镜像加速

点顶部导航的「Local Assets」。左侧 **Remote Assets at 3.0.3** 列出当前菜单版本可以拉取的远端资源，每条给出 **Asset Name** 与 **Asset path**（如 `vmlinuz`、`initrd`、`rootfs.sfs`）；右侧 **Local Assets** 是已经拉到本机的资源，本次截图时为空，显示 **No data available in table**。

![netboot.xyz Local Assets 页面：左侧 Remote Assets at 3.0.3 列出可拉取资源，右侧 Local Assets 显示 No data available in table](https://img.xuanyuan.cloud/docker/blog/netboot.xyz/netboot-xyz-3.webp)

拉取步骤：

1. 在左侧列表勾选需要的资源。条目较多时先在 Filter 里输入关键词，或点「Select All」全选。
2. 点「Pull Selected」，容器把勾选的资源下载到本机 `assets` 目录。
3. 不再需要的本地资源，在右侧勾选后点「Delete Selected」删除。

若希望 Live 镜像等大文件从本机拉取，还需要覆盖菜单变量 `live_endpoint`（默认指向上游地址），改成你的资源地址，例如：

```text
http://服务器IP:8080
```

把 `服务器IP` 换成运行容器的主机地址。设置后客户端会改为从本机拉取资源；`assets` 目录由容器内 Nginx 在 **80** 端口提供，宿主机对应 **8080**，浏览器打开 `http://服务器IP:8080` 可以访问已下载到 `assets` 的内容。

## 备选：docker run

没有 Compose 时，可用下面命令临时拉起（目录与端口含义与上文一致）。Compose 版本已在运行时，先在工作目录执行 `docker compose down`，避免容器名与端口冲突。

```bash
sudo mkdir -p /www/wwwroot/netbootxyz/config /www/wwwroot/netbootxyz/assets
sudo chown -R 1000:1000 /www/wwwroot/netbootxyz

docker run -d 
  --name netbootxyz 
  --restart unless-stopped 
  -e PUID=1000 
  -e PGID=1000 
  -e WEB_APP_PORT=3000 
  -e NGINX_PORT=80 
  -p 13300:3000 
  -p 69:69/udp 
  -p 8080:80 
  -v /www/wwwroot/netbootxyz/config:/config 
  -v /www/wwwroot/netbootxyz/assets:/assets 
  docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29
```

查看状态：

```bash
docker ps --filter name=netbootxyz
docker logs --tail 80 netbootxyz
```

正式长期使用请回到上文 Compose 主路径。

## 备份与升级

```bash
cd /www/wwwroot/netbootxyz
docker compose stop
tar -czf netbootxyz-backup.tar.gz config assets compose.yaml
docker compose start
```

升级时改 `compose.yaml` 中的镜像标签，保留 `config` 与 `assets` 后执行：

```bash
docker compose pull
docker compose up -d
```

升级前阅读对应 Release 或仓库说明。

## 常见问题

### curl 13300 报 Connection reset by peer

启动后日志停在 `Downloading netboot.xyz at 3.0.3`，并且 `health` 还是 `starting` 时，Web 端口会重置连接。初始化脚本正在拉取菜单，Web 还没起来。如果这条日志超过几分钟仍不变，按「下载一直停在 Downloading netboot.xyz at 3.0.3」把 **3.0.3** 放进 `config`，不要一直等。下载完成后，同一条 `curl -I` 会返回 `HTTP/1.1 200 OK`。

### 下载一直停在 Downloading netboot.xyz at 3.0.3

容器里的 `curl` 没有超时。初始化只在 **`/config/menus/remote/menu.ipxe`** 还不存在时才下载。先停容器，在宿主机经可用的 HTTP 代理下载 **3.0.3**，放进下面的目录后再启动。`assets/` 是以后缓存 Live 镜像用的，这次不要放进去。

TFTP 根目录是 **`/config/menus`**。只放到 `menus/remote/` 且文件已齐全时，脚本会跳过下载，也就不会再复制到 `menus/`。所以两处都要有同一份菜单和启动文件。

下面的命令会删除并重建 `config/menus`，其中若已有你改过的菜单，先另存备份；`PROXY` 换成你自己的 HTTP 代理地址。

```bash
cd /www/wwwroot/netbootxyz
docker compose stop

set -e
BASE=/www/wwwroot/netbootxyz/config
VER=3.0.3
REL="https://github.com/netbootxyz/netboot.xyz/releases/download/${VER}"
PROXY=http://192.168.1.21:21081  # 换成你的 HTTP 代理地址

rm -rf "$BASE/menus"
mkdir -p "$BASE/menus/remote"

curl -fL --retry 3 --proxy "$PROXY" -o "$BASE/endpoints.yml" 
  "https://raw.githubusercontent.com/netbootxyz/netboot.xyz/${VER}/endpoints.yml"

curl -fL --retry 3 --proxy "$PROXY" -o /tmp/netbootxyz-menus.tar.gz "${REL}/menus.tar.gz"
tar xf /tmp/netbootxyz-menus.tar.gz -C "$BASE/menus/remote"

for f in 
  netboot.xyz.kpxe 
  netboot.xyz-undionly.kpxe 
  netboot.xyz.efi 
  netboot.xyz-snp.efi 
  netboot.xyz-snponly.efi 
  netboot.xyz-arm64.efi 
  netboot.xyz-arm64-snp.efi 
  netboot.xyz-arm64-snponly.efi 
  netboot.xyz-legacy.kpxe 
  netboot.xyz-legacy.efi
do
  curl -fL --retry 3 --proxy "$PROXY" -o "$BASE/menus/remote/$f" "${REL}/$f"
done

cp -a "$BASE/menus/remote/." "$BASE/menus/"
printf '%s' "$VER" > "$BASE/menuversion.txt"
mkdir -p "$BASE/menus/remote/secureboot-x86_64"
chown -R 1000:1000 "$BASE"
test -s "$BASE/menus/remote/menu.ipxe"
test -s "$BASE/menus/menu.ipxe"

docker compose start
docker compose logs -f netbootxyz
```

`set -e` 让任一步失败即停止，两条 `test` 都通过才会执行 `docker compose start`。`menuversion.txt` 的内容是 `3.0.3`，没有换行；没有这个文件时，下次启动还会先请求 GitHub 的 latest 接口。

`secureboot-x86_64` 这个空目录用来跳过紧接着的 iPXE Secure Boot 下载（默认 `ipxe` **v2.0.0** 的 `ipxeboot.tar.gz`）。不做 Secure Boot 可以留空。要启用时，再把该压缩包里的 `x86_64-sb/`、`arm64-sb/` 分别放进 `menus/remote/secureboot-x86_64/` 与 `menus/remote/secureboot-arm64/`，并放上 **3.0.3** 的 `autoexec.ipxe`，然后同样复制到 `menus/` 下同名目录。

代理不可用或下载失败时，改在能访问 GitHub 的电脑下载同一批文件，按上述目录结构拷到主机，再执行 `printf`、`mkdir`、`chown` 和两条 `test`。

### 容器已启动，客户端却进不了菜单

先确认 DHCP 的 next-server 指向运行容器的局域网 IP，boot 文件名与客户端固件类型匹配（Legacy BIOS、x86_64 UEFI、ARM64 UEFI 各用不同文件），并且客户端走有线网络。本镜像不负责分配 IP。

### 为什么 Web 用 13300，资源口用 8080

Web 配置在容器 **3000**，本文映到宿主机 **13300**，避开常见的宿主机 **3000**。Nginx 资源口在容器 **80**，本文映到宿主机 **8080**，与官方示例一致。

### 可以把 Web 映射成 3000:3000 吗

可以，但不推荐。宿主机 **3000** 常被其它前端或开发服务占用。本文默认用 **13300**。

### 69/udp 启动失败

宿主机已有 TFTP 或其他服务占用 **69/udp**。先停掉冲突服务，或换一台主机再部署。`TFTPD_OPTS=--tftp-single-port` 是让 TFTP 把所有数据都走 **69** 端口，适合防火墙只放行该端口的场景，不能解决端口被占用的问题。

### MENU_VERSION 要不要写死

新安装可以不写。本次未设置时，初始化下载的是 **3.0.3**。Compose 里注释的 `2.0.84` 来自上游旧示例，取消注释会改去拉那个旧菜单。要固定版本时，填你确认过的菜单版本号。

### 和 linuxserver/netbootxyz 是什么关系

LinuxServer 镜像已弃用，官方建议改用 `netbootxyz/netbootxyz`。新部署请用本文坐标。

### 可以用 latest 吗

不要。本文使用 **`0.7.6-nbxyz29`** 版本实测。见「标签怎么选」。

### 数据如何备份迁移

打包 `config`、`assets`（建议连同 `compose.yaml`）。新机器挂回同路径后启动，并继续让 DHCP 指向新主机 IP。

## 命令速查

```bash
docker pull docker.xuanyuan.run/netbootxyz/netbootxyz:0.7.6-nbxyz29

cd /www/wwwroot/netbootxyz
# 写入 compose.yaml 后：
docker compose up -d
docker compose ps
docker compose logs --tail 80 netbootxyz
# 初始化还在下载菜单时，curl 会被重置；下载完成后返回 200 OK
curl -I http://127.0.0.1:13300

# 下载结束后再打开 http://服务器IP:13300
# 在 DHCP 中设置 next-server 与 boot 文件
# 可选：http://服务器IP:8080 查看本地资源

docker compose down
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [netbootxyz/netbootxyz 镜像页](https://xuanyuan.cloud/r/netbootxyz/netbootxyz?xy_from=netbootxyz-docker-deploy) | [https://xuanyuan.cloud/r/netbootxyz/netbootxyz](https://xuanyuan.cloud/r/netbootxyz/netbootxyz?xy_from=netbootxyz-docker-deploy) |
| [netbootxyz/netbootxyz 中文镜像页](https://xuanyuan.cloud/zh/r/netbootxyz/netbootxyz?xy_from=netbootxyz-docker-deploy) | [https://xuanyuan.cloud/zh/r/netbootxyz/netbootxyz](https://xuanyuan.cloud/zh/r/netbootxyz/netbootxyz?xy_from=netbootxyz-docker-deploy) |
| [netbootxyz/netbootxyz 标签列表](https://xuanyuan.cloud/r/netbootxyz/netbootxyz/tags?xy_from=netbootxyz-docker-deploy) | [https://xuanyuan.cloud/r/netbootxyz/netbootxyz/tags](https://xuanyuan.cloud/r/netbootxyz/netbootxyz/tags?xy_from=netbootxyz-docker-deploy) |
| [Docker Hub · netbootxyz/netbootxyz](https://hub.docker.com/r/netbootxyz/netbootxyz) | [https://hub.docker.com/r/netbootxyz/netbootxyz](https://hub.docker.com/r/netbootxyz/netbootxyz) |
| [官方 Quick Start](https://netboot.xyz/docs/quick-start) | [https://netboot.xyz/docs/quick-start](https://netboot.xyz/docs/quick-start) |
| [官方 Docker 概览](https://netboot.xyz/docs/docker/) | [https://netboot.xyz/docs/docker/](https://netboot.xyz/docs/docker/) |
| [官方 Docker 用法](https://netboot.xyz/docs/docker/usage/) | [https://netboot.xyz/docs/docker/usage/](https://netboot.xyz/docs/docker/usage/) |
| [GitHub · docker-netbootxyz](https://github.com/netbootxyz/docker-netbootxyz) | [https://github.com/netbootxyz/docker-netbootxyz](https://github.com/netbootxyz/docker-netbootxyz) |
| [GitHub · netboot.xyz](https://github.com/netbootxyz/netboot.xyz) | [https://github.com/netbootxyz/netboot.xyz](https://github.com/netbootxyz/netboot.xyz) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=netbootxyz-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=netbootxyz-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/netbootxyz-docker-deploy?xy_from=netbootxyz-docker-deploy)

*本文基于 [netbootxyz/netbootxyz:0.7.6-nbxyz29](https://xuanyuan.cloud/r/netbootxyz/netbootxyz?xy_from=netbootxyz-docker-deploy)，以 **0.7.6-nbxyz29** 版本实测，初始化下载菜单 **3.0.3**，测试平台 **Ubuntu 24.04** Linux。*


