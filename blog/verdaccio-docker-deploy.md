# Docker 部署 Verdaccio：轻松搭建私有 npm 代理仓库

![Docker 部署 Verdaccio：轻松搭建私有 npm 代理仓库](https://img.xuanyuan.cloud/docker/blog/verdaccio/verdaccio.webp)

*分类: Docker部署教程 | 标签: Verdaccio,verdaccio/verdaccio,Docker,轩辕镜像,npm,私有仓库,Node.js,私有化部署,部署教程 | 发布时间: 2026-12-03 22:08:44*

> Verdaccio 是轻量级的私有 Node.js 包仓库与 npm 代理注册表，用来缓存公共依赖并托管内部私有包。本文将介绍如何通过 Docker Compose 部署官方 verdaccio/verdaccio 镜像，在浏览器打开欢迎页并用 npm / pnpm 对接私有源，适合团队内网依赖加速、私有包发布，以及希望把 registry 留在自己机器上的场景。

## Verdaccio 是什么

Verdaccio 是开源的轻量级私有 npm 仓库，也充当上游代理。它把包数据存在本地磁盘，不必先搭数据库；既能缓存 npmjs 等公共源的包，也能托管团队自己的私有包。

和直接连公共 npm、或上一整套 Nexus / Harbor 不同，它更适合「先有一个能用的私有 registry」：默认配置就能跑，权限、插件和对象存储以后再加。

## Verdaccio 能做什么

- **托管私有包**：把内部库发到自家 registry，不必公开到 npmjs。
- **代理并缓存上游**：安装公共包时经本地转发，再次安装可走缓存。
- **聚合多个上游**：用 uplink 串起多个源，项目只配一个 registry。
- **覆盖同名公共包**：本地发布修复版，内网优先用你的版本。
- **浏览器查看已发布包**：在 Web UI 里搜索、打开发布到本仓库的包。

## 为什么要使用 Verdaccio

公共源慢或不稳时，每台机器各自直连会拖安装时间；内部业务包也不适合推到公网。完整制品库功能多，但很多团队当下只需要一个私有 npm 入口。

Verdaccio 用文件存储就能起步，容器起来后同时提供 registry 和简单 Web UI。适合前端 / Node 团队做内网加速和私有发布，也适合在 CI 里临时起一个隔离源。

## 使用 Docker 部署 Verdaccio

官方镜像已带好运行环境，本机不必再装一套 Node.js 来跑 registry。部署前准备好 Docker，并规划好数据目录与对外端口。

接下来用 Docker Compose 写好服务与卷，启动后打开浏览器欢迎页，再按页内命令对接客户端并完成发布验证。

## 环境要求

本文使用 **`verdaccio/verdaccio:7.1.3`** 版本实测。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。`latest` 与 `7` 会随发版改指向，本文命令固定 `7.1.3`。

镜像提供多架构（含 **linux/amd64**、**linux/arm64**）。Docker Hub 上 amd64 压缩体积约 **76 MB**。容器内 HTTP 听 **4873**。本文把宿主机 **4873** 映到容器 **4873**。局域网实测地址是 **`http://192.168.1.35:4873`**，请换成你的主机 IP。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录按 `/www/wwwroot/verdaccio`）；macOS 换成 `~/docker/verdaccio` |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64** 或 **linux/arm64** |
| 磁盘 | 镜像约 **76 MB**；再加 `./storage` 随缓存与私有包增长 |
| 端口 | **4873→4873**（HTTP registry / Web UI） |
| 工作目录 | `/www/wwwroot/verdaccio` |
| 账号 | 无内置管理员；用 `npm adduser --registry …` 注册后即可发布 |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=verdaccio-docker-deploy)。

## 标签怎么选

新安装使用 **`7.1.3`**。不要把 `latest`、`7`、`6` 这类浮动标签写进 Compose。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`7.1.3`** | 7.x 当前补丁版 | **是** |
| `7.1` / `7` / `latest` | 浮动到 7.x 最新 | 否 |
| `6.11.4` | 6.x 维护线 | 否；新装优先 7.x |
| `6` / `6.x-next` / `7.x-next` | 浮动或夜间构建 | 否 |

