# Docker 部署 Restfox：轻松搭建自托管接口调试平台

![Docker 部署 Restfox：轻松搭建自托管接口调试平台](https://img.xuanyuan.cloud/docker/blog/restfox/restfox.webp)

*分类: Docker部署教程 | 标签: Restfox,Docker,轩辕镜像,接口调试,API 测试,HTTP 客户端,gRPC,私有化部署,部署教程 | 发布时间: 2026-12-29 22:15:22*

> Restfox 是一款离线优先的轻量级 HTTP 与 Socket 接口测试客户端，面向后端开发与接口联调，用工作区、集合、环境变量、脚本和响应历史组织接口调试。本文将介绍如何通过 Docker Compose 部署 Restfox Web 版，把接口集合保存为服务器上的 JSON 文件，搭建一套部署在自己服务器上的接口调试环境，帮助开发和测试人员在内网完成接口调试与回归，适合内网联调、接口回归和离线环境等场景。

## Restfox 是什么

Restfox 是开发者 flawiddsouza 开源的接口测试客户端，官方定位是离线优先（Offline-First）的轻量级 HTTP 与 Socket 测试工具。它同时提供桌面端和 Web 版，用工作区、集合和文件夹组织请求，再配合环境变量、脚本与响应历史完成日常的接口调试和联调。

与需要登录账号、依赖云端同步的接口工具不同，Restfox 的数据保存在本地工作区或指定的文件目录中，集合是一组普通的 JSON 文件。Web 版既可以打开官方站点使用，也可以像本文这样用 Docker 跑在自己的服务器上：页面由容器提供，请求由容器里的服务代发，数据落在自己挂载的目录里。

## Restfox 能做什么

- **多种协议调试**：同一个工作区里可以创建 HTTP、GraphQL、gRPC、WebSocket 与 Socket.IO 请求；gRPC 支持服务反射或 `.proto` 文件，可发起一元和流式调用。
- **集合、文件夹与环境变量**：请求按集合和文件夹分组，文件夹可统一设置请求头、认证和脚本；环境变量用 `{{变量名}}` 引用，在顶栏切换当前环境。
- **脚本与插件**：请求可配置发送前（Pre Request）和收到响应后（Post Request）执行的 JavaScript，用来改写请求、提取登录接口返回的 token 或校验响应；工作区和文件夹也可以挂载多个请求共用的插件。
- **响应预览与历史**：响应区提供 Preview、Header、Request、Tests 和 Timeline 页签，并保留每次发送的响应历史；SSE 与 JSON Lines 流式响应会边到达边显示。
- **导入导出、代码生成与集合运行器**：支持导入 Postman、Insomnia、OpenAPI 和 cURL，导出 Restfox / Postman / Insomnia 集合；Collection Runner 可按顺序运行文件夹或集合里的请求，Generate Client Code 可生成常见语言和客户端的调用代码。

## 为什么要使用 Restfox

接口调试工具越做越重，打开就要登录账号，集合默认同步到厂商云端。在内网、离线或合规要求较高的环境里，这类工具往往用不起来，或者需要把接口地址、令牌和环境变量交给第三方保管。Restfox 不依赖账号体系，Web 版只需一个容器就能运行；请求由服务器发出，不受浏览器跨域限制，也能直接访问服务器所在网络里的接口。

它适合把接口集合当作项目文件来管理的开发者和测试人员：文件工作区把请求、环境变量和响应历史保存为可读的 JSON，可以随代码一起备份，也可以纳入 Git。自托管 Web 版不带账号和权限控制，部署后要自己限制访问范围，具体做法见「安全与访问控制」。

## 使用 Docker 部署 Restfox

Restfox 官方提供了 Docker 镜像，容器里运行 Web 版的 Node.js 服务，浏览器页面、请求代发、gRPC 转发和文件读写都由这个服务完成。部署前准备好 Docker 与 Docker Compose，并规划一个宿主机目录保存集合文件。

接下来用 Docker Compose 配置端口、数据卷和时区，启动服务后在浏览器里新建请求并查看响应。

## 环境要求

本文使用 **`flawiddsouza/restfox:0.42.0`** 版本测试，测试平台 **Ubuntu 24.04**。`0.42.0` 是 Docker Hub 上 2026-10-29 更新的最新稳定标签，版本差异见「标签怎么选」。

| 项目       | 建议                                                   |
| -------- | ---------------------------------------------------- |
| 系统       | Linux（Ubuntu 24.04 测试）                               |
| Docker   | 已安装 Docker Engine 与 **Compose V2**（`docker compose`） |
| 架构       | 仅 **`linux/amd64`**；ARM 服务器需要模拟运行，见常见问题              |
| CPU / 内存 | 单容器 Node.js 服务，1 核 CPU、512 MB 内存即可运行；集合与响应历史较大时适当增加  |
| 磁盘       | 镜像压缩体积约 70 MB（`linux/amd64`），数据目录建议预留 1 GB 以上        |
| 网络       | 服务器与你的电脑在同一局域网；宿主机需能访问要调试的接口                         |
| 工作目录     | `/www/wwwroot/restfox`                               |
| 端口       | 宿主机 **192.168.1.35:4004** → 容器 **4004**              |
| 数据卷      | `./data` → `/app/data`（文件工作区）                        |
| 账号       | 无内置账号和登录；访问控制见「安全与访问控制」                              |
| 工具       | 浏览器；远程访问时另备 `ssh`（见「安全与访问控制」）                        |

表中的 `192.168.1.35` 是本文测试服务器的内网 IP，部署时换成你自己的服务器内网 IP。服务器在公网云上、本地电脑无法直接连到它的内网地址时，把 `ports` 写成 `127.0.0.1:4004:4004`，按「安全与访问控制」用 SSH 隧道访问。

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

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=restfox-docker-deploy)。

