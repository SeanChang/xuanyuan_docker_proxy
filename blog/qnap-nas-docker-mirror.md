# 威联通 NAS 配置 Docker 镜像源：Container Station 的自定义存储库怎么加

![威联通 NAS 配置 Docker 镜像源：Container Station 的自定义存储库怎么加](https://img.xuanyuan.cloud/docker/weiliantong/qnap-nas-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: 威联通 NAS,QNAP,Container Station,Docker 镜像源,镜像加速,轩辕镜像,NAS | 发布时间: 2026-12-05 00:27:16*

> 威联通不走 daemon.json，镜像源是一条「自定义存储库」：在 Container Station 里添加、点测试连接看到绿色的「连接成功」、提取映像时把存储库换过来，三步齐了才生效。文中按界面实际字段写了提供商要选「其他」、身份验证保持关闭，并解释配完之后那句「存储库提供商不匹配」到底在说什么。

威联通和群晖在这件事上不是一套做法。

群晖那台要 SSH 进去改 `dockerd.json`，威联通这台从头到尾不用碰命令行。打开 Container Station，左侧菜单点「存储库」，下半页有一块「自定义存储库」，往里添加一条地址，测试连接通过，点应用。然后回到「映像」页提取镜像时，把存储库换成这一条。

三步都做完才算配好。最后一步最容易被跳过，跳过之后的表现是：明明加了一条地址，拉镜像还是从 Docker Hub 走。

## 威联通改的是「存储库」，不是 daemon.json

Container Station 把镜像仓库当成一个可选对象，拉镜像的时候要指定从哪一个存储库拉。所以威联通上不存在「加一条全局镜像源，以后所有 pull 都走它」这回事，官方手册里也没有 `daemon.json` 这一步，配置全部落在「存储库」这个页面里。

想清楚这一点，后面就不会把界面上的字段和群晖那套弄混。[轩辕镜像](https://xuanyuan.cloud/?xy_from=qnap-nas-blog)提供的就是一个可填进「URL」的专属地址，免登录，按拉取的镜像体积计费。

如果这台机器本来就能顺畅地从 Docker Hub 拉镜像，下面这些可以不折腾。

## 第一步，建一条自定义存储库

先确认装了 Container Station，App Center 里能搜到。打开之后，左侧菜单从上往下是概览、应用程序、容器、映像、卷、Kubernetes，再往下一项才是「存储库」，排在「偏好设置」前面。

点进「存储库」，页面分成两块。上面那块标题是「保留的系统默认存储库」，里面躺着 Docker Hub 那一条；下面那块叫「自定义存储库」，右上角有个「+ 添加」。要动的是下面这一块。

弹窗标题是「添加存储库」，字段从上往下六个：

**提供商**是下拉框，要选成「其他」。选错这一项的后果不会当场报出来，是等你回去拉镜像的时候才跳出来。

**名称**随你填，写「轩辕镜像」就行，它只在这个界面里显示。

**URL** 填专属域名，形如 `https://***.xuanyuan.run`，`***` 换成你自己的前缀。`https://` 要带上，专属域名用的是正规证书，下面那个「信任自签名 SSL 证书」不用勾。

**身份验证**默认是关的，关着的时候用户名和密码两个框是灰的，根本填不进去。专属域名免登录，保持关闭就可以；开了反而会被回一个 401。真要用账号密码，URL 得换成 `docker.xuanyuan.run` 那条登录域，两条路别混着走。

填完点「测试连接」。点下去之后弹窗底部靠左那条会变成一行绿色的「连接成功」，没有单独的提示框弹出来。看到这四个字再点「应用」，没看到就别保存。

![威联通 Container Station 的添加存储库窗口：提供商选其他、填名称与 URL、身份验证关闭、连接成功后点应用](https://img.xuanyuan.cloud/docker/usage/weiliantong.jpg)

## 第二步，提取时把存储库换过来

点左侧「映像」，页面右上角两个按钮，「提取」和「导入」。点「提取」。

弹窗叫「提取映像」，四行内容。模式是单选，基本模式和高级模式，留基本模式。存储库是下拉框，默认那条是系统默认的 Docker Hub，要手动换成刚加的「轩辕镜像」。映像是输入框，填 `nginx` 就够，不用带域名。

最下面有个勾选框「将存储库设置为默认设置」。勾上之后，下次提取不用再选一次。

我第一次配的时候没勾。第二次进「提取映像」，看到存储库那栏还是 Docker Hub，以为刚加的地址丢了，回头把「存储库」页翻了一遍才想起来是自己没设默认。

点「提取」，镜像就按这条地址开始下载。

![威联通 Container Station 的提取映像窗口：基本模式、存储库选轩辕镜像、映像填镜像名、勾选设为默认设置](https://img.xuanyuan.cloud/docker/usage/weiliantong2.jpg)

## 「存储库提供商不匹配」在说什么

配完之后最常撞见的一句报错是这个。

威联通不说「这个地址连不上」，它说的是「提供商不匹配」，听着像格式填错了，其实多半是网络或者账号的事。官方手册给的排查顺序有三条，我按自己理解重排一下。

**先看 DNS。**&#x63A7;制面板里把 DNS 改成手动，填 `114.114.114.114` 和 `223.5.5.5`。威联通的域名解析有时候会落到路由器给的那台地址上，改这两条最快。

**再看专属域名有没有流量。**&#x6CA1;流量的时候服务端回的是 `402 Payment Required`，威联通收到这个响应，把「这个地址现在不能用」翻译成了「提供商不匹配」。这条最容易被漏掉，因为报错文案一个字都没提流量。充值之后重试即可，见 [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=qnap-nas-blog)。

**最后看防火墙。**&#x624B;册给的判断方法是 SSH 上去执行 `curl -v docker.xuanyuan.run`。

这里补一句手册没写透的地方。如果那条命令解析出来的是 `198.18.x.x` 这种地址，它不太像防火墙的表现。防火墙拦人是直接不通，不会给你一个假地址。`198.18.0.0/15` 这个段是 Clash、mihomo 一类代理软件默认拿来当 fake-ip 的，也就是说本地有东西接管了 DNS 查询。NAS 上装过代理，或者路由器把 DNS 转给了代理，都会得到这个结果。先把代理关掉再 `curl` 一次，能通了就与防火墙无关。

还有一条是我自己踩的：回头确认「提供商」那一栏是不是还停在 Docker Hub。没改成「其他」，URL 填的又是自己的地址，拉取时同样报这一句。

## 命令行拉取要带完整坐标

Container Station 的存储库是给界面用的。SSH 进威联通之后敲短名，走的还是 Docker Hub 那条，界面里选的存储库不会跟过去，所以要带完整坐标：

```bash
docker pull ***.xuanyuan.run/nginx
```

Docker Hub 的官方库镜像，`library` 这一段不能省：

```bash
docker pull ***.xuanyuan.run/library/redis:7.4
```

拉下来的镜像会出现在「映像」页面，接着照常建容器。要是界面和命令行都拉不下来，把报错原文留着提交工单，比描述现象有用。

加速按实际拉下来的镜像体积计费，不按请求次数。NAS 上常见的 Immich、Jellyfin、各种 AI 前端，镜像动辄一两个 GB，装之前看一眼账户里还剩多少。

## 延伸阅读

- [威联通 NAS 配置教程（官方手册）](https://xuanyuan.cloud/usage/weiliantong?xy_from=qnap-nas-blog)
- [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=qnap-nas-blog)
- [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=qnap-nas-blog)
- [群晖 NAS 的镜像源配置（改 dockerd.json 那套）](https://xuanyuan.cloud/blog/synology-nas-docker-mirror?xy_from=qnap-nas-blog)
- [飞牛 NAS 的镜像源配置（加速源拖到首位）](https://xuanyuan.cloud/blog/feiniu-nas-docker-mirror?xy_from=qnap-nas-blog)

镜像入口｜镜像详情

[https://xuanyuan.cloud/usage/weiliantong](https://xuanyuan.cloud/usage/weiliantong?xy_from=qnap-nas-blog) ｜ [https://xuanyuan.cloud/r/library/redis](https://xuanyuan.cloud/r/library/redis?xy_from=qnap-nas-blog)


