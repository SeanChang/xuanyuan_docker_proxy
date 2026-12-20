# Harbor 配置 Docker 镜像源：把专属域名填成代理端点，一次配置多个上游仓库

![Harbor 配置 Docker 镜像源：把专属域名填成代理端点，一次配置多个上游仓库](https://img.xuanyuan.cloud/docker/blog/harbor/harbor-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: Harbor,Docker 镜像源,代理缓存,Proxy Cache,私有仓库,轩辕镜像 | 发布时间: 2026-12-10 21:55:16*

> Harbor 自带的代理缓存本来就能当镜像加速层用，前提是它连得上上游。这篇写的是把轩辕镜像的专属域名填进「仓库管理」的端点 URL，再建一个开了代理缓存的项目，docker.io、ghcr.io、gcr.io、quay.io、nvcr.io 各建一条。顺带说清手册里「新建远程仓库」这个叫法在 2.x 界面上对应哪两个按钮。

Harbor 装好之后，通常会遇到第二个麻烦。

第一个麻烦是装，第二个是它去上游拉镜像的时候拉不动。Harbor 自己不带镜像，`docker pull` 最终都要回到 docker.io、ghcr.io 这些地方取，取不回来，前面配的证书、项目、机器人账号都没意义。

这篇解决的就是这一段：把 Harbor 的上游换成一条国内链路。客户端什么都不用改，还是拉你自己的 Harbor 域名。

## 这层缓存本来就在 Harbor 里

Harbor 从 2.0 开始带代理缓存，也就是 Proxy Cache。

原理不复杂：建一个项目，指到一个上游仓库；有人拉这个项目下的镜像，Harbor 先看本地有没有，没有就去上游取，存一份，下次直接用。

所以缓存在 Harbor 里本来就有一层，缺的只是「上游是谁」。默认上游是 `https://registry-1.docker.io`，这台机器出不去，或者被限流，缓存就永远是空的。

我们要做的，只是把这个上游换掉。

## 第一步：先确认手上的专属域名

登录 [轩辕镜像](https://xuanyuan.cloud/?xy_from=harbor-blog)控制台，侧栏点「专属域名」，页面上会列出十几条地址，一条对应一个上游仓库。

主域名是这种形式：

```
https://xxxxxx.xuanyuan.run
```

带后缀的那几条，前缀里多一段标识，各管一个仓库：

```
https://xxxxxx-ghcr.xuanyuan.run
https://xxxxxx-gcr.xuanyuan.run
https://xxxxxx-quay.xuanyuan.run
https://xxxxxx-nvcr.xuanyuan.run
```

这些地址是专业版的，好处是免登录：不用在 Harbor 里填任何账号密码，也不用担心上游 token 过期。端点配置里那两栏认证可以直接留空，省掉一个长期维护的隐患。

免费版能拉，但不给专属域名，不适合做固定上游。几十台机器、CI 都挂在一个端点后面，公共地址的排队会被放大。

## 第二步：在「仓库管理」里加一个端点

登录 Harbor 后台，切到系统管理，左侧菜单找「仓库管理」，点进去，右上角「新建目标」。

手册上这一步写作「新建远程仓库」，第一次照着找会愣一下。2.x 的中文界面里没有这个按钮，实际是两个动作：先在这里加一个端点，再回项目页建一个开了代理缓存的项目。认「仓库管理」这一页就对了。

表单里有几个字段要填。

提供商选 `Docker Hub`，它对应 docker.io。

名称随你，建议直接写 `docker.io`，后面建项目时不容易对错。

端点 URL 填 `https://xxxxxx.xuanyuan.run`，就是第一步那条主域名。

访问 ID 和密钥留空。专属域名本身已经和你的账号绑定，Harbor 把请求转过来就完成了鉴权，不需要再挂一份凭证。

两个容易出错的地方。

一是端点 URL 只填到域名，别在后面加 `/v2`。Harbor 自己会拼这一段，你再补一次就变成 `/v2/v2/`，保存时并不报错，等到第一次拉镜像才看到 404，很容易怀疑到域名头上。

二是 `https://` 不能省。少写协议头，Harbor 会当成 http 去连，报的是网络错误。

保存后 Harbor 会自己去 ping 一下端点。这一步失败，通常是 Harbor 那台机器出不去网，不是域名的问题。

## 第三步：建一个开了代理缓存的项目

端点有了，还得有一个项目去用它。

左侧菜单进「项目」，右上角「新建项目」。项目名建议填 `docker.io`，跟端点同名，回头对日志方便。

表单最下面有个「代理缓存」开关，打开，下拉框里选刚建的那个端点。

这一步是整件事的关键。开关不开，这个项目就是个普通项目，只能往里 push；开了，它才变成「从上游取、顺便存一份」的角色。

顺手把访问级别定一下。内部用的选私有，客户端要先 `docker login`；对全公司开放就选公开。

还有个默认值要知道：每个代理缓存项目都挂一条 7 天的标签保留策略，7 天没被拉过的缓存会被清掉。这是防磁盘撑爆的，不建议直接关。

## 第四步：从 Harbor 拉一次

路径的规律是：你的 Harbor 域名，加项目名，加原来的镜像路径。

```
docker pull harbor.yourdomain.com/docker.io/library/nginx:latest
```

对应关系是这样的：

- `harbor.yourdomain.com` 是你自己的 Harbor
- `docker.io` 是刚才建的项目名
- `library/nginx:latest` 是镜像在 Docker Hub 上的原始路径

第一次拉会慢一些，Harbor 得先替你去上游取，取完存本地。第二次开始走缓存，速度跟本地仓库没区别。

一个细节：刚拉完去看项目里的镜像列表，可能还是空的。列表刷新有延迟，不是没拉到，`docker images` 里能看到就说明链路通了。

GHCR 那类上游同理，项目名写 `ghcr.io`，路径换成原始路径：

```
docker pull harbor.yourdomain.com/ghcr.io/owner/image:tag
```

## 五个上游各排一条

Harbor 的提供商下拉里有现成的几项，建法都一样，只是端点 URL 换一条。

docker.io 用主域名，提供商选 Docker Hub。ghcr.io 用 `-ghcr` 那条，选 GitHub Container Registry。gcr.io 用 `-gcr`，选 Google Container Registry。quay.io 用 `-quay`，选 Quay。

nvcr.io 用 `-nvcr`。NVIDIA 的仓库不在下拉列表里，提供商选 `Docker Registry` 这个通用项，URL 照样填带前缀的那条，能用。

每个上游配一条端点、一个项目。名字都按上游域名来，别用 `proxy1`、`cache-a`，半年之后没人记得哪个是哪个。

Harbor 自己的镜像可以在这查：

[https://xuanyuan.cloud/r/goharbor/harbor-core](https://xuanyuan.cloud/r/goharbor/harbor-core?xy_from=harbor-blog)

## 拉不动的时候，按三层查

Harbor 的报错写得含糊，`pull access denied` 和 `connection refused` 可能指向同一个位置。从下往上排能省时间。

第一层，确认 Harbor 那台机器能不能连上专属域名：

```
curl -v https://xxxxxx.xuanyuan.run/v2/
```

返回 200 或者 401 都算通。401 是没带完整镜像路径时的正常回应，不是鉴权失败，别看着 401 就去翻账号。

连不上，是这台机器到外网的问题，跟 Harbor 配置无关。

第二层，看容器日志：

```
docker compose logs core --tail 50
docker compose logs jobservice --tail 50
```

重点看 endpoint、unauthorized、timeout 这几个词，以及报错里带的是不是你配的端点名。拼错一个字母，日志会明确告诉你找不到。

第三层，查公司代理。Harbor 自己走代理出网的话，`*.xuanyuan.run` 得放进 `no_proxy`，不然请求会被代理转到外网再绕回来，超时是必定的。在 `harbor.yml` 的 proxy 段里配，改完跑一遍 `./prepare` 再重启。

402 和 `capacity has use up` 属于另一回事，是流量用完了，跟配置无关。

## 它做不到的三件事

代理缓存项目不能 push，往里推会被拒绝，这是设计如此。要放自己的镜像，另建一个普通项目。

它代理的是镜像，不是网络。Harbor 那台机器完全上不了外网、缓存里又没有的镜像，一样拿不到。

缓存也不是永久仓库。7 天没人拉的标签会被清掉，之后有人拉会重新去上游取，那次取不到就失败。

## 为什么值得这么配

企业的镜像出口通常只有一个，开发机、测试环境、CI 都在这个口子上。

逐台改 `daemon.json`，改十台是十次操作，换一次地址就是十次返工，还改不干净。放在 Harbor 这一层，客户端只认一个域名，出口变成一处，权限、审计、命中率都在自己手上。

我们做这项服务就是对着这个场景：把上游换成国内节点，Harbor 这边一次配好，后面加机器、加项目都不用再碰镜像源。专属域名是把链路固定到你自己的地址，不会跟别人的流量挤在一起。

机器能直连 Docker Hub、也不在乎限流的，这一整篇可以跳过。

## 延伸阅读

- [Harbor 镜像源配置教程（官方手册）](https://xuanyuan.cloud/usage/harbor?xy_from=harbor-blog)
- [Nexus 做 Docker 代理缓存](https://xuanyuan.cloud/usage/nexus?xy_from=harbor-blog)
- [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=harbor-blog)
- [401 认证失败怎么查](https://xuanyuan.cloud/faq/unauthorized-error?xy_from=harbor-blog)
- [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=harbor-blog)

镜像入口｜镜像详情

[https://xuanyuan.cloud/usage/harbor](https://xuanyuan.cloud/usage/harbor?xy_from=harbor-blog) ｜ [https://xuanyuan.cloud/r/goharbor/harbor-core](https://xuanyuan.cloud/r/goharbor/harbor-core?xy_from=harbor-blog)


