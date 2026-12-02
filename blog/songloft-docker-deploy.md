# Docker 部署 Songloft：轻松搭建私有化音乐服务器

![Docker 部署 Songloft：轻松搭建私有化音乐服务器](https://img.xuanyuan.cloud/docker/blog/songloft/songloft.webp)

*分类: Docker部署教程 | 标签: Songloft,songloft/songloft,Docker,轩辕镜像,自托管音乐,音乐服务器,私有化部署,部署教程 | 发布时间: 2026-12-01 23:17:10*

> Songloft 是面向个人的开源自托管音乐服务器，用来扫描本机曲库，并在浏览器或客户端里播放。本文将介绍如何通过 Docker Compose 部署 Songloft，搭建私人音乐服务，帮助把合法拥有的音乐留在自己的机器上，适合家用 NAS、云服务器，以及希望用浏览器或手机随时听歌的场景。

## Songloft 是什么

Songloft 是面向个人用户的开源自托管音乐服务器，镜像坐标是 `songloft/songloft`。它扫描你挂载进来的音乐目录，提取封面和元数据，完整版还内置 Web 界面。项目自 v2.0 起由 MiMusic 更名而来，功能延续，只是换了品牌名。

Songloft 不附带商业曲库，只管理你自己合法拥有的音频和视频文件。精简版（`lite`）不含 Web 前端，需要搭配官方客户端；本文使用完整版。

## Songloft 能做什么

- **扫描本机曲库**：识别常见音频与视频格式，提取封面、歌词与元数据。
- **浏览器直接听**：完整版打开服务地址即可登录播放。
- **歌单与续播**：用标签组织歌曲和歌单，记住播放位置，适合有声书。
- **插件扩展**：在沙箱里运行 JS 插件，按需扩展能力。
- **多端接入**：可用官方 Flutter / Lynx 客户端、Kodi 插件等连接同一服务端。

## 为什么要使用 Songloft

买过的数字音乐和自转录的唱片，往往散落在硬盘上，换设备后不好统一听。

Songloft 把曲库和服务放在 NAS 或小主机上，浏览器或手机客户端都能连。适合已经在用 Docker、希望曲库留在本机的人。

## 使用 Docker 部署 Songloft

用 Docker 跑 Songloft，不必在宿主机单独编译二进制或配置前端。部署前准备好 Docker，并准备管理员密码、音乐目录和数据目录。

接下来用 Docker Compose 写入配置，启动服务，再在浏览器里登录并扫描曲库。

## 环境要求

本文使用 **`songloft/songloft:2.13.14`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。该标签对应 GitHub Release [v2.13.14](https://github.com/songloft-org/songloft/releases/tag/v2.13.14)。容器日志显示版本 **v2.13.14**、`Build Type: full`、平台 `linux-amd64`；「关于与更新」里后端版本同为 **v2.13.14**。镜像提供 **linux/amd64**、**linux/arm64**、**linux/arm/v7**。Docker Hub 上 amd64 压缩体积约 **40 MB**，arm64 约 **39 MB**，arm/v7 约 **36 MB**。`latest` 会随发版改指向，本文命令固定 `2.13.14`。

容器内 HTTP 听 **58091**。本文把宿主机 **58091** 映到容器 **58091**。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/songloft`）；macOS 换成 `~/docker/songloft` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64**、**linux/arm64**、**linux/arm/v7** |
| 磁盘 | 镜像约 **40 MB**，另加 `data/` 与整份音乐库 |
| 端口 | **58091→58091**（HTTP） |
| 工作目录 | `/www/wwwroot/songloft` |
| 数据 | `./music` → `/app/music`；`./data` → `/app/data` |
| 账号 | 由 `ADMIN_USERNAME` / `ADMIN_PASSWORD` 决定；未设置时默认 `admin` / `admin` |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=songloft-docker-deploy)。

## 标签怎么选

新安装使用完整版 **`2.13.14`**。不要把 `latest`、`dev`、`lite`、`2.13.14-lite` 写进 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`2.13.14`** | 完整版固定发行标签，含 Web 前端 | **是** |
| `2.13.14-lite` / `lite` | 精简版，无 Web 前端，需客户端 | 否 |
| `2.13.13` 及更早 | 更早完整版 | 否 |
| `latest` | 浮动到当前完整版稳定线 | 否 |
| `dev` / `dev-lite` | 开发构建 | 否 |

标签见 [标签列表](https://xuanyuan.cloud/r/songloft/songloft/tags?xy_from=songloft-docker-deploy)。发布说明见 [v2.13.14](https://github.com/songloft-org/songloft/releases/tag/v2.13.14)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=songloft-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/songloft/songloft:2.13.14
```

Ubuntu 24.04 上拉取完成：

```text
2.13.14: Pulling from songloft/songloft
55afa1ecc21d: Pull complete
89b59e2b4712: Pull complete
b0a0b2da9574: Pull complete
4a5fc59f88b7: Pull complete
7e780f466258: Pull complete
1e21f6d31fe2: Pull complete
6ca94d85a519: Pull complete
7494fc87643a: Pull complete
44136fa355b3: Download complete
d7e7e5cf26c4: Download complete
Digest: sha256:94dc5ef68edeaaeec1123aadaacb0580f4479c1b20d8c7f34182a55d9adda57c
Status: Downloaded newer image for docker.xuanyuan.run/songloft/songloft:2.13.14
docker.xuanyuan.run/songloft/songloft:2.13.14
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=songloft-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/songloft`**。macOS 用 **`~/docker/songloft`**。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `music/` | `/app/music` | 音乐与视频文件（扫描根目录） |
| `data/` | `/app/data` | 数据库、缓存、插件等持久化数据 |

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/songloft/music /www/wwwroot/songloft/data
sudo chown -R 1000:1000 /www/wwwroot/songloft
cd /www/wwwroot/songloft
```

`id` 不是 `1000` 时，把这里的数字和后面 Compose 里的 `PUID`、`PGID` 改成同一个用户。把要扫描的音频放进 `music/`，或把已有曲库路径在下一步改成你的绝对路径。macOS：

```bash
mkdir -p ~/docker/songloft/music ~/docker/songloft/data
cd ~/docker/songloft
```

### 2. 写入 compose.yaml

`58091:58091` 表示宿主机 **58091** 对应容器内 **58091**。把 `ChangeMe_StrongPass` 换成强密码后再启动；对外部署不要用默认的 `admin` / `admin`。`PUID` / `PGID` 让主进程以非 root 身份运行，挂载目录下新建文件不再归属 root；不需要时可删掉这两行。

```bash
cd /www/wwwroot/songloft
cat > compose.yaml <<'EOF'
services:
  songloft:
    image: docker.xuanyuan.run/songloft/songloft:2.13.14
    container_name: songloft
    restart: unless-stopped
    ports:
      - "58091:58091"
    volumes:
      - ./music:/app/music
      - ./data:/app/data
    environment:
      ADMIN_USERNAME: admin
      ADMIN_PASSWORD: ChangeMe_StrongPass
      LISTEN_PORT: "58091"
      PUID: "1000"
      PGID: "1000"
EOF
```

| 配置 | 说明 |
|------|------|
| `image` | 固定完整版 `2.13.14` |
| `58091:58091` | 宿主机 **58091** → 容器 HTTP **58091** |
| `./music` | 曲库；容器内路径为 `/app/music` |
| `./data` | 数据库与运行数据 |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | 管理员账号 |
| `LISTEN_PORT` | 容器内监听端口，须与右侧映射一致 |
| `PUID` / `PGID` | 可选；非 root 运行 |

若音乐本来就在别的路径（例如 NAS 上的 `/volume1/音乐`），把 `./music:/app/music` 改成 `/volume1/音乐:/app/music`。只给 NAS 面板共享权限、却不写 volumes，容器里仍然扫不到。

### 3. 启动

```bash
cd /www/wwwroot/songloft
docker compose up -d
docker compose ps
docker compose logs --tail 80 songloft
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network songloft_default Created
 ✔ Container songloft       Started

NAME       IMAGE                                           COMMAND                  SERVICE    CREATED          STATUS         PORTS
songloft   docker.xuanyuan.run/songloft/songloft:2.13.14   "/app/docker-entrypo…"   songloft   12 seconds ago   Up 7 seconds   0.0.0.0:58091->58091/tcp, [::]:58091->58091/tcp
```

日志会打印版本、`Build Type: full`，并按 `PUID`/`PGID` 以非 root 启动。首次启动会跑数据库迁移，成功后出现监听地址：

```text
Songloft Version: v2.13.14
Git Commit: a58fe65c366c2b7c220119c855327b1a1a47e835
Build Time: 2026-11-30_22:11:47
Build Type: full
------------------
✓ 二进制文件已复制到 /app/data/songloft

以非 root 用户运行：PUID=1000 PGID=1000

启动 Songloft...

goose: successfully migrated database to version: 49
数据库初始化成功 path=data/songloft.db
封面存储目录已创建 path=data/covers
音乐目录 path=music
封面存储路径 path=data/covers
监听端口已写入配置 port=58091
服务器平台已写入配置 platform=linux-amd64
加载预压缩静态资源 文件数=39 brotli=1.3MB gzip=1.9MB
HTTP 访问地址: http://localhost:58091/
服务器启动 version=v2.13.14 commit=a58fe65c366c2b7c220119c855327b1a1a47e835 build_time=2026-11-30_22:11:47 port=58091 base_path=""
```

`音乐目录 path=music` 对应容器内 `/app/music`，也就是宿主机的 `music/`。本机探测：

```bash
curl -I http://127.0.0.1:58091
```

Ubuntu 24.04 实测：

```text
HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 39249
Content-Type: text/html; charset=utf-8
Cross-Origin-Resource-Policy: cross-origin
Etag: "29142ae8"
Vary: Accept-Encoding
Date: Tue, 01 Dec 2026 14:57:02 GMT
```

看到 **Up**、`HTTP 访问地址` 和 **200 OK** 后打开浏览器。

## 浏览器首次使用

浏览器访问：

```text
http://服务器IP:58091
```

把 `服务器IP` 换成宿主机地址。本机检查用 `http://127.0.0.1:58091`。

### 1. 登录并进入首页

用 Compose 里的 `ADMIN_USERNAME` 与 `ADMIN_PASSWORD` 填写用户名和密码。勾选「我已阅读并同意《用户协议与隐私政策》」，再点「登录」。

![Songloft 登录页：标题为登录以继续，用户名为 admin](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-1.webp)

登录后进入首页。侧栏有「首页」「曲库」「设置」。空库时「我的歌单」「我的电台」都是 0 首，底部统计也是 0。

![Songloft 首页：我的歌单与我的电台均为 0 首，底部统计为 0](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-2.webp)

### 2. 确认 `music/` 里已有文件，再打开曲库

扫描前先确认宿主机 `music/`（或你映射到 `/app/music` 的目录）里已经放好音频。目录在宿主机叫什么都可以，挂载目标必须是 `/app/music`。

侧栏点「曲库」。尚未扫描时，列表为空，提示「还没有歌曲」，并有「添加歌曲」按钮。左侧可按音乐、本地、网络、电台筛选。

![Songloft 曲库：提示还没有歌曲，并显示添加歌曲按钮](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-3.webp)

### 3. 在「音乐库管理」里扫描

侧栏点「设置」，打开「音乐库管理」。扫描方式选「跳过已存在」（只导入新发现的文件）或「重新导入」，再点「扫描本地音乐」。需要按文件夹自动生成歌单时，打开「扫描后自动创建歌单」。

![Songloft 音乐库管理：跳过已存在已选中，可点击扫描本地音乐](https://img.xuanyuan.cloud/docker/blog/songloft/6songloft-5.webp)

扫描完成后回到「曲库」查看结果。本文截图摄于首次空库、尚未放入曲目时；你放入文件并扫描后，列表里会出现歌曲。

### 4. 其它常用设置

「外观设置」可改主题、首页歌单布局和语言：

![Songloft 外观设置：首页歌单布局与主题](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-4.webp)

「播放设置」可改音质、启动后续播、音量均衡等。本次界面上「音频质量」为「原始 无损」：

![Songloft 播放设置：音频质量为原始无损](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-5.webp)

「导航与插件」用来管理插件和侧栏入口。尚未安装插件时显示「暂无已安装的插件」：

![Songloft 导航与插件：暂无已安装的插件](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-6.webp)

「存储与缓存」里「缓存目录」为 `data/music_cache`，落在挂载的 `data/` 下。本次「最大缓存」为 **1 GB**，「转码格式」为「不转码」：

![Songloft 存储与缓存：缓存目录 data/music_cache，最大缓存 1 GB](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-7.webp)

### 5. 在「关于与更新」确认版本

打开「关于与更新」。后端版本应为 **v2.13.14**，客户端版本同为 **2.13.14**，与本文镜像标签一致。源码指向 `github.com/songloft-org/songloft`。

![Songloft 关于与更新：后端版本 v2.13.14，客户端版本 2.13.14](https://img.xuanyuan.cloud/docker/blog/songloft/songloft-8.webp)

## 备选：docker run

没有 Compose 时用下面的命令。目录、端口、密码和镜像与上文相同。Compose 已经在跑时，先在工作目录执行 `docker compose down`，避免容器名和 **58091** 冲突。

```bash
sudo mkdir -p /www/wwwroot/songloft/music /www/wwwroot/songloft/data
sudo chown -R 1000:1000 /www/wwwroot/songloft

docker run -d 
  --name songloft 
  --restart unless-stopped 
  -p 58091:58091 
  -e ADMIN_USERNAME=admin 
  -e ADMIN_PASSWORD='ChangeMe_StrongPass' 
  -e LISTEN_PORT=58091 
  -e PUID=1000 
  -e PGID=1000 
  -v /www/wwwroot/songloft/music:/app/music 
  -v /www/wwwroot/songloft/data:/app/data 
  docker.xuanyuan.run/songloft/songloft:2.13.14
```

把 `ChangeMe_StrongPass` 换成与 Compose 相同的强密码。查看状态：

```bash
docker ps --filter name=songloft
docker logs --tail 80 songloft
```

长期使用请优先用上文 Compose。

## 常见问题

**Q1：为什么访问地址是 58091？**

容器默认监听 **58091**。`LISTEN_PORT` 与端口映射右侧须保持一致。浏览器打开 `http://服务器IP:58091`。

**Q2：58091 已被占用怎么办？**

可以只改宿主机侧，例如 `"158091:58091"`，容器内仍听 **58091**，浏览器改为 `http://服务器IP:158091`。若同时改容器监听端口，须把 `LISTEN_PORT` 和映射两侧改成同一个值，例如 `"8080:8080"` 且 `LISTEN_PORT=8080`，再执行：

```bash
cd /www/wwwroot/songloft
docker compose up -d
```

**Q3：用户名和密码是什么？**

由 `ADMIN_USERNAME` / `ADMIN_PASSWORD` 决定。未设置时默认 `admin` / `admin`。修改后执行 `docker compose up -d`。推荐用环境变量改密码；命令行 `-password` 在旧进程未停时可能不生效。

**Q4：扫描结果是空的？**

先确认宿主机曲库已挂到 `/app/music`，目录里确有可识别格式的文件，再在「音乐库管理」里点「扫描本地音乐」。相对路径挂载容易指错位置，优先用绝对路径。NAS 上只开共享、不写 volumes，容器同样扫不到。

**Q5：完整版和 lite 怎么选？**

本文用完整版 `2.13.14`，浏览器即可用。只要客户端、不要 Web 时再考虑 `2.13.14-lite`。不要把 `dev` 写进 Compose。

**Q6：可以继续用旧镜像 hanxi/mimusic 吗？**

旧组织与旧镜像会保留一段时间作跳转，但不再更新。新部署请用 `songloft/songloft`。

**Q7：ARMv7 启动崩溃怎么办？**

旧版 Armbian / Debian 的 libseccomp 可能导致 `futexwakeup` / `SIGSEGV`。按 [官方 FAQ](https://songloft.hanxi.cc/faq) 升级宿主机 libseccomp 后再启动。

**Q8：如何用反向代理挂到子路径？**

设置 `BASE_PATH`（例如 `/songloft`），Nginx 的 `proxy_pass` 末尾不要加斜杠，由 Songloft 自行剥离前缀。步骤见 [快速开始](https://songloft.hanxi.cc/quick-start) 中的反向代理说明。

**Q9：停掉容器后曲库还在吗？**

`docker compose down` 不会删除宿主机的 `music/` 与 `data/`。曲库在挂载目录里就还在。

**Q10：如何升级？**

先备份 `data/`（建议连同 `compose.yaml`）。把 Compose 和 `docker pull` 中的标签改成目标版本，再执行：

```bash
cd /www/wwwroot/songloft
docker compose pull
docker compose up -d
```

升级前看 [标签列表](https://xuanyuan.cloud/r/songloft/songloft/tags?xy_from=songloft-docker-deploy) 与对应 Release。异常时把标签改回 `2.13.14`，再执行 `docker compose up -d`。

**Q11：如何停止？**

还要保留曲库与配置时，不要删除 `music/` 与 `data/`：

```bash
cd /www/wwwroot/songloft
docker compose down
```

不再需要时，再删除工作目录：

```bash
sudo rm -rf /www/wwwroot/songloft
```

**Q12：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=songloft-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=songloft-docker-deploy) 处理。其他问题见 [常见问题](https://xuanyuan.cloud/faq?xy_from=songloft-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/songloft/songloft:2.13.14

cd /www/wwwroot/songloft
docker compose up -d
docker compose ps
docker compose logs --tail 80 songloft
curl -I http://127.0.0.1:58091
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器入口是 `http://服务器IP:58091`。账号由 `ADMIN_USERNAME` / `ADMIN_PASSWORD` 决定。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [songloft/songloft 镜像页](https://xuanyuan.cloud/r/songloft/songloft?xy_from=songloft-docker-deploy) | [https://xuanyuan.cloud/r/songloft/songloft](https://xuanyuan.cloud/r/songloft/songloft?xy_from=songloft-docker-deploy) |
| [songloft/songloft 标签列表](https://xuanyuan.cloud/r/songloft/songloft/tags?xy_from=songloft-docker-deploy) | [https://xuanyuan.cloud/r/songloft/songloft/tags](https://xuanyuan.cloud/r/songloft/songloft/tags?xy_from=songloft-docker-deploy) |
| [Docker Hub · songloft/songloft](https://hub.docker.com/r/songloft/songloft) | [https://hub.docker.com/r/songloft/songloft](https://hub.docker.com/r/songloft/songloft) |
| [GitHub · songloft-org/songloft](https://github.com/songloft-org/songloft) | [https://github.com/songloft-org/songloft](https://github.com/songloft-org/songloft) |
| [Release v2.13.14](https://github.com/songloft-org/songloft/releases/tag/v2.13.14) | [https://github.com/songloft-org/songloft/releases/tag/v2.13.14](https://github.com/songloft-org/songloft/releases/tag/v2.13.14) |
| [官方文档站](https://songloft.hanxi.cc/) | [https://songloft.hanxi.cc/](https://songloft.hanxi.cc/) |
| [快速开始](https://songloft.hanxi.cc/quick-start) | [https://songloft.hanxi.cc/quick-start](https://songloft.hanxi.cc/quick-start) |
| [官方 FAQ](https://songloft.hanxi.cc/faq) | [https://songloft.hanxi.cc/faq](https://songloft.hanxi.cc/faq) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=songloft-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=songloft-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/songloft-docker-deploy?xy_from=songloft-docker-deploy)

*本文基于 [songloft/songloft:2.13.14](https://xuanyuan.cloud/r/songloft/songloft?xy_from=songloft-docker-deploy)，以 **2.13.14** 版本实测，容器 **Build Type: full**，测试平台 **Ubuntu 24.04** Linux。*


