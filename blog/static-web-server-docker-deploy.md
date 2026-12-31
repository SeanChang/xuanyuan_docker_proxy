# Docker 部署 Static Web Server：轻松搭建静态网站托管服务

![Docker 部署 Static Web Server：轻松搭建静态网站托管服务](https://img.xuanyuan.cloud/docker/blog/static-web-server/static-web-server.webp)

*分类: Docker部署教程 | 标签: Static Web Server,SWS,joseluisq/static-web-server,Docker,轩辕镜像,静态站点,私有化部署,部署教程 | 发布时间: 2026-12-28 20:41:02*

> Static Web Server 是一款面向开发者和运维人员的开源静态文件 Web 服务器，通过单个轻量进程托管 HTML、CSS、JavaScript 与图片等静态资源，并可用环境变量或 TOML 配置文件统一管理缓存、压缩和访问规则。本文将介绍如何通过 Docker 快速部署 Static Web Server，搭建轻量的静态文件托管服务，帮助开发者更高效地发布前端构建产物、文档站与下载目录，适合个人站点、内网文档及前端项目预览等场景。

## Static Web Server 是什么

Static Web Server（简称 SWS）是由 Jose Quintana 开源、用 Rust 编写的静态文件 Web 服务器。它把目录里的 HTML、CSS、JavaScript、图片等静态资源直接读出来，通过 HTTP/1.1 和 HTTP/2 发给浏览器。整个服务就是一个可执行文件，提供 Linux、macOS、Windows 等平台的构建，也有现成的 Docker 镜像。

和 Nginx、Caddy 这类通用 Web 服务器相比，SWS 不做反向代理、PHP 执行和模块扩展，能力集中在静态文件分发这一件事上，配置项围绕目录、缓存、压缩、重写和响应头展开。和开发时临时启用的简易 HTTP 服务相比，它面向长期运行，带安全响应头、自定义错误页、健康检查、Prometheus 指标和优雅退出，适合把构建产物直接放到服务器上对外提供访问。

## Static Web Server 能做什么

- **托管静态站点**：直接读取挂载目录里的 HTML、CSS、JavaScript、图片和字体，按目录结构对外提供访问，支持配置多个索引文件。
- **按需压缩与缓存**：默认对文本类文件做 Gzip、Deflate、Brotli 或 Zstandard 压缩，按文件类型下发 Cache-Control 响应头，也可以直接返回磁盘上预压缩好的文件。
- **单页应用与自定义页面**：前端路由找不到对应文件时，可以把请求交给入口页面；支持自定义 404、50x 页面，以及按需打开的目录列表。
- **访问控制与响应头**：可以启用安全响应头、CORS、Basic 认证，按路径匹配追加自定义响应头，按域名分流到不同站点目录，还支持 URL 重定向与重写。
- **运维接口**：提供 `/health` 健康检查、Prometheus 指标、分级日志、优雅退出和 HTTP/2 + TLS，配置可以通过命令行参数、环境变量或 TOML 文件给出。

## 为什么要使用 Static Web Server

很多站点并不需要数据库和动态后端。前端项目构建完是一堆静态文件，文档站导出后也是 HTML，下载目录更是只需要把文件列出来。为了托管这些文件单独维护一套 Nginx，要额外配置站点、缓存规则、压缩和错误页面；临时开一个简易 HTTP 服务，又不适合长期对外。

SWS 把这些常用能力收进一个容器：站点目录挂进去就能访问，端口、压缩、缓存、404 和回退页面都通过环境变量调整。镜像体积在几 MB 到几十 MB 之间，资源占用低，适合小内存 VPS、NAS、内网文档站和前端联调环境；需要长期对外提供服务时，使用 2.x 的 LTS 稳定版即可。

## 使用 Docker 部署 Static Web Server

Static Web Server 以容器方式运行时，不需要在宿主机安装 Rust 工具链或其他依赖。部署前准备好 Docker 运行环境，并把要对外展示的站点文件放进一个宿主机目录。

接下来用 Docker Compose 配置站点挂载、端口和运行参数，启动容器，再通过命令行和浏览器确认首页、404 页面与健康检查接口是否正常。

## 环境要求

本文使用 **`joseluisq/static-web-server:2.44.4-alpine`** 版本实测。测试平台是 Ubuntu 24.04。macOS 的工作目录换成 `~/docker/static-web-server`。

容器内默认监听 **80**。本文把宿主机 **8080** 映到容器 **80**，访问地址写成 `http://服务器IP:8080`。镜像元数据里声明的是 `EXPOSE 8080`，它不改变程序的监听端口；实际端口由 `SERVER_PORT` 决定，默认 80。

| 项目     | 建议                                                                                  |
| ------ | ----------------------------------------------------------------------------------- |
| 系统     | Linux，命令以 `/www/wwwroot/static-web-server` 为例；macOS 换成 `~/docker/static-web-server` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）                                |
| 架构     | **linux/amd64**、**linux/arm64**、**linux/arm/v7**、**linux/386**                      |
| 磁盘     | 站点目录 `public/`，按网站内容占用                                                              |
| 端口     | **8080→80**（网页）                                                                     |
| 工作目录   | `/www/wwwroot/static-web-server`                                                    |
| 账号     | 无。静态文件服务没有登录界面                                                                      |
| 依赖     | 不需要数据库或其他容器                                                                         |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=static-web-server-docker-deploy)。

