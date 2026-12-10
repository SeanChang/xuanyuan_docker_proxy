# Docker 部署 Kali Linux：轻松搭建浏览器远程桌面

![Docker 部署 Kali Linux：轻松搭建浏览器远程桌面](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux.webp)

*分类: Docker部署教程 | 标签: Kali Linux,linuxserver/kali-linux,Docker,轩辕镜像,远程桌面,私有化部署,部署教程 | 发布时间: 2026-12-10 13:34:05*

> linuxserver/kali-linux 由 LinuxServer.io 维护，把 OffSec 的 Kali Linux 放进容器，用网页把 KDE 桌面推到浏览器。本文将介绍如何通过 Docker Compose 部署 Kali Linux，在浏览器里登录并打开远程桌面，适合实验机、教学演示和授权的安全评估。

## Kali Linux 是什么

linuxserver/kali-linux 是 LinuxServer.io 维护的容器镜像，里面是 OffSec 的 Kali Linux。Kali 用来做渗透测试和安全评估。桌面由 Selkies 开在浏览器里，宿主机不用安装图形界面。

与把整套 Kali 装进宿主机不同，窗口、终端和工具都在容器里。浏览器连上之后，操作的是容器中的 KDE 桌面。

## Kali Linux 能做什么

- **在浏览器里打开桌面**：没有图形界面的机器上，用浏览器进入 Kali。
- **使用预装环境**：桌面是 KDE，并带有 Kali 的默认工具集。
- **从菜单启动程序**：应用菜单按分组列出程序，可以从这里打开终端和文件管理器。
- **保留家目录**：配置和文件留在宿主机目录里，删除容器不会一起删掉。
- **先登录再进入**：设置用户名和密码后，浏览器会先弹出「登录」框。

## 为什么要使用 Kali Linux

云服务器和实验机常常只有 SSH。要使用带界面的 Kali，就得在宿主机安装桌面，测试工具也会和日常系统装在一起。

这个容器把桌面留在里面。浏览器打开就能用，用完停掉容器即可。适合实验机上的授权安全评估和教学演示。

## 使用 Docker 部署 Kali Linux

用 Docker 可以在不安装桌面的系统上把 Kali 跑起来。开始之前准备好 Docker，并定好你要从哪台机器的浏览器访问它。

下面用 Docker Compose 写好参数，启动容器，然后在浏览器里登录并打开桌面。

## 环境要求

本文使用 **`linuxserver/kali-linux:1e5d76a9-ls143`** 版本实测，测试平台 **Ubuntu 24.04**（amd64）。官方镜像安装了 KDE 桌面（`kali-desktop-kde`），以及 `kali-linux-default` 和 `kali-tools-top10`。Docker Hub 上该标签的压缩体积约为 amd64 **4.13 GB**、arm64 **3.41 GB**。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（本文 **Ubuntu 24.04** 实测）；macOS 把 `/www/wwwroot/kali-linux` 换成 `~/docker/kali-linux` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | 本次实测 **linux/amd64**。Docker Hub 上同一标签还有 **linux/arm64** |
| 内存 | 官方没有最低值。本次测试机约 **1.8 GiB**，桌面可以打开 |
| 磁盘 | 压缩体积约 amd64 4.13 GB、arm64 3.41 GB，另加 `config/` |
| 端口 | 宿主机 **13000** → 容器 **3000**（HTTP）。宿主机 **13001** → 容器 **3001**（HTTPS，日常用这个） |
| 工作目录 | `/www/wwwroot/kali-linux` |
| 其他 | 生成基本认证密码需要 `openssl` |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=kali-linux-docker-deploy)。

## 标签怎么选

