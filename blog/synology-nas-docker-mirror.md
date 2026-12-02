# 群晖 NAS 配置 Docker 镜像源：Container Manager 与 dockerd.json 各管一半

![群晖 NAS 配置 Docker 镜像源：Container Manager 与 dockerd.json 各管一半](https://img.xuanyuan.cloud/docker/usage/synology-nas-docker-mirror-cover.webp)

*分类: Docker部署教程 | 标签: 群晖 NAS,Container Manager,Docker 镜像源,镜像加速,轩辕镜像,NAS,docker pull | 发布时间: 2026-11-25 21:26:15*

> 群晖 DSM 的 Container Manager 里有一处「镜像仓库」设置，加上专属域名之后，图形界面里搜镜像、下镜像会走这条地址。但 SSH 里执行 docker pull 认的是 dockerd.json 里的 registry-mirrors，两处要分别改。本文给出两处的完整步骤、配置文件路径随 DSM 版本变化的对照，以及注册表查询失败时的排查顺序，适合家用 NAS 和中小团队自建的群晖机器。

群晖装好 Container Manager，在「镜像仓库」里加一个地址，点「应用」。回到搜索框搜一个镜像，能搜到，点下载，速度也就那样。

换到 SSH 里试同一条命令，还是先卡在 `Pulling from library/xxx`，几十秒后才动。

两处表现不一样，原因也不一样。群晖上的镜像源配置从来不是一处，是两处，各管一半。这篇把两处都写清楚，再说清楚改错了会看到什么。

## 群晖上其实有两套配置

图形界面里的那套，在「镜像仓库」的「设置」里。加一条地址进去，它就成了一个可选的存储库，搜镜像、下镜像的时候可以指定走它。

命令行那套，在 `dockerd.json` 里，字段叫 `registry-mirrors`。容器引擎启动时读这个字段，`docker pull` 一个短名镜像，先拿它去试。

两份配置服务的对象不同，前者服务图形界面，后者服务容器引擎。改哪一处取决于你平时怎么用：只用图形界面装应用，改第一处就够；要在 SSH 里跑 `docker compose`，两处都得改。

## 界面上的名字，和你搜到的教程对不上

动手之前先认清三件事，能少走一段弯路。

**第一，「注册表」和「镜像仓库」是同一个页面。** 官方手册和早期教程写的是「注册表」，DSM 7.2 之后不少版本的简体中文界面显示成「镜像仓库」，在左侧菜单里，位置在「映像」下面。两个名字指同一处。

**第二，「设置」不在右上角。** 手册写的是「点击右上角的设置按钮」，但那页的右上角是搜索框。「设置」在镜像列表上方那一行，和「下载」并排。我第一次照着找，盯着右上角看了两分钟才发现。

**第三，窗口和按钮的名字也和教程不一样。** 点「设置」弹出来的窗口叫「镜像仓库设置」，里面是一张两列的表，表头是「存储库」和「地址」，按钮是「新增」「编辑」「删除」「使用」。点「新增」，弹出的窗口叫「编辑镜像仓库」，底部是「取消」和「应用」，没有「保存」。

界面文字以你机器上的显示为准。下面按我手上这台机器的写法来。

## 第一步，往镜像仓库里加一条地址

打开 Container Manager，点左侧的「镜像仓库」，再点那一排按钮里的「设置」。

在「镜像仓库设置」窗口里点「新增」，弹出「编辑镜像仓库」。上面一块是站点信息：「镜像仓库名称」填个自己认得出的名字，比如「轩辕镜像」，这一项只用于显示；「镜像仓库 URL」填 `https://***.xuanyuan.run`，把 `***` 换成你的专属前缀；「信任的 SSL 自签名证书」不用勾，专属域名用的是正规证书。

下面一块是登录信息，用户名和密码两个框都留空。标签里写着「可选」，意思是可以不填，不是必须填。

`https://` 这三个字符不能省。少了协议头，群晖会认为这不是一个合法的地址。填完点「应用」。

![群晖 Container Manager 配置镜像仓库：编号依次指向左侧镜像仓库、页面入口、设置按钮、存储库列表、新增地址与登录信息](https://img.xuanyuan.cloud/docker/synology-docker-0516.jpg)

**这里有个反直觉的地方：填了用户名密码反而会失败。** 专属域名是免登录的，带上凭证去请求，服务器不知道该怎么处理，回一个 401。要用账号密码也能配，但那时候 URL 得换成 `docker.xuanyuan.run`，也就是登录域，两条路别混着走。

## 加完不算完，还要点一次「使用」

「应用」只是把这条地址写进列表。列表里哪一条是当前在用的，看名字后面那个绿色的勾。

新加的那条默认不带勾，所以你在搜索框里搜镜像，走的还是原来那条 Docker Hub。我第一遍就是这么过的：加完、应用、回搜索框，结果和之前一模一样。

选中你刚加的那一行，点「使用」，勾会挪过去。图形界面这边的搜索和下载，到这一步才真的换了路。

## 第二步，让 SSH 里的 docker pull 也走这条

先判断要不要做。SSH 登录群晖，执行：

```bash
docker info | grep -A 5 "Registry Mirrors"
```

输出里如果已经出现你的专属域名，说明容器引擎那边已经认了这个地址，这一节可以跳过。如果这一行是空的，说明图形界面加的那条没有落在容器引擎的配置里，得手动改。

**配置文件的位置随 DSM 版本变：**

- DSM 7.2 及以后：`/var/packages/ContainerManager/etc/dockerd.json`
- 更早的版本：`/var/packages/Docker/etc/dockerd.json`

改之前先备份。这个文件决定容器服务能不能起来，写坏了套件会打不开。

```bash
sudo cp /var/packages/ContainerManager/etc/dockerd.json 
  /var/packages/ContainerManager/etc/dockerd.json.bak
```

看看里面现在是什么：

```bash
sudo cat /var/packages/ContainerManager/etc/dockerd.json
```

你会看到类似这样的一份配置，里面已经有 `data-root`、`log-driver`、`storage-driver` 三项：

```json
{
    "registry-mirrors": [
        "https://***.xuanyuan.run"
    ],
    "data-root": "/var/packages/ContainerManager/var/docker",
    "log-driver": "db",
    "storage-driver": "btrfs"
}
```

要动的只有 `registry-mirrors` 这一项。**不要整段复制粘贴覆盖**，那三项是群晖自己配的，`data-root` 指错了位置，你的容器和镜像列表会变空，看起来像全丢了。

只加一项的话，找 `registry-mirrors` 这个键。没有就加，有就往数组里添一条，注意逗号的位置：数组里每项之间要有逗号，最后一项后面不能有。

我第一次改的时候在末尾多留了一个逗号。改完重启，Container Manager 的套件图标一直转圈，点不开，也不报错。那时候还不知道是 JSON 的问题，翻了好久日志才回到这个文件上。

改完再 `sudo cat` 一遍，确认括号和逗号都对，再重启。

**重启容器服务。群晖没有 systemd，`systemctl restart docker` 在这里不存在。** 要用套件自带的那两个脚本：

```bash
sudo /var/packages/ContainerManager/scripts/start-stop-status stop
sudo /var/packages/ContainerManager/scripts/start-stop-status start
```

旧版 DSM 把路径里的 `ContainerManager` 换成 `Docker`。这两条要 root 权限，前面不加 `sudo` 会提示权限不足。

## 重启之后套件打不开了

这是上一步改坏的典型表现。把备份盖回去再启动：

```bash
sudo cp /var/packages/ContainerManager/etc/dockerd.json.bak 
  /var/packages/ContainerManager/etc/dockerd.json
sudo /var/packages/ContainerManager/scripts/start-stop-status start
```

盖回去之后容器和镜像都还在，`data-root` 指的位置没变。别慌着重装套件，先回到备份。

## 怎么确认这次真的通了

命令行那份配置有没有被读到，还是看 `docker info`：

```bash
docker info | grep -A 5 "Registry Mirrors"
```

`Registry Mirrors` 下面列出你的专属域名，说明容器引擎认了。

想更直接一点，按完整坐标拉一个小镜像：

```bash
docker pull ***.xuanyuan.run/library/alpine:3.20
```

`***` 换成你的前缀，`library` 不能省。Docker Hub 的官方库镜像，在加速坐标里必须带这一段，去掉就是找不到。拉下来的镜像会出现在「映像」页面里，接着就能照常建容器。

顺带说一句流量。加速按实际拉下来的镜像体积计费，不是按请求次数。群晖上常见的那几个应用，Immich、Jellyfin、各种 AI 前端，镜像动辄一两个 GB，装之前看一眼账户里还剩多少。

## 报错对照

| 现象                                         | 常见原因                       | 处理                                                                                                                  |
| ------------------------------------------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 402 Payment Required，`capacity has use up` | 账户流量用尽                     | 充值后重试，见 [402 与流量用尽](https://xuanyuan.cloud/faq/traffic-exhausted-error?xy_from=synology-nas-docker-mirror)          |
| 401 Unauthorized                           | 专属域名那一行填了用户名密码，或混用了登录域     | 用户名密码清空，见 [401 认证失败](https://xuanyuan.cloud/faq/unauthorized-error?xy_from=synology-nas-docker-mirror)              |
| 加完地址，搜索结果没变                                | 没有点「使用」，当前存储库还是 Docker Hub | 选中新加的那一行，点「使用」                                                                                                      |
| 界面能下，命令行走原路                                | 只改了图形界面，没改 `dockerd.json`  | 按上文第二步处理                                                                                                            |
| 改完配置套件打不开                                  | JSON 格式错误，多半是逗号或括号         | 用备份盖回去，重新改                                                                                                          |
| `manifest unknown`                         | 镜像名或标签写错                   | 核对大小写和标签，见 [manifest unknown](https://xuanyuan.cloud/faq/manifest-unknown-error?xy_from=synology-nas-docker-mirror) |

## 注册表查询失败，第一件事是关代理

「镜像仓库」页面一直转圈，列表出不来，或者提示查询失败。这类问题的本质是群晖连不上那个地址，按下面的顺序查。

**先看有没有开代理。** 这一条反直觉，但确实排在第一位。轩辕镜像专业版走的是国内地址，机器上挂着代理，请求反而绕出去一圈，容易断在中间。控制面板打开「网络」，看「代理服务器」那一栏，有配置就关掉。

**代理关掉还不行，换 DNS。** 控制面板进「网络」，选中在用的那块网卡（一般是「局域网 1」），点「编辑」，把 DNS 改成手动，填国内公共 DNS。阿里的是 `223.5.5.5`，114 的是 `114.114.114.114`。改完点「确定」。

**两步都做完还是不行，用 SSH 试一次。** 命令行能拉下来，说明配置和账号都没问题，只是那个页面加载不出来，那就先用命令把镜像拉下来，回界面里建容器。

控制面板进「终端机和 SNMP」，勾上「启用 SSH 服务」，端口默认 22。用终端软件连上去，`sudo -i` 拿到 root，然后：

```bash
docker pull ***.xuanyuan.run/mysql
```

拉成功之后回「映像」页面，这个镜像已经在列表里了。命令行也失败的话，把报错原文留着，提交工单时一起给，比描述现象有用得多。

## 延伸阅读

| 资源                                                                                                                                | 链接                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [群晖 NAS 配置教程](https://xuanyuan.cloud/usage/synology?xy_from=synology-nas-docker-mirror)                                           | [https://xuanyuan.cloud/usage/synology](https://xuanyuan.cloud/usage/synology?xy_from=synology-nas-docker-mirror)                                                                  |
| [群晖 Docker Compose 教程](https://xuanyuan.cloud/usage/synology?section=docker-compose-tutorial&xy_from=synology-nas-docker-mirror) | [https://xuanyuan.cloud/usage/synology?section=docker-compose-tutorial](https://xuanyuan.cloud/usage/synology?section=docker-compose-tutorial&xy_from=synology-nas-docker-mirror) |
| [专属域名是什么，怎么开启](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=synology-nas-docker-mirror)                                    | [https://xuanyuan.cloud/faq/exclusive-domain](https://xuanyuan.cloud/faq/exclusive-domain?xy_from=synology-nas-docker-mirror)                                                      |
| [mirrors 不生效](https://xuanyuan.cloud/faq/registry-mirrors-not-working?xy_from=synology-nas-docker-mirror)                         | [https://xuanyuan.cloud/faq/registry-mirrors-not-working](https://xuanyuan.cloud/faq/registry-mirrors-not-working?xy_from=synology-nas-docker-mirror)                              |
| [支持的仓库范围](https://xuanyuan.cloud/faq/supported-registries?xy_from=synology-nas-docker-mirror)                                     | [https://xuanyuan.cloud/faq/supported-registries](https://xuanyuan.cloud/faq/supported-registries?xy_from=synology-nas-docker-mirror)                                              |
| [飞牛 NAS 配置 Docker 镜像源](https://xuanyuan.cloud/blog/feiniu-nas-docker-mirror?xy_from=synology-nas-docker-mirror)                   | [https://xuanyuan.cloud/blog/feiniu-nas-docker-mirror](https://xuanyuan.cloud/blog/feiniu-nas-docker-mirror?xy_from=synology-nas-docker-mirror)                                    |


