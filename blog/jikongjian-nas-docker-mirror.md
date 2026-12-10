# 极空间 NAS 配置 Docker 镜像源：入口叫「加速器配置」

![极空间 NAS 配置 Docker 镜像源：入口叫「加速器配置」](https://img.xuanyuan.cloud/docker/jikongjian/jikongjian-nas-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: 极空间 NAS,ZSPACE,Docker 镜像源,镜像加速,轩辕镜像,NAS | 发布时间: 2026-12-07 00:51:54*

> 极空间的镜像源不用改配置文件，就在 Docker 客户端的仓库设置里填一条专属域名。麻烦的是手册写的「镜像源配置」在界面上叫「加速器配置」，输入框还自带 https:// 前缀。文中按截图的实际字段写清了每一步，包括点错左侧「设置」、整条地址粘进去报 invalid url 这两个坑。

极空间配镜像源不难，难在找按钮。

手册上写的是「点击镜像源配置标签页」，你打开界面会发现没有这四个字。那条位置上是「加速器配置」。

我第一次照着手册找，来回翻了两遍，以为是系统版本不对。

先把结论放这儿：填一条专属域名，保存，回去搜镜像就行。整个过程不用动任何配置文件，也不用开 SSH。

## 极空间走的是「界面里填一条地址」

同样是 NAS，几家的做法不一样。

群晖要 SSH 进去改 `dockerd.json`，威联通在 Container Station 里建一条自定义存储库，飞牛是在加速源列表里拖到首位。极空间更接近飞牛这一路，就是在一个设置弹窗里填一行地址，点保存。

区别在于，极空间把这条地址叫做「加速器」。

打开这台机器上的 Docker 应用，标题栏就一个 `docker` 单词。左侧菜单从上往下是「容器、Compose、镜像、网络、日志、版本、设置」。

如果你跟大多数人一样，第一反应是点最下面那个「设置」，那就走错了。

## 第一步：镜像 → 仓库 → 右上角那个「设置」

左侧菜单的「设置」是系统设置，里面是日志级别、路径这类东西，翻到底也没有仓库配置。

正确的位置在上面一点。点「镜像」，页面顶部有三个标签：「本地」「常用镜像」「仓库」，切到「仓库」。

然后看这一行的最右边，有一个小按钮写着「设置」，它右边还有一个「自定义拉取」。点「设置」。

![极空间 Docker 的三步路径：左侧点镜像、顶部切到仓库、右上角点设置](https://img.xuanyuan.cloud/docker/usage/jikongjian41.jpg)

两个都叫「设置」，一个管整台机器的 Docker 环境，一个只管仓库。点错了不会报错，只会让你以为手册上写的按钮根本不存在。

## 第二步：一排标签里找「加速器配置」

弹窗打开，标题也是「设置」，上面横着一排按钮：

```
加速器配置   添加私有库   编辑   代理   删除
```

![极空间 Docker 的设置弹窗：横向一排按钮里，第一个就是加速器配置](https://img.xuanyuan.cloud/docker/usage/jikongjian31.jpg)

手册说的「镜像源配置」，就是第一个。

手册那张截图上有行红字，「使用免登录地址的用户点击加速器配置」。那句提示不在界面里，是教程作者自己标上去的。

那句提醒本身是对的。我们的专属域名免登录，不用 `docker login`，所以对号入座就是这一栏。

顺便说一句，同一行里还有「添加私有库」。那是给登录态仓库用的，跟加速器是两条独立的路径，别选错。

## 第三步：只填域名，别把 https:// 一起粘进来

点了「加速器配置」，弹出一个更小的窗口，标题也是「加速器配置」。

里面就一行输入框。注意看输入框的最左边，有一块灰底的 `https://`，那是界面固定好的，右边一段白色才是能编辑的地方。

所以你要填的只有域名本身，形如：

```
xxxxxx.xuanyuan.run
```

前面那一段是你的专属域名前缀，登录后在「专属域名」页能看到。截图里那个 `z3.xuanyuan.dev` 是手册作者的示意地址，真实后缀是 `.run`。

![极空间加速器配置弹窗：输入框左侧的 https:// 是固定前缀，后面才是可编辑的部分](https://img.xuanyuan.cloud/docker/usage/jikongjian51.jpg)

我把整条地址粘进去过一次。白色输入域前面又多出一个 `https://`，保存的时候报了 `invalid url`。回头把前缀删掉，只留域名，才过。

手册里那段话写得容易让人犯迷糊：它说「默认需要添加 https:// 前缀，否则会报 invalid url」，紧接着又说「在一些老版本极空间 NAS 中，不需要 https:// 前缀」。两句都对，只是对象不同。新版本的框里已经有前缀了，你补一个就变成两个；老版本没有那个灰底框，得自己写。

所以遇到 `invalid url`，两种格式各试一次，一次就能试出自己是哪一版。

弹窗里如果连输入框都没有，点下面那个蓝色的「添加URL」，加一行出来再填。填完点「保存」。

## 回去搜一个镜像，看看是不是真的生效

保存之后回到「镜像 → 仓库」，顶部搜索框里敲 `redis` 或者 `nginx`。

能搜出结果，点下载能正常往下走，就说明这条加速地址已经在用了。

按手册的说法，这条路下搜索是可用的。设置弹窗底部那行小字说的是另一件事：「注：私有库只能通过自定义拉取，无法搜索」。那指的是登录态的私有库，免登录的加速地址不受这一条限制。

第一次验证建议拉个小的。`nginx` 几十兆，半分钟就能看到结果。上来就拉几个 G 的 AI 模型，出问题分不清是地址没生效还是网络慢。

## 拉取报错，对这三句

`invalid url` 是地址格式问题，看上一节，多半是 `https://` 重复了。

报 `402 Payment Required`，或者错误信息里出现 `capacity has use up`，是流量用完了。原文长这样：

```
docker pull docker.xuanyuan.run/redis
Using default tag: latest
Error response from daemon: unknown: {"errors":[{"code":"PAYMENT_REQUIRED",
"message":"capacity has use up","detail":[{"Type":"repository",
"Name":"library/*","Action":"pull"}]}]}
```

这条跟配置无关，充流量就好。

第三种是卡在 `Pulling from library/xxx` 一直不动，或者超时。先回头看一眼域名那一段有没有打错字母，`xuanyuan.run` 和 `xuanyuan.cloud` 是两个不同的东西，前者是拉取地址，后者是站点。

## 用命令行的话，路径要写全

界面里配的加速器只对 Docker 应用那个界面生效。

如果你在这台机器上开了 SSH，习惯敲命令，短名还是走默认那条，界面里选的加速器不会跟过去。两种写法：

```bash
docker login docker.xuanyuan.run
docker pull docker.xuanyuan.run/redis:7
```

登录只是把凭证存下来，地址该带还得带，不会因为登录过就自动补上。嫌麻烦就不登录，直接写全：

```bash
docker pull docker.xuanyuan.run/redis:7
```

不需要账号的场景，第二种更省事。拉下来的东西会出现在「本地」标签里，接着照常建容器。

## 顺带说一句配置来源

我们做这项服务的原因很直接：国内的机器直连 Docker Hub 经常拉不动，NAS 上装个 Immich 或者 Jellyfin，镜像一两个 G，卡在半路最费时间。

专属域名是把这条链路固定到一个你自己的地址上，比公共地址好记，也不容易和别人的流量挤在一起。要拿的话登录 [轩辕镜像](https://xuanyuan.cloud/?xy_from=jikongjian-nas-blog)，侧栏里有一项就叫「专属域名」。

能正常拉 Docker Hub 的机器，这一整篇都可以跳过。

## 延伸阅读

- [极空间 NAS 配置教程（官方手册）](https://xuanyuan.cloud/usage/jikongjian?xy_from=jikongjian-nas-blog)
- [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=jikongjian-nas-blog)
- [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=jikongjian-nas-blog)
- [群晖 NAS 的镜像源配置（改 dockerd.json 那套）](https://xuanyuan.cloud/blog/synology-nas-docker-mirror?xy_from=jikongjian-nas-blog)
- [威联通 NAS 的镜像源配置（自定义存储库）](https://xuanyuan.cloud/blog/weiliantong-nas-docker-mirror?xy_from=jikongjian-nas-blog)
- [绿联 NAS 的镜像源配置（两代界面）](https://xuanyuan.cloud/blog/lvlian-nas-docker-mirror?xy_from=jikongjian-nas-blog)

镜像入口｜镜像详情

[https://xuanyuan.cloud/usage/jikongjian](https://xuanyuan.cloud/usage/jikongjian?xy_from=jikongjian-nas-blog) ｜ [https://xuanyuan.cloud/r/library/redis](https://xuanyuan.cloud/r/library/redis?xy_from=jikongjian-nas-blog)