[GitHub Release 1e5d76a9-ls143](https://github.com/linuxserver/docker-kali-linux/releases/tag/1e5d76a9-ls143) 发布于 2026-12-08，这一版把基础包更新到 **1e5d76a9**。下面的命令使用这个标签。

Docker Hub 上，`1e5d76a9-ls143` 与 `version-1e5d76a9` 是同一份镜像清单。`latest` 会指向后续构建，不写入本文命令。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`1e5d76a9-ls143`** | 本文使用的版本。amd64 与 arm64 | **是** |
| `version-1e5d76a9` | 与上一行同一清单 | 否 |
| `latest` | 浮动标签 | 否 |
| `04f2f4f6-ls142` | 上一构建，2026-12-05 | 否 |

完整标签见[标签列表](https://xuanyuan.cloud/r/linuxserver/kali-linux/tags?xy_from=kali-linux-docker-deploy)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=kali-linux-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143
```

Ubuntu 24.04 实测：

```text
1e5d76a9-ls143: Pulling from linuxserver/kali-linux
0737cc5b1a6c: Pull complete
7b66442fd941: Pull complete
7293b2f114ea: Pull complete
bea81d9165ec: Pull complete
9dc0769ca363: Pull complete
3cb7b8fd3cce: Pull complete
1a6f278e3c26: Pull complete
5b9e39b72655: Pull complete
178a2fce361c: Pull complete
9cf4dbff5d03: Pull complete
8eb9195ac8d0: Pull complete
44136fa355b3: Download complete
1fd6375674fb: Download complete
Digest: sha256:f8512fce022dc3605ff4634642a898f90fc26d7d93054ad94ae1bf04bfeb1315
Status: Downloaded newer image for docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143
docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143
```

拉取完成后再写 Compose。

## Docker Compose 部署

配置和用户目录保存在宿主机目录 `/www/wwwroot/kali-linux/config`，对应容器内 `/config`。删除容器不会删除这个目录。删掉 `config/` 会丢掉桌面数据。

基本认证密码写在 `basic_auth_password.txt` 和 `compose.yaml` 里。用户名是 `admin`。镜像默认不启用认证。本文设置 `CUSTOM_USER` 和 `PASSWORD` 后才会要求登录。`compose.yaml` 里有登录密码，不要提交到仓库，也不要贴到聊天或工单里。

容器内 HTTP 端口是 **3000**，HTTPS 端口是 **3001**。宿主机不占用 **3000**，改映到 **13000** 和 **13001**。日常在浏览器里打开 HTTPS 的 **13001**。容器 **3000** 只适合放到反向代理后面。

`shm_size` 设为 **1gb**。官方说明桌面镜像需要这块共享内存。

已经有 `compose.yaml` 时，不要重新执行下面写入文件的那一步，否则基本认证密码会换成新值。`config/` 里已有数据时也不要删除。

用 root 执行时，`id` 得到 0，桌面用户就是 root。本次 Ubuntu 24.04 实测是在 root 下做的，日志里的 UID 和 GID 为 0。要用普通用户跑桌面，就用那个用户执行下面的命令。

1. 创建目录，并把所有权交给当前用户，后面的 `cat` 才能写进去：

```bash
sudo mkdir -p /www/wwwroot/kali-linux/config
sudo chown -R "$(id -u)":"$(id -g)" /www/wwwroot/kali-linux
```

2. 生成密码并写入 `compose.yaml`。`umask 077` 让密码文件和 Compose 只有当前用户可读；写完后把 umask 调回 `022`。`PUID` 和 `PGID` 取自 `id`，与目录属主一致。

```bash
cd /www/wwwroot/kali-linux
PUID="$(id -u)"
PGID="$(id -g)"
PASSWORD="$(openssl rand -hex 16)"
umask 077
printf '%s
' "$PASSWORD" > basic_auth_password.txt
cat > compose.yaml <<EOF
name: kali-linux

services:
  kali-linux:
    image: docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143
    container_name: kali-linux
    restart: unless-stopped
    environment:
      PUID: "${PUID}"
      PGID: "${PGID}"
      TZ: Asia/Shanghai
      LC_ALL: zh_CN.UTF-8
      CUSTOM_USER: admin
      PASSWORD: "${PASSWORD}"
    ports:
      - "13000:3000"
      - "13001:3001"
    volumes:
      - /www/wwwroot/kali-linux/config:/config
    shm_size: "1gb"
EOF
umask 022
```

3. 启动容器：

```bash
cd /www/wwwroot/kali-linux
docker compose up -d
```

4. 查看状态。确认 `kali-linux` 为 Up 后，再打开浏览器：

```bash
cd /www/wwwroot/kali-linux
docker compose ps
docker compose logs --tail 50 kali-linux
```

Ubuntu 24.04 实测，`docker compose up -d`：

```text
[+] up 2/2
 ✔ Network kali-linux_default  Created  1.8s
 ✔ Container kali-linux        Started  11.9s
```

`docker compose ps`：

```text
NAME         IMAGE                                                       COMMAND   SERVICE      CREATED          STATUS          PORTS
kali-linux   docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143   "/init"   kali-linux   23 seconds ago   Up 16 seconds   0.0.0.0:13000->3000/tcp, [::]:13000->3000/tcp, 0.0.0.0:13001->3001/tcp, [::]:13001->3001/tcp
```

`docker compose logs --tail 50 kali-linux` 里，启动成功后的关键行：

```text
User UID:    0
User GID:    0
/bin/bash: warning: setlocale: LC_ALL: cannot change locale (zh_CN.UTF-8): No such file or directory
[ls.io-init] Generating locale zh_CN.UTF-8
[ls.io-init] done.
GPU: none here
INFO:main:Selkies 2.3.0 starting: websockets transport, Wayland capture, encoder h264enc at 8-240 fps, sized by the client, audio on, gamepads on, access basic auth.
WARNING:server:No certificate at the configured path, so HTTPS runs on a self-signed one written to /config/ssl/cert.pem, issued for localhost, f44639e421fc, 127.0.0.1, ::1 and no other address. Browsers will warn once until it is trusted; a certificate from an authority, or a reverse proxy terminating TLS, avoids that.
INFO:server:Selkies server running on http://0.0.0.0:3000, http://[::]:3000, https://0.0.0.0:3001, https://[::]:3001
```

UID 和 GID 为 0，是因为这次用 root 执行。locale 先报不存在，随后 init 生成了 `zh_CN.UTF-8`，后面的菜单仍是中文。

| 参数 | 作用 |
|------|------|
| `13000:3000` | 宿主机 HTTP。给反向代理用，不作为日常入口 |
| `13001:3001` | 宿主机 HTTPS。浏览器打开这个端口 |
| `/www/wwwroot/kali-linux/config:/config` | 家目录。删容器不会删这个目录 |
| `shm_size: "1gb"` | 共享内存。官方要求，供桌面使用 |
| `PUID` / `PGID` | 与目录属主一致，避免写不进 `/config` |
| `TZ` | 时区。本文为 `Asia/Shanghai` |
| `LC_ALL` | 会话语言。`zh_CN.UTF-8` 为中文 |
| `CUSTOM_USER` / `PASSWORD` | HTTP 基本认证。用户名 `admin`，密码在 `basic_auth_password.txt` |

只在可信网络里访问时，再放行 **13001/tcp**。公网不要只靠这一层认证，见「安全说明」。本机若使用 ufw，再执行：

```bash
sudo ufw allow 13001/tcp
```

云服务器安全组同样只放行你信任的来源。

## 浏览器访问

容器为 Up 之后，在你自己的浏览器打开：

```text
https://服务器IP:13001/
```

把「服务器 IP」换成这台机器的地址。

1. 打开这个 HTTPS 地址。证书是自签名的，浏览器会提示不受信任。确认地址无误后，按浏览器的提示继续。日常入口是宿主机 **13001**，不要改成 **13000**。

2. 继续后出现「登录」框，里面是「用户名」和「密码」。用户名填 `admin`，密码用下面的命令查看。点「登录」。点「取消」会关掉这个框。不要把密码贴到聊天或工单里。

```bash
cat /www/wwwroot/kali-linux/basic_auth_password.txt
```

![在「登录」框填写用户名和密码，然后点「登录」](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux-1.webp)

3. 登录后进入 Kali 桌面。任务栏时间按 `Asia/Shanghai` 显示。

![登录后进入 Kali 桌面](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux-2.webp)

## 在桌面里打开程序

点屏幕左下角的应用菜单。菜单按编号分组，本次界面是中文。左上角的用户是 root，因为这次 `PUID` 是 0。终端和文件管理器都从这里打开。

![打开应用菜单，从分组里启动终端或文件管理器](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux-3.webp)

从菜单打开 Konsole。这次执行 `uname -a`，输出里的 `6.8.0-151-generic` 和 `#151-Ubuntu` 是宿主机内核。提示符是 `root`，因为 `PUID` 为 0。

![在终端执行 uname -a，确认输出是宿主机内核](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux-4.webp)

要看内存占用，在终端运行 `top`。这次总内存约 **1.8 GiB**。

![在终端运行 top，查看当前内存占用](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux-5.webp)

从菜单打开 Dolphin，窗口标题是「主文件夹」。这些文件在容器内 `/config`，也就是宿主机的 `config/`。本次桌面用户是 root，窗口上方的原文是：「以 Root 用户身份运行 Dolphin 是十分危险的。请务必小心。」改用普通用户的做法见「常见问题」。

![用 Dolphin 打开主文件夹；以 root 运行时会看到危险提示](https://img.xuanyuan.cloud/docker/blog/kali-linux/kali-linux-6.webp)

## 安全说明

官方写明：未妥善加固时，不要把这个容器暴露到公网。网页里的终端可以无密码使用 sudo。能打开界面的人，可以在容器内获得 root。不要交给不可信的人。

1. 本文已经设置 `CUSTOM_USER` 和 `PASSWORD`。没有这两项时，官方默认不启用认证。
2. 基本认证只适合可信网络。公网访问时，把服务放到 Nginx、Caddy 等反向代理后面，并另加认证。反向代理的写法见 [Selkies 反向代理说明](https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/)。
3. 日常使用 HTTPS 端口 **13001**。官方写明音视频相关的 WebCodecs 只在安全上下文里可用。容器 **3001** 直接提供 HTTPS；容器 **3000** 只给反向代理。
4. 反向代理如果校验上游证书，需要放过这张自签名证书。本次日志写明，证书保存在容器内 `/config/ssl/cert.pem`，签发对象是 localhost 和容器主机名，浏览器会提示一次。
5. 不要加 `--privileged`，也不要挂载 `/var/run/docker.sock`，除非你明确要在容器里控制 Docker。
6. GPU 可以不挂。官方写明 CPU 编码在普通机器上就够用。这次没有挂显卡，日志是 `GPU: none here`。

更多说明见 [Selkies 安全说明](https://docs.linuxserver.io/selkies/user-guide/security/)。

## 备选：docker run

没有 Docker Compose 时用这一节。不要和已经用 Compose 启动的同名容器一起跑。

若「Docker Compose 部署」里已经写好目录和 `basic_auth_password.txt`，直接执行 `docker run`。还没有密码文件时，先做下面两步。

1. 创建目录并生成密码：

```bash
sudo mkdir -p /www/wwwroot/kali-linux/config
sudo chown -R "$(id -u)":"$(id -g)" /www/wwwroot/kali-linux
cd /www/wwwroot/kali-linux
umask 077
openssl rand -hex 16 > basic_auth_password.txt
umask 022
```

2. 启动容器。密码从文件读入，避免写进 shell 历史：

```bash
cd /www/wwwroot/kali-linux
docker run -d 
  --name=kali-linux 
  -e PUID="$(id -u)" 
  -e PGID="$(id -g)" 
  -e TZ=Asia/Shanghai 
  -e LC_ALL=zh_CN.UTF-8 
  -e CUSTOM_USER=admin 
  -e PASSWORD="$(cat /www/wwwroot/kali-linux/basic_auth_password.txt)" 
  -p 13000:3000 
  -p 13001:3001 
  -v /www/wwwroot/kali-linux/config:/config 
  --shm-size=1gb 
  --restart unless-stopped 
  docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143
```

然后同样打开 `https://服务器IP:13001/`。

## 常见问题

**Q1：启动时报 3000 端口已被占用怎么办？**

把宿主机端口写成 `3000:3000` 时，如果本机已经有程序在听 **3000**，Docker 会拒绝绑定，并提示 `address already in use`。是哪一个程序，要看监听进程。

本文命令使用宿主机 **13000** 和 **13001**，不占用 **3000**。若这两个端口也被占用，只改冒号左边，容器内仍是 **3000** 和 **3001**。先看谁在听：

```bash
sudo ss -tlnp | grep -E ':13000|:13001'
```

例如改成 **18000** 和 **18001** 时，Compose 里写成 `"18000:3000"` 和 `"18001:3001"`，浏览器改为 `https://服务器IP:18001/`，再执行 `docker compose up -d`。

**Q2：页面卡住或桌面无响应怎么办？**

若桌面卡住，先看 Compose 里有没有 `shm_size: "1gb"`。官方说明桌面依赖这块共享内存。本次启动日志没有报共享内存错误。缺了这一项时补上，再执行 `docker compose up -d`。

**Q3：用户名和密码是什么？**

用户名是 `admin`。密码在 `/www/wwwroot/kali-linux/basic_auth_password.txt`。镜像没有预置密码；未设置 `PASSWORD` 时，官方默认不启用认证。

**Q4：浏览器提示连接不安全怎么办？**

镜像使用自签名证书。确认地址是 `https://服务器IP:13001/` 后，按浏览器的提示继续。这不是把 HTTP 端口当成 HTTPS 来开。

**Q5：配置目录没有写权限怎么办？**

目录属主要和容器里的 `PUID`、`PGID` 一致。先看 Compose 里这两项，再改属主。下面按当前用户的 id 修正；若 Compose 里写的是别的数字，把属主改成那一组数字。

```bash
sudo chown -R "$(id -u)":"$(id -g)" /www/wwwroot/kali-linux/config
cd /www/wwwroot/kali-linux
docker compose up -d
```

**Q6：如何升级？**

先保留 `config/` 和 `basic_auth_password.txt`。本文命令使用 `1e5d76a9-ls143`。要换更新的具体版本时，把 `compose.yaml` 里的标签改成那个版本，然后执行：

```bash
cd /www/wwwroot/kali-linux
docker compose pull
docker compose up -d
```

不要把标签改成 `latest`。配置目录保持不动。

**Q7：容器是 Up，浏览器却打不开？**

按这个顺序看：

1. `docker compose ps` 里 `kali-linux` 是否为 Up。
2. `docker compose logs --tail 50 kali-linux` 里是否还在报端口或权限错误。
3. 浏览器地址是否为 `https://服务器IP:13001/`。日志或文档里的 **3001** 是容器端口，日常入口是宿主机 **13001**。
4. 本机能开、外网不能开时，再检查云安全组和防火墙是否放行了 **13001/tcp**，以及来源是否在你信任的范围内。

**Q8：如何停止与卸载？**

确认不再需要桌面数据之前，不要删除 `config/`。

Compose 停止并保留配置：

```bash
cd /www/wwwroot/kali-linux
docker compose down
```

用 `docker run` 启动的：

```bash
docker stop kali-linux && docker rm kali-linux
```

站点不再需要时，再删除目录。密码文件里也有登录密码。

```bash
rm -rf /www/wwwroot/kali-linux
```

**Q9：可以在 arm64 上用这个标签吗？**

Docker Hub 上 `1e5d76a9-ls143` 同时有 **linux/arm64**。本次 Ubuntu 24.04 实测是 amd64，没有在 arm64 上再拉一次。arm64 机器仍使用这个标签，不要改成带 `arm64v8-` 前缀的标签。

**Q10：界面会是中文吗？**

官方写明：把 `LC_ALL` 设为 `zh_CN.UTF-8` 时，会话按中文启动。本文已经这样设置。启动日志会先报 `cannot change locale (zh_CN.UTF-8)`，随后出现 `Generating locale zh_CN.UTF-8` 和 `done`。本次应用菜单、终端菜单和文件管理器是中文。部分程序名仍是英文。

**Q11：日志里 User UID 是 0 怎么办？**

这次实测用 root 执行命令，`id` 得到的是 0，所以日志是 `User UID: 0`、`User GID: 0`，桌面也以 root 运行。用普通用户执行时，这两个数是那个用户的 id。已经写好的 `compose.yaml` 要换成那组数字，并把 `config/` 的属主改成同一组，再执行 `docker compose up -d`。

**Q12：和 Docker Hub 上的镜像是什么关系？**

本文使用的 `linuxserver/kali-linux:1e5d76a9-ls143` 与 Docker Hub 上的同名标签是同一份镜像，通过轩辕镜像加速拉取。参数见 [linuxserver/kali-linux 文档](https://docs.linuxserver.io/images/docker-kali-linux/)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/linuxserver/kali-linux:1e5d76a9-ls143

cd /www/wwwroot/kali-linux
docker compose up -d
docker compose ps
docker compose logs --tail 50 kali-linux

docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `https://服务器IP:13001/`，用户名 `admin`，密码在 `basic_auth_password.txt`。

```bash
docker ps
docker logs -f kali-linux
docker exec -it kali-linux /bin/bash
```

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [linuxserver/kali-linux 镜像页](https://xuanyuan.cloud/r/linuxserver/kali-linux?xy_from=kali-linux-docker-deploy) | [https://xuanyuan.cloud/r/linuxserver/kali-linux](https://xuanyuan.cloud/r/linuxserver/kali-linux?xy_from=kali-linux-docker-deploy) |
| [linuxserver/kali-linux 标签列表](https://xuanyuan.cloud/r/linuxserver/kali-linux/tags?xy_from=kali-linux-docker-deploy) | [https://xuanyuan.cloud/r/linuxserver/kali-linux/tags](https://xuanyuan.cloud/r/linuxserver/kali-linux/tags?xy_from=kali-linux-docker-deploy) |
| [Docker Hub · linuxserver/kali-linux](https://hub.docker.com/r/linuxserver/kali-linux) | [https://hub.docker.com/r/linuxserver/kali-linux](https://hub.docker.com/r/linuxserver/kali-linux) |
| [GitHub · linuxserver/docker-kali-linux](https://github.com/linuxserver/docker-kali-linux) | [https://github.com/linuxserver/docker-kali-linux](https://github.com/linuxserver/docker-kali-linux) |
| [Release 1e5d76a9-ls143](https://github.com/linuxserver/docker-kali-linux/releases/tag/1e5d76a9-ls143) | [https://github.com/linuxserver/docker-kali-linux/releases/tag/1e5d76a9-ls143](https://github.com/linuxserver/docker-kali-linux/releases/tag/1e5d76a9-ls143) |
| [linuxserver/kali-linux 文档](https://docs.linuxserver.io/images/docker-kali-linux/) | [https://docs.linuxserver.io/images/docker-kali-linux/](https://docs.linuxserver.io/images/docker-kali-linux/) |
| [Selkies 安全说明](https://docs.linuxserver.io/selkies/user-guide/security/) | [https://docs.linuxserver.io/selkies/user-guide/security/](https://docs.linuxserver.io/selkies/user-guide/security/) |
| [Selkies 反向代理](https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/) | [https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/](https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=kali-linux-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=kali-linux-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/kali-linux-docker-deploy?xy_from=kali-linux-docker-deploy)

*本文基于 [linuxserver/kali-linux:1e5d76a9-ls143](https://xuanyuan.cloud/r/linuxserver/kali-linux?xy_from=kali-linux-docker-deploy)，以 **1e5d76a9-ls143** 版本实测，网页桌面 **Selkies 2.3.0**，测试平台 **Ubuntu 24.04** Linux。*


