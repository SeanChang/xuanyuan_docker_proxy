# Docker 部署 Kasm Blender：轻松搭建浏览器三维制作环境

![Docker 部署 Kasm Blender：轻松搭建浏览器三维制作环境](https://img.xuanyuan.cloud/docker/blog/kasm_blender/kasm_blender.webp)

*分类: Docker部署教程 | 标签: Kasm Blender,Blender,kasmweb/blender,Docker,轩辕镜像,三维建模,浏览器应用,私有化部署,部署教程 | 发布时间: 2026-11-30 13:52:33*

> Kasm Blender 是 Kasm Technologies 提供的 Blender 容器镜像，旨在让没有图形桌面的机器也能打开 Blender，并通过 KasmVNC 把画面送到浏览器。本文将介绍如何通过 Docker Compose 部署 Kasm Blender，搭建浏览器里的 Blender 工作区，帮助在云服务器或 NAS 上做三维的人少装一套桌面，适合临时建模、雕刻和渲染等场景。

## Kasm Blender 是什么

Kasm Blender 是 Kasm Technologies 发布的应用镜像，坐标是 `kasmweb/blender`。容器里运行 Blender，画面由 KasmVNC 推到浏览器。这次打开后，窗口标题和启动画面都是 Blender 5.2.2 LTS。

宿主机可以继续保持命令行。同系列的 Kasm Desktop 打开后是带任务栏的 XFCE 桌面；这个镜像打开后就是 Blender 的启动画面。

## Kasm Blender 能做什么

- **在浏览器里打开 Blender**：登录后进入 Blender，而不是一整套桌面。
- **从启动画面选工作区**：可以进入常规场景、三维动画、雕刻、画笔、VFX 或视频编辑。
- **把界面改成简体中文**：在 Quick Setup 里切换语言，偏好记在家目录。
- **留下工程和偏好**：`.blend` 与用户偏好都写在挂载的家目录里。
- **单独跑这一份镜像**：不安装整套 Kasm Workspaces，也能打开 Blender。

## 为什么要使用 Kasm Blender

云服务器和家用 NAS 通常没有显示器。在宿主机上再装图形桌面和 Blender，会占内存，也和其他服务挤在一起。

Kasm Blender 把 Blender 放进容器，用浏览器打开，不用时可以停掉。适合已经在用 Docker、想在服务器上做三维的人。要做多用户，或要完整的音频、上传和下载，再安装 Kasm Workspaces。

## 使用 Docker 部署 Kasm Blender

用 Docker 跑 Kasm Blender，不必在宿主机安装图形桌面和 Blender。部署前准备好 Docker，并准备登录密码和存放工程的目录。

接下来用 Docker Compose 写入配置，启动容器，再在浏览器里登录，把语言改成简体中文。

## 环境要求

本文使用 **`kasmweb/blender:1.19.0`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。`1.19.0` 是 Kasm Workspaces 的发行版本，界面是 **Blender 5.2.2 LTS**。

镜像只有 **linux/amd64**。Docker Hub 上该标签的 amd64 压缩体积约 **1.54 GiB**，解压后更大。浏览器入口是容器内 HTTPS **6901**，本文映射到宿主机 **6901**。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/kasm-blender`）；macOS 换成 `~/docker/kasm-blender` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | 仅 **linux/amd64** |
| 磁盘 | 压缩体积约 **1.54 GiB**，另加 `home/` 里的工程文件 |
| 端口 | **6901→6901**（HTTPS） |
| 共享内存 | `shm_size: 512m` |
| 工作目录 | `/www/wwwroot/kasm-blender` |
| 数据 | `./home` → `/home/kasm-user` |
| 账号 | 用户名 `kasm_user`，密码为 `VNC_PW` |
| 基础系统 | Ubuntu Jammy |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=kasm-blender-docker-deploy)。

## 标签怎么选

新安装使用 **`1.19.0`**。不要把 `1.19.0-rolling-daily`、`develop` 写进 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`1.19.0`** | Kasm Workspaces 1.19.0 的固定发行标签 | **是** |
| `1.18.0` | 上一档固定发行标签。Docker Hub 独立部署示例仍写这个标签 | 否 |
| `1.19.0-rolling-daily` / `1.19.0-rolling-weekly` | 按日或按周重建 | 否 |
| `develop` | 开发测试 | 否 |
| `x86_64-1.19.0` | 只含 amd64 的同版本标签 | 必须写明架构时再用 |

标签见 [标签列表](https://xuanyuan.cloud/r/kasmweb/blender/tags?xy_from=kasm-blender-docker-deploy)。Kasm Workspaces 1.19.0 的发布说明见 [1.19.0 Release Notes](https://docs.kasm.com/docs/reference/release-notes/1.19.0)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=kasm-blender-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/kasmweb/blender:1.19.0
```

Ubuntu 24.04 上拉取完成：

```text
1.19.0: Pulling from kasmweb/blender
91d5ee2f4f87: Pull complete
4f4fb700ef54: Pull complete
f77cefa7db3b: Pull complete
928a324237a9: Pull complete
da01fe045765: Pull complete
48391b4f7995: Pull complete
e5641c0485df: Pull complete
2b39c785e902: Pull complete
dc09848b0910: Pull complete
d0f1dc10d2cd: Pull complete
Digest: sha256:7a53f819067800d14f6bf4b22d0031de1bdb6c7ea1b8f8da30838e3fd10e67ff
Status: Downloaded newer image for docker.xuanyuan.run/kasmweb/blender:1.19.0
docker.xuanyuan.run/kasmweb/blender:1.19.0
```

第一次拉取要预留磁盘和时间。

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=kasm-blender-docker-deploy)。

