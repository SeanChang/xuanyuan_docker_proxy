# 轩辕镜像 Docker Hub Helm Chart 拉取教程：用 helm pull 加速拉取与安装

![轩辕镜像 Docker Hub Helm Chart 拉取教程：用 helm pull 加速拉取与安装](https://img.xuanyuan.cloud/docker/blog/helm-chart/helm-chart-mirror-cover.webp)

*分类: Docker部署教程 | 标签: Helm Chart,Docker Hub,轩辕镜像,镜像加速,Kubernetes,helm pull,OCI | 发布时间: 2026-12-26 14:08:16*

> 轩辕镜像支持 Docker Hub 上以 OCI 形式存放的公开 Helm Chart，bitnamicharts/kafka 这类仓库可以直接用 helm pull 拉取、用 helm install 装进 Kubernetes 集群，登录域和专业版专属域名都能用。本文说明怎么区分 Chart 和容器镜像、两种域名的写法、版本标签与 digest 标签的区别，以及 Chart 装好之后业务镜像还要在哪里配置加速。

Kubernetes 上装 Kafka、PostgreSQL、Redis 这类组件，很多人用 Helm Chart。Docker Hub 上也有现成的 Chart 仓库，比如 Bitnami 的 `bitnamicharts/kafka`。

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=helm-chart-mirror) 加速拉取容器镜像，大家已经习惯了改个仓库域名然后 `docker pull`。但 Chart 不是容器镜像，对着 `bitnamicharts/kafka` 执行 `docker pull` 是拉不下来的。

轩辕镜像支持 Docker Hub 上以 OCI 形式存放的公开 Helm Chart，拉取和安装换成 `helm pull`、`helm install` 就行。下面把用法和容易踩的坑说清楚。

## 先看仓库类型，别看名字

Docker Hub 上 Chart 仓库和容器镜像仓库常常是分开的命名空间，名字又长得很像，判断时看仓库类型，不要看名字里有没有 helm。

