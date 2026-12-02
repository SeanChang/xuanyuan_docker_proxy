# 【轩辕镜像功能更新】镜像 tar 包下载：按标签打包成 .tar.gz，不必先 pull 到本地

![【轩辕镜像功能更新】镜像 tar 包下载：按标签打包成 .tar.gz，不必先 pull 到本地](https://img.xuanyuan.cloud/docker/blog/image-tar-download-cover.webp)

*分类: Docker部署教程 | 标签: Docker 镜像,tar 包下载,离线镜像,docker save,docker load,轩辕镜像,内网部署 | 发布时间: 2026-11-26 20:03:31*

> 服务器不能出网时，拉镜像这一步总要另找一台能联网的机器来做 docker save。轩辕镜像提供镜像 tar 包下载服务：选好标签和架构，按体积付费，自动打包成 .tar.gz 并给出 48 小时有效的直链，下载后 docker load -i 即可导入。本文说明计费方式、申请步骤、架构对齐与常见限制。

有台机器不能出网。上面要跑一个镜像，`docker pull` 敲下去，停在 `Pulling from library/nginx` 不动，两分钟后报 `dial tcp: i/o timeout`。

换一台能出网的机器也不顺手。那台机器上常常没装 Docker，装了也未必有权限跑容器服务。

[轩辕镜像](https://xuanyuan.cloud/?xy_from=tar-download-blog)把中间这一步接了过去：你选好镜像的标签和架构，我们打包成 `.tar.gz`，付一次费用，给一条 48 小时有效的下载链接。剩下的动作只有一个，下载，然后 `docker load -i`。

## 这个包是我们替你 save 出来的

一个标签在一个架构下，对应一份镜像归档。你选哪个标签、选哪个架构，决定我们打哪一份。查询结果里每张卡片都带体积和价格，体积是打完包之后的实际大小。

交付格式是 `.tar.gz`，也就是 `docker save` 出来的 tar 再走一遍 gzip。用压缩格式的理由很实际：裸 tar 太大，几个 G 的文件下载时间要翻一倍，中途断一次还得从头开始。

它跟平时说的“压缩包”在用法上不是一回事。里面有分层、有 manifest，只认 Docker 这一个读者。用解压软件拆开再重新打包，镜像基本就不能用了。

## 这项服务和流量包是两笔账

轩辕镜像的主营是镜像加速，拉取按流量计费。tar 包下载是另一项服务，单独申请、单独支付，费用不从流量余额里扣。

所以流量包还剩很多，这一单照样单独算钱。反过来，流量用尽了也不影响申请 tar 包，两边不互相占额度。

## 三种情况值得花钱

第一种是目标机器在内网，从头到尾没有出网口，只有一条到内部仓库的链路。

第二种是网络能出去，但不稳。我自己碰到过一次，一个 1.9G 的镜像连着三次断在 800M 左右。一开始我以为是磁盘满了，`df -h` 一看还剩 60G，真正的原因是链路上有会话超时，拉得越久越容易被掐掉。

第三种是同一个镜像要铺到好几台机器上。打包一次，每台 load 一次，比每台各拉一遍省事，也不占各台的出口带宽。

## 申请要走六步

第一步是登录。没登录直接打开申请页，会先跳到登录页，登完自动回到刚才那页，不用重新找入口。

第二步是进「下载申请」。左侧栏里有入口，镜像详情页上也有一个 tar 包下载的按钮。

第三步是填镜像名和架构。`nginx` 这种短名可以，`library/redis` 这种带仓库前缀的可以，`ghcr.io/org/name` 这种完整坐标也可以。输入的时候会出候选，点一个就自动带上所属仓库。架构有三个选项：全部、amd64、arm64。标签关键词留空，就按镜像把标签全部列出来。

第四步是挑卡片。查询结果是一张张卡片，每张对应一个标签加一种架构，卡上有体积和价格。默认先给 8 张，还有更多就点「加载更多」。当前架构查不到结果时，换成「全部」或者另一种架构再查一遍。

第五步是核对并支付。右侧订单摘要会列出镜像、仓库、标签、架构、体积和实付金额，确认无误后选支付宝或者微信，勾选购买协议，付款。

第六步是等链接。付完自动开始打包，进度在申请记录里看，完成后短信通知。链接 48 小时内有效，过期就只能重新申请一次。

## 价格按体积算，跟流量无关

1GB 以内 5 元。超出 1GB 的部分，每 1GB 加 1 元，不满 1GB 的也按 1GB 计。一个 6GB 的镜像就是 10 元，一个 20GB 的模型镜像 24 元。

计费依据是所选架构的文件体积，不是下载时消耗的流量。链接复制给别人下载，价格也不会变。

## 拿到文件之后怎么用

```bash
docker load -i nginx-1.27.3.tar.gz
```

不用先解压，Docker 自己认 gzip。导入完用 `docker images` 看一眼，能列出来就成了。

如果手上的工具链只接受 `.tar`，用 `gunzip -k` 去掉压缩层就够了，不要把归档内容拆开。

Windows、macOS、Linux 都能 load，`.tar.gz` 这个格式本身不挑系统。真正会出问题的是架构：申请时选了 arm64，往 amd64 的机器上 load，会报 `no matching manifest` 或者 `exec format error`。这跟文件是否完整没有关系，是平台对不上。

磁盘也要提前留够。load 展开之后的占用比下载到的文件大不少，20G 的包在磁盘紧张的小机器上容易撑爆。

## 这些情况申请不了

只受理 Linux 平台的镜像，`linux/amd64`、`linux/arm64`、`linux/arm/v7` 都可以，Windows 容器镜像和 `unknown` 不在范围内。

镜像已经下架，或者仓库里根本没有，不能申请。标签的体积查不出来时，页面会提示先提工单确认能不能准备。

链接发放出去就算交付完成，不予退款。要退只能赶在链接发放之前提交工单。

## 本机能出网的话，这个钱可以省

说清楚比较好：你那台机器能正常访问镜像仓库，自己 `docker save` 更便宜，命令只有一条。

跨架构的时候有个细节，`pull` 带了 `--platform`，`save` 也必须带同一个参数，否则报 `unable to create manifests file: NotFound`。我第一次遇到时以为是镜像本身坏了，重新拉了两次才发现是 save 少了个参数。

我们这项服务卖的其实是“那台能出网的机器”，不是 tar 包本身。手边有现成的联网机器，自己导更划算。

账号准备好之后，从[下载申请](https://xuanyuan.cloud/tar-download?xy_from=tar-download-blog)页开始挑标签就行。

## 延伸阅读

- [镜像 tar 包下载：完整步骤与常见限制](https://xuanyuan.cloud/faq/image-tar-download?xy_from=tar-download-blog)
- [轩辕镜像离线下载：save 与 load](https://xuanyuan.cloud/faq/offline-image-transfer?xy_from=tar-download-blog)
- [指定架构拉取与 no matching manifest](https://xuanyuan.cloud/faq/no-matching-manifest-architecture?xy_from=tar-download-blog)
- [镜像合规与受理范围](https://xuanyuan.cloud/faq/image-compliance?xy_from=tar-download-blog)

镜像入口｜镜像详情

[https://xuanyuan.cloud/tar-download](https://xuanyuan.cloud/tar-download?xy_from=tar-download-blog) ｜ [https://xuanyuan.cloud/r/library/nginx](https://xuanyuan.cloud/r/library/nginx?xy_from=tar-download-blog)