服务只使用一个端口，页面、请求代理、文件工作区接口和 gRPC 转发都走这个端口：

| 端口       | 用途                            | 暴露建议                                                               |
| -------- | ----------------------------- | ------------------------------------------------------------------ |
| **4004** | Web 页面、请求代理、文件工作区 API、gRPC 转发 | 绑定服务器内网 IP，只对可信局域网开放；远程访问用 SSH 隧道，长期固定对外则放在带 Basic Auth 的 Nginx 后面 |

## 标签怎么选

新安装使用 **`0.42.0`**，命令里写这个版本标签，不写 `latest`。

| 标签           | 说明                                                                | 是否写入本文命令 |
| ------------ | ----------------------------------------------------------------- | -------- |
| **`0.42.0`** | 2026-10-29 发布的最新稳定版；新增 gRPC 请求（一元与流式调用）和 SSE / JSON Lines 流式响应显示  | **是**    |
| `latest`     | 浮动标签，当前与 `0.42.0` 指向同一镜像摘要，后续发布新版本会改变                             | 否        |
| `0.41.0`     | 2026-10-19 发布；加入集合运行器、代理设置、CA 证书、OAuth 2.0 PKCE，Docker 版开始支持文件工作区 | 否        |
| `0.40.0` 及更早 | 旧版本，不含上述功能                                                        | 否        |

`0.42.0` 与 `latest` 的摘要相同，镜像压缩体积约 70.4 MB，只提供 `linux/amd64` 架构。需要 gRPC 调试或流式响应查看功能时，至少选择 `0.42.0`；使用 Docker 版保存集合时，至少选择 `0.41.0`，因为文件工作区从这一版才开始支持。