## 标签怎么选

新安装使用 **`2.44.4-alpine`**。如果只想用最小镜像、也不打算进容器排查，可以选 **`2.44.4`**；需要 Debian 基础环境或 ppc64le、s390x 架构时选 **`2.44.4-debian`**。不要把 `latest` 写进 Compose，也不建议把 `3.0.0-beta.7` 用到生产。

2.x 自 2026-06-12 起是 LTS 线，只接收严重缺陷修复和安全更新。`v2.44.4` 发布于 2026-12-15，属于安全更新，修复了 URL 重定向、URL 重写、自定义响应头和 `X-Forwarded-For` 日志相关的问题，旧版本建议升到这一版。3.x 仍在开发中，截至本文写作时最新的预发布版本是 `v3.0.0-beta.7`（2026-12-28）。

三个常用变体的区别：

| 标签                  | 基础镜像         | 体积（Docker Hub 标注） | 运行用户            | 默认站点目录             | 说明                           |
| ------------------- | ------------ | ----------------- | --------------- | ------------------ | ---------------------------- |
| **`2.44.4-alpine`** | Alpine Linux | 约 7.7 MB          | `sws`（UID 1000） | `/home/sws/public` | 本文使用；非 root 运行，自带 shell，便于排查 |
| `2.44.4`            | scratch      | 约 3.6 MB          | root            | `/public`          | 只有二进制，没有 shell；路径与 alpine 不同 |
| `2.44.4-debian`     | Debian       | 约 35.9 MB         | `sws`（UID 1000） | `/home/sws/public` | 动态链接二进制，额外支持 ppc64le、s390x   |

换镜像变体时，挂载路径和 `SERVER_ROOT` 要一起改。`/var/public` 是指向 `/home/sws/public` 的软链接，可兼容部分沿用旧路径的写法。`2`、`2.44`、`latest` 会随发版移动，`devel` 是开发分支构建，这些标签和 3.x 预发布版本都不写进本文命令。

