# 国内 Docker 镜像源哪个好？轩辕镜像、DaoCloud、腾讯云和华为云怎么选

![国内 Docker 镜像源哪个好？轩辕镜像、DaoCloud、腾讯云和华为云怎么选](https://img.xuanyuan.cloud/docker/blog/zhihu/zhihu-1.webp)

*分类: Docker部署教程 | 标签: Docker,镜像源,镜像加速,轩辕镜像,DaoCloud,腾讯云,华为云,SWR | 发布时间: 2026-12-26 13:20:44*

> 同一个镜像加速地址，在腾讯云 CVM 上能用，换到家里 NAS 却可能超时。本文按 2026 年 12 月各家公开说明，比较轩辕镜像、DaoCloud、腾讯云内网源和华为云 SWR 的适用范围、镜像写法与限制，并附轩辕镜像热门镜像下载测试：约 50 MB/s，最快 100 MB/s。

同一个镜像加速地址，在腾讯云 CVM 上能用，换到家里 NAS 却可能超时。多数时候不是地址失效了，而是这四家服务本来就不在同一个层面：

- [轩辕镜像](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026)、DaoCloud 是公网可用的镜像加速服务，笔记本、家里 NAS、任一家云的服务器都能连。
- 腾讯云的 `mirror.ccs.tencentyun.com` 和华为云 SWR 加速器只在各自的云内生效，离开那个环境就用不了。

所以「哪个好」没有统一答案。先看 Docker 跑在哪里，再决定用谁。

## 先看你的 Docker 跑在哪里

![国内 Docker 镜像源选择决策图：公网主机、腾讯云、华为云、保留原始路径四种场景对应的入口](https://img.xuanyuan.cloud/docker/blog/zhihu/zhihu-2.webp)

**普通公网主机、家里 NAS、笔记本，要拉 Docker Hub 以及 GHCR、K8s 等镜像，先试[轩辕镜像](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026)。** 注册后个人中心会给一个专属域名 `xxx.xuanyuan.run`，写进 `daemon.json` 的 `registry-mirrors` 就能用，不用改镜像名。热门镜像下载测试中，速度约 50 MB/s，最快能到 100 MB/s。

**机器就在腾讯云 VPC 内，优先用腾讯云内网源。** CVM、轻量应用服务器都支持，地址是 `https://mirror.ccs.tencentyun.com`，免费，但只走内网，公网机器访问不了。TKE 集群创建节点时会自动配好。

**用华为云容器产品做个人开发，去 SWR 控制台复制加速地址。** 地址按区域给，只覆盖部分常用开源镜像，对 Docker 版本也有要求，后面细说。

**手里有一批现成的 Compose 文件，想保留原始镜像全路径、统一加个前缀，可以试 DaoCloud。** 写法是 `m.daocloud.io/docker.io/library/nginx:alpine`，不过它有白名单和限流，用之前先核对。

## 四家服务有什么区别

| 服务                                                                    | 入口                                           | 谁能用                     | 能加速什么                          | 主要限制                                                        |
| --------------------------------------------------------------------- | -------------------------------------------- | ----------------------- | ------------------------------ | ----------------------------------------------------------- |
| [轩辕镜像（专业版）](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026) | 个人专属域名 `xxx.xuanyuan.run`                    | 公网，任意网络环境               | Docker Hub、GHCR、GCR、Quay、K8s 等 | 按流量计费，50 GB 流量 ¥8/年起；按请求计次，超限返回 429                         |
| 轩辕镜像（免费体验节点）                                                          | `docker.xuanyuan.me`                         | 公网，无需登录                 | 仅 Docker Hub                   | 每小时 100 次、每天 1,000 次请求；无 SLA，不建议用于生产或 CI                    |
| DaoCloud 公共镜像                                                         | `m.daocloud.io/` 前缀，或 `docker.m.daocloud.io` | 公网，主要面向中国大陆             | 白名单内的 Docker Hub 及其他仓库         | 白名单机制；IP 限流 100 并发、500 请求/分钟；禁用 catalog 与 tags/list；缓存 30 天 |
| 腾讯云内网源                                                                | `https://mirror.ccs.tencentyun.com`          | 仅腾讯云内网（CVM、轻量应用服务器、TKE） | Docker Hub                     | 只支持内网访问，不支持公网；离开腾讯云无效                                       |
| 华为云 SWR 加速器                                                           | SWR 控制台「镜像加速器」按区域复制                          | 仅华为云容器产品内               | 部分常用开源镜像                       | 仅限个人开发，禁止再次封装或商用；不支持 `docker search`；推荐 Docker 18.06～28.5   |

几点容易忽略的细节：

- **[轩辕镜像专业版](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026)**&#x6CE8;册后就有专属域名，不需要 `docker login`。只有直接写 `docker.xuanyuan.run/...` 走公共登录域时，才需要执行一次 `docker login docker.xuanyuan.run`，账号密码在个人中心查看。
- **轩辕镜像免费版**是给临时体验用的。它只认 Docker Hub，且按 API 请求次数限流，一次 `docker pull` 会拆成多次请求。超限返回 `429` 后要等冷却，不要挂着 CI 反复重试。
- **DaoCloud** 从 2024 年 6 月 18 日起启用白名单。只发构建产物没有源码的镜像，以及非正经开源项目、星标过低的镜像，都不在支持范围。官方建议把拉取任务放到凌晨 1 点到 7 点，工作日 9 点到 11 点、14 点到 17 点最拥挤。
- **腾讯云**这个地址是内网镜像源，不是公网加速器。填进公网机器、家里 NAS 的 `daemon.json`，结果只会是超时。
- **华为云**加速器目前覆盖华南-广州、华北-北京四、华东-上海一、华北-乌兰察布一、华东-上海二、华东二、西南-贵阳一，具体以控制台为准。

## 同一个镜像，四家分别怎么写

以 Docker Hub 的 `nginx:alpine` 为例，原始镜像是 `docker.io/library/nginx:alpine`：

| 写法                                                                        | Compose 里的 `image` 值                           |
| ------------------------------------------------------------------------- | ---------------------------------------------- |
| Docker Hub 原始地址                                                           | `docker.io/library/nginx:alpine`               |
| 轩辕镜像（替换 Hub 域名）                                                           | `docker.xuanyuan.run/library/nginx:alpine`     |
| [轩辕镜像专业版](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026)（专属前缀） | `xxx.xuanyuan.run/library/nginx:alpine`        |
| DaoCloud（加前缀，官方推荐）                                                        | `m.daocloud.io/docker.io/library/nginx:alpine` |
| DaoCloud（替换域名）                                                            | `docker.m.daocloud.io/library/nginx:alpine`    |
| 腾讯云、华为云内网源                                                                | 镜像名保持 `nginx:alpine`，在 `daemon.json` 里配 mirror |

前两种写法适合只想换仓库地址的场景，比如模板里已经把仓库前缀单独做成变量 `image: ${REGISTRY}/library/nginx:alpine`，把 `REGISTRY` 换掉就行。

DaoCloud 的两种写法不要混用：`docker.m.daocloud.io` 用于 `registry-mirrors` 透明加速，`m.daocloud.io/` 用于给完整镜像名加前缀。把 `m.daocloud.io` 填进 `registry-mirrors`，或者把 `docker.m.daocloud.io` 当路径前缀，都会拼出不存在的镜像地址。

腾讯云和华为云是 mirror 机制，镜像名保持原样，不需要、也不应该把加速域名写进 `image`。

## 轩辕镜像能跑多快

![轩辕镜像热门镜像下载测试：约 50 MB/s，最快 100 MB/s，1 GB 镜像理论耗时约 20 秒](https://img.xuanyuan.cloud/docker/blog/zhihu/zhihu-3.webp)

在轩辕镜像的热门镜像下载测试里，速度约 50 MB/s，最快的测试能到 100 MB/s。

换成时间更直观：1 GB 左右的镜像，按 50 MB/s 算理论约 20 秒，按 100 MB/s 算约 10 秒。这个数字不含解压、写盘和重试开销，小镜像还会受建立连接、拉取清单等固定耗时影响，所以实际时间会有出入。晚高峰、跨运营商或镜像层特别大时，速度也会往下掉。

为什么没把四家放到同一张图里比速度？腾讯云和华为云的入口只在各自云内网可用，拿公网机器测不到真实值；DaoCloud 有白名单和限流，要测的镜像未必在支持列表里；再加上不同时间、不同出口差异很大，强行排个名次意义不大。所以这里只给轩辕镜像这一组实测数字，其他三家按适用场景选，不按跑分选。

## 怎么配置

### 轩辕镜像

1. 打开 [轩辕镜像](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026) 注册，在个人中心复制专属域名 `xxx.xuanyuan.run`。
2. 写入 `/etc/docker/daemon.json`。Docker Desktop 用户打开 Settings → Docker Engine，改同一段 JSON。

```bash
sudo mkdir -p /etc/docker
cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "registry-mirrors": ["https://xxx.xuanyuan.run"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

1. 验证配置并拉取一次：

```bash
docker info | grep "Registry Mirrors" -A 3
docker pull nginx:alpine
```

`registry-mirrors` 只负责 Docker Hub。要拉 `ghcr.io`、`registry.k8s.io`，K8s 节点得在 containerd 里配置 `xxx-ghcr.xuanyuan.run` 这类带后缀的专属域名，Docker 的 `daemon.json` 对集群节点不生效。具体写法见 [使用手册](https://xuanyuan.cloud/usage?xy_from=docker-mirror-which-2026)。

### DaoCloud

透明加速写法：

```json
{
  "registry-mirrors": ["https://docker.m.daocloud.io"]
}
```

加前缀写法，直接改 Compose：

```yaml
services:
  web:
    image: m.daocloud.io/docker.io/library/nginx:alpine
```

用之前先确认目标镜像在白名单内，并避开工作日下午的高峰时段。

### 腾讯云和华为云

腾讯云 CVM、轻量应用服务器把内网地址写进 `daemon.json`：

```json
{
  "registry-mirrors": ["https://mirror.ccs.tencentyun.com"]
}
```

华为云在 SWR 控制台进入「镜像加速器」，复制当前区域地址后写入 `daemon.json`。如果装的是 Docker 29 及以上，拉取失败时按官方说明在同一份配置里关闭 containerd snapshotter：

```json
{
  "registry-mirrors": ["你从 SWR 控制台复制的加速地址"],
  "features": { "containerd-snapshotter": false }
}
```

改完执行 `sudo systemctl restart docker` 生效。

## 常见问题

**地址配好了，`docker pull` 还是超时？**

先看跑 Docker 的机器在哪。腾讯云、华为云的地址出了自家云就不通；`registry-mirrors` 也只管 Docker Hub，拉 GHCR 或 K8s 镜像要在 containerd 里另配。报错里保留域名和状态码，比继续换源有用。

**403 和 429 分别是什么意思？**

403 多半是权限或范围问题，比如 DaoCloud 的镜像不在白名单、华为云加速器不在支持区域。429 是限流，DaoCloud 是 IP 并发或请求频率超了，轩辕镜像免费节点是小时或天请求数超了。遇到 429 别连续重试，越试冷却越久。

**华为云 Docker 29 拉取为什么失败？**

SWR 加速器不支持 referrers 接口，而 Docker 28 及以上默认会调用它。按上面的配置关掉 `containerd-snapshotter`，或者把 Docker 换到推荐的 18.06～28.5。另外加速器不支持 `docker search`，拉取前要写明确 tag。

**为什么两台机器拉同一个 `latest`，拿到的版本不一样？**

标签是可变的，缓存同步也有时间差。DaoCloud 的 manifest 内存缓存 1 小时，缓存内容保留 30 天；其他镜像源也有类似机制。生产环境用明确版本号或 digest，不要用 `latest` 追版本。

**免费的就够用吗？**

偶尔拉一次 Docker Hub 够用。CI、批量拉取、团队共用不够，免费节点请求数更紧，也没有可用性承诺。[轩辕镜像专业版](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026)给专属域名和全仓库支持，50 GB 流量 ¥8/年起，新人 ¥2.9 起。

## 最后怎么选

- **个人开发、家里 NAS、公网服务器**：[轩辕镜像专业版](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026)最省事，专属域名配一次，Docker Hub、GHCR、K8s 都能覆盖；热门镜像下载测试约 50 MB/s，最快 100 MB/s。
- **腾讯云上的机器**：先用 `mirror.ccs.tencentyun.com`，免费且走内网，但只在腾讯云内有效。
- **华为云上的容器产品**：按区域复制 SWR 加速器地址，注意镜像范围和 Docker 版本；生产镜像建议同步到自己的 SWR 仓库。
- **想保留原始路径、批量给旧清单加前缀**：DaoCloud 的 `m.daocloud.io/` 能少改不少文件，但要先核对白名单和限流，别把它当生产环境的唯一入口。
- **团队正式发布与回滚**：公共入口只用来获取和验证镜像，部署过的那一版同步到自己的仓库（如 Harbor）并记录 digest。

## 延伸阅读

- [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=docker-mirror-which-2026)
- [免费版与专业版的区别](https://xuanyuan.cloud/faq/free-vs-pro?xy_from=docker-mirror-which-2026)
- [429 限流说明](https://xuanyuan.cloud/faq/429-rate-limit-error?xy_from=docker-mirror-which-2026)
- [registry-mirrors 为何不生效](https://xuanyuan.cloud/faq/registry-mirrors-not-working?xy_from=docker-mirror-which-2026)
- [DaoCloud public-image-mirror 项目说明](https://github.com/DaoCloud/public-image-mirror)
- [腾讯云 Docker 软件源文档](https://cloud.tencent.com/document/product/213/8623)
- [华为云 SWR 镜像加速器文档](https://support.huaweicloud.com/usermanual-swr/swr_01_0045.html)

镜像入口｜镜像详情

[https://xuanyuan.cloud](https://xuanyuan.cloud/?xy_from=docker-mirror-which-2026) ｜ [https://xuanyuan.cloud/r/library/nginx](https://xuanyuan.cloud/r/library/nginx?xy_from=docker-mirror-which-2026)


