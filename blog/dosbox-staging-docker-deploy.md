# Docker 部署 DOSBox Staging：轻松搭建浏览器复古 DOS 游戏平台

![Docker 部署 DOSBox Staging：轻松搭建浏览器复古 DOS 游戏平台](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging.webp)

*分类: Docker部署教程 | 标签: DOSBox Staging,linuxserver/dosbox-staging,Docker,轩辕镜像,DOS 模拟器,复古游戏,私有化部署,部署教程 | 发布时间: 2026-12-21 11:36:25*

> DOSBox Staging 是一款面向复古游戏与 DOS 软件用户的开源 MS-DOS 模拟器，旨在现代系统上还原 DOS 运行环境，并通过 CRT 显示效果、声卡仿真与目录挂载让老程序重新跑起来。本文将介绍如何通过 Docker Compose 快速部署 linuxserver/dosbox-staging，搭建可在浏览器里访问的 DOS 游戏平台，帮助你把游戏文件集中保存在服务器或 NAS 上，适合家庭局域网及个人复古游戏收藏等场景。

## DOSBox Staging 是什么

DOSBox Staging 是 DOSBox 的现代延续，一款免费开源的 MS-DOS 模拟器，用来在现代系统上模拟 MS-DOS 环境、运行 DOS 软件，尤其是老游戏。

与早期 DOSBox 相比，DOSBox Staging 在画面、声卡仿真、MIDI 合成和易用性上做了较多改进，项目仍在持续更新。LinuxServer.io 把它和一套可以流到浏览器的轻量桌面（Selkies）打包成 `linuxserver/dosbox-staging` 镜像，容器启动后，用浏览器打开页面就能进入 DOSBox 的 DOS 提示符。

## DOSBox Staging 能做什么

- **运行 DOS 游戏和软件**：在现代系统上模拟 MS-DOS 环境，不需要老式 PC 硬件。
- **还原老显示效果**：提供 CRT 着色器、宽高比校正、整数缩放与自定义 shader，会按画面分辨率选择默认效果。
- **仿真经典声卡**：支持 PC Speaker、AdLib / OPL、Roland MT-32 与 SC-55、Gravis UltraSound 等声卡，以及 FluidSynth MIDI 合成。
- **把目录或镜像挂成 DOS 盘**：可以把文件夹、软盘或光盘镜像挂成 C:、D: 等盘符，也支持按游戏分目录的自动挂载结构。
- **在浏览器里访问**：LinuxServer.io 的镜像通过 Selkies 把桌面流到浏览器，支持拖拽上传、剪贴板同步与最多 4 个游戏手柄。

## 为什么要使用 DOSBox Staging

DOS 游戏和工具要在新电脑上运行，绕不开模拟器。本机装一套，要自己配挂载目录、声卡和画面；换一台电脑还要再来一次。服务器或 NAS 常常没有图形桌面，桌面版模拟器也没法直接打开，游戏文件只能继续散在各台电脑里。

这个容器把模拟器、桌面和网页客户端放在一起。镜像默认把 C: 指向数据卷里的 `Desktop` 目录，游戏文件放进宿主机目录即可；配置文件也在同一个数据卷里，容器重建后仍然保留。它适合想把 DOS 游戏集中放在一台机器上、在局域网里用浏览器打开的人。如果只在一台电脑上本地玩，官方桌面版更轻便，不必额外运行容器。

## 使用 Docker 部署 DOSBox Staging

Docker 能把 DOSBox Staging 和它依赖的桌面流式服务一起启动，宿主机不需要单独配置 X11、VNC 或安装桌面环境。开始之前，准备好 Docker 运行环境，以及你有权使用的 DOS 游戏或程序文件。

接下来用 Docker Compose 配置数据目录、端口与共享内存，启动容器；再在浏览器里打开桌面，把游戏文件放进 C: 对应的目录，并让 DOSBox 重新扫描。

## 环境要求

本文使用 **`linuxserver/dosbox-staging:0.83.1`** 版本实测。该标签于 2026-12-18 构建，对应 DOSBox Staging **0.83.1**（2026-11-14 发布）。

| 项目     | 建议                                                                                                                                              |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 系统     | Linux（正文命令按 bash）。macOS 把 `/www/wwwroot/dosbox-staging` 换成 `~/docker/dosbox-staging`。Windows 安装 Docker Desktop 后，在 Git Bash 或 WSL 中执行下文 bash 命令 |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                                                                                            |
| 架构     | **仅 linux/amd64**。LinuxServer 文档标注 arm64 不可用；ARM 服务器与 Apple Silicon 上没有原生镜像                                                                     |
| 磁盘     | 镜像约 566 MB（标签页记录 amd64 为 565,597,644 字节）；另为解压后的镜像与游戏文件预留空间                                                                                      |
| 内存     | 建议 ≥ 2 GB，并把共享内存设为 `1gb`                                                                                                                        |
| 端口     | 宿主机 **13001** → 容器 **3001**（HTTPS，浏览器直连）；宿主机 **13300** → 容器 **3000**（HTTP，仅作反向代理上游）                                                             |
| 工作目录   | `/www/wwwroot/dosbox-staging`                                                                                                                   |
| 数据目录   | `./config` → `/config`：容器内用户主目录，保存 DOSBox 配置、桌面目录与游戏文件                                                                                          |
| 账号     | 默认没有登录验证；界面内含带无密码 `sudo` 的终端                                                                                                                    |