标签见 [verdaccio 标签列表](https://xuanyuan.cloud/r/verdaccio/verdaccio/tags?xy_from=verdaccio-docker-deploy)。发行说明见 [Verdaccio v7.1.3](https://github.com/verdaccio/verdaccio/releases/tag/v7.1.3)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=verdaccio-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/verdaccio/verdaccio:7.1.3
```

Ubuntu 24.04 实测：

```text
7.1.3: Pulling from verdaccio/verdaccio
cbd304289d19: Pull complete
fc3ac2f58b0d: Pull complete
881fc932939e: Pull complete
7bb632bc9bd7: Pull complete
86781d25d398: Pull complete
7eb569707982: Pull complete
9c3e9ba58865: Pull complete
cd006c973319: Pull complete
4c9b2bd2be0e: Pull complete
5b21dc6c1c07: Pull complete
44136fa355b3: Download complete
4da402ffd252: Download complete
Digest: sha256:f11a75a4fbdcde2fc515b7e8ab77ce0d18844788ee2988dd7c374322c49b3750
Status: Downloaded newer image for docker.xuanyuan.run/verdaccio/verdaccio:7.1.3
docker.xuanyuan.run/verdaccio/verdaccio:7.1.3
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=verdaccio-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/verdaccio`**。macOS 用 **`~/docker/verdaccio`**。

本文只挂载 **`storage`**，沿用镜像内置配置（代理 npmjs、已登录用户可发布）。不要空挂 `conf/`：一旦挂载配置目录，必须事先放入 `config.yaml`，否则容器起不来。

| 宿主机目录 | 容器内路径 | 用途 |
|------------|------------|------|
| `storage/` | `/verdaccio/storage` | 包缓存、私有包、htpasswd 等 |

容器内进程以 **uid 10001** 运行。使用 bind mount 时，目录属主须为 **`10001:65533`**，否则会写不进 `storage`。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/verdaccio/storage
sudo chown -R 10001:65533 /www/wwwroot/verdaccio
cd /www/wwwroot/verdaccio
```

macOS：

```bash
mkdir -p ~/docker/verdaccio/storage
sudo chown -R 10001:65533 ~/docker/verdaccio
cd ~/docker/verdaccio
```

### 2. 写入 compose.yaml

`4873:4873` 表示宿主机 **4873** 对应容器内 **4873**。健康检查探测 `/-/ping`，地址用 `127.0.0.1`，不要用 `localhost`。

```bash
cd /www/wwwroot/verdaccio
cat > compose.yaml <<'EOF'
services:
  verdaccio:
    image: docker.xuanyuan.run/verdaccio/verdaccio:7.1.3
    container_name: verdaccio
    restart: unless-stopped
    ports:
      - "4873:4873"
    environment:
      VERDACCIO_PORT: "4873"
      TZ: Asia/Shanghai
    volumes:
      - ./storage:/verdaccio/storage
    healthcheck:
      test: ["CMD-SHELL", "wget --quiet --tries=1 --spider http://127.0.0.1:4873/-/ping || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
EOF
```

| 配置 | 说明 |
|------|------|
| `image` | 标签 `7.1.3` |
| `4873:4873` | registry 与 Web UI |
| `VERDACCIO_PORT` | 须与端口映射一致 |
| `./storage` | 持久化目录 |
| `healthcheck` | 探测 `/-/ping` |

### 3. 启动

```bash
cd /www/wwwroot/verdaccio
docker compose up -d
docker compose ps
docker compose logs -f verdaccio
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network verdaccio_default Created
 ✔ Container verdaccio       Started

NAME        IMAGE                                           COMMAND                  SERVICE     CREATED         STATUS                            PORTS
verdaccio   docker.xuanyuan.run/verdaccio/verdaccio:7.1.3   "uid_entrypoint /bin…"   verdaccio   6 seconds ago   Up 4 seconds (health: starting)   0.0.0.0:4873->4873/tcp, [::]:4873->4873/tcp
```

日志里出现 `http address: http://0.0.0.0:4873/` 和 `server started` 后，进程已在听端口：

```text
verdaccio  | info --- using config file: /verdaccio/conf/config.yaml
verdaccio  | info -=- local storage path: /verdaccio/storage/data/.verdaccio-db.json
verdaccio  | info -=- plugin @verdaccio/local-storage successfully loaded (storage)
verdaccio  | info -=- no private database found, recreating new one on /verdaccio/storage/data/.verdaccio-db.json
verdaccio  | info --- plugin @verdaccio/package-filter successfully loaded (filter)
verdaccio  | info --- using htpasswd file: /verdaccio/storage/htpasswd
verdaccio  | info --- plugin verdaccio-htpasswd successfully loaded (authentication)
verdaccio  | info --- plugin verdaccio-audit successfully loaded (middleware)
verdaccio  | info --- plugin @verdaccio/ui-theme successfully loaded (theme)
verdaccio  | info --- http address: http://0.0.0.0:4873/
verdaccio  | info --- version: 7.1.3
verdaccio  | info --- log level: http
verdaccio  | info --- server started
```

本机探测：

```bash
curl -sS http://127.0.0.1:4873/-/ping
```

实测返回 `{}`。再看状态：

```bash
docker compose ps
```

```text
NAME        IMAGE                                           COMMAND                  SERVICE     CREATED          STATUS                    PORTS
verdaccio   docker.xuanyuan.run/verdaccio/verdaccio:7.1.3   "uid_entrypoint /bin…"   verdaccio   23 seconds ago   Up 21 seconds (healthy)   0.0.0.0:4873->4873/tcp, [::]:4873->4873/tcp
```

`STATUS` 为 `(healthy)` 后再打开浏览器。

## 浏览器首次使用

浏览器访问：

```text
http://服务器IP:4873
```

把 `服务器IP` 换成你的主机地址。实测为 `http://192.168.1.35:4873`。

### 1. 打开欢迎页

空仓库时首页标题是「No Package Published Yet」，并给出四步说明：改 registry → 注册用户 → 发布包 → 回到本页查看。页内命令已带上当前访问地址。

右上角有「LOGIN」，也可在网页登录；日常发版更常用命令行 `npm adduser`。

先看 `npm` 标签下的命令，可直接复制：

![Verdaccio 欢迎页：按 npm 标签复制改源、注册与发布命令](https://img.xuanyuan.cloud/docker/blog/verdaccio/verdaccio-1.webp)

需要 pnpm 时，点 Step 1 的 `pnpm` 标签，改源命令会变成 `pnpm config set registry …`，后面的注册、发布仍可用 npm 客户端命令：

![Verdaccio 欢迎页：切换到 pnpm 标签复制改源命令](https://img.xuanyuan.cloud/docker/blog/verdaccio/verdaccio-2.webp)

页底蓝色提示写得很清楚：经 uplink（如 npmjs）安装并缓存的包**不会**出现在这个列表；这里只显示发布到本 registry 的包。

### 2. 按页内顺序对接客户端

下面命令与欢迎页一致，把地址换成你的。实测页内是 `http://192.168.1.35:4873/`。

先改默认源：

```bash
npm config set registry http://服务器IP:4873/
```

pnpm：

```bash
pnpm config set registry http://服务器IP:4873/
```

再注册账号（默认允许注册）：

```bash
npm adduser --registry http://服务器IP:4873/
```

按提示输入用户名、密码与邮箱。凭证会写入本机 npm 配置。

进入待发布的包目录后发布：

```bash
npm publish --registry http://服务器IP:4873/
```

只想临时用一次、不改全局配置时：

```bash
NPM_CONFIG_REGISTRY=http://服务器IP:4873 npm install 你的包名
```

未命中本地的请求会代理到 **npmjs**；同一公共包再次安装时，可走本地缓存。

### 3. 发布后刷新首页

`npm publish` 成功后刷新浏览器。欢迎页应换成包列表，点进详情可看版本信息。若只通过本源安装过公共包、从未向本源 `publish`，首页会一直保持空仓欢迎页，这与页底说明一致。

上线前请按 [Verdaccio 最佳实践](https://verdaccio.org/docs/best) 收紧 `packages` 权限、限制注册，并视情况加 HTTPS 反代。默认配置适合内网试用。

## 备选：docker run

无 Compose 时可临时用 `docker run`。数据目录与属主要求与上文相同。

```bash
sudo mkdir -p /www/wwwroot/verdaccio/storage
sudo chown -R 10001:65533 /www/wwwroot/verdaccio

docker run -d 
  --name verdaccio 
  --restart unless-stopped 
  -e VERDACCIO_PORT=4873 
  -e TZ=Asia/Shanghai 
  -p 4873:4873 
  -v /www/wwwroot/verdaccio/storage:/verdaccio/storage 
  docker.xuanyuan.run/verdaccio/verdaccio:7.1.3
```

查看状态：

```bash
docker ps --filter name=verdaccio
docker logs --tail 80 verdaccio
curl -sS http://127.0.0.1:4873/-/ping
```

## 常见问题

**Q1：为什么访问地址是 4873？**

这是 Verdaccio 默认端口。本文宿主机与容器都用 **4873**。若改成 `"14873:4873"`，浏览器和 `npm --registry` 都要改成新宿主机端口；容器内仍保持 **4873**，除非同时改 `VERDACCIO_PORT` 并保持两侧一致。

**Q2：启动后报权限错误、写不了 storage？**

进程以 **10001** 运行。先执行：

```bash
sudo chown -R 10001:65533 /www/wwwroot/verdaccio
```

再重建：

```bash
cd /www/wwwroot/verdaccio
docker compose up -d --force-recreate
```

**Q3：挂了 conf 目录后容器起不来？**

挂载 `/verdaccio/conf` 时必须事先提供 `config.yaml`。可从官方 [docker.yaml](https://github.com/verdaccio/verdaccio/blob/master/packages/config/src/conf/docker.yaml) 复制后修改。本文主路径不挂 `conf/`。

**Q4：健康检查一直不是 healthy？**

确认探测地址是 `http://127.0.0.1:4873/-/ping`。若改过 `VERDACCIO_PORT` 或启用了 HTTPS，同步改 healthcheck。看日志：

```bash
cd /www/wwwroot/verdaccio
docker compose logs --tail 100 verdaccio
```

**Q5：装了很多公共包，首页还是「No Package Published Yet」？**

正常。首页只列**发布到本 registry** 的包；经 uplink 缓存的公共包不会出现在列表里。要看到条目，需要对某个包执行 `npm publish --registry …`。

**Q6：npm publish 返回 403 / 401？**

先确认已对同一 registry 执行过 `npm adduser`。默认策略是：任何人可读，已登录用户可发布。换机器后需重新登录。

**Q7：只能代理 npmjs 吗？能换国内上游吗？**

可以。自定义 `config.yaml` 里的 `uplinks`，再挂载 `conf/`，然后重启。改配置前先备份 `storage/`。

**Q8：6.x 和 7.x 怎么选？**

新装用 **`7.1.3`**。已有 6.x 可暂留在维护线并规划升级；6.x 安全修复有截止时间，见 [Versions](https://github.com/verdaccio/verdaccio/blob/master/VERSIONS.md)。

**Q9：如何升级？**

先备份 `storage/` 与 `compose.yaml`。改标签后执行：

```bash
cd /www/wwwroot/verdaccio
docker compose pull
docker compose up -d
```

升级前看 [标签列表](https://xuanyuan.cloud/r/verdaccio/verdaccio/tags?xy_from=verdaccio-docker-deploy) 与对应 Release。异常时改回 `7.1.3` 再 `docker compose up -d`。

**Q10：如何停止？**

保留数据时不要删除 `storage/`：

```bash
cd /www/wwwroot/verdaccio
docker compose down
```

不再需要时再删工作目录：

```bash
sudo rm -rf /www/wwwroot/verdaccio
```

**Q11：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=verdaccio-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=verdaccio-docker-deploy) 处理。其他见 [常见问题](https://xuanyuan.cloud/faq?xy_from=verdaccio-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/verdaccio/verdaccio:7.1.3

cd /www/wwwroot/verdaccio
docker compose up -d
docker compose ps
docker compose logs -f verdaccio
curl -sS http://127.0.0.1:4873/-/ping
docker compose down
```

浏览器：`http://服务器IP:4873`。客户端：`npm config set registry http://服务器IP:4873/`，再 `npm adduser --registry http://服务器IP:4873/`。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [verdaccio/verdaccio 镜像页](https://xuanyuan.cloud/r/verdaccio/verdaccio?xy_from=verdaccio-docker-deploy) | [https://xuanyuan.cloud/r/verdaccio/verdaccio](https://xuanyuan.cloud/r/verdaccio/verdaccio?xy_from=verdaccio-docker-deploy) |
| [verdaccio/verdaccio 标签列表](https://xuanyuan.cloud/r/verdaccio/verdaccio/tags?xy_from=verdaccio-docker-deploy) | [https://xuanyuan.cloud/r/verdaccio/verdaccio/tags](https://xuanyuan.cloud/r/verdaccio/verdaccio/tags?xy_from=verdaccio-docker-deploy) |
| [Docker Hub · verdaccio/verdaccio](https://hub.docker.com/r/verdaccio/verdaccio) | [https://hub.docker.com/r/verdaccio/verdaccio](https://hub.docker.com/r/verdaccio/verdaccio) |
| [官方文档 · Docker](https://www.verdaccio.org/docs/docker/) | [https://www.verdaccio.org/docs/docker/](https://www.verdaccio.org/docs/docker/) |
| [GitHub · verdaccio/verdaccio](https://github.com/verdaccio/verdaccio) | [https://github.com/verdaccio/verdaccio](https://github.com/verdaccio/verdaccio) |
| [Release v7.1.3](https://github.com/verdaccio/verdaccio/releases/tag/v7.1.3) | [https://github.com/verdaccio/verdaccio/releases/tag/v7.1.3](https://github.com/verdaccio/verdaccio/releases/tag/v7.1.3) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=verdaccio-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=verdaccio-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/verdaccio-docker-deploy?xy_from=verdaccio-docker-deploy)

*本文基于 [verdaccio/verdaccio:7.1.3](https://xuanyuan.cloud/r/verdaccio/verdaccio?xy_from=verdaccio-docker-deploy)，以 **7.1.3** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