- [bitnamicharts/kafka](https://xuanyuan.cloud/r/bitnamicharts/kafka?xy_from=helm-chart-mirror)：Helm Chart。详情页标题写 Helm Chart，命令区给的是 `helm pull` 和 `helm install`。
- [bitnami/kafka](https://xuanyuan.cloud/r/bitnami/kafka?xy_from=helm-chart-mirror)：容器镜像，用 `docker pull`。
- [alpine/helm](https://xuanyuan.cloud/r/alpine/helm?xy_from=helm-chart-mirror)：Helm 客户端镜像，本身还是容器镜像，不是 Chart。

![仓库类型对照：bitnamicharts/kafka 是 Helm Chart，用 helm pull；bitnami/kafka 是容器镜像，用 docker pull；alpine/helm 是 Helm 客户端镜像，不能替代本机 Helm](https://img.xuanyuan.cloud/docker/blog/helm-chart/helm-chart-mirror-type.webp)

在轩辕镜像站内搜索时，Chart 仓库会标成「Helm Chart」。想直接找现成的公开 Chart，可以翻[公开 Helm Chart 目录](https://xuanyuan.cloud/helm-charts?xy_from=helm-chart-mirror)，目前收录了 19 个组织、287 个 Chart。

## 本机先有 Helm 客户端

Chart 的拉取和安装都由本机的 Helm 命令完成，先确认机器上能运行：

```bash
helm version
```

能打印出版本号就行。如果提示找不到 `helm`，按 [Helm 官方安装说明](https://helm.sh/docs/intro/install/) 装好再回来。`alpine/helm` 是含 Helm 的容器镜像，不能代替本机的 Helm 客户端去安装 Chart。

这类 Chart 以 OCI 工件形式存放，命令里直接写 `oci://` 地址，不用先 `helm repo add`。

## 写法一：登录域，先登录再拉

登录域是 `docker.xuanyuan.run`，认证用的是镜像账户和镜像密码，账户信息在个人中心查看。

1. 登录仓库：

```bash
helm registry login docker.xuanyuan.run
```

按提示输入镜像账户和镜像密码。脚本里可以这样把密码传进去：

```bash
echo 镜像密码 | helm registry login docker.xuanyuan.run -u 镜像账户 --password-stdin
```

1. 拉取 Chart 包：

```bash
helm pull oci://docker.xuanyuan.run/bitnamicharts/kafka --version 32.4.3
```

`32.4.3` 只是示例，实际换成标签页上的 Chart 版本号。登录配置的详细说明见[登录认证教程](https://xuanyuan.cloud/usage/login?xy_from=helm-chart-mirror)。

1. 要直接装进集群，把 `pull` 换成 `install`：

```bash
helm install my-release oci://docker.xuanyuan.run/bitnamicharts/kafka --version 32.4.3
```

## 写法二：专业版专属域名，免登录

开通专业版专属域名后，拉取可以不带登录凭据，把主机名换成自己的专属域名：

```bash
helm pull oci://xxx.xuanyuan.run/bitnamicharts/kafka --version 32.4.3
helm install my-release oci://xxx.xuanyuan.run/bitnamicharts/kafka --version 32.4.3
```

`xxx` 换成个人中心里的专属域前缀。官方手册里有时写成 `***.xuanyuan.run`，指的是同一个地址。还没开专属域名的，可以先看[免费版与专业版的区别](https://xuanyuan.cloud/faq/free-vs-pro?xy_from=helm-chart-mirror)，具体步骤见[专属域名配置教程](https://xuanyuan.cloud/usage/nologin?xy_from=helm-chart-mirror)。

页面上同时保留了官方对照地址，主机是 `registry-1.docker.io`，方便核对：

```bash
helm pull oci://registry-1.docker.io/bitnamicharts/kafka --version 32.4.3
```

## 版本标签和 digest 标签怎么拉

![标签能否安装对照：版本标签与 digest 标签可用 helm pull 或 helm install，.sig、.att、.metadata、-metadata、sha256- 等附属标签不能安装](https://img.xuanyuan.cloud/docker/blog/helm-chart/helm-chart-mirror-tags.webp)

普通版本号这样拉：

```bash
helm pull oci://docker.xuanyuan.run/bitnamicharts/kafka --version 32.4.3
```

标签页里还有一种 digest 标签，名字形如 `sha256-<64位十六进制>`。拉这种标签时，命令要写成 `@sha256:<同一段十六进制>`，不要写成 `--version sha256-...`：

```bash
helm pull oci://docker.xuanyuan.run/bitnamicharts/kafka@sha256:<64位十六进制>
```

那串十六进制从该 Chart 的标签页复制，不要手填猜测值。例子可以看 [kafka 标签页](https://xuanyuan.cloud/r/bitnamicharts/kafka/tags?xy_from=helm-chart-mirror)。

## 附属标签不能安装

标签页里混着一批签名、证明和元数据标签，它们不是可安装的 Chart 版本：

- `.sig`
- `.att`
- `.metadata`
- `*-metadata`
- metadata 或 attestation 对应的 `sha256-*` 标签

选到这些标签时，页面会提示这个标签不能安装 Chart，改用版本号，或者改用这个版本对应的 Chart digest。对照示例见 [postgresql 标签页](https://xuanyuan.cloud/r/bitnamicharts/postgresql/tags?xy_from=helm-chart-mirror)。

## Chart 装进集群后，业务镜像还要另配加速

这一步最容易被当成故障。

![Helm Chart 拉取与安装流程：登录域与专属域名两种写法共用 helm pull、helm install，Chart 装好后节点拉取 bitnami/\* 业务镜像需按 Containerd 或 K3s 另配加速](https://img.xuanyuan.cloud/docker/blog/helm-chart/helm-chart-mirror-flow.webp)

`helm install` 只负责把 Chart 里的 Kubernetes 资源提交给集群。Chart 跑起来之后，集群节点会按 Chart 里的配置去拉 Kafka、PostgreSQL、Redis 这些真正干活的镜像，常见来源是 `bitnami/*`。这些镜像由节点拉取，走的是节点的镜像源配置，和 Helm 仓库不是一回事。

节点上没配加速时，常见表现是 Pod 一直起不来，事件里报 `ImagePullBackOff` 或 `ErrImagePull`。按集群类型配置即可：

- [K8s Containerd](https://xuanyuan.cloud/usage/containerd?xy_from=helm-chart-mirror)
- [K3s](https://xuanyuan.cloud/usage/k3s?xy_from=helm-chart-mirror)

排查时先看 Pod 事件里报错的镜像地址、标签和节点拉取权限，不要急着重装 Chart。

## 几个容易踩的坑

- 对 Chart 仓库执行 `docker pull` 或 `docker run`。Chart 是给 Helm 用的包，不是容器镜像。
- 把 `bitnami/kafka`、`alpine/helm` 当成 Chart。`bitnami/kafka` 是 Kafka 镜像，Kafka 的 Chart 在 `bitnamicharts/kafka`；`alpine/helm` 是 Helm 客户端镜像，本身装不了 Chart。
- 对附属标签执行 `helm pull --version sha256-...`。改用版本号，或者按 `@sha256:` 的写法来拉。
- `helm pull` 已经成功，`helm install` 却报连不上 `localhost:8080`。这是本机连不上 Kubernetes 集群，先检查 kubeconfig 和集群是否可达，跟镜像源没有关系。Chart 包能拉下来，说明仓库这一步已经通了。

## 公开 Chart 目录里有什么

[公开 Helm Chart 目录](https://xuanyuan.cloud/helm-charts?xy_from=helm-chart-mirror)按组织列出常见仓库，19 个组织、287 个 Chart，比较常用的有：

| 组织             | Chart 数 | 常见项目                                           |
| -------------- | ------- | ---------------------------------------------- |
| Bitnami Charts | 119     | Kafka、PostgreSQL、Redis、MongoDB、Nginx、WordPress |
| Wodby          | 47      | Nginx、MariaDB、PostgreSQL、Redis                 |
| Intel          | 31      | 模型服务、边缘视频分析相关 Chart                            |
| GHGA           | 25      | 平台服务相关 Chart                                   |
| CloudPirates   | 20      | Redis、PostgreSQL、RabbitMQ、MongoDB              |
| Apache         | 11      | RocketMQ、SkyWalking、DolphinScheduler           |

每个仓库有哪些版本、哪些标签能装，以仓库页面显示为准。Bitnami Secure 商业线的 `bitnamichartssecure/*` 不在这个目录里。

## 哪些情况适合用

- 机器在国内，直接访问 Docker Hub 的 OCI 仓库超时或者经常中断。
- 同一个 Chart 要装到多个集群，想固定从加速地址拉同一个版本。
- CI 或脚本里要反复 `helm pull` 同一个 Chart，不想每次都去官方源碰运气。

一句话总结：Docker Hub 上的 Helm Chart 用 Helm 命令拉，地址换成轩辕镜像的登录域或专业版专属域名；Chart 装好之后，节点拉业务镜像那一步按 K8s 文档另配。

## 延伸阅读

| 资源                                                                                                      | 链接                                                                                                                               |
| ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [Helm Chart 用法手册](https://xuanyuan.cloud/usage/helm-chart?xy_from=helm-chart-mirror)                    | [https://xuanyuan.cloud/usage/helm-chart](https://xuanyuan.cloud/usage/helm-chart?xy_from=helm-chart-mirror)                     |
| [公开 Helm Chart 目录](https://xuanyuan.cloud/helm-charts?xy_from=helm-chart-mirror)                        | [https://xuanyuan.cloud/helm-charts](https://xuanyuan.cloud/helm-charts?xy_from=helm-chart-mirror)                               |
| [轩辕镜像支持 Helm Chart 吗？](https://xuanyuan.cloud/faq/helm-chart?xy_from=helm-chart-mirror)                 | [https://xuanyuan.cloud/faq/helm-chart](https://xuanyuan.cloud/faq/helm-chart?xy_from=helm-chart-mirror)                         |
| [bitnamicharts/kafka Chart 页](https://xuanyuan.cloud/r/bitnamicharts/kafka?xy_from=helm-chart-mirror)   | [https://xuanyuan.cloud/r/bitnamicharts/kafka](https://xuanyuan.cloud/r/bitnamicharts/kafka?xy_from=helm-chart-mirror)           |
| [bitnamicharts/kafka 标签列表](https://xuanyuan.cloud/r/bitnamicharts/kafka/tags?xy_from=helm-chart-mirror) | [https://xuanyuan.cloud/r/bitnamicharts/kafka/tags](https://xuanyuan.cloud/r/bitnamicharts/kafka/tags?xy_from=helm-chart-mirror) |
| [登录认证教程](https://xuanyuan.cloud/usage/login?xy_from=helm-chart-mirror)                                  | [https://xuanyuan.cloud/usage/login](https://xuanyuan.cloud/usage/login?xy_from=helm-chart-mirror)                               |
| [专属域名配置教程](https://xuanyuan.cloud/usage/nologin?xy_from=helm-chart-mirror)                              | [https://xuanyuan.cloud/usage/nologin](https://xuanyuan.cloud/usage/nologin?xy_from=helm-chart-mirror)                           |
| [K8s Containerd 镜像加速](https://xuanyuan.cloud/usage/containerd?xy_from=helm-chart-mirror)                | [https://xuanyuan.cloud/usage/containerd](https://xuanyuan.cloud/usage/containerd?xy_from=helm-chart-mirror)                     |
| [K3s 镜像加速](https://xuanyuan.cloud/usage/k3s?xy_from=helm-chart-mirror)                                  | [https://xuanyuan.cloud/usage/k3s](https://xuanyuan.cloud/usage/k3s?xy_from=helm-chart-mirror)                                   |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=helm-chart-mirror)                                      | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=helm-chart-mirror)                                           |
| [Helm 官方安装说明](https://helm.sh/docs/intro/install/)                                                      | <https://helm.sh/docs/intro/install/>                                                                                            |

镜像入口｜镜像详情

[https://xuanyuan.cloud/usage/helm-chart](https://xuanyuan.cloud/usage/helm-chart?xy_from=helm-chart-mirror) ｜ [https://xuanyuan.cloud/r/bitnamicharts/kafka](https://xuanyuan.cloud/r/bitnamicharts/kafka?xy_from=helm-chart-mirror)


