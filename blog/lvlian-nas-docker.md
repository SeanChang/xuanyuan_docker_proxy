# 绿联 NAS 配置 Docker 镜像源：UGOS Pro 与老 UGOS 两套界面分别怎么填

![绿联 NAS 配置 Docker 镜像源：UGOS Pro 与老 UGOS 两套界面分别怎么填](https://img.xuanyuan.cloud/docker/usage/synology-nas-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: 绿联 NAS,UGOS Pro,DX4600,Docker 镜像源,镜像加速,轩辕镜像,NAS | 发布时间: 2026-11-27 14:20:17*

> 绿联私有云的 Docker 界面有两代：UGOS Pro 的镜像设置在「加速器配置」里，DX4600 这类老 UGOS 在「镜像源设置」的自定义栏。本文分别给出两条路径的操作步骤、按钮名称与官方手册对不上的地方，并说明配好之后在镜像仓库搜不到镜像该怎么绕（改用公网库直拉）。

绿联 NAS 上装好 Docker 应用，第一个卡住的环节通常不是怎么用容器，是拉不下来。

点下「拉取」，进度条走两步就停住，速度掉到几 KB，过一会儿弹一个 timeout。

镜像源就是用来解这一步的。[轩辕镜像](https://xuanyuan.cloud/?xy_from=lvlian-nas-blog)提供一个专属地址，填进去之后，拉取改走国内节点。问题在于绿联自己有两代界面，配置入口完全不一样，网上教程混着写，照着抄经常找不到按钮。

## 先确认你的界面属于哪一代

判断方法看左侧导航栏就够了。

左侧是「概览、项目、容器、镜像、网络、日志、管理」这一套，右上角还有搜索框和头像，这是 UGOS Pro 的新版 Docker 应用。

左侧只有「基本信息、容器管理、镜像管理、网络管理、事件查看」，标题栏写着 Docker BETA，这是老 UGOS，DX4600 这一批机器上还很常见。

两代的路径不同，认清楚再动手能省一段找按钮的时间。

## 新版 UGOS Pro：从镜像页进「加速器配置」

打开 Docker 应用，点左侧的「镜像」。

页面右上角有一个齿轮图标，点它，会弹出「设置」窗口。窗口顶部有两个选项卡，「镜像仓库」和「代理」，默认停在「镜像仓库」。

表格里有一行，别名是 DockerHub，仓库链接是 `https://hub.docker.com/`。把鼠标移到这一行最右边的「操作」列，那里有一个「加速器配置」按钮。

![绿联 NAS 的 Docker 设置窗口：镜像仓库选项卡里，DockerHub 这一行右侧是「加速器配置」按钮](https://img.xuanyuan.cloud/docker/usage/lvlian1.jpg)

这里有一处和手册对不上：手册写「镜像源配置」，界面上叫「加速器配置」。我第一次照着找，盯着「操作」列看了两分钟才反应过来是同一个东西。

点开之后是「加速器配置」弹窗，顶部有一行提示，说配置后可以缓解镜像下载缓慢或无法下载的问题。下面只有一个输入框，标签是「加速器 URL」，占位提示写的是「请输入源加速器地址」。

![绿联 NAS 的加速器配置弹窗：只有一个「加速器 URL」输入框，底部是取消和确定](https://img.xuanyuan.cloud/docker/usage/lvlian2.jpg)

把地址填进去，形如 `https://***.xuanyuan.run`，星号部分是你的专属前缀，后面会讲在哪看。

填完先点弹窗右下角的「确定」，再把外层「设置」窗口的「确定」也点一次。这两层都要确认，只点一层的话配置不会写进去。

## 老 UGOS：DX4600 在「镜像源设置」里填自定义

老版 Docker 应用打开后停在「基本信息」页。右侧有一张「镜像源设置」卡片，卡片右上角有个齿轮，点它。

![老 UGOS 的 Docker 基本信息页：右侧「镜像源设置」卡片的右上角是入口](https://img.xuanyuan.cloud/docker/usage/DX4600.png)

弹窗标题是「镜像源设置」，里面是一列预设地址：默认镜像、科大镜像、Docker 中国官方镜像、网易云镜像。这几个地址写在 2018 年前后，现在大部分已经失效，不建议选。

看最下面的「自定义」输入框，把专属地址填进去。填完勾上右下角的「已更新」，旁边的「应用并重启」按钮才会从灰变蓝。

这一步我踩过一次。当时只填了地址没勾，按钮一直是灰的，我以为界面卡住了，刷新了两次页面。勾上之后才能点。

点「应用并重启」，等 Docker 服务重新起来，配置才算生效。

## 专属地址在哪找

登录账号后进个人中心，页面上会显示专属域名，格式固定是 `***.xuanyuan.run`。

这个地址自带身份识别，不用填用户名密码，也不用 `docker login`。所以绿联的配置界面里没有账号栏是正常的。

地址填进加速器之后，拉取 `nginx`、`redis` 这类短名镜像才会走它。裸镜像名前面不加任何前缀，这是加速器能生效的前提。

## 配好了却搜不到镜像

这是最容易误判的一步。

很多人配完加速器，马上回到「镜像仓库」搜 `nginx`，结果一条都没有，于是断定镜像源没生效，回头去改地址，改了半天还是空的。

实际情况是绿联的镜像仓库检索本身不可用。它走自己的索引，跟加速器填没填没关系，所以搜不到不能拿来判断配置成没成。

绕过的方法是用「公网库」直接拉。打开「镜像」页，切到「本地镜像」，点「添加镜像」，在菜单里选「公网库」。地址栏填 `***.xuanyuan.run/nginx`，点「确认」，它就开始下载了。

这里填的地址是带前缀的完整路径，不是镜像名。写成 `nginx` 的话，请求会回到 Docker Hub 原始地址，速度还是原来那个速度。

判断配置有没有生效，看下载速度就够了。几十兆的 nginx，正常几秒到十几秒；如果还是几百 KB 每秒，说明地址没写对，或者前缀抄错了。

## 其他仓库的镜像怎么拉

绿联的加速器只管 `docker.io` 上的短名镜像。

`ghcr.io`、`gcr.io`、`k8s.gcr.io` 这些仓库的镜像，直接用完整坐标拉，例如 `***.xuanyuan.run/ghcr.io/org/name:tag`。前缀加上去，请求就跟着走同一条链路。

想把这几类仓库整体接进 Docker 的源配置，需要在 NAS 上开 SSH，用 containerd 或 Podman 写自己的 mirrors 配置。这是高级用法，普通场景下用完整坐标已经够用。

## 报错对照

拉取时看到 `402`，是账户流量用完了，换套餐或者等周期重置，跟加速器配置无关。

看到 `401 unauthorized`，多半是地址里的前缀抄漏了一位，或者账号状态异常，重新复制一次专属域名再试。

看到 `429 too many requests`，是短时间内并发拉取太多，等一两分钟重试。

看到 `manifest unknown`，是这个标签在仓库里不存在，换成 `latest` 或者去镜像详情页确认标签。

## 配完先拉一个小镜像

建议第一次先拉 nginx 这种几十兆的镜像，确认速度正常，再去碰几个 G 的模型。

之后这台绿联上再装什么应用，都不用改这一处。

## 延伸阅读

- [绿联 NAS 配置教程（官方手册）](https://xuanyuan.cloud/usage/lvlian?xy_from=lvlian-nas-blog)
- [镜像仓库搜不到镜像的原因](https://xuanyuan.cloud/faq/image-not-found-in-search?xy_from=lvlian-nas-blog)
- [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=lvlian-nas-blog)
- [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=lvlian-nas-blog)
- [群晖 NAS 的镜像源配置（另一套界面）](https://xuanyuan.cloud/usage/synology?xy_from=lvlian-nas-blog)

镜像入口｜镜像详情

[https://xuanyuan.cloud/usage/lvlian](https://xuanyuan.cloud/usage/lvlian?xy_from=lvlian-nas-blog) ｜ [https://xuanyuan.cloud/r/library/nginx](https://xuanyuan.cloud/r/library/nginx?xy_from=lvlian-nas-blog)