## Docker Compose 部署

**6901** 会直接进入 Blender。先把示例密码换成强密码。不要把这个端口暴露到公网；需要从外网访问时，只放行可信来源 IP。

工作目录：Linux **`/www/wwwroot/kasm-blender`**。macOS 用 **`~/docker/kasm-blender`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `home/` | `/home/kasm-user` | 家目录，保存 `.blend` 和 Blender 配置 |

容器内用户固定为 **uid 1000**。目录属主要设成 `1000:1000`，与你登录宿主机时的用户 id 是否为 1000 无关。

`home/` 在第一次启动前保持为空。启动脚本发现家目录里没有 `.bashrc` 时，会把默认配置复制进去。如果事先放了一个空的 `.bashrc`，脚本会认为配置已经存在，不再复制，Blender 的启动文件可能缺失。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/kasm-blender/home
sudo chown -R 1000:1000 /www/wwwroot/kasm-blender
cd /www/wwwroot/kasm-blender
```

macOS：

```bash
mkdir -p ~/docker/kasm-blender/home
sudo chown -R 1000:1000 ~/docker/kasm-blender
cd ~/docker/kasm-blender
```

### 2. 写入 compose.yaml

把 `ChangeMe_StrongPass` 换成强密码。浏览器登录密码就是这个值。不写 `VNC_PW` 时，镜像自带密码是 `vncpassword`。

```bash
cd /www/wwwroot/kasm-blender
cat > compose.yaml <<'EOF'
services:
  kasm-blender:
    image: docker.xuanyuan.run/kasmweb/blender:1.19.0
    container_name: kasm-blender
    restart: unless-stopped
    shm_size: "512m"
    environment:
      VNC_PW: "ChangeMe_StrongPass"
      TZ: Asia/Shanghai
      # VNC_RESOLUTION: "1920x1080"
      # APP_ARGS: ""
    volumes:
      - ./home:/home/kasm-user
    ports:
      - "6901:6901"