完整列表见 [标签列表](https://xuanyuan.cloud/r/flawiddsouza/restfox/tags?xy_from=restfox-docker-deploy)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=restfox-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/flawiddsouza/restfox:0.42.0
```

Ubuntu 24.04 实测：

```text
0.42.0: Pulling from flawiddsouza/restfox
7b229517ed22: Pull complete
3c115bcec1f4: Pull complete
e731957ed974: Pull complete
46f115b2e1ef: Pull complete
d29bc739273a: Pull complete
4f4fb700ef54: Pull complete
977104ac0f67: Pull complete
4d30f727b80d: Pull complete
Digest: sha256:cb049a5555ecc26f0f95926a868d2ed7a679cfbc205a1c74cbe856c20a983968
Status: Downloaded newer image for docker.xuanyuan.run/flawiddsouza/restfox:0.42.0
docker.xuanyuan.run/flawiddsouza/restfox:0.42.0
```

拉取完成后确认本地镜像：

```bash
docker images docker.xuanyuan.run/flawiddsouza/restfox:0.42.0
```

```text
IMAGE                                             ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/flawiddsouza/restfox:0.42.0   cb049a5555ec        294MB         70.4MB
```

## Docker Compose 部署

工作目录：**`/www/wwwroot/restfox`**。宿主机目录 `data` 挂载到容器内 `/app/data`，在界面里创建文件工作区时填写的文件夹路径就是容器内的 `/app/data`。

| 宿主机                   | 容器内         | 用途                     |
| --------------------- | ----------- | ---------------------- |
| `./data`              | `/app/data` | 文件工作区目录：请求集合、环境变量和响应历史 |
| **192.168.1.35:4004** | **4004**    | Web 页面与接口服务；只监听服务器内网地址 |

### 1. 创建目录并写入 compose.yaml

```bash
sudo mkdir -p /www/wwwroot/restfox/data
sudo chown -R "$USER":"$USER" /www/wwwroot/restfox
cd /www/wwwroot/restfox
cat > compose.yaml <<'EOF'
services:
  restfox:
    image: docker.xuanyuan.run/flawiddsouza/restfox:0.42.0
    container_name: restfox
    restart: unless-stopped
    ports:
      - "192.168.1.35:4004:4004"
    environment:
      TZ: Asia/Shanghai
    volumes:
      - ./data:/app/data
EOF
```

| 配置        | 作用                                                                                                  |
| --------- | --------------------------------------------------------------------------------------------------- |
| `image`   | `flawiddsouza/restfox:0.42.0` 的轩辕镜像坐标                                                               |
| `ports`   | 宿主机 **192.168.1.35:4004** → 容器 **4004**；把 `192.168.1.35` 换成服务器内网 IP，只允许本机访问时写 `127.0.0.1:4004:4004` |
| `volumes` | 宿主机 `./data` → 容器 `/app/data`，文件工作区写入这里                                                             |
| `TZ`      | 容器时区，日志时间按北京时间显示；页面里的时间以浏览器为准                                                                       |
| `restart` | 容器异常退出或宿主机重启后自动拉起                                                                                   |

容器内监听端口由环境变量 `PORT` 控制，默认是 `4004`。如果只改宿主机端口，改 `ports` 冒号左边的数字即可；如果要同时改容器内端口，例如在 `environment` 里加 `PORT: 8080`，`ports` 右边也要写成 `8080`。


### 2. 启动服务

```bash
cd /www/wwwroot/restfox
docker compose up -d
docker compose ps
docker compose logs --tail 50
```

Ubuntu 24.04 实测：

```text
[+] up 2/2
 ✔ Network restfox_default Created   0.3s
 ✔ Container restfox       Started   2.2s
```

`docker compose ps`：

```text
NAME      IMAGE                                             COMMAND                  SERVICE   CREATED          STATUS         PORTS
restfox   docker.xuanyuan.run/flawiddsouza/restfox:0.42.0   "docker-entrypoint.s…"   restfox   10 seconds ago   Up 8 seconds   192.168.1.35:4004->4004/tcp
```

`docker compose logs --tail 50`：

```text
restfox  |
restfox  | > restfox-web-standalone@0.0.0 start
restfox  | > node app.js
restfox  |
restfox  | Restfox running on port http://localhost:4004
```

日志出现 `Restfox running on port http://localhost:4004`，说明容器里的 Node 服务已经启动；`docker compose ps` 中的端口映射应为 `192.168.1.35:4004->4004/tcp`。

### 3. 在服务器本机验证

```bash
curl -I http://192.168.1.35:4004
```

Ubuntu 24.04 实测：

```text
HTTP/1.1 200 OK
X-Powered-By: Express
Accept-Ranges: bytes
Cache-Control: public, max-age=0
Last-Modified: Thu, 29 Oct 2026 17:23:18 GMT
ETag: W/"3e0-1a188afff70"
Content-Type: text/html; charset=UTF-8
Content-Length: 992
Date: Tue, 29 Dec 2026 14:10:11 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

返回 `HTTP/1.1 200 OK` 表示页面可以正常响应。容器只监听 `192.168.1.35`，在服务器上访问 `http://127.0.0.1:4004` 不会连通，这是端口绑定的结果。

### 4. 从局域网电脑打开页面

在同一个局域网的另一台电脑上打开浏览器，访问 `http://192.168.1.35:4004`，不需要 SSH 隧道。页面能打开、请求能发送，说明端口绑定和局域网链路都正常。

如果浏览器打不开，先在服务器上执行 `curl -I http://192.168.1.35:4004`：返回 `200 OK` 说明容器本身正常，问题在防火墙、云安全组或网段限制。来源只应对可信内网放行；服务器在公网或需要远程访问时，按「安全与访问控制」处理。

## 浏览器首次初始化

在浏览器访问 `http://192.168.1.35:4004` 后，按下面的顺序完成第一次调试。

### 1. 打开页面与默认工作区

首次打开页面，Restfox 不需要登录，会自动创建一个名为 `My Collection` 的默认工作区并直接进入。左上角是 `Workspaces > My Collection` 面包屑和「Switch」按钮；顶栏右侧依次是「Theme: Light」、「Environment」及当前环境下拉框（默认「Default」）、「Import」、「Export」、「Plugins」、「Settings」、「Logs」和 GitHub 星标数。左侧是「Filter」搜索框和「+」按钮，空集合时提示可以在列表里右键新建请求或文件夹；中间是狐狸标志和「Create a new request」，下方四个图标分别用于创建 HTTP、GraphQL、WebSocket 和 gRPC 请求。

![Restfox 首次访问：进入默认工作区 My Collection，中间提示 Create a new request，顶栏含 Environment、Import、Export、Plugins、Settings](https://img.xuanyuan.cloud/docker/blog/restfox/restfox-1.webp)

默认的 `My Collection` 工作区数据存在当前浏览器的 IndexedDB 里，不写宿主机的 `data` 目录。要把集合保存为服务器上的 JSON 文件，按下一步新建文件工作区；只做临时调试，可以直接跳到「新建请求」。

### 2. 创建文件工作区

点击左上角面包屑里的「Workspaces」进入工作区列表，顶部有「Add Workspace」、「Open File Workspace」和「Backup & Restore」三个入口。点「Add Workspace」，在「New Workspace」弹窗里填写工作区名称，类型保持「In Filesystem (Git Friendly)」，然后在「Choose a folder」的「Folder Path」输入 `/app/data`，点「Create」。

也可以点「Browse」打开「Browse Folders」弹窗：在顶部「Path」输入框填 `/app/data` 后点「Go」，确认目录内容，再点「Select This Folder」返回弹窗。

`/app/data` 可以是空目录，也可以是之前创建过的工作区目录。目录里已有其他文件而没有 `restfox.json` 时，创建会报错 `Given folder path is not empty and does not have a Restfox collection`，换一个空目录或清理该目录即可。创建成功后，`/app/data` 下会生成工作区配置 `restfox.json` 和一个默认忽略响应历史、消息文件的 `.gitignore`。

弹窗里的另一个类型「In Application」把数据保存在当前浏览器的本地存储里，换浏览器或清理站点数据后就看不到，所以容器部署建议选择「In Filesystem (Git Friendly)」。下面第 3、4 步的截图在默认的 `My Collection` 工作区里完成，文件工作区里的按钮位置和操作相同。

### 3. 新建请求

在左侧请求列表空白处右键，或点击搜索框右侧的「+」按钮，选择「Create」菜单里的「HTTP Request」（也可以直接点中间「Create a new request」下的 HTTP 图标）。弹窗「New Request」的「Name」默认是 `New Request`，可以保留默认，也可以改成容易辨认的名称，例如 `获取用户`，然后点「Create」。

![Restfox 新建请求：New Request 弹窗，Name 输入框默认填 New Request，右下角为 Create 按钮](https://img.xuanyuan.cloud/docker/blog/restfox/restfox-2.webp)

下面的截图保留了默认名称 `New Request`，不改名不影响后面的操作。

### 4. 发送请求并查看响应

新建的请求会打开在右侧工作区。顶部左侧是请求方法下拉框，默认 `GET`；中间是 URL 输入框，占位文字为「Enter request URL」；下方页签依次是「Body」、「Query」、「Header」、「Auth」、「Script」、「Docs」；右侧是「Send」按钮（或按 `Ctrl+Enter`）。响应区在右侧，空状态提示「Send request to see response here」。

![Restfox 请求面板：GET 方法与 Enter request URL 输入框，下方是 Body、Query、Header、Auth、Script、Docs 页签和 Send 按钮](https://img.xuanyuan.cloud/docker/blog/restfox/restfox-3.webp)

以公开测试接口 `https://jsonplaceholder.typicode.com/users/1` 为例，把地址填进 URL 输入框，点击「Send」。请求由容器里的服务发出，响应返回后右侧显示结果，顶部有状态码 `200 OK`、耗时和响应大小；下方页签为「Preview」、「Header」、「Request」、「Tests」、「Timeline」，「Preview」里是格式化后的 JSON 响应正文。

![Restfox 发送请求：GET https://jsonplaceholder.typicode.com/users/1 返回 200 OK、1.04 s、509 B，Preview 显示 JSON 响应](https://img.xuanyuan.cloud/docker/blog/restfox/restfox-4.webp)

「Header」查看响应头，「Request」查看实际发出的请求内容，「Tests」查看测试脚本结果，「Timeline」查看重定向与各阶段耗时。请求名称、方法、URL 和 Body 的改动会自动保存，没有单独的保存按钮。

### 5. 确认数据写到了哪里

回到服务器查看数据目录：

```bash
ls -la /www/wwwroot/restfox/data
```

上面的演示在默认的 `My Collection` 工作区里完成，数据存在浏览器的 IndexedDB 中，因此这个目录此时是空的：

```text
total 8
drwxr-xr-x 2 root root 4096 Dec 29 13:51 .
drwxr-xr-x 3 root root 4096 Dec 29 13:52 ..
```

按「创建文件工作区」建好「In Filesystem (Git Friendly)」工作区并在其中新建请求后，目录里才会出现 `restfox.json`、`.gitignore` 和 `<请求名>.json`。这些 JSON 文件就是集合本体，重启或重建容器后仍然保留。

## 接口调试常用功能

### 1. 环境变量

点击顶栏的「Environment」，打开标题为「Environment (JSON Format) — 工作区名」的弹窗。点「Add Environment」并输入环境名称，例如 `dev`，在右侧 JSON 编辑区写入键值对：

```json
{
    "baseUrl": "https://jsonplaceholder.typicode.com",
    "token": ""
}
```

点「Done」保存，再在顶栏「Environment」右侧的下拉框里选择 `dev`。之后请求的任意文本输入框都可以用 `{{baseUrl}}` 这样的写法引用变量，例如把 URL 写成 `{{baseUrl}}/users/1`。环境变量按 `"key": "value"` 定义，改值时回到这个弹窗编辑即可。

文件工作区的环境变量保存在 `data/_environments/` 目录下，与请求文件放在一起。

### 2. 脚本与插件

请求面板的「Script」页签分为「Pre Request」和「Post Request」两块编辑区，使用 JavaScript，可用的接口以 `rf.` 开头：`rf.request.*` 在发送前读写请求，`rf.response.*` 在收到响应后读取响应，`rf.setEnvVar(name, value)` 写入环境变量。编辑区上方有「References」和代码片段下拉菜单，「Post Request」旁边还有「Generate Test Scripts」按钮，可以生成基础测试脚本。

例如上面的 `New Request` 请求发送成功后，在「Post Request」中写入：

```javascript
const data = rf.response.getBodyJSON()
rf.setEnvVar('userName', data.name)
```

再次发送后，环境里会多出 `userName` 变量，后续请求可以用 `{{userName}}` 引用。顶栏「Plugins」打开插件管理器，管理全局插件和工作区插件；集合项的右键菜单里也有「Plugins」入口。插件写法和请求脚本一致，适合放多个请求共用的逻辑。

### 3. 流式响应与响应历史

服务端返回 `text/event-stream` 或 JSON Lines 时，响应会边到达边显示，每条事件带上到达时间；OpenAI、Anthropic、Gemini 或 Ollama 的流式回答还会拼接成纯文本显示。点击「Stop」、请求超时或连接中断时，已经收到的内容会保留在页面上。

点击响应区顶部的时间文字可以打开响应历史菜单，切换历史响应、重命名当前响应或清空历史。历史记录保存在请求文件旁边的 `.responses.json` 文件里，随集合一起备份。

### 4. 导入导出、代码生成与集合运行器

顶栏「Import」支持从 Restfox、Postman、Postman URL、Insomnia / Insomnium、OpenAPI、OpenAPI URL 导入；侧栏菜单里的「cURL Import」可以直接粘贴一条 `curl` 命令生成请求。顶栏「Export」可以导出 Restfox、Postman 或 Insomnia 集合。

「Send」右侧的下拉菜单里有「Generate Client Code」，选择语言和客户端后可以复制生成的调用代码。在侧栏的集合或文件夹上右键，可以选择「Run Collection」或「Run Folder」，用集合运行器按顺序执行其中的请求。

### 5. gRPC 与 WebSocket 请求

侧栏「+」菜单里的「gRPC Request」用于创建 gRPC 请求。在「Proto」页签选择通过服务反射（Server reflection）或添加 `.proto` 文件获取方法列表，再从地址栏的方法选择器里选方法；「Metadata」页签填写元数据，「Auth」页签配置认证。一元调用点「Send」即可看到回复，流式调用按界面提示使用「Start」、「Send message」和「End stream」。浏览器里直接打开的官方 Web 版不能发送 gRPC，自托管 Web 版和桌面端可以，因为调用由服务端发起。

「WebSocket」用于创建 Socket 请求。面板左上角的类型下拉框默认是「WS」，切到「IO v4」（或「IO v3」、「IO v2」）就变成 Socket.IO 客户端；填好 URL 后点「Connect」，即可收发消息。

### 6. 设置与版本

顶栏「Settings」打开设置弹窗，顶部显示当前版本与构建号，例如 `Running v0.42.0 (e776d9e)`。弹窗分为「User Interface」、「Request / Response」、「Advanced」三个分页：

- 「User Interface」：侧栏宽度、请求与响应面板比例（未改动时显示 `Default`）、「Show Tabs」、「Hide Password Fields」和「Editor Indent Size」；底部「Reset Widths」只重置宽度，「Reset All」恢复全部默认。
- 「Request / Response」：全局「Global User Agent」、「Request Timeout (ms)」（`0` 表示不超时）、「CA Certificates」、「Disable SSL Verification」和「Proxy」（`System`、`Off`、`Custom`）。
- 「Advanced」：「Disable Page View Analytics Tracking」和「Remove Iframe Sandbox Restriction」。

弹窗底部写明「Changes you make here will be auto saved」，改完点「Done」关闭。

![Restfox 设置弹窗：Running v0.42.0，User Interface 分页含 Sidebar Width、Request Panel Ratio、Response Panel Ratio、Show Tabs、Hide Password Fields 与 Editor Indent Size](https://img.xuanyuan.cloud/docker/blog/restfox/restfox-5.webp)

自签证书、请求超时和代理的配置见常见问题 Q7、Q8。

## 数据持久化、备份与升级

### 1. 数据放在哪里

创建文件工作区后，数据全部位于容器的 `/app/data`，对应宿主机的 `/www/wwwroot/restfox/data`。常见文件如下：

| 文件或目录                  | 内容                                                            |
| ---------------------- | ------------------------------------------------------------- |
| `restfox.json`         | 工作区配置，创建文件工作区时生成                                              |
| `.gitignore`           | 创建文件工作区时生成，默认忽略 `*.responses.json`、`*.messages.json`、`.env` 等 |
| `<请求名>.json`           | 单个请求：方法、URL、参数、请求头、Body、认证与脚本                                 |
| `<文件夹名>/_.json`        | 文件夹配置：文件夹级请求头、认证与脚本                                           |
| `<请求名>.responses.json` | 该请求的响应历史                                                      |
| `_environments/`       | 环境变量文件                                                        |

`docker compose down` 只删除容器和网络，不会删除宿主机上的 `./data` 目录；数据只有在手动删除该目录时才会丢失。

### 2. 备份与恢复

备份前不需要停服务，直接打包数据目录：

```bash
cd /www/wwwroot/restfox
sudo tar -czf "restfox-data-$(date +%F).tar.gz" data
```

需要恢复时，先停止容器，把当前目录改名留底，再解压备份并重新启动。下面以 2026-12-29 生成的备份为例：

```bash
cd /www/wwwroot/restfox
docker compose stop
sudo mv data "data-old-$(date +%F-%H%M)"
sudo tar -xzf restfox-data-2026-12-29.tar.gz
docker compose start
```

文件工作区是「Git Friendly」的设计，把 `data/` 目录纳入 Git 仓库也能追踪请求和环境变量的变更，生成的 `.gitignore` 会跳过响应历史等易变文件。工作区列表页上的「Backup & Restore」提供界面内的导出与导入，适合给「In Application」类型的工作区做备份。

### 3. 升级

1. 按上面的方法备份 `data` 目录和 `compose.yaml`。
2. 修改 `compose.yaml` 中 `image` 的版本标签，例如把 `0.42.0` 改成新版本。
3. 执行下面的命令拉取新镜像并重建容器。

```bash
cd /www/wwwroot/restfox
docker compose pull restfox
docker compose up -d
```

升级后打开页面，确认原有工作区、请求和环境变量都能正常读取。需要回退时，把 `image` 改回旧标签，重新执行 `docker compose pull restfox` 和 `docker compose up -d`，必要时按「备份与恢复」的步骤还原 `data` 目录。

## 安全与访问控制

Restfox 的 Web 服务没有登录、密码或令牌校验，进入页面的人可以使用全部功能：在文件工作区的路径选择器里浏览容器目录、通过请求代理从服务器发起访问、调用 gRPC，以及读取容器内可读的文件。如果把 **4004** 直接映射到公网，任何人都能借你的服务器发请求，并看到容器内可读的文件。本文的 Compose 因此绑定服务器内网 IP，只在可信局域网内使用；需要远程访问时用 SSH 隧道，长期固定对外则加 Nginx Basic Auth。

### 1. 局域网访问与来源限制

Compose 里写的是 `192.168.1.35:4004:4004`，容器端口只发布到服务器的内网地址，同一局域网内能访问 `192.168.1.35` 的设备可以免登录使用 Restfox。只建议在受信任的局域网这样用，并在路由器、交换机 ACL 或云安全组上把来源限制为可信网段。

不要写成 `"4004:4004"`：冒号前省略地址等于监听 `0.0.0.0`，服务器有公网网卡时等于直接对外暴露。另外，Docker 发布的端口通常会绕过 ufw、firewalld 的默认入站规则，宿主机防火墙不一定拦得住，来源限制要放在上游网络设备或云安全组上。


### 2. SSH 隧道（远程或云服务器）

服务器不在同一局域网，或只想让当前这台电脑访问时，把 `compose.yaml` 的 `ports` 改回 `"127.0.0.1:4004:4004"` 并执行 `docker compose up -d` 重建容器，让端口只监听回环地址。

然后在本地电脑的终端执行端口转发，把服务器上的 `127.0.0.1:4004` 映射到本机的 `4004` 端口：

```bash
ssh -N -L 4004:127.0.0.1:4004 用户名@服务器IP
```

命令执行后保持这个终端窗口打开，在浏览器访问 `http://127.0.0.1:4004`。按 `Ctrl+C` 结束命令即可关闭隧道，隧道关闭后外部无法访问。如果 Docker 就装在本机，例如 Linux 桌面或 macOS 上的 Docker Desktop，不需要隧道，直接访问 `http://127.0.0.1:4004`。

### 3. Nginx 反向代理加 Basic Auth（长期从外部访问）

需要固定网址长期访问时，可以在宿主机 Nginx 上增加一个站点，用 HTTPS 和 Basic Auth 挡在 Restfox 前面。先安装 `htpasswd` 并创建账号文件：

```bash
sudo apt install -y apache2-utils
sudo htpasswd -c /etc/nginx/.htpasswd restfox
```

在 Nginx 配置目录新增站点，把域名和证书路径换成你自己的：

```nginx
server {
    listen 443 ssl;
    server_name restfox.example.com;

    ssl_certificate     /etc/nginx/ssl/restfox.crt;
    ssl_certificate_key /etc/nginx/ssl/restfox.key;

    client_max_body_size 100m;

    auth_basic           "Restfox";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:4004;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_read_timeout 3600s;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

`proxy_buffering off` 和较长的 `proxy_read_timeout` 用于 SSE 等流式响应和耗时较长的请求，否则 Nginx 默认缓冲和 60 秒读超时会让响应中断；`client_max_body_size` 放宽上传限制，避免较大的文件上传或导入被 Nginx 以 413 拒绝。Nginx 与 Restfox 在同一台机器时，Restfox 保持 `127.0.0.1:4004:4004` 的绑定，`proxy_pass http://127.0.0.1:4004` 才能连到容器端口；Nginx 装在别的机器上时，需要把 `ports` 改为内网可达的地址，并相应修改 `proxy_pass`。

### 4. 只挂载数据目录

文件工作区的目录浏览能看到的范围限于容器内的文件系统。不要把宿主机根目录、`~/.ssh`、`/etc` 或 `/var/run/docker.sock` 挂进容器，容器只挂载 `./data` 即可。

## 备选：docker run

没有 Compose，或只想临时试跑时，可以使用 `docker run`。Compose 已在运行时，先在工作目录执行 `docker compose down`，避免容器名和端口冲突。

```bash
sudo mkdir -p /www/wwwroot/restfox/data

docker run -d \
  --name restfox \
  --restart unless-stopped \
  -p 192.168.1.35:4004:4004 \
  -e TZ=Asia/Shanghai \
  -v /www/wwwroot/restfox/data:/app/data \
  docker.xuanyuan.run/flawiddsouza/restfox:0.42.0
```

只允许服务器本机访问时，把 `-p` 改成 `-p 127.0.0.1:4004:4004`。查看状态与日志：

```bash
docker ps --filter name=restfox
docker logs --tail 50 restfox
```

不需要持久化时，去掉 `-v` 和 `--restart`，用完执行 `docker rm -f restfox`。`docker run` 创建的容器名与 Compose 相同，两者不要同时运行。

## 常见问题

**Q1：为什么别的电脑打不开 `http://192.168.1.35:4004`？**

按顺序检查三处：一是 `compose.yaml` 的 `ports` 是否为 `192.168.1.35:4004:4004`，写成 `127.0.0.1:4004:4004` 时只有服务器本机能连；二是服务器内网 IP 是否变化，本文示例的 `192.168.1.35` 要换成实际地址；三是服务器防火墙或云安全组是否拦截了 4004。服务器在公网云上时，本地电脑访问不到它的内网 IP，改用「安全与访问控制」的 SSH 隧道或 Nginx。

**Q2：页面里请求 `localhost` 或内网地址失败？**

Web 版的请求由容器里的 Node 服务发出，`localhost` 指的是容器自身，不是你本地电脑，也不是宿主机。要访问宿主机上的服务，先在 `compose.yaml` 里增加 `extra_hosts`：

```yaml
services:
  restfox:
    # 其余配置保持不变
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

重建容器后把请求地址写成 `http://host.docker.internal:端口`。宿主机上的服务需要监听 `0.0.0.0` 或 Docker 网桥地址，只监听 `127.0.0.1` 时容器访问不到。访问其他内网机器时直接填它的内网 IP。

**Q3：换浏览器或清理站点数据后，工作区不见了？**

创建时类型选了「In Application」，数据存在当前浏览器的本地存储（IndexedDB）里，与容器和宿主机目录无关。改用「In Filesystem (Git Friendly)」，文件夹填 `/app/data`，数据就会写入挂载的 `data` 目录。

**Q4：容器重建后集合还在吗？**

使用文件工作区并挂载 `./data:/app/data` 时，`docker compose down`、`docker compose up -d` 或升级镜像都不会动 `data` 目录。文件工作区从 `0.41.0` 起才支持，旧镜像没有这项功能，升级到 `0.42.0` 后按本文步骤创建即可。

**Q5：在 ARM 服务器上拉取报 `no matching manifest for linux/arm64` 或启动报 `exec format error`？**

镜像只发布了 `linux/amd64`。ARM 服务器开启 QEMU 模拟后，可以在 `compose.yaml` 的服务里加 `platform: linux/amd64` 运行，但速度较慢；长期使用建议换 x86_64 服务器，或直接用桌面客户端。Apple Silicon 的 Mac 使用 Docker Desktop 时同样需要 `platform: linux/amd64`。

**Q6：`docker compose ps` 显示 Up，但页面打不开？**

先看日志是否出现 `Restfox running on port http://localhost:4004`，再确认 `docker compose ps` 的端口映射与 `compose.yaml` 一致：绑定内网 IP 时是 `192.168.1.35:4004->4004/tcp`，绑定回环时是 `127.0.0.1:4004->4004/tcp`。改了 `PORT` 的话，检查 `ports` 右边的容器端口是否与它一致。仍打不开时，用实际绑定地址在服务器本机测试，例如 `curl -I http://192.168.1.35:4004`，返回 `200 OK` 说明容器正常，问题在访问链路（防火墙、安全组或隧道）。

**Q7：请求自签证书的接口报 SSL 错误？**

打开「Settings」的「Request / Response」分页，临时勾选「Disable SSL Verification」，或在「CA Certificates」里添加自签 CA 证书。gRPC、WebSocket 和 Socket.IO 也跟随这两项设置以及代理设置。

**Q8：怎么让 Restfox 通过代理访问接口？**

在「Settings」的「Request / Response」分页找到「Proxy」，有三种模式：「System」使用容器环境变量 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`，把变量写进 `compose.yaml` 的 `environment` 并在改完后重建容器；「Off」直连；「Custom」填写 http / https / socks5 地址、账号密码和绕过列表。代理对 HTTP 请求、脚本、WebSocket 与 Socket.IO 生效，gRPC 也使用同一套设置。

**Q9：经过 Nginx 后流式响应中断、长请求超时或上传报 413？**

检查反向代理配置：`proxy_buffering off` 避免响应被缓冲，`proxy_read_timeout` 调大到覆盖请求耗时，`client_max_body_size` 调大上传限制。默认的 60 秒读超时和 1 MB 上传限制都可能中断正常请求。

**Q10：创建文件工作区时报 `Given folder path is not empty and does not have a Restfox collection`？**

`/app/data` 对应宿主机 `data` 目录，里面已经有别的文件，但没有 `restfox.json`，Restfox 不会接管非空目录。清空 `data` 目录后重试，或换一个空目录：比如在宿主机新建 `data/api`（容器内对应 `/app/data/api`），再在界面里选择这个文件夹。

**Q11：宿主机 `data` 里的文件属主是 root，可以改吗？**

镜像没有指定运行用户，容器里的 Node 进程以 root 身份运行，写入的文件默认属于 root。日常备份用 `sudo` 执行即可。`compose.yaml` 里的 `chown` 只是把目录交给当前用户，容器里的 root 进程仍能读写；如果手工把目录改成其他用户，需要先确认容器进程仍可写入。

## 命令速查

```bash
# 拉取镜像
docker pull docker.xuanyuan.run/flawiddsouza/restfox:0.42.0

# Compose 启停（ports 绑定服务器内网 IP）
cd /www/wwwroot/restfox
docker compose up -d
docker compose ps
docker compose logs --tail 50
docker compose restart
docker compose down

# 服务器本机验证
curl -I http://192.168.1.35:4004

# 浏览器访问
# http://192.168.1.35:4004

# 远程访问：ports 改回 127.0.0.1:4004:4004 并重新 up -d 后，在本地执行
ssh -N -L 4004:127.0.0.1:4004 用户名@服务器IP

# 查看数据目录
ls -la /www/wwwroot/restfox/data

# 备份
sudo tar -czf "restfox-data-$(date +%F).tar.gz" data

# 升级
docker compose pull restfox
docker compose up -d
```

`docker compose down` 不会删除宿主机的 `data` 目录，只有手动删除该目录才会丢失集合。

## 延伸阅读

| 资源                                                                                                            | 链接                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| [flawiddsouza/restfox 镜像页](https://xuanyuan.cloud/r/flawiddsouza/restfox?xy_from=restfox-docker-deploy)       | [https://xuanyuan.cloud/r/flawiddsouza/restfox](https://xuanyuan.cloud/r/flawiddsouza/restfox?xy_from=restfox-docker-deploy)           |
| [flawiddsouza/restfox 标签列表](https://xuanyuan.cloud/r/flawiddsouza/restfox/tags?xy_from=restfox-docker-deploy) | [https://xuanyuan.cloud/r/flawiddsouza/restfox/tags](https://xuanyuan.cloud/r/flawiddsouza/restfox/tags?xy_from=restfox-docker-deploy) |
| [GitHub · flawiddsouza/Restfox](https://github.com/flawiddsouza/Restfox)                                      | <https://github.com/flawiddsouza/Restfox>                                                                                              |
| [Docker Hub · flawiddsouza/restfox](https://hub.docker.com/r/flawiddsouza/restfox)                            | <https://hub.docker.com/r/flawiddsouza/restfox>                                                                                        |
| [Restfox 官方文档](https://docs.restfox.dev/)                                                                     | <https://docs.restfox.dev/>                                                                                                            |
| [Restfox 插件文档](https://docs.restfox.dev/plugins/introduction.html)                                            | <https://docs.restfox.dev/plugins/introduction.html>                                                                                   |
| [Restfox gRPC 文档](https://docs.restfox.dev/grpc.html)                                                         | <https://docs.restfox.dev/grpc.html>                                                                                                   |
| [官方 docker-compose.yml](https://github.com/flawiddsouza/Restfox/blob/v0.42.0/docker-compose.yml)              | <https://github.com/flawiddsouza/Restfox/blob/v0.42.0/docker-compose.yml>                                                              |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=restfox-docker-deploy)                                        | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=restfox-docker-deploy)                                             |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/restfox-docker-deploy?xy_from=restfox-docker-deploy)

*本文基于 [flawiddsouza/restfox:0.42.0](https://xuanyuan.cloud/r/flawiddsouza/restfox?xy_from=restfox-docker-deploy)，以 **0.42.0** 版本测试，测试平台 **Ubuntu 24.04** Linux。*


