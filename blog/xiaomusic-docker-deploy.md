# Docker 部署 XiaoMusic：轻松搭建小爱音箱音乐服务

![Docker 部署 XiaoMusic：轻松搭建小爱音箱音乐服务](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic.webp)

*分类: Docker部署教程 | 标签: XiaoMusic,hanxi/xiaomusic,Docker,轩辕镜像,小爱音箱,本地音乐,私有化部署,部署教程 | 发布时间: 2026-12-13 17:07:53*

> XiaoMusic 是一款面向小爱音箱用户的开源音乐服务，旨在把本机曲库交给音箱用语音播放，并通过网页后台管理账号、设备和歌单。本文将介绍如何通过 Docker Compose 部署 XiaoMusic，搭建家里的小爱音箱音乐服务，帮助已经有小爱音箱的人用语音点播本地音乐，适合家用 NAS 及内网小主机等场景。

## XiaoMusic 是什么

XiaoMusic 是 hanxi 开源的小爱音箱音乐服务，镜像坐标是 `hanxi/xiaomusic`。它在你自己的机器上提供网页后台和音频地址，小爱音箱按语音口令播放你挂载进来的音乐。

与小爱音箱自带的在线曲库不同，这里播放的是你挂载进来的文件。作者从 v0.6.0 起停止更新，目前最后一版是 v0.6.1。家里已有小爱音箱的，可以按本文部署这一版。

## XiaoMusic 能做什么

- **语音点播本地歌曲**：对小爱说「播放本地歌曲」加歌名，播放挂载目录里的文件。
- **按文件夹当歌单**：音乐目录下的子目录就是歌单，说「播放歌单」加目录名即可切换。
- **切换播放方式**：上一首、下一首、单曲循环、全部循环、随机播放和停止。
- **勾选音箱**：在网页设置里保存小米账号后，勾选同一账号下要控制的音箱。
- **收藏当前歌曲**：播放过程中说「加入收藏」或「取消收藏」。

## 为什么要使用 XiaoMusic

小爱音箱默认播放它自己的在线内容。硬盘、NAS 里已经存好的 mp3、flac，对着音箱喊歌名往往出不来。

XiaoMusic 用语音口令播放这些文件，歌单按文件夹区分，在网页里勾选音箱。适合家里已经有小爱音箱、曲库放在 NAS 或小主机上的人。只把你有权播放的音频放进音乐目录。

## 使用 Docker 部署 XiaoMusic

Docker 镜像里已经带好网页和播放服务，宿主机准备 Docker 即可。部署前准备音乐目录和配置目录，并让音箱能访问这台机器。

接下来用 Docker Compose 写入端口和目录，启动服务，再在网页里填写小米账号并勾选音箱。

## 环境要求