EOF
```

| 配置 | 说明 |
|------|------|
| `image` | `1.19.0` |
| `shm_size` | 共享内存 **512m**。本次雕刻可以正常进行 |
| `VNC_PW` | `kasm_user` 的登录密码 |
| `TZ` | `Asia/Shanghai`。镜像默认是 `Etc/UTC` |
| `VNC_RESOLUTION` | 保持注释时为 **1280x720**。要加大视口就去掉 `#`，再执行 `docker compose up -d` |
| `APP_ARGS` | 保持注释。要给 Blender 追加启动参数时再写，然后执行 `docker compose up -d` |
| `./home` | 家目录，含 `.blend` 和偏好 |
| `6901:6901` | 宿主机 **6901** → 容器 HTTPS **6901** |

### 3. 启动

```bash
cd /www/wwwroot/kasm-blender
docker compose up -d
docker compose ps
docker compose logs --tail 80 kasm-blender
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network kasm-blender_default Created
 ✔ Container kasm-blender       Started

NAME           IMAGE                                        COMMAND                  SERVICE        CREATED          STATUS         PORTS
kasm-blender   docker.xuanyuan.run/kasmweb/blender:1.19.0   "/dockerstartup/kasm…"   kasm-blender   13 seconds ago   Up 7 seconds   4901/tcp, 5901/tcp, 0.0.0.0:6901->6901/tcp, [::]:6901->6901/tcp
```

**4901** 和 **5901** 出现在 `PORTS` 里，但没有映射到宿主机。浏览器只用 **6901**。

`docker compose logs --tail 80` 中间有一行很长的证书字符，尾部停在 `Starting KasmVNC`。空的 `home/` 会先复制默认配置。日志关键行：

```text
Profile Sync Directory Does Not Exist. No Sync will occur
Copying default profile to home directory
------------------ EXECUTE COMMAND ------------------
Executing command: '/dockerstartup/vnc_startup.sh /dockerstartup/kasm_startup.sh --wait'
2026-11-30T05:41:13Z DEBUG (vnc_startup.sh): Starting KasmVNC
Creating default config /home/kasm-user/.vnc/kasmvnc.yaml
```

`Profile Sync Directory Does Not Exist` 表示没有启用 Kasm 的配置同步。下一行会把默认家目录复制进来，不代表启动失败。看到 **Up** 和 **Starting KasmVNC** 后打开浏览器。此时家目录里已有 `.bashrc`、`Desktop/blender.desktop`，以及 `Downloads`、`Uploads`。

家目录里已经有 `.bashrc` 时，启动脚本打印 `Profile already exists. Will not copy default contents`，不再覆盖已有文件。日志后半段的编码信息和断开提示见「常见问题」。

## 浏览器首次使用

浏览器访问：

```text
https://服务器IP:6901
```

把 `服务器IP` 换成宿主机地址。本机检查用 `https://127.0.0.1:6901`。地址必须是 HTTPS。服务以 `-sslOnly` 启动，HTTP 打不开。

证书不受信任时，继续访问这个地址，再用下面的账号登录：

| 字段 | 值 |
|------|-----|
| 用户名 | `kasm_user` |
| 密码 | Compose 里的 `VNC_PW` |

### 1. 看 Quick Setup

登录后先看到英文 Quick Setup。窗口标题是 `(Unsaved) - Blender 5.2.2 LTS`，启动画面右上角也是 **5.2.2 LTS**。画面后面是默认立方体。Language 为 English (US)，Theme 为 Blender Dark，Keymap 为 Blender，Mouse Select 为 Left。

这一屏左侧的 KasmVNC 菜单是展开的，条目为「按键」「剪贴板」「全屏」「展示」「游戏光标模式」「设置」「中断连接」。

