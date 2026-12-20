# 容器镜像漏洞周报（12.06–12.14）：MaxKey 10.0 分把签名私钥打进镜像，Samba 9.8 分六个镜像至今没有补丁

![容器镜像漏洞周报（12.06–12.14）：MaxKey 10.0 分把签名私钥打进镜像，Samba 9.8 分六个镜像至今没有补丁](https://img.xuanyuan.cloud/docker/blog/docker-security-1206-1214.webp)

*分类: Docker漏洞预警 | 标签: 漏洞周报,容器安全,CVE,安全公告,MaxKey,Samba,SiYuan,OpenEMR,Coolify,XWiki,MongoDB,HTTP Server | 发布时间: 2026-12-14 11:30:30*

> 12 月 7 日至 14 日，与容器镜像相关的高危漏洞 56 组、272 个新增，其中 30 个是 9.0 分及以上的严重（Critical）级别。MaxKey 的官方镜像直接打包了完整的默认签名私钥，10.0 分，4.2.0 修了同批另外五个，唯独这一条的修复提交晚于发版，升到最新也仍要换密钥。Samba 同日公告里 9.8 分的会话重认证缺陷，白名单六个镜像没有一条在 4.23.14 / 4.24.10 / 4.25.3 上。SiYuan 一周 23 个，3.9.0 修掉 22 个，Anki 卡包那条要等 3.9.1。OpenEMR 一次发版 53 个，几乎全是授权检查缺失。另有 20 个镜像这一周拿不到可用补丁。

## 怎么用这份清单

三步。第一，确认自己在跑哪个仓库、哪个版本标签。第二，在下面的速查表里按仓库名找到它，「处置」那一列就是结论。第三，需要细节就翻到同名小节，那里写了受影响区间、修到哪一版、官方公告在哪。

速查表与正文用同一套排序，都按仓库名的字母顺序。同一产品有多个仓库时，速查表合成一行，正文合成一节。

这一周的性质和上一周不同。上一周是零散修补，每一组都要单独判断；这一周是**集中安全发版**：OpenEMR、NocoDB、SiYuan、MongoDB、pgAdmin 4、GeoServer、FFmpeg 七次批次合计 154 个，占全部 272 个的 57%。也就是说，本周一半以上的数量来自七个产品，而不是五十六个。

密集发版带来一个好处和一个坏处。好处是处置动作变简单了，一次升级解决几十个。坏处是容易看漏「同批里有一条没修」——MaxKey 就是最典型的一例：六条同日公开，五条在 4.2.0 修好，唯独 10.0 分的 CVE-2026-96783 修复提交晚于 4.2.0 的发布，于是「升到 latest 就没事」这条经验在这里失效。

按落地状态分，本周是三类：

第一类，镜像已经在修复线上，换标签即可。`library/mongo`、`library/httpd`、`openemr/openemr`、`library/xwiki`、`nocodb/nocodb`、`dpage/pgadmin4` 属于这一类，绝大多数都是一个星期内的动作。

第二类，上游发了修复版，镜像没跟上。`library/node` 的三条线在 12 月 9 日晚 20:04 才推上来；`linuxserver/transmission` 仍停在 4.1.4（需 4.1.5）；`snowdreamtech/dropbear` 最高只有 2026.91（需 2026.95）；`fnsys/dockhand` 虽然推了 v1.0.61，官方公告的修复版本栏仍写 None。这一类要么等，要么换仓库。

第三类，上游根本没有修复版本。`vesoft/nebula-graphd`、Samba 全系、`linuxserver/ffmpeg`、`seafileltd/seafile-mc`、`lmsysorg/sglang`、`localai/localai`、`openmmlab/lmdeploy`、`izdock/nfs-ganesha`、`xuxueli/xxl-job-admin` 都在这一类，处置只能落在收窄暴露面上。另外三个仓库的镜像已经停更，问题不是「等不等得到补丁」，而是「还能不能用」：`nydareld/mantisbt` 停在 2019 年，`mcp/circleci` 停在 2025 年 7 月，`atlassian/bamboo-server` 停在 2024 年 2 月。

还有一处要提前说：本周有两个数据事件影响取证，但不影响结论。12 月 9 日 NVD 停更约 15 小时，当晚改用 CVE.org 官方仓库的当日增量取证，取到 13 个；12 月 10 日恢复后整批补入 1454 个记录，那 13 个的分数与当时一致，没有需要改判的。阿里云漏洞库（AVD）从 12 月 8 日起改为纯前端渲染，服务端不再输出列表，本周全程用 GitHub 全局公告与 NVD 交叉核对，没有发现漏项。

---

## 一、速查表

| 镜像 | 本周最高评分与漏洞数 | 处置 |
|------|------|------|
| [`4km3/dnsmasq`](https://xuanyuan.cloud/r/4km3/dnsmasq)（另有 `dockurr/dnsmasq`） | 8.1 分（4.0 口径 9.2 分），2 个 | 关掉 DHCPv6 中继；两镜像分别是 2.90-r3 与 2.93，都在区间内，等上游 2.94 |
| [`allegroai/clearml`](https://xuanyuan.cloud/r/allegroai/clearml) | 8.6 分（4.0 口径；3.1 为 8.0 分），1 个 | 升 2.4.0；`latest` 还是 2.0.0，停在 2024 年 12 月 |
| [`astral/uv`](https://xuanyuan.cloud/r/astral/uv) | 9.1 分，1 个 | 升 0.13.4；镜像 0.13.13 已修 |
| [`atlassian/bamboo-server`](https://xuanyuan.cloud/r/atlassian/bamboo-server) | 8.7 分（仅 4.0 口径），2 个 | 仓库 2024 年 2 月停更，最高只到 9.5.1；改用 `atlassian/bamboo` 13.0.3 |
| [`atlassian/confluence`](https://xuanyuan.cloud/r/atlassian/confluence) | 7.1 分（仅 4.0 口径），1 个 | 升 11.1.0 或 10.2.20；`latest` 已指 11.1.0 |
| [`atlassian/jira-servicemanagement`](https://xuanyuan.cloud/r/atlassian/jira-servicemanagement) | 7.1 分（仅 4.0 口径），1 个 | 升 10.3.27 或 11.3.13，两个标签都已上 Hub |
| [`b3log/siyuan`](https://xuanyuan.cloud/r/b3log/siyuan) | 9.6 分，23 个 | 升 v3.9.0 可解 22 个；CVE-2026-151059 要等 3.9.1 正式版 |
| [`chibisafe/chibisafe`](https://xuanyuan.cloud/r/chibisafe/chibisafe) | 8.1 分（3.1 口径；4.0 为 7.2 分），1 个 | 升 7.0.0；镜像 v7.0.3 已修 |
| [`coollabsio/coolify`](https://xuanyuan.cloud/r/coollabsio/coolify) | 9.9 分，4 个 | 升 4.1.1 或 4.2.0；镜像 4.7.10 已修 |
| [`coturn/coturn`](https://xuanyuan.cloud/r/coturn/coturn) | 7.3 分（3.1 口径；4.0 为 7.0 分），1 个 | 升 4.19.0；镜像 4.19.2 已修，没开管理命令行的部署不受影响 |
| [`dimaskiddo/llama.cpp`](https://xuanyuan.cloud/r/dimaskiddo/llama.cpp) | 8.1 分，7 个 | 镜像 0.6.0 停在 2026 年 10 月，需自建含 PR #31336 的版本 |
| [`dpage/pgadmin4`](https://xuanyuan.cloud/r/dpage/pgadmin4) | 9.3 分，14 个 | 升 9.20.0；镜像 9.20.0 已修 |
| [`esphome/esphome`](https://xuanyuan.cloud/r/esphome/esphome) | 8.8 分，1 个 | 升 2026.7.3；镜像 2026.11.2 已修 |
| [`fnsys/dockhand`](https://xuanyuan.cloud/r/fnsys/dockhand) | 9.9 分，4 个 | 需 1.0.59 以上；`v1.0.61` 已推但公告修复版本栏仍写无，`latest` 摘要停在 11-28 |
| [`gitlab/gitlab-ce`](https://xuanyuan.cloud/r/gitlab/gitlab-ce)（另有 `gitlab/gitlab-ee`） | 8.5 分，1 个 | 升 19.4.12 / 19.5.10 / 19.6.3；`latest` 已是 19.6.3-ce.0 |
| [`gogs/gogs`](https://xuanyuan.cloud/r/gogs/gogs) | 9.6 分，1 个 | 升 0.14.4；镜像 11-12 就推了，早于公告 25 天 |
| [`grafana/grafana`](https://xuanyuan.cloud/r/grafana/grafana) | 7.4 分，1 个 | 升 13.3.3；`latest` 正好在修复线上，或关掉自助注册 |
| [`gruntwork/terragrunt`](https://xuanyuan.cloud/r/gruntwork/terragrunt) | 7.7 分，1 个 | 镜像 2025 年 3 月后没重建，内置版本必然低于 1.1.1；改用官方二进制或自建 |
| [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc)（另有 `dockurr/samba`、`crazymax/samba`、`servercontainers/samba`、`elswork/samba`、`martianrock/docker-samba`） | 9.8 分，3 个 | 六个仓库都没有 4.23.14 / 4.24.10 / 4.25.3；先加 `server smb encrypt = required`，SMB1 保持关闭 |
| [`izdock/nfs-ganesha`](https://xuanyuan.cloud/r/izdock/nfs-ganesha) | 9.8 分，1 个 | 无修复版本，`latest` 是 15.12；NFSACL 端口收内网或禁用该协议段 |
| [`jetbrains/teamcity-server`](https://xuanyuan.cloud/r/jetbrains/teamcity-server) | 9.1 分，1 个 | 升 2026.3；已进已知被利用漏洞目录，处置期限 12-13 |
| [`jetbrains/youtrack`](https://xuanyuan.cloud/r/jetbrains/youtrack) | 8.5 分，3 个 | 升 2026.3.21046；该仓库没有 `latest`，现有标签已是修复版 |
| [`jumpserver/jms_all`](https://xuanyuan.cloud/r/jumpserver/jms_all)（另有 `jumpserver/core-ce`） | 8.8 分，1 个 | 升 v5.2.1；`latest` 指向的 4.10.22 正是公告点名仍受影响的长期支持版 |
| [`kartoza/geoserver`](https://xuanyuan.cloud/r/kartoza/geoserver)（另有 `thinkwhere`、`oscarfonts`、`geonode`、`chbrandt`） | 9.2 分，11 个 | 升 3.0.2 / 2.28.6 / 2.27.7；`thinkwhere` 停 3.0.1、`chbrandt` 停 2.18.3，无修复标签 |
| [`library/httpd`](https://xuanyuan.cloud/r/library/httpd) | 官方 critical（NVD 未给分），5 个 | 升 2.4.72；镜像 12-10 已全量重建，`latest` 与 `2.4.72` 同摘要 |
| [`library/mongo`](https://xuanyuan.cloud/r/library/mongo)（另有 `mongodb/mongodb-community-server`、`bitnami/mongodb`） | 8.7 分，19 个 | 升 9.0.9 / 8.3.18 / 8.0.40 / 7.0.50；四个标签 12-09 凌晨齐备 |
| [`library/node`](https://xuanyuan.cloud/r/library/node) | 7.5 分，4 个 | 升 22.24.0 / 24.24.0 / 26.15.0；三条线 12-09 晚已推，`lts` 已指 26.15.0 |
| [`library/rabbitmq`](https://xuanyuan.cloud/r/library/rabbitmq)（另有 `emqx/emqx`） | 9.2 分，6 个 | 4.4.1 钉在 Erlang/OTP 29.1.3、4.3.8 钉在 27.3.4.20，都低于修复版；`4.3.9` 与 `4.4.2` 在 Hub 上不存在 |
| [`library/traefik`](https://xuanyuan.cloud/r/library/traefik)（另有 `traefik/traefik`） | 8.7 分（3.1 口径 7.5 分），1 个 | 升 3.7.20；`latest` 是 v3.8.1 已过线；或从 `encodings` 去掉 `br` |
| [`library/xwiki`](https://xuanyuan.cloud/r/library/xwiki) | 9.2 分，7 个 | 升 18.10.0 / 18.4.9 / 17.10.15；18.2.x、18.3.0、17.10.8 及以下受影响 |
| [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg)（另有 7 个白名单仓库） | 7.0 分，10 个 | 无修复版本，`n9.1` 仍在内；只能等 n9.2，期间收紧输入参数 |
| [`linuxserver/transmission`](https://xuanyuan.cloud/r/linuxserver/transmission) | 7.5 分（3.1 口径；4.0 为 8.7 分），1 个 | 升 4.1.5；`latest` 仍停在 4.1.4 |
| [`litellm/litellm`](https://xuanyuan.cloud/r/litellm/litellm) | 8.9 分（3.1 口径 8.4 分），1 个 | 升 1.103.0；`latest` 1.113.1 与 `lts` 1.108.29 都已过线 |
| [`lmsysorg/sglang`](https://xuanyuan.cloud/r/lmsysorg/sglang) | 8.7 分，5 个 | 无修复版本，`v1.0.0` 全中；网关侧拦超词表的 `input_ids`，Mori 后端端口不对外 |
| [`localai/localai`](https://xuanyuan.cloud/r/localai/localai) | 8.8 分，1 个 | 无修复版本；`v5.2.0` 受影响，8080 只让受信来源连 |
| [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey) | 7.4 分，3 个 | CVE-2026-137352 需 7.14.0，CVE-2026-137676 与 CVE-2026-137113 无补丁；`latest` 是 7.13.0 |
| [`mattermost/mattermost-team-edition`](https://xuanyuan.cloud/r/mattermost/mattermost-team-edition)（另有 enterprise-edition） | 7.2 分，1 个 | 升 12.0.2 / 11.11.4；`latest` 12.1.1 已修 |
| [`maxkeytop/maxkey`](https://xuanyuan.cloud/r/maxkeytop/maxkey) | 10.0 分，7 个 | 4.2.0 修 6 个；CVE-2026-96783 的默认私钥要自己换，并轮换默认应用凭据 |
| [`mcp/circleci`](https://xuanyuan.cloud/r/mcp/circleci) | 9.5 分，4 个 | 仓库 2025 年 7 月后再没推；改用 0.19.2 自建，先把 `REQUIRE_REQUEST_TOKEN` 打开 |
| [`moby/buildkit`](https://xuanyuan.cloud/r/moby/buildkit)（容器运行时） | 8.5 分，2 个 | 升 v0.35.2；12-10 已推 |
| [`n8nio/n8n`](https://xuanyuan.cloud/r/n8nio/n8n) | 7.7 分，2 个 | 升 3.4.0 或 2.49.2；`latest` 3.5.6 已修 |
| [`nocodb/nocodb`](https://xuanyuan.cloud/r/nocodb/nocodb) | 8.1 分，24 个 | 升 2026.10.2；`latest` 2026.11.0 已修 |
| [`nydareld/mantisbt`](https://xuanyuan.cloud/r/nydareld/mantisbt) | 9.2 分，5 个 | 2019 年 6 月后停更，Hub 无 2.28.4；改用 `mantisbt/mantisbt` 或自建 |
| [`onlyoffice/communityserver`](https://xuanyuan.cloud/r/onlyoffice/communityserver) | 9.8 分，3 个 | 升 12.9.0；镜像 11-16 就推了，升级后全员要重新登录 |
| [`openemr/openemr`](https://xuanyuan.cloud/r/openemr/openemr) | 8.8 分，53 个 | 升 8.6.0；`8.5.0` 及以下受影响，升级前备份数据库与 `sites/` |
| [`openmmlab/lmdeploy`](https://xuanyuan.cloud/r/openmmlab/lmdeploy) | 8.7 分，3 个 | 无修复版本；限制 `max_pixels`、`num_frames` 与远程 URL 加载 |
| [`pihole/pihole`](https://xuanyuan.cloud/r/pihole/pihole) | 官方定级 High（NVD 只有 4.0 口径的 8.6 分），1 个 | 升 2026.11.0；`2026.10.1` 与 `2026.10.0` 受影响 |
| [`rayproject/ray`](https://xuanyuan.cloud/r/rayproject/ray) | 8.0 分，1 个 | 升 2.57.0；镜像 2.57.2 已修 |
| [`requarks/wiki`](https://xuanyuan.cloud/r/requarks/wiki) | 8.8 分，1 个 | 升 3.3.1；镜像 3.9.0 已修，`3.3.1` 稳定标签并不存在 |
| [`seafileltd/seafile-mc`](https://xuanyuan.cloud/r/seafileltd/seafile-mc) | 8.8 分，1 个 | 无修复版本，14.0.12 与 13.0.32 正是区间端点；先确认镜像内 seafevents 版本 |
| [`snipe/snipe-it`](https://xuanyuan.cloud/r/snipe/snipe-it)（另有 `grokability`、`linuxserver`） | 8.5 分，1 个 | 升 8.8.0；镜像 8.8.0 与 8.8.6 已修 |
| [`snowdreamtech/dropbear`](https://xuanyuan.cloud/r/snowdreamtech/dropbear) | 8.7 分，1 个 | 需 2026.95，Hub 最高只有 2026.91；SSH 收到堡垒机后，改用 Ed25519 主机密钥 |
| [`ubuntu/mlflow`](https://xuanyuan.cloud/r/ubuntu/mlflow)（另有 `bitnami/mlflow`） | 7.8 分，9 个 | 两个仓库都核对不了版本：一个停 2023 年 10 月，一个免费标签清零；改用自建 3.x 服务端 |
| [`vesoft/nebula-graphd`](https://xuanyuan.cloud/r/vesoft/nebula-graphd) | 9.8 分，1 个 | 无修复版本，`v3.8.0` 就是最新发行；metad 的 9559 只对集群内网开 |
| [`vllm/vllm-openai`](https://xuanyuan.cloud/r/vllm/vllm-openai) | 7.1 分，1 个 | 升 0.34.0；`latest` 已是 v0.35.0 |
| [`xuxueli/xxl-job-admin`](https://xuanyuan.cloud/r/xuxueli/xxl-job-admin)（另有 `osmiling`、`henriy`） | 7.6 分，1 个 | 无修复版本，3.5.0 就是最新；清掉 role 0 账号，按组重分权限 |

---
## 二、逐个镜像

### `4km3/dnsmasq`

两个，共同点是上游没有 2.94。

CVE-2026-133730（7.5 分，补录）：DHCPv6 中继报文处理的内存管理缺陷，一串构造报文会写入已释放内存并崩溃。只影响可用性，且只有把 dnsmasq 配成 DHCPv6 中继（`--dhcp-relay`，547/udp 开放）时才成立。这一条 11 月 20 日就已公开，落在当时窗口的缝隙里，本周因记录变动复现才补进来。

CVE-2026-149676（3.1 口径 8.1 分，4.0 口径 9.2 分）：DNSSEC over TCP 的校验信号处理存在竞态，可做缓存投毒，公告称也可能进一步执行代码。这条不需要特殊配置，开了 DNSSEC 校验的递归解析器就在射程内。

影响 2.87 至 2.93，含两端。上游最后一版是 2.93，`LATEST_IS_2.93` 停在 6 月 4 日，此后没有新发行；Red Hat 用发行版内回补的方式发了三份勘误，但那不等于上游有补丁。

镜像两侧都踩在区间里：`4km3/dnsmasq` 的 `latest` 是 `2.90-r3-alpine`（2025-11-18），该仓库 18 个标签最高就是 2.90；`dockurr/dnsmasq` 的 `latest` 是 `2.93`（2026-08-20），正好是区间上限。

处置分两半。不开 DHCPv6 中继的部署，CVE-2026-133730 不成立，可以不管；CVE-2026-149676 没有这个前提，开了 DNSSEC 就要收紧 53/udp 与 853 的来源，只允许受信网段查询。

**依据**：[Red Hat CVE-2026-149676](https://access.redhat.com/security/cve/CVE-2026-149676) 、[thekelleys dnsmasq](https://thekelleys.org.uk/dnsmasq/)

### `allegroai/clearml`

CVE-2026-147440（4.0 口径 8.6 分，3.1 口径 8.0 分）。SDK 的 `StorageManager.download_file` 与 `download_folder` 不过滤对象键里的 `../`。对存储桶有写权限的人构造出越界键，就能覆盖 `authorized_keys`、启动脚本或 `clearml.conf`，等受害者或 agent 下载时以自己的身份执行代码。

这是一个「供应链式的自伤」：攻击者不需要碰 ClearML 服务端，只需要往它监控的桶里写一个对象。

修复 2.4.0，12 月 8 日发布，与 CVE 同日。镜像 `latest` 还是 2.0.0（2024-12-31），停在两年前，受影响。这个仓库两年没动静，短期内别指望它跟上，要用就自建。

**依据**：[NVD CVE-2026-147440](https://nvd.nist.gov/vuln/detail/CVE-2026-147440)

### `astral/uv`

CVE-2026-119327（9.1 分）。uv 内置的默认证书库信任 `emSign ECC Root CA - G3`，而这把根签发的中间证书私钥已经泄露。持有这些密钥的人可以签出任意站点的证书，对容器内走内置信任链的 HTTPS 请求做中间人。

这条不需要凭据，也不需要交互，但需要攻击者已经掌握那把中间 CA 私钥——这件事已经实际发生，所以定级给到 9.1。只影响走内置证书库的调用；用系统证书库的路径不在射程内。

修复 0.13.4。镜像 `0.13.13`（12-04）已修，`0.13.3` 及更早受影响。

同一把 emSign 根的问题此前已按 pip 的 CVE-2026-115557 入档，本次是 uv 自己的内置信任库，CVE 编号与修复版本都是独立的，不要当成重复条目跳过。

**依据**：[GHSA-hq85-5cpj-mr62](https://github.com/astral-sh/uv/security/advisories/GHSA-hq85-5cpj-mr62)

### `atlassian/bamboo-server`

两条授权不当，都只有 4.0 口径的分数。

CVE-2026-21614（8.7 分）：12.1.0 与 13.0.1 引入，已认证者可越权拿到资源与功能，公告写「可能泄露信息甚至执行代码」。修 12.1.15 与 13.0.3。

CVE-2026-21611（7.6 分）：引入区间更长，10.2.0 起的五个版本都在内。修 10.2.27、12.1.14、13.0.2。

这是本周最需要下决心的一条：`atlassian/bamboo-server` 仓库 2024 年 2 月 9 日之后就没再推，最新标签只到 9.5.1，而修复线是 10.2.27 以上。也就是说，**这个仓库不存在能升到的修复版本**，写「升级」没有意义。实际在维护的发布仓库是 `atlassian/bamboo`，不在白名单内，本次没有核对。

还在用 `bamboo-server` 的部署，处置只有换镜像或自建一条路。

**依据**：[Atlassian 12 月安全公告](https://confluence.atlassian.com/security/security-advisories) 、工单 BAM-26685、BAM-26713

### `atlassian/confluence`

CVE-2026-21610（7.1 分，仅 4.0 口径）。会话管理缺陷，9.2.0 与 10.2.0 引入，已认证者可以**以他人身份操作**。修 9.2.27、10.2.20、11.1.0。

镜像 `latest` 已指 11.1.0（12-05），`10.2.20`、`9.2.27` 也在同日推上去了，三条线齐备。受影响的是 `9.2.26` 及以下与 `10.2.15` 及以下。

「以他人身份操作」在 Confluence 里的实际后果是能改别人名下的页面与空间权限，追责时会指向受害者账号。升完顺手查一遍近期的空间权限变更记录。

**依据**：[Atlassian 12 月安全公告](https://confluence.atlassian.com/security/security-advisories) 、工单 CONFSERVER-104619

### `atlassian/jira-servicemanagement`

CVE-2026-21615（7.1 分，仅 4.0 口径）。越权访问（IDOR），10.3.26 与 11.3.12 引入，**未认证**——给出对象标识就能绕过授权读到不该看的内容。修 10.3.27 与 11.3.13。

这是本周 Atlassian 四条里唯一不需要账号的。10.4.x 线不在引入区间内，不用动。

镜像两个修复标签都已上 Hub：`10.3.27`（12-05T15:06Z）与 `11.3.13`（12-05T13:47Z）。受影响的典型是 `10.3.24` 与 `10.3.23`。服务台对公网开放的部署，这一条排在 Atlassian 四条的最前面。

**依据**：[Atlassian 12 月安全公告](https://confluence.atlassian.com/security/security-advisories) 、工单 JSDSERVER-17000

### `b3log/siyuan`

23 个，分三批进档，是本周条目数第二多的镜像。

**12 月 11 日那批 21 个，全部修在 3.9.0。** 四条在 7.0 分以上：CVE-2026-149431、CVE-2026-149437、CVE-2026-149438 均为 9.6 分，分别是伪造剪贴板内容里的 JavaScript 查询嵌入（粘贴即执行）、日历视图字段未编码、tab 头字段未编码导致的存储型跨站脚本；CVE-2026-149428（8.1 分）是前者的净化绕过。其余 17 个在 5.3 至 6.9 分之间。

**12 月 12 日一条：** CVE-2026-150297（7.0 分），文档属性被带进 PDF 与图片导出的预览渲染，事件处理器属性在预览时执行脚本。同修 3.9.0。

**12 月 14 日一条，这条没修好：** CVE-2026-151059（8.8 分）。`renderFlashcardV2AnkiTemplate()` 渲染 V2 闪卡模板时把字段内容交给 `flashcardV2ReferenceHTML()` 拼接，绕过了 DOMPurify，带脚本字段的 Anki 卡包被导入并复习时执行。影响 3.9.0 ≤ 版本 < 3.9.1，实际只有 3.9.0 一版。修复提交 `a7a1b1b0fced` 已进 `v3.9.1-alpha.10`，但 3.9.1 正式版没有发布，按口径预发布不算修复发行。

镜像 `v3.9.0`=`latest`（12-10T03:30Z，`sha256:2fec11cb76d4…`）解掉前 22 个，第三个仍中。`zsource/siyuan` 停在 v2.6.3（2023-01），早于 3.9.0，不受影响。

处置很干净：升 v3.9.0，然后**不要导入来路不明的 `.apkg` 卡包**，等 3.9.1。容器里的后果是通过同源 `/api/*` 读写挂载的工作区；桌面客户端还能借内核 IPC 执行本机命令。

**依据**：[GHSA-63w4-vw77-hrfg](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-63w4-vw77-hrfg)

### `chibisafe/chibisafe`

CVE-2026-147820（3.1 口径 8.1 分，4.0 口径 7.2 分）。批量删除接口 `POST /api/files/delete` 只按 UUID 删，不校验文件归属。知道对方文件 UUID 的人可以删掉别人的文件。

影响 6.3.0 至 6.7.0，修 7.0.0。镜像 `v7.0.3`=`latest`（12-11T03:10Z）已修，`v6.7.0` 及更低受影响。

需要先知道 UUID，不是任意文件都能删，所以实际影响是「拿到分享链接或接口返回的人可以清空内容」。

**依据**：[NVD CVE-2026-147820](https://nvd.nist.gov/vuln/detail/CVE-2026-147820)

### `coollabsio/coolify`

四个，三个 9.9 分。共同问题是按团队隔离的边界没守住。

CVE-2026-48739（9.9 分）：`addServer()` 与 `promote()` 接收客户端给的 `network_id` 与 `server_id`，不按团队限定，可把应用挂到别的团队的服务器上，下次部署就在别人主机上跑攻击者的容器。

CVE-2026-48742（9.9 分）：服务资源不按团队限定，加服务动作缺授权检查。拿到别人的 `service_uuid` 就能改配置、启停、删资源或部署任意镜像。

CVE-2026-59737（9.9 分）：Docker Compose 创建对普通成员开放，注入校验只查服务名与 volumes。用 `privileged`、共享宿主命名空间、挂 `/var/run/docker.sock` 就能在默认单机部署上拿到宿主 root，并横向到别的租户。

CVE-2026-48738（8.5 分）：`loadRepositories()` 接受客户端传的 `github_app_id`，可以为别的团队签 GitHub App 安装令牌、克隆其私有仓库。

修复 4.1.1（5 月 27 日）与 4.2.0（7 月 21 日），修复远早于披露。镜像 `latest`=`4.7.10`（11-28）已修，`4.0.0` 与 `4.1.0` 受影响。

Coolify 的默认部署就挂 docker socket，所以 59737 一旦成立就是宿主机级别的失守。多团队共用一个实例的，处置完顺手审一遍现有服务器的团队归属。

**依据**：[NVD CVE-2026-59737](https://nvd.nist.gov/vuln/detail/CVE-2026-59737)

### `coturn/coturn`

CVE-2026-146839（3.1 口径 7.3 分，4.0 口径 7.0 分）。管理命令行（telnet CLI）在第五次密码失败、或收到 `quit` / `bye` / `exit` / `q` / `drain` 时释放 libtelnet 解析器，而调用它的 `_process()` 循环还在用这块内存；同一次读取里跟一个 telnet IAC 字节就会写到已释放内存。后果是进程崩溃或堆损坏。

影响 4.19.0 之前全部版本，修 4.19.0（11-14，PR #2085）。

关键是暴露面很小：要同时满足「启用了管理命令行（`cli-password`）」和「能连到命令行端口」。默认端口 `127.0.0.1:5766` 只听本机，镜像默认启动参数也不带 CLI。没开 CLI 的部署不受影响。

镜像 `4.19.2`=`latest`=`4`=`4.19`（11-19）已修。白名单里另一个 TURN 镜像 `passerma/turnserver` 只有单标签，2025-03-30 构建，比修复版发布早七个多月，按受影响对待，但按标签无法断言具体版本。

**依据**：[coturn PR #2085](https://github.com/coturn/coturn/pull/2085) 、[4.19.0 发行说明](https://github.com/coturn/coturn/releases/tag/4.19.0)

### `dimaskiddo/llama.cpp`

七个。CVE-2026-131837（8.1 分）是销毁词表对象时的释放后使用；CVE-2026-131828 与 CVE-2026-131832 至 CVE-2026-131836（均 7.8 分）是 GGUF 解析与多模态输入路径上的堆溢出。

修复进在主干 PR #31336 之后的提交。镜像是第三方打包，`0.6.0` 构建于 2026-10-09（`sha256:fa772563…`），早于修复，受影响。

这个仓库的标签号是打包项目自己的版本，与上游 llama.cpp 版本无关，所以不能靠标签判断修没修。要用就自建，或者换官方 `ghcr.io/ggml-org/llama.cpp`。

**依据**：[llama.cpp PR #31336](https://github.com/ggml-org/llama.cpp/pull/31336)

### `dpage/pgadmin4`

14 个，8 个在 7.0 分以上，修 9.20.0。这一批的分差很值得看：最高分那条只有 4.0 口径。

CVE-2026-145783（9.3 分，仅 4.0 口径）：Kerberos 票证直接登录的判定被削弱，持票证即可登入，不必走完整认证链。

CVE-2026-145791（8.8 分）：服务端模式下 plain 格式备份恢复会调用 `psql`，恢复的内容可控即可执行命令。

CVE-2026-145785（8.8 分）：多因素认证装饰器没覆盖 Socket.IO 通道与部分路由，认证完整性问题，等于可以绕过二次验证。

CVE-2026-145793（8.6 分）、CVE-2026-145782（7.7 分）、CVE-2026-145792（7.6 分）、CVE-2026-145795（7.3 分，`copy` 注入）、CVE-2026-145789（7.1 分，编辑内容外泄）依次排开，其余 6 个在 7.0 分以下。

镜像 `9.20.0`（12-10T12:09Z）已修，`9.19.0` 及更早受影响。pgAdmin 通常直接挂数据库凭据，这四条 7.0 分以上的都比分数看起来更值钱。

**依据**：[NVD CVE-2026-145791](https://nvd.nist.gov/vuln/detail/CVE-2026-145791)

### `esphome/esphome`

CVE-2026-110781（8.8 分）。编译进固件的强制门户页面把 beacon 帧里的邻近 WiFi 名称直接塞进 `innerHTML`，不编码；`handle_config` 往 `/config.json` 写网络名时也不做 JSON 转义。射程内广播一个特制 SSID，操作员连上设备的热点回退、系统自动弹出门户时脚本执行。门户本身不鉴权，配了 web_server 认证也照样触发。

修复 2026.7.3。镜像 `2026.11.2`=`latest`=`stable`（12-02）已修，`2026.7.2` 及更早受影响。

要说清的是：**风险落在设备固件，容器本身不监听这个门户**。用旧镜像重新编译过设备的，才需要把设备也刷一遍。

**依据**：[GHSA-f5mx-f697-fcp9](https://github.com/esphome/esphome/security/advisories/GHSA-f5mx-f697-fcp9)

### `fnsys/dockhand`

四个，最高 9.9 分，是本周处置最麻烦的一组。

CVE-2026-147484（9.9 分）：`saveStackComposeFile` 对 `moveFromDir` 没做限制，栈的 Compose 更新接口可以路径穿越写容器内任意路径，概念验证代码已公开。影响 ≤1.0.54，修 1.0.55。

CVE-2026-149408（9.0 分）：备份镜像可被改成恶意镜像并以 root 执行。

CVE-2026-149409（8.8 分）：一键关闭全局认证的接口没有二次校验，可把实例变成匿名管理员。

CVE-2026-149410（8.8 分）：`stacks:view` 权限者可通过注入 `PATH` / `LD_PRELOAD` 执行代码。

影响 ≤1.0.58。麻烦在于**官方公告的修复版本栏仍写 None**，而 `v1.0.61` 已于 12-10 推出。镜像标签是提交哈希，`latest` 摘要在 11-28 构建，读不出内置版本。

处置：升到 `v1.0.61` 以上，然后进容器确认一次；管理端口不要对公网开。这个镜像默认要挂 docker socket，一旦被拿下就是宿主机。

**依据**：[GHSA-c22p](https://github.com/advisories?query=dockhand) 、[Hub 标签](https://hub.docker.com/r/fnsys/dockhand/tags)

### `gitlab/gitlab-ce`

CVE-2026-109113（8.5 分）。合并请求流水线的权限检查有误，已认证用户可以让 MR 流水线跑在**受保护分支专用的 secrets 与 runner** 上。影响 18.1 至 19.4.12 之前、19.5 至 19.5.10 之前、19.6 至 19.6.3 之前。

修复 19.4.12、19.5.10、19.6.3，三条线同日推上 Hub：`19.6.3-ce.0`（`latest`，12-09T03:08Z）、`19.5.10-ce.0`、`19.4.12-ce.0`。受影响的是 `19.6.2`、`19.5.9`、`19.4.11` 及更早。

这不是「升级就结束」的类型：跑过旧版本的实例，受保护分支的 CI 变量与部署凭据都该当成可能泄露，要逐个轮换。

**依据**：[GitLab 19.6.3 补丁说明](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-3-released/)

### `gogs/gogs`

CVE-2026-82401（9.6 分）。`DiffBinary` 把分支名直接拼进 `git diff` 参数，没有 `--` 终止符。有仓库写权限的登录用户推一个以 `--output=` 开头的分支，再走 `/:owner/:repo/compare`，git 就把 diff 写到进程可写的任意路径。

实际后果要说准：diff 头部限制了文件格式、内容只有部分可控，主要结果是覆盖或损坏服务端可写文件，导致拒绝服务，不是任意内容写入。仓库协作者级别的账号即可触发。

修复 0.14.4-rc.1 起。镜像 `0.14.4`=`latest`=`0.14`（11-12T02:57Z，`sha256:ad893b78…`）已含修复，**早于 CVE 公开 25 天**。`0.14.3` 及更早受影响。

这是「先修复、后编号」的典型，看到 CVE 日期很新就以为镜像没跟上，会误判。

**依据**：[GHSA-2grc-qr7q-6m36](https://github.com/gogs/gogs/security/advisories/GHSA-2grc-qr7q-6m36)

### `grafana/grafana`

CVE-2026-88965（7.4 分）。注册完成接口不校验调用方是否拥有所填邮箱。开了自助注册的实例，未认证攻击者可替自己并不掌握的邮箱完成注册；没开邮箱验证时不要验证码，开了的话已用过或作废的验证码仍被接受。若该邮箱有待处理的组织邀请，**直接拿到被邀请的角色（最高到组织管理员）**，并在同一响应里拿到已登录会话。

修复线是 12.4.17、13.0.15、13.1.12、13.2.8、13.3.3、13.4.0。镜像 `latest`=`13.3.3`（12-08T10:59Z）正好落在线上，与公告同日推送。

默认关闭注册的实例不受影响。开了的就两条路：升 13.3.3，或直接关掉 `allow_sign_up` 改走 SSO。升完查一遍近期的组织邀请与用户记录。

**依据**：[Grafana 安全公告](https://grafana.com/security/security-advisories/cve-2026-88965)

### `gruntwork/terragrunt`

CVE-2026-104193（7.7 分）。内容寻址存储开启时，Git 源的 `?ref=` 值被当成 git 选项，`GitRunner.Fetch` 构造参数时没有选项终止符。以 `--upload-pack` 开头的 ref 可以让 git 在下载阶段以 terragrunt 用户身份执行命令，而且早于 OpenTofu / Terraform 求值——即使后续 fetch 失败也已经执行完。`--no-cas` 可以绕开受影响路径。

修复 1.1.1（2025-07-14）。镜像的问题不在补丁，在包装：官方镜像最后一次构建是 2025-03-14，最新标签 `2.1.7`，全仓库只有 7 个标签。**这个标签号是镜像打包项目自己的版本（0.0.1 到 2.1.7），与上游 terragrunt 版本无关**，镜像 config 里也只标了 Ubuntu 22.04 与 mise 环境，读不出内置版本。

21 个月没重建，内置版本必然低于修复线，按受影响对待。要用就换官方二进制，或自建 1.1.1 以上的镜像。

**依据**：[GHSA-mgh6-c957-m897](https://github.com/gruntwork-io/terragrunt/security/advisories/GHSA-mgh6-c957-m897)

### `instantlinux/samba-dc`

三条，覆盖白名单里六个 Samba 仓库，是本周最该先看的一组。

CVE-2026-120972（9.8 分，Samba 官方口径）：SMB 会话允许重新认证，而签名与加密密钥仍来自会话最初那次认证，Samba 文件服务器又不校验重新认证的用户与原用户是否一致。攻击者用一个匿名会话加一份重放或中继来的他人认证，就能以受害者权限读写共享，强制签名与强制加密同时失效；受害者是管理员时可能导致远程执行代码。**所有版本受影响。** 这是微软 9 月 8 日 CVE-2026-69676 在 Samba 侧的对应编号。

三套分数要先说清：Samba 官方给 9.8，微软按 PR:L 给 8.8，NVD 12 月 12 日补录时给 8.3（3.1 次级度量、状态 Deferred）。定级以厂商公告 9.8 为准，三套并列保留。

CVE-2026-110538（8.8 分）：AD 域控的 LDAP 里，`extended_base_callback()` 缺授权检查。低权限已认证账号只要对可命名对象有写 `otherWellKnownObjects` 的权限，就能把指针指到内部 `@MODULES` 记录并按 WKGUID 修改，替换新连接的 DSDB 模块链，得到一个不受访问控制列表约束的 LDAP 连接，之后自己加进 Domain Admins，域就交出去了。AD DC 4.0.0 起受影响，修复是拒绝解析以 `@` 开头的特殊 DN 并记录事件；已经写进去的值需要管理员自己清理。

CVE-2026-126983（3.1 口径 7.4 分，官方自算 8.1 分）：AES-128-GMAC 签名的 nonce 由 MessageId 派生，多通道会话绑定时复用；另外带无效签名的 SESSION_SETUP 错误响应也用会话密钥签名，MessageId 由攻击者选，不开多通道也能复用 nonce，暴露 GHASH 密钥后中间人可以伪造签名 PDU。4.15.0 起受影响。

修复版本是 4.25.3、4.24.10、4.23.14。**六个仓库一个都没有到线**：`instantlinux/samba-dc` 的 `latest` 是 `4.23.10-r0`（12-07 构建，`sha256:42a6866c…`），`dockurr/samba` 是 `4.23.10`，`crazymax/samba` 是 `4.23.8`，`servercontainers/samba` 是 `a3.24.1-s4.23.8-r0`，`elswork/samba` 是 `4.21.4`（2025-10），`martianrock/docker-samba` 只有 2019 年的 `latest`。

现在能做的三件事：加 `server smb encrypt = required`（这样重新认证攻击拿不到明文流量）；SMB1 保持关闭；域控侧收紧 `otherWellKnownObjects` 的写权限。

还有一处升级陷阱：CVE-2026-126983 的修复方式是移除 AES-128-GMAC、改回 AES-128-CMAC。**如果配置里把它写成了唯一算法，升级后将无法建立任何 SMB2/3 连接**，升之前必须先把那行删掉。

**依据**：[Samba 安全公告](https://www.samba.org/samba/security/) 、[下载页](https://download.samba.org/pub/samba/)

### `izdock/nfs-ganesha`

CVE-2026-147502（9.8 分）。`xdr_setaclargs` 处理 NFSACL v3 的 `SETACL` 时，ACL 条目数与数组长度不匹配即堆溢出。一个 `acl_access_count` 为 0 却带 4096 个条目的 AUTH_NONE 请求就能打崩 `ganesha.nfsd`，公告称也可能进一步执行代码。

影响 V4.0 至 V15.14。**不需要认证，只要能发 NFSACL 请求。** 上游最新发行仍是 V15.14（12-05），补丁只在 Gerrit 评审 1264793，没有修复版本。

镜像 `latest`=`15`=`15.12`（12-07 构建）低于 15.14，受影响。

不要写成「等镜像更新即可」——上游自己都没有发版。处置落在网络层：NFSACL 端口收进受信网段，或干脆禁用该协议段；只提供 NFSv4 且不用 ACL 的场景可以直接关掉。

**依据**：[Gerrit 1264793](https://review.gerrithub.io/c/nfs-ganesha/nfs-ganesha/+/1264793)

### `jetbrains/teamcity-server`

CVE-2026-136858（9.1 分）。代理注册的认证绕过，攻击者可以把自己的代理注册进构建池，接管分发到该代理的构建任务与其凭据。修 2026.3、2026.2.3、2026.1.7。

这条 12 月 10 日新进已知被利用漏洞目录，处置期限 12 月 13 日——本周唯一一个带强制期限的条目。

镜像侧：`jetbrains/teamcity-server` 的 `2026.3`（12-02）已修。白名单里收录的是代理端镜像，不是服务端，所以这一条的落地要靠服务端仓库自身更新。

**依据**：[JetBrains 安全公告](https://www.jetbrains.com/privacy-security/issues-fixed/) 、[CISA 已知被利用漏洞目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

### `jetbrains/youtrack`

三个内部提权。CVE-2026-146677（8.5 分）是用户合并时的权限校验不当，可提权到系统管理员；CVE-2026-146676（8.0 分）经用户邮箱管理提权；CVE-2026-146675（8.0 分）是项目管理员经组设置提权到系统管理员。

三条都要求已登录，且通常已有项目管理员或更高权限（CVE-2026-146675 与 CVE-2026-146676 还要求高攻击复杂度），属内部提权，不是未认证入口。多团队共用一个实例的场景风险更大。

修复 2026.3.21046。镜像 `2026.3.21046`（11-30）已是修复版，也是当前最新标签——该仓库没有 `latest`，写 `latest` 的 compose 文件拉不到。受影响的典型是 `2026.3.20641` 与 `2026.2.19884`。

**依据**：[JetBrains 安全公告](https://www.jetbrains.com/privacy-security/issues-fixed/)

### `jumpserver/jms_all`

CVE-2026-147801（3.1 口径 8.8 分，4.0 口径 8.7 分）。Ansible 自动化资产清单存在模板注入：有数据库资产管理权限的已认证用户把资产的 `spec_info.db_name` 设成 Jinja2 表达式（例如 `lookup('pipe', …)`），字段未转义就进 inventory，`gather_facts` / `gather_account` / `push_account` 任务运行时由 Ansible 渲染执行——**在自动化执行节点上执行任意系统命令**。

影响 3.0.0 至 5.1.0 之前。公告明确点名两条长期支持线仍在内：4.10.x 直到 4.10.22、3.10.x 直到 3.10.24。

这是本周最容易踩错的一条：镜像 `latest` 与 `v4.10.22` 同摘要（11-27T13:56Z），**拉 `latest` 拿到的正好是公告点名仍受影响的版本**。`v5.2.1`（11-20）与 `v5.1.1`（10-20）已在修复线上。

处置：升 `v5.2.1`；4.10 长期支持版只能等官方回补。过渡期收紧「数据库资产编辑」权限，并检查现有资产的 `spec_info.db_name` 里有没有 `{{` 或 `{%`。

**依据**：[Hub 标签](https://hub.docker.com/r/jumpserver/jms_all/tags?name=v5.2.1)

### `kartoza/geoserver`

11 个，最高 9.2 分。修复统一在 2.27.7（10-18）、2.28.6（11-02）、3.0.2（10-17），CVE 编号 12 月 8 日才公开——又是一批「先修复、后披露」。

CVE-2026-129245（9.2 分）最需要单说：remember-me cookie 的签名密钥默认取发行数据目录里的可预测值 `geoserver`，而签的内容里包含**已存管理员的口令摘要**。拿到数据目录副本的人可以离线伪造一个被当作该管理员接受的 cookie。只改密钥不够，还要清理已有的 cookie。

CVE-2024-35233（9.1 分，延迟公开）：ImageMosaic 的写操作可控文件名与内容，把 JSP 写进 Tomcat 的 `webapps/ROOT` 就是代码执行。区间比本批修复线更早，已升到 2.27.7 / 2.28.6 / 3.0.2 的实例不受影响。

其余九条落在社区模块上：ACL 模块信任 `X-Forwarded-For` 首个地址（CVE-2026-120708，8.7 分）、CSW DirectDownload 关闭后直连仍能下载栅格（CVE-2026-120702，8.7 分）、样式编辑器预览关掉 FreeMarker 自动转义（CVE-2026-129293，8.4 分）、OGC API Styles 挂在匿名安全链上（CVE-2026-129294，8.3 分）、GeoFence 同款转发头问题（CVE-2026-120707，8.2 分）、WPS GeoTIFF 可被 VRT 触发本地读取（CVE-2026-120706，8.2 分）、JWT Headers 从无校验头读角色（CVE-2026-120703，7.6 分）、`wps-download` 的服务端请求伪造（CVE-2026-120701，7.5 分）、JDBC 用户组服务接受未校验的连接串（CVE-2026-120704，7.2 分）。

镜像落地分歧较大。`kartoza/geoserver` 的 `3.0.2`=`latest`（12-06）与 `2.28.6`（11-30）已修；`oscarfonts/geoserver` 的 `2.27.7` 已修；`geonode/geoserver` 的 `2.28.6-latest` 已修。**`thinkwhere/geoserver` 停在 `3.0.1`，仓库没有 3.0.2，受影响；`chbrandt/geoserver` 停在 2.18.3（2021 年），受影响。** 这两个没有修复标签。

**依据**：[GeoServer 安全公告](https://geoserver.org/vulnerability/) 、[NVD CVE-2026-129245](https://nvd.nist.gov/vuln/detail/CVE-2026-129245)

---
### `library/httpd`

2.4.72 于 12 月 9 日发行，一次带走 14 个 CVE（官方分档 1 个 critical、4 个 important、4 个 moderate、5 个 low）。收录口径只算前两档，所以这一组计 5 个。

先说 NVD 的状态：这 14 个在 NVD 全部是 `Received`，没有任何分数。只看 NVD 的话，整批可远程执行代码的洞会被漏掉，所以这批按 Apache 安全团队的自评级别入档。

CVE-2026-137827（critical，NVD 无分）：mod_http2 缺同步。2.4.17 至 2.4.71。并发 HTTP/2 请求打到需要**反查客户端地址**的资源（`Require host`、`HostnameLookups On`）时破坏堆内存、崩溃子进程，官方写明「possibly leading to remote code execution」。没有反向解析的静态站点不成立。修复提交 `2bdd1d8`。

CVE-2026-121991（important）：mod_ssl 在 `ssl_callback_SSLVerify` 上释放后使用。2.4.26 至 2.4.71。按目录设 `SSLVerifyClient` 时，在触发 TLS 1.2 重协商或 TLS 1.3 握手后认证的请求之后补发客户端证书，可崩子进程，**也可让未验证证书被接受**，绕过按证书身份的访问控制。修复提交 `3223ae0`。

CVE-2026-130807（important）：mod_ssl 在 HTTP/2 连接关闭路径上释放后使用。2.4.17 至 2.4.71。请求进行中发一个 TLS 协议错误即可崩子进程，公告写「possibly execute arbitrary code」。

CVE-2026-138782（important）：mod_http2 空指针解引用。2.4.47 至 2.4.71。`:method` 伪首部超过 `LimitRequestLine` 且不在首部块第一位时触发，无需认证。

CVE-2026-141404（important）：mod_http2 可达断言。2.4.55 至 2.4.71。客户端发过 GOAWAY 之后为已重置的流发 DATA，子进程 abort。

镜像侧是本周落地最整齐的一组：`2.4.72`、`2.4.72-trixie`、`2.4.72-alpine`、`2.4.72-alpine3.25` 与浮动标签 `2.4`、`2`、`latest`、`trixie` 全部在 12-10T01:52Z 一起推送，`latest` 与 `2.4.72` 同摘要。受影响的只有 `2.4.71` 及更早。

暴露面按条收窄：CVE-2026-137827 要 HTTP/2 加反查客户端地址；只要开了 HTTP/2，CVE-2026-130807、CVE-2026-138782、CVE-2026-141404 三条都是无认证可打崩子进程的拒绝服务面；CVE-2026-121991 取决于有没有用客户端证书做访问控制。第三方 `centos/httpd-24-centos7`（2021 年停更）与 `blacksmurf/httpd-php7`（2020 年停更）不会出修复镜像。

**依据**：[Apache HTTP Server 2.4 安全页](https://httpd.apache.org/security/vulnerabilities_24.html)

### `library/mongo`

19 个，是本周第三大批次，全部由 MongoDB 自家编号机构提交，NVD 状态 Awaiting Analysis、无 CPE。三类问题。

**未认证可达三个，均 8.7 分。** CVE-2026-147583 是命令应答处理里的空指针解引用，单机或副本集成员上一个未认证客户端就能让进程退出；CVE-2026-147582 是分片组件缺认证，可写入只有集群成员能设的内部逻辑时间值，干扰路由读写与管理操作；CVE-2026-147581 是诊断命令缺认证，可按自选时长占住线程与连接槽位且断开后不释放。

**认证与授权七条。** CVE-2026-141618（8.6 分）：角色的连接来源限制经客户端证书下发时不生效，持受信任 CA 证书的人可以从被排除的网段使用该角色。CVE-2026-141622（7.7 分）：握手认证材料没被标记为敏感，会明文出现在诊断输出里，持集群监控权限的人可以拿别人的凭据重放。其余五条（CVE-2026-141615、CVE-2026-141634、CVE-2026-141641、CVE-2026-141642、CVE-2026-141620，7.0 至 7.1 分）分别是分片管理命令、聚合管道权限计算、视图过滤绕过、间接视图过滤跳过、管理命令接口越权删集合。

**可用性与内存安全九条**，都需要已认证的低权限账号：内嵌 JS 引擎类型混淆、索引键生成无内存上限、更新路径重复处理同一数组元素、profiling 过滤器空指针、写路径释放两次、维护命令选项组合未校验、时序数据解压整数回绕堆溢出、时序集合创建空指针、WiredTiger 释放后使用等。

修复分四条线，11 月 24 日同日发布：7.0.50、8.0.40、8.3.18、9.0.9。**不是每条都在四条线上修**———CVE-2026-141607、CVE-2026-141635、CVE-2026-141640、CVE-2026-141641、CVE-2026-141642 只见于 9.0.9；CVE-2026-141605、CVE-2026-141618、CVE-2026-141634、CVE-2026-141643、CVE-2026-141646 见 9.0.9 与 8.3.18。按自己所在的分支核对，不要以为升到任一版本就全清。

镜像 `library/mongo` 在 12 月 9 日 00:07 至 00:10 之间一次性重建了四个修复标签，`9.0.9` 与 `latest` 同摘要，`8.3.18`、`8.0.40`、`7.0.50` 齐备。`8.0.39`、`7.0.49` 这类旧补丁位已在 Hub 上查不到，凡低于 8.0.40 与 7.0.50 的 8.0 / 7.0 部署都要按受影响处理。

**依据**：[MongoDB 安全公告](https://www.mongodb.com/resources/products/fundamentals/mongodb-security) 、[NVD CVE-2026-147583](https://nvd.nist.gov/vuln/detail/CVE-2026-147583)

### `library/node`

四个高危，12 月安全公告共 17 个 CVE，覆盖 22.x、24.x、26.x 三条线。

CVE-2026-143941（7.5 分）：HTTP/2 的 `respondWithFD()` 在途读被 `RST_STREAM` 复位后释放后使用，远程未认证可打崩服务。CVE-2026-143942（7.5 分）：TLS 1.2 重协商换证书后 `socket.authorized` 不置回 false，双向认证身份可被冒充。CVE-2026-143943（7.4 分）：上一轮 CVE-2026-106072 的修复不完整，`new URL().hostname` 给出带方括号的 IPv6 字面量过不了 `net.isIP()`，只带 DNS 主题备用名的证书可冒充 IPv6 端点。CVE-2026-143948（7.5 分）：crypto 解析带加密头的 PEM 公钥时 OpenSSL 回落去读标准输入或终端，阻塞事件循环。

修复 22.24.0、24.24.0、26.15.0，12 月 9 日 08:56Z 三线同时发行。

这一组的过程值得记一笔：12 月 9 日晚 22 点档检查时，镜像还是 12 月 4 日重建的 `26.14.0` / `24.23.0` / `22.23.5`，三条线全部低于修复版，当时的结论是「无修复标签」。12 月 10 日复查，22.24.0（12-09T21:36Z）、24.24.0（20:04Z）、26.15.0（20:05Z）连同 alpine 变体都已推上，`lts` 已指 26.15.0。**结论按更新后的事实改**，现在拉 `lts` 是安全的。

暴露面按条收窄：CVE-2026-143941 要服务端用 HTTP/2 做静态文件响应；CVE-2026-143942 要开客户端证书校验且允许重协商；CVE-2026-143943 要作为 TLS 客户端去校验对端证书；CVE-2026-143948 要接受外部 PEM 公钥。

**依据**：[Node.js 12 月安全公告](https://nodejs.org/en/blog/vulnerability)

### `library/rabbitmq`

六个，分两类：一个是 RabbitMQ 自己的解析缺陷，五个来自 Erlang/OTP 运行时。

CVE-2026-137016（8.2 分）：Web STOMP 在认证前就启用 `permessage-deflate`，未认证帧的大小限制按单条解压消息算而不按聚合帧算。声明一个大的 `content-length` 后持续发小压缩消息，就能让续接逻辑保留解压分片；这些二进制在堆外，`max_heap_size` 杀不掉连接，少量连接即可耗尽内存终止节点。影响 4.0.0 至 4.0.25 / 4.1.16 / 4.2.10 / 4.3.5 之前，前提是启用了 Web STOMP 且协商了 `permessage-deflate`。

Erlang/OTP 那五条由 EEF 在 12 月 9 日集中发布：CVE-2026-128875（9.2 分）`erts` 的 `inet_drv` 在 `{read_ahead,false}` 且包型为 asn1/line/http 时越界写，远程未认证可打崩 BEAM；CVE-2026-129343（9.1 分）`public_key` 的名称约束交集只比第一棵子树，下级 CA 可签发越权名字；CVE-2026-123639（8.7 分）TLS 证书链不排序或夹带多余证书时，签名验证次数按平方增长，**不需要有效证书**即可占满 CPU；CVE-2026-133565（8.3 分）包解析整数回绕，切片回传能带出虚拟机内存；CVE-2026-116963（7.7 分）`ssh` 同类问题。

修复是 Erlang/OTP 27.3.4.21、28.5.0.10、29.2。镜像这一侧是本周最憋屈的一组：`library/rabbitmq` 的 `latest` 与 `4` 都指向 4.4.1（12-02），里面钉的是 Erlang/OTP **29.1.3**，差一档；`4.3` 与 `4.3.8` 钉的是 **27.3.4.20**，差一个补丁位；`emqx/emqx` 的 6.0.5 标签写 `otp.version=27.3.4.2-11`，也低于修复版。`4.3.9` 与 `4.4.2` 在 Hub 上都是 404。**两条线都没有修复镜像。**

CVE-2026-123639 是这批里最容易被打的一条：只要开了 TLS 监听就成立，RabbitMQ 的 5671、EMQX 的 8883 都是入口，而且不需要有效证书——对方发一堆构造出来的证书链就能把 CPU 占满。这条没有镜像侧解法，只能在入口做连接数与握手频率限制。

**依据**：[Erlang/OTP 安全公告](https://github.com/erlang/otp/security/advisories) 、[NVD CVE-2026-137016](https://nvd.nist.gov/vuln/detail/CVE-2026-137016)

### `library/traefik`

CVE-2026-147640（4.0 口径 8.7 分，3.1 口径 7.5 分）。Compress 中间件的 Brotli 写入器不限内存，每个在途响应占数 MB 状态。未认证攻击者发一个 `Accept-Encoding: br`，在一条 HTTP/2 连接上挂住大量压缩响应就能吃光内存，**所有路由一起不可用**。

影响 3.0.0 至 3.7.20 之前，修 3.7.20（11-24 发布）。镜像 `latest`=`v3.8.1`（12-07T20:12Z）与 `v3.7.21` 同日推送，都已过线；受影响的是 `3.7.19` 及更早。

暴露面取决于两件事：显式启用了 compress 中间件，且 encodings 里有 `br`。公网加 HTTP/2 的入口是正中目标。不想升级的话，从 `encodings` 里去掉 `br`、只留 gzip 与 zstd 也能断掉这条路径。

**依据**：[GHSA-3rh5-223h-cpwr](https://github.com/traefik/traefik/security/advisories/GHSA-3rh5-223h-cpwr)

### `library/xwiki`

七个，分三批，最高 9.2 分，全部由 18.4.1 / 17.10.10 / 16.10.18 这条线修复。

**12 月 8 日两条。** CVE-2026-147156（8.7 分）：用户目录实时表格页面输出字段时不排除「密码」类型，未登录访客打开该页即可拿到全体用户的密码哈希与邮箱，18.2.0 引入、18.4.0 修复，17.10 长期支持线不受影响。CVE-2026-144296（8.7 分）：编辑发布计划对象时 `ReleaseSheetHeader` 把用户可控内容当脚本求值，从 5.1-milestone-1 起至 17.10.9 / 18.4.0 之前，几乎覆盖全部历史版本，需要登录且对某个发布计划有编辑权。

**12 月 9 日两条，都在手工安装的扩展上。** CVE-2026-148717（9.2 分）：Repository Application 扩展的 `ExtensionCode.RepositoryCode` 把仓库取回的代码当脚本执行，装了它和 Repository Server 时**任何访客**可高权限执行，自 3.5M1 起。CVE-2026-148592（8.7 分）：`ExtensionSheet` 的 `repositoryId` 与 `repositoryURI` 未转义，有编辑权用户可存储型执行，自 4.0M1 起。

**12 月 11 日三条。** CVE-2026-149710（9.2 分）：游客可经 `Panels.EditTranslations` 执行代码。CVE-2026-148827（8.6 分）：`/bin/skin` 的 SVG 跨站脚本。CVE-2026-149700（8.6 分）：附件 REST 接口同类问题。

镜像 `18.10.0`（`stable` 与 `latest` 指向，12-02）、`18.4.9`（12-04）、`17.10.15`（`lts` 指向）、`16.10.19`（12-08）都已含修复。受影响的是 `18.2.x`、`18.3.0`、`17.10.8` 及以下、`16.10.17` 及以下。

一个必须提醒的细节：**有一部分修复落在扩展页里，升基础镜像只保证「新装的扩展是好的」**。已经装过 Repository Application 的实例，升级后还要进扩展管理器把该扩展升到同线修复版，否则 CVE-2026-148717 仍在。另外别用镜像 config 里的 `org.opencontainers.image.version` 判版本，那是 Ubuntu 基础镜像的版本（24.04 / 26.04），不是 XWiki 版本，看标签名。

**依据**：[GHSA-hc79-r478-hr8g](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-hc79-r478-hr8g) 、[XWiki 安全公告列表](https://github.com/xwiki/xwiki-platform/security/advisories)

### `linuxserver/ffmpeg`

10 个，全部 7.0 分，是本周「一个补丁都没到手」的最大一组。

CVE-2026-151019（`f_drawgraph`）、CVE-2026-151021（`vf_v360`）、CVE-2026-151025（`vf_stereo3d`，3.0 起）、CVE-2026-151029（`avf_showfreqs`）、CVE-2026-151034（`avf_showvolume`）、CVE-2026-151035（`vf_removelogo`）、CVE-2026-151036（`vf_waveform`）、CVE-2026-151040（`af_headphone`）、CVE-2026-151041 与 CVE-2026-151042（`vf_dctdnoiz`）。

共同点一句话：这些滤镜往输出帧写像素前不校验宽高与数组边界，输入尺寸或参数可控时越界写堆。10 个都只有次级度量，按 3.1 取 7.0 分（4.0 为 7.3 分）。

公告区间统一写到 through 9.1。上游 `n9.1` 打标于 11 月 20 日，仍在内；修复提交在 12 月 8 日至 11 日进主干，`n9.1` 与 `n9.0.3` 都不含（compare 为 diverged），只有 `n9.2-dev` 含修复。也就是说**没有已发布的修复版本**。

镜像 `linuxserver/ffmpeg` 的 `9.0.2`=`latest`（12-11T13:46Z）同样在内。白名单里另有七个打包 ffmpeg 的仓库，一并按受影响处理。

暴露面在「处理外来媒体且参数可被影响」这一侧，容器自身不监听端口。转码服务对外开放上传的场景最该注意：把 `-vf` 参数锁死，不要让调用方自己传滤镜与尺寸。

**依据**：[NVD CVE-2026-151019](https://nvd.nist.gov/vuln/detail/CVE-2026-151019) 、[FFmpeg 安全页](https://ffmpeg.org/security.html)

### `linuxserver/transmission`

CVE-2026-149681（3.1 口径 7.5 分，4.0 口径 8.7 分）。分块处理存在越界读，可读到本不属于该分片的数据。影响 3.00 与 4.0.0 至 4.1.4，修 4.1.5（12-08）。

镜像 `latest`=`4.1.4`（12-08T19:24Z），**比修复版晚几个小时推送，但版本号仍是 4.1.4**，按受影响处理。这类「时间对得上、版本没对上」的情况不能按构建时间推断，只能按版本号判。

**依据**：[NVD CVE-2026-149681](https://nvd.nist.gov/vuln/detail/CVE-2026-149681)

### `litellm/litellm`

CVE-2026-147680（4.0 口径 8.9 分，3.1 口径 8.4 分）。代理把客户端提供的 `api_key`、`api_base`、`base_url` 组装成 deployment 加进 router 的共享列表。已认证攻击者能把别人的流量导到自己控制的服务器，**截获提示词与运维配置里的上游供应商密钥**，或者强迫别人用他的密钥计费。

实质是「多租户共享的 router 状态被单租户写入」。LiteLLM 常被当成团队共用网关，一个有低权限密钥的人就能污染全局路由，影响面远大于这一个账号。

影响 1.63.2 至 1.103.0 之前，修 1.103.0。镜像 `latest`=`1.113.1`（12-09T22:51Z）、`lts`=`1.108.29`（21:00Z）都在线上。受影响的是钉在 1.63.2 至 1.102.x 的部署。

过渡期在 config 里把 `api_base` 限制成白名单，并轮换怀疑已经泄露的上游密钥。

**依据**：[GHSA-m8fp-3f3g-j5p7](https://github.com/BerriAI/litellm/security/advisories/GHSA-m8fp-3f3g-j5p7)

### `lmsysorg/sglang`

五个，全部没有已发布修复版本，`v1.0.0` 全中。

CVE-2026-149106（8.7 分）：`POST /generate` 与 `/v1/completions` 接受超出词表的 `input_ids`（≥ `vocab_size`），触发 CUDA 设备端断言，进程直接终止，在途请求全断。

CVE-2026-149140（8.7 分）：开 multi-item scoring 时 `multi_item_delimiter_indices` 不校验，一个只做 prefill 的 logprob 请求带空或越界分隔位置即抛未捕获异常，连带调度器与进程树退出。

CVE-2026-149693（8.7 分）：`input_embeds` 未校验，同样可打崩进程。

CVE-2026-150648（7.1 分）：Mori 分离式后端的 bootstrap worker 对 REGISTER 与 TRANSFER 消息不鉴权，注册帧长度也无上限，`/route` 端点可读到 ZMQ 地址，邻接攻击者可耗尽 prefill 内存或伪造传输条目。只影响启用 Mori 后端的部署。

影响到 1.0.0（1.0.0 本身也中）。修复的 PR 已合并（#31908、#54627、#57486 相关），但 12 月 4 日发布 v1.0.0 之后没有新发行版，Hub 上也没有 `v1.0.1`。12 月 13 日只推了 `dev` 与 nightly 预发布，不算修复发行。

处置落在网关上：拒绝 `input_ids` 长度超过词表的请求，限制 `input_embeds`，Mori 后端端口不要对外，推理端口只允许受信来源连。

**依据**：[VulnCheck 公告](https://www.vulncheck.com/advisories/sglang-through-1.0.0-denial-of-service-via-out-of-vocabulary-input-ids) 、[PR #31908](https://github.com/sgl-project/sglang/pull/31908)

### `localai/localai`

CVE-2026-149682（8.8 分）。tinygrad 后端在没有沙箱的情况下渲染 `chat_template`，模型提供方可以借此执行代码。影响 4.2.0 至 5.2.0，上游 issue #13103 仍是 open，**没有修复版本**。

这条的危险点在于信任模型来源：只要允许从外部拉模型，就等于允许对方在你的容器里跑代码。镜像 `v5.2.0`（12-05）受影响。

处置：只加载自己审过的模型与模板，8080 只让受信来源连。

**依据**：[LocalAI issue #13103](https://github.com/mudler/LocalAI/issues/13103)

### `martialblog/limesurvey`

三个，只有一个是「能靠升级解决」的。

CVE-2026-137113（7.4 分）：LSA 归档导入绕过问题代码的字母数字校验，把 HTML 存进 `Question.title`；配额规则页直接输出、不做编码，读该调研配额的人在 LimeSurvey 源下执行攻击者脚本。影响 7.10.0 至 7.14.0。**无已发行修复版本**——12 月 3 日的 `7.13.1+261203` 仍在区间内，实测配额视图那一行仍是未编码输出。

CVE-2026-137352（7.4 分）：Map 题恢复功能存在存储型跨站脚本，7.12.1 至 7.13.1，修 7.14.0 build 261208。

CVE-2026-137676（7.2 分）：参与者库属性编辑器的跨站脚本，7.12.1 至 7.14.0，**同样无修复**。

镜像 `latest`=`7-apache`=`7.13.0-261130`（12-04），三条全中；Hub 上没有 7.14.0。6 系的 `6.17.18-261119` 不在 CVE-2026-137113 的声明区间内。

缓解：收回非必要的「调研创建」权限，导入第三方 `.lsa` 后检查配额页标题，并把 `/admin/quotas` 的访问收紧。不要用 `latest` 当修复版。

**依据**：[NVD CVE-2026-137113](https://nvd.nist.gov/vuln/detail/CVE-2026-137113) 、[Hub 标签](https://hub.docker.com/r/martialblog/limesurvey/tags)

### `mattermost/mattermost-team-edition`

CVE-2026-115279（7.2 分）。高级日志配置没有限定只能来自可信配置源。仅持「环境日志」权限的委派管理员，可以通过配置接口把攻击者可控内容写到任意文件系统路径，再借日志落点拿到代码执行，权限等于 Mattermost 进程。

影响 11.7.x ≤ 11.7.14、12.0.x ≤ 12.0.1、11.11.x ≤ 11.11.3、11.10.x ≤ 11.10.4，修 11.7.15、12.0.2、11.11.4、11.10.5，四条线都在 11 月初发行，比公告早一个月。

镜像 `latest`=`12.1.1`（12-01）、浮动标签 `11.7`=`11.7.16`、`12.0`=`12.0.3` 都已修。受影响的只有锁死旧固定版本的部署。

同批还有两个中危：CVE-2026-123121（6.5 分，联邦对端超大响应耗尽内存）、CVE-2026-90886（4.3 分，上传策略在部分附件接口未覆盖），区间相同，一次升级一并解决。

**依据**：[GHSA-xxg2-52qf-xf44](https://github.com/advisories/GHSA-xxg2-52qf-xf44) 、[Mattermost 安全更新](https://mattermost.com/security-updates)

### `maxkeytop/maxkey`

七个，三个 10.0 分，是本周最该先看的一组。

CVE-2026-96783（10.0 分，**无修复版本**）：官方镜像里的 `loginjwkkeystore.jwks` 存的是完整的默认 `maxkey_rsa` 私钥，部署时也不重新生成。`/sign/login/jwt` 用这把内置密钥验证外部 JWT，能取出私钥的人可以离线签发 `sub` 为任意已启用用户名的令牌，直接换到该用户的会话、票据与权限；同一把密钥还签了部分默认应用凭据。**这是镜像自带问题，与部署配置无关，换机器、重装都带不走。**

公告写「无修复版本」。修复提交 92097375 提交于 11 月 10 日，而 4.2.0 发布于 10 月 21 日，没有任何发行版包含它。所以「升到 latest 就没事」在这里不成立。

CVE-2026-96784（10.0 分）：passkey 注册接口默认开启，开始请求接受请求体里的 `userId`、`username`、`displayName`，完成请求再接受一次 `userId`，把提交的 passkey 存到该用户名下，全程不校验登录态、也不校验挑战归属。官方默认数据里管理员 `userId` 为 1，没改过默认数据的部署等于把管理员交出去。

CVE-2026-96785（10.0 分）：`LOGIN_MFA_ENABLED=false` 时，手机号登录不校验短信验证码，可接管包括管理员在内的账号。默认开启多因素认证的部署不受影响。

CVE-2026-96781（9.4 分）：OpenAPI 改密接口只验凭据有效，不校验是否有权管理目标用户，按用户名查人直接改密。持官方初始化数据里那套默认客户端凭据的人，可以把任意已知用户名的密码改成自己定的。

CVE-2026-96782（8.4 分）：管理接口跨租户操作，`getByUsername` 返回别租户用户信息，后续改二次认证方式与状态时不做归属校验。

CVE-2026-77476（8.4 分）：CAS 票据不绑定 service，持 A 应用票据可在 B 应用校验通过，绕过按应用的访问控制。

CVE-2026-77475（7.5 分）：连接器、同步器、第三方登录提供者的取改删端点只校验「是管理员」，不校验租户归属，可读别租户的 clientSecret、把同步器指向攻击者地址。

镜像 `4.2.0`=`latest`（10-19T09:02Z，`sha256:80dae221e294…`）修了后六条，`4.1.12` 及更早七条全中。96783 的修复晚于 4.2.0，镜像内是否仍带默认私钥需要拉层确认，本次未拉层，按**可能仍受影响**对待。

现在能做的四件事：检查 `loginjwkkeystore.jwks` 里有没有私钥、立即轮换登录签名密钥与默认应用的 OAuth 凭据、确认 passkey 注册是否需要登录、确认管理员 `userId` 是否还是 1。

**依据**：[NVD CVE-2026-96783](https://nvd.nist.gov/vuln/detail/CVE-2026-96783)

### `mcp/circleci`

四个，从「未认证命令注入」到「域名重绑定偷令牌」构成一条完整链条。

CVE-2026-95856（9.5 分）：0.16.1 之前的 `run_evaluation_tests` 把 `promptFiles[].fileName` 不加引号拼进生成的流水线 shell 命令；文档推荐的「共享令牌远程部署」在未设 `REQUIRE_REQUEST_TOKEN` 时无需认证，未认证调用方即可在 job 内执行命令并拿到 `CIRCLE_TOKEN`、环境上下文与环境密钥。

CVE-2026-95855（9.0 分）：0.17.0 之前的本地 HTTP 传输不校验 `Host` 与 `Origin`，恶意网页可以用域名重绑定打本机 MCP 端点，用服务器持有的个人访问令牌跑流水线、重跑工作流、发起回滚。

CVE-2026-95858（9.0 分）：0.16.1 至 0.19.2，当 `REQUIRE_REQUEST_TOKEN=false` 且 `MCP_BIND_HOST` 指向非回环网卡时，`Host` 与 `Origin` 检查对非浏览器客户端无效，网络相邻的未认证调用方可调 `/mcp` 全部工具、提交任意流水线配置，在组织 CI 内执行代码。

CVE-2026-95857（8.8 分）：0.19.1 之前 `outputDir`、`csvFilePath`、`jobId` 等参数不校验，可在服务进程有权限的地方建目录、读文件、覆盖文件。

修复：低于 0.19.2 都不安全。镜像是本周最该直接放弃的一个：`mcp/circleci` 只有 `latest`，2025 年 7 月 9 日之后再没推送，没有版本标签，config 里也读不出版本，四条全中且**没有可升的标签**。

处置：改用 `@circleci/mcp-server-circleci@0.19.2` 自建，或在已部署实例上先打开 `REQUIRE_REQUEST_TOKEN`、把 `MCP_BIND_HOST` 收回 `127.0.0.1`，并轮换组织级个人访问令牌。

**依据**：[GHSA-m9x7-h9px-p447](https://github.com/advisories/GHSA-m9x7-h9px-p447) 、[Hub 标签](https://hub.docker.com/r/mcp/circleci/tags)

### `moby/buildkit`

CVE-2026-147368（8.5 分）与 CVE-2026-147367（7.3 分）。恶意客户端可以让 `buildkitd` 把内容写到状态目录之外。BuildKit 是容器运行时组件，不在镜像清单里，但它是构建链的根，单独列出。

修复 v0.35.2，12 月 10 日 16:03Z 推送，`moby/buildkit:v0.35.2` 同在 16:00Z 上架。

**依据**：[BuildKit 发行说明](https://github.com/moby/buildkit/releases)

### `n8nio/n8n`

CVE-2026-149414（7.7 分）：表达式求值的 V8 沙箱可逃逸，工作流里可控的表达式能在宿主进程执行。CVE-2026-149415（7.4 分）：Chroma 节点越权使用凭据。

修复 3.4.0 与 2.49.2（后一条对应 2.49.0 与 3.3.0）。镜像 `latest`=`3.5.6`（12-10T08:06Z）与 `2.49.9` 都已修。

n8n 的暴露面通常比分数严重：它本来就要连各种系统的凭据，沙箱逃逸等于把这些凭据一次交出去。

**依据**：[n8n 安全公告](https://github.com/n8n-io/n8n/security/advisories)

### `nocodb/nocodb`

24 个，8 个在 7.0 分以上，是本周数量第二多的镜像。

CVE-2026-149451（8.1 分）：附件接口跨 base 读写删，拿到别的 base 的附件标识即可操作。CVE-2026-149463（7.7 分）：嵌套 link 端点可逐位还原隐藏列。CVE-2026-149452、CVE-2026-149459、CVE-2026-149460、CVE-2026-149461、CVE-2026-149443 均 7.5 分，分别是共享日历绕过掩码、注册竞态产生影子账号、批量读绕过列可见性、表单 link-picker 读隐藏列、首个注册者竞态抢超级管理员。CVE-2026-149456（7.2 分）：可让服务端挂上内部元数据库并读出口令哈希。

修复 2026.10.2，镜像 `latest`=`2026.11.0`（11-26）已修。

这一批共性是「能看见不该看见的列」。NocoDB 的隐藏列常被当成脱敏手段用，实际它只在界面层生效，接口层漏洞一多就形同虚设。把真正敏感的字段挪到独立表，靠 base 权限隔离，不要靠列掩码。

**依据**：[NocoDB 安全公告](https://github.com/nocodb/nocodb/security/advisories)

### `nydareld/mantisbt`

五个，全部修在 2.28.4，全部是「先修复、后披露」，但镜像一个都拿不到。

CVE-2026-52847 与 CVE-2026-52881（均 9.2 分）：`admin/install.php` 六个反射型跨站脚本注入点，参数直接进 `print_test_result()` 不编码，**无需认证**。内容安全策略的 `script-src` 挡住了内联脚本，但没设 `form-action`，可以渲染钓鱼表单、做 meta 跳转、篡改界面。

CVE-2026-49273（8.6 分）：`adm_config_set.php` 把非字符串配置交给 `Tokenizer`，其中调 `eval()`；PHP 编译期就处理类声明，前缀 `return` 拦不住，管理员可定义类劫持后续自动加载的同名类，以 web 用户执行代码。

CVE-2026-62944（8.6 分）：`print_all_bug_page_word.php` 把附件文件名塞进图片的 `alt` 不编码，已认证用户上传构造文件名的图片，他人打开 HTML 导出页即触发存储型跨站脚本。

CVE-2026-47142（8.5 分）：`history_api.php` 把 `history_order` 配置值直拼进 SQL 的 `ORDER BY`，管理员设置后任何人查看带历史的 issue 即注入；开了 MySQL `FILE` 权限的还能写文件进而执行代码。

白名单里只有 `nydareld/mantisbt`，2019 年 6 月 5 日之后停更，标签只有 1.0.0、1.0.1、1.1.0，Hub 上没有 2.28.4。**这个镜像不要再用**，改用 `mantisbt/mantisbt`（不在白名单，本次未核对）或按上游 2.28.4 自建。切换前先确认 `admin/install.php` 还能不能访问。

**依据**：[GHSA-77x8-3v3h-hrhv](https://github.com/mantisbt/mantisbt/security/advisories/GHSA-77x8-3v3h-hrhv) 、[Hub 标签](https://hub.docker.com/r/nydareld/mantisbt/tags)

### `onlyoffice/communityserver`

三条同出一份 12.9 发行公告。

CVE-2026-142118（9.8 分）：门户用一把所有安装共用的默认密钥签发认证令牌，等于公开，知道它就能伪造管理员令牌。

CVE-2026-142119（9.8 分）：Mono 门户的认证页对 ViewState 不做完整性校验，可构造 ViewState 反序列化，以 ONLYOFFICE 服务账号执行命令。

CVE-2026-142121（8.8 分）：Docker 部署里 `onlyoffice` 服务账号的免密 sudo 权限过大，容器内可提权到 root，属纵深防御项。

三条都由 12.9.0 修复，改动与问题一一对应：每次安装唯一安全密钥、门户开启 ViewState 完整性校验、Docker 内服务权限收窄。

镜像 `12.9.0.1980`（11-16T10:25Z）与 `latest`=`12.9.1.1989`（11-26T12:49Z）**早于 CVE 公开约三周就已修好**；`12.8.0.1971`（2026-05-05）及更早受影响。

CVE-2026-142118 与 CVE-2026-142119 都是未认证入口，条件只有门户的 80/443 对不可信网络开放。升级后所有用户要重新登录，旧令牌随旧密钥失效，需要提前通知。

`onlyoffice/documentserver` 是文档服务独立线，不在本批范围。

**依据**：[ONLYOFFICE 12.9 公告](https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9) 、[GHSA-h48f-5472-x3f9](https://github.com/advisories/GHSA-h48f-5472-x3f9)

### `openemr/openemr`

53 个，全部是 High，没有 Critical，最高 8.8 分。8.6.0 是一次集中安全发版，本批 NVD 共 86 个 OpenEMR 记录，53 个达到高危线，其余 33 个在 3.1 至 6.9 分之间不展开。

绝大多数是越权访问（IDOR）与缺失授权检查。OpenEMR 用患者分组（squad）做数据隔离，二十多条是某个页面或接口忘了校验 `patient_data.squad`，低权限用户换个 `pid` 或 `doc_id` 就能读到别的分组、别的机构的病历、账单、检验结果。单条分数不高，但成批出现说明授权检查散在各处，逐个打补丁收不干净。

四个 8.8 分值得单列：CVE-2026-148869 在 `usergroup_admin.php` 缺授权检查，只有用户管理权限的管理员可以构造请求把别人口令重置成自选值，直接接管医师与护士账号；CVE-2026-148912 是患者门户的 `GenericRouter` 在 `bootstrap_pid` 未设置时跳过路由级访问控制，任何已登录员工都能调门户接口；CVE-2026-148923 是八个端点同时缺授权检查（含 `find_patient_popup.php`、`multi_patients_finder_ajax.php`、`document_helpers.php`、`rule_setting.php`、`addlistitem.php`、`execute_pat_reminder.php`）；CVE-2026-148924 允许已登录后台用户用大写 `GLOBAL:` 键覆盖安全相关的全局配置。

另有一条认证绕过：CVE-2026-123423（8.6 分），OAuth2 授权码流程可跳过基于时间的一次性口令与 U2F 二次验证，知道口令就能登入。

影响 8.6.0 之前全部版本，修复 8.6.0。镜像 `latest` 与 `8.6.0` 同摘要（12-09T06:41Z）已修；`8.5.0` 也在 12 月 9 日重建但低于 8.6.0，**受影响**；`8.0.0`、`8.2.0`、`8.3.0`、`8.4.1` 同日重建，全部受影响。`next`、`dev`、`8.7.0-2026-12-09` 是开发标签，不作修复依据。

处置：升 8.6.0，升级前备份数据库与 `sites/`（含 schema 变更）。公网开放且启用了患者门户的实例风险最高——那批越权是患者账号之间互相越权，等于一个人的病历对另一个患者可见。

**依据**：[OpenEMR 8.6.0 发行说明](https://github.com/openemr/openemr/releases/tag/v8_6_0) 、[Hub 标签](https://hub.docker.com/r/openemr/openemr/tags?name=8.6.0)

### `openmmlab/lmdeploy`

三个，都没有修复版本，上游最新标签仍是 v0.18.0，issue #5242 至 #5244 全部 open。

CVE-2026-147270：`_load_http_url()` 把远程 URL 的响应体整段读进内存，未认证请求指向一个超大响应即可内存耗尽。CVE-2026-147269：`mm_processor_kwargs` 的 `min_pixels` 与 `max_pixels` 能覆盖图像尺寸上限，按请求放大图像即可耗尽显存。CVE-2026-147268：`media_io_kwargs.video` 的 `num_frames` 可设成 `-1`，取消帧采样上限，并发小体积高压缩视频即可内存耗尽。

影响 0.12.3 / 0.13.0 至 0.18.0。镜像 `latest`（12-07 构建）config 里只有 Ubuntu 24.04，读不出内置版本，按受影响处理。

处置：网关层限制图像尺寸与视频帧数，拒绝服务端主动拉取外部 URL。

**依据**：[LMDeploy issue #5242](https://github.com/InternLM/lmdeploy/issues/5242)

### `pihole/pihole`

CVE-2026-145797，官方定级 High。FTL 6.8 配 Core 低于 6.6 时，认证管理员可把 gravity 路径写成带单引号的载荷，经 `PATCH /api/config` 写入后触发 gravity 更新，载荷进入 SQLite 的 `edit()` 函数，以 pihole 用户身份执行系统命令。

信源要分开看：NVD 的描述强调 `files.gravity` 的 SQL 注入，Pi-hole 官方公告的标题是「validate_filepath 回归导致管理员远程执行代码」，同一个 GHSA、同一批修复版本，按官方定级与版本写。NVD 只有 4.0 口径的 8.6 分，没有 3.1 分数。

修复 FTL v6.9（11-11）与 Core v6.6。镜像 `2026.11.0`（=`latest`，11-11T19:40Z）的发行说明明确写明含 FTL 6.9 与 Core 6.6 并修复本 GHSA，**已修，早于 CVE 公开 25 天**；`2026.10.1` 与 `2026.10.0` 只换了基础镜像，FTL 与 Core 未动，受影响。

命令以 pihole 用户运行，但足以读 `/etc/pihole` 配置与查询日志、改 gravity 数据库与 blocklist，等于污染整个 DNS 解析。

**依据**：[GHSA-pj9m-9623-2g75](https://github.com/pi-hole/FTL/security/advisories/GHSA-pj9m-9623-2g75)

### `rayproject/ray`

CVE-2026-126195（8.0 分）。`ray.data.read_numpy()` 背后的数据源无条件调用 `numpy.load(allow_pickle=True)`，object dtype 的 `.npy` 里内嵌的 pickle 流在读取时被反序列化执行。更麻烦的是 `allow_pickle=True` 在转发调用方参数之前就绑死了，调用方用公开接口恢复不了安全值，传 `allow_pickle` 反而报类型错误。

影响：能影响被读 `.npy` 内容的人（共享文件系统、多租户对象桶、上游 ETL 产物）可以在执行读取的任务里跑任意 Python 代码，拿到该进程的文件系统、环境变量、云凭据与在途数据。不需要 Ray 集群凭据，网络隔离与令牌认证都挡不住。

修复 2.57.0。镜像 `2.57.2`（11-24T19:30Z）已修，`latest` 于 12 月 5 日重新推送。

**依据**：[GHSA-3pfc-79r8-p8r7](https://github.com/ray-project/ray/security/advisories/GHSA-3pfc-79r8-p8r7)

### `requarks/wiki`

CVE-2026-150511（8.8 分）。Git 存储模块跟随符号链接，有仓库写权限的人即可覆盖 `.git/config` 写 `core.fsmonitor`，以进程身份执行命令。

影响 3.0.0 至 3.3.0，修 3.3.1。镜像 `3.9.0`（=`latest`=`3`，12-08T21:51Z）已修——**但 Hub 上没有 3.3.1 这个稳定标签**，只有 `3.3.1-dev.*`。也就是说 3.x 早期用户想「精确升到 3.3.1」是做不到的，只能跳到 3.9.0。

`linuxserver/wikijs` 停在 2.5.317，属 2.x 线，不受本条影响。

**依据**：[NVD CVE-2026-150511](https://nvd.nist.gov/vuln/detail/CVE-2026-150511)

### `seafileltd/seafile-mc`

CVE-2026-150206（8.8 分）。`seafevents` 在把旧版 wiki 转成知识库时，把 Markdown 文件名直接拼进 SQL；注入后可读任意库表值，再经智能链接接口读走管理员 API 令牌接管账号。

影响 13.0.32 及以下、14.0.0 至 14.0.12。**无修复版本**：修复提交 `94a8fe75`（12-09）已进主干，但 14.0.13 与 13.0.33 都没有发布。

镜像正踩在区间端点上：`14.0.12`（=`14.0-latest`，12-10T03:58Z）与 `13.0.32`（=`13.0-latest`，12-04T03:33Z）。14.0.12 构建于修复提交之后一天，但镜像里 seafevents 是独立组件，**不能按构建时间推定已修**，需要进容器看该组件版本。`foxel/seafile` 停在 11.0.12（2024-08），也在区间内。

处置：知识库转换接口（`/api/v2.1/convert-wiki/`）只对管理员开放，收紧智能链接接口的令牌签发权限。

**依据**：[NVD CVE-2026-150206](https://nvd.nist.gov/vuln/detail/CVE-2026-150206)

---
### `snipe/snipe-it`

CVE-2026-130175（8.5 分）。8.7.0 至 8.8.0，在严格的多公司模式（`null_company_is_floater` 为 false）下，没有任何公司归属的已认证用户可以通过 `Company::isCurrentUserHasAccess()` 的判定。配合常规报表权限，可调到 `ReportsController::currentUserCanAccessAcceptance()`，**软删除别家公司的待签收记录、对别家用户群发提醒邮件**；列表仍按公司隔离，所以越权动作在界面上看不出来。

修复 8.8.0。镜像 `v8.8.0`（09-30）、`v8.8.6`（12-04）、`latest`（12-09T21:33Z）都已修，受影响的是 `v8.7.x` 这一段。

需要多公司配置且该项为 false 才成立，单公司部署不受影响。

**依据**：[GHSA-8hq6-r8cw-gqwh](https://github.com/grokability/snipe-it/security/advisories/GHSA-8hq6-r8cw-gqwh)

### `snowdreamtech/dropbear`

CVE-2026-146431（8.7 分）。libtomcrypt 的 ECDSA 签名存在计时侧信道，反复建连观察时间差可以**逐步还原主机私钥或用户认证密钥**。nistp256 在 32 位系统上约 1500 次连接、64 位约 150 万次，网络下仍可观测。

修复 2026.95，上游 12 月 9 日 15:13Z 才发。镜像 `latest` 停在 `2025.89.0`（2026-10-30），最新标签是 `2026.91.0-alpine`，**Hub 上没有 2026.95**，按受影响处理。

处置：等镜像跟进；期间把公网 SSH 收到堡垒机后，或临时只保留 Ed25519 与 RSA 主机密钥，并准备轮换主机密钥——这类侧信道攻击一旦跑够次数，密钥就该当成已泄露。

**依据**：[Dropbear 2026.95](https://github.com/mkj/dropbear/releases/tag/DROPBEAR_2026.95)

### `ubuntu/mlflow`

九个，CVE-2026-133996 至 CVE-2026-134004，均 7.8 分，全部在模型加载器的反序列化与代码注入路径上：加载模型时对不可信内容做反序列化，等于把模型仓库当成代码执行入口。

ZDI 没有给出受影响区间与修复版本。镜像侧无法核对：`ubuntu/mlflow` 只有 `2.1.1`（2023-10），`bitnami/mlflow` 的免费标签已清零。两个仓库都不构成可用的修复路径。

要跑 MLflow 服务端就用官方 pip 包装 3.x，并把模型注册表的写权限收紧——这条的实际风险取决于谁能往注册表里推模型。

**依据**：[ZDI 公告索引](https://www.zerodayinitiative.com/advisories/published/)

### `vesoft/nebula-graphd`

CVE-2026-145810（9.8 分）。metad 的 Thrift MetaService 对用户与角色管理接口没做认证。任何能连上 metad 端口的人都能列出全部账号的口令哈希（无盐 MD5）、创建账号、授予 GOD 角色、重置任意口令，之后接管所有图空间。

影响 through 3.8.0，即目前所有发行版。**没有修复版本**：上游最新发行仍是 v3.8.0（2024-05-17），没有 3.8.1；`AuthenticationProcessor.cpp` 最后一次提交是 2023-02-20，主干至今没合入认证校验。

镜像 `v3.8.0`、`v3`、`latest` 是同一摘要（2024-05-17），全部受影响；`nightly`（2026-09-08）是开发构建，上游没有对应发行版，不能当修复版本。

暴露面要看清：受影响的是 metad，不是 graphd。只对外开 graphd 9669 的部署不会被打穿，但同集群的 metad 一旦暴露，攻击者不需要任何凭据就能拿到整个图数据库。跑完整集群的还要同时处理 `vesoft/nebula-metad`（不在白名单）。

处置：metad 端口只对集群内网开放；如果曾经暴露过，按已泄露处理，轮换全部账号口令。

**依据**：[VulnCheck 公告](https://www.vulncheck.com/advisories/nebulagraph-through-3.8.0-missing-authentication-in-metad-user-management-rpcs)

### `vllm/vllm-openai`

CVE-2026-145037（4.0 口径 7.1 分，3.1 口径 6.5 分）。`/v1/systemone` 的 `chat_template_kwargs` 绕过了 `validate_chat_template()`，可以替换钉死的 system 块、插入特殊 token 与轮次边界，等于把系统提示词与对话结构的控制权交出去。

影响 0.32.0rc0 至 0.34.0 之前，修 0.34.0。这一条 12 月 4 日 16:10Z 公开，正好落在两档之间，是按不漏扫补录进来的，不是新披露。

镜像 `latest` 已于 12-09T09:36Z 推到 **v0.35.0**，主流通道已修；受影响的是钉在 0.32 与 0.33 的部署。

**依据**：[NVD CVE-2026-145037](https://nvd.nist.gov/vuln/detail/CVE-2026-145037)

### `xuxueli/xxl-job-admin`

CVE-2026-145815（7.6 分）。`/jobinfo/update` 只校验请求里提交的 jobGroup 权限，不校验目标任务当前所属的分组。role 0 用户把自己组 ID 与别组 job id 一起提交，就能把对方组的任务挪到自己组，替换调度表达式、执行器 handler 与参数，再启停、触发。

影响 through 3.5.0。**没有修复版本**：issue #4027（11-12 提出，附完整代码引用）仍是 open，最新发行 3.5.0（2026-10-09），没有 3.5.1。

镜像三个仓库都在区间内：`xuxueli/xxl-job-admin:3.5.0`（10-09）、`osmiling/xxl-job:3.5.0`（10-20）受影响，`henriy/xxl-job` 只有 `V2.1.2`（2021-06-15）一个标签，五年未更新。

暴露面需要已认证的低权账号加至少一个分组权限。管理端 8080 对公网开放且有共用账号或弱口令时，就变成外部可打；任务参数可控，最终能落到执行器主机上。

处置：清理 role 0 账号、按最小权限重划分组、管理端只对内网开放，等 3.5.1。

**依据**：[xxl-job issue #4027](https://github.com/xuxueli/xxl-job/issues/4027)

---

## 三、补丁还没到手的二十个

到 12 月 14 日 09:00，下面这二十个镜像要么上游没有修复版本，要么修复版发了但镜像里没有，要么仓库本身已经停更。分四列写，是为了排期时知道在等谁、等什么。

| 镜像 | 卡在哪 | 现在做什么 | 复查节点 |
|------|--------|------------|----------|
| [`vesoft/nebula-graphd`](https://xuanyuan.cloud/r/vesoft/nebula-graphd) | 9.8 分，主干至今没合入 metad 认证 | metad 9559 只对集群内网开，口令按已泄露轮换 | 3.8.1 发行 |
| [`maxkeytop/maxkey`](https://xuanyuan.cloud/r/maxkeytop/maxkey) | CVE-2026-96783 的修复提交晚于 4.2.0 | 换掉 `loginjwkkeystore.jwks` 里的默认私钥，轮换默认应用凭据 | 4.2.1 或 4.3.0 |
| [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc) | 六个仓库都没有 4.23.14 / 4.24.10 / 4.25.3 | 加 `server smb encrypt = required`，SMB1 关闭 | 任一仓库推 4.23.14 |
| [`izdock/nfs-ganesha`](https://xuanyuan.cloud/r/izdock/nfs-ganesha) | 9.8 分，补丁只在 Gerrit 评审 | NFSACL 端口收内网，或禁用该协议段 | V15.15 发行 |
| [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg) | 10 个 7.0 分，修复只在 `n9.2-dev` | 锁死 `-vf` 参数与输入尺寸，不让调用方传 | n9.2 发行 |
| [`seafileltd/seafile-mc`](https://xuanyuan.cloud/r/seafileltd/seafile-mc) | 14.0.13 / 13.0.33 未发布 | 知识库转换接口只给管理员，收紧智能链接令牌 | 14.0.13 发行 |
| [`lmsysorg/sglang`](https://xuanyuan.cloud/r/lmsysorg/sglang) | 五个都无发行版，`v1.0.0` 全中 | 拦超词表 `input_ids`，Mori 后端端口不对外 | v1.0.1 发行 |
| [`localai/localai`](https://xuanyuan.cloud/r/localai/localai) | 上游 issue 仍 open | 只加载自己审过的模型与模板 | issue 关闭 |
| [`openmmlab/lmdeploy`](https://xuanyuan.cloud/r/openmmlab/lmdeploy) | 三个都无修复，issue #5242–5244 全 open | 限 `max_pixels` 与 `num_frames`，禁服务端拉外部 URL | 上游发版 |
| [`nydareld/mantisbt`](https://xuanyuan.cloud/r/nydareld/mantisbt) | 2019 年停更，Hub 无 2.28.4 | 停用该镜像，换 `mantisbt/mantisbt` 或自建 | 建议直接替换 |
| [`mcp/circleci`](https://xuanyuan.cloud/r/mcp/circleci) | 2025-07 后未推，无版本标签 | 改用 0.19.2 自建，打开 `REQUIRE_REQUEST_TOKEN` | 建议直接替换 |
| [`atlassian/bamboo-server`](https://xuanyuan.cloud/r/atlassian/bamboo-server) | 2024-02 停更，最高 9.5.1 | 换 `atlassian/bamboo` 13.0.3，或自建 | 建议直接替换 |
| [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey) | CVE-2026-137676 与 CVE-2026-137113 无补丁，CVE-2026-137352 需 7.14.0 | 收回非必要「调研创建」权限，导入 `.lsa` 后查配额页标题 | 7.14.0 发行 |
| [`ubuntu/mlflow`](https://xuanyuan.cloud/r/ubuntu/mlflow) | 两仓库都无法核对版本 | 改用 pip 包的 3.x 服务端，收紧注册表写权限 | 上游给区间 |
| [`snowdreamtech/dropbear`](https://xuanyuan.cloud/r/snowdreamtech/dropbear) | 需 2026.95，Hub 最高 2026.91 | SSH 收到堡垒机后，只留 Ed25519 与 RSA 主机密钥 | 镜像推 2026.95 |
| [`fnsys/dockhand`](https://xuanyuan.cloud/r/fnsys/dockhand) | 公告修复版本栏仍写 None | 升 `v1.0.61` 并进容器确认，管理端口不对公网 | 公告更新 |
| [`gruntwork/terragrunt`](https://xuanyuan.cloud/r/gruntwork/terragrunt) | 镜像 21 个月未重建，内置版本必然过低 | 换官方二进制，或自建 1.1.1 以上 | 镜像重建 |
| [`dimaskiddo/llama.cpp`](https://xuanyuan.cloud/r/dimaskiddo/llama.cpp) | 0.6.0 停 2026-10，未含修复 | 自建含 PR #31336 的版本，或换官方 ghcr 镜像 | 镜像重建 |
| [`library/rabbitmq`](https://xuanyuan.cloud/r/library/rabbitmq) | 4.4.1 钉 Erlang/OTP 29.1.3，`4.3.9` 与 `4.4.2` 不存在 | 5671 与 8883 做连接数与握手频率限制 | 4.3.9 / 4.4.2 上架 |
| [`4km3/dnsmasq`](https://xuanyuan.cloud/r/4km3/dnsmasq) | 上游 2.94 未发，两镜像都在区间内 | 关 DHCPv6 中继，53/udp 与 853 只允许受信网段 | 2.94 发行 |

---

## 四、确认你拉的是哪一份

这一周有四处「标签写的不是你以为的版本」，都是实测出来的。

**第一处，`latest` 就是受影响版本。** `jumpserver/jms_all` 的 `latest` 与 `v4.10.22` 同摘要，而 4.10.x 长期支持线直到 4.10.22 都还在公告点名范围内。写 `latest` 的 compose 文件拉到的正好是中招的那一版。

**第二处，构建时间对得上、版本号没对上。** `linuxserver/transmission` 的 `latest` 是 12 月 8 日 19:24Z 推的，比 4.1.5 的发行时间还晚，但标签与配置里写的仍是 `4.1.4`。按时间推断会得出「已修」，按版本号判是「受影响」。这种情况一律以版本号为准。

**第三处，标签号与上游无关。** `gruntwork/terragrunt` 的 `2.1.7` 是镜像打包项目自己的版本，不是 terragrunt 的版本；`dimaskiddo/llama.cpp` 的 `0.6.0` 同理。这两个仓库都不能靠标签判断内置组件版本，必须进容器读。

**第四处，镜像标注的版本是基础镜像的。** `library/xwiki` 的 config 里 `org.opencontainers.image.version` 是 Ubuntu 的 24.04 / 26.04，不是 XWiki 版本。看标签名，别看标注。

四条命令足够确认。

```bash
# 1) 看构建时间与镜像自带的版本标注
docker image inspect <镜像> --format '{{.Created}} {{index .Config.Labels "org.opencontainers.image.version"}}'

# 2) 进容器读组件版本，比标签可靠
docker run --rm --entrypoint sh <镜像> -c 'samba --version 2>/dev/null | head -1; transmission-daemon -v; dropbear -V; nginx -v'

# 3) 读 Erlang/OTP 与打包进去的运行时
docker run --rm --entrypoint sh <镜像> -c 'erl -noshell -eval "io:format("~s~n", [erlang:system_info(otp_release)]), halt()."'

# 4) 固定到具体摘要，避免浮动标签再次变化
docker pull <镜像>@sha256:<摘要>
```

对 `fnsys/dockhand`（标签是提交哈希）、`mcp/circleci`（只有一个 `latest`）、`ubuntu/mlflow`（停更两年）这三个，前三条命令都只能得出「更正不了」，唯一稳妥的做法是换成能锁版本的仓库。

---

## 五、信源索引

| 产品 | 官方入口 | 备注 |
|------|----------|------|
| MaxKey | [NVD CVE-2026-96783](https://nvd.nist.gov/vuln/detail/CVE-2026-96783) | 公告写无修复版本，修复提交晚于 4.2.0 |
| Samba | [Samba 安全公告](https://www.samba.org/samba/security/) | 9.8 为官方口径，微软 8.8、NVD 8.3，三套并列 |
| Apache HTTP Server | [2.4 安全页](https://httpd.apache.org/security/vulnerabilities_24.html) | 14 个 CVE 中 5 个达收录线，NVD 全部无分 |
| OpenEMR | [v8_6_0 发行说明](https://github.com/openemr/openemr/releases/tag/v8_6_0) | 86 个记录中 53 个达高危线，全部 High |
| MongoDB | [MongoDB 安全](https://www.mongodb.com/resources/products/fundamentals/mongodb-security) | 19 个不在四条修复线上平均分布 |
| pgAdmin 4 | [NVD CVE-2026-145791](https://nvd.nist.gov/vuln/detail/CVE-2026-145791) | 最高分那条只有 4.0 口径 |
| Coolify | [NVD CVE-2026-59737](https://nvd.nist.gov/vuln/detail/CVE-2026-59737) | 三个 9.9 分，修复在 5 月与 7 月 |
| GeoServer | [GeoServer 漏洞页](https://geoserver.org/vulnerability/) | 11 个中 9 个挂在社区模块上 |
| SiYuan | [GHSA-63w4-vw77-hrfg](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-63w4-vw77-hrfg) | 3.9.0 修 22 个，Anki 卡包那个等 3.9.1 |
| XWiki | [GHSA-hc79-r478-hr8g](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-hc79-r478-hr8g) | 部分修复落在扩展页，升镜像后要升扩展 |
| Erlang/OTP | [OTP 安全公告](https://github.com/erlang/otp/security/advisories) | 拖累 RabbitMQ 与 EMQX 两条线 |
| FFmpeg | [FFmpeg 安全页](https://ffmpeg.org/security.html) | 10 个只修在 `n9.2-dev` |
| Atlassian | [12 月安全公告](https://confluence.atlassian.com/security/security-advisories) | 修复版本读 JIRA API 的 `fixVersions` |
| CISA 已知被利用漏洞目录 | [已知被利用漏洞目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 本周 1815 升至 1826，新增 11 个里只有 TeamCity 有镜像 |
| 其余 | 各项目 GitHub 的 security/advisories | 逐节已给到具体编号 |

本周覆盖 2026-12-07 09:00 至 2026-12-14 09:00，共 14 份巡检档。三处过程需要交代：12 月 9 日 NVD 停更约 15 小时，当晚改用 CVE.org 官方仓库的当日增量取证，取到 13 个；12 月 10 日恢复后整批补入 1454 个，那 13 个的分数与当时一致，无需改判。阿里云漏洞库 12 月 8 日起改为纯前端渲染，服务端不再输出列表，本周全程以 GitHub 全局公告与 NVD 交叉核对。12 月 12 日与 13 日晚间档均无新增条目，12 月 14 日晚间档截至发稿尚未出档。

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/container-security-weekly-2026-12-14-security-advisory)

---

**轩辕镜像安全团队**
2026 年 12 月 14 日


