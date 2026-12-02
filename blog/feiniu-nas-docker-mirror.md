# 飞牛 NAS 配置 Docker 镜像源：fnOS 加速源设置与不生效排查

![飞牛 NAS 配置 Docker 镜像源：fnOS 加速源设置与不生效排查](https://img.xuanyuan.cloud/docker/feiniu/feiniu-nas-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: 飞牛 NAS,fnOS,Docker 镜像源,镜像加速,轩辕镜像,NAS,私有化部署 | 发布时间: 2026-11-25 00:34:48*

> 飞牛 fnOS 是基于 Debian 的国产 NAS 系统，Docker 应用里可以给镜像仓库添加加速源，拉取 Docker Hub 镜像时先走这个地址。本文将介绍如何在 fnOS 的「加速源设置」里填入轩辕镜像专属域名、把加速源拖到首位并保存重启，再给出拉取不生效时的排查顺序，适合家用 NAS、旧机改造和小主机自建存储等场景。

飞牛装好之后，打开 Docker 应用，在「镜像仓库」里搜一个镜像，列表能搜出来，点下载却一直卡在拉取。这一般不是镜像不存在，而是拉取那一段连不上 Docker Hub。

fnOS 的 Docker 应用里自带「加速源设置」。填一个地址进去，拉取就会先走这个地址，既不用改系统配置文件，也不用重启整台 NAS。

这篇写三件事：这个加速源管哪些镜像、地址怎么填、填完为什么常常不生效。下面的按钮名称和界面位置，都以飞牛 Docker 应用里的实际显示为准。

## 飞牛 fnOS 和它自带的 Docker

飞牛私有云 fnOS 是国产的 NAS 操作系统，基于 Linux 内核的 Debian 发行版开发，个人使用免费，支持 x86 硬件，闲置的 PC 和小主机都能装。它自带 Docker 应用，容器、Compose、本地镜像和镜像仓库都在一个图形界面里管。

因为这个 Docker 是系统自带的，配置镜像源不需要另外安装 Docker，也不需要跑 Linux 上那套一键安装脚本。要动的只有加速源这一处。

先把范围说清楚：加速源只影响 Docker Hub（`docker.io`）的镜像拉取。`ghcr.io`、`quay.io`、`registry.k8s.io` 上的镜像不经过这里，这部分放到后面单独讲。

## 面板里原本就有三条

点开「加速源设置」，面板里通常已经有三条：一条 `https://cr...` 开头的地址、一条「默认加速器」、一条 `docker`。这些是系统预置的。

新添加的地址默认排在列表最后。列表的顺序就是尝试顺序，排在前面的先被请求，所以加完还要把它拖到最上面。

面板底部有一行提示，「可拖拽调整顺序，提高加速源的优先级」。列表条目左边那个三条横线的图标，就是拖拽手柄。

## 先拿到专属域名

1. 打开 [轩辕镜像](https://xuanyuan.cloud/?xy_from=feiniu-nas-docker-mirror) 注册并登录。
2. 开通专业版，50 GB 是 ¥8/年。专属域名需要账户里有已支付的订单，并且有可用流量。
3. 在左侧菜单打开「专属域名」，复制形如 `***.xuanyuan.run` 的那一条。

这里要填专属域名，不要填 `docker.xuanyuan.run`。原因就在界面上：添加加速源的弹窗只有「URL」和「备注」两个字段，没有填账号密码的地方。`docker.xuanyuan.run` 是登录域，拉取前得先执行 `docker login`；专属域名免登录，正好对上这个弹窗能填的东西。

## 填进去，一共四步

**第一步，进加速源设置。**

打开飞牛的 Docker 应用，点左侧的「镜像仓库」，再点右上角的「设置」，在下拉里选「加速源设置」。

![飞牛 fnOS Docker 应用：左侧菜单为概览、容器、Compose、本地镜像、镜像仓库、网络，右上角为设置按钮](https://img.xuanyuan.cloud/docker/usage/feiniu1.jpg)

**第二步，添加一条地址。**

点面板上的「+ 添加」，弹出「添加加速源」。在「URL」里填 `https://***.xuanyuan.run`，把 `***` 换成你自己的前缀。「备注」可以写「轩辕镜像」，以后好认。

![飞牛 fnOS 添加加速源弹窗：URL 与备注两个输入框，底部为取消和确定](https://img.xuanyuan.cloud/docker/usage/feiniu2.jpg)

`https://` 这三个字符不能省。少写协议头，飞牛会直接报「镜像源地址无效」，地址连列表都进不去。填完点「确定」。

**第三步，拖到最上面。**

按住新加的那一条，把它拖到列表最顶部。列表顶部那条，应该是你自己的域名。

**第四步，保存并重启。**

点面板右下角的「保存并重启 Docker」。

## 最常漏掉的是第四步

「确定」只负责把地址加进列表、关掉弹窗。把这份列表写进容器引擎、让改动真正生效的，是右下角的「保存并重启 Docker」。

只点了「确定」就去下载镜像，地址虽然留在列表里，容器引擎那边还没换过来。这一步漏掉，前面填得再对也没用。

同一个下拉菜单里还有「代理设置」。这两项是两件不同的事，各改各的。如果这台 NAS 所在的网络本来要走代理，先把代理调通，再看加速源；两处一起改，出了问题分不清是哪一处引起的。

## 怎么判断生没生效

最直接的办法是在「镜像仓库」里搜一个体积小的镜像，比如 `hello-world` 或者 `alpine`，点下载。很快就能下完，说明拉取这一段通了。

要更确定一些，可以按域名直接拉一次。飞牛开了 SSH 的话，命令是：

```bash
docker pull ***.xuanyuan.run/library/alpine:3.20
```

`***` 换成你的专属前缀，`library` 不能省。Docker Hub 的官方库镜像在加速坐标里要带这一段，去掉就找不到这个镜像。

另一条路是看配置有没有被读到：

```bash
docker info | grep -A 5 "Registry Mirrors"
```

输出里出现 `https://***.xuanyuan.run`，说明容器引擎已经认了这个地址。

## 报错对照

| 现象                                         | 常见原因                            | 处理                                                                                                                |
| ------------------------------------------ | ------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| 提示「镜像源地址无效」                                | URL 没带 `https://`               | 补上协议头，重新保存一次                                                                                                      |
| 402 Payment Required，`capacity has use up` | 账户流量用尽                          | 充值后重试，细节见 [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=feiniu-nas-docker-mirror)        |
| 401 Unauthorized                           | 加速源里填了登录域 `docker.xuanyuan.run` | 换成专属域名，见 [401 认证失败](https://xuanyuan.cloud/faq/unauthorized-error?xy_from=feiniu-nas-docker-mirror)               |
| `manifest unknown`                         | 镜像名或标签写错，或该标签已被删除               | 核对大小写和标签，见 [manifest unknown](https://xuanyuan.cloud/faq/manifest-unknown-error?xy_from=feiniu-nas-docker-mirror) |
| 搜得到，下载还是慢                                  | 搜索本身不走加速，只有拉取才走                 | 按上文两步验证，确认配置已保存并重启                                                                                                |

最后一条要多说一句。「镜像仓库」这个页面同时干了搜索和下载两件事：列表能不能出来，说明的是搜索通不通；加速源配得对不对，要看点了下载之后的那一次拉取。

## 偶尔失败一次，不代表配置错了

用短名拉取的时候，Docker 是先请求加速源列表里的第一条，拿到回应就结束；第一条不通才会往下试，全都不通才回退官方地址。

所以偶尔失败一次，可能只是那一次网络抖了。判断配置对不对，看的是连续几次的结果，不是单次。同一处反复卡住，再回去核对地址、顺序和保存那一步。

流量这边也是同一道理。加速按拉下来的镜像大小计流量，装一个几 GB 的镜像，占的额度就跟着大。飞牛上常见的影视、相册类应用，镜像都不小，装之前先看一眼账户里还剩多少。

## 要拉 GHCR 上的镜像

加速源不管 `ghcr.io`。这类镜像要在 Compose 里把镜像名写成完整坐标：

```yaml
services:
  app:
    image: ***-ghcr.xuanyuan.run/org/image:tag
```

`***` 仍然是你的专属前缀。飞牛的 Compose 项目会照着 `image` 这一行去拉，不经过加速源列表。

镜像源的配置逻辑在各类 NAS 上是相通的，群晖和极空间的写法可以对照 [使用手册](https://xuanyuan.cloud/usage?xy_from=feiniu-nas-docker-mirror) 里对应机型那一页。

## 延伸阅读

| 资源                                                                                                      | 链接                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| [飞牛 NAS 配置教程](https://xuanyuan.cloud/usage/feiniu?xy_from=feiniu-nas-docker-mirror)                     | [https://xuanyuan.cloud/usage/feiniu](https://xuanyuan.cloud/usage/feiniu?xy_from=feiniu-nas-docker-mirror)                                         |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=feiniu-nas-docker-mirror)                               | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=feiniu-nas-docker-mirror)                                                       |
| [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=feiniu-nas-docker-mirror)            | [https://xuanyuan.cloud/faq/exclusive-domain](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=feiniu-nas-docker-mirror)                         |
| [mirrors 不生效](https://xuanyuan.cloud/faq/registry-mirrors-not-working?xy_from=feiniu-nas-docker-mirror) | [https://xuanyuan.cloud/faq/registry-mirrors-not-working](https://xuanyuan.cloud/faq/registry-mirrors-not-working?xy_from=feiniu-nas-docker-mirror) |
| [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=feiniu-nas-docker-mirror)        | [https://xuanyuan.cloud/faq/traffic-exhausted-error](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=feiniu-nas-docker-mirror)           |
| [支持的仓库范围](https://xuanyuan.cloud/faq/supported-registries?xy_from=feiniu-nas-docker-mirror)             | [https://xuanyuan.cloud/faq/supported-registries](https://xuanyuan.cloud/faq/supported-registries?xy_from=feiniu-nas-docker-mirror)                 |