![Kasm Blender 首次启动：Quick Setup 显示 Blender 5.2.2 LTS，左侧 KasmVNC 菜单展开](https://img.xuanyuan.cloud/docker/blog/kasm_blender/kasm_blender-1.webp)

### 2. 选择简体中文

点 Language，选择「简体中文」。这一行的英文是 Chinese (Simplified)。选中时，Quick Setup 的按钮仍是 Continue。

![Kasm Blender 语言列表：Language 展开，高亮简体中文](https://img.xuanyuan.cloud/docker/blog/kasm_blender/kasm_blender-2.webp)

### 3. 点 Continue，确认中文启动画面

点 Continue。下一屏的菜单和启动画面变为中文，窗口标题仍是 `(Unsaved) - Blender 5.2.2 LTS`。菜单为「文件」「编辑」「渲染」「窗口」「帮助」。启动画面左侧「新建文件」有「常规」「三维动画」「雕刻」「画笔」「VFX」「视频编辑」，右侧是「入门」，下面还有「打开」和「恢复最近的一次会话」。底部蓝色提示是「已保存偏好设置」。

同一时刻日志里有：

```text
Writing user preferences: "/home/kasm-user/.config/blender/5.2/config/userpref.blend"
已保存偏好设置
```

![Kasm Blender 中文启动画面：新建文件与入门，底部提示已保存偏好设置，标题仍为 Unsaved](https://img.xuanyuan.cloud/docker/blog/kasm_blender/kasm_blender-3.webp)

### 4. 进入雕刻

点「新建文件」下的「雕刻」。场景物体是 Quad Sphere，顶栏为雕刻模式，笔刷是 Paint Hard，尺寸 **100 px**，强度 **1.000**。视口里可以划出一笔。窗口标题变为 `* (未保存) - Blender 5.2.2 LTS`。右侧渲染引擎是 EEVEE，视口采样 **16**，渲染采样 **64**。

![Kasm Blender 雕刻：Quad Sphere，笔刷 Paint Hard，标题为未保存的 Blender 5.2.2 LTS](https://img.xuanyuan.cloud/docker/blog/kasm_blender/kasm_blender-4.webp)

标题里的「未保存」表示这一笔还没写成文件。存到 `/home/kasm-user`，也就是宿主机的 `home/`。存到别的路径时，删除容器后文件会一起消失。传文件时直接读写这个目录。

## 备选：docker run

没有 Compose 时用下面的命令。目录、端口、密码和镜像与上文相同。Compose 已经在跑时，先在工作目录执行 `docker compose down`，避免容器名和 **6901** 冲突。

```bash
sudo mkdir -p /www/wwwroot/kasm-blender/home
sudo chown -R 1000:1000 /www/wwwroot/kasm-blender

docker run -d 
  --name kasm-blender 
  --restart unless-stopped 
  --shm-size=512m 
  -e VNC_PW=ChangeMe_StrongPass 
  -e TZ=Asia/Shanghai 
  -p 6901:6901 
  -v /www/wwwroot/kasm-blender/home:/home/kasm-user 
  docker.xuanyuan.run/kasmweb/blender:1.19.0
```

把 `ChangeMe_StrongPass` 换成与 Compose 相同的强密码。查看状态：

```bash
docker ps --filter name=kasm-blender
docker logs --tail 80 kasm-blender
```

官方文档里的一次性试用不挂家目录，并带 `--rm`。容器退出后，里面新建的文件会消失：

```bash
docker run --rm -it 
  --shm-size=512m 
  -p 6901:6901 
  -e VNC_PW=ChangeMe_StrongPass 
  docker.xuanyuan.run/kasmweb/blender:1.19.0
```

要留下工程时，用上面的常驻命令，不要用这条 `--rm` 命令。

## 常见问题

**Q1：为什么访问地址是 6901？**

容器内的网页入口是 HTTPS **6901**。`docker compose ps` 里还能看到 **4901** 和 **5901**，那两项没有发布到宿主机，浏览器不用它们。

**Q2：6901 已被占用怎么办？**

只改端口左侧，例如 `"16901:6901"`，容器内仍然是 **6901**。然后执行：

```bash
cd /www/wwwroot/kasm-blender
docker compose up -d
```

浏览器改为 `https://服务器IP:16901`。

**Q3：用户名和密码是什么？**

用户名是 **`kasm_user`**。密码是 Compose 里的 **`VNC_PW`**。没有设置 `VNC_PW` 时，镜像默认密码是 `vncpassword`。修改密码后执行 `docker compose up -d`。容器启动时会按当前 `VNC_PW` 重新写入密码。

**Q4：页面提示证书不受信任？**

证书是容器生成的自签证书，浏览器会拦截。确认地址是 `https://服务器IP:6901` 后，在证书提示里继续访问。不要改成 HTTP。

**Q5：浏览器打不开？**

先看容器是否为 Up，日志里是否有 `Starting KasmVNC`：

```bash
cd /www/wwwroot/kasm-blender
docker compose ps
docker compose logs --tail 80 kasm-blender
```

确认映射是 `6901:6901`，防火墙放行宿主机 **6901**，地址使用 HTTPS 和宿主机 IP。

**Q6：Blender 窗口闪退或视口异常？**

先看 Compose 里的 `shm_size` 是不是 **`512m`**。本次用这个值打开了启动画面，并完成了一次雕刻。视口仍然退出时，把 `shm_size` 调大，例如 `"1g"`，再执行 `docker compose up -d`，并查看宿主机剩余内存。

**Q7：登录后没有 Blender，家目录几乎是空的？**

先看 `home/` 里是否已经有 `.bashrc`。有这个文件时，启动脚本不会复制默认配置。确认没有要保留的工程后，清空 `home/`，再执行：

```bash
cd /www/wwwroot/kasm-blender
docker compose up -d
```

日志里应出现 `Copying default profile to home directory`。

**Q8：停掉容器后工程还在吗？**

`docker compose stop` 或 `docker compose down` 不会删除宿主机的 `home/`。工程保存在 `/home/kasm-user` 时还在。保存在其他路径，或使用了 `--rm` 且没有挂载家目录时，文件会随容器消失。

**Q9：和 Kasm Desktop 怎么选？**

只要 Blender，用本文的 `kasmweb/blender`。需要带任务栏的 XFCE、Chrome 和 Firefox，用 [Kasm Desktop](https://xuanyuan.cloud/blog/kasm-desktop-docker-deploy?xy_from=kasm-blender-docker-deploy)。两者登录方式相同，都是 `kasm_user` 加 `VNC_PW`，浏览器端口都是 **6901**。不必两个同时占用 **6901**。

**Q10：上传、下载和声音不可用？**

Kasm 的独立部署说明写明：音频、上传、下载和麦克风要在 [Kasm Workspaces](https://docs.kasm.com/docs/tutorials/install) 里才完整。传 `.blend` 时直接读写宿主机的 `home/`。

**Q11：能用显卡吗？**

这次没有把显卡传进容器。日志后半段是 x265 编码，雕刻仍然可以操作。镜像只在同时提供 `KASM_EGL_CARD` 和 `KASM_RENDERD`，并且当前用户拥有这两台设备时，才用 VirtualGL 启动 Blender。

**Q12：日志里有 `set_mempolicy` 和 `bridge->relay: timeout`？**

`set_mempolicy: Operation not permitted` 夹在 x265 编码信息中间。这次启动画面和雕刻都可用。`bridge->relay: timeout` 出现在 `User kasm_user left` 之后，断开原因是 Clean disconnection，来源是 `kasm_user@192.168.1.21`。浏览器里 Blender 已经打开时，这两类输出可以先不管。

**Q13：Docker Hub 示例是 1.18.0，为什么本文用 1.19.0？**

`1.19.0` 是更新的固定发行标签。Docker Hub 页面上的独立部署示例仍写着 `1.18.0`。滚动标签和 `develop` 不要写进 Compose。

**Q14：ARM 或苹果芯片能跑吗？**

这个镜像的标签只有 **linux/amd64**。ARM 机器不能拉取 `1.19.0`。

**Q15：如何升级？**

先备份 `home/`。把 Compose 和 `docker pull` 中的标签改成目标版本，再执行：

```bash
cd /www/wwwroot/kasm-blender
docker compose pull
docker compose up -d
```

升级前看 [标签列表](https://xuanyuan.cloud/r/kasmweb/blender/tags?xy_from=kasm-blender-docker-deploy)。异常时把标签改回 `1.19.0`，再执行 `docker compose up -d`。

**Q16：如何停止？**

还要保留工程时，不要删除 `home/`：

```bash
cd /www/wwwroot/kasm-blender
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/kasm-blender
```

**Q17：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=kasm-blender-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=kasm-blender-docker-deploy) 处理。其他问题见 [常见问题](https://xuanyuan.cloud/faq?xy_from=kasm-blender-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/kasmweb/blender:1.19.0

cd /www/wwwroot/kasm-blender
docker compose up -d
docker compose ps
docker compose logs --tail 80 kasm-blender
docker compose down
```

没有 Compose 时用「备选：docker run」里的常驻命令。浏览器入口是 `https://服务器IP:6901`。用户名是 `kasm_user`，密码是 `VNC_PW`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [kasmweb/blender 中文镜像页](https://xuanyuan.cloud/zh/r/kasmweb/blender?xy_from=kasm-blender-docker-deploy) | [https://xuanyuan.cloud/zh/r/kasmweb/blender](https://xuanyuan.cloud/zh/r/kasmweb/blender?xy_from=kasm-blender-docker-deploy) |
| [kasmweb/blender 镜像页](https://xuanyuan.cloud/r/kasmweb/blender?xy_from=kasm-blender-docker-deploy) | [https://xuanyuan.cloud/r/kasmweb/blender](https://xuanyuan.cloud/r/kasmweb/blender?xy_from=kasm-blender-docker-deploy) |
| [kasmweb/blender 标签列表](https://xuanyuan.cloud/r/kasmweb/blender/tags?xy_from=kasm-blender-docker-deploy) | [https://xuanyuan.cloud/r/kasmweb/blender/tags](https://xuanyuan.cloud/r/kasmweb/blender/tags?xy_from=kasm-blender-docker-deploy) |
| [Docker Hub · kasmweb/blender](https://hub.docker.com/r/kasmweb/blender) | [https://hub.docker.com/r/kasmweb/blender](https://hub.docker.com/r/kasmweb/blender) |
| [GitHub · kasmtech/workspaces-images](https://github.com/kasmtech/workspaces-images) | [https://github.com/kasmtech/workspaces-images](https://github.com/kasmtech/workspaces-images) |
| [GitHub · KasmVNC](https://github.com/kasmtech/KasmVNC) | [https://github.com/kasmtech/KasmVNC](https://github.com/kasmtech/KasmVNC) |
| [Kasm Workspaces 1.19.0 Release Notes](https://docs.kasm.com/docs/reference/release-notes/1.19.0) | [https://docs.kasm.com/docs/reference/release-notes/1.19.0](https://docs.kasm.com/docs/reference/release-notes/1.19.0) |
| [Kasm Workspaces 安装说明](https://docs.kasm.com/docs/tutorials/install) | [https://docs.kasm.com/docs/tutorials/install](https://docs.kasm.com/docs/tutorials/install) |
| [Blender 官网](https://www.blender.org/) | [https://www.blender.org/](https://www.blender.org/) |
| [Kasm Desktop 部署教程](https://xuanyuan.cloud/blog/kasm-desktop-docker-deploy?xy_from=kasm-blender-docker-deploy) | [https://xuanyuan.cloud/blog/kasm-desktop-docker-deploy](https://xuanyuan.cloud/blog/kasm-desktop-docker-deploy?xy_from=kasm-blender-docker-deploy) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=kasm-blender-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=kasm-blender-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/kasm-blender-docker-deploy?xy_from=kasm-blender-docker-deploy)

*本文基于 [kasmweb/blender:1.19.0](https://xuanyuan.cloud/zh/r/kasmweb/blender?xy_from=kasm-blender-docker-deploy)，实测 Blender **5.2.2 LTS**，镜像标签 **1.19.0**，容器基础系统 **Ubuntu Jammy**，测试平台 **Ubuntu 24.04** Linux。*


