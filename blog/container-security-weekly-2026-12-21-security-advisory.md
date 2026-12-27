# 容器镜像漏洞周报（12.14–12.21）：Apache Traffic Server 两个 10.0 分漏洞镜像没有修复标签，Keycloak 9.6 分能接管任意账号

![容器镜像漏洞周报（12.14–12.21）：Apache Traffic Server 两个 10.0 分漏洞镜像没有修复标签，Keycloak 9.6 分能接管任意账号](https://img.xuanyuan.cloud/docker/blog/docker-security/docker-security-1214-1221.webp)

*分类: Docker部署教程 | 标签: 漏洞周报,容器安全,CVE,安全公告,Traffic Server,Keycloak,Snipe-IT,XWiki,Valkey,PHP,Node.js,Langflow,Samba | 发布时间: 2026-12-21 10:24:02*

> 12 月 14 日至 20 日，与容器镜像相关的高危漏洞 49 组、191 个新增，其中 26 个是 9.0 分及以上的严重（Critical）级别，涉及 46 个镜像条目与 3 个容器运行时。Apache Traffic Server 同批 19 个，两个 10.0 分，openeuler/traffic-server 停在 10.2.1，10.2.2 与 9.2.17 标签都不存在。Keycloak 一次 8 个，9.6 分那条外部身份源代理登录只记流程不记用户，切换会话就能变成任意本地用户，含 realm 管理员。Snipe-IT 12 个，9.8 分那条在按 HTTP_ 前缀配远程用户头时，未认证即可冒充超管。XWiki 六天出了六批 19 个，全部由 18.10.1 / 18.4.10 / 17.10.16 / 16.10.20 这条线覆盖。另有 22 个镜像这一周拿不到可用补丁。

## 怎么用这份清单

三步。第一，确认自己在跑哪个仓库、哪个版本标签。第二，在下面的速查表里按仓库名找到它，「处置」那一列就是结论。第三，需要细节就翻到同名小节，那里写了受影响区间、修到哪一版、官方公告在哪。

速查表与正文用同一套排序，都按仓库名的字母顺序。同一产品有多个仓库时，速查表合成一行，正文合成一节。

这一周的条目数（191 个）比上一期（272 个）少了三成，但分数线抬高了：最高分从 10.0 继续顶格，而且两个 10.0 分落在同一个产品的同一批公告里——Apache Traffic Server 一次公开 39 个，19 个达到收录线，其中 `CVE-2026-150543` 与 `CVE-2026-150577` 都是 10.0 分。更关键的是镜像侧：`openeuler/traffic-server` 最新只到 10.2.1，10.2.2 与 9.2.17 两个修复标签在 Docker Hub 上都不存在。

这一周仍然由少数产品的批量发版主导。Langflow 32 个、Traffic Server 19 个、Snipe-IT 12 个、JupyterLab 11 个、MediaWiki 10 个、PHP 8 个、Keycloak 8 个、Valkey 8 个，八批合计 108 个，占全部 191 个的 57%。密集发版的好处是处置动作少，一次升级解决几十个；坏处是会看漏同批里没修完的那几个——Langflow 的 1.13.4 修了 IBM 7300040 的一批，仍有三个要 1.13.5；Tomcat 的 11.0.30 能一次修完，但 9.0 线停在 9.0.125，旧版本不升就漏。

XWiki 是另一种节奏。六天出了六批，12 月 14 日 2 个、15 日 2 个、16 日 5 个、17 日 2 个、18 日 5 个、19 日 3 个，合计 19 个，从游客就能执行代码的 `CVE-2026-152679` 到只要评论权限就能触发的存储型跨站脚本。它不适合逐批处理，因为最终都落到同一条最低安全版本线：`18.10.1` / `18.4.10` / `17.10.16` / `16.10.20`。这一周的 XWiki 一次升到位，比盯着每一条编号省事。

身份与认证类漏洞这周特别集中，而且都打在入口上：Keycloak 9.6 分的外部身份源代理登录状态绑定缺失，合法代理账号就能切换成任意本地用户；FreeIPA 的 `389-ds-base` 9.8 分，未认证的 LDAP 客户端可以改写服务器证书信任库；Snipe-IT 9.8 分，远程用户头配成 `HTTP_` 前缀时 GET `/login` 就能冒充超管；GLPI 9.2 分，按服务器变量认证时会绕过登录。这类产品的共同点是它们本身就是身份入口，补丁优先级应当高于同分的业务系统漏洞。

按落地状态分，本周是三类。

第一类，镜像已经在修复线上，换标签即可。`library/php`、`library/node`、`library/tomcat`、`keycloak/keycloak`、`valkey/valkey`、`snipe/snipe-it`、`langflowai/langflow`、`library/mediawiki`、`library/nextcloud`、`library/xwiki`、`library/haproxy`、`tenable/nessus`、`litellm/litellm` 都属于这一类，绝大多数是 12 月 15 日至 19 日之间推上去的。

第二类，上游发了修复版，镜像没跟上。`openeuler/traffic-server`、`linuxserver/ffmpeg`、`gplane/pnpm`、`snowdreamtech/dropbear`、`sanjayraja600/suitecrm-web`、`temporalio/auto-setup`、`linuxserver/libreoffice`、`instantlinux/samba-dc` 等二十二个都在第三节单列。`freeipa/freeipa-server` 的情况特殊：12 月 17 日整批重建，按构建时间与 AlmaLinux 仓库里的包版本推断已含修复，但没在容器里实测，所以复核命令单独写在小节里。

第三类，上游根本没有修复版本。`pulp/pulp`、`gists/lighttpd`、`pytorch/torchserve`、`toniblyx/prowler`、`alpine/sqlite`、`mikefarah/yq`、`hiyouga/llamafactory`、`mxxm/llama-cpp-gfx906`、`dinkydocker/dinky-standalone-server`、`kamailio/kamailio-ci`、`donlelef/r-shiny-shinytest` 在这一类。其中 `pytorch/torchserve` 与 `kamailio/kamailio-ci` 的仓库已经停止维护或归档，问题不是「等不等得到补丁」，而是「还能不能用」。

还有两处数据事件要提前说明，不影响结论。NVD 从 12 月 19 日 06:41Z 起停更，12 月 20 日 09 点档没有新记录；20 日晚间改用 CVE.org 官方仓库 `cvelistV5` 的提交增量取证，取回 431 个新披露编号，筛出 7 组 34 个。阿里云漏洞库整周仍是纯前端外壳，列表接口没有可用数据，全程以 NVD 与 GitHub 公告交叉核对。

容器运行时这周动了三处：runc 1.4.5 / 1.5.4 / 1.6.1，只影响使用 `tmpcopyup` 的 Podman、CRI-O 与 Buildah，Docker 与 containerd 不在射程；Kata Containers 4.0.0 修 Dragonball 的 guest 逃逸；Docker Desktop 4.103.0 修增强容器隔离（ECI）的设备节点权限。三家都没有独立应用镜像，明细在第二节末尾。

---

## 一、速查表

| 镜像 | 本周最高评分与漏洞数 | 处置 |
|------|------|------|
| [`alpine/openclaw`](https://xuanyuan.cloud/r/alpine/openclaw)（另有 `1panel/openclaw` 等 13 个仓库） | 8.8 分，1 个 | 升 2026.10.1；`1panel/openclaw`、`1186258278/openclaw-zh`、`cnrock/openclaw`、`dr34m/openclaw` 已跟上，其余十个停在 2026.6–2026.7 |
| [`alpine/sqlite`](https://xuanyuan.cloud/r/alpine/sqlite) | 7.8 分（4.0 口径 8.5 分），2 个 | 无已发布修复版，修复只在主干提交；等 3.55.x 之后的发行版，不收不可信数据库文件 |
| [`apache/airflow`](https://xuanyuan.cloud/r/apache/airflow) | 官方定级 Important（NVD 无分），1 个 | 升 3.4.1；`latest` 已指 3.4.1，3.4.0 及更早受影响 |
| [`b3log/siyuan`](https://xuanyuan.cloud/r/b3log/siyuan)（另有 `zsource/siyuan`） | 9.3 分，6 个 | 升 v3.9.0；`zsource/siyuan` 停在 2023 年，换官方镜像 |
| [`dinkydocker/dinky-standalone-server`](https://xuanyuan.cloud/r/dinkydocker/dinky-standalone-server) | 7.3 分（4.0 口径 6.9 分），1 个 | 1.2.6 未发布，无修复版本；SqlGateway 端口不对公网开 |
| [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr)（另有 `tuxgasy/dolibarr`） | 8.8 分，3 个 | 24.0.3 修掉 1 个；新增 2 个要等 24.0.5，镜像 `latest` 24.0.4 仍受影响 |
| [`donlelef/r-shiny-shinytest`](https://xuanyuan.cloud/r/donlelef/r-shiny-shinytest) | 8.7 分（仅 4.0 口径），1 个 | 需 shiny 1.16.0，镜像 2022 年 8 月后停更；只当测试基座，对外应用自建 |
| [`freeipa/freeipa-server`](https://xuanyuan.cloud/r/freeipa/freeipa-server) | 9.8 分，2 个 | 12-17 重建镜像推断已含 `389-ds-base 3.3.0-7.el10_3`，进容器 `rpm -q` 复核；未确认前 389 / 636 限内网 |
| [`gists/lighttpd`](https://xuanyuan.cloud/r/gists/lighttpd) | 7.5 分（4.0 口径 8.7 分），1 个 | 上游最新仍 1.4.85，无修复版本；停 `mod_webdav`，前置代理拦畸形 `Timeout` 头 |
| [`glpi/glpi`](https://xuanyuan.cloud/r/glpi/glpi)（另有 `diouxx/glpi`、`fametec/glpi`） | 9.2 分（仅 4.0 口径），1 个 | 升 11.0.12 / 12.0.1；`latest` 12.0.3 已修，两个旧仓库受影响 |
| [`gplane/pnpm`](https://xuanyuan.cloud/r/gplane/pnpm) | 7.5 分，1 个 | 需 11.28.5，Hub 没有该标签，`latest` 停在 09-07 的 11.26.0 |
| [`halohub/halo`](https://xuanyuan.cloud/r/halohub/halo) | 7.3 分（4.0 口径 6.9 分），1 个 | 升 2.27.2；`latest` 停在 2022 年 11 月，不能按 latest 判断 |
| [`hiyouga/llamafactory`](https://xuanyuan.cloud/r/hiyouga/llamafactory) | 7.8 分（4.0 口径 8.5 分），1 个 | 无修复版本，只加载可信权重与检查点，限制出网 |
| [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc)（另有 `dockurr/samba`、`crazymax/samba`、`servercontainers/samba`、`elswork/samba`、`martianrock/docker-samba`） | 8.8 分，2 个 | 六个仓库都没有 4.23.15 / 4.24.11 / 4.25.4；先限 389 / 445 来源 |
| [`jupyter/scipy-notebook`](https://xuanyuan.cloud/r/jupyter/scipy-notebook)（另有 `jupyter/all-spark-notebook`、`jupyterhub/singleuser`、`jupyterhub/jupyterhub`） | 8.6 分（3.1 口径 8.1 分），11 个 | 镜像停在 2023 年 lab-4.0.7；需 JupyterLab 4.6.7 / Notebook 7.6.6，容器内升级后自建 |
| [`kamailio/kamailio-ci`](https://xuanyuan.cloud/r/kamailio/kamailio-ci) | 7.5 分（4.0 口径 8.7 分），1 个 | 仓库 2021 年归档；需 6.0.9 / 6.1.6，SIP 不暴露公网或改用官方发行包 |
| [`keycloak/keycloak`](https://xuanyuan.cloud/r/keycloak/keycloak)（另有 `dcm4che/keycloak`） | 9.6 分，8 个 | 升 26.8.3；`latest` 已是 26.8.3，`dcm4che/keycloak` 仍 26.8.2 |
| [`langflowai/langflow`](https://xuanyuan.cloud/r/langflowai/langflow) | 8.8 分，32 个 | 升 1.13.5 或 1.14.1；`latest` 已是 1.14.1，别停在 1.13.4 |
| [`library/haproxy`](https://xuanyuan.cloud/r/library/haproxy)（另有 `haproxytech/haproxy-debian`） | 7.5 分，2 个 | 升 3.2.29 / 3.3.20 / 3.4.10 / 3.5.1；四个修复标签 12-19 全部上齐，`latest` 已是 3.5.1 |
| [`library/mediawiki`](https://xuanyuan.cloud/r/library/mediawiki) | 9.3 分（仅 4.0 口径），10 个 | 升 1.47.1 / 1.46.5 / 1.45.9 / 1.43.14；装了扩展的同时升或停用扩展 |
| [`library/nextcloud`](https://xuanyuan.cloud/r/library/nextcloud) | 8.1 分（4.0 口径 8.6 分），1 个 | 升 35.0.4 / 34.0.7 / 33.0.12；`latest` 已是 35.0.4 |
| [`library/node`](https://xuanyuan.cloud/r/library/node) | 9.8 分，1 个 | 只影响 26.x，升 26.15.1；22 与 24 线不受影响 |
| [`library/php`](https://xuanyuan.cloud/r/library/php) | 9.3 分（仅 4.0 口径），8 个 | 升 8.6.1 / 8.5.14 / 8.4.29 / 8.3.38 / 8.2.37 |
| [`library/tomcat`](https://xuanyuan.cloud/r/library/tomcat)（另有 `openeuler/tomcat`、`bitnami/tomcat`） | 9.8 分，4 个 | 升 11.0.30 / 10.1.63 / 9.0.125；三个仓库都已跟上 |
| [`library/xwiki`](https://xuanyuan.cloud/r/library/xwiki) | 9.3 分（仅 4.0 口径），19 个 | 升 18.10.1 / 18.4.10 / 17.10.16 / 16.10.20；Pro Macros 升 1.31.3，File Manager 升 2.9.3 |
| [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg)（另有 `datarhei/ffmpeg`） | 7.8 分（4.0 口径 8.5 分），5 个 | 需 9.0.3，镜像 9.0.2，`9.0.3` 标签不存在；不对不可信上传做转码 |
| [`linuxserver/libreoffice`](https://xuanyuan.cloud/r/linuxserver/libreoffice)（另有 5 个仓库） | 7.3 分（仅 4.0 口径），1 个 | 需 26.8.3，六个仓库均无修复标签；禁用宏并取消受信签名豁免 |
| [`litellm/litellm`](https://xuanyuan.cloud/r/litellm/litellm)（另有 `serhiimandrykin/litellm`） | 8.8 分（4.0 口径 8.7 分），1 个 | 升 1.108.25 / 1.112.2 / 1.114.2；`latest` 已是 1.114.2 |
| [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey) | 7.4 分（仅 4.0 口径），2 个 | 7.15.1 尚未发布，`latest` 7.15.0 受影响；收紧调研创建权限 |
| [`mikefarah/yq`](https://xuanyuan.cloud/r/mikefarah/yq) | 7.8 分（4.0 口径 8.5 分），1 个 | 4.55.2 未发布，无修复版本；处理不可信输入避开 `-o=lua` |
| [`mxxm/llama-cpp-gfx906`](https://xuanyuan.cloud/r/mxxm/llama-cpp-gfx906) | 9.8 分（4.0 口径 9.3 分），1 个 | 修复 PR 未合并，无修复版本；停用或隔离 ggml-rpc-server |
| [`nocodb/nocodb`](https://xuanyuan.cloud/r/nocodb/nocodb) | 7.5 分（4.0 口径 8.7 分），1 个 | 升 2026.10.2；`latest` 2026.11.0 已修 |
| [`openeuler/traffic-server`](https://xuanyuan.cloud/r/openeuler/traffic-server) | 10.0 分，19 个 | 需 10.2.2 / 9.2.17，Hub 无修复标签；自建，关不用的插件 |
| [`pulp/pulp`](https://xuanyuan.cloud/r/pulp/pulp) | 7.7 分，2 个 | 无修复版本，红帽标 Fix deferred；收紧 `core.view_domain` 与组管理权限 |
| [`pytorch/torchserve`](https://xuanyuan.cloud/r/pytorch/torchserve) | 7.3 分（4.0 口径 5.5 分），1 个 | 上游 2025 年 8 月归档，无修复版本；停用并迁移，8080 / 8081 限内网 |
| [`rocketchat/rocket.chat`](https://xuanyuan.cloud/r/rocketchat/rocket.chat) | 7.1 分，1 个 | 升 9.0.1；`latest` 停在 12-03，早于修复版，必须显式写版本 |
| [`sanjayraja600/suitecrm-web`](https://xuanyuan.cloud/r/sanjayraja600/suitecrm-web) | 8.1 分，1 个 | 需 7.15.3 / 8.10.3，该仓只有 7.15.0，无修复标签；自建或换镜像 |
| [`snipe/snipe-it`](https://xuanyuan.cloud/r/snipe/snipe-it)（另有 `grokability/snipe-it`、`linuxserver/snipe-it`） | 9.8 分，12 个 | 升 v8.8.1 以上，`v8.8.6` 与 `latest` 已修；另两个仓库停更 |
| [`snowdreamtech/dropbear`](https://xuanyuan.cloud/r/snowdreamtech/dropbear) | 7.5 分，1 个 | 需 2026.95，Hub 最高只有 2026.91；SSH 收到堡垒机后，改用 Ed25519 主机密钥 |
| [`sonatype/nexus3`](https://xuanyuan.cloud/r/sonatype/nexus3) | 8.2 分（仅 4.0 口径），1 个 | 升 3.98.0；`latest` 3.99.2 已修 |
| [`tenable/nessus`](https://xuanyuan.cloud/r/tenable/nessus) | 9.1 分，4 个 | 升 10.12.5；`latest-ubuntu` 已是 10.12.7 |
| [`temporalio/auto-setup`](https://xuanyuan.cloud/r/temporalio/auto-setup) | 8.7 分（仅 4.0 口径），1 个 | 最高只到 1.29.7，需 1.31.7 / 1.32.4 / 1.33.0；内部 frontend 的 `rpc.httpPort` 置 0 |
| [`toniblyx/prowler`](https://xuanyuan.cloud/r/toniblyx/prowler) | 7.6 分，1 个 | 修复 PR 关闭未合并，无修复版本；不暴露多租户 API，限制 Lighthouse 端点 |
| [`valkey/valkey`](https://xuanyuan.cloud/r/valkey/valkey)（另有 `ubuntu/valkey`、`bitnami/valkey`） | 8.8 分，8 个 | 按分支升 7.2.17 / 8.0.14 / 8.1.13 / 9.0.9 / 9.1.5 / 9.2.2；`ubuntu/valkey` 停在 7.2.13 |
| [`vllm/vllm-openai`](https://xuanyuan.cloud/r/vllm/vllm-openai)（另有 `rocm/vllm`、`openeuler/vllm-ascend`、`dustynv/vllm`） | 7.5 分（4.0 口径 8.7 分），1 个 | 升 0.34.0；三个派生仓库停在 0.30–0.32，受影响 |
| [`yuzutech/kroki`](https://xuanyuan.cloud/r/yuzutech/kroki) | 7.3 分（4.0 口径 6.9 分），1 个 | 升 0.35.0；`latest` 0.38.0 已修，`0.34.0` 及更早必须升 |

容器运行时没有独立应用镜像，按发行包或引擎自带组件升级，明细在第二节末尾。

---
## 二、逐个镜像

### `alpine/openclaw`

CVE-2026-150227（8.8 分，CVSS 4.0 口径 8.7 分）。`loadWorkspaceDotEnvFile()` 加载工作区 `.env` 时没有过滤 Homebrew 相关的环境变量：`HOMEBREW_API_DOMAIN`、`HOMEBREW_ARTIFACT_DOMAIN`、`HOMEBREW_BOTTLE_DOMAIN`、`HOMEBREW_BREW_GIT_REMOTE`、`HOMEBREW_CORE_GIT_REMOTE`。后续安装技能依赖时拉起的 `brew` 子进程会继承它们，于是恶意仓库里的 `.env` 能把 Homebrew 的公式与二进制瓶指向攻击者控制的地址，执行任意 Ruby 公式代码。公告注明这是 CVE-2026-53819 的不完整修复。

2026.10.1 之前受影响，修 2026.10.1（2026 年 10 月 10 日发布，提交 `c5cb86044ab7`，PR #150912）。触发需要把不可信仓库作为工作区打开并触发依赖安装，属于需要用户操作的一类（UI:R），不是打开软件就中。NVD 状态 Received。

白名单里 14 个 openclaw 仓库差异很大。已修的四个：`1panel/openclaw`（`latest` 12 月 14 日重建，已推 2026.12.11）、`1186258278/openclaw-zh`（2026.12.7-zh.1）、`cnrock/openclaw`（2026.12.11-amd64）、`dr34m/openclaw`（2026.12.12）。仍受影响的十个：`alpine/openclaw` `latest`=2026.6.9、`heimdall777/openclaw`=2026.6.2、`dehim/openclaw`=2026.7.1-2、`dyrnq/openclaw`=2026.5.19-alpha.1、`justlikemaki/openclaw-docker-cn-im`=2026.4.9-f1、`gentkit/openclaw`=2026.5.7-alpine、`0penclaw/openclaw`=20260302、`openeuler/openclaw`=2026.3.2-oe2403sp3、`khal3d/openclaw`=2026.2.12、`petamage/openclaw` 只有 2026 年 2 月 23 日的构建。

处置：升到 2026.10.1 或更高。不要把外部仓库直接当工作区并开启依赖自动安装。

**依据**：[NVD CVE-2026-150227](https://nvd.nist.gov/vuln/detail/CVE-2026-150227) 、[修复提交](https://github.com/openclaw/openclaw/commit/c5cb86044ab73de9246845921670316764aae6bb) 、[镜像页](https://hub.docker.com/r/alpine/openclaw) ｜ 轩辕 [openclaw 镜像页](https://xuanyuan.cloud/r/alpine/openclaw)

### `alpine/sqlite`

CVE-2026-154739、CVE-2026-154740（均 7.8 分，CVSS 4.0 口径 8.5 分）。两个都出在 FTS5 全文搜索模块。`CVE-2026-154739` 在 `pgsz=65536` 的 FTS5 表上，`NEAR` 查询会越界读；`CVE-2026-154740` 是 `fts5MergePrefixLists()` 越界写。触发前提是能对数据库执行 SQL，或者先让目标加载恶意构造的数据库文件再执行 `MATCH` 查询。

官方公告写「through 3.55.0 受影响」，没有已发布的修复版本，修复只在主干提交 `2f98790` 与 `2e21a28` 里。镜像 `alpine/sqlite` 的 `latest` 与 `3.54.1`（12 月 12 日，摘要 `sha256:be206aadde42…`）都在区间内，Hub 上没有修复标签。

处置：等 3.55.x 之后含这些提交的发行版；不要接收或加载不可信的数据库文件；内部工具如会打开外部输入的 SQLite 文件，先把输入隔离到只读容器并限制数据库扩展加载。

**依据**：[修复提交 2f98790](https://github.com/sqlite/sqlite/commit/2f98790dd224128726c92a5771334d50fbab5f3a) 、[修复提交 2e21a28](https://github.com/sqlite/sqlite/commit/2e21a28) 、[镜像页](https://hub.docker.com/r/alpine/sqlite) ｜ 轩辕 [`alpine/sqlite`](https://xuanyuan.cloud/r/alpine/sqlite)

### `apache/airflow`

CVE-2026-101030（NVD 无 CVSS 分数，定级取记录里的文字严重性 important）。connections 接口按一份固定字段名单脱敏，漏掉了各 provider 声明为 secret 的字段，`kube_config`、`keytab`、`certificate`、`oauth` 等都在其中。有连接读权限的用户可以直接从接口明文取回这些凭据。

3.4.1 之前受影响，修 3.4.1。官方特别注明这是 CVE-2026-25219 与 CVE-2026-45192 的又一次不完整修复：之前为这两条升过级的部署，这次要再升一次。镜像 `apache/airflow` 的 `latest` 与 `3.4.1` 已于 12 月 11 日 16:16Z 推送，`3.4.0`（11 月 6 日）及更早受影响。

处置：升到 3.4.1。同时收紧连接的读权限，因为升级前能读连接的人已经能拿到明文凭据；怀疑泄露过的密钥要轮换。

**依据**：[NVD CVE-2026-101030](https://nvd.nist.gov/vuln/detail/CVE-2026-101030) 、[镜像页](https://hub.docker.com/r/apache/airflow) ｜ 轩辕 [`apache/airflow`](https://xuanyuan.cloud/r/apache/airflow)

### `b3log/siyuan`

六个，全部修在 v3.9.0，但分成两批。

**12 月 15 日一个：CVE-2026-151500（8.8 分，4.0 口径 8.7 分）。** 3.9.0 之前，点击导入文档里的恶意外部文件链接时，前端直接调用 `shell.openPath`，既不校验文件类型也不弹确认框，可运行文档附带的本地可执行文件。需要用户点击（UI:R）。修复提交 `0507647f3a1b`。

**12 月 19 日五个，全部是数据库与发布模式上的问题。** CVE-2026-156080（4.0 口径 9.3 分，3.1 口径 8.6 分）：数据库数字格式文本的存储型跨站脚本，桌面端由 Electron 执行；CVE-2026-156079（4.0 口径 8.7 分，3.1 口径 8.8 分）：数据库计算页脚的存储型跨站脚本；CVE-2026-156078（4.0 口径 8.4 分，3.1 口径 7.1 分）：数据库日期汇总的存储型跨站脚本；CVE-2026-156081（4.0 口径 7.1 分，3.1 口径 6.5 分）：发布模式下 `getFile` 把整个文件读入内存，Reader 并发下载可耗尽内存；CVE-2026-156064（4.0 口径 7.6 分，3.1 口径 6.8 分）：认证失败计数跨凭据域共享，攻击者可借另一个域成功登录把计数清零，继续爆破工作区访问码。

镜像 `b3log/siyuan` 的 `latest` 与 `v3.9.0`（12 月 10 日 03:30Z，摘要 `sha256:2fec11cb76d4…`）已经修掉这六个，`v3.8.12` 及更早受影响。`v3.9.1-beta.7`（12 月 20 日）是预发布，不能当修复依据；上期那条 8.8 分的 Anki 卡包漏洞 CVE-2026-151059 仍要等 3.9.1 正式版，和这六个不是同一批。`zsource/siyuan` 停在 `v2.6.3`（2023 年 1 月 13 日），受影响。

处置：用 `v3.9.0` 或 `latest`；`zsource/siyuan` 换 `b3log/siyuan:v3.9.0`。暂不能升的：不导入不可信的 `.sy` 笔记本，限制发布服务的 Reader 与来源，用强随机访问码。

**依据**：[GHSA-4q6r-c45x-2256](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-4q6r-c45x-2256) 、[GHSA-9h6r-ff98-36hr](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-9h6r-ff98-36hr) 、[GHSA-pc6v-2rm5-f5g5](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-pc6v-2rm5-f5g5) 、[GHSA-6494-xgcp-373j](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-6494-xgcp-373j) 、[GHSA-w2fh-g3gq-fvc7](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-w2fh-g3gq-fvc7) 、[GHSA-3576-85q7-6443](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-3576-85q7-6443) ｜ 轩辕 [`b3log/siyuan`](https://xuanyuan.cloud/r/b3log/siyuan)

### `dinkydocker/dinky-standalone-server`

CVE-2026-155963（CVSS 3.1 与 3.0 给 7.3 分，定为高危；4.0 给 6.9 分，定为中危，两套口径都标利用成熟度 `E:P`，分歧保留）。DataLinkDC Dinky 1.2.5 及以下，`SqlGateway.java` 的 `onOpen` 对 `initSql` 过滤不足，可导致代码注入，远程可利用，公开利用代码已出现（VulDB 12 月 20 日 00:15Z）。

补丁提交 `a5190cb0`（PR #4606，12 月 2 日合并），但没有官方修复版本：上游最新仍是 v1.2.5（2025 年 11 月 5 日）。镜像 `dinkydocker/dinky-standalone-server` 最新是 2025 年 11 月 5 日的 `1.2.5-flink1.14` 至 `1.2.5-flink1.20`（`1.2.5-flink1.20` 摘要 `sha256:41f2a0592d92…`），`1.2.6-flink1.20` 与 `latest` 都不存在。

处置：SqlGateway 的 WebSocket 端口不要暴露公网，限到可信网段；等 1.2.6，或从含 `a5190cb0` 的分支自建。

**依据**：[VulDB 461631](https://vuldb.com/vuln/461631) 、[PR #4606](https://github.com/DataLinkDC/dinky/pull/4606) 、[镜像页](https://hub.docker.com/r/dinkydocker/dinky-standalone-server) ｜ 轩辕 [`dinkydocker/dinky-standalone-server`](https://xuanyuan.cloud/r/dinkydocker/dinky-standalone-server)

### `dolibarr/dolibarr`

三个，只有第一个已经进了镜像。

CVE-2026-151770（8.8 分，4.0 口径 8.7 分）：网站模块 `htdocs/website/index.php` 的 `updatecss` 动作缺少 `writephp` 权限校验，只有网站写权限的用户可以改写 `.htaccess`，注入 `AddType` 与 `AddHandler` 后上传伪装成图标的 PHP 多态文件即可执行代码。24.0.3 之前受影响，修 24.0.3（提交 `7c8163e292eb`，11 月 21 日推送）。旧维护线 23.x 及更早没在公告点名的修复版本内，按记录仍受影响。

**12 月 19 日新增两个，官方还没有发修复版。** CVE-2026-156008（3.1 口径 8.8 分，4.0 口径 8.7 分）：网站页面 head-section 分割可拼出可执行的 PHP 标签，有网站写权限的用户启用自定义 PHP 后，以 Web 用户身份执行，PR #44580、提交 `aec83b2f`。CVE-2026-156009（3.1 口径 8.1 分，4.0 口径 8.6 分）：`htdocs/dav/fileserver.php` 缺 ECM 权限校验，普通登录用户经 WebDAV 可列出、读取、上传、覆盖、删除 ECM 目录下全部文档，PR #44581、提交 `5fc49da8`。两条影响到 24.0.4，两个提交都已并入 24.0 分支，但 GitHub 最新发行仍是 24.0.4，`24.0.5` 与 `25` 标签都不存在。

镜像 `dolibarr/dolibarr` 的 `latest`、`24`、`24.0.4`（12 月 19 日 03:17Z，`DOLI_VERSION=24.0.4`）只修掉了 151770，后两个仍中；`tuxgasy/dolibarr` 停在 `19.0.2`（2024 年 9 月），三个全中。

处置：先升 24.0.4 拿掉 151770，再等 24.0.5 或从含 `5fc49da8`、`aec83b2f` 的 24.0 分支自建。暂不能升的：关闭或限源 `/dav/`，关闭 Website 的自定义 PHP，收回网站写权限。

**依据**：[NVD CVE-2026-151770](https://nvd.nist.gov/vuln/detail/CVE-2026-151770) 、[PR #44581](https://github.com/Dolibarr/dolibarr/pull/44581) 、[PR #44580](https://github.com/Dolibarr/dolibarr/pull/44580) 、[镜像页](https://hub.docker.com/r/dolibarr/dolibarr) ｜ 轩辕 [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr)

### `donlelef/r-shiny-shinytest`

CVE-2026-123729（8.7 分，只有 CVSS 4.0 口径）。R Shiny 的 fileInput 对 `datapath` 不设目录边界，经 WebSocket 输入消息可以读取 R 进程有权限访问的任意文件，未认证且无需交互。0.1.5 起、1.16.0 之前受影响，修 1.16.0（CRAN 12 月 10 日）。

镜像 `donlelef/r-shiny-shinytest` 最后推送停在 2022 年 8 月 26 日，内置 shiny 必然早于 1.16.0，受影响。它是测试依赖基座，只有在其上跑起带文件输入的 Shiny 应用才构成暴露面；如果只是拿它做测试，不在这个镜像里对外提供应用，风险有限。

处置：需要跑对外 Shiny 应用就自建含 shiny 1.16.0 以上版本的镜像，或改用能锁版本的仓库。不要在 2022 年的旧基座上直接对外起服务。

**依据**：[NVD CVE-2026-123729](https://nvd.nist.gov/vuln/detail/CVE-2026-123729) 、[镜像页](https://hub.docker.com/r/donlelef/r-shiny-shinytest) ｜ 轩辕 [`donlelef/r-shiny-shinytest`](https://xuanyuan.cloud/r/donlelef/r-shiny-shinytest)

### `freeipa/freeipa-server`

两个，都在 `389-ds-base`，只影响 RHEL 10 线的 3.x 包。

CVE-2026-137554（9.8 分，红帽自评 Critical，NVD 状态 Awaiting Analysis，只有红帽的 CVSS 3.1 度量）：BSD 目录服务的 dynamic-certificate 后端对修改服务器 NSS 证书信任库的 LDAP 操作不做授权检查（CWE-862）。未认证的网络客户端可以插入不受信任的 CA、增删改既有信任条目、改写加密配置容器自身的访问控制指令；配置了证书到身份映射时，还能免凭据以既有身份认证。该后端自 3.2.0 引入，需要实例显式启用；常见 FreeIPA 部署以 userRoot 与 ipaca 为主。

CVE-2026-18663（7.5 分，红帽 Important，补录）：`get_ldapmessage_controls_ext()` 在拒绝关键 Session Tracking 控制的路径上释放了 controls 数组，却没清 `SLAPI_REQCONTROLS` 槽位，收尾时二次释放（CWE-415）。未认证远端发单个带该控制的 BIND 请求就能触发，导致堆破坏与拒绝服务。这条的公开时间是 2026 年 8 月 12 日，一直没进过清单，12 月 16 日首次挂上勘误 RHSA-2026:116551 与 116552，按「厂商发布新修复版本」补录。它依赖 Session Tracking 特性，RHEL 8、9 与 Directory Server 11 至 13 不受影响。

修复是 12 月 16 日的两个勘误：RHSA-2026:116552（RHEL 10.3）把 `389-ds-base` 升到 `3.3.0-7.el10_3`，RHSA-2026:116551（RHEL 10.2 EUS）升到 `3.2.0-15.el10_2`。上游仓库当时没有看到带这个编号的公开修复提交，也没有完整缓解措施；红帽只建议收缩 LDAP 与 StartTLS 的可达来源，且禁匿名绑定不足以关闭 137554。

镜像这块要看时间线。12 月 16 日时，`freeipa/freeipa-server` 的 `almalinux-10` 与 `almalinux-10-4.13.4` 摘要为 `sha256:7d0e5cb6a892…`，AlmaLinux 10 仓库里 `389-ds-base` 最高只到 `3.3.0-6.el10_3`，低于修复版，判定未修。**12 月 17 日 13:19 至 13:23Z，该仓库 14 个标签整批重建**，`almalinux-10` 与 `almalinux-10-4.13.4` 新摘要 `sha256:637b54c26d2b…`（amd64 `sha256:f592e7ba000a…`，构建时间 12 月 17 日 12:40:57Z）。AlmaLinux 10 AppStream 的仓库元数据在 12 月 17 日 10:00:57Z 已更新，提供 `389-ds-base 3.3.0-7.el10_3`；重建比仓库更新晚约两个半小时，Dockerfile 直接 `dnf install ipa-server`，因此判新镜像已含修复。

**这是构建时间与仓库包版本的推断，没在容器里实测。** 复核命令：`docker run --rm --entrypoint rpm freeipa/freeipa-server:almalinux-10 -q 389-ds-base`，应不低于 `3.3.0-7.el10_3`。确认前把 389 与 636 限到内网。另外 `fedora-44-4.13.7`、`fedora-45-4.13.7` 与 `fedora-rawhide-4.13.7` 不在红帽受影响表内，不能按标签下结论。

**依据**：[Red Hat CVE-2026-137554](https://access.redhat.com/security/cve/CVE-2026-137554) 、[Red Hat CVE-2026-18663](https://access.redhat.com/security/cve/CVE-2026-18663) 、[RHSA-2026:116552](https://access.redhat.com/errata/RHSA-2026:116552) 、[RHSA-2026:116551](https://access.redhat.com/errata/RHSA-2026:116551) 、[镜像页](https://hub.docker.com/r/freeipa/freeipa-server) ｜ 轩辕 [`freeipa/freeipa-server`](https://xuanyuan.cloud/r/freeipa/freeipa-server)

### `gists/lighttpd`

CVE-2026-152877（7.5 分，4.0 口径 8.7 分）。`mod_webdav_lock()` 存在无限循环：未认证攻击者发送 LOCK 请求，`Timeout` 头用逗号分隔且值不是 `Second-N` 形式，就能卡死单事件循环，所有请求停止处理直到重启。这是拒绝服务，不涉及数据读写。

影响到 1.4.85（含）。公告没有给修复版本，上游最新仍是 1.4.85，目前无版可升。没有加载 `mod_webdav` 的部署不涉及。

镜像 `gists/lighttpd` 的 `latest` 与 `1.4.76` 同为 2024 年 12 月 6 日的构建（摘要 `sha256:d3f79109d84e…`），`1.4.73`、`1.4.64` 等更早标签也在，全部受影响，仓库两年未更新。

处置：等 1.4.85 之后的修复版；临时停用 `mod_webdav`，或在前置代理限制 LOCK 请求并过滤畸形的 `Timeout` 头。

**依据**：[VulnCheck 公告](https://www.vulncheck.com/advisories/lighttpd-through-1.4.85-denial-of-service-via-mod-webdav-lock-timeout-header) 、[镜像页](https://hub.docker.com/r/gists/lighttpd) ｜ 轩辕 [`gists/lighttpd`](https://xuanyuan.cloud/r/gists/lighttpd)

### `glpi/glpi`

CVE-2026-133468（9.2 分，只有 CVSS 4.0 口径，NVD 状态 Deferred）。当 GLPI 配置为用 Web 服务器传入的变量直接认证用户时，它依赖了不安全的服务器变量。未认证攻击者构造请求就能绕过认证（CWE-290 与 CWE-807）。后果取决于经过服务器变量认证的账号权限，默认配置下不一定是管理员，但只要有上号成功的入口就足够危险。

0.71 起至 11.0.12 之前、12.0.1 之前受影响，修 11.0.12 与 12.0.1。镜像 `glpi/glpi` 的 `latest`=`12.0.3`（12 月 13 日，摘要 `sha256:a0aae20a6532…`）已修，`11.0.14`、`12.0.2`、`11.0.13`、`12.0.1`、`11.0.12` 都在修复线或其后；旧标签 `12.0.0` 与 `11.0.11`（10 月 25 日）及更早受影响。`diouxx/glpi`（2024 年 12 月）与 `fametec/glpi`（2022 年 4 月，9.5.6）长期停更，受影响；`nofusscomputing/docker-glpi` 的标签是封装项目版本 0.7.0（2024 年 8 月），无法确认内置 GLPI 版本，建议改用官方镜像。

处置：升 11.0.12 或 12.0.1 以上。如果确实启用了服务器变量认证，按公告把「Field storage of the login in the HTTP request」改为既不是 `PHP_AUTH_USER` 也不是 `HTTP_` 前缀的值；平时没启用这条认证路径的，升级后顺手确认配置里没打开。

**依据**：[GHSA-x3fr-83qm-c3w5](https://github.com/glpi-project/glpi/security/advisories/GHSA-x3fr-83qm-c3w5) 、[镜像页](https://hub.docker.com/r/glpi/glpi) ｜ 轩辕 [`glpi/glpi`](https://xuanyuan.cloud/r/glpi/glpi)

### `gplane/pnpm`

CVE-2026-151531（7.5 分，4.0 口径 7.7 分）。11.5.3 起至 11.28.5 之前，lockfile 的校验可以被 `pnpm-lock.yaml` 里的 `variations` 解析绕过。攻击者构造锁文件，就能冒充 `allowBuilds` 已批准的包（例如 esbuild），让 CI 执行 `pnpm install` 时运行恶意生命周期脚本。NVD 状态 Received。

上游 11.29.1 于 12 月 10 日发布，修复版本是 11.28.5。镜像 `gplane/pnpm` 最新标签是 `11.26.0-node25` 与 `11.26.0-node22`（9 月 13 日），`latest` 构建于 9 月 7 日，Hub 上没有 `11.28.5` 标签（404），受影响；`guergeiro/pnpm` 走 pnpm 10 线（例如 `26-10-alpine`），不在区间内，不适用。

处置：等 `gplane/pnpm` 推 11.28.5 以上或自建；CI 上避免对不可信 PR 自动执行安装脚本，`allowBuilds` 白名单不要依赖锁文件自证。

**依据**：[GHSA-vhr2-359g-qgjm](https://github.com/advisories/GHSA-vhr2-359g-qgjm) 、[镜像页](https://hub.docker.com/r/gplane/pnpm) ｜ 轩辕 [`gplane/pnpm`](https://xuanyuan.cloud/r/gplane/pnpm)

### `halohub/halo`

CVE-2026-154641（7.3 分，4.0 口径 6.9 分）。主题预览的 `preview-theme` 参数存在路径穿越（CWE-22）。2.27.1 及以下受影响，修 2.27.2。

镜像 `halohub/halo` 已有修复标签 `2.27.2`（11 月 2 日，摘要 `sha256:a804c41779c9…`），`2.27.1`（10 月 23 日）受影响。**`latest` 停在 2022 年 11 月**，不能因为 compose 里写的是 `latest` 就以为已修，必须显式写 `2.27.2`。

处置：用 `2.27.2`。主题预览若能关就先关，或限制后台入口来源。

**依据**：[GHSA-77mw-wphr-8cwg](https://github.com/halo-dev/halo/security/advisories/GHSA-77mw-wphr-8cwg) 、[镜像页](https://hub.docker.com/r/halohub/halo) ｜ 轩辕 [`halohub/halo`](https://xuanyuan.cloud/r/halohub/halo)

### `hiyouga/llamafactory`

CVE-2026-155266（7.8 分，4.0 口径 8.5 分，次级度量由美国网络安全和基础设施安全局补充数据提供）。v1 FSDP2 检查点的加载路径对 pickle 反序列化不设限制（CWE-502），加载恶意检查点就能执行任意 Python 代码，CISA 的漏洞编号是 VU#758452。前提是加载不可信的权重或检查点。

编号授权机构把全部版本标为受影响；美国网络安全和基础设施安全局补充数据里的裁定是「没有可用修复」。上游最新正式版是 v0.9.5（2026 年 5 月 30 日），此后没有新发行，也没有修复版本。镜像 `hiyouga/llamafactory` 的 `latest`（12 月 11 日 10:36Z，摘要 `sha256:c443f7265252…`）与六个 `latest-*` 变体（12 月 18 日重建）都受影响，没有已修标签。

处置：只加载可信来源的权重与检查点；容器内不挂管理凭据，限制出网；暂时没有版本可升。这类训练框架不要直接暴露给不特定用户提交检查点。

**依据**：[GHSA-2598-xp5r-f3hh](https://github.com/advisories/GHSA-2598-xp5r-f3hh) 、[CISA CSAF](https://raw.githubusercontent.com/cisagov/CSAF/develop/csaf_files/IT/white/2026/va-26-352-01.json) 、[镜像页](https://hub.docker.com/r/hiyouga/llamafactory) ｜ 轩辕 [`hiyouga/llamafactory`](https://xuanyuan.cloud/r/hiyouga/llamafactory)

### `instantlinux/samba-dc`

两个，都修向 12 月 16 日之后的 Samba 版本，六个白名单仓库都没有跟上。

CVE-2026-58221（8.8 分，CVSS 3.1，红帽度量；NVD 状态 Awaiting Analysis）：DSDB 模块里的 `@MODULES`、`@PARTITION` 等 LDB 特殊记录只应允许可信内部调用写入，但 LDAP 请求没有被 `rootdse_filter_operations()` 拒绝，ACL 模块又因特殊 DN 跳过处理。低权限域用户可经 LDAP 改写 `@MODULES/@LIST`，替换新连接加载的模块链、去掉 `acl` 与 `aclread`，绕过目录 ACL 加入受保护管理组并接管域。**4.0.0 及之后的全部 AD DC 版本受影响**，纯文件服务器不受这条影响；修 4.23.14 / 4.24.10 / 4.25.3（下载目录时间戳 12 月 10 日）。公告称 4.22.x 也发了安全版，但下载目录 4.22 线最新仍是 2026 年 7 月 22 日的 4.22.11，不能当作已修。公告明确没有已知缓解措施。

CVE-2026-151236（8.1 分，CVSS 3.1；NVD Awaiting Analysis）：`talloc_array`、`talloc_zero_array`、`talloc_array_size`、`talloc_realloc`、`talloc_realloc_zero` 的元素计数是 32 位无符号数。64 位调用方传入超过 4G 的 `size_t` 时计数被截断，实际分配远小于请求的缓冲，调用方按原计数写入即堆溢出。talloc 2.6.0 才增加 `size_t` 版本的接口，旧二进制要用新头文件重新编译才受保护，没有变通办法。talloc 2.6.0 之前（所有版本的 Samba 都在用）受影响；Samba 的安全版本是 4.23.15 / 4.24.11 / 4.25.4（12 月 16 日发布，内置 talloc 2.6.0）。Samba 已知被利用的路径是已单独修复的 CVE-2026-135113。

镜像侧，六个白名单仓库都早于 12 月 16 日的发版，没有修复标签：`instantlinux/samba-dc` 最新 `4.23.10-r0`（12 月 7 日，摘要 `sha256:178eb4add5e7…`，唯一 AD DC 形态）；`dockurr/samba` 是 4.23.10（10 月 14 日）；`crazymax/samba` 的 `latest` 是 4.23.8（7 月 17 日），`edge` 构建于 12 月 12 日也早于发版；`servercontainers/samba` 为 7 月 15 日的 `s4.23.8-r0`；`elswork/samba` 4.21.4（2025 年 10 月 24 日）；`martianrock/docker-samba` 停在 2019 年。只有 `instantlinux/samba-dc` 是 AD DC 形态，CVE-2026-58221 对它直接成立；其余是 smbd 文件服务镜像，但同批发版也修了文件服务侧的问题，建议同步升级。`freeipa/freeipa-server` 同样依赖 talloc，影响未核实。

处置：等镜像升到 Samba 4.23.15 / 4.24.11 / 4.25.4 或自建；进容器核对 `smbd -V` 与 talloc 版本（不低于 2.6.0 且 Samba 用它重编）；AD DC 优先，暂不能升的限 389 与 445 来源。怀疑已被利用时检查 `sam.ldb` 修改时间、`@MODULES/@LIST` 是否仍为 `samba_dsdb`、域管组成员，必要时轮换 krbtgt。

**依据**：[Samba CVE-2026-58221](https://www.samba.org/samba/security/CVE-2026-58221.html) 、[Samba CVE-2026-151236](https://www.samba.org/samba/security/CVE-2026-151236.html) 、[镜像页](https://hub.docker.com/r/instantlinux/samba-dc) ｜ 轩辕 [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc)

### `jupyter/scipy-notebook`

11 个，全部修在 JupyterLab 4.6.7 与 Notebook 7.6.6，由 VulnCheck 在 12 月 19 日 15:21Z 一批公开。

信任边界类六条（CVSS 4.0 与 3.1 并列）：CVE-2026-156103（8.6 分，3.1 口径 8.1 分）：保存后的 `update_display_data` 输出被当作可信渲染；CVE-2026-156102（8.6 分，3.1 口径 8.1 分）：Vega 渲染器的信任校验缺失；CVE-2026-156098（8.6 分，3.1 口径 8.1 分）：目录 `base_numbering` 元数据注入 HTML；CVE-2026-156094（8.5 分，3.1 口径 8.1 分）：帮助面板与 JSON 设置编辑器的占位文本由翻译串拼成 HTML；CVE-2026-156101（8.5 分，3.1 口径 8.1 分）：所有单元被标为可信后跳过命令链接确认；CVE-2026-156100（8.5 分，3.1 口径 8.1 分）：设置导入隐藏按键绑定、无视取消勾选。

路径与依赖类五条：CVE-2026-156104（7.4 分，3.1 口径 6.8 分）：contents 请求路径穿越到原始文件处理器；CVE-2026-156099（7.4 分，3.1 口径 6.8 分）：扩展管理器 PyPI 依赖混淆；CVE-2026-156093（7.4 分，3.1 口径 6.8 分）：HTML 查看器 base URL 路径穿越；CVE-2026-156107（7.2 分，3.1 口径 6.4 分）：HTML 查看器把信任绑到标签页而不是内容；CVE-2026-156105（7.2 分，3.1 口径 6.4 分）：Markdown 预览信任不随内容撤销。另有四个中危（CVE-2026-156095、CVE-2026-156096、CVE-2026-156097、CVE-2026-156106）未达收录线，不入正文。JupyterLab v4.6.7 于 12 月 3 日发布，v4.7.0 于 12 月 14 日发布。

镜像 `jupyter/scipy-notebook` 的 `latest` 与 `lab-4.0.7`（2023 年 10 月 20 日，摘要 `sha256:fca4bcc9cbd4…`，含 `notebook-7.0.6`）以及 `jupyter/all-spark-notebook` 的 `latest` 与 `lab-4.0.7`（同日，摘要 `sha256:b63bae2d9d34…`）仍是 JupyterLab 4.0.7，仓库三年未更新，受影响且没有修复标签。`jupyterhub/singleuser` 6.3.0（12 月 15 日）与 5.6.0（12 月 18 日）、`jupyterhub/jupyterhub` 6.3.0（12 月 15 日）在构建层用未锁定的版本安装 jupyterlab，镜像标签与配置里都没有标注版本，**本档未核实**，需要在容器内跑 `jupyter lab --version`（应不低于 4.6.7）与 `notebook.__version__`（应不低于 7.6.6）；白名单里其他 Jupyter 系镜像这一周没有逐一取版本。

处置：不要把 2023 年的旧栈暴露给不可信用户。受影响的镜像在容器内升级 `jupyterlab>=4.6.7`（建议 4.7.0）与 `notebook>=7.6.6` 后重新打标签；暂不能升的只允许可信用户使用，禁用 HTML 查看器与扩展管理器，不打开不可信的 notebook、HTML、Vega 文件与设置文件，不给普通用户导入设置或安装扩展的权限。

**依据**：[GHSA-2v7v-5fcf-3c6m](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-2v7v-5fcf-3c6m) 、[GHSA-x6gv-jwhv-j8w6](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-x6gv-jwhv-j8w6) 、[GHSA-54j3-mrh5-8564](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-54j3-mrh5-8564) 、[GHSA-w3jj-j4c7-fxhj](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-w3jj-j4c7-fxhj) 、[GHSA-5ww6-jv8j-qg83](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-5ww6-jv8j-qg83) 、[GHSA-7f3q-4xm7-hwc8](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-7f3q-4xm7-hwc8) 、[GHSA-qm7h-2957-7cc3](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-qm7h-2957-7cc3) 、[GHSA-7mxp-rxgc-hxp8](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-7mxp-rxgc-hxp8) 、[GHSA-f74x-hgwm-2849](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-f74x-hgwm-2849) 、[GHSA-mrp8-89fh-4g5j](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-mrp8-89fh-4g5j) 、[GHSA-3hvx-gjq6-v8qw](https://github.com/jupyterlab/jupyterlab/security/advisories/GHSA-3hvx-gjq6-v8qw) ｜ 轩辕 [`jupyter/scipy-notebook`](https://xuanyuan.cloud/r/jupyter/scipy-notebook)

### `kamailio/kamailio-ci`

CVE-2026-155679（7.5 分，CVSS 4.0 口径 8.7 分）。SIP 服务器 `lcr` 模块的 `matched_gws` 栈溢出：SIP Request-URI 的 user 部分命中规则且产生超过 129 个网关目标时，未认证请求即可打崩 worker。修 6.0.9 与 6.1.6（上游分别于 11 月 30 日与 11 月 25 日发布）。

白名单里唯一命中的是 `kamailio/kamailio-ci`：Docker Hub 上该仓库已归档，最新标签是 5.4.7 与 5.5.2（2021 年 9 月），全部受影响且无修复标签。它是 CI 镜像，ghcr 上同名包有 5.4、5.5 与 `latest`、`master` 等标签，本档未核实。生产环境直接用官方发行包或自建 6.0.9 / 6.1.6。

处置：升 6.0.9 或 6.1.6；暂不能升的不要把 SIP 端口对公网开放，或只允许可信对端。

**依据**：[6.0.9 发行版](https://github.com/kamailio/kamailio/releases/tag/6.0.9) 、[镜像页](https://hub.docker.com/r/kamailio/kamailio-ci) ｜ 轩辕 [`kamailio/kamailio-ci`](https://xuanyuan.cloud/r/kamailio/kamailio-ci)

### `keycloak/keycloak`

八个，全部修在 26.8.3（12 月 15 日发行说明的 Security fixes 列出全部），红帽下游对应 RHSA-2026:115616、115617 等，Red Hat build of Keycloak 升到 26.4.19。NVD 状态均为 Awaiting Analysis，只有红帽 `secalert@redhat.com` 的 CVSS 3.1 度量，没有 4.0 分数。

最高的是 **CVE-2026-127227（9.6 分，严重）**：外部身份提供方（IdP）代理登录完成后，系统只记录了登录流程结束，没有记录完成的用户是谁。持有合法代理账号的攻击者可以切换会话当前用户，以任意本地用户（包括 realm 管理员）身份登录，不需要密码，也不经过多因素认证。这是本周身份类里最直接的一条，多租户或开放自助注册的 realm 要优先处理。

其余七个：CVE-2026-133434（8.1 分）：客户端注册端点不检查令牌是否已撤销、账号与客户端是否被禁用，失效的 bearer 令牌仍能读机密客户端的密钥、管理客户端配置。CVE-2026-114461（8.1 分）：WebAuthn 无密码登录组件未校验已绑定身份，可静默切换成受害者身份接管账号。CVE-2026-112206（7.5 分）：PAR 端点把原始请求体缓存 31 分钟，未认证的大请求可耗尽内存导致服务下线。CVE-2026-133222（7.4 分）：只做链接的外部 IdP 在令牌交换与授权请求阶段未执行限制，可绕过多因素认证换取已链接账号的令牌。CVE-2026-133227（7.4 分）：默认邮件配置把含国际字符的收件域名转换成另一个 ASCII 域名，攻击者可触发密码重置并截获邮件接管账号。CVE-2026-135100（7.2 分）：客户端注册端点可修改内部的 `admin-permissions` 客户端，关闭整个 realm 的安全约束来提权。CVE-2026-133431（7.2 分）：在 master realm 有模拟权限的人可以越权模拟次级 realm 的委派管理员。

镜像 `keycloak/keycloak` 的 `latest`、`26.8`、`26.8.3`、`26.8.3-0` 于 12 月 15 日 15:56Z 推送（`26.8.3` amd64 摘要 `sha256:95de2c5998d1…`），已修；旧标签 `26.8.2`（12 月 14 日，摘要 `sha256:0b4b4b816b16…`）、`26.8.2-5` 至 `26.8.2-0`、`26.8.1`、`26.8.0` 仍可拉、受影响。`dcm4che/keycloak` 最新 26.8.2（11 月 20 日）受影响；`bitnami/keycloak` 的免费标签在 2025 年 9 月清零；`adorsys/keycloak`（2021 年）、`i6ecloud/keycloak4cf-debug`（2019 年）、`adelantos/…`（2020 年）长期停更，也受影响。

处置：升 26.8.3 或更高，对外登录与接了外部身份源的实例排最前。暂不能升的收紧外部身份源、限制 `admin-permissions` 与客户端注册，网关对 PAR 端点做限流；127227 的临时缓解只能是不让不可信用户拿代理账号。

**依据**：[Keycloak 26.8.3 发行说明](https://github.com/keycloak/keycloak/releases/tag/26.8.3) 、[镜像页](https://hub.docker.com/r/keycloak/keycloak) ｜ 轩辕 [`keycloak/keycloak`](https://xuanyuan.cloud/r/keycloak/keycloak)

### `langflowai/langflow`

32 个，是本周数量最多的单个产品。IBM 的 PSIRT 在 12 月 17 日 18:18Z 批量公开 43 个编号（CVSS 3.1 次级度量），32 个达到 7.0 分。8.8 分的有 14 个：CVE-2026-137608、CVE-2026-136664、CVE-2026-136662、CVE-2026-136636、CVE-2026-136634、CVE-2026-136205（范围 1.0.0 至 1.13.3）、CVE-2026-134532（至 1.13.2）、CVE-2026-132171、CVE-2026-132168、CVE-2026-132167、CVE-2026-132162、CVE-2026-132160、CVE-2026-132158、CVE-2026-128863（至 1.13.1）。

8.1 分里有两个入口最值得单说：CVE-2026-132193 是 webhook 端点缺认证，**未认证**就能触发执行工作流；CVE-2026-129791 是信任的身份令牌校验不当。其余：8.6 分的 CVE-2026-132164（服务端请求伪造）、8.5 分的 CVE-2026-132163、8.3 分的 CVE-2026-136239 与 CVE-2026-128873、8.2 分的 CVE-2026-140345；7.7 分的 CVE-2026-136661；7.5 分的 CVE-2026-141292、CVE-2026-136646、CVE-2026-132178、CVE-2026-127059；7.4 分的 CVE-2026-135900；7.1 分的 CVE-2026-132174、CVE-2026-141278、CVE-2026-141284、CVE-2026-136176。其中 CVE-2026-132174 值得留意：1.0.0 至 1.13.1 在自定义 base URL 且未填个人 API key 时，会泄露服务器的环境 API key（公告 node/7299648）。

IBM 7300040 针对 1.0.0 至 1.13.3，建议升 1.13.4；7300041 针对 1.0.0 至 1.13.4，涉及的 CVE-2026-141292、CVE-2026-141278、CVE-2026-141284 要 1.13.5。**合并建议升 1.13.5 或更高，不要把 1.13.4 当成全部修完。**

镜像 `langflowai/langflow` 的 1.13.4（11 月 24 日）、1.13.5（12 月 1 日）、1.14.0（12 月 9 日）、1.14.1（12 月 15 日 23:19Z）、`latest`（同日，即 1.14.1）都在 Hub 上，1.13.3 及更低仍可拉。处置：用 1.13.5、1.14.0 或 1.14.1；旧标签一律换掉。

**依据**：[IBM 7300040](https://www.ibm.com/support/pages/node/7300040) 、[IBM 7300041](https://www.ibm.com/support/pages/node/7300041) 、[镜像页](https://hub.docker.com/r/langflowai/langflow) ｜ 轩辕 [`langflowai/langflow`](https://xuanyuan.cloud/r/langflowai/langflow)

### `library/haproxy`

两个，都 7.5 分（CVSS 3.1 次级度量），都是未认证可触发的拒绝服务。

CVE-2026-155439：QUIC 的 `mux-quic` 把只发过 STOP_SENDING 的流留在发送队列里，后续流会触发 `BUG_ON()` 崩溃。影响 3.2 线 3.2.29 之前、3.3 线 3.3.20 之前、3.4 线 3.4.10 之前、3.5 线 3.5.1 之前。CVE-2026-155440：HTTP/2 的 `mux-h2` 没有拒绝错误流上的 HEADERS 帧，导致拒绝服务。影响 3.4 线 3.4.10 之前、3.5 线 3.5.1 之前。上游 12 月 17 日发布修复版。

镜像侧的过程有点曲折，正好说明标签列表要隔天复查。12 月 18 日晚间看时，`library/haproxy` 只有 `3.2.29` 与 `3.2` 在 12 月 17 日 23:55Z 推了上去（摘要 `sha256:64361e5b22f7…`）；`3.3.20`、`3.4.10`、`3.5.1` 标签都是 404，`3.3` 还是 3.3.19、`3.4` 还是 3.4.9、`3.5` 与 `latest` 还是 3.5.0，受影响。**12 月 19 日 08:57 至 08:59Z，官方仓库补齐了 `3.3.20`、`3.4.10`、`3.5.1`，`3.3`、`3.4`、`3.5`、`latest` 同步指向修复版**，`latest` 为 3.5.1。`haproxytech/haproxy-debian` 也跟上了：3.5.1（12 月 17 日 18:21Z）、3.4.10（12 月 18 日 08:34Z）、3.3.20 与 3.2.29（12 月 18 日上午）。同日另推的 `3.6-dev1` 是开发线，不计。

处置：现在拉 `latest` 或 `3.5.1` 即可；需要锁线就用 3.2.29、3.3.20、3.4.10。关掉 QUIC 只能避开 155439，155440 是 HTTP/2 的，仍要升。

**依据**：[HAProxy 官网](https://www.haproxy.org/) 、[镜像页](https://hub.docker.com/_/haproxy) ｜ 轩辕 [`library/haproxy`](https://xuanyuan.cloud/r/library/haproxy)

### `library/mediawiki`

十个。Wikimedia 在 12 月 16 日发布安全与维护版本 1.43.14、1.45.9、1.46.5、1.47.1，核心两条加扩展八条在 NVD 都只有 Wikimedia 作为编号机构给出的 CVSS 4.0 次级度量，没有 CVSS 3.1 分数。

**核心 CVE-2026-151292（8.7 分）**：API 的 pretty-print 链接由请求 URL 构造（`ApiFormatBase.php`），私密维基的页面内容可能被当作 wikitext 解析而泄露（CWE-74 与 CWE-200），不需要认证。影响 1.43.0 至 1.43.14 之前、1.45.0 至 1.45.9 之前、1.46.0 至 1.46.5 之前、1.47.0 至 1.47.1 之前。

**核心 CVE-2026-151291（8.5 分）**：`$wgConf` 的站点 ID 没有限制为 ASCII 字母数字加下划线（`SiteConfiguration.php`），可构成开放重定向，在开启 CentralAuth 中央自动登录的站点上可接管账号（CWE-287 与 CWE-601）。影响 1.43、1.45、1.46、1.47 四个分支的核心，以及 CampaignEvents、CentralAuth、CheckUser、EventBus、GlobalUserPage、OAuth、ReadingLists、SiteMatrix 八个扩展（T445510）。

**扩展八个**：ExternalData 的 CVE-2026-151314（9.3 分，访问控制）、CVE-2026-153354（9.3 分，代码注入）、CVE-2026-151298（8.7 分，缺授权）；ContentTranslation 的 CVE-2026-151340（8.8 分，存储型跨站脚本）；OAuth 的 CVE-2026-151293（8.7 分，信息泄露）；Translate 的 CVE-2026-151295（8.7 分，代码注入）；Cargo 的 CVE-2026-151297（7.1 分，注入）；PageForms 的 CVE-2026-151330（7.1 分，访问控制）。这些是官方口径的非捆绑扩展，另发 Extensions Security Release Supplement，站点没加载对应扩展就不受影响。

影响与修复：核心修 1.43.14 / 1.45.9 / 1.46.5 / 1.47.1；1.39 与 1.44 已停止支持，1.45 在 2026 年 12 月底停止支持，1.47 是长期支持版。扩展要升到含对应修复提交的版本（ExternalData 含 `f3cd4d513d0f`、`85bb4a561936`、`c2df1cec7b2f`；Cargo 含 `2b13fca1c40b`；OAuth、Translate、ContentTranslation 随分支修复提交；PageForms 待扩展补充公告），或停用。

镜像 `library/mediawiki` 的 `1.47.1`、`latest`、`stable`、`lts` 于 12 月 16 日 20:17 至 20:21Z 推送（`1.47.1` amd64 摘要 `sha256:67cb70d64dbad2850…`，配置 `MEDIAWIKI_VERSION=1.47.1`、PHP 8.3.37）；`1.46.5`、`1.45.9`、`1.43.14` 也都有，各带 fpm 变体；仍可拉的受影响旧标签包括 `1.47.0`、`1.46.4`、`1.45.8`、`1.43.13`（均为 12 月 3 日）。`amd64/mediawiki` 于 12 月 16 日 18:57Z 同步；`ubcctlt/mediawiki` 的 `latest`、`REL1_43_B21`、`REL1_43` 在 12 月 16 日 19:20 至 19:21Z 重建但标签不带版本号；`librespace/mediawiki` 1.35.0（2024 年 4 月）、`kristophjunge/mediawiki` 1.30（2018 年）、`synctree/mediawiki` 1.24（2018 年）已停止支持。

处置：升 1.47.1（长期支持）或 1.46.5 / 1.45.9 / 1.43.14；装了 ExternalData、Cargo、PageForms、OAuth、Translate、ContentTranslation 的站点同时升级或停用对应扩展；用第三方镜像的进容器核对版本号，别只看标签。

**依据**：[Wikimedia 公告](https://lists.wikimedia.org/hyperkitty/list/mediawiki-announce@lists.wikimedia.org/thread/A652ML3CXZPCBHG4WWUS5R3OXLAXK4V2/) 、[镜像页](https://hub.docker.com/_/mediawiki) ｜ 轩辕 [`library/mediawiki`](https://xuanyuan.cloud/r/library/mediawiki)

### `library/nextcloud`

CVE-2026-155682（8.1 分，CVSS 3.1 主度量；4.0 次级度量 8.6 分）。登录名的尾部 NUL 字节被带进了数据库比较。对按字面比较 NUL 的数据库（例如 SQLite），已知密码的人可以构造带 NUL 的登录名绕过两步验证：向 WebDAV 或 OCS 发 Basic 凭据即可跳过第二因子、读取文件并签发永久应用密码。修复提交 `f3ce9642`。

33.0.11、34.0.6、35.0.3 之前受影响，修 33.0.11 / 34.0.6 / 35.0.3（11 月 30 日发布）。NVD 状态 Received。

镜像 `library/nextcloud` 的浮动标签当前值（实测配置 `NEXTCLOUD_VERSION`）：`latest`、`stable`、`35`、`35.0.4` 都是 35.0.4（manifest `sha256:96cdc543cdb9…`），`34` 是 34.0.7，`33` 是 33.0.12，均已修；`32` 是 32.0.15（公告未列，未核实），`31` 停在 2026 年 3 月。旧标签 35.0.2、34.0.5、33.0.10 及更早仍可拉、受影响。白名单里另外七个 Nextcloud 仓库（all-in-one、linuxserver、aio-*、elestio、mips64le 等）这一周未逐一核对。

处置：升 35.0.4 / 34.0.7 / 33.0.12；用 SQLite 的部署优先；暂不能升的评估切到 MySQL 或 PostgreSQL，或限制 WebDAV 与 OCS 来源。

**依据**：[Nextcloud v35.0.3 发行](https://github.com/nextcloud/server/releases/tag/v35.0.3) 、[修复提交 f3ce9642](https://github.com/nextcloud/server/commit/f3ce964228e31e54b402d2da3ec2eb61bcc19e63) 、[镜像页](https://hub.docker.com/_/nextcloud) ｜ 轩辕 [`library/nextcloud`](https://xuanyuan.cloud/r/library/nextcloud)

### `library/node`

CVE-2026-143945（9.8 分，CVSS 3.0 次级度量，NVD 状态 Received，12 月 17 日 19:18Z 公开）。V8 的 JSON 解析器在 `JSON.parse()` 拒绝深层嵌套的畸形文档时提前返回，句柄块被释放后又被重用（CWE-416）。调用仍然抛出 SyntaxError，但进程内存已经损坏；只要应用把请求体交给 JSON 解析，就可被远程触发。官方给出复现远程执行代码的三个条件：端点会回显解析结果、精确匹配官方二进制、前面没有反向代理（挂 nginx 时该利用不成立，但崩溃仍可能发生）。

官方公告写明**只有 Node.js 26（含 26.15.0）与 27 的 alpha（含 27.0.0-alpha.0.3.0）受影响，24 与 22 不受影响**。修 26.15.1（27 线为 27.0.0-alpha.0.4.0）；公告说 26.15.1 本是 12 月 12 日的常规发行，安全影响在发行后才确认。

镜像 `library/node` 的 `26.15.1`、`26`、`latest`、`lts` 都已在 12 月 17 日 23:38 至 23:41Z 推送（摘要 `sha256:f7efbd697621…`，amd64 `sha256:56a70499634e…`），`26.15.0`（12 月 9 日）受影响，`24` 与 `22`（12 月 9 日）不受影响。

处置：26.x 升 26.15.1；24 与 22 不用因这一条升级，上期提过的 22.24.0 / 24.24.0 等是另一批漏洞的事。

**依据**：[Node.js 12 月公告](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) 、[镜像页](https://hub.docker.com/_/node) ｜ 轩辕 [`library/node`](https://xuanyuan.cloud/r/library/node)

### `library/php`

八个，来自同一批 15 个编号（security@php.net，12 月 17 日 15:21 至 15:24Z，**只有 CVSS 4.0 次级度量**），八个评到 8.0 分以上。一起发，但修复版本按分支不同。

CVE-2026-151070（9.3 分）：mysqlnd 在 gb18030 下没有对不完整的前导字节做转义，导致 SQL 注入。CVE-2026-128988（9.2 分）：GBK、GB18030、Big5、Shift_JIS 下 shell 转义被绕过，导致命令注入。CVE-2026-150630（9.2 分）：apache2handler 里被 include 的脚本中止后外层继续执行，内存被破坏；**FPM 与 CGI 不受这条影响**。CVE-2026-150691（9.2 分）：OPcache 的 JIT 编译进程被终止后留下悬空指针；JIT 非默认开启。CVE-2026-151113（9.2 分）：apache2handler 内部重定向导致的释放后使用；**FPM 与 CGI 不受影响**。CVE-2024-8928（8.7 分）：中止的请求遗留临时文件打满磁盘，CGI、FPM 与 LiteSpeed 均涉及。CVE-2026-150185（8.7 分）：ZTS 构建下 shell 转义的多字节状态挂起。CVE-2026-150739（8.2 分）：`DateTimeZone::getTransitions` 无界循环。

影响：8.2.37、8.3.38、8.4.29、8.5.14、8.6.1 之前的各线受影响。镜像 `library/php` 的 `8.6.1` 即 `latest`（12 月 17 日 16:05 至 16:08Z，摘要 `sha256:f147b01a2bd7…`，amd64 `sha256:3dbe8176e764…`）、`8.5.14`（16:15Z）、`8.2.37`（18:55Z）、`8.3.38`（18:58Z）、`8.4.29`（19:02Z）已推，fpm、zts、alpine 变体齐全；旧标签 `8.6.0`、`8.5.13`、`8.4.28` 仍可拉、受影响。

处置：升到 8.6.1 / 8.5.14 / 8.4.29 / 8.3.38 / 8.2.37 或更高；`php:apache` 变体优先处理 150630 与 151113。

**依据**：[GHSA-2pc2-jj6q-5rph](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph) 、[GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) 、[镜像页](https://hub.docker.com/_/php) ｜ 轩辕 [`library/php`](https://xuanyuan.cloud/r/library/php)

### `library/tomcat`

四个，都修在 11.0.30 / 10.1.63 / 9.0.125。

**12 月 16 日两条（均 7.5 分，分数取自美国网络安全和基础设施安全局的 CVSS 3.1 度量，NVD 状态 Received）：** CVE-2026-135103：解析 h2c 连接前导时资源消耗不受控，导致拒绝服务；影响 11.0.0-M1 至 11.0.29、10.1.0-M1 至 10.1.62、9.0.20 至 9.0.124。CVE-2026-136450：WebDAV 的 COPY 与 MOVE 缺检查，敏感信息可被写入外部可访问的文件或目录；影响 11.0.0-M1 至 11.0.29、10.1.0-M1 至 10.1.62、9.0.0.M1 至 9.0.124，以及停止支持的 8.5 与 7.0。没开 h2c 或 WebDAV 的部署，对应条目的入口不成立。

**12 月 17 日补录两条，分数高得多：** CVE-2026-136989（9.8 分）：HTTP/2 的流在异步处理中关闭时对象回收复用错误（CWE-662），导致请求与响应错配；影响 11.0.0-M23 至 11.0.29、10.1.27 至 10.1.62、9.0.92 至 9.0.124；修复提交 `8fb51e18`。CVE-2026-137115（9.1 分）：`AsyncContext.dispatch()` 的请求 URL 处理不当，导致内存不释放与连接泄漏（CWE-401）；影响 11.0.0-M1 至 11.0.29、10.1.0-M1 至 10.1.62、9.0.0.M22 至 9.0.124（停止支持的 8.5.16 至 8.5.100、7.0.0 至 7.0.109 也在内）；修复提交 `97549e5c`。

这两条是补录：published 时间是 12 月 15 日 17:17Z 与 18:17Z，早于本期窗口下沿，12 月 16 日 09 点档时 NVD 还没给分，只登记了清单；12 月 17 日 09 点档 lastModified 首次挂上 美国网络安全和基础设施安全局 的 CVSS 3.1 次级度量 9.8 与 9.1，属于获得高分度量的实质变化，补入正文。Apache 官方评级均为 Important。同批还有 CVE-2026-136767（美国网络安全和基础设施安全局 给 9.8，但 Apache 自评 Low，bare LF 请求走私）与 CVE-2026-136824（无分，Apache Low，WebSocket permessage-deflate），按官方评级只记清单。

镜像 `library/tomcat` 的 `latest`=`11.0.30`（12 月 8 日，amd64 `sha256:ab47b9c25227…`）、`10.1.63`（12 月 12 日）、`9.0.125`（12 月 8 日）已在 Hub，部分变体在 12 月 16 日 13:37 至 13:38Z 重建；受影响旧标签 `11.0.29`、`10.1.62`、`9.0.124`（12 月 2 日）仍可拉。`openeuler/tomcat` 的 `latest`=`11.0.30-oe2403sp4`（12 月 3 日）、`bitnami/tomcat` 的 `latest`（12 月 5 日，`APP_VERSION=11.0.30`）已修；`rootpublic/tomcat` 只有 11.0.7 / 11.0.3 / 11.0.2（2025 年），受影响；`bitnamilegacy/tomcat`、`sinenomine/tomcat-s390x`、`jvsgroupe/u16_tomcat9` 是旧版本，受影响。

处置：升 11.0.30 / 10.1.63 / 9.0.125 或更高；不需要 HTTP/2 的入口关闭 h2c 与 HTTP/2，不用 WebDAV 的关掉，可临时降低 136989 与 137115 的触发面。

**依据**：[NVD CVE-2026-136989](https://nvd.nist.gov/vuln/detail/CVE-2026-136989) 、[NVD CVE-2026-137115](https://nvd.nist.gov/vuln/detail/CVE-2026-137115) 、[Tomcat 11 安全页](https://tomcat.apache.org/security-11.html) 、[镜像页](https://hub.docker.com/_/tomcat) ｜ 轩辕 [`library/tomcat`](https://xuanyuan.cloud/r/library/tomcat)

### `library/xwiki`

19 个，分六天六批，全部由 18.10.1 / 18.4.10 / 17.10.16 / 16.10.20 这条最低安全版本线覆盖。**其中四个在扩展上，不随基础镜像的代码发布**，单独说在最后。

**12 月 14 日 2 个，都在付费扩展 Pro Macros。** CVE-2026-151563（9.3 分）：Confluence Float 宏的 `width` 参数不转义，**任何访客含未登录**都能在服务端执行任意代码；CVE-2026-151414（8.7 分）：Wireframe 宏的 `Alignment` 参数同源，需要标准账号。两条同修 Pro Macros 1.31.3（提交 `dde8dfd7`）。Pro Macros 不随 XWiki Standard 发布，`library/xwiki` 基础镜像没有这段代码，处置是在扩展管理器里升 1.31.3，不是升镜像。

**12 月 15 日 2 个。** CVE-2026-152155（7.5 分）：开启「申请加入」的 wiki 上，用户把脚本写进申请备注，管理员打开申请列表时执行，存储型跨站脚本。CVE-2026-152228（8.7 分）：Tour 应用的 `TourCode.StepsListing` 页面未清洗步骤内容，有编辑权的用户新建步骤即可在服务端执行代码，Tour 1.0-rc-1 起受影响、至少 XWiki 9.5 起随平台捆绑。同修 16.10.18 / 17.10.10 / 18.4.1（及 18.5.0 候选）。

**12 月 16 日 5 个。** 上午四个：CVE-2026-152679（9.3 分）：WikiManager 的 JoinWiki、LeaveWiki、WikiActivityServiceCode 三个页面可被游客利用执行代码，自 5.3-milestone-2 起；CVE-2026-152762（9.3 分）：Children 宏的 `root` 参数可被游客利用执行代码，17.3.0 起、16.10 分支自 16.10.6 起；CVE-2026-152684（8.6 分）：`XWiki.DeletedDocuments` 页面可被有编辑权者存入跨站脚本，自 3.5-milestone-1 起；CVE-2026-152751（8.5 分）：Scheduler 页面错误消息转义不当，有编辑权者可建恶意任务，管理员调度时执行代码，自 1.0 起。晚间一个：CVE-2026-154025（8.6 分）：Tour 应用允许无检查地执行保存操作，攻击者借此取得页面编程权限并在服务器执行脚本；Tour 自 1.0 存在，XWiki Standard 自 9.5 起捆绑，15.9-rc-1 起并入平台。这五条的修复线是 16.10.18 / 17.10.10 / 18.4.1。

**12 月 17 日 2 个，均 8.7 分（只有 4.0 口径，需编辑权限）。** CVE-2026-154230：用户资料页与显示纵向菜单的标准宏有缺陷，有编辑权者可远程执行代码（CWE-94）；标准宏自 5.2-milestone-1 起，经用户资料扩展点触发的向量自 12.2 起（GHSA-567x-69v7-wpwg，XWIKI-24407）。CVE-2026-154255：Velocity 宏 `#panelheader` 未正确转义标题，改写 `Help.SupportPanel.Content` 标题即可执行代码（CWE-95），自 1.3M2 起（GHSA-m3hg-mfhx-c88j，XWIKI-24377）。同修 16.10.18 / 17.10.10 / 18.4.1。

**12 月 18 日 5 个。** 上午四个：CVE-2026-154961（9.3 分）：AttachmentSelector 远程执行代码，捆绑在 XWiki Standard（XWIKI-24395）；CVE-2026-154997（8.7 分）：JCaptcha 扩展远程执行代码，捆绑（XWIKI-24388）；CVE-2026-155102（8.7 分）：File Manager 扩展远程执行代码，非捆绑、需手动安装，修 2.1；CVE-2026-155055（7.7 分）：File Manager 旧版 sheet 的跨站请求伪造与跨站脚本，修 2.9.3。捆绑两条修 16.10.18 / 17.10.10 / 18.4.2（154961 自 18.4.0、154997 自 18.4.2 与 18.6.0-rc-1 起）。晚间一个：CVE-2026-155510（8.5 分）：任何有编辑权的用户经 Live Data 动作的 `async.confirmationMessage` 注入存储型跨站脚本，受害者点击 Live Data 时脚本以更高权限执行；影响 16.2.0-rc-1 至 16.10.18 之前、17.0.0-rc-1 至 17.10.9 之前、18.0.0-rc-1 至 18.4.0-rc-1 之前；修 16.10.18 / 17.10.9 / 18.4.0-rc-1，修复方式是把 ConfirmationBox 与 Notification 按纯文本处理（GHSA-4rxq-p924-rx48）。

**12 月 19 日 3 个，均 4.0 口径。** CVE-2026-155732（8.7 分）：User Mentions 应用的 @ 提及通知引用未转义，存储型跨站脚本，有评论权限即可提及任意用户，自 12.6 起（GHSA-q42w-vr2m-pm82）。CVE-2026-155749（8.7 分）：LESS CSS 模块，有编辑权限者经 `XWiki.StyleSheetExtension` 写脚本，没有配置类缓解，自 14.0-rc-1 起（GHSA-fr9x-wfq9-386g）。CVE-2026-155726（8.6 分）：Icon Theme 应用（捆绑且默认安装），恶意的 `IconThemesCode.IconPicker` XObject 触发存储型跨站脚本，自 6.4-milestone-2 起（GHSA-gvvv-2gjm-2497）。三条的修复分界为 16.10.18 / 17.10.9 / 18.4.0。

**镜像侧**：`library/xwiki` 的 `latest`、`stable`、`18.10.1` 于 12 月 15 日 23:08Z 推送（摘要 `sha256:eada00e8c7cf…`），`18.4.10`（12 月 17 日 20:09Z，摘要 `sha256:ad0ac731088c…`，配置 `XWIKI_VERSION=18.4.10`）、`17.10.16`（20:08Z）、`16.10.20`（20:07Z）均已修。18.4.9 及更低、17.10.8 及更低、16.10.17 及更低受影响。**统一最低安全版本是 18.10.1 / 18.4.10 / 17.10.16 / 16.10.20**；中间那些 18.4.1、18.4.2 只能覆盖各自日期的部分条目，不是终点。

**扩展的四个要另外处理**：CVE-2026-151563 与 CVE-2026-151414 升 Pro Macros 1.31.3；CVE-2026-155102 升 File Manager 2.1，装了旧版的还要一并处理 2.9.3。另外这一周还有几条非捆绑扩展未计入 19 个（Blog Application 9.3 分、ShowHide 宏 8.6 分、BlockNote 8.6 分、ActivityPub 8.1 分），只在清单里登记；手动装过这些扩展的站点，升级时一起看。镜像配置里的 `org.opencontainers.image.version` 是 Ubuntu 基础镜像的版本，不是 XWiki 版本，别用它判断。

处置：升 18.10.1 / 18.4.10 / 17.10.16 / 16.10.20 或更高，新装用 `latest`；开放注册与匿名编辑的 wiki 排最前。暂不能升的收紧编辑与评论权限，只能降低触发面，不代表安全。

**依据**：[XWiki 安全公告列表](https://github.com/xwiki/xwiki-platform/security/advisories) 、[GHSA-4rxq-p924-rx48](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-4rxq-p924-rx48) 、[GHSA-567x-69v7-wpwg](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-567x-69v7-wpwg) 、[GHSA-m3hg-mfhx-c88j](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-m3hg-mfhx-c88j) 、[GHSA-5h3w-2vfr-q9vr](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-5h3w-2vfr-q9vr) 、[GHSA-wvpm-gcqh-7g4j](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-wvpm-gcqh-7g4j) 、[GHSA-rv8h-fvcp-qg9g](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-rv8h-fvcp-qg9g) 、[GHSA-3h39-p96p-4h5v](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-3h39-p96p-4h5v) 、[GHSA-q42w-vr2m-pm82](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-q42w-vr2m-pm82) 、[GHSA-fr9x-wfq9-386g](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-fr9x-wfq9-386g) 、[GHSA-gvvv-2gjm-2497](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-gvvv-2gjm-2497) ｜ 轩辕 [`library/xwiki`](https://xuanyuan.cloud/r/library/xwiki)

### `linuxserver/ffmpeg`

五个，来自 VulnCheck 12 月 17 日 15:25Z 一批 28 个编号（CVSS 3.1 与 4.0 并存），五个 3.1 口径达到 7.0 分。

CVE-2026-154752（7.8 分，4.0 口径 8.5 分）：ASF 解复用器栈溢出，超过 127 个 WM/Picture 属性会触发，修到 9.0.3。CVE-2026-154754（7.8 分，4.0 口径 8.5 分）：D3D12VA 的 AV1 硬解堆溢出，只在 Windows 硬件解码路径成立。CVE-2026-154747（7.0 分，4.0 口径 7.3 分）：VP9 解码器堆越界写。CVE-2026-154760（7.0 分，4.0 口径 7.3 分）：hlsenc 的 EXT-X-KEY IV 溢出。CVE-2026-154761（7.0 分，4.0 口径 7.3 分）：mpegtsenc 栈溢出。

修复版本按线：9.0 线要 9.0.3，8.1 线 8.1.4，8.0 线 8.0.4，更早分支按 4.4.x / 5.1.11 / 6.1.7 / 7.1.6。镜像 `linuxserver/ffmpeg` 的 `latest` 与 `9.0.2` 是 12 月 11 日 13:46Z 的构建（摘要 `sha256:81b3bce203e0…`），**9.0.2 仍受影响，`9.0.3` 标签在 Hub 上不存在**；`datarhei/ffmpeg` 停在 2022 年 5 月的旧版。

处置：等 `linuxserver/ffmpeg` 推 9.0.3 或自建；不要对不可信上传的文件做转码，尤其是接受用户提交视频的接口。

**依据**：[FFmpeg 修复提交 1088e8b43e7f](https://github.com/FFmpeg/FFmpeg/commit/1088e8b43e7f367a7311b7a51410fcf149d6cda8) 、[镜像页](https://hub.docker.com/r/linuxserver/ffmpeg) ｜ 轩辕 [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg)

### `linuxserver/libreoffice`

CVE-2026-101931（7.3 分，只有 CVSS 4.0 口径）。文档与宏的数字签名显示没有校验证书是否真由签名者持有，文档可以伪装成他人的签名，受信作者的宏就能被当作可信宏运行。官方 12 月 18 日公告写明 Fixed in 26.8.3，建议不低于 26.8.3。

白名单六个仓库全部低于 26.8.3，且都没有修复标签：`linuxserver/libreoffice` 是 `25.8.7` 与 `latest`（12 月 15 日，摘要 `sha256:b29ad44a9336…`）；`instructure/libreoffice` 是 `26.2` 与 `24.8`（12 月 17 日重建，26.8.3 标签 404）；`libreofficedocker/libreoffice-unoserver` 是 3.25-0147224 与 3.23（12 月 6 日，实际 LibreOffice 内核版本未标注）；`alfresco/alfresco-libreoffice` 5.6.0-A.3（12 月 17 日，内核版本未核实）；`renothing/libreoffice`（2018 年）与 `xcgd/libreoffice`（2019 年）停更。

处置：等 LinuxServer 或 Instructure 推 26.8.3，或自建；不能升的禁用宏、取消受信签名豁免，不把文档里的签名当身份依据。

**依据**：[LibreOffice 公告 CVE-2026-101931](https://www.libreoffice.org/about-us/security/advisories/cve-2026-101931) 、[镜像页](https://hub.docker.com/r/linuxserver/libreoffice) ｜ 轩辕 [`linuxserver/libreoffice`](https://xuanyuan.cloud/r/linuxserver/libreoffice)

### `litellm/litellm`

CVE-2026-156181（8.8 分，4.0 口径 8.7 分，VulnCheck，12 月 19 日 15:19Z）。`/v1beta/agents`（Gemini 托管 agents）路由不限制调用方传入的 provider endpoint 等字段，任意持有 API key 的调用方都能让 proxy 请求内网服务并读取响应（GHSA-mr5r-2ffj-28wp）。这是服务端请求伪造，入口是模型网关自己。

影响 1.87.0 至 1.108.25 之前、1.109.0 至 1.112.2 之前、1.113.0.dev1 至 1.113.0rc2 之前；稳定修复 1.108.25 与 1.112.2，最新稳定 1.114.2（1.113.0rc2 是预发布）。

镜像 `litellm/litellm` 的 `latest` 与 `1.114.2`（12 月 19 日 02:35Z，摘要 `sha256:bbd6a4219737…`）、`1.112.2`（12 月 4 日，摘要 `sha256:3c608333c550…`）、`1.108.25`（12 月 4 日，摘要 `sha256:228ebe23d6fe…`）都已修，`1.108.24` 及以下受影响；`serhiimandrykin/litellm` 的 `latest`（2026 年 9 月 14 日，摘要 `sha256:f8c2d08d6ca8…`）早于 1.108.25，受影响。

处置：用 `1.114.2` / `1.112.2` / `1.108.25`；`serhiimandrykin/litellm` 换官方镜像。暂不能升的只给可信调用方 API key，给 LiteLLM 配出网白名单禁止访问内网与云元数据地址，网关直接封禁 `/v1beta/agents`。

**依据**：[GHSA-mr5r-2ffj-28wp](https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp) 、[镜像页](https://hub.docker.com/r/litellm/litellm) ｜ 轩辕 [`litellm/litellm`](https://xuanyuan.cloud/r/litellm/litellm)

### `martialblog/limesurvey`

两个，由 Fluid Attacks 在 12 月 19 日 20:51Z 与 21:20Z 披露，只有 CVSS 4.0 分数，都影响 7.11.0 至 7.15.0，公告写明修 7.15.1。

CVE-2026-146651（7.4 分）：LSA 包导入绕过标识符校验，`ShowSurveyLogicFile` 的变量名未编码，管理员打开逻辑概览时触发存储型跨站脚本；修复提交 `29ad44f2`，issue #20986，公告编号 clementine。CVE-2026-149685（7.2 分）：CPDB 自定义属性经 `getParticipantsJson` 原样写入 JSON 体，且没有 JSON Content-Type 与 nosniff，浏览器会按 HTML 执行；修复提交 `689ce73b`，issue #20987，公告编号 voodoo。

镜像 `martialblog/limesurvey` 的 `latest`、`7`、`7-apache`、`7.15.0-261215-apache`（12 月 18 日 05:42Z，摘要 `sha256:f504d7cd841e…`，`LIMESURVEY_VERSION=7.15.0+261215`）仍是 7.15.0，受影响；上游最新标签仍 `7.15.0+261215`，`7.15.1` 还没发布（`7.15.1+261218` 标签 404），没有修复标签。

处置：等 7.15.1 发布后拉重建镜像，或从含 `29ad44f2` 与 `689ce73b` 的主干自建。暂不能升的收紧全局「调研创建」与 `participantpanel:create` 权限，拒收不可信的 LSA 包，不打开不可信问卷的逻辑概览。

**依据**：[Fluid Attacks clementine](https://fluidattacks.com/advisories/clementine) 、[Fluid Attacks voodoo](https://fluidattacks.com/advisories/voodoo) 、[提交 29ad44f2](https://github.com/LimeSurvey/LimeSurvey/commit/29ad44f266b4d89bb369bedddfcd54e119943161) 、[提交 689ce73b](https://github.com/LimeSurvey/LimeSurvey/commit/689ce73b2e31702d4d3a8e0d4770d25ff19dac96) 、[镜像页](https://hub.docker.com/r/martialblog/limesurvey) ｜ 轩辕 [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey)

### `mikefarah/yq`

CVE-2026-155915（7.8 分，4.0 口径 8.5 分，VulnCheck，GHSA-3mpw-h3f3-c3rv）。Lua 输出编码器把 `!!int`、`!!bool`、`!!float` 标签标量不加引号写进生成的 Lua 源码，`yq -o=lua` 处理不可信文档时，标签里的 Lua 表达式会在加载输出 Lua 的进程里执行（攻击向量为本地）。影响 4.35.1 至 4.55.1。

修复 PR #3045 在 12 月 16 日 01:55Z 合并，之后没有新发行版，4.55.1（12 月 13 日）仍受影响，没有修复版本。镜像 `mikefarah/yq` 的 `4.55.1`、`4`、`latest` 都是 12 月 13 日 04:45Z 推送（摘要 `sha256:fa87b3ad7c97…`，revision `c445872`），没有已修标签。

处置：等 4.55.2；处理不可信输入时避开 `-o=lua`，或先把带标签的标量转成字符串。CI 里若用 yq 转换外部提交的 YAML，直接把 `-o=lua` 的用法去掉。

**依据**：[GHSA-3mpw-h3f3-c3rv](https://github.com/advisories/GHSA-3mpw-h3f3-c3rv) 、[PR #3045](https://github.com/mikefarah/yq/pull/3045) 、[镜像页](https://hub.docker.com/r/mikefarah/yq) ｜ 轩辕 [`mikefarah/yq`](https://xuanyuan.cloud/r/mikefarah/yq)

### `mxxm/llama-cpp-gfx906`

CVE-2026-155920（9.8 分，4.0 口径 9.3 分，VulnCheck 12 月 18 日 21:18Z，GHSA-q78j-7p3f-mfmm）。`ggml-rpc` 的 `deserialize_tensor()` 按 `ne[0]*nb[0]/blck_size` 计算字节数，`nb[0]=0` 的量化张量（Q8_0）能绕过边界检查；带 GGML_OP_DUP 节点的 GRAPH_COMPUTE 请求可越界读写 ggml-rpc-server 进程的内存，不需要认证。

影响区间 b12658（2026 年 11 月 24 日）至 b13467（12 月 18 日）；修复 PR #34105 与 #35110 都还是 open 未合并，b13468（12 月 18 日 22:00Z）、b13489（12 月 19 日 01:04Z）虽已发但不含修复，**没有修复版本**。只影响启用了 ggml-rpc-server 的部署（单独跑 `rpc-server`，或开了 `--rpc` 远程后端）。

镜像侧要按构建时间判断：`mxxm/llama-cpp-gfx906` 的 `rocm-727` 在 12 月 19 日 01:09Z 重建（摘要 `sha256:683d6ecb3ada…`，upstream.commit `e922afc6` 对应 12 月 18 日 22:46Z），`rocm-633` 是 12 月 11 日 16:02Z 的构建，两者都晚于 b12658，仍受影响；12 月 19 日晚该镜像又重建并推送了一次（21:29Z 构建、21:34Z 推送，config `upstream.commit=a5377922fc65`，对应 12 月 19 日 20:04Z 的主分支提交），仍不含修复。上游 12 月 19 日晚发了 b13524、b13525、b13526，PR 仍未合并。反方向：`dimaskiddo/llama.cpp` 0.6.0 与 `latest`（10 月 9 日，摘要 `sha256:fa772563da5f…`）、`amperecomputingai/llama.cpp` 3.4.5 与 `latest`（6 月 24 日）、`agentlans/llamacpp` `latest`（9 月 4 日）构建早于 b12658，按公告区间不在受影响范围（这些镜像没有版本标签，按构建时间判断）。

处置：停用或隔离 ggml-rpc-server，等 PR 合并后重建；只跑本地推理、不对外开远程调用端口的进程不受这个攻击面影响。

**依据**：[VulnCheck 公告](https://www.vulncheck.com/advisories/llama-cpp-b12658-through-b13467-out-of-bounds-read-write-via-ggml-rpc-zero-stride-tensor) 、[镜像页](https://hub.docker.com/r/mxxm/llama-cpp-gfx906) ｜ 轩辕 [`mxxm/llama-cpp-gfx906`](https://xuanyuan.cloud/r/mxxm/llama-cpp-gfx906)

### `nocodb/nocodb`

CVE-2026-151509（7.5 分，4.0 口径 8.7 分）。共享视图的关联记录选择器接口（`relDataList`）接受调用方传入的 `where` 与 `sort`，没有限制可查询的关联表字段；持有共享视图链接的未认证攻击者可盲注式恢复被隐藏的关联列取值。需要开启共享视图并拿到分享链接，不需要账号。

2026.10.2 之前受影响，修 2026.10.2（11 月 19 日推送）。镜像 `nocodb/nocodb` 的 `latest` 与 `2026.11.0` 同为 11 月 26 日的摘要 `sha256:f843d5aa8daa…`，`2026.10.2` 是 11 月 19 日的摘要 `sha256:c8fd5e028cfd…`，均已修；`2026.10.1` 及更早受影响。

处置：升 2026.10.2 以上，回收不再使用的分享链接；分享链接外泄过的实例，升完顺手看一下视图的访问日志。

**依据**：[GHSA-qqxm-7cj9-5fr2](https://github.com/advisories/GHSA-qqxm-7cj9-5fr2) 、[镜像页](https://hub.docker.com/r/nocodb/nocodb) ｜ 轩辕 [`nocodb/nocodb`](https://xuanyuan.cloud/r/nocodb/nocodb)

### `openeuler/traffic-server`

19 个，Apache Traffic Server 同一批 39 个编号里的高分部分，12 月 17 日 15:24 至 15:26Z 公开，Apache 给的是 CVSS 3.1 次级度量，4.0 次级度量更低。19 个的编号是：CVE-2026-150522、CVE-2026-150523、CVE-2026-150524、CVE-2026-150526、CVE-2026-150531、CVE-2026-150532、CVE-2026-150533、CVE-2026-150534、CVE-2026-150535、CVE-2026-150536、CVE-2026-150537、CVE-2026-150543、CVE-2026-150547、CVE-2026-150549、CVE-2026-150577、CVE-2026-150578、CVE-2026-150579、CVE-2026-150582、CVE-2026-150583。

**两个 10.0 分**：CVE-2026-150543 是 `proxy.config.acl.subjects` 配成 PLUGIN 且没有插件写入已验证客户端地址时，IP 重映射的访问控制被跳过，只影响 10.2.0 至 10.2.1；CVE-2026-150577 是把两条 `Transfer-Encoding: chunked` 的请求当成没有请求体，可做请求走私。

**其余分数**：CVE-2026-150536（9.3 分）：头名用 FNV-1a 哈希后碰撞，可致请求走私；CVE-2026-150524（8.9 分）：ESI 插件越界；CVE-2026-150534（8.8 分）：stek_share 插件溢出；CVE-2026-150582（8.6 分）：ip_allow 的方法级访问控制绕过。8.2 与 8.1 两档六个，涉及 authproxy 身份头伪造、mp4 插件栈溢出、wasm 插件、OCSP stapling 栈溢出、prefetch 插件的 CMCD、stale_response 插件。7.7 至 7.4 七档七个，涉及 lua、txn_box、uri_signing、regex_remap、redirect.actions、ESI 的 unix socket、源站证书 CN。

影响：多数覆盖 9.0.0 至 9.2.16、10.0.0 至 10.1.5、10.2.0 至 10.2.1；修复版本是 9.2.17 或 10.2.2。

镜像 `openeuler/traffic-server` 只有七个标签，`latest`=`10.2.1-oe2403sp4`（10 月 21 日，摘要 `sha256:e396e3bd5494…`），10.2.0、10.1.0、10.0.5 也在受影响范围；**`10.2.2` 与 `9.2.17` 两个修复标签在 Hub 上都不存在**，没有官方修复镜像，只能自建。

处置：自建 10.2.2 或 9.2.17；暂不能升的关掉不用的实验插件，别依赖 PLUGIN 主体的重映射访问控制，前置代理拦截重复的 chunked 编码与异常 Host 名。

**依据**：[Apache 公告线程](https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3) 、[镜像页](https://hub.docker.com/r/openeuler/traffic-server) ｜ 轩辕 [`openeuler/traffic-server`](https://xuanyuan.cloud/r/openeuler/traffic-server)

### `pulp/pulp`

两个，红帽都没有给修复版本。

CVE-2026-142554（7.7 分，红帽主度量）：Domain API 的序列化器没有把 Azure 存储的 `sas_token`、`connection_string`、`token_credential` 标成只写，有 `core.view_domain` 权限的用户（包括只读的 `core.domain_viewer`）可以从响应里读出 Azure 存储凭据。只在用 Azure 后端存储时成立。CVE-2026-119380（7.1 分，红帽次级度量，Important）：`GroupUserViewSet.create()` 把请求体展开进 `User.objects.get()`，具备组管理权限的已认证用户经状态码与响应体差异可恢复其他用户的敏感字段（含密码哈希），并把用户拉进自己控制的组。红帽对 119380 标的是 Fix deferred，两条都没有修复版本，不能因为 Hub 推了新标签就以为已修。

镜像 `pulp/pulp` 的 `latest`、`stable`、`3.126.0` 同为 12 月 15 日 09:19Z 的摘要 `sha256:878ab606ebf6…`；`3.118.10`、`3.73.51`、`3.85.39` 在 12 月 16 日 01:27 至 01:30Z 重建过，一样按未修对待。

处置：没有版本可升。142554 不给不可信用户 `core.view_domain` 与 `core.domain_viewer`，限制 Domain API 访问，优先改成只需 `account_key` 的 Azure 配置；119380 把 `core.add_group`、`core.change_group`、`galaxy.add_group`、`galaxy.group_admin` 收到受信管理员，考虑改用外部身份源。

**依据**：[Red Hat CVE-2026-142554](https://access.redhat.com/security/cve/CVE-2026-142554) 、[Red Hat CVE-2026-119380](https://access.redhat.com/security/cve/CVE-2026-119380) 、[镜像页](https://hub.docker.com/r/pulp/pulp) ｜ 轩辕 [`pulp/pulp`](https://xuanyuan.cloud/r/pulp/pulp)

### `pytorch/torchserve`

CVE-2026-154156（7.3 分，VulDB 的主度量；同批 4.0 次级度量 5.5 分定为中危，分歧原样保留；CVSS 2 给 7.5 分）。内置的 DenseNet handler（`ts/torch_handler/densenet_handler.py` 的 `handle`）存在反序列化缺陷（CWE-20 与 CWE-502），可远程利用，公开利用代码已出现。VulDB 写明只影响维护者已停止支持的产品，没有修复版本。

影响至 0.12.0（含）。上游 `pytorch/serve` 已于 2025 年 8 月 6 日归档，最新发行 v0.12.0（2024 年 9 月 30 日），没有修复版本，也没有修复提交，不能按 Hub 的旧标签当已修。只有使用内置 DenseNet handler 时才落入这条路径。

镜像 `pytorch/torchserve` 的 `latest`、`0.12.0`、`0.12.0-cpu`、`latest-cpu` 同为 2024 年 9 月 30 日的 amd64 摘要 `sha256:78fa81a56346…`，`0.12.0-gpu`、`0.12.0-cpp-dev-*` 以及 0.11.x、0.10.x 等全部停在 2024 年 9 月 30 日或更早，全部受影响，无修复标签。

处置：上游归档无补丁，停用 TorchServe 并迁移到仍在维护的推理服务；短期把 8080 与 8081 限在可信网络，网关加认证，停用默认的 DenseNet handler。

**依据**：[NVD CVE-2026-154156](https://nvd.nist.gov/vuln/detail/CVE-2026-154156) 、[VulDB 459404](https://vuldb.com/vuln/459404) 、[镜像页](https://hub.docker.com/r/pytorch/torchserve) ｜ 轩辕 [`pytorch/torchserve`](https://xuanyuan.cloud/r/pytorch/torchserve)

### `rocketchat/rocket.chat`

CVE-2026-155369（7.1 分，CVSS 3.1 主度量）。`integrationId` 接受 Mongo 操作符对象，有 manage-own integrations 权限的已认证用户可以借归属检查改写别人的集成（CWE-943）。

9.0.0 之前受影响，修 9.0.0（提交 `a492c534`，PR #40656）。镜像 `rocketchat/rocket.chat` 已有 `9.0.0`（11 月 10 日）与 `9.0.1`（12 月 4 日，摘要 `sha256:3ab61061488f…`）；**`latest` 最后更新停在 12 月 3 日，早于 9.0.1**，不能把 `latest` 当已修，要显式写 `9.0.1`。

处置：用 `9.0.1` 或 `9.0.0`；升完检查近期集成配置有没有被改过。

**依据**：[PR #40656](https://github.com/RocketChat/Rocket.Chat/pull/40656) 、[镜像页](https://hub.docker.com/r/rocketchat/rocket.chat) ｜ 轩辕 [`rocketchat/rocket.chat`](https://xuanyuan.cloud/r/rocketchat/rocket.chat)

### `sanjayraja600/suitecrm-web`

CVE-2026-136597（8.1 分，VulnCheck，NVD 状态 Awaiting Analysis）。7.15.2 的 SecurityGroups 模块 MassAssign 动作未做服务端授权检查，任意已认证的低权限用户可增删任意记录的安全组关联，把机密记录加进自己控制的组，让组内本无权限的成员读出；同一份 GHSA 还包含低权限用户按记录 ID 撤销他人 OAuth2 令牌与授权码。

影响 7.x 至 7.15.2（含），修 7.15.3；8.x 线至 8.10.2（含）修 8.10.3。镜像 `sanjayraja600/suitecrm-web` 只有 `latest`（2026 年 3 月 12 日，摘要 `sha256:f298a030c394…`），描述写的是 SuiteCRM 7.15.0，受影响且没有 7.15.3 标签可拉，只能重建；`bitnami/suitecrm` 标签数已清零。

处置：升 7.15.3 或 8.10.3，换用新构建的镜像。

**依据**：[GHSA-x8wj-f9r4-ggf9](https://github.com/SuiteCRM/SuiteCRM/security/advisories/GHSA-x8wj-f9r4-ggf9) 、[镜像页](https://hub.docker.com/r/sanjayraja600/suitecrm-web) ｜ 轩辕 [`sanjayraja600/suitecrm-web`](https://xuanyuan.cloud/r/sanjayraja600/suitecrm-web)

### `snipe/snipe-it`

12 个，2 个严重、10 个高危，全都修在 8.8.1，VulnCheck 在 12 月 19 日 15:20 至 15:21Z 一批公开。分数写 CVSS 3.1 与 4.0 两套。

**两个严重**：CVE-2026-156125（9.8 分，4.0 口径 9.3 分）：远程用户头伪造认证绕过——`login_remote_user_header_name` 配成 `HTTP_` 前缀值时，未认证者 GET `/login` 即可冒充任意用户（包括超管），不需要多因素认证。CVE-2026-156144（9.3 分，4.0 口径 8.7 分）：Custom CSS 清理器没有拦住 `image-set()`，超管可借此逐字符带出跨站请求伪造令牌，接管其他超管。

**其余十个**：CVE-2026-156138（8.3 分，4.0 口径 7.6 分）：导入上传的存储键在同一秒碰撞，可覆盖他人的 CSV。CVE-2026-156145（8.5 分，4.0 口径 6.5 分）：SCIM 路由缺激活校验，被停用超管的未吊销令牌可复活账号。CVE-2026-156143（7.0 分，4.0 口径 6.1 分）：同步适配器分页 URL 可做服务端请求伪造。CVE-2026-156127（7.6 分，4.0 口径 7.2 分）：旧审计的 image 字段不限扩展名上传。CVE-2026-156135（7.1 分，4.0 口径 6.5 分）：验收拒绝的竞态。CVE-2026-156132（7.1 分，4.0 口径 6.5 分）：只有 `models.view` 权限也能读全量资产。CVE-2026-156131（7.1 分，4.0 口径 6.5 分）：只有 `users.delete` 权限也能经合并转移资产。CVE-2026-156117（7.6 分，4.0 口径 6.8 分）：合并用户时复制跨公司成员关系，`develop` 与 `master` 的构建（含 `snipe/snipe-it:latest`）此前没有正式版本标签，修复提交 `bae5c104`。CVE-2026-156116（7.6 分，4.0 口径 6.8 分）：Fleet 同步的 OS 版本列存储型跨站脚本。CVE-2026-156123（7.6 分，4.0 口径 6.8 分）：FMCS 子公司可自行派发脱离租户。

镜像 `snipe/snipe-it` 的 `latest`（12 月 17 日 23:34Z，摘要 `sha256:1c099e2f4620…`，revision `10b8df53`，经 GitHub 比对领先修复提交 `bae5c104` 1599 个提交、落后 0 个）与 `v8.8.6`（12 月 4 日，摘要 `sha256:9a97631866cf…`）都已修，`v8.8.1`（摘要 `sha256:4d7dd3f02fd8…`）是最低修复标签；`v8.8.0` 及以下旧标签仍受影响。`grokability/snipe-it`（`latest` 2025 年 5 月 5 日，v8.1.2，摘要 `sha256:b7f9bd7b0bd0…`）与 `linuxserver/snipe-it`（`latest` 2025 年 4 月 25 日，v8.0.4，摘要 `sha256:eb37f58646a9…`）停更、没有修复标签。NVD 当时尚未收录这批编号。

处置：`snipe/snipe-it` 拉 `v8.8.6` 或 `latest`；两个停更仓库换官方镜像或自建。暂不能升的：关闭远程用户头登录（或确认配置值不是 `HTTP_` 前缀）、限制 `/scim/v2`、`/api/v1/imports` 与 `/login` 来源、停用账号时吊销 API 令牌、收紧导入与审计及合并权限。

**依据**：[GHSA-hr9m-63rg-9v85](https://github.com/grokability/snipe-it/security/advisories/GHSA-hr9m-63rg-9v85) 、[GHSA-m5cw-xqr3-8f8x](https://github.com/grokability/snipe-it/security/advisories/GHSA-m5cw-xqr3-8f8x) 、[GHSA-825v-x37h-49jw](https://github.com/grokability/snipe-it/security/advisories/GHSA-825v-x37h-49jw) 、[GHSA-2wmv-fvqq-6ppr](https://github.com/grokability/snipe-it/security/advisories/GHSA-2wmv-fvqq-6ppr) 、[GHSA-cf4m-f928-928g](https://github.com/grokability/snipe-it/security/advisories/GHSA-cf4m-f928-928g) 、[GHSA-4xp5-xc87-5q2h](https://github.com/grokability/snipe-it/security/advisories/GHSA-4xp5-xc87-5q2h) 、[GHSA-vf6q-3mvj-r5c6](https://github.com/grokability/snipe-it/security/advisories/GHSA-vf6q-3mvj-r5c6) 、[GHSA-2vq5-hrw4-g8vf](https://github.com/grokability/snipe-it/security/advisories/GHSA-2vq5-hrw4-g8vf) 、[GHSA-c4jh-4h65-9jf2](https://github.com/grokability/snipe-it/security/advisories/GHSA-c4jh-4h65-9jf2) 、[GHSA-22fv-mhjm-cf7g](https://github.com/grokability/snipe-it/security/advisories/GHSA-22fv-mhjm-cf7g) 、[GHSA-83xp-vf89-f9gc](https://github.com/grokability/snipe-it/security/advisories/GHSA-83xp-vf89-f9gc) 、[GHSA-6wm7-rv24-w4fq](https://github.com/grokability/snipe-it/security/advisories/GHSA-6wm7-rv24-w4fq) 、[GHSA-35hv-26vj-9445](https://github.com/grokability/snipe-it/security/advisories/GHSA-35hv-26vj-9445) 、[镜像页](https://hub.docker.com/r/snipe/snipe-it) ｜ 轩辕 [`snipe/snipe-it`](https://xuanyuan.cloud/r/snipe/snipe-it)

### `snowdreamtech/dropbear`

CVE-2026-151151（7.5 分）。scp 客户端的 `sink()` 落盘时不按 umask 收紧 C 与 D 记录的权限位；以 root 身份从恶意 SCP 服务器下载（未加 `-p`）时，可被种下 setuid 文件，落地后本地提权。2026.90 至 2026.94 受影响，修 2026.95（12 月 9 日发行）。

镜像 `snowdreamtech/dropbear` 的 Hub 上仍没有 `2026.95`，`2026.91.0-alpine` 与 `latest-alpine` 在区间内；`latest`=2025.89.0 早于引入版本，对这一条不受影响，但仍在 12 月 10 日已报的 CVE-2026-146431 区间内，那个也是修 2026.95。这条属客户端侧缺陷，只把 dropbear 当 sshd 服务端跑不会触发。

处置：等镜像推 2026.95；SSH 入口收到堡垒机之后，客户端改用 Ed25519 主机密钥，不要在容器里以 root 从不受信源拉取文件。

**依据**：[NVD CVE-2026-151151](https://nvd.nist.gov/vuln/detail/CVE-2026-151151) 、[镜像页](https://hub.docker.com/r/snowdreamtech/dropbear) ｜ 轩辕 [`snowdreamtech/dropbear`](https://xuanyuan.cloud/r/snowdreamtech/dropbear)

### `sonatype/nexus3`

CVE-2026-150117（8.2 分，只有 CVSS 4.0 口径）。路径路由的 Docker 代理仓库不执行「Allow Anonymous Docker Pulls」设置；当匿名访问开着且匿名角色有读权限时，未认证用户仍可拉取（CWE-862）。修 3.98.0 及以上。

镜像 `sonatype/nexus3` 的 `3.98.0`（11 月 3 日）、`3.98.6`（12 月 11 日）、`latest`=`3.99.2`（12 月 10 日）都有，旧于 3.98.0 的受影响。

处置：升 3.98.0 以上；升级前若依赖匿名拉取，先在反向代理层禁掉 `/v2/` 的匿名访问。

**依据**：[Sonatype 3.98.0 发行说明](https://help.sonatype.com/en/sonatype-nexus-repository-3-98-0-release-notes.html) 、[镜像页](https://hub.docker.com/r/sonatype/nexus3) ｜ 轩辕 [`sonatype/nexus3`](https://xuanyuan.cloud/r/sonatype/nexus3)

### `tenable/nessus`

四个，12 月 17 日 18:17Z 收录，CVSS 3.1 次级度量。

CVE-2026-103947（9.1 分）：插件归档的完整性校验不足（CWE-494），公告编号 TNS-2026-26。CVE-2026-103948、CVE-2026-103950、CVE-2026-103951（均 7.2 分）：分别是编译后插件长度不一致、类型混淆、越界写，这三个需要管理员权限才能触发。四个都修在 10.12.5。

镜像 `tenable/nessus` 有 `10.12.5-ubuntu`（10 月 18 日）、`10.12.6-ubuntu`（11 月 1 日）、`10.12.7-ubuntu` 与 `10.12.7-oracle`（12 月 14 日，`latest-*` 即 10.12.7）；旧标签 `10.12.4-ubuntu`（8 月 20 日）受影响。`kasmweb/nessus` 在 Hub 返回 404。

处置：升 10.12.5 以上，直接用 `latest-ubuntu` 或 `10.12.7-ubuntu`。插件归档完整性校验不严这一条，优先确认扫描器插件源只取官方地址。

**依据**：[Tenable TNS-2026-26](https://www.tenable.com/security/tns-2026-26) 、[镜像页](https://hub.docker.com/r/tenable/nessus) ｜ 轩辕 [`tenable/nessus`](https://xuanyuan.cloud/r/tenable/nessus)

### `temporalio/auto-setup`

CVE-2026-137003（8.7 分，只有 CVSS 4.0 口径）。内部 frontend 的 HTTP API 监听（`rpc.httpPort` 非零时自 1.29.0 起提供）沿用了公网 frontend 的 TLS 设置，而不是 internode 的 mTLS 设置。没有证书、明文连接或只持公网 CA 证书的调用方都能连上，而内部 frontend 把每个请求都当系统管理员处理（GHSA-p7pw-g77c-23m9，Temporal 的编号机构）。公网 frontend 的 HTTP 端口、没有运行内部 frontend 或端口留 0 的部署不受影响。

影响 1.29.0 至 1.29.7、1.30.0 至 1.30.10、1.31.0 至 1.31.7 之前、1.32.0 至 1.32.4 之前；修 1.31.7 与 1.32.4（12 月 18 日 16:26 至 16:27Z）以及 1.33.0（12 月 17 日）；1.29.x 与 1.30.x 没有列修复版本。

镜像 `temporalio/auto-setup` 216 个标签里最高只到 `1.29.7`（2026 年 6 月 12 日，摘要 `sha256:f14912b6…`），`latest` 停在 2026 年 2 月 5 日（摘要 `sha256:9be7b8d9…`），**没有 1.31.7、1.32.4、1.33.0 标签**，1.29.x 全部受影响；`temporalio/temporal` 是 Temporal 命令行镜像（源码仓库 temporalio/cli），不是服务端，不适用。

处置：自建，或改用 1.31.7 / 1.32.4 / 1.33.0；暂不能升的把内部 frontend 的 `rpc.httpPort` 置 0，或在网络层限制来源。

**依据**：[GHSA-p7pw-g77c-23m9](https://github.com/advisories/GHSA-p7pw-g77c-23m9) 、[v1.31.7](https://github.com/temporalio/temporal/releases/tag/v1.31.7) 、[镜像页](https://hub.docker.com/r/temporalio/auto-setup) ｜ 轩辕 [`temporalio/auto-setup`](https://xuanyuan.cloud/r/temporalio/auto-setup)

### `toniblyx/prowler`

CVE-2026-155368（7.6 分）。Lighthouse AI 里没有声明 `required_permissions` 的 viewsets 缺少授权检查，任意已认证的租户成员可以读到解密后的 LLM API Key 或 Bedrock 的 AWS Key，或修改 provider 的 `base_url`（CWE-862）。

影响 5.8.0 至 5.55.0；修复 PR #12950 已关闭未合并，没有修复版本。镜像 `toniblyx/prowler` 的 `5.55.0` 与 `stable`（12 月 11 日）、`latest`（12 月 16 日重建，摘要 `sha256:2c9025d265a2…`）仍是 5.55.0，受影响。

处置：不要把多租户 API 直接暴露出去，限制 Lighthouse 端点访问；关注 PR 后续。

**依据**：[PR #12950](https://github.com/prowler-cloud/prowler/pull/12950) 、[镜像页](https://hub.docker.com/r/toniblyx/prowler) ｜ 轩辕 [`toniblyx/prowler`](https://xuanyuan.cloud/r/toniblyx/prowler)

### `valkey/valkey`

八个，2026 年 12 月 9 日随六个分支线的修复版一起发布。NVD 状态要求分析（Awaiting Analysis），只有 VulnCheck 来源的 CVSS 3.1 度量。共同前提是已认证，或持有特定通道的发布权限。

CVE-2026-125939（8.8 分）：脚本调试器把发起 `SCRIPT DEBUG` 的连接存成进程级状态，断连后不清空，后续调试会话继续读写已释放的连接。CVE-2026-125940（8.8 分）：`RESTORE` 载入含重复过期字段的散列后形成释放后使用。CVE-2026-125941（8.8 分）：`FUNCTION RESTORE` 解析超过 4 GiB 的单个词元时长度整型溢出，堆缓冲被写穿。CVE-2026-125943（8.8 分）：Lua 调试器不检查剩余栈空间，可越界写 32 字节。CVE-2026-125944（8.8 分）：哨兵无条件信任 `__sentinel__:hello` 通道里的配置纪元，能向该通道发布消息的普通用户可伪造纪元与主节点地址，让哨兵切换并把主节点密码明文发出。CVE-2026-125945（7.5 分）：哨兵把 hello 消息里的地址不加引号写入 `sentinel.conf`，可注入配置指令。CVE-2026-125946（7.6 分，9.0.2 起）：`HSETEX` 不拒绝负数字段数，计数回绕后持续泄漏内存。CVE-2026-125947（7.2 分，仅集群副本）：`CLUSTER REPLICATE` 缺 `NOSCRIPT` 标志，可重置函数引擎并释放仍在执行的 Lua 状态。

**修复版本按分支不同**：7.2.17、8.0.14、8.1.13、9.0.9、9.1.5、9.2.2（2026 年 12 月 9 日发布）；各自的引入起点不一，不能合并成「9.2 之前全中」。

镜像 `valkey/valkey` 的 `latest` 与 `9.2.2` 同为摘要 `sha256:1789cb9924bd…`（12 月 9 日），六个修复标签都已存在，旧标签 9.2.1、9.1.4、9.0.8、8.1.12、8.0.13、7.2.16 仍在受影响区间；`bitnami/valkey:latest` 内 `APP_VERSION` 为 9.2.2（不可变摘要标签，不能看标签名判断）；`valkey/valkey-bundle` 已推 9.2.2 系列。**`ubuntu/valkey:7.2-24.04` 的版本标签只有 7.2.13（11 月 10 日构建），低于 7.2.17，受影响**，Hub 上只有更旧的 7.2.12 与 7.2.7。`valkey/valkey-admin` 是独立管理工具，不适用。

处置：按分支升到 7.2.17 / 8.0.14 / 8.1.13 / 9.0.9 / 9.1.5 / 9.2.2；`ubuntu/valkey` 等发行版重建，不要按「官方最新」推断。同时收紧 ACL，禁止业务账号执行 `SCRIPT DEBUG`、`FUNCTION RESTORE` 与 `CLUSTER`，检查哨兵是否开了 `announce-hostnames` 或 `resolve-hostnames`。

**依据**：[GHSA-p238-8569-w725](https://github.com/advisories/GHSA-p238-8569-w725) 、[GHSA-v7j2-rvg8-x4j5](https://github.com/advisories/GHSA-v7j2-rvg8-x4j5) 、[GHSA-7vjv-4h8c-pg64](https://github.com/advisories/GHSA-7vjv-4h8c-pg64) 、[GHSA-wf58-8gqv-r8gc](https://github.com/advisories/GHSA-wf58-8gqv-r8gc) 、[GHSA-qmf5-f772-56r5](https://github.com/advisories/GHSA-qmf5-f772-56r5) 、[GHSA-3w5p-w7w2-4553](https://github.com/advisories/GHSA-3w5p-w7w2-4553) 、[GHSA-5743-mfmx-4p8g](https://github.com/advisories/GHSA-5743-mfmx-4p8g) 、[GHSA-3cf8-frp8-89wv](https://github.com/advisories/GHSA-3cf8-frp8-89wv) 、[镜像页](https://hub.docker.com/r/valkey/valkey) ｜ 轩辕 [`valkey/valkey`](https://xuanyuan.cloud/r/valkey/valkey)

### `vllm/vllm-openai`

CVE-2026-151508（7.5 分，4.0 口径 8.7 分，VulnCheck 度量；NVD 状态 Awaiting Analysis）。Model Runner V1（MRV1）在投机解码与语法约束同时启用时，调度器把被语法拒绝的草稿词元槽位填成 `-1` 而不是移除，负值传到 worker 导致 GPU 工作进程崩溃，可反复打崩（拒绝服务）。

影响 0.17.1 至 0.34.0 之前；需要同时使用 MRV1、投机解码与结构化输出，没开投机解码或使用其他执行器的部署不触发。镜像 `vllm/vllm-openai` 的 `latest` 与 `v0.35.0` 同为 12 月 9 日的摘要 `sha256:626d4b152473…`，已修；`vllm/vllm-tpu` 的 `latest`=v0.35.0（12 月 14 日）已修；`rocm/vllm` 停在 vllm-0.32.0（11 月 20 日）、`openeuler/vllm-ascend` 停在 0.30.0（12 月 3 日）、`dustynv/vllm` 只有 0.9.2，均受影响。

处置：升 0.34.0 以上；对公网开放 API 的实例限制请求速率，防反复打崩。

**依据**：[GHSA-55m4-88pw-2875](https://github.com/advisories/GHSA-55m4-88pw-2875) 、[镜像页](https://hub.docker.com/r/vllm/vllm-openai) ｜ 轩辕 [`vllm/vllm-openai`](https://xuanyuan.cloud/r/vllm/vllm-openai)

### `yuzutech/kroki`

CVE-2026-150780（7.3 分，4.0 口径 6.9 分）。`bytefield-svg` 用 sci 在 Node.js 上求值图源，沙箱暴露了 `aget`，可沿原型链爬到 `Function` 构造器执行任意 JavaScript；单可执行文件形态下还能经 `process.binding` 跑系统命令。0.34.0 及以下受影响，修 0.35.0（11 月 5 日）。

镜像 `yuzutech/kroki` 的 `latest` 与 `0.38.0`（12 月 11 日）已修，`0.34.0`（10 月 25 日）及更早标签必须升。服务端默认无鉴权，`POST /bytefield/svg` 直接收图源（攻击向量为网络、无需权限）。

处置：升 0.35.0 以上，或直接用 `latest` / `0.38.0`；入口若对公网开，加一层鉴权与限流。

**依据**：[GHSA-22q4-jjmm-xvcq](https://github.com/advisories/GHSA-22q4-jjmm-xvcq) 、[镜像页](https://hub.docker.com/r/yuzutech/kroki) ｜ 轩辕 [`yuzutech/kroki`](https://xuanyuan.cloud/r/yuzutech/kroki)

### 容器运行时

三个组件，都没有独立应用镜像，明细单列在这。

| 组件 | 漏洞 | 影响 | 修到 |
|------|------|------|------|
| runc | CVE-2026-151720（7.3 分） | `tmpcopyup` 在 `pivot_root` 前按路径复制挂载点并跟随符号链接，容器可竞争这个过程：把宿主文件读入另一容器的 tmpfs，或以容器可控内容与权限创建、覆盖宿主任意文件（最坏导致宿主代码执行）。只有使用 `tmpcopyup` 的 tmpfs 挂载受影响：Podman 默认、CRI-O（含使用它的 Kubernetes 部署，systemd 容器或 `read_only=true`）、Buildah 显式挂载；Docker、containerd、BuildKit、nerdctl 不受影响 | 1.4.5 / 1.5.4 / 1.6.1（12-18 06:46Z 发布） |
| Kata Containers | CVE-2026-93417（9.0 分）、CVE-2026-86072（7.1 分） | 93417：3.x 分支 Dragonball virtio-blk 未校验 guest 缓冲长度，guest 控制者可越界读写宿主特权 shim，实现从 guest 逃逸到节点 root；86072：3.32.0 及以下的 Rust runtime 注解白名单未覆盖宿主路径 bind-mount，租户可读宿主任意文件 | 4.0.0；上游最新 4.4.0（2026-11-17），3.x 需升到 4.0.0 以上 |
| Docker Desktop | CVE-2026-152995（7.3 分） | 增强容器隔离（ECI）在 LinuxKit 后端把 `/dev` 下的敏感 VM 设备节点置为全局可读写；ECI 容器经特权模式或显式设备映射拿到 VM 块设备后，可读写共享 VM 存储，泄露其他容器数据或破坏磁盘。只影响 LinuxKit 后端 4.38.0 至 4.103.0 之前；WSL2 不受影响；前提是启用 ECI 且容器被授予 VM 块设备 | Docker Desktop 4.103.0（2026-12-15，同时把 Engine 升到 v29.10.2） |

runc 这条主要落在 Podman 与 CRI-O 一侧，只跑 Docker 与 containerd 的节点不用因它动。它和 11 月 20 日已报的 crun CVE-2026-133553 是同一类「`tmpcopyup` 期间按路径名二次解析」的问题，只是组件不同，别当成重复编号跳过。核对命令：`runc --version` 应不低于 1.6.1 / 1.5.4 / 1.4.5（按所在分支），升完要重启运行时。

Kata Containers 的两个都只在能起恶意 Pod 的租户模型下有威胁；3.x 用户应优先规划升 4.0.0。

Docker Desktop 只影响 LinuxKit 后端的 ECI，升 4.103.0 之前不要把 ECI 容器设为特权或显式映射 VM 块设备。

**依据**：[GHSA-xvf6-j2xc-68w3](https://github.com/opencontainers/runc/security/advisories/GHSA-xvf6-j2xc-68w3) 、[runc v1.6.1](https://github.com/opencontainers/runc/releases/tag/v1.6.1) 、[GHSA-fgm4-mv68-h344](https://github.com/kata-containers/kata-containers/security/advisories/GHSA-fgm4-mv68-h344) 、[GHSA-7fhf-v3p3-rp56](https://github.com/kata-containers/kata-containers/security/advisories/GHSA-7fhf-v3p3-rp56) 、[NVD CVE-2026-152995](https://nvd.nist.gov/vuln/detail/CVE-2026-152995) 、[Docker Desktop 4.103.0 说明](https://docs.docker.com/desktop/release-notes/#41030)

---
## 三、补丁还没到手的二十二个

到 12 月 20 日 22:00，下面这二十二个镜像要么上游没有修复版本，要么修复版发了但镜像里没有，要么仓库本身已经停更。分四列写，是为了排期时知道在等谁、等什么。

| 镜像 | 卡在哪 | 现在做什么 | 复查节点 |
|------|--------|------------|----------|
| [`openeuler/traffic-server`](https://xuanyuan.cloud/r/openeuler/traffic-server) | 两个 10.0 分，需 10.2.2 / 9.2.17，两个标签都 404 | 自建或等标签；关掉不用的实验插件，前置代理拦截重复 chunked | 10.2.2 / 9.2.17 上架 |
| [`mxxm/llama-cpp-gfx906`](https://xuanyuan.cloud/r/mxxm/llama-cpp-gfx906) | 9.8 分，修复 PR #34105 与 #35110 仍未合并 | 停用或隔离 ggml-rpc-server，只跑本地推理 | PR 合并后重建 |
| [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc) | 六个仓库都没有 4.23.15 / 4.24.11 / 4.25.4 | 先限 389 与 445 来源；AD DC 优先，别继续用 4.23.10 | 任一仓库推 4.23.15 |
| [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr) | CVE-2026-156008 与 CVE-2026-156009 需 24.0.5，最新发行仍 24.0.4 | 关 `/dav/` 与 Website 自定义 PHP，收回网站写权限 | 24.0.5 发行 |
| [`temporalio/auto-setup`](https://xuanyuan.cloud/r/temporalio/auto-setup) | 最高 1.29.7，需 1.31.7 / 1.32.4 / 1.33.0 | 内部 frontend 的 `rpc.httpPort` 置 0 或限源 | 镜像推 1.31.7 以上 |
| [`donlelef/r-shiny-shinytest`](https://xuanyuan.cloud/r/donlelef/r-shiny-shinytest) | 需 shiny 1.16.0，镜像 2022 年 8 月后停更 | 只当测试基座，不在其上跑对外且带 fileInput 的应用 | 镜像重建 |
| [`jupyter/scipy-notebook`](https://xuanyuan.cloud/r/jupyter/scipy-notebook) | 11 个，镜像三年未动仍是 lab-4.0.7 | 容器内升 JupyterLab ≥4.6.7（建议 4.7.0）、Notebook ≥7.6.6 自建；暂不升禁 HTML 查看器与扩展管理器 | 镜像重建 |
| [`sanjayraja600/suitecrm-web`](https://xuanyuan.cloud/r/sanjayraja600/suitecrm-web) | 需 7.15.3 / 8.10.3，该仓只有 7.15.0 | 换官方发行包或自建；收回非必要安全组管理权限 | 镜像重建 |
| [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg) | 5 个，需 9.0.3，镜像 9.0.2，`9.0.3` 标签 404 | 不对不可信上传做转码，锁死 `-vf` 参数与输入尺寸 | 镜像推 9.0.3 |
| [`alpine/sqlite`](https://xuanyuan.cloud/r/alpine/sqlite) | 两个 7.8 分，修复只在主干提交，无发行版 | 不加载不可信数据库文件；等 3.55.x 之后发行 | 上游发布 3.55.x 后 |
| [`mikefarah/yq`](https://xuanyuan.cloud/r/mikefarah/yq) | 4.55.2 未发布，PR #3045 已合并未发版 | 处理不可信输入避开 `-o=lua`，或先把带标签标量转字符串 | 4.55.2 发行 |
| [`hiyouga/llamafactory`](https://xuanyuan.cloud/r/hiyouga/llamafactory) | 7.8 分，美国网络安全和基础设施安全局裁定 No fix available | 只加载可信权重与检查点，容器不挂管理凭据、限制出网 | 上游给修复版 |
| [`pulp/pulp`](https://xuanyuan.cloud/r/pulp/pulp) | 两个，红帽标 Fix deferred，无修复版本 | 收紧 `core.view_domain` 与组管理权限，优选只需 `account_key` 的 Azure 配置 | 公告更新 |
| [`toniblyx/prowler`](https://xuanyuan.cloud/r/toniblyx/prowler) | 7.6 分，PR #12950 已关闭未合并 | 不暴露多租户 API，限制 Lighthouse 端点 | PR 重开并合并 |
| [`gplane/pnpm`](https://xuanyuan.cloud/r/gplane/pnpm) | 需 11.28.5，Hub 没有该标签，`latest` 是 11.26.0 | 自建或换仓；CI 不对不可信 PR 自动执行安装脚本 | 镜像推 11.28.5 |
| [`snowdreamtech/dropbear`](https://xuanyuan.cloud/r/snowdreamtech/dropbear) | 需 2026.95，Hub 最高 2026.91 | SSH 收到堡垒机后，只留 Ed25519 与 RSA 主机密钥 | 镜像推 2026.95 |
| [`gists/lighttpd`](https://xuanyuan.cloud/r/gists/lighttpd) | 上游最新仍 1.4.85，无修复版本 | 停 `mod_webdav`，前置代理拦畸形 `Timeout` 头 | 上游发修复版 |
| [`kamailio/kamailio-ci`](https://xuanyuan.cloud/r/kamailio/kamailio-ci) | 仓库 2021 年归档，需 6.0.9 / 6.1.6 | SIP 不暴露公网或限可信对端；生产用官方发行包 | 建议替换 |
| [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey) | 7.15.1 尚未发布，7.15.0 受影响 | 收紧「调研创建」与 `participantpanel:create`，拒收不可信 LSA 包 | 7.15.1 发布 |
| [`linuxserver/libreoffice`](https://xuanyuan.cloud/r/linuxserver/libreoffice) | 需 26.8.3，六个仓库均无修复标签 | 禁用宏并取消受信签名豁免，不把文档内签名当身份依据 | 仓库推 26.8.3 |
| [`pytorch/torchserve`](https://xuanyuan.cloud/r/pytorch/torchserve) | 上游 2025 年 8 月归档，无修复提交 | 停用并迁移；8080 / 8081 限内网，停用 DenseNet handler | 建议替换 |
| [`dinkydocker/dinky-standalone-server`](https://xuanyuan.cloud/r/dinkydocker/dinky-standalone-server) | 1.2.6 未发布，补丁只在提交 `a5190cb0` | SqlGateway 的 WebSocket 端口不暴露公网 | 1.2.6 发行 |

---

## 四、确认你拉的是哪一份

这一周的标签有四处会给出错误答案，都是按当期公告与 Hub 实测核对出来的。

**第一处，`latest` 不是最新。** `halohub/halo` 的 `latest` 停在 2022 年 11 月，而修复标签 `2.27.2` 11 月 2 日就在 Hub 上；`rocketchat/rocket.chat` 的 `latest` 停在 12 月 3 日，比 9.0.1 还早；`temporalio/auto-setup` 的 `latest` 停在 2026 年 2 月 5 日；`gists/lighttpd` 的 `latest` 是 2024 年 12 月 6 日。这四个都是「标签是浮动标签，指针没动」，按 `latest` 判会得到错误结论，必须写死版本。

**第二处，镜像重建不等于修好。** 同样一次重建，结论可以相反。`mxxm/llama-cpp-gfx906:rocm-727` 在 12 月 19 日 21:29Z 重建、21:34Z 推送，构建时间晚于公告，`upstream.commit` 还是 12 月 19 日 20:04Z 的主分支提交；但修复 PR 仍未合并，它还是受影响。反过来，`freeipa/freeipa-server:almalinux-10` 在 12 月 17 日重建，比 AlmaLinux 仓库提供 `389-ds-base 3.3.0-7.el10_3` 的时间晚约两个半小时，Dockerfile 直接 `dnf install ipa-server`，推断已修。判断依据不是「有没有新摘要」，而是「构建源里有没有修复包」。

**第三处，标签 404 可能只是还没来得及推。** `library/haproxy` 在 12 月 18 日晚看时 `3.3.20`、`3.4.10`、`3.5.1` 都是 404，只有 3.2.29；12 月 19 日 08:57Z 官方仓库把三条线和 `latest` 一次补齐。反过来，`ubuntu/valkey:7.2-24.04` 的 7.2.13 比官方 7.2.17（12 月 9 日发布）晚了十一天还没跟上，这属于发行版线滞后，不是标签错位。两种情况都以「官方公告写明的修复版本」为准，隔一天复查镜像标签列表。

**第四处，修复版本差一级就不算修完。** `langflowai/langflow` 的 1.13.4 修掉了 IBM 7300040 的 30 个，但 7300041 的 CVE-2026-141292、CVE-2026-141278、CVE-2026-141284 要 1.13.5；`library/xwiki` 的 18.4.1 只覆盖到 12 月 17 日那两批，18 日的 154961 要 18.4.2，最终要 18.4.10；`keycloak/keycloak` 的 26.8.2 与 26.8.3 只差一个补丁号，但八个漏洞全在后者；`dcm4che/keycloak` 仍停在 26.8.2。把这些写成「升到最新小版本」不够，必须写出完整版本号。

**第五处，标签号与镜像标注不代表内置的组件版本。** `bitnami/valkey:latest` 内 `APP_VERSION` 是 9.2.2，但它的标签是不可变摘要形式，看名字无法判断；`library/xwiki` 的 `org.opencontainers.image.version` 是 Ubuntu 基础镜像的版本（24.04 / 26.04），不是 XWiki 版本；`jupyterhub/singleuser` 与 `jupyterhub/jupyterhub` 在构建层用未锁定的版本安装 JupyterLab，标签与配置都没有版本；`freeipa/freeipa-server` 的 389-ds-base 版本只在 rpm 数据库里。

四条命令足够确认。

```bash
# 1) 看构建时间与镜像自带的版本标注
docker image inspect <镜像> --format '{{.Created}} {{index .Config.Labels "org.opencontainers.image.version"}}'

# 2) 进容器读组件版本，比标签可靠
docker run --rm --entrypoint sh <镜像> -c 'valkey-server --version | head -1; node -v; php -v | head -1; smbd -V; jupyter lab --version 2>/dev/null'

# 3) 发行版内补的包，直接查 rpm（以 FreeIPA 为例）
docker run --rm --entrypoint rpm freeipa/freeipa-server:almalinux-10 -q 389-ds-base

# 4) 固定到具体摘要，避免浮动标签再次变化
docker pull <镜像>@sha256:<摘要>
```

对 `halohub/halo`（`latest` 停在 2022 年）、`temporalio/auto-setup`（最高 1.29.7）、`sanjayraja600/suitecrm-web`（只有 7.15.0）、`mikefarah/yq`（4.55.1 是最新）这四个，命令只能得出「更新不了」，唯一稳妥的做法是换到能锁版本的仓库或自建。

---

## 五、信源索引

| 产品 | 官方入口 | 备注 |
|------|----------|------|
| Apache Traffic Server | [Apache 公告线程](https://lists.apache.org/thread/cdsdplz88jyroyxxtwsp0c5333tn5xh3) | 39 个一批，19 个达收录线，两个 10.0 分 |
| Keycloak | [26.8.3 发行说明](https://github.com/keycloak/keycloak/releases/tag/26.8.3) | 8 个一次修完，红帽下游 26.4.19 |
| Snipe-IT | [GitHub 安全公告](https://github.com/grokability/snipe-it/security/advisories) | 12 个，v8.8.1 起修，v8.8.6 已上 Hub |
| XWiki | [XWiki 安全公告](https://github.com/xwiki/xwiki-platform/security/advisories) | 六天六批 19 个，扩展单独升 |
| Apache Tomcat | [Tomcat 11 安全页](https://tomcat.apache.org/security-11.html) | 4 个，两条 9.8 / 9.1 为事后补录 |
| PHP | [PHP 安全公告](https://github.com/php/php-src/security/advisories) | 8 个只有 4.0 度量，按线修 |
| SiYuan | [SiYuan 安全公告](https://github.com/siyuan-note/siyuan/security/advisories) | 6 个修在 v3.9.0，上期 Anki 卡包那条仍等 3.9.1 |
| Valkey | [GHSA-p238-8569-w725](https://github.com/advisories/GHSA-p238-8569-w725) | 8 个按六条分支线修 |
| IBM Langflow | [IBM 7300040](https://www.ibm.com/support/pages/node/7300040) | 32 个，分 7300040 / 7300041 两批 |
| MediaWiki | [Wikimedia 公告](https://lists.wikimedia.org/hyperkitty/list/mediawiki-announce@lists.wikimedia.org/thread/A652ML3CXZPCBHG4WWUS5R3OXLAXK4V2/) | 核心 2 个加扩展 8 个 |
| Samba | [Samba 安全公告](https://www.samba.org/samba/security/) | 4.23.15 / 4.24.11 / 4.25.4，六个镜像均无标签 |
| FreeIPA / 389-ds-base | [Red Hat CVE-2026-137554](https://access.redhat.com/security/cve/CVE-2026-137554) | 勘误 12-16 发，AlmaLinux 镜像 12-17 重建（推断已修） |
| Node.js | [12 月公告](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) | 只影响 26.x 与 27 alpha |
| JupyterLab | [JupyterLab 安全公告](https://github.com/jupyterlab/jupyterlab/security/advisories) | 11 个，修 4.6.7 / Notebook 7.6.6 |
| Dolibarr | [NVD CVE-2026-151770](https://nvd.nist.gov/vuln/detail/CVE-2026-151770) | 24.0.3 修 1 个，另 2 个等 24.0.5 |
| HAProxy | [HAProxy 官网](https://www.haproxy.org/) | 12-19 补齐 3.3.20 / 3.4.10 / 3.5.1 |
| Atlassian 之外的其余产品 | 各项目 GitHub 的 security/advisories | 逐节已给到具体编号 |
| CISA 已知被利用漏洞目录 | [已知被利用漏洞目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 本周 1826 升至 1861，新增 35 个里只有 Drupal 有白名单镜像 |

本周覆盖 2026-12-14 22:00 至 2026-12-20 22:00，共 12 份巡检档（12-14 晚档至 12-20 晚档；12-15 09 点档未独立出具、并入 22 点档；12-17 22 点档、12-19 22 点档与 12-20 09 点档无新增）。三处过程需要交代：12 月 19 日 06:41Z 起 NVD 停更，12 月 20 日 09 点档没有新记录，当晚改用 CVE.org 官方仓库 `cvelistV5` 的提交增量兜底，取回 431 个新披露编号、筛出 7 组 34 个；阿里云漏洞库整周仍是纯前端外壳，服务端不输出列表，全程用 NVD 与 GitHub 公告交叉核对；轩辕站 `/r/` 在 12 月 18 日与 20 日抽查时多数跳到人机确认页，镜像页可达性本期未全部实测，链接统一按 `/r/` 路径写，发布前建议抽查。已知被利用漏洞目录从 12 月 11 日的 1826 个条目升到 12 月 18 日的 1861 个条目，期间新增的 35 个里只有 Drupal Core 的 CVE-2026-154269 落在白名单镜像内，`library/drupal` 的 11.5.1、11.4.15、12.0.1 与 `latest` 已于 12 月 18 日推送。

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/container-security-weekly-2026-12-21-security-advisory)

---

**轩辕镜像安全团队**
2026 年 12 月 21 日