```text
浏览器
  ├─ 宿主机 13001 → 容器 3001   HTTPS（自签证书），浏览器直接访问
  └─ 宿主机 13300 → 容器 3000   HTTP，仅作反向代理上游
            │
            ▼
  ./config → /config   容器内用户主目录
                         ├─ Desktop/                             DOSBox 的 C: 盘
                         └─ .config/dosbox/dosbox-staging.conf   DOSBox 配置
```

容器默认没有认证，Web 界面里还有带无密码 `sudo` 的终端。只把它放在信任的局域网，或者按「安全提醒」放到带认证的反向代理之后。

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=dosbox-staging-docker-deploy)。

Windows 与 macOS 从 [Docker Desktop](https://www.docker.com/products/docker-desktop/) 安装，安装后启动 Docker Desktop。下文的 `cat > compose.yaml <<'EOF'` 是 bash 写法，PowerShell 不能直接粘贴这一段，请改用 Git Bash、WSL，或在 Linux 上执行。

## 标签怎么选

[标签列表](https://xuanyuan.cloud/r/linuxserver/dosbox-staging/tags?xy_from=dosbox-staging-docker-deploy) 里，`0.83.1`、`version-v0.83.1` 与 `v0.83.1-ls55` 指向 2026-12-18 的同一份构建，`latest` 当前也指向它。标签页列出的镜像都只有 amd64 架构。

本文的命令统一写 **`0.83.1`**，不把 `latest` 写入命令：`latest` 会随上游构建变动，具体版本号才能在重装时复现同一套界面与行为。各标签的区别见下表。

| 标签                              | 说明                                                 | 是否写入本文命令 |
| ------------------------------- | -------------------------------------------------- | -------- |
| **`0.83.1`**                    | 应用版本 0.83.1，2026-12-18 构建，amd64                    | **是**    |
| `version-v0.83.1`               | 与 `0.83.1` 同一份镜像的另一种写法                             | 否        |
| `v0.83.1-ls51` ～ `v0.83.1-ls55` | 应用版本 0.83.1 的 LinuxServer 构建迭代，ls55 与 `0.83.1` 同摘要 | 否        |
| `0.83.0` / `version-v0.83.0`    | 2026-11-13 构建的上一应用版本                               | 否        |
| `latest`                        | 浮动标签，当前指向 2026-12-18 构建，随上游更新                      | 否        |

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=dosbox-staging-docker-deploy) 加速拉取：

```bash
docker pull docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1
```

Ubuntu 24.04 实测：

```text
0.83.1: Pulling from linuxserver/dosbox-staging
2dda1326a52b: Pull complete
21c109160122: Pull complete
ab33ed7d7df3: Pull complete
fb0c588d73d5: Pull complete
8eb9195ac8d0: Pull complete
ec27fe8a0f05: Pull complete
699d74ab9e0a: Pull complete
1202676348d0: Pull complete
032683f5fce0: Pull complete
bc04789928ae: Pull complete
ca7fdde0b1dc: Pull complete
44136fa355b3: Download complete
5aa0f53f745e: Download complete
a75d86d8f7ca: Download complete
Digest: sha256:648430f3520a1d1c17150110b1dd5313efa2c00552f9f25fd667bf729c956618
Status: Downloaded newer image for docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1
docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1
```

拉取完成后继续下一节的 Compose 配置。


## Docker Compose 部署

| 平台                          | 工作目录                                                                  |
| --------------------------- | --------------------------------------------------------------------- |
| **Linux**（正文默认）             | `/www/wwwroot/dosbox-staging`                                         |
| **macOS**                   | **`~/docker/dosbox-staging`**                                         |
| **Windows（Docker Desktop）** | 如 `C:dockerdosbox-staging`（Git Bash 中写作 `/c/docker/dosbox-staging`） |

宿主机不占用 **3000**。容器内 **3000** 是 HTTP，只给反向代理；浏览器直连走 HTTPS **3001**，本文分别映到宿主机 **13300** 与 **13001**。

Selkies 的网页桌面需要较大的共享内存，`shm_size` 设为 **1gb**，过小容易黑屏或断流。`PUID`、`PGID` 与宿主机运行用户一致，避免 `config` 目录的权限问题；先用 `id` 查看本机 uid 和 gid，下文示例是 `1000`，不一致就换成你的值。

1. 确认宿主机 **13001**、**13300** 没有被占用：

```bash
ss -tlnp | grep -E ':13001|:13300' || true
```

没有输出说明两个端口都空着。有输出时，把后面 Compose 里对应行的左侧端口改成空闲端口，访问时改用新的宿主机端口。

2. 创建目录，并把所有权交给 `1000:1000`。容器默认以这个用户读写 `config/`。

```bash
sudo mkdir -p /www/wwwroot/dosbox-staging/config
sudo chown -R 1000:1000 /www/wwwroot/dosbox-staging
cd /www/wwwroot/dosbox-staging
```

`id` 输出里的 uid 不是 1000 时，把这里的 `1000:1000` 换成 `你的uid:你的gid`，并同步修改 Compose 里的 `PUID`、`PGID`。macOS 使用：

```bash
mkdir -p ~/docker/dosbox-staging/config
cd ~/docker/dosbox-staging
```

同名容器还在时，先删掉容器再启动 Compose（不会删除 `config/` 数据）：

```bash
docker rm -f dosbox-staging
```

3. 写入 `compose.yaml`：

```bash
cat > compose.yaml <<'EOF'
name: dosbox-staging

services:
  dosbox-staging:
    image: docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1
    container_name: dosbox-staging
    restart: unless-stopped
    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: "Asia/Shanghai"
      # 可选：开启 HTTP Basic 认证（仅适合可信内网）
      # CUSTOM_USER: "admin"
      # PASSWORD: "请改成强密码"
      # 可选：关闭自动 GPU 检测
      # AUTO_GPU: "false"
    ports:
      - "13300:3000"   # HTTP，仅作反向代理上游
      - "13001:3001"   # HTTPS，浏览器直接访问
    volumes:
      - ./config:/config
    shm_size: "1gb"
EOF
```

| 项                          | 说明                                                     |
| -------------------------- | ------------------------------------------------------ |
| `13300:3000`               | 宿主机 **13300** → 容器 **3000**。HTTP，只给反向代理；浏览器不要直接打开它     |
| `13001:3001`               | 宿主机 **13001** → 容器 **3001**。浏览器用 HTTPS 打开，首次会看到自签名证书提示 |
| `./config:/config`         | 配置、桌面目录与游戏文件都持久化在这里                                    |
| `shm_size: "1gb"`          | Selkies 网页桌面所需的共享内存                                    |
| `PUID` / `PGID`            | 与 `/www/wwwroot/dosbox-staging/config` 的属主一致           |
| `CUSTOM_USER` / `PASSWORD` | 取消注释后启用 HTTP Basic 认证，仅适合受信内网                          |

4. 启动容器：

```bash
docker compose up -d
```

5. 查看状态与日志：

```bash
docker compose ps
docker compose logs --tail 80 dosbox-staging
```

Ubuntu 24.04 实测，`up -d` 后容器保持运行：

```text
[+] up 2/2
 ✔ Network dosbox-staging_default Created
 ✔ Container dosbox-staging       Started
```

```text
NAME             IMAGE                                                   COMMAND   SERVICE          CREATED         STATUS         PORTS
dosbox-staging   docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1   "/init"   dosbox-staging   7 seconds ago   Up 5 seconds   0.0.0.0:13300->3000/tcp, [::]:13300->3000/tcp, 0.0.0.0:13001->3001/tcp, [::]:13001->3001/tcp
```

日志关键行（节选）：

```text
dosbox-staging  | [migrations] started
dosbox-staging  | [migrations] no migrations found
dosbox-staging  | User UID:    1000
dosbox-staging  | User GID:    1000
dosbox-staging  | [custom-init] No custom files found, skipping...
dosbox-staging  | [ls.io-init] done.
dosbox-staging  | [selkies-session] the session's session bus at unix:path=/config/.XDG/bus
dosbox-staging  | [selkies-session] pulseaudio serves the session's audio
dosbox-staging  | GPU: none here
dosbox-staging  | [pixelflux] No hardware encoder on render node 0 (nvenc): Could not load CUDA library (libcuda.so.1): dlopen failed
dosbox-staging  | [Wayland] Renderer: software (Pixman), no render node.
dosbox-staging  | [Wayland] View 1 created over output 0: 1920x1080 @ (0, 0).
dosbox-staging  | [selkies-session] desktop bash /defaults/startwm_wayland.sh on wayland-0
```

等 `docker compose ps` 的 `STATUS` 一列出现 `Up`（实测为 `Up 5 seconds`）、`PORTS` 一列出现 `13001->3001/tcp` 与 `13300->3000/tcp`，并且日志里看到 `[ls.io-init] done.`、`View 1 created` 与 `startwm_wayland.sh` 后，再打开浏览器。没有 GPU 的机器会在日志里看到 `GPU: none here` 和 `[pixelflux] No hardware encoder...` 警告，说明会话走了软件渲染与软件编码，不影响进入桌面。容器启动后马上退出或反复重启时，先看 `docker compose logs --tail 80 dosbox-staging` 末尾的报错：提示端口冲突时，按常见问题里端口占用的做法改宿主机端口；出现权限错误时，检查 `config` 目录属主是否与 `PUID`、`PGID` 一致。

## 浏览器访问与首次初始化

用 HTTPS 打开 `https://服务器IP:13001`。容器自带自签名证书，浏览器第一次会提示连接不安全；在 Chrome 或 Edge 里选「高级」，再选「继续访问」。用 `http://服务器IP:13300` 直连时页面会提示需要安全连接，那个端口只留给反向代理。

```text
https://服务器IP:13001  →  Selkies 网页桌面  →  DOSBox Staging 全屏会话
```

进入后，桌面会自动启动 DOSBox Staging：镜像的 autostart 脚本在 xterm 中运行 `/opt/dosbox/dosbox`。`/config/.config/dosbox/dosbox-staging.conf` 不存在时，首次启动会写入一份默认配置，开启全屏、把纹理渲染器设为 `software`，并在 `[autoexec]` 中把 C: 挂到用户主目录的 `Desktop` 目录：

```ini
[sdl]
fullscreen=true
output=texture
texture_renderer=software
[autoexec]
@ECHO OFF
MOUNT C /config/Desktop
C:
ECHO Drag and Drop files to run them
ECHO Your current location is /config/Desktop
ECHO Use the command RESCAN to read new files
```

随后 DOSBox 会先显示一个蓝底欢迎框，标题是 `Welcome to DOSBox Staging 0.83.1`，里面提示 `GUIDE` 查看入门指南、`MANUAL` 查看用户手册，`Ctrl+F11` / `Ctrl+F12` 调整模拟 CPU 速度，`Ctrl+F1` 打开键位映射。欢迎框下方依次输出 `Local directory /config/Desktop/ mounted as C drive`、`Drag and Drop files to run them`、`Your current location is /config/Desktop`、`Use the command RESCAN to read new files`，最后停在 `C:>` 提示符。此时 C: 就是 `/config/Desktop`。输入 `DIR` 回车可查看当前目录；全新部署时这里没有游戏文件，只有空目录。

![DOSBox Staging 0.83.1 首次启动画面：蓝底欢迎框下方显示 /config/Desktop 已挂载为 C 盘，停在 C:> 提示符](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-1.webp)

## Selkies 侧边栏

网页桌面左侧可以展开 Selkies 面板。它控制的是远程会话本身（画面、声音、剪贴板、文件等），和 DOSBox 的内部设置是两套东西。常用的是三处：

- **文件**：浏览会话的 `~/Desktop`，也就是 `/config/Desktop`，点文件可下载；上传按钮或把文件拖进会话窗口，文件同样落到这里。
- **剪贴板**：在本机和会话之间同步文字，可以把命令直接粘进 xterm 的 shell。
- **手柄**：接入浏览器识别到的手柄（最多 4 个），在会话中作为标准游戏手柄设备使用。

画面模糊或卡顿时，先在侧边栏的屏幕、视频设置里调界面缩放、编码质量，再检查查看器与容器之间的网络。

## 放入游戏并运行

游戏文件放到 `/config/Desktop` 后，在 DOSBox 里执行 `RESCAN` 就能在 C: 盘看到。放进来的方式有两种，选一种即可。

### 方式一：从浏览器拖入

把有权使用的 DOS 游戏文件拖到会话窗口，或通过 Selkies 侧边栏的「文件」上传。压缩包可以在本机解压后上传文件夹，也可以直接上传压缩包。文件默认落在会话的 `~/Desktop`，在这里就是 `/config/Desktop`，也就是 DOSBox 的 C: 盘。上传完成后，页面右下角会出现 `runen.zip 上传成功` 之类的提示。

![DOSBox Staging 上传 runen.zip 后：右下角提示上传成功，执行 ls 仍显示 No files or subdirectories to display](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-2.webp)

刚传完文件时，DOSBox 还没有重新扫描挂载目录，直接执行 `ls` 会提示 `No files or subdirectories to display.`，`DIR` 也看不到新文件。回到 DOS 提示符先输入 `RESCAN`，出现 `Drive re-scanned.` 后再输入 `DIR`，就能看到刚上传的文件。

![DOSBox Staging 执行 rescan 后：显示 Drive re-scanned.，dir 列出刚上传的 RUNEN ZIP，大小 1,159,963 字节](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-3.webp)

继续上传一个目录里的文件时，右下角会逐个提示，例如 `runen/RUNWEB.BAT 上传成功`。

![DOSBox Staging 继续上传 runen 目录文件：右下角提示 runen/RUNWEB.BAT 上传成功](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-4.webp)

再次执行 `RESCAN` 和 `DIR`，C: 下出现 `RUNEN` 目录和 `RUNEN.ZIP`。带子目录的游戏先用 `CD 目录名` 进入，再用 `CD ..` 返回上一级。

![DOSBox Staging 再次 rescan 后 dir：C: 下同时出现 RUNEN 目录与 RUNEN ZIP，共 1 个文件、1 个目录](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-5.webp)

进入目录后用 `DIR` 查看文件。示例里的 `RUNEN` 目录先看到 `RUNE.EXE`，输入 `RUNE.EXE` 运行：

```text
CD RUNEN
DIR
RUNE.EXE
```

只输入文件名、不带扩展名也可以（DOS 会依次找同名的 COM、EXE、BAT），例如 `RUNE`。

有些老游戏的 `.EXE` 是自解压包。示例里在 `C:RUNEN>` 执行 `RUNE.EXE` 后，屏幕出现 `LHa's SFX 2.13S (c) Yoshi, 1991`，并逐行列出解出的文件（`RUNEN.COM`、`START.BAT`、`ANLEIT.EXE` 等），解压结束就回到 `C:RUNEN>` 提示符，没有出现游戏画面。

![DOSBox Staging 在 C:RUNEN 执行 dir 与 rune.exe：列出 CT-VOICE.DRV、INSTALL.BAT、RUNE.EXE、RUNEN.BAT、RUNWEB.BAT，随后显示 LHa's SFX 2.13S 并开始解压](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-6.webp)

![DOSBox Staging 中 RUNE.EXE 自解压文件列表：列出 V32.MAC、ALIEN.DAC、SHOW.EXE、BESTELL.EXE 等，结束后回到 C:RUNEN> 提示符](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-7.webp)

这不是运行失败：`RUNE.EXE` 只是把文件解到当前目录，游戏本体还没启动。解压结束后先执行 `DIR` 确认新解出的文件，再用 `TYPE RUNEN.BAT`、`TYPE START.BAT` 查看批处理内容，最后输入 `RUNEN` 启动。实测依次执行：

```text
DIR
TYPE RUNEN.BAT
TYPE START.BAT
RUNEN
```

执行后游戏正常启动：4:3 的游戏画面居中，左右留黑边，底部是带状态条与长剑图标的状态栏。

![DOSBox Staging 运行 DOS 游戏画面：红色天空与石质平台，角色站在路牌旁，底部状态栏有状态条与长剑](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-8.webp)

![DOSBox Staging 中游戏运行画面：角色沿平台向右移动，画面左右保持黑边](https://img.xuanyuan.cloud/docker/blog/dosbox-staging/dosbox-staging-9.webp)

### 方式二：从宿主机拷入

把游戏解压到宿主机的 `/www/wwwroot/dosbox-staging/config/Desktop/`，再把所有权交回 `1000:1000`，DOSBox 才能正常读取：

```bash
sudo chown -R 1000:1000 /www/wwwroot/dosbox-staging/config/Desktop
```

随后在 DOSBox 里执行 `RESCAN` 和 `DIR`。如果 `DIR` 还是看不到文件，执行 `docker compose restart` 让容器重新启动，再回到浏览器确认。

### 文件名与版权

DOS 只认 8.3 文件名（最多 8 个字符的文件名，加 3 个字符扩展名）。宿主机目录里的长文件名，DOSBox Staging 会转换为 8.3 形式；运行前以 `DIR` 里显示的短名为准。

放进容器的游戏必须是合法来源：免费发行的 DOS 游戏、你自己购买并保存的原始拷贝，或你自己编写的程序。本文不提供商业游戏的下载地址；DOSBox Staging 官方的 Getting Started 指南里有可以直接用来练习的示例游戏。


## 配置 DOSBox Staging（可选）

配置文件在宿主机 `/www/wwwroot/dosbox-staging/config/.config/dosbox/dosbox-staging.conf`，容器内对应 `/config/.config/dosbox/dosbox-staging.conf`。下面的示例只改它的 `[autoexec]`。

例如再挂一个游戏目录，把 `/config/games` 作为 D 盘：

```bash
sudo mkdir -p /www/wwwroot/dosbox-staging/config/games
sudo chown -R 1000:1000 /www/wwwroot/dosbox-staging/config/games
```

`games` 已经在 `config` 挂载之内，不需要改 `compose.yaml` 的 `volumes`。在配置文件的 `[autoexec]` 末尾追加一行并保存：

```ini
MOUNT D /config/games
```

然后重启容器，autostart 会带着新配置重新启动 DOSBox：

```bash
cd /www/wwwroot/dosbox-staging
docker compose restart
```

重新打开页面后，在 DOS 提示符输入 `D:` 切到新挂载的 D 盘，再 `DIR` 就能看到 `/config/games` 里的文件。

修改 `[sdl]` 下的 `fullscreen`、`output`、`texture_renderer` 前先留意：这三项是镜像为远程桌面预先写入的，没有明确需要时保持原样。其它画面、声音选项（CRT 着色器、混音器、声卡类型等）可以按 DOSBox Staging 官方手册修改。改完后在宿主机执行 `docker compose restart`，或在 DOSBox 里执行 `EXIT` 回到 xterm 的 shell 后重新运行 `/opt/dosbox/dosbox`。

全屏的 DOSBox 会占满画面。想在桌面里做别的操作时，先在 DOS 提示符输入 `EXIT` 回到 xterm；关掉 xterm 就是 openbox 桌面，桌面右键菜单里有 `DOSBox Staging` 和 `xterm` 两项，可以再次启动。

## 可选设置

### 局域网访问与 HTTP Basic 认证

默认打开页面即可操作。想在家庭局域网里多一道门槛，把 `compose.yaml` 里 `CUSTOM_USER` 和 `PASSWORD` 两行取消注释，改成自己的账号和强密码，再执行 `docker compose up -d`。这层 HTTP Basic 认证只适合受信内网。

### GPU 加速视频编码

DOSBox 的 CPU 与显卡模拟由 CPU 执行，GPU 只参与 Selkies 的视频流编码。有 Intel 或 AMD 显卡时，可以在 `compose.yaml` 的服务下加：

```yaml
    devices:
      - /dev/dri:/dev/dri
```

Selkies 会自动检测并使用；不需要时删掉这两行即可。NVIDIA 显卡需要宿主机安装 580 或更新版本的驱动，具体按 Selkies 的 GPU 文档配置。

### 会话语言

需要中文区域设置时，在 `environment:` 中加入：

```yaml
      LC_ALL: "zh_CN.UTF-8"
```

DOSBox 的 DOS 字符集与键盘布局是另一套设置，按 DOSBox Staging 手册的 Localisation 章节修改。

### 反向代理

要放到公网时，把反向代理指向 HTTP 端口 **13300**（容器 3000），由反向代理终止 TLS 并加上认证。反向代理需要转发 WebSocket 升级请求，并把读写超时调长；Selkies 官方文档给出了 Nginx 示例和注意事项，见延伸阅读里的 Reverse Proxy 条目。

## 安全提醒

- 默认没有认证；Web 界面里有带无密码 `sudo` 的终端，任何能打开 `https://服务器IP:13001` 的人都可以在容器内取得 root 权限。
- 不要把 **13001** 直接暴露到公网。只在局域网使用时，用防火墙限制来源 IP；必须公网访问时，放到带认证的反向代理后面。
- Selkies 的共享链接默认不带额外认证，拿到链接就等同于拿到会话控制权；不需要共享时，按 Selkies 安全文档停用相关开关。
- 这个容器不需要 `--privileged`，也不需要挂载 Docker 套接字，不要在部署时顺手加上。

## 备选：docker run

没有 Compose 时用这一节，目录、端口与镜像和上面相同。Compose 已经在运行时，先到工作目录执行 `docker compose down`，避免容器名与端口冲突。

```bash
docker rm -f dosbox-staging
docker run -d 
  --name=dosbox-staging 
  --restart unless-stopped 
  -e PUID=1000 
  -e PGID=1000 
  -e TZ=Asia/Shanghai 
  -p 13300:3000 
  -p 13001:3001 
  -v /www/wwwroot/dosbox-staging/config:/config 
  --shm-size="1gb" 
  docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1
```

macOS 把 `/www/wwwroot/dosbox-staging/config` 换成 `~/docker/dosbox-staging/config`，并先按「Docker Compose 部署」建好目录。

查看状态：

```bash
docker ps --filter name=dosbox-staging
docker logs --tail 80 dosbox-staging
```

然后打开 `https://服务器IP:13001`。停止并删除容器（保留 `config/` 里的数据）：

```bash
docker stop dosbox-staging && docker rm dosbox-staging
```

## 升级、停止与数据

升级时把 `compose.yaml` 中的 `0.83.1` 换成更新的版本号，然后拉取并重建：

```bash
cd /www/wwwroot/dosbox-staging
docker compose pull
docker compose up -d
```

`./config` 里的配置和游戏文件会保留。跨大版本升级前先看 DOSBox Staging 的 release notes，配置项可能随版本调整。

只停止容器、保留数据：

```bash
docker compose down
```

确认不再需要这些数据时，再删除整个工作目录，配置和游戏文件会一起消失：

```bash
rm -rf /www/wwwroot/dosbox-staging
```

macOS 的路径换成 `~/docker/dosbox-staging`。

## 常见问题

**Q1：页面打不开，或提示证书不受信任？**

容器自带自签名证书，打开 `https://服务器IP:13001` 时浏览器会先警告；选「高级」→「继续访问」即可。不要用 `http://服务器IP:13300` 作为日常入口，它只给反向代理使用，直连时页面会提示需要安全连接。

**Q2：为什么访问地址是 13001，不是 3001？**

容器内 HTTPS 是 **3001**、HTTP 是 **3000**。本文把 HTTPS 映到宿主机 **13001**、HTTP 映到 **13300**；宿主机 **3000** 常被本机前端开发占用，**3001** 也常被其它服务占用，所以两边都换了端口。浏览器访问用 `https://服务器IP:13001`，反向代理指向 `http://服务器IP:13300`。

**Q3：启动后容器马上退出或反复重启？**

|  |  |  |
| --- | --- | --- |
先看 `docker compose logs --tail 80 dosbox-staging` 末尾的报错，再检查两处：宿主机 13001、13300 是否被别的程序占用（`ss -tlnp | grep -E ':13001|:13300'`）；`/www/wwwroot/dosbox-staging/config` 的属主是否与 `PUID`、`PGID` 一致。

**Q4：打开页面后黑屏？**

确认 Compose 里保留了 `shm_size: "1gb"`，宿主机内存充足，浏览器使用支持 WebCodecs 的现代浏览器。仍黑屏时看容器日志，并对照 Selkies 的 Troubleshooting 文档。

**Q5：上传了游戏，DOSBox 里看不到？**

上传默认落在 `/config/Desktop`，也就是 C: 盘。先在 DOSBox 里输入 `RESCAN`，再 `DIR`。从宿主机拷入的，确认文件在 `config/Desktop` 下，并执行过 `sudo chown -R 1000:1000 /www/wwwroot/dosbox-staging/config/Desktop`。如果文件确实在目录里而 DOSBox 仍看不到，再执行 `docker compose restart`。

**Q6：改了 `dosbox-staging.conf` 不生效？**

确认改的是 `/www/wwwroot/dosbox-staging/config/.config/dosbox/dosbox-staging.conf`。改完执行 `docker compose restart`，或在 DOSBox 中 `EXIT` 回到 xterm 后重新运行 `/opt/dosbox/dosbox`。这份文件只在首次启动时自动生成，之后镜像不会覆盖它。

**Q7：文件名在 DOS 里变成 8.3 短名？**

DOS 的文件名限制是 8 个字符名加 3 个字符扩展名，长文件名会被转换。用 `DIR` 查看实际短名，按短名运行；把游戏目录与文件名改短也能减少困惑。

**Q8：容器支持 ARM 或 Apple Silicon 吗？**

不支持原生运行。镜像标签页只列出 amd64，LinuxServer 文档标注 arm64 不可用。ARM 服务器与 Apple Silicon 只能尝试以 amd64 模拟方式运行，不在官方支持范围内；需要 x86-64 主机。

**Q9：游戏从哪里获得？**

只使用你有权使用的文件：免费发行的 DOS 游戏、自购原始拷贝的备份，或自己编写的程序。官方 Getting Started 指南提供了适合练手的示例游戏；商业游戏请通过合法渠道购买。本文不提供游戏下载地址。

**Q10：带光盘或软盘镜像的游戏怎么运行？**

把镜像文件放到 C: 可见的目录，参考官方 Storage 手册，用 `MOUNT` 把镜像挂成盘符（DOSBox Staging 0.83 用 `MOUNT` 处理目录与镜像，`IMGMOUNT` 仍可作为别名使用）。多张镜像的换盘热键也写在那份手册里。

**Q11：和本机安装 DOSBox Staging 桌面版怎么选？**

|      | linuxserver/dosbox-staging（本文） | 官方桌面版       |
| ---- | ------------------------------ | ----------- |
| 入口   | 浏览器，HTTPS                      | 本机应用窗口      |
| 游戏文件 | 服务器或 NAS 的 `config/Desktop`    | 本机目录        |
| 适合   | 多设备浏览器访问、集中存放                  | 单机本地游玩、延迟更低 |

只在一台电脑上长时间玩，用官方桌面版；想把收藏集中放在服务器或 NAS、从不同设备打开，用本文这个容器。

**Q12：端口被占用怎么办？**

只改 `compose.yaml` 左侧的宿主机端口，例如把 `"13001:3001"` 改成 `"13101:3001"`，再执行 `docker compose up -d`。访问地址同步改成 `https://服务器IP:13101`；不要改右侧的容器端口。

**Q13：运行 `.EXE` 后只刷出一屏文件名，没有进入游戏？**

部分 DOS 游戏的 `.EXE` 是自解压包，运行后出现 `LHa's SFX` 之类的提示，把文件解到当前目录后回到提示符，这是解压完成，不是 DOSBox 或容器故障。用 `DIR` 查看新解出的文件，再用 `TYPE` 看批处理内容，然后运行对应的启动命令。本文示例在 `C:RUNEN>` 依次执行 `DIR`、`TYPE RUNEN.BAT`、`TYPE START.BAT`、`RUNEN` 后进入游戏画面。

## 命令速查

```bash
docker pull docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1

cd /www/wwwroot/dosbox-staging
# macOS：cd ~/docker/dosbox-staging
docker compose up -d
docker compose ps
docker compose logs --tail 80 dosbox-staging
docker compose down
```

浏览器打开 `https://服务器IP:13001`。游戏文件放在 `/www/wwwroot/dosbox-staging/config/Desktop`，在 DOS 提示符执行 `RESCAN` 后再运行。

备选：

```bash
docker run -d --name=dosbox-staging 
  --restart unless-stopped 
  -e PUID=1000 -e PGID=1000 -e TZ=Asia/Shanghai 
  -p 13300:3000 -p 13001:3001 
  -v /www/wwwroot/dosbox-staging/config:/config 
  --shm-size="1gb" 
  docker.xuanyuan.run/linuxserver/dosbox-staging:0.83.1
```


## 延伸阅读

| 资源                                                                                                                               | 链接                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [linuxserver/dosbox-staging 镜像页](https://xuanyuan.cloud/zh/r/linuxserver/dosbox-staging?xy_from=dosbox-staging-docker-deploy)    | [https://xuanyuan.cloud/zh/r/linuxserver/dosbox-staging](https://xuanyuan.cloud/zh/r/linuxserver/dosbox-staging?xy_from=dosbox-staging-docker-deploy)     |
| [linuxserver/dosbox-staging 概览](https://xuanyuan.cloud/r/linuxserver/dosbox-staging?xy_from=dosbox-staging-docker-deploy)        | [https://xuanyuan.cloud/r/linuxserver/dosbox-staging](https://xuanyuan.cloud/r/linuxserver/dosbox-staging?xy_from=dosbox-staging-docker-deploy)           |
| [linuxserver/dosbox-staging 标签列表](https://xuanyuan.cloud/r/linuxserver/dosbox-staging/tags?xy_from=dosbox-staging-docker-deploy) | [https://xuanyuan.cloud/r/linuxserver/dosbox-staging/tags](https://xuanyuan.cloud/r/linuxserver/dosbox-staging/tags?xy_from=dosbox-staging-docker-deploy) |
| [LinuxServer 镜像文档 · dosbox-staging](https://docs.linuxserver.io/images/docker-dosbox-staging/)                                   | <https://docs.linuxserver.io/images/docker-dosbox-staging/>                                                                                               |
| [GitHub · linuxserver/docker-dosbox-staging](https://github.com/linuxserver/docker-dosbox-staging)                               | <https://github.com/linuxserver/docker-dosbox-staging>                                                                                                    |
| [GitHub · dosbox-staging/dosbox-staging](https://github.com/dosbox-staging/dosbox-staging)                                       | <https://github.com/dosbox-staging/dosbox-staging>                                                                                                        |
| [DOSBox Staging 官网](https://www.dosbox-staging.org/)                                                                             | <https://www.dosbox-staging.org/>                                                                                                                         |
| [DOSBox Staging 0.83 手册 · Getting Started](https://www.dosbox-staging.org/0.83/getting-started/)                                 | <https://www.dosbox-staging.org/0.83/getting-started/>                                                                                                    |
| [DOSBox Staging 0.83 手册 · Storage（MOUNT 与 RESCAN）](https://www.dosbox-staging.org/0.83/manual/using-dosbox-staging/storage/)     | <https://www.dosbox-staging.org/0.83/manual/using-dosbox-staging/storage/>                                                                                |
| [DOSBox Staging 0.83 手册 · DOS 命令](https://www.dosbox-staging.org/0.83/manual/using-dosbox-staging/commands/)                     | <https://www.dosbox-staging.org/0.83/manual/using-dosbox-staging/commands/>                                                                               |
| [Docker Hub · linuxserver/dosbox-staging](https://hub.docker.com/r/linuxserver/dosbox-staging)                                   | <https://hub.docker.com/r/linuxserver/dosbox-staging>                                                                                                     |
| [Selkies 文档 · Web Client](https://docs.linuxserver.io/selkies/user-guide/web-client/)                                            | <https://docs.linuxserver.io/selkies/user-guide/web-client/>                                                                                              |
| [Selkies 文档 · Reverse Proxy](https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/)                                      | <https://docs.linuxserver.io/selkies/user-guide/reverse-proxy/>                                                                                           |
| [Selkies 文档 · Security and Hardening](https://docs.linuxserver.io/selkies/user-guide/security/)                                  | <https://docs.linuxserver.io/selkies/user-guide/security/>                                                                                                |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=dosbox-staging-docker-deploy)                                                    | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=dosbox-staging-docker-deploy)                                                         |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/dosbox-staging-docker-deploy?xy_from=dosbox-staging-docker-deploy)

*本文基于 [linuxserver/dosbox-staging:0.83.1](https://xuanyuan.cloud/zh/r/linuxserver/dosbox-staging?xy_from=dosbox-staging-docker-deploy)，以 **0.83.1** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