标签见 [标签列表](https://xuanyuan.cloud/r/joseluisq/static-web-server/tags?xy_from=static-web-server-docker-deploy)，版本说明见 [v2.44.4](https://github.com/static-web-server/static-web-server/releases/tag/v2.44.4)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=static-web-server-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine
```

Ubuntu 24.04 实测：

```text
2.44.4-alpine: Pulling from joseluisq/static-web-server
881fc932939e: Pull complete
f0bec55dcf4d: Pull complete
b8b433510cfa: Pull complete
4f4fb700ef54: Pull complete
b11f081bd601: Pull complete
1fdd62100ee7: Pull complete
e7212cc52513: Pull complete
723d134a8ba4: Pull complete
44136fa355b3: Download complete
f34a84fed042: Download complete
Digest: sha256:aea1e92c0356af5e512845dee98823bf684e6fa89959f274c62f9c052d27aa58
Status: Downloaded newer image for docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine
docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=static-web-server-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/static-web-server`**。macOS 用 **`~/docker/static-web-server`**。

| 宿主机路径       | 容器内路径              | 用途          |
| ----------- | ------------------ | ----------- |
| `./public/` | `/home/sws/public` | 站点文件目录，只读挂载 |

`8080:80` 表示宿主机 **8080** 对应容器内 **80**。容器内的 SWS 默认监听 80，页面在浏览器里打开 `http://服务器IP:8080`。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/static-web-server/public
sudo chown -R 1000:1000 /www/wwwroot/static-web-server
cd /www/wwwroot/static-web-server
```

`2.44.4-alpine` 以 UID 1000 的用户 `sws` 运行。把站点目录属主设为 `1000:1000`，可以避免容器读取文件时出现权限问题。这里的 1000 指容器内用户，和宿主机登录用户的 UID 无关。macOS：

```bash
mkdir -p ~/docker/static-web-server/public
cd ~/docker/static-web-server
```

### 2. 写入测试首页

先放一个 `index.html`，用来确认挂载路径和端口都对。

```bash
cd /www/wwwroot/static-web-server
cat > public/index.html <<'EOF'
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Static Web Server 演示页</title>
</head>
<body>
  <h1>Static Web Server 已运行</h1>
  <p>这个页面来自宿主机的 public 目录。</p>
</body>
</html>
EOF
```

换成自己的站点时，直接覆盖 `public/` 里的内容即可，不需要重启容器。响应头默认带 `cache-control: max-age=86400`，更新页面后如果浏览器仍显示旧内容，强制刷新一次即可。

### 3. 写入 compose.yaml

```bash
cd /www/wwwroot/static-web-server
cat > compose.yaml <<'EOF'
services:
  static-web-server:
    image: docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine
    container_name: static-web-server
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./public:/home/sws/public:ro
    environment:
      TZ: Asia/Shanghai
      SERVER_ROOT: /home/sws/public
      SERVER_LOG_LEVEL: info
      SERVER_HEALTH: "true"
EOF
```

| 配置                 | 说明                                             |
| ------------------ | ---------------------------------------------- |
| `image`            | 固定 `2.44.4-alpine`                             |
| `ports`            | 宿主机 **8080** → 容器 **80**                       |
| `volumes`          | `./public` 只读挂载到 `/home/sws/public`，`:ro` 按需去掉 |
| `TZ`               | 容器系统时区，实测日志时间随之为 `+08:00`                      |
| `SERVER_ROOT`      | 站点根目录，必须和挂载目标一致                                |
| `SERVER_LOG_LEVEL` | `info`。默认 `error`，设为 `info` 才能看到访问记录           |
| `SERVER_HEALTH`    | 打开 `/health` 接口，返回 `OK`                        |
| `restart`          | 除非手动停止，否则随 Docker 启动                           |


### 4. 启动

```bash
cd /www/wwwroot/static-web-server
docker compose up -d
docker compose ps
docker compose logs --tail 50 static-web-server
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network static-web-server_default Created    0.3s
 ✔ Container static-web-server       Started    2.3s

NAME                IMAGE                                                           COMMAND                  SERVICE             CREATED         STATUS         PORTS
static-web-server   docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine   "/usr/local/bin/entr…"   static-web-server   8 seconds ago   Up 6 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

`docker compose ps` 里状态为 `Up`、端口列出现 `0.0.0.0:8080->80/tcp` 后再做下一步。启动日志还会列出各项默认行为，下面摘录几行（实测原文）：

```text
static-web-server  | 2026-12-28T20:23:16.774846414+08:00  INFO static_web_server::server: static-web-server 2.44.4
static-web-server  | 2026-12-28T20:23:16.774986009+08:00  INFO static_web_server::server: log level: info
static-web-server  | 2026-12-28T20:23:16.775044094+08:00  INFO static_web_server::server: server bound to tcp socket [::]:80
static-web-server  | 2026-12-28T20:23:16.775128365+08:00  INFO static_web_server::server: ignore hidden files: enabled=true
static-web-server  | 2026-12-28T20:23:16.775136058+08:00  INFO static_web_server::server: disable symlinks: enabled=true
static-web-server  | 2026-12-28T20:23:16.775202935+08:00  INFO static_web_server::server: index files: index.html
static-web-server  | 2026-12-28T20:23:16.775226249+08:00  INFO static_web_server::directory_listing: directory listing: enabled=false
static-web-server  | 2026-12-28T20:23:16.775262011+08:00  INFO static_web_server::health: health endpoint: enabled=true
static-web-server  | 2026-12-28T20:23:16.775323278+08:00  INFO static_web_server::compression_static: compression static: enabled=false
static-web-server  | 2026-12-28T20:23:16.775334378+08:00  INFO static_web_server::compression: auto compression: enabled=true, formats=deflate,gzip,brotli,zstd, compression level=Default
static-web-server  | 2026-12-28T20:23:16.775346797+08:00  INFO static_web_server::control_headers: cache control headers: enabled=true
static-web-server  | 2026-12-28T20:23:16.775351227+08:00  INFO static_web_server::security_headers: security headers: enabled=false
static-web-server  | 2026-12-28T20:23:16.775488859+08:00  INFO static_web_server::server: http1 server is listening on http://[::]:80
```

日志时间带 `+08:00`，是 Compose 里 `TZ: Asia/Shanghai` 生效的结果。`server bound to tcp socket [::]:80` 说明容器内监听的是 80，与端口映射右侧一致。日志级别设为 `info` 后，每次访问都会留下记录。

### 5. 验证

```bash
curl -I http://127.0.0.1:8080/
curl -I http://127.0.0.1:8080/not-exist.html
curl -s http://127.0.0.1:8080/health
```

Ubuntu 24.04 实测首页响应：

```text
HTTP/1.1 200 OK
content-length: 311
content-type: text/html; charset=utf-8
accept-ranges: bytes
last-modified: Mon, 28 Dec 2026 12:22:58 GMT
vary: accept-encoding
cache-control: max-age=86400
date: Mon, 28 Dec 2026 12:23:32 GMT
```

`content-length: 311` 对应前面写入的演示首页。响应头里已经带 `cache-control: max-age=86400`，说明缓存控制默认开启；`vary: accept-encoding` 表示压缩格式会按请求头协商。

未放 `404.html` 时，第二条返回 **404**，默认页面见下文「404 页面」一节。第三条在 `SERVER_HEALTH` 打开后返回正文 `OK`。第一条不是 200 时，先看 `docker compose logs --tail 50 static-web-server`。

## 浏览器访问

浏览器打开 `http://服务器IP:8080/`。页面会显示刚才写入的 `index.html`：标题是「Static Web Server 已运行」，正文说明内容来自宿主机的 `public` 目录。看到这两行，就说明目录挂载和端口映射都已生效。

![Static Web Server 部署验证：浏览器打开 8080 端口显示 public/index.html 的演示内容](https://img.xuanyuan.cloud/docker/blog/static-web-server/static-web-server-1.webp)

## 目录列表与 404 页面

这两步不需要更换镜像，只要往站点目录里放文件，必要时在 `compose.yaml` 里增加环境变量；改动环境变量后执行一次 `docker compose up -d`。

### 1. 打开目录列表

目录列表默认关闭。先准备一个没有 `index.html` 的子目录：

```bash
cd /www/wwwroot/static-web-server
mkdir -p public/docs
printf 'Static Web Server 目录列表演示\n' > public/docs/readme.txt
printf '第二个文件，用来观察列表排序。\n' > public/docs/guide.txt
```

在 `compose.yaml` 的 `environment` 下增加 `SERVER_DIRECTORY_LISTING: "true"`，完整的 `environment` 段如下：

```yaml
    environment:
      TZ: Asia/Shanghai
      SERVER_ROOT: /home/sws/public
      SERVER_LOG_LEVEL: info
      SERVER_HEALTH: "true"
      SERVER_DIRECTORY_LISTING: "true"
```

保存后重新启动：

```bash
cd /www/wwwroot/static-web-server
docker compose up -d
```

实测重启后日志里这一项会从 `enabled=false` 变成 `enabled=true`：

```text
static-web-server  | 2026-12-28T20:26:11.712818808+08:00  INFO static_web_server::directory_listing: directory listing: enabled=true
```

访问 `http://服务器IP:8080/docs/` 就能浏览目录内容。路径以 `/` 结尾时 SWS 才会列目录；少了结尾的斜杠，默认返回 **308** 重定向到带斜杠的地址。列表按文件名、修改时间和大小三列展示，点击列标题可以排序，也可以在地址后加 `?sort=5` 按大小降序；设置 `SERVER_DIRECTORY_LISTING_FORMAT: "json"` 后则返回 JSON 格式的目录条目。

![Static Web Server 目录列表：访问 /docs/ 后在浏览器列出 guide.txt 与 readme.txt](https://img.xuanyuan.cloud/docker/blog/static-web-server/static-web-server-2.webp)

列表里的文件名都可以点击打开。`.txt` 这类纯文本文件会按 `text/plain` 原样返回，浏览器直接显示内容。

![Static Web Server 打开 /docs/guide.txt：浏览器以纯文本显示「第二个文件，用来观察列表排序。」](https://img.xuanyuan.cloud/docker/blog/static-web-server/static-web-server-3.webp)

![Static Web Server 打开 /docs/readme.txt：浏览器以纯文本显示「Static Web Server 目录列表演示」](https://img.xuanyuan.cloud/docker/blog/static-web-server/static-web-server-4.webp)

### 2. 404 页面

访问不存在的地址时，默认返回 **404** 状态码，页面是 SWS 内置的英文 `404 Not Found`：

![Static Web Server 默认 404 页面：请求不存在的地址返回内置的 404 Not Found](https://img.xuanyuan.cloud/docker/blog/static-web-server/static-web-server-5.webp)

想换成自己的提示页，在站点根目录新建 `404.html`。404 页面路径默认是 `./404.html`，相对路径按站点根目录解析；保存后刷新浏览器即可，不用重启容器。

```bash
cd /www/wwwroot/static-web-server
cat > public/404.html <<'EOF'
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>页面不存在</title>
</head>
<body>
  <h1>404：没有这个页面</h1>
  <p>链接可能已经失效，或文件还没上传。</p>
</body>
</html>
EOF
```

再访问 `http://服务器IP:8080/not-exist.html`，页面会换成上面的中文提示，HTTP 状态码仍是 **404**。需要换路径或文件名时，设置 `SERVER_ERROR_PAGE_404`。

## 生产环境建议

静态文件服务上线前，可以按需调整下面几项。它们都在 `compose.yaml` 的 `environment` 里设置，改完执行一次 `docker compose up -d`。

| 变量                             | 默认      | 建议              | 作用                                                                                                             |
| ------------------------------ | ------- | --------------- | -------------------------------------------------------------------------------------------------------------- |
| `SERVER_SECURITY_HEADERS`      | `false` | 对外站点设为 `"true"` | 增加 `X-Frame-Options: DENY`、`X-Content-Type-Options: nosniff`、`Content-Security-Policy: frame-ancestors 'self'` |
| `SERVER_COMPRESSION`           | `true`  | 保持默认            | 按 `Accept-Encoding` 对文本类文件做 Gzip、Deflate、Brotli 或 Zstandard 压缩                                                 |
| `SERVER_COMPRESSION_STATIC`    | `false` | 站点有预压缩文件时再打开    | 直接返回磁盘上的 `.gz`、`.br`、`.zst` 文件                                                                                 |
| `SERVER_CACHE_CONTROL_HEADERS` | `true`  | 保持默认            | 按文件类型返回 Cache-Control 响应头                                                                                      |
| `SERVER_IGNORE_HIDDEN_FILES`   | `true`  | 保持默认            | 忽略以点开头的文件和目录，不对外提供                                                                                             |
| `SERVER_DIRECTORY_LISTING`     | `false` | 公开站点保持关闭        | 只在需要列出文件时打开                                                                                                    |
| `SERVER_TRUSTED_PROXIES`       | 空       | 由反向代理转发时填代理 IP  | 允许信任代理传来的 `X-Real-IP` 和 `X-Forwarded-For`                                                                      |

开启 `SERVER_SECURITY_HEADERS` 后，响应会带上上述三个响应头，页面不能再被其他站点用 iframe 嵌入；确实需要被嵌入时，保持这一项关闭。

对外提供 HTTPS 时，常见做法是在容器前面放 Nginx、Caddy 或云负载均衡终止证书。这时建议把 Compose 的端口改成 `"127.0.0.1:8080:80"`，让 8080 只监听本机，再把代理请求转发到 `http://127.0.0.1:8080`，避免公网绕过 HTTPS 直接访问。SWS 自身也支持 HTTP/2 + TLS：设置 `SERVER_HTTP2_TLS: "true"`、`SERVER_PORT: "443"`，用 `SERVER_HTTP2_TLS_CERT` 和 `SERVER_HTTP2_TLS_KEY` 指向容器内挂载的证书与私钥，再把端口映射改成 `"8443:443"`（或你希望对外使用的端口）。启用 HTTP/2 后安全响应头会自动打开，TLS 下还会额外下发 HSTS。

需要简单的访问口令时，可以设置 `SERVER_BASIC_AUTH`（默认关闭），值是 `用户名:BCrypt 哈希` 经 Base64 编码后的字符串。

## 备选：docker run

没有 Compose 时可用下面的命令。目录、端口和镜像与上文相同，站点文件沿用上一节的 `public/index.html`。Compose 已在运行时，先到工作目录执行 `docker compose down`，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/static-web-server/public
sudo chown -R 1000:1000 /www/wwwroot/static-web-server

docker run -d \
  --name static-web-server \
  --restart unless-stopped \
  -p 8080:80 \
  -v /www/wwwroot/static-web-server/public:/home/sws/public:ro \
  -e TZ=Asia/Shanghai \
  -e SERVER_ROOT=/home/sws/public \
  -e SERVER_LOG_LEVEL=info \
  -e SERVER_HEALTH=true \
  docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine
```

查看状态：

```bash
docker ps --filter name=static-web-server
docker logs --tail 50 static-web-server
curl -I http://127.0.0.1:8080/
```


## 常见问题

**Q1：镜像写着 EXPOSE 8080，为什么映射写成 `8080:80`？**

`EXPOSE` 只是镜像元数据，不会改变程序实际监听的端口。SWS 默认监听容器内 **80**，由 `SERVER_PORT` 控制。本文固定容器内 80，只改宿主机一侧，所以写 `8080:80`。宿主机 8080 被占用时只改冒号左边，例如 `"18080:80"`，再执行 `docker compose up -d`，访问地址跟着改成 `http://服务器IP:18080`。

**Q2：访问首页返回 404 或 403？**

先看容器日志：`docker compose logs --tail 50 static-web-server`。404 常见原因是 `public/` 里没有 `index.html`，或者挂载路径和 `SERVER_ROOT` 对不上。本文用的 alpine 镜像根目录是 `/home/sws/public`；如果换成 `2.44.4` 的 scratch 镜像，根目录要改成 `/public`。403 常见原因是容器内 `sws` 用户（UID 1000）读不到宿主机文件，执行 `sudo chown -R 1000:1000 /www/wwwroot/static-web-server` 后刷新。

进入容器核对文件：

```bash
cd /www/wwwroot/static-web-server
docker compose exec static-web-server ls -la /home/sws/public
```

**Q3：为什么访问目录时没有列出文件？**

`SERVER_DIRECTORY_LISTING` 默认关闭，公开站点也建议保持关闭，避免暴露目录结构。需要列目录时按「目录列表与 404 页面」一节打开，并确保访问地址以 `/` 结尾。

**Q4：部署 Vue、React 这类单页应用怎么做？**

让找不到的路径回退到入口页面，在 `compose.yaml` 的 `environment` 里增加：

```yaml
      SERVER_FALLBACK_PAGE: /home/sws/public/index.html
```

这里的路径是容器内的绝对路径，不能写成相对站点根目录的 `./index.html`。改完执行 `docker compose up -d`。回退页面返回的状态码是 **200**，不是 404；静态资源路径写错时也会拿到这份 HTML，排查资源加载失败时要留意响应的 `content-type`。

**Q5：`/health` 返回 404？**

`/health` 要先通过 `SERVER_HEALTH: "true"` 打开，默认关闭。打开后 GET 和 HEAD 请求返回 200，GET 的正文是 `OK`。开启后这个路径会被健康检查占用，站点里名为 `health` 的文件不会再被访问到。

**Q6：访问 `/.well-known/...` 下的文件返回 404？**

`SERVER_IGNORE_HIDDEN_FILES` 默认是 `true`，以点开头的文件和目录不会对外提供。要在同一个站点里做 ACME HTTP-01 证书验证，需要把这项设为 `"false"`，或者把验证交给前面的反向代理处理。

**Q7：更新站点文件需要重启容器吗？**

不需要。SWS 每次请求都从挂载目录读取文件，替换 `public/` 里的内容后刷新浏览器即可。改了 `compose.yaml` 里的环境变量、端口或镜像标签，才需要执行 `docker compose up -d`。浏览器仍看到旧文件时先强制刷新；前面有 CDN 或反向代理时，也要清掉它们的缓存。

**Q8：alpine 和 scratch 两个镜像怎么选？**

`2.44.4-alpine` 带 `/bin/sh` 和基本系统工具，可以 `docker compose exec static-web-server sh` 进去看文件，也可以用 `ls`、`wget` 排查问题。`2.44.4` 的 scratch 镜像只有一个二进制，没有 shell，Docker Hub 标注约 3.6 MB（alpine 约 7.7 MB），适合把镜像体积压到最低、也不需要进容器排查的场景。用它时站点目录挂到 `/public`。

**Q9：想用配置文件而不是一堆环境变量？**

用 `SERVER_CONFIG_FILE` 指向容器内的 TOML 文件，并把文件挂载进去；`compose.yaml` 里的 `volumes` 和 `environment` 改成：

```yaml
    volumes:
      - ./public:/home/sws/public:ro
      - ./sws.toml:/etc/sws/sws.toml:ro
    environment:
      SERVER_CONFIG_FILE: /etc/sws/sws.toml
```

`sws.toml` 可以这样写：

```toml
[general]
root = "/home/sws/public"
log-level = "info"
health = true
directory-listing = false
```

键名与命令行参数一致。配置文件在启动时读取，改完要执行 `docker compose up -d`。文件里写出的项会覆盖同名环境变量，同一个参数不要两边都写、值还不一样。

**Q10：怎么升级到新版本？**

先看 release notes 确认没有不兼容变更。把 `compose.yaml` 和 `docker pull` 里的标签改成新版本号，执行：

```bash
cd /www/wwwroot/static-web-server
docker compose pull
docker compose up -d
```

静态文件服务没有数据库要迁移，容器重建后站点目录仍在。生产环境保持在 2.x LTS 线上即可。

**Q11：需要 SWS 的访问日志记录真实客户端 IP 怎么办？**

放在反向代理后面时，SWS 看到的来源地址是代理的 IP。把 `SERVER_TRUSTED_PROXIES` 设成代理的 IP，再打开 `SERVER_LOG_FORWARDED_FOR`（或 `SERVER_LOG_X_REAL_IP`），`SERVER_LOG_LEVEL` 保持 `info`，改完执行 `docker compose up -d`。代理必须自己写入或覆盖这两个请求头，否则日志里记录到的值可能被客户端伪造。

**Q12：如何停止和删除？**

保留站点文件时，在 `/www/wwwroot/static-web-server` 执行 `docker compose down`。确认不再需要后，再删除整个工作目录：

```bash
sudo rm -rf /www/wwwroot/static-web-server
```

**Q13：浏览器打不开 `http://服务器IP:8080/`？**

先在服务器上执行 `curl -I http://127.0.0.1:8080/`。本机返回 200 而外部打不开时，检查云服务器安全组和系统防火墙是否放行 TCP 8080；本机也连不上时，用 `docker compose ps` 看端口映射和容器状态，再用 `docker compose logs --tail 50 static-web-server` 看报错。

## 命令速查

```bash
docker pull docker.xuanyuan.run/joseluisq/static-web-server:2.44.4-alpine

cd /www/wwwroot/static-web-server
docker compose up -d
docker compose ps
docker compose logs --tail 50 static-web-server
curl -I http://127.0.0.1:8080/
curl -s http://127.0.0.1:8080/health
docker compose down
```

没有 Compose 时用「备选：docker run」里的命令。浏览器打开 `http://服务器IP:8080/`。

## 延伸阅读

| 资源                                                                                                                                    | 链接                                                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [joseluisq/static-web-server 镜像页](https://xuanyuan.cloud/r/joseluisq/static-web-server?xy_from=static-web-server-docker-deploy)       | [https://xuanyuan.cloud/r/joseluisq/static-web-server](https://xuanyuan.cloud/r/joseluisq/static-web-server?xy_from=static-web-server-docker-deploy)           |
| [joseluisq/static-web-server 标签列表](https://xuanyuan.cloud/r/joseluisq/static-web-server/tags?xy_from=static-web-server-docker-deploy) | [https://xuanyuan.cloud/r/joseluisq/static-web-server/tags](https://xuanyuan.cloud/r/joseluisq/static-web-server/tags?xy_from=static-web-server-docker-deploy) |
| [官方文档（v2）](https://static-web-server.net/v2/)                                                                                         | <https://static-web-server.net/v2/>                                                                                                                            |
| [Docker 部署说明](https://static-web-server.net/v2/features/docker.html)                                                                  | <https://static-web-server.net/v2/features/docker.html>                                                                                                        |
| [环境变量说明](https://static-web-server.net/v2/configuration/environment-variables.html)                                                   | <https://static-web-server.net/v2/configuration/environment-variables.html>                                                                                    |
| [TOML 配置文件](https://static-web-server.net/v2/configuration/config-file.html)                                                          | <https://static-web-server.net/v2/configuration/config-file.html>                                                                                              |
| [健康检查接口](https://static-web-server.net/v2/features/health-endpoint.html)                                                              | <https://static-web-server.net/v2/features/health-endpoint.html>                                                                                               |
| [GitHub · static-web-server](https://github.com/static-web-server/static-web-server)                                                  | <https://github.com/static-web-server/static-web-server>                                                                                                       |
| [Release v2.44.4](https://github.com/static-web-server/static-web-server/releases/tag/v2.44.4)                                        | <https://github.com/static-web-server/static-web-server/releases/tag/v2.44.4>                                                                                  |
| [Docker Hub · joseluisq/static-web-server](https://hub.docker.com/r/joseluisq/static-web-server)                                      | <https://hub.docker.com/r/joseluisq/static-web-server>                                                                                                         |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=static-web-server-docker-deploy)                                                      | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=static-web-server-docker-deploy)                                                           |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/static-web-server-docker-deploy?xy_from=static-web-server-docker-deploy)

*本文基于 [joseluisq/static-web-server:2.44.4-alpine](https://xuanyuan.cloud/r/joseluisq/static-web-server?xy_from=static-web-server-docker-deploy)，以 **2.44.4** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


