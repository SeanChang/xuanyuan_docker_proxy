# Unraid 配置 Docker 镜像源：不写进 go 文件，重启就没了

![Unraid 配置 Docker 镜像源：不写进 go 文件，重启就没了](https://img.xuanyuan.cloud/docker/unraid/unraid-nas-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: Unraid,Docker 镜像源,镜像加速,registry-mirrors,轩辕镜像,NAS | 发布时间: 2026-12-09 13:30:15*

> Unraid 改镜像源和群晖一样，都在 /etc/docker/daemon.json 写 registry-mirrors。区别是 Unraid 的根文件系统跑在内存里，重启回到原样，配置跟着消失。文中给了两段命令：一段当场生效，一段写进 /boot/config/go 让它在开机时自动补回来，并说明那段命令为什么要插在 emhttp 之前。

Unraid 没有可以填镜像源的输入框。

界面里从头翻到尾也找不到这一项，能改的只有一个文件：`/etc/docker/daemon.json`。这一点跟群晖一样，两边都是往 `registry-mirrors` 里塞一条地址。

差别在另一处。Unraid 的整个系统跑在内存里，重启就等于重装，你写进去的东西跟着一起没。所以这件事真正要解决的，不是怎么写，是**怎么让它活过下一次重启**。

## 先说这份配置能活多久

改完 `/etc/docker/daemon.json` 并重启 Docker，加速立刻生效。

我第一次配完顺手重启了一次。开机敲 `docker info`，Registry Mirrors 那栏是空的，当时以为是地址被平台停用了，回去查了半天才发现文件根本不在。

这不是写错了，是 Unraid 的设计。它的根目录挂在 RAM 上，只有 `/boot` 那一段是 U 盘上的真实存储，`/etc` 属于内存那部分，重启就回到出厂状态。

社区里关于这件事的说法是一致的：重启后 `/etc` 下的改动会清空。我们手册那一页写的是「通常保留」，稳妥起见还是按会丢来准备，把持久化一起做了。

## 第一步：拿到专属域名

登录 [轩辕镜像](https://xuanyuan.cloud/?xy_from=unraid-nas-blog)，侧栏里点「专属域名」，会生成一条形如 `xxxxxx.xuanyuan.run` 的地址。

这条地址免登录，不用 `docker login`。下一步要填的就是它。

## 第二步：在网页终端里写文件

Unraid 的 Web 管理页面右上角那排图标里，有一个 `>_`，点开就是终端，不用另装 SSH 客户端。

进去之后两条命令。先建目录，再写文件：

```bash
mkdir -p /etc/docker
tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://xxxxxx.xuanyuan.run"]
}
EOF
```

用 `tee` 而不是 `nano`，是因为这段东西一次粘完就行，不用进编辑器。

代价是 `tee` 会整个覆盖文件。如果你的 `daemon.json` 里原本还有别的字段，比如 `log-driver` 或者 `data-root`，覆盖之后就只剩 `registry-mirrors` 一项了。写之前先看一眼：

```bash
cat /etc/docker/daemon.json
```

有内容的话，把 `registry-mirrors` 那一行并进原文件，别整段替换。

地址前面那个 `https://` 不能省。写成 `xxxxxx.xuanyuan.run` 而漏掉协议头，Docker 启动时会直接忽略这条镜像源，也不报错，你只会觉得配了没用。

## 第三步：把 Docker 关掉再打开

Unraid 上没有 `systemctl`。它是 Slackware 底子，不走 systemd，我照着 Linux 的习惯敲了一句 `systemctl restart docker`，回的是 command not found。

正确路径是回到网页界面：

1. 顶部菜单进「设置」（Settings）
2. 找到「Docker」
3. 把「启用 Docker」（Enable Docker）改成「否」，点「应用」（Apply），等它停下来
4. 再改回「是」，点「应用」，等它起来

这一步不是重启整台机器，只重启 Docker 服务，几十秒的事。

## 第四步：确认配置被读进去了

```bash
docker info | grep -A 5 "Registry Mirrors"
```

看到 `Registry Mirrors:` 下面是你的域名，就说明生效了。

没看到的话，先 `cat /etc/docker/daemon.json` 确认文件在、内容对、JSON 括号没漏。JSON 写错一个逗号，Docker 会拒绝启动，界面上的 Docker 状态会变成停止。

## 关键一步：让它活过重启

上面做的这一切，重启一次就归零。要留住它，得写进 U 盘上的启动脚本 `/boot/config/go`。

这个文件在 Unraid 官方文档里的标准内容只有三行：

```
#!/bin/bash
# Start the Management Utility
/usr/local/sbin/emhttp &
```

`emhttp` 就是那个起管理界面的程序，Docker 服务跟着它一起起来。你要做的是把写文件的那几条命令插在 `emhttp` 这一行**上面**：

```
#!/bin/bash
# Start the Management Utility

mkdir -p /etc/docker
tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://xxxxxx.xuanyuan.run"]
}
EOF

/usr/local/sbin/emhttp &
```

编辑它用 `nano /boot/config/go`，改完 `Ctrl + O` 存盘，`Ctrl + X` 退出。

插在 `emhttp` 之前而不是文件末尾，是为了稳妥。`emhttp` 后面带了个 `&`，后台启动，脚本会继续往下走，Docker 服务是在它初始化完成之后才起来的，中间隔着一小段时间。所以贴在末尾多数时候也能用，但那是靠这个时间差撑着；放前面是先把文件写好，再起服务，不用赌。

改完 go 文件，当前这一次开机会话不会重跑脚本，要验证得重启一次整机，开机后再敲一遍 `docker info`。图省事也行，等下次自然重启时再看，反正配错的表现就是那栏空着。

## 它只加速 Docker Hub

`registry-mirrors` 只管 `docker.io` 这一个仓库。

GHCR、Quay、NVCR 这些不在这条规则的覆盖范围内，要走带后缀的专属前缀。专属域名页会为十个主流仓库各生成一条，GHCR 那条长这样：

```bash
docker pull xxxxxx-ghcr.xuanyuan.run/org/image:tag
```

注意是域名前面多了 `-ghcr`，不是把 `ghcr.io` 塞进路径里。这一点写错的话，拉取会提示找不到镜像。

## 报错对两句

拉镜像时报 `402 Payment Required`，或者错误信息里出现 `capacity has use up`，是流量用完了：

```
docker pull docker.xuanyuan.run/redis
Using default tag: latest
Error response from daemon: unknown: {"errors":[{"code":"PAYMENT_REQUIRED",
"message":"capacity has use up","detail":[{"Type":"repository",
"Name":"library/*","Action":"pull"}]}]}
```

这条跟配置无关，充流量就好。

另一句是 `docker info` 里始终看不到 Registry Mirrors。先查协议头，再查 JSON 格式，最后确认你改的是 `/etc/docker/daemon.json` 而不是别的路径。这三样都对还不行，就把 Docker 完整停一次再开，再敲一遍 `docker info`。

## 不想用了怎么撤

先把内存里那份删掉：

```bash
rm /etc/docker/daemon.json
```

再把 `/boot/config/go` 里插进去的那几行删掉。这两步要一起做，只删内存里的，下次开机 go 脚本又会把文件写回来。

最后按第三步重启一次 Docker，之后拉镜像就回到默认的 Docker Hub。

## 为什么值得配这一条

Unraid 上跑的东西，很多是社区应用商店里的现成模板。点一下安装，背后就是一次 `docker pull`，镜像动辄一两百兆，碰上网络不好，安装进度条能卡十几分钟。

我们做这项服务就是对着这个场景：把 docker.io 那条链路换到国内节点上，NAS 装机不用再守着进度条。专属域名是把这条链路固定到你自己的地址，比公共地址稳，也不会跟别人的流量挤在一起。

能正常拉 Docker Hub 的机器，这一整篇都可以跳过。

## 延伸阅读

- [Unraid Docker 镜像源配置教程（官方手册）](https://xuanyuan.cloud/usage/unraid?xy_from=unraid-nas-blog)
- [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=unraid-nas-blog)
- [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=unraid-nas-blog)
- [群晖 NAS 的镜像源配置（同样改 daemon.json）](https://xuanyuan.cloud/blog/synology-nas-docker-mirror?xy_from=unraid-nas-blog)
- [威联通 NAS 的镜像源配置（自定义存储库）](https://xuanyuan.cloud/blog/weiliantong-nas-docker-mirror?xy_from=unraid-nas-blog)
- [极空间 NAS 的镜像源配置（加速器配置）](https://xuanyuan.cloud/blog/jikongjian-nas-docker-mirror?xy_from=unraid-nas-blog)

镜像入口｜镜像详情

[https://xuanyuan.cloud/usage/unraid](https://xuanyuan.cloud/usage/unraid?xy_from=unraid-nas-blog) ｜ [https://xuanyuan.cloud/r/library/redis](https://xuanyuan.cloud/r/library/redis?xy_from=unraid-nas-blog)


