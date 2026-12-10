# Docker 部署 STF：轻松搭建远程 Android 设备调试平台

![Docker 部署 STF：轻松搭建远程 Android 设备调试平台](https://img.xuanyuan.cloud/docker/blog/stf/stf.webp)

*分类: Docker部署教程 | 标签: STF,DeviceFarmer,devicefarmer/stf,Smartphone Test Farm,Docker,轩辕镜像,Android,远程调试,设备农场,部署教程 | 发布时间: 2026-12-04 23:31:56*

> STF（Smartphone Test Farm）是开源的远程设备调试与测试农场，可在浏览器里查看真机屏幕、远程操控、安装 APK 并管理多台 Android 设备。本文将通过 Docker Compose 部署 DeviceFarmer STF 与 RethinkDB、ADB、Nginx，适合测试团队与需要集中管理真机的开发者。

## STF 是什么

STF（Smartphone Test Farm）是开源的远程设备调试与测试农场。真机或模拟器接到服务端后，你可以在浏览器里看实时屏幕、点按滑动、输入文字、安装 APK，并把多台设备当成可预约、可分组的共享资源。当前由 DeviceFarmer 社区维护，镜像坐标是 `devicefarmer/stf`，项目见 [GitHub · DeviceFarmer/stf](https://github.com/DeviceFarmer/stf)。

和只在本机插线用 Android Studio 不同，STF 把设备能力做成 Web 服务：同事用浏览器就能占用一台机器调试，不必抢同一根 USB。Android 侧通常不需要 root。实验性 iOS 另需 Linux USB 主机与额外组件，本文主路径只覆盖 Android。

## STF 能做什么

- **浏览器遥控真机**：实时屏幕、触控、按键与文本输入，不必守在插线工位前操作。
- **应用与日志**：拖放安装 APK，在设备上执行 Shell，查看与过滤日志。
- **设备资产视图**：查看在线状态、占用者、电量与硬件信息，按型号、系统版本等条件检索。
- **分组与预约**：管理员可把设备划进项目组，并按时间段预约，减少抢机冲突。
- **REST API**：同一套服务提供 API，便于脚本、CI 与自研平台对接。

## 为什么要使用 STF

多机兼容性测试时，真机常散落在工位：插线、占座、反复授权 ADB 都很耗时间；云真机成本高，数据也不一定能出域。

STF 把设备集中到机房或实验室主机，浏览器即可占用与释放。适合移动测试团队、需要共享真机池的研发小组，以及已经在内网跑 CI、想把「连真机」收成固定入口的人。

## 使用 Docker 部署 STF

官方推荐用 Docker Compose：同一份 `devicefarmer/stf` 镜像按不同 `command` 启动多个单元，再配 RethinkDB、ADB 与 Nginx 入口。

部署前准备好 Docker、浏览器能访问到的主机 IP，以及共享会话密钥。接下来写入 `.env`、`nginx.conf` 与 Compose 并启动；先用 Mock 登录确认 Web 可用，再按需要接入 USB 真机、模拟器或无线 ADB。

## 环境要求

本文使用 **`devicefarmer/stf:3.11.0`** 版本实测，数据库使用 **`library/rethinkdb:2.4.2`**，入口使用 **`library/nginx:1.28.3-alpine`**（对应官方 Compose 里的 `nginx:stable-alpine`），ADB 侧车为 **`devicefarmer/adb:latest`**（该镜像在 Docker Hub 上目前只有 `latest`）。测试平台是 Ubuntu 24.04（主机名 `ikuai-ubuntu2404`）。`latest` 与 `stable-alpine` 会随发版改指向，正文命令固定上述具体标签。

镜像提供 **linux/amd64**、**linux/arm64**。Docker Hub 上 `3.11.0` 的 amd64 压缩体积约 **238 MB**。USB 真机需要 Linux 主机，并把 `/dev/bus/usb` 挂进 ADB 容器；macOS / Windows 的 Docker Desktop 默认看不到 USB，需用网络 ADB 或模拟器。局域网实测地址是 **`http://192.168.1.35:7100`**，请换成你的主机 IP，并与 `.env` 里的 `STF_PUBLIC_IP` 保持一致。

| 项目 | 建议 |
|------|------|
| 系统 | Linux（正文目录 `/www/wwwroot/stf`）；macOS 旁注 `~/docker/stf`（Desktop 上 USB 真机受限） |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构 | **linux/amd64** 或 **linux/arm64** |
| 内存 | 建议 **4 GB** 及以上可用（RethinkDB 示例缓存约 2 GB） |
| 磁盘 | STF 约 **240 MB**，另加 RethinkDB、Nginx、ADB；数据库卷随使用增长 |
| 端口 | **7100→7100**（Web / WebSocket）；**7400–7500→7400–7500**（Provider 设备流） |
| 工作目录 | `/www/wwwroot/stf` |
| 账号 | Mock：任意姓名与邮箱可进；与 `STF_ADMIN_NAME` / `STF_ADMIN_EMAIL` 一致的用户为管理员 |
| 设备 | Android 开启 USB 调试；或网络 ADB / 模拟器（需允许远程设备） |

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=stf-docker-deploy)。

## 标签怎么选

新安装使用 **`3.11.0`**（STF）、**`2.4.2`**（RethinkDB）、**`1.28.3-alpine`**（Nginx）。不要把 STF 的 `latest`、Nginx 的 `stable-alpine` 写进长期使用的 Compose。`devicefarmer/adb` 目前只有 `latest`，本文因此使用该标签。

| 标签 | 说明 | 是否写入本文命令 |
|------|------|------------------|
| **`3.11.0`** | 当前稳定应用版（与 [v3.11.0](https://github.com/DeviceFarmer/stf/releases/tag/v3.11.0) 对应） | **是** |
| **`library/rethinkdb:2.4.2`** | 官方 Compose 所用数据库版本 | **是** |
| **`library/nginx:1.28.3-alpine`** | 官方 `stable-alpine` 对应的具体稳定版 | **是** |
| **`devicefarmer/adb:latest`** | ADB 侧车；上游无语义化版本标签 | **是**（例外） |
| `latest`（STF） | 浮动到最新推送 | 否 |
| `3.10.0` / `3.9.0` | 上一稳定线 | 否；新装优先 `3.11.0` |

应用标签见 [devicefarmer/stf 标签列表](https://xuanyuan.cloud/r/devicefarmer/stf/tags?xy_from=stf-docker-deploy)。发行说明见 [STF v3.11.0](https://github.com/DeviceFarmer/stf/releases/tag/v3.11.0)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=stf-docker-deploy) **加速拉取**。Compose 主路径需要四份镜像：

```bash
docker pull docker.xuanyuan.run/devicefarmer/stf:3.11.0
docker pull docker.xuanyuan.run/library/rethinkdb:2.4.2
docker pull docker.xuanyuan.run/library/nginx:1.28.3-alpine
docker pull docker.xuanyuan.run/devicefarmer/adb:latest
```

Ubuntu 24.04 实测：

```text
3.11.0: Pulling from devicefarmer/stf
0626d3cc316c: Pull complete
5800cecfeae1: Pull complete
5f9d6449aa74: Pull complete
8e3b79a83644: Pull complete
cd89a3fa7c0e: Pull complete
fdec1eb60eb7: Pull complete
3434f7051654: Pull complete
2951cffebf50: Pull complete
44136fa355b3: Download complete
87cc15e3bcef: Download complete
Digest: sha256:7efdd82cbe03b61113efe245ddfc1c3f0ddd630a23d159f99d47207e3d74dbf6
Status: Downloaded newer image for docker.xuanyuan.run/devicefarmer/stf:3.11.0
docker.xuanyuan.run/devicefarmer/stf:3.11.0
```

```text
2.4.2: Pulling from library/rethinkdb
891a4bb2209b: Pull complete
aa6449f66178: Pull complete
dcd462054a01: Pull complete
1ff5cdc1473d: Pull complete
0bc8ff246cb8: Pull complete
Digest: sha256:5cd456603c0a0c74a9a2b1701d9a7dfa4f3e5d11367c686601450b5c858f4a4f
Status: Downloaded newer image for docker.xuanyuan.run/library/rethinkdb:2.4.2
docker.xuanyuan.run/library/rethinkdb:2.4.2
```

```text
1.28.3-alpine: Pulling from library/nginx
589002ba0eae: Pull complete
1d9cbdb003be: Pull complete
e914c6e98e37: Pull complete
d631a49fb4f7: Pull complete
44fa0a5a779f: Pull complete
0151c82f84a9: Pull complete
8f7c784e2471: Pull complete
98104829f3fe: Pull complete
f2baa5b25d86: Download complete
8654f8d1249e: Download complete
Digest: sha256:a8b39bd9cf0f83869a2162827a0caf6137ddf759d50a171451b335cecc87d236
Status: Downloaded newer image for docker.xuanyuan.run/library/nginx:1.28.3-alpine
docker.xuanyuan.run/library/nginx:1.28.3-alpine
```

```text
latest: Pulling from devicefarmer/adb
598785555788: Pull complete
c44d70f78803: Pull complete
37fb86c2a767: Pull complete
4f6b38661f50: Pull complete
cafc7ec8fe3f: Pull complete
ca3b0cf26244: Pull complete
78b94efebb2b: Download complete
Digest: sha256:7f11bc6b3a1935d21ceed4f4f6273dc14691db77f3d2ab733ec83c314bafb81f
Status: Downloaded newer image for docker.xuanyuan.run/devicefarmer/adb:latest
docker.xuanyuan.run/devicefarmer/adb:latest
```

401 / 402 见 [常见问题](https://xuanyuan.cloud/faq?xy_from=stf-docker-deploy)。

## Docker Compose 部署

工作目录：Linux **`/www/wwwroot/stf`**。macOS 用 **`~/docker/stf`**。

| 宿主机路径 | 用途 |
|------------|------|
| Compose 命名卷 `rethinkdb-data` | RethinkDB 持久化数据 |
| `nginx.conf` | Nginx 反代到各 STF HTTP 单元 |
| `.env` | `STF_SECRET`、`STF_PUBLIC_IP`、管理员标识与镜像坐标 |

各 STF 进程是独立服务，共用同一镜像、不同 `command`。配置文件直接放在工作目录，不必再克隆官方仓库。

### 1. 创建目录

```bash
sudo mkdir -p /www/wwwroot/stf
sudo chown -R "$USER:$USER" /www/wwwroot/stf
cd /www/wwwroot/stf
```

macOS：

```bash
mkdir -p ~/docker/stf
cd ~/docker/stf
```

### 2. 生成 .env

`STF_PUBLIC_IP` 填浏览器能访问到的主机地址（局域网 IP 或域名，不要带端口）。它会写进登录跳转与 WebSocket 地址，填错时页面打不开或登录后跳转失败。`STF_SECRET` 在重启之间保持不变，否则已有会话会失效。

```bash
cd /www/wwwroot/stf
if [ ! -f .env ]; then
  umask 077
  cat > .env <<EOF
STF_IMAGE=docker.xuanyuan.run/devicefarmer/stf:3.11.0
STF_SECRET=$(openssl rand -hex 32)
STF_PUBLIC_IP=192.168.1.35
STF_ADMIN_EMAIL=admin@example.org
STF_ADMIN_NAME=administrator
TZ=Asia/Shanghai
EOF
  chmod 600 .env
fi
test -s .env && echo ".env 已就绪"
```

Ubuntu 24.04 实测输出：`.env 已就绪`。把示例 IP 换成你的地址，并把 `.env` 备份到密码管理器。

Mock 登录接受任意姓名与邮箱；与 `STF_ADMIN_NAME`、`STF_ADMIN_EMAIL` 完全一致的用户是管理员。示例面向可信内网；不可信网络应换成官方文档中的 OAuth 等认证，并加上 TLS。

### 3. 写入 nginx.conf

```bash
cd /www/wwwroot/stf
cat > nginx.conf <<'EOF'
worker_processes auto;

events {
  worker_connections 1024;
}

http {
  include /etc/nginx/mime.types;
  resolver 127.0.0.11 valid=10s ipv6=off;

  map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
  }

  map $uri $stf_backend {
    ~^/(auth|static/auth)/ auth:7100;
    ~^/api/ api:7100;
    ~^/socket.io/ websocket:7100;
    ~^/s/image/ storage-image:7100;
    ~^/s/apk/ storage-apk:7100;
    ~^/s/ storage:7100;
    default app:7100;
  }

  server {
    listen 7100;
    client_max_body_size 1024m;

    location / {
      proxy_pass http://$stf_backend;
      proxy_http_version 1.1;
      proxy_set_header Host $http_host;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection $connection_upgrade;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
      proxy_read_timeout 3600s;
    }
  }
}
EOF
```

### 4. 写入 compose.yaml

`7100:7100` 是浏览器入口（HTTP 与 WebSocket）。`7400-7500:7400-7500` 由 Provider 发布，供设备画面与控制通道使用。数据库与各单元内部端口只留在 Compose 网络里。

```bash
cd /www/wwwroot/stf
cat > compose.yaml <<'EOF'
x-stf: &stf
  image: ${STF_IMAGE:-docker.xuanyuan.run/devicefarmer/stf:3.11.0}
  restart: ${STF_RESTART_POLICY:-unless-stopped}
  environment:
    TZ: ${TZ:-Asia/Shanghai}
    PORT: 7100
    RETHINKDB_PORT_28015_TCP: tcp://rethinkdb:28015
    SECRET: ${STF_SECRET:?Set STF_SECRET to a shared session secret}
    STF_ADMIN_EMAIL: ${STF_ADMIN_EMAIL:-administrator@fakedomain.com}
    STF_ADMIN_NAME: ${STF_ADMIN_NAME:-administrator}
  depends_on: &database-ready
    migrate:
      condition: service_completed_successfully

x-http: &http
  <<: *stf
  healthcheck:
    test: [CMD, node, -e, "require('net').connect(7100, '127.0.0.1').on('connect', () => process.exit(0)).on('error', () => process.exit(1))"]
    interval: 5s
    timeout: 5s
    retries: 36

x-triproxy: &triproxy
  <<: *stf
  healthcheck:
    test: [CMD, node, -e, "require('net').connect(7112, '127.0.0.1').on('connect', () => process.exit(0)).on('error', () => process.exit(1))"]
    interval: 5s
    timeout: 5s
    retries: 36

x-messaging-ready: &messaging-ready
  <<: *database-ready
  triproxy-app:
    condition: service_healthy
  triproxy-dev:
    condition: service_healthy

services:
  rethinkdb:
    image: docker.xuanyuan.run/library/rethinkdb:2.4.2
    restart: ${STF_RESTART_POLICY:-unless-stopped}
    volumes:
      - rethinkdb-data:/data
    command: rethinkdb --bind all --cache-size 2048
    healthcheck:
      test: [CMD, bash, -c, "echo > /dev/tcp/127.0.0.1/28015"]
      interval: 2s
      timeout: 5s
      retries: 30

  adb:
    image: docker.xuanyuan.run/devicefarmer/adb:latest
    restart: ${STF_RESTART_POLICY:-unless-stopped}
    volumes:
      - /dev/bus/usb:/dev/bus/usb
    privileged: true

  migrate:
    <<: *stf
    command: stf migrate
    restart: "no"
    depends_on:
      rethinkdb:
        condition: service_healthy

  triproxy-app:
    <<: *triproxy
    command: stf triproxy app

  triproxy-dev:
    <<: *triproxy
    command: stf triproxy dev

  processor:
    <<: *stf
    command: >-
      stf processor compose
      --connect-app-dealer tcp://triproxy-app:7112
      --connect-dev-dealer tcp://triproxy-dev:7112
    depends_on: *messaging-ready

  reaper:
    <<: *stf
    command: >-
      stf reaper compose
      --connect-push tcp://triproxy-dev:7113
      --connect-sub tcp://triproxy-app:7111
    depends_on: *messaging-ready

  groups-engine:
    <<: *stf
    command: >-
      stf groups-engine
      --connect-push tcp://triproxy-app:7113
      --connect-sub tcp://triproxy-app:7111
      --connect-push-dev tcp://triproxy-dev:7113
      --connect-sub-dev tcp://triproxy-dev:7111
    depends_on: *messaging-ready

  auth:
    <<: *http
    command: stf auth-mock --app-url http://${STF_PUBLIC_IP:-127.0.0.1}:7100/

  app:
    <<: *http
    command: >-
      stf app
      --auth-url http://${STF_PUBLIC_IP:-127.0.0.1}:7100/auth/mock/
      --websocket-url http://${STF_PUBLIC_IP:-127.0.0.1}:7100/

  api:
    <<: *http
    command: >-
      stf api
      --connect-push tcp://triproxy-app:7113
      --connect-sub tcp://triproxy-app:7111
      --connect-push-dev tcp://triproxy-dev:7113
      --connect-sub-dev tcp://triproxy-dev:7111
    depends_on: *messaging-ready

  websocket:
    <<: *http
    command: >-
      stf websocket --storage-url http://proxy:7100/
      --connect-push tcp://triproxy-app:7113
      --connect-sub tcp://triproxy-app:7111
    depends_on: *messaging-ready

  storage:
    <<: *http
    command: stf storage-temp

  storage-image:
    <<: *http
    command: stf storage-plugin-image --storage-url http://storage:7100/

  storage-apk:
    <<: *http
    command: stf storage-plugin-apk --storage-url http://storage:7100/

  provider:
    <<: *stf
    command: >-
      stf provider --name compose --adb-host adb
      --public-ip ${STF_PUBLIC_IP:-127.0.0.1}
      --min-port 7400 --max-port 7500
      --storage-url http://proxy:7100/
      --connect-sub tcp://triproxy-dev:7111
      --connect-push tcp://triproxy-dev:7113
    depends_on:
      <<: *messaging-ready
      adb:
        condition: service_started
      proxy:
        condition: service_healthy
      processor:
        condition: service_started
      groups-engine:
        condition: service_started
    ports:
      - "7400-7500:7400-7500"

  proxy:
    image: docker.xuanyuan.run/library/nginx:1.28.3-alpine
    restart: ${STF_RESTART_POLICY:-unless-stopped}
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    ports:
      - "7100:7100"
    depends_on:
      auth:
        condition: service_healthy
      app:
        condition: service_healthy
      api:
        condition: service_healthy
      websocket:
        condition: service_healthy
      storage:
        condition: service_healthy
      storage-image:
        condition: service_healthy
      storage-apk:
        condition: service_healthy
    healthcheck:
      test: [CMD, wget, -q, --spider, http://127.0.0.1:7100/auth/mock/]
      interval: 5s
      timeout: 5s
      retries: 36

volumes:
  rethinkdb-data: {}
EOF
```

| 配置 | 说明 |
|------|------|
| `STF_IMAGE` / `image` | 标签 `3.11.0` |
| `rethinkdb` | 标签 `2.4.2`，数据在命名卷 |
| `proxy` | Nginx `1.28.3-alpine`，宿主机 **7100** |
| `provider` ports | **7400–7500**，设备流与控制 |
| `auth-mock` | 内网试玩；生产请换正式认证 |
| `adb` | `privileged` + `/dev/bus/usb`（Linux USB） |

### 5. 启动

```bash
cd /www/wwwroot/stf
docker compose up -d --wait
docker compose ps
```

`--wait` 会等到迁移完成，以及 HTTP / triproxy 健康检查通过。首次启动可能需要一两分钟。确认 `proxy` 为 healthy、`migrate` 已退出成功后再打开浏览器。

Ubuntu 24.04 实测：

```text
[+] up 19/19
 ✔ Network stf_default           Created                                    0.6s
 ✔ Volume stf_rethinkdb-data     Created                                    0.9s
 ✔ Container stf-adb-1           Healthy                                  131.2s
 ✔ Container stf-rethinkdb-1     Healthy                                  130.7s
 ✔ Container stf-migrate-1       Exited                                   128.9s
 ✔ Container stf-storage-image-1 Healthy                                  127.3s
 ✔ Container stf-storage-1       Healthy                                  127.5s
 ✔ Container stf-app-1           Healthy                                  127.1s
 ✔ Container stf-triproxy-dev-1  Healthy                                  127.0s
 ✔ Container stf-auth-1          Healthy                                  127.1s
 ✔ Container stf-storage-apk-1   Healthy                                  127.3s
 ✔ Container stf-triproxy-app-1  Healthy                                  127.3s
 ✔ Container stf-reaper-1        Healthy                                  121.1s
 ✔ Container stf-processor-1     Healthy                                  120.4s
 ✔ Container stf-groups-engine-1 Healthy                                  120.8s
 ✔ Container stf-websocket-1     Healthy                                  120.9s
 ✔ Container stf-api-1           Healthy                                  120.9s
 ✔ Container stf-proxy-1         Healthy                                  116.7s
 ✔ Container stf-provider-1      Healthy                                  116.6s
```

```text
NAME                  IMAGE                                             COMMAND                  SERVICE         CREATED         STATUS                        PORTS
stf-adb-1             docker.xuanyuan.run/devicefarmer/adb:latest       "/usr/bin/tini -- ad…"   adb             2 minutes ago   Up 2 minutes                  5037/tcp
stf-api-1             docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf api --connect-p…"   api             2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-app-1             docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf app --auth-url …"   app             2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-auth-1            docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf auth-mock --app…"   auth            2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-groups-engine-1   docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf groups-engine -…"   groups-engine   2 minutes ago   Up About a minute             3000/tcp
stf-processor-1       docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf processor compo…"   processor       2 minutes ago   Up About a minute             3000/tcp
stf-provider-1        docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf provider --name…"   provider        2 minutes ago   Up About a minute             3000/tcp, 0.0.0.0:7400-7500->7400-7500/tcp, [::]:7400-7500->7400-7500/tcp
stf-proxy-1           docker.xuanyuan.run/library/nginx:1.28.3-alpine   "/docker-entrypoint.…"   proxy           2 minutes ago   Up About a minute (healthy)   80/tcp, 0.0.0.0:7100->7100/tcp, [::]:7100->7100/tcp
stf-reaper-1          docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf reaper compose …"   reaper          2 minutes ago   Up About a minute             3000/tcp
stf-rethinkdb-1       docker.xuanyuan.run/library/rethinkdb:2.4.2       "rethinkdb --bind al…"   rethinkdb       2 minutes ago   Up 2 minutes (healthy)        8080/tcp, 28015/tcp, 29015/tcp
stf-storage-1         docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf storage-temp"       storage         2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-storage-apk-1     docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf storage-plugin-…"   storage-apk     2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-storage-image-1   docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf storage-plugin-…"   storage-image   2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-triproxy-app-1    docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf triproxy app"       triproxy-app    2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-triproxy-dev-1    docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf triproxy dev"       triproxy-dev    2 minutes ago   Up About a minute (healthy)   3000/tcp
stf-websocket-1       docker.xuanyuan.run/devicefarmer/stf:3.11.0       "stf websocket --sto…"   websocket       2 minutes ago   Up About a minute (healthy)   3000/tcp
```

`migrate` 是一次性任务，成功后为 **Exited**，不会留在常驻列表里。对外应看到 `0.0.0.0:7100->7100/tcp` 与 `0.0.0.0:7400-7500->7400-7500/tcp`。部分容器在 `ps` 里仍显示镜像默认的 `3000/tcp`，实际监听端口由环境变量 `PORT=7100` 决定，以 Nginx 的 **7100** 为准。

本机探测：

```bash
curl -sS -o /dev/null -w "%{http_code}
" http://127.0.0.1:7100/auth/mock/
```

返回 **200** 表示入口可用。

改过 `.env` 里的 `STF_PUBLIC_IP` 或 `STF_SECRET` 后，执行 `docker compose up -d` 重建相关容器；`docker compose restart` 不会重新插值全部环境变量。

### 6. 网络设备与模拟器（可选）

Linux 上插 USB 真机时，一般不必改 Compose：开 USB 调试并授权后，直接：

```bash
docker compose exec adb adb devices
```

列表出现 `device` 后，刷新浏览器「设备」页即可。

只有这些情况才需要本节：Docker Desktop、无线 ADB、本机模拟器，或 Provider 默认忽略的网络设备。先写入覆盖文件，允许远程设备，并在 Linux 上为 `adb` 补上 `host.docker.internal`：

```bash
cd /www/wwwroot/stf
cat > compose.override.yaml <<'EOF'
services:
  provider:
    environment:
      STF_PROVIDER_ALLOW_REMOTE: "true"
  adb:
    extra_hosts:
      - "host.docker.internal:host-gateway"
EOF
docker compose up -d --wait
```

再连接**已经在监听**的 ADB 地址（把端口或 IP 换成你的）：

```bash
docker compose exec adb adb connect host.docker.internal:15555
# 或：docker compose exec adb adb connect 192.168.1.20:5555
docker compose exec adb adb devices
```

| 来源 | 做法 |
|------|------|
| USB 真机 | 插线、开 USB 调试并授权；容器内 `adb devices` 直接出现，不必 `adb connect` |
| 本机模拟器 | 先启动模拟器，把 ADB 端口转到宿主机后再 `adb connect` |
| 无线真机 | 同网段执行 `adb tcpip 5555` 后，容器内 `adb connect 手机IP:5555` |

宿主机还没有可连设备时，Web「设备」为空仍可先做 Mock 登录验收。解析失败或 `Connection refused` 见常见问题。

## 浏览器首次使用

浏览器访问：

```text
http://192.168.1.35:7100
```

把地址换成你的 `STF_PUBLIC_IP`。应出现 Mock 登录页（标题为 Smartphone Test Farm，「登录以继续」）。

### 1. Mock 登录

在「名称」「电子邮件」填入内容后点「登录」。要当管理员，须与 `.env` 中 `STF_ADMIN_NAME`、`STF_ADMIN_EMAIL` 一致（本文示例为 `administrator` / `admin@example.org`）。其它组合也能进控制台，但没有管理员权限。

![Mock 登录：填写名称与电子邮件后点「登录」](https://img.xuanyuan.cloud/docker/blog/stf/stf-1.webp)

### 2. 查看设备列表

登录后默认在「设备」。顶部是设备总数、可用设备、被占用的设备，以及当前用户占用数。尚未接入真机或模拟器时，中间显示「没有已连接的设备」，统计为 **0**。右上角版本为 **v3.11.0**。接上设备后，在此点选一台进入遥控页，再验证屏幕、触控与 APK 安装。

![设备页：未接设备时显示「没有已连接的设备」，右上角为 v3.11.0](https://img.xuanyuan.cloud/docker/blog/stf/stf-2.webp)

### 3. 查看组

打开顶部「组」。新装会有默认组 **Common**，所有者为管理员，设备数为 **0**。可在此查看组状态、配额与成员；有设备后再把机器划进项目组。

![组页：查看默认组 Common、状态与管理员配额](https://img.xuanyuan.cloud/docker/blog/stf/stf-3.webp)

### 4. 设置

打开「设置 → 通用」，可改语言（实测为「简体中文」）、日期格式，以及站点警示横幅的文案与级别。本地设置区可重置本机偏好。

![设置 · 通用：语言、日期格式与站点警示](https://img.xuanyuan.cloud/docker/blog/stf/stf-4.webp)

在「设置 → 组」可管理组列表、点「+ 创建」新建组，并查看某组下的设备、用户与日程。未接设备时右侧显示「没有组设备」属正常。

![设置 · 组：管理 Common 组的设备、用户与日程](https://img.xuanyuan.cloud/docker/blog/stf/stf-5.webp)

### 5. 接入设备后（可选）

USB、模拟器或无线 ADB 接入后，回到「设备」应出现条目。点进遥控页可拖入 APK 安装。上传走临时存储；重建 `storage` 容器后未持久化文件会丢失。用户与设备元数据仍保存在 RethinkDB 命名卷中。

## 备选：docker run

STF 需要 RethinkDB、ADB、多个 STF 单元和 Nginx 一起工作，没有官方单容器全功能镜像。单条 `docker run` 只能跑某一个单元，不能代替整套农场。

若只想确认镜像可用：

```bash
docker pull docker.xuanyuan.run/devicefarmer/stf:3.11.0
docker run --rm docker.xuanyuan.run/devicefarmer/stf:3.11.0 stf --help
```

完整部署仍用上一节的 `.env`、`nginx.conf`、`compose.yaml` 执行 `docker compose up -d --wait`。不要与已在运行的 Compose 实例同时抢 **7100** 与 **7400–7500**。

## 常见问题

**Q1：打开 7100 后登录跳转失败，或页面空白？**

核对 `.env` 的 `STF_PUBLIC_IP` 是否等于浏览器地址栏里的主机名或 IP（不含端口）。改完后：

```bash
cd /www/wwwroot/stf
docker compose up -d
```

**Q2：设备列表一直为空？`adb devices` 也是空的？**

```bash
cd /www/wwwroot/stf
docker compose exec adb adb devices
```

- **USB 真机（Linux）**：开 USB 调试并点授权；应看到 `device`，不是 `unauthorized`。
- **模拟器 / 无线 ADB**：写入带 `STF_PROVIDER_ALLOW_REMOTE` 与 `extra_hosts` 的 `compose.override.yaml`，再 `adb connect`。
- 容器内没有设备时，Web「设备」也会一直空；通常是还没接上设备，不是 Compose 没起来。

**Q3：`adb connect host.docker.internal:…` 报 Name or service not known？**

Linux Docker Engine 默认没有该主机名。按上文给 `adb` 加上 `extra_hosts: host.docker.internal:host-gateway` 后重建。Ubuntu 24.04 未加时实测：

```text
failed to resolve host: 'host.docker.internal': Name or service not known
```

**Q4：主机名能解析，但 Connection refused？**

目标 IP:端口上没有 ADB 在听。Ubuntu 24.04 在宿主机未监听 **15555** 时实测：

```text
failed to connect to 'host.docker.internal:15555': Connection refused
```

先启动模拟器并转发端口，或改用真机 `IP:5555`，再 `adb connect`。

**Q5：画面能出但操作卡顿或断开？**

确认防火墙放行 **7100** 与 **7400–7500**。Provider 会把设备流端口告诉浏览器，只开 7100 时常见「能登录、不能流畅控机」。

**Q6：为什么 ADB 镜像用 latest？**

`devicefarmer/adb` 在 Docker Hub 上目前只有 `latest`。STF 本体仍固定 `3.11.0`。

**Q7：Mock 认证能直接上公网吗？**

不能当作生产默认。Mock 接受任意身份。公网或不可信网络应换 OAuth 等认证并启用 TLS，见官方 [Compose README](https://github.com/DeviceFarmer/stf/blob/v3.11.0/docker/compose/README.md) 的 Production settings。

**Q8：如何升级？**

先备份 `.env`、`nginx.conf`、`compose.yaml`，并在停止服务后备份 RethinkDB 数据卷。把 `.env` 中 `STF_IMAGE` 改成新标签后：

```bash
cd /www/wwwroot/stf
docker compose pull
docker compose up -d --wait
```

升级前阅读对应 [Release](https://github.com/DeviceFarmer/stf/releases) 与 [标签列表](https://xuanyuan.cloud/r/devicefarmer/stf/tags?xy_from=stf-docker-deploy)。不要用更旧的 RethinkDB 镜像打开已有数据目录。

**Q9：如何停止与备份？**

保留数据时不要加 `--volumes`：

```bash
cd /www/wwwroot/stf
docker compose down
```

清空数据库时才用 `docker compose down --volumes`。备份可在停止后导出 `rethinkdb-data` 卷，并保存 `.env` 与配置文件。

**Q10：拉取返回 401 或 402？**

401 按 [登录认证](https://xuanyuan.cloud/usage/login?xy_from=stf-docker-deploy) 检查镜像账户。402 为流量用尽，到 [充值](https://xuanyuan.cloud/recharge?xy_from=stf-docker-deploy) 处理。其他见 [常见问题](https://xuanyuan.cloud/faq?xy_from=stf-docker-deploy)。

## 命令速查

```bash
docker pull docker.xuanyuan.run/devicefarmer/stf:3.11.0
docker pull docker.xuanyuan.run/library/rethinkdb:2.4.2
docker pull docker.xuanyuan.run/library/nginx:1.28.3-alpine
docker pull docker.xuanyuan.run/devicefarmer/adb:latest

cd /www/wwwroot/stf
docker compose up -d --wait
docker compose ps
curl -sS -o /dev/null -w "%{http_code}
" http://127.0.0.1:7100/auth/mock/
docker compose exec adb adb devices
docker compose down

docker run --rm docker.xuanyuan.run/devicefarmer/stf:3.11.0 stf --help
```

浏览器：`http://服务器IP:7100`（实测 `http://192.168.1.35:7100`）。

## 延伸阅读

| 资源 | 链接 |
|------|------|
| [devicefarmer/stf 镜像页](https://xuanyuan.cloud/r/devicefarmer/stf?xy_from=stf-docker-deploy) | [https://xuanyuan.cloud/r/devicefarmer/stf](https://xuanyuan.cloud/r/devicefarmer/stf?xy_from=stf-docker-deploy) |
| [devicefarmer/stf 标签列表](https://xuanyuan.cloud/r/devicefarmer/stf/tags?xy_from=stf-docker-deploy) | [https://xuanyuan.cloud/r/devicefarmer/stf/tags](https://xuanyuan.cloud/r/devicefarmer/stf/tags?xy_from=stf-docker-deploy) |
| [devicefarmer/adb 镜像页](https://xuanyuan.cloud/r/devicefarmer/adb?xy_from=stf-docker-deploy) | [https://xuanyuan.cloud/r/devicefarmer/adb](https://xuanyuan.cloud/r/devicefarmer/adb?xy_from=stf-docker-deploy) |
| [library/rethinkdb 镜像页](https://xuanyuan.cloud/r/library/rethinkdb?xy_from=stf-docker-deploy) | [https://xuanyuan.cloud/r/library/rethinkdb](https://xuanyuan.cloud/r/library/rethinkdb?xy_from=stf-docker-deploy) |
| [library/nginx 镜像页](https://xuanyuan.cloud/r/library/nginx?xy_from=stf-docker-deploy) | [https://xuanyuan.cloud/r/library/nginx](https://xuanyuan.cloud/r/library/nginx?xy_from=stf-docker-deploy) |
| [Docker Hub · devicefarmer/stf](https://hub.docker.com/r/devicefarmer/stf) | [https://hub.docker.com/r/devicefarmer/stf](https://hub.docker.com/r/devicefarmer/stf) |
| [GitHub · DeviceFarmer/stf](https://github.com/DeviceFarmer/stf) | [https://github.com/DeviceFarmer/stf](https://github.com/DeviceFarmer/stf) |
| [官方 Compose 说明](https://github.com/DeviceFarmer/stf/blob/v3.11.0/docker/compose/README.md) | [https://github.com/DeviceFarmer/stf/blob/v3.11.0/docker/compose/README.md](https://github.com/DeviceFarmer/stf/blob/v3.11.0/docker/compose/README.md) |
| [Release v3.11.0](https://github.com/DeviceFarmer/stf/releases/tag/v3.11.0) | [https://github.com/DeviceFarmer/stf/releases/tag/v3.11.0](https://github.com/DeviceFarmer/stf/releases/tag/v3.11.0) |
| [项目站点](https://devicefarmer.github.io/) | [https://devicefarmer.github.io/](https://devicefarmer.github.io/) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=stf-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=stf-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/stf-docker-deploy?xy_from=stf-docker-deploy)

*本文基于 [devicefarmer/stf:3.11.0](https://xuanyuan.cloud/r/devicefarmer/stf?xy_from=stf-docker-deploy)，以 **3.11.0** 版本实测，配套 RethinkDB **2.4.2**、Nginx **1.28.3-alpine**，测试平台 **Ubuntu 24.04** Linux。*