本文使用 **`hanxi/xiaomusic:v0.6.1`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。默认主题标题旁的版本是 **0.6.1**，Tailwind 主题顶栏是 **v0.6.1**。该标签对应 GitHub Release [v0.6.1](https://github.com/hanxi/xiaomusic/releases/tag/v0.6.1)（2026-06-09）。

容器内 HTTP 监听 **8090**。宿主机映射 **58090**。音箱按宿主机端口拉音频，因此设置 `XIAOMUSIC_PUBLIC_PORT=58090`。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/xiaomusic`）；macOS 换成 `~/docker/xiaomusic` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64**、**linux/arm/v7** |
| 磁盘 | Docker Hub 压缩体积：amd64 约 **135 MB**，arm64 约 **130 MB**，arm/v7 约 **503 MB**；另加整份曲库。缓存和下载写在音乐目录里 |
| 端口 | **58090→8090**（网页与音箱拉流） |
| 工作目录 | `/www/wwwroot/xiaomusic` |
| 数据 | `./music` → `/app/music`；`./conf` → `/app/conf` |
| 网络 | 音箱能访问宿主机 **58090**；容器能访问小米账号服务，否则列不出设备 |
| 账号 | 在网页填写小米账号和密码；默认不启用网页登录密码 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=xiaomusic-docker-deploy)。

## 标签怎么选

新安装使用 **`v0.6.1`**。`latest` 和 `main` 不写入 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`v0.6.1`** | 最后一版正式发行，2026-06-09 | **是** |
| `v0.6.0` | 说明停止更新的前一版 | 否 |
| `v0.5.8` 及更早 | 更早发行版 | 否 |
| `latest` | 浮动标签；2026-12-13 与 `v0.6.1` 相同，之后仍可能改指向 | 否 |
| `main` | 测试构建，索引摘要与 `v0.6.1` 不同 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/hanxi/xiaomusic/tags?xy_from=xiaomusic-docker-deploy)。发布说明见 [v0.6.1](https://github.com/hanxi/xiaomusic/releases/tag/v0.6.1)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=xiaomusic-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1
```

Ubuntu 24.04 上拉取完成：

```text
v0.6.1: Pulling from hanxi/xiaomusic
7daaed2c77b1: Pull complete
f2804d334ab6: Pull complete
51baa48ee069: Pull complete
6a0ac1617861: Pull complete
d283295e9be8: Pull complete
bafef4f1a46c: Pull complete
67fac59b03d9: Pull complete
a78e6dce9f8f: Pull complete
673e505ce8e6: Pull complete
b612068b79ea: Pull complete
ffe5e153acbf: Pull complete
20d48be5ad69: Pull complete
a8c45e668ccc: Pull complete
09041a45bb21: Pull complete
97f1e103f334: Pull complete
1e96111f737b: Pull complete
36662592386b: Download complete
Digest: sha256:c1428acebba9b3b05f947d727e5325de8b7483eb83b1e159bf8dfbd652b5eddf
Status: Downloaded newer image for docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1
docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=xiaomusic-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/xiaomusic`**。macOS 用 **`~/docker/xiaomusic`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `music/` | `/app/music` | 音乐文件。子目录名是歌单名。缓存、下载和临时文件默认也写在这里 |
| `conf/` | `/app/conf` | 配置。小米账号保存后写在这个目录，需要可写 |

容器内路径 `/app/music`、`/app/conf` 保持不变。曲库不在 `music/` 时，把宿主机路径改成绝对路径。音乐目录需要可写，缓存和下载会写进这个目录。

`conf/` 里生成配置之后，再改环境变量不会盖过网页里保存的值。第一次启动前写好 `XIAOMUSIC_PUBLIC_PORT`。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/xiaomusic/music /www/wwwroot/xiaomusic/conf
cd /www/wwwroot/xiaomusic
```

macOS：

```bash
mkdir -p ~/docker/xiaomusic/music ~/docker/xiaomusic/conf
cd ~/docker/xiaomusic
```

### 2. 写入 compose.yaml

`58090:8090` 表示宿主机 **58090** 对应容器内 **8090**。容器内 **8090** 保持不变。`XIAOMUSIC_PUBLIC_PORT` 写成宿主机端口 **58090**。这个值如果仍是 **8090**，网页能打开，音箱会去拉一个没有映射出来的端口。

```bash
cd /www/wwwroot/xiaomusic
cat > compose.yaml <<'EOF'
services:
  xiaomusic:
    image: docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1
    container_name: xiaomusic
    restart: unless-stopped
    ports:
      - "58090:8090"
    environment:
      XIAOMUSIC_PUBLIC_PORT: "58090"
    volumes:
      - ./music:/app/music
      - ./conf:/app/conf
EOF
```

### 3. 启动

```bash
cd /www/wwwroot/xiaomusic
docker compose up -d
docker compose ps
docker compose logs --tail 80 xiaomusic
```

Ubuntu 24.04 上启动完成：

```text
[+] up 2/2
 ✔ Network xiaomusic_default Created  1.9s
 ✔ Container xiaomusic       Started  7.9s
```

```text
NAME        IMAGE                                        COMMAND                  SERVICE     CREATED          STATUS         PORTS
xiaomusic   docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1   "/app/.venv/bin/pyth…"   xiaomusic   10 seconds ago   Up 5 seconds   0.0.0.0:58090->8090/tcp, [::]:58090->8090/tcp
```

`docker compose logs --tail 80 xiaomusic` 本次没有输出。`docker compose ps` 显示容器 Up，端口 **58090→8090**。浏览器打开 `http://服务器IP:58090`。

## 网页设置与点播

音箱和这台机器要在同一局域网，音箱能访问宿主机的 **58090**。用来登录的小米账号不要绑定摄像头。账号和密码会写入 `conf/`。

换主题时回到首页再点对应按钮。已经进入播放器时，重新打开 `http://服务器IP:58090`，或点页面上的首页图标。

### 1. 打开首页并选择主题

浏览器访问 `http://服务器IP:58090`。点「默认主题」进入播放器。页顶横幅写着项目停止维护，并建议改用 Songloft，部署见 [Songloft 部署教程](https://xuanyuan.cloud/blog/songloft-docker-deploy?xy_from=xiaomusic-docker-deploy)。

![XiaoMusic 首页：点默认主题进入播放器，顶栏可转去 Songloft](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-1.webp)

### 2. 核对默认主题的版本

标题是「小爱音箱播放器」，旁边版本是 **0.6.1**。本次「选择播放设备」只有「本机」，「选择播放列表」是「全部 (0)」，当前播放为「无」。

「本机」是网页自己播放，不是小爱音箱。列表为 0，是因为 `music/` 里还没有文件。

![XiaoMusic 默认主题：版本 0.6.1，设备只有本机，播放列表为全部 0 首](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-2.webp)

### 3. 保存小米账号和端口

设备下拉里只有「本机」时，音箱还不会出声。点页面下方的「设置」。带 `*` 的项要填。填小米账号和密码，点「自动填 IP 和端口」。填出来的地址若是 `127.0.0.1` 或 `172.17` 开头，改成这台机器的局域网 IP，端口保持 **58090**。滚到最下面点「保存」。

### 4. 勾选音箱

刷新设置页。勾选要控制的小爱音箱，再点「保存」。保存账号之后，设备列表里才会出现音箱。

官方列出的可播设备包括小爱音箱、小爱音箱 Play、小爱音箱 Pro、Xiaomi Sound，以及多款触屏版。完整型号见 [hanxi/xiaomusic](https://github.com/hanxi/xiaomusic)。

### 5. 用 Tailwind 再看一次版本

回到首页，点「Tailwind」。顶栏版本是 **v0.6.1**。页面提示「已切换到 dark 主题」后，左侧歌单计数仍是 0，和默认主题一致。

![XiaoMusic Tailwind 主题：顶栏版本 v0.6.1，切到 dark 后歌单仍为 0](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-3.webp)

### 6. 看 Pure 主题的操作说明

回到首页，点「Pure主题」。第一次进入会盖住一层操作说明。按说明打开左侧「播放列表」，用顶部分类切换全部、收藏、下载，双击曲目即可在当前设备播放，底部按钮用来切播放模式、上一首和下一首。

这层说明上的曲目数量不能当成 `music/` 里的文件数。同一套空目录在默认主题、Tailwind、SoundScape 里显示为 0 首或「暂无歌曲」。

![XiaoMusic Pure 主题：按操作说明切换分类并播放，曲目数量以播放列表为准](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-4.webp)

### 7. 用 SoundScape 查看空曲库

回到首页，点「SoundScape」。左侧选歌单，顶部可以搜索。本次「最近新增」为 0，中间显示「暂无歌曲」。

![XiaoMusic SoundScape 主题：左侧选最近新增，空曲库显示暂无歌曲](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-5.webp)

### 8. 放入音乐并点播

在宿主机 `music/` 下按子目录放文件。子目录名就是歌单名。支持 mp3、flac、wav、ape、ogg、m4a。名为 `tmp` 和 `@eaDir` 的目录会被跳过。

```text
music/
  周杰伦/
    晴天.mp3
  其他/
    a.flac
```

文件放好后，点默认主题里「选择播放列表」右侧的刷新按钮，或对音箱说「刷新列表」。然后说「播放歌单周杰伦」，或「播放本地歌曲晴天」。

「播放歌曲」后面加歌名时，服务可能按歌名去在线获取音频。只播放本机文件时，用「播放本地歌曲」。也可以在设置里关闭下载，配置项是 `disable_download`。

| 说法 | 作用 |
|------|------|
| 播放本地歌曲 + 歌名 | 播放音乐目录里的文件 |
| 播放歌单 + 目录名 | 播放对应子目录 |
| 上一首 / 下一首 | 切歌 |
| 单曲循环 / 全部循环 / 随机播放 | 切换播放方式 |
| 加入收藏 / 取消收藏 | 改收藏歌单 |
| 关机 / 暂停 / 停止播放 | 停止 |

### 9. 配置在线搜索

默认主题里点「在线搜索」。页角 **v1.13** 是这个搜索页的版本。先点「后台配置」，配好 MusicFree 插件或 LX Server，再输入关键词点「搜索」。只搜索和播放你有权使用的音频。

![XiaoMusic 在线音乐搜索：先点后台配置，再按关键词搜索](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-6.webp)

### 10. 打开手机主题

回到首页，点「iWebPlayer」。说明页标题是 **v1.7.6**，里面写了锁屏和耳机线控。看完点「我知道了」。主题仓库见 [iWebPlayer](https://github.com/birdstudy-nj/iWebPlayer)。

![XiaoMusic iWebPlayer：阅读 v1.7.6 的播放说明后点我知道了](https://img.xuanyuan.cloud/docker/blog/xiaomusic/xiaomusic-7.webp)

## 安全提醒

网页默认不校验访问密码（`disable_httpauth` 为 true）。服务只在内网开放 **58090** 时，可以保持这个默认值。

要从公网访问时，在网页设置里开启密码登录：把 `disable_httpauth` 设为 false，并填写 `httpauth_username` 与 `httpauth_password`。密码写长一些。公共场所的 Wi-Fi 下不要打开这个后台。同一小米账号不要绑定摄像头。`conf/` 里有账号信息，备份时限制目录权限。

## 备选：docker run

没有 Compose 时用下面的命令。目录、端口和镜像与上文相同。Compose 已经在跑时，先在工作目录执行 `docker compose down`，避免容器名和 **58090** 冲突。

```bash
sudo mkdir -p /www/wwwroot/xiaomusic/music /www/wwwroot/xiaomusic/conf

docker run -d 
  --name xiaomusic 
  --restart unless-stopped 
  -p 58090:8090 
  -e XIAOMUSIC_PUBLIC_PORT=58090 
  -v /www/wwwroot/xiaomusic/music:/app/music 
  -v /www/wwwroot/xiaomusic/conf:/app/conf 
  docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1
```

查看状态：

```bash
docker ps --filter name=xiaomusic
docker logs --tail 80 xiaomusic
```

日常使用用上一节的 Compose。

## 升级与停止

当前最后一版正式标签就是 **`v0.6.1`**。以后若上游重新发布，先备份 `conf/`，把 Compose 和 `docker pull` 里的标签改成目标版本，再执行：

```bash
cd /www/wwwroot/xiaomusic
docker compose pull
docker compose up -d
```

升级前看 [标签列表](https://xuanyuan.cloud/r/hanxi/xiaomusic/tags?xy_from=xiaomusic-docker-deploy) 与对应 Release。`conf/` 里已有配置时，环境变量不会盖过网页里保存的端口和 IP，要改就在网页里改。

还要保留曲库和配置时，不要删除 `music/` 与 `conf/`：

```bash
cd /www/wwwroot/xiaomusic
docker compose down
```

## 常见问题

**Q1：为什么网页是 58090，容器里却是 8090？**

容器监听 **8090**。本文按上游示例把宿主机端口设为 **58090**。`XIAOMUSIC_PUBLIC_PORT` 与宿主机端口相同，音箱才拉得到音频。

**Q2：58090 已被占用怎么办？**

映射左侧和 `XIAOMUSIC_PUBLIC_PORT` 改成同一个空闲端口，容器内仍是 **8090**。例如改成 **15809** 时，两处都写 **15809**，浏览器改为 `http://服务器IP:15809`。`conf/` 里已经保存过配置时，还要在网页里把外网端口改成同一个值，再执行：

```bash
cd /www/wwwroot/xiaomusic
docker compose up -d
```

**Q3：网页能打开，音箱没有声音？**

先看三处是否一致：映射左侧、`XIAOMUSIC_PUBLIC_PORT`、网页里的外网端口。地址写成音箱能访问的局域网 IP。`127.0.0.1` 和 `172.17` 开头的容器网段，音箱访问不到。确认 `music/` 里有对应文件，并且说的是「播放本地歌曲」或「播放歌单」。防火墙需要放行音箱访问宿主机的这个端口。

**Q4：改了环境变量，重启后没有生效？**

`conf/` 里已经有配置文件时，网页保存的值优先。到网页里改 IP 和端口，再保存。

**Q5：只想播本地文件，不想在线获取？**

用口令「播放本地歌曲」。也可以在网页设置里关闭下载，配置项是 `disable_download`。

**Q6：flac 播不出来？**

L05B、L05C、LX06、L16A 不支持 flac。其它型号若也播不了，在设置里打开「转换为 MP3」和「型号兼容模式」。说明见 [issue 153](https://github.com/hanxi/xiaomusic/issues/153)。

**Q7：日志里是权限错误？**

`music/` 和 `conf/` 需要容器进程可写。作者给出的做法是在 Compose 里加上 `user: "1000:1000"`，数字换成 `id -u` 和 `id -g`，再执行 `docker compose up -d`。

**Q8：这个项目还更新吗？**

首页顶栏写着停止维护。最后一版发行是 v0.6.1，本文按这一版部署。要继续获得更新的个人音乐服务，见 [Songloft 部署教程](https://xuanyuan.cloud/blog/songloft-docker-deploy?xy_from=xiaomusic-docker-deploy)。音箱方向还有 [Trackferry](https://github.com/madrays/trackferry) 与 [xiaoai-jukebox](https://github.com/ziyang89/xiaoai-jukebox)。

**Q9：停掉容器后歌还在吗？**

`docker compose down` 不会删除宿主机的 `music/` 与 `conf/`。文件在这两个目录里就还在。

**Q10：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=xiaomusic-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=xiaomusic-docker-deploy) 处理。其他见 [常见问题](https://xuanyuan.cloud/faq?xy_from=xiaomusic-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/hanxi/xiaomusic:v0.6.1

cd /www/wwwroot/xiaomusic
docker compose up -d
docker compose ps
docker compose logs --tail 80 xiaomusic
curl -I http://127.0.0.1:58090
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器入口是 `http://服务器IP:58090`。小米账号在网页里填写。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [hanxi/xiaomusic 镜像页](https://xuanyuan.cloud/r/hanxi/xiaomusic?xy_from=xiaomusic-docker-deploy) | [https://xuanyuan.cloud/r/hanxi/xiaomusic](https://xuanyuan.cloud/r/hanxi/xiaomusic?xy_from=xiaomusic-docker-deploy) |
| [hanxi/xiaomusic 中文镜像页](https://xuanyuan.cloud/zh/r/hanxi/xiaomusic?xy_from=xiaomusic-docker-deploy) | [https://xuanyuan.cloud/zh/r/hanxi/xiaomusic](https://xuanyuan.cloud/zh/r/hanxi/xiaomusic?xy_from=xiaomusic-docker-deploy) |
| [hanxi/xiaomusic 标签列表](https://xuanyuan.cloud/r/hanxi/xiaomusic/tags?xy_from=xiaomusic-docker-deploy) | [https://xuanyuan.cloud/r/hanxi/xiaomusic/tags](https://xuanyuan.cloud/r/hanxi/xiaomusic/tags?xy_from=xiaomusic-docker-deploy) |
| [Docker Hub · hanxi/xiaomusic](https://hub.docker.com/r/hanxi/xiaomusic) | [https://hub.docker.com/r/hanxi/xiaomusic](https://hub.docker.com/r/hanxi/xiaomusic) |
| [GitHub · hanxi/xiaomusic](https://github.com/hanxi/xiaomusic) | [https://github.com/hanxi/xiaomusic](https://github.com/hanxi/xiaomusic) |
| [Release v0.6.1](https://github.com/hanxi/xiaomusic/releases/tag/v0.6.1) | [https://github.com/hanxi/xiaomusic/releases/tag/v0.6.1](https://github.com/hanxi/xiaomusic/releases/tag/v0.6.1) |
| [官方文档站](https://xdocs.hanxi.cc/) | [https://xdocs.hanxi.cc/](https://xdocs.hanxi.cc/) |
| [Docker Compose 命令行安装](https://xdocs.hanxi.cc/issues/360.html) | [https://xdocs.hanxi.cc/issues/360.html](https://xdocs.hanxi.cc/issues/360.html) |
| [FAQ 问题集合](https://github.com/hanxi/xiaomusic/issues/99) | [https://github.com/hanxi/xiaomusic/issues/99](https://github.com/hanxi/xiaomusic/issues/99) |
| [Songloft 部署教程](https://xuanyuan.cloud/blog/songloft-docker-deploy?xy_from=xiaomusic-docker-deploy) | [https://xuanyuan.cloud/blog/songloft-docker-deploy](https://xuanyuan.cloud/blog/songloft-docker-deploy?xy_from=xiaomusic-docker-deploy) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=xiaomusic-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=xiaomusic-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/xiaomusic-docker-deploy?xy_from=xiaomusic-docker-deploy)

*本文基于 [hanxi/xiaomusic:v0.6.1](https://xuanyuan.cloud/zh/r/hanxi/xiaomusic?xy_from=xiaomusic-docker-deploy)，以 **v0.6.1** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


