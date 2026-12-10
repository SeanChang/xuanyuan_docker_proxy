# 容器镜像漏洞周报（11.29–12.06）：LiteLLM 10.0 分能读走云密钥，Umami 9.9 分至今没有补丁

![容器镜像漏洞周报（11.29–12.06）：LiteLLM 10.0 分能读走云密钥，Umami 9.9 分至今没有补丁](https://img.xuanyuan.cloud/docker/blog/docker-security/docker-security-1129-1206.webp)

*分类: Docker部署教程 | 标签: 漏洞周报,容器安全,CVE,安全公告,LiteLLM,Umami,Calico,Istio,Langflow,FreeIPA,Samba,Nexus | 发布时间: 2026-12-06 22:22:05*

> 11 月 29 日至 12 月 6 日，与容器镜像相关的高危漏洞 49 组、120 个新增，其中 11 个是 9.0 分及以上的严重（Critical）级别。LiteLLM 企业授权版代理未认证就能读本地文件并把内容发到攻击者指定的地址，读 /proc/self/environ 拿到的就是主密钥与云凭据，NVD 给 10.0 分。Umami 的兼容报表接口把请求里的前缀直接拼进 SQL，9.9 分，上游修复只进了主干，镜像没有可升的版本。Calico 的 FlexVolume 驱动做了大小写折叠，普通命名空间里建一个 Pod 就能拿到节点 root，9.4 分，修复版已上架。FreeIPA 四个提权漏洞红帽至今没发包，Kong Gateway 企业版七个漏洞同日补完。另有 18 个镜像拿不到可用补丁。

**覆盖周期：** 2026-11-29 09:00 至 2026-12-06 22:00（Asia/Shanghai）  
**本周规模：** 49 组、共 120 个新增漏洞，其中 11 个是 9.0 分及以上的严重（Critical）级别，涉及 49 个镜像条目。另有 3 个此前窗口漏收的条目这一周才被发现，单列在正文里，不计入这 120 个  
**评分与级别：** 文中分数为 CVSS 评分，满分 10 分；级别沿用 NVD 口径，9.0 分及以上为严重（Critical），7.0 至 8.9 分为高危（High）。厂商自评与 NVD 不一致时，两边的分数都写出来  
**收录口径：** 只收与 Docker / OCI 镜像直接相关的严重（Critical）与高危（High）级别漏洞，或厂商标注的同等及以上级别。桌面软件、网络设备、固件、CMS 插件不进这份清单

---

## 怎么用这份清单

三步。第一，确认自己在跑哪个仓库、哪个版本标签。第二，在下面的速查表里按仓库名找到它，「处置」那一列就是结论。第三，需要细节就翻到同名小节，那里写了受影响区间、修到哪一版、官方公告在哪。

速查表与正文用同一套排序，都按仓库名的字母顺序。同一产品有多个仓库时，速查表合成一行，正文合成一节。

这一周的形态可以用一句话概括：**上游发版和镜像上架的差距被拉到了最大。**

LiteLLM、Calico、Istio、Nexus Repository 3、PostGIS 这几组，公告出来的当天或第二天修复版就已在 Hub 上，换标签就能解决。Umami、Dolibarr、Papermerge、DB-GPT、Samba 域控这五组，上游连修复版本号都没有。最难受的是第三种：修复版发了，镜像没跟上，`linuxserver/ffmpeg` 的 9.0.3 和 `hugomods/hugo` 的 0.170.0 都属于这一类。

---

## 一、速查表

| 镜像                                                                                             | 本周最高评分与漏洞数    | 处置                                                       |
| ---------------------------------------------------------------------------------------------- | ------------- | -------------------------------------------------------- |
| [`1panel/openclaw`](https://xuanyuan.cloud/r/1panel/openclaw)                                  | 8.8 分，1 个     | 升 2026.10.33 或 2026.11.4 之后；镜像 2026.12.1 已过线             |
| [`apache/nifi`](https://xuanyuan.cloud/r/apache/nifi)                                          | 7.6 分，1 个     | 升 2.13.0；镜像 11-27 已跟上                                    |
| [`apache/unomi`](https://xuanyuan.cloud/r/apache/unomi)                                        | 9.3 分，2 个     | 升 3.1.0 或 4.0.0；该仓库没有 latest 标签，必须改 compose 文件           |
| [`b3log/siyuan`](https://xuanyuan.cloud/r/b3log/siyuan)                                        | 9.0 分，8 个     | 升 v3.8.12；其中 1 个稳定版仍无修复，只能等 3.9.0 正式版                    |
| [`baserow/baserow`](https://xuanyuan.cloud/r/baserow/baserow)                                  | 8.6 分，1 个（补录） | 升 2.3.4；镜像 3.0.0 已修                                      |
| [`calico/node`](https://xuanyuan.cloud/r/calico/node)（另有 calico/cni、calico/pod2daemon-flexvol） | 9.4 分，2 个     | 升 v3.32.4 或 v3.33.1；3.31 线还没有补丁版                         |
| [`dbeaver/cloudbeaver`](https://xuanyuan.cloud/r/dbeaver/cloudbeaver)                          | 7.5 分，1 个     | 升 26.1.3；镜像 26.3.0 已修                                    |
| [`directus/directus`](https://xuanyuan.cloud/r/directus/directus)                              | 8.1 分，2 个     | 升 12.1.0；镜像 12.7.0 已修                                    |
| [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr)（另有 tuxgasy/dolibarr）         | 8.1 分，1 个     | 无已发行修复版本，先关掉 DAV_ALLOW_PUBLIC_DIR                        |
| [`elastic/filebeat`](https://xuanyuan.cloud/r/elastic/filebeat)                                | 7.5 分，1 个     | 升 8.19.26 / 9.5.7，或显式配最大请求体                              |
| [`emby/embyserver`](https://xuanyuan.cloud/r/emby/embyserver)                                  | 8.8 分，1 个     | 升 4.10.2.0，镜像 4.10.3.0 已修                                |
| [`eosphorosai/dbgpt`](https://xuanyuan.cloud/r/eosphorosai/dbgpt)                              | 7.3 分，1 个     | 无修复版本，5670 端口收回内网                                        |
| [`fnsys/dockhand`](https://xuanyuan.cloud/r/fnsys/dockhand)                                    | 8.8 分，2 个     | 升 1.0.50 以上；镜像 v1.0.60 比公告早八天就修好了                        |
| [`forgejoclone/forgejo`](https://xuanyuan.cloud/r/forgejoclone/forgejo)（另有 kleen、nicolabs）     | 7.7 分，1 个     | 升 15.0.12 / 17.0.2；16.x 没有修复版，kleen 已修，clone 仓库停在 16.0.3 |
| [`frappe/erpnext`](https://xuanyuan.cloud/r/frappe/erpnext)                                    | 8.5 分，1 个     | 升 v15.127.1 / v16.60.1；镜像 v15.128.0 与 v16.62.0 已过线       |
| [`freeipa/freeipa-server`](https://xuanyuan.cloud/r/freeipa/freeipa-server)                    | 9.8 分，5 个     | 四个提权漏洞没有修复包，先撤 AD 信任；红帽已出勘误的那个，镜像 12-02 已重建              |
| [`glpi/glpi`](https://xuanyuan.cloud/r/glpi/glpi)                                              | 8.7 分，1 个     | 升 11.0.9 或 12.x；镜像 12.0.2 已修                             |
| [`grafana/grafana`](https://xuanyuan.cloud/r/grafana/grafana)（另有 grafana-enterprise）           | 8.7 分，9 个     | 插件版本是否随镜像升级，无法从标签断言，进面板 Plugins 页核对                      |
| [`graylog/graylog`](https://xuanyuan.cloud/r/graylog/graylog)                                  | 7.2 分，2 个     | 7.1.13 与 7.2.3 已修一个；Data Node 那个仍无修复                     |
| [`hashicorp/consul`](https://xuanyuan.cloud/r/hashicorp/consul)                                | 7.5 分，1 个     | 升 2.1.1；镜像 12-01 已推                                      |
| [`hugomods/hugo`](https://xuanyuan.cloud/r/hugomods/hugo)                                      | 8.7 分，1 个     | 需 0.170.0，该仓库仍停 0.165.0                                  |
| [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc)                      | 7.5 分，2 个     | 两个都无修复版本，389 与 636 端口限在受信网段                              |
| [`istio/pilot`](https://xuanyuan.cloud/r/istio/pilot)（另有 istio/proxyv2）                        | 8.2 分，11 个    | 升 1.29.9 / 1.30.9 / 1.31.5 / 1.32.1；镜像 12-02 已齐          |
| [`jpomdocker/jpom`](https://xuanyuan.cloud/r/jpomdocker/jpom)                                  | 7.3 分，1 个     | 升 2.11.14；镜像 2.11.15 已修                                  |
| [`kong/kong-gateway`](https://xuanyuan.cloud/r/kong/kong-gateway)                       | 8.6 分，7 个                | 升 3.16.0.4 等五个分支；3.12 及更早本轮无补丁                     |
| [`langflowai/langflow`](https://xuanyuan.cloud/r/langflowai/langflow)                   | 9.9 分，13 个               | 升 1.13.1；镜像 1.13.5 已修，1.13.0 及更早全中                 |
| [`library/ghost`](https://xuanyuan.cloud/r/library/ghost)                               | 8.1 分（严重档 9.2 分），4 个     | 升 6.77.0；镜像缺版本标注，进容器或读接口自查                         |
| [`library/kibana`](https://xuanyuan.cloud/r/library/kibana)（另有 elastic/kibana）          | 7.3 分，2 个                | 升 8.19.22 / 9.4.8 / 9.5.5，并收窄 Fleet 权限             |
| [`library/nginx`](https://xuanyuan.cloud/r/library/nginx)                               | 8.1 分（严重档 9.2 分），1 个（补录） | 需 1.31.3 以上，镜像 1.31.10 已修                          |
| [`library/rabbitmq`](https://xuanyuan.cloud/r/library/rabbitmq)                         | 9.1 分，2 个                | 升 4.4.1 或 4.3.8；4.2 与 4.1 线没有社区补丁                  |
| [`library/solr`](https://xuanyuan.cloud/r/library/solr)                                 | 官方 important，1 个         | 升 9.11.0 / 10.1.0；9.10 与 10.0 两个浮动标签仍指旧版           |
| [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg)（另有 jrottenberg）     | 7.2 分，1 个                | 需 9.0.3，Hub 上没有；jrottenberg 的 9.1 已修               |
| [`litellm/litellm`](https://xuanyuan.cloud/r/litellm/litellm)                           | 10.0 分，4 个               | 升 v1.106.5 以上；镜像 v1.108.26 四个全修                    |
| [`machines/filestash`](https://xuanyuan.cloud/r/machines/filestash)                     | 8.1 分，1 个                | 镜像无版本标签，按构建时间推断已修，进容器核一次                           |
| [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey)             | 8.1 分，2 个                | 升 7.10.0；6 系没有回补，另一个至今也无补丁                         |
| [`mcp/kubernetes`](https://xuanyuan.cloud/r/mcp/kubernetes)                             | 7.5 分，1 个                | 镜像只有 3.9.3，换自建并锁 4.0.8 以上                          |
| [`papermerge/papermerge`](https://xuanyuan.cloud/r/papermerge/papermerge)               | 8.8 分，1 个                | 无修复，停在 3.6.0a16，先收 API 令牌签发权限                      |
| [`postgis/postgis`](https://xuanyuan.cloud/r/postgis/postgis)                           | 7.6 分，1 个                | 升 3.7.0；镜像 16-3.7 当日已落地                            |
| [`rancher/fleet-agent`](https://xuanyuan.cloud/r/rancher/fleet-agent)                   | 8.2 分，1 个                | 升 v0.16.4 / v0.15.9 / v0.14.13；该仓库没有 latest，必须写死版本 |
| [`requarks/wiki`](https://xuanyuan.cloud/r/requarks/wiki)                               | 7.1 分，1 个                | 升 3.3.0；镜像 3.8.1 已修                                |
| [`serversideup/proftpd`](https://xuanyuan.cloud/r/serversideup/proftpd)（另有 vipconsult）  | 8.3 分，2 个                | 只在 1.3.10rc6 修，无稳定版补丁，FTP 收回内网                     |
| [`snipe/snipe-it`](https://xuanyuan.cloud/r/snipe/snipe-it)                             | 8.7 分，7 个                | 升 8.8.1；镜像 v8.8.6 已修                               |
| [`sonatype/nexus3`](https://xuanyuan.cloud/r/sonatype/nexus3)                           | 8.7 分，6 个                | 升 3.99.0；镜像 12-01 深夜已上架，3.98.3 只补两个                |
| [`sosedoff/pgweb`](https://xuanyuan.cloud/r/sosedoff/pgweb)                             | 7.3 分，1 个                | 无修复版本，加反代认证或不对外暴露                                  |
| [`sysadminsmedia/homebox`](https://xuanyuan.cloud/r/sysadminsmedia/homebox)             | 8.1 分（严重档 9.2 分），1 个     | 无修复版本，关 OIDC 或要求身份提供方强制验证邮箱                        |
| [`umamisoftware/umami`](https://xuanyuan.cloud/r/umamisoftware/umami)（另有 elestio/umami） | 9.9 分，1 个                | 无修复版本，报表接口收回内网，撤掉公开分享链接                            |
| [`unclecode/crawl4ai`](https://xuanyuan.cloud/r/unclecode/crawl4ai)                     | 7.5 分，1 个                | 升 0.9.6；镜像 0.9.6 已修                                |
| [`uozi/nginx-ui`](https://xuanyuan.cloud/r/uozi/nginx-ui)                               | 7.2 分，1 个                | 升 2.9.2；镜像 v2.9.5 已修                               |
| [`xxxxrt666/gpt-sovits`](https://xuanyuan.cloud/r/xxxxrt666/gpt-sovits) | 9.2 分（高危档 8.1 分），1 个 | 上游未修，9880 端口不要对公网开 |

容器运行时这一周没有新的安全发行。Docker Engine 29.10.1、containerd 2.4.3 与 2.3.8、BuildKit 0.35.1、CRI-O 1.37.5 与 1.36.10、runc 1.6.0 都是既有版本；containerd 那两个补丁版只加了默认拒绝 `AF_ALG` 与 `AF_VSOCK` 的 AppArmor 规则，不含漏洞编号，不单独立项。

---

## 二、逐个镜像

### `1panel/openclaw`

CVE-2026-145077（8.8 分）。经 OpenClaw 工具发起的委托，即使已被工具策略禁止执行与写文件，仍会应用持久化配置变更，而且不走审批。结果是受限 agent 能改配置、打开宿主命令执行，从容器里指挥宿主机。

影响 2026.9.2 至 2026.10.33 之前、2026.11.1 至 2026.11.4 之前。修复版是 2026.10.33 与 2026.11.4。

镜像侧：`1panel/openclaw` 的 2026.12.1（12-03 推送）与 2026.11.13（12-01）都已过线。白名单里另一个 `0penclaw/openclaw`（数字 0 开头，个人仓库）只有一个 `latest` 标签，停在 2026-03-02，属于受影响且没有可升版本，用这个仓库的换回官方。

**依据**：[OpenClaw 安全公告](https://github.com/openclaw/openclaw/security/advisories)

### `apache/nifi`

CVE-2026-107163（7.6 分）。集群节点之间转发请求时用 `X-ProxiedEntitiesChain` 头标识用户，框架自己生成这个头，但不删除客户端带来的大小写变体。后续头规范化时，客户端那份可能盖掉真实身份，已认证用户就能让转发请求以别人的身份执行。

影响 2.0.0 至 2.12.0，单机部署不受影响。修复 2.13.0，镜像 `latest` 与 `2.13.0` 于 11-27 推送，已修。固定在 2.12.0 及更早的集群要动。

**依据**：[NVD CVE-2026-107163](https://nvd.nist.gov/vuln/detail/CVE-2026-107163)

### `apache/unomi`

两个漏洞，9.3 分与 8.8 分。CVE-2026-126628 是 GraphQL 的 WebSocket 升级握手里，`apache/unomi` 版本门槛没生效，未认证客户端只要连到 GraphQL 端点就能建立订阅，读写上下文与事件数据。CVE-2026-126634 是公开上下文端点在做个性化内容评估前虽然过滤了表达式，但没把过滤结果写回请求对象，先前被拒绝的表达式在另一个内容变体被接受时仍会被评估。

修复是 3.1.0 与 4.0.0。关键收敛条件写清楚：CVE-2026-126628 只在启用了 GraphQL 的实例上成立，GraphQL 默认关闭。CVE-2026-126634 与 GraphQL 无关，凡把公开上下文端点给前端埋点用的部署都在范围内。

镜像侧要特别注意，`apache/unomi` 共 39 个标签，**没有 `latest`**。没有「拉最新就等于修好」这个默认动作，必须把 compose 文件里的标签改成 `3.1.0` 或 `4.0.0`。3.0.0 及 2.x、1.5.2 以上的固定标签都还在受影响区间。

**依据**：[Unomi CVE-2026-126628](https://unomi.apache.org/security/cve-2026-CVE-2026-126628.txt)｜[Unomi CVE-2026-126634](https://unomi.apache.org/security/cve-2026-CVE-2026-126634.txt)

### `b3log/siyuan`

八个，最高 9.0 分，全部是「导入别人给的文件」或「在链路上」就能触发，不要求先登录后台。

CVE-2026-145039（9.0 分，CVSS 4.0 给 9.4 分）：资产选择器用 innerHTML 插入未转义的资产文件名，导入带恶意文件名的 `.sy.zip`，打开资产面板即执行脚本，可一路走到 Node API。CVE-2026-145062（8.8 分）：属性面板不转义自定义块属性名，`img onerror` 在内核进程里执行，等于宿主机命令执行。CVE-2026-145038（8.3 分）：加密笔记本的「未使用资产清理」对话框同样不把导入资产名当纯文本。CVE-2026-145078（7.5 分）：事务 WebSocket 推送不过滤命名块属性，`.sy.zip` 里埋 `onmouseover`，别人更新该块时被广播并应用。CVE-2026-145020（7.3 分）：请求 query 加 `://` 就让 `/check-auth` 走明文，链路上的人篡改该页即可拿到工作区访问码。

后三条是 12-06 才落库的：CVE-2026-145556（8.1 分）在 Inbox 停靠栏渲染剪藏条目时不过滤标题、URL、描述，控制网页标题即可执行脚本；CVE-2026-145600（8.0 分）MCP OAuth 回调接受缺 `iss` 但 state 合法的响应，能把授权码与 PKCE 校验串引到攻击者的令牌端点；CVE-2026-145602（7.5 分）会话标题未转义塞进 `aria-label`，桌面端可落到系统命令。

镜像 `v3.8.12`（11-24）修了前五个与后两个，CVE-2026-145556 没有。这个的修复进在 3.9.0-alpha.14，稳定版 3.8.12 仍在受影响区间，要修只能上 3.9.0 线（当前 beta.10）或等正式版。这是本周少数「升到最新稳定版仍然不安全」的例子。

只在本机自用、不导入外部归档的部署几乎无风险。要处理就把导入流程当成执行外部代码来对待。

**依据**：[SiYuan 安全公告](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-43f7-xj5x-mc34)

### `baserow/baserow`（补录）

CVE-2026-19754（8.6 分），9 月 2 日就已发布，监控上线前漏了，这一周因记录重分析才补进来。

`index()` 公式函数把第四个参数当 SQL 模板拼进查询，能改公式字段的低权限用户即可注入。影响 2.2.0 至 2.3.3，2.3.4 起不受影响。镜像 `3.0.0`（12-01）与 `latest`、`2.4.3`（11-14）都已修，`2.3.3` 及更早受影响。

**依据**：[NVD CVE-2026-19754](https://nvd.nist.gov/vuln/detail/CVE-2026-19754)


### `calico/node`

CVE-2026-129109（9.4 分）是这一周最该先处理的一个。Tigera Operator 默认在每个 Linux 节点装一个 FlexVolume 驱动，kubelet 以 root 调用它。驱动从挂载请求的 volume options 里读 Pod UID、名字、命名空间、ServiceAccount，把 Pod UID 直接拼进宿主机路径。这些键本属 kubelet 保留字段，但驱动比对键名时做了大小写折叠：换个拼法就能塞进去，API Server 不认为那是保留键，驱动却认。

后果是容器逃逸到节点 root。带路径穿越的 Pod UID 能让驱动把宿主机目录（含根文件系统）读写挂载进 Pod；调度到控制面节点时能读到集群管理员凭据与证书颁发机构私钥，等于整个集群失守。前提只是「能在未启用 Pod Security Standards restricted 的命名空间建 Pod」，这个门槛比想象中低。

CVE-2026-16789（7.0 分）是同一批的第二个：用 Kubernetes API 作数据存储并启用 Calico IPAM 时，CNI 插件处理 `cni.projectcalico.org/ipAddrs` 注解时先释放「此前记录」的 IP 再分配，而这些「此前记录」来自建 Pod 者能控制的注解。能被释放别人的 IP，造成地址重复与流量劫持。

两个修在 v3.32.4 与 v3.33.1，镜像已上架。3.31 线最新发行仍是 3.31.7（8 月 21 日），早于修复合并，要等下一个补丁版。另外 `calico/pod2daemon-flexvol` 与 `calico/cni` 在 Hub 上没有 3.33 的正式标签，3.32 线齐备。

**依据**：[GHSA-pr25-2m58-c8mp](https://github.com/advisories/GHSA-pr25-2m58-c8mp)

### `dbeaver/cloudbeaver`

CVE-2026-142653（7.5 分）。LDAP 认证提供方没对搜索输入做过滤器转义，未认证攻击者能改写查询语义，绕过管理员配的登录限制或读出目录信息。绕过限制不等于绕过密码校验。

影响 26.1.3 之前的版本，只在启用 LDAP 认证时成立。镜像 `26.3.0`（11-30）与 `latest` 已过线，`26.1.2` 及更早受影响。

**依据**：[NVD CVE-2026-142653](https://nvd.nist.gov/vuln/detail/CVE-2026-142653)

### `directus/directus`

两个。CVE-2026-142071（7.1 分）：断点续传上传端点完成阶段只校验 `id` 的条目级权限，不校验紧邻的 `replace_id`，在 `directus_files` 上有创建与更新权限的已登录用户，把别人的文件编号填进去就能覆盖其内容与元数据。这是前一条 CVE-2026-35412 修复不完整的残留。影响 10.13.0 至 12.0.1，且实例要开启 `TUS_ENABLED`。

CVE-2026-142072（8.1 分，补录）：GraphQL WebSocket 订阅不把客户端 IP、UA、Origin 带进连接的问责上下文，靠 `ip_` 限定的策略在订阅通道上失效。影响 11.0.0 至 12.4.0 之前。

两个修复都在 12.1.0，镜像 `12.7.0` 与 `latest` 已修。钉在 `12.0` 或更早固定标签的实例受影响。

**依据**：[NVD CVE-2026-142071](https://nvd.nist.gov/vuln/detail/CVE-2026-142071)

### `dolibarr/dolibarr`

CVE-2026-142691（8.1 分）。`fileserver.php` 处理 WebDAV 的 MOVE 与 COPY 时没拦 `Destination` 头里的 `%2e%2e` 段，路径能跳出公共目录；公共目录在 `DAV_ALLOW_PUBLIC_DIR` 打开时又允许匿名读写。两步合起来：匿名上传一个文件，再搬到站点任意位置，落成 `.php` 就执行。

影响 8.0.0 至 24.0.4，就是当前最新发行版。**没有已发行修复版本**，PR 于 12-01 才合进主干，24.0.5 还不存在。

现在能做的就是关掉 `DAV_ALLOW_PUBLIC_DIR`，在反向代理或 WAF 上拒绝匿名的 MOVE 与 COPY、拦 `Destination` 里带 `..` 的请求。不需要 WebDAV 的，把 `/dav/` 整段下线。`tuxgasy/dolibarr` 停在 2024-09 的 19.0.2，同样受影响，那个仓库只能换掉。

**依据**：[NVD CVE-2026-142691](https://nvd.nist.gov/vuln/detail/CVE-2026-142691)｜[修复 PR #43743](https://github.com/Dolibarr/dolibarr/pull/43743)

### `elastic/filebeat`

CVE-2026-139907（7.5 分）。`http_endpoint` 输入在配了 HMAC 校验、又没显式限制最大请求体时，对提交内容不做长度约束，构造载荷能把进程内存耗尽。

三个条件同时成立才受影响：开了 HMAC、没限最大请求体、端口对攻击者可达。正因为配了 HMAC，不少部署把它当安全端点直接放公网，这恰好是最危险的组合。

修复 8.19.26 与 9.5.7，`elastic/filebeat` 于 11-23 推送，与发布同日。升不了的显式配 `max_body_bytes`，这是官方给的缓解措施。

**依据**：[Elastic 安全公告](https://discuss.elastic.co/t/392149)

### `emby/embyserver`

CVE-2026-144410（8.8 分）。已认证用户对 `GET /Connect/Exchange` 传空或省略的 `ConnectUserId`：查询取第一条匹配，另一处对空值又跳过 Connect ID 过滤，随后为选中账号建会话、不校验归属。标准安装下第一个创建的账号就是管理员，调用方直接拿到管理员会话，再用后台上传与插件加载在服务进程里执行代码。

对外开放 8096 与 8920、允许普通用户注册的实例风险最高。修复 4.10.2.0（beta 线 4.11.0.9），镜像 `4.10.3.0` 与 `latest` 已修，`4.10.1.0` 受影响。

**依据**：[NVD CVE-2026-144410](https://nvd.nist.gov/vuln/detail/CVE-2026-144410)

### `eosphorosai/dbgpt`

CVE-2026-144916（7.3 分）。`packages/dbgpt-serve` 里连接器的路由没挂鉴权依赖，同目录其他路由都写了 `Depends(check_api_key)`。结果 `/api/v2/serve/connectors` 的增删改查完全开放：不带头就能读别人的连接器（配置里放的是飞书、语雀这类集成的凭据），能删能建，创建时 `user_name` 直接取请求体，谁都能冒充别人建对象。

影响 0.8.3 及以前，上游最新发行就是 v0.8.3（11-17），issue 至今 open，`main` 上只补了另外两个路由的鉴权，这组仍是裸路由。**没有修复版本。**

现在只能防：5670 端口不对公网开，前置反向代理要求认证；不需要第三方集成就停用 connector 组件；已建的连接器逐个核对归属与凭据，必要时轮换令牌。镜像 `latest` 与 `v0.8.3` 同一份，落在区间内。

**依据**：[NVD CVE-2026-144916](https://nvd.nist.gov/vuln/detail/CVE-2026-144916)

### `fnsys/dockhand`

两个，镜像比公告早了八天。CVE-2026-145581（8.8 分）：WebSocket 终端处理没走 `containers:exec` 权限判断，任意环境角色用户对 `/api/containers/{id}/exec` 发起升级并带 `user=root`，直接拿容器内 root shell。CVE-2026-145578（8.0 分）：自更新助手把 Docker 网络名拼进 shell，非管理员能建带注入的网络名，企业版里被授予网络创建权限的用户把它挂到 Dockhand 容器上，等管理员点自更新即以 Docker socket 权限执行。

修复 1.0.50 与 1.0.43，镜像 `v1.0.60` 于 11-28 推送，两个都已在公告公开前修好。这是本周处置最轻松的一组，只要不是在跑 1.0.49 及更早。

**依据**：[GHSA-8mxv-qwjg-g2vc](https://github.com/Finsys/dockhand/security/advisories/GHSA-8mxv-qwjg-g2vc)

### `forgejoclone/forgejo`

CVE-2026-138408（7.7 分）。15.0.12 之前、16.x 全部、17.0.2 之前，已登录用户能在开启邮箱确认时把未验证的次要邮箱设为主邮箱。前端隐藏了按钮，但 `EmailPost` 与 `MakeEmailAddressPrimary` 都不校验激活状态；Forgejo 作为 OpenID Connect 身份提供方时 `email_verified` 取自 `user.IsActive` 而非主邮箱激活状态，于是能签发「已验证」的身份令牌。

后果是跨系统账号接管：下游按已验证邮箱匹配账号的系统（GitLab、Grafana 这一类）会被顶替身份。开放注册或允许外部协作者建号的实例风险最高。

修复 15.0.12 与 17.0.2。**16.x 没有修复版**，16.0.7 是末版，只能升 17.0.2。镜像侧三个仓库结论不同：`kleen/forgejo` 的 `latest` 是 17.0.2、`lts` 是 15.0.12，已修；`forgejoclone/forgejo` 最新停在 16.0.3，仓库里查不到 17.0.2 与 15.0.12 的标签，属于受影响且无修复标签；`nicolabs/forgejo` 停在 2024 年的 7.0.4，按结构化区间不在内，按描述文本算在内，这个分歧已在正式档里写明。

**依据**：[Forgejo 17.0.2 发行说明](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/17.0.2.md)

### `frappe/erpnext`

CVE-2026-145061（8.5 分）。邮件通信端点的授权检查能被「无权发信」的用户满足。已认证低权限用户（含 Website User）可借站点配置的邮件账号发信并伪造发件人，同时取到自己无权访问的附件。对外是钓鱼，用你的域名发；对内是越权读文件。

修复 15 线 15.127.1、16 线 16.60.1。镜像 `v15.128.0` 与 `v16.62.0` 于 12-04 推送，都已过线。

**依据**：[NVD CVE-2026-145061](https://nvd.nist.gov/vuln/detail/CVE-2026-145061)

### `freeipa/freeipa-server`

五个，本周最高分在这里。

前三周报的那批里，最高是 CVE-2026-108122（9.8 分）：关闭 NT hash 生成后写进 `ipaNTHash` 的是可预测的全零值，Samba passdb 后端照单全收，知道用户名就能用 pass-the-hash 免密登录。配套还有 CVE-2026-107934（9.1 分，伪造只差空格的 `admin@REALM` 拿域管理票据）、CVE-2026-90958（9.1 分，SMB 与 NTLM 认证失败不累加锁定计数，可无限爆破）、CVE-2026-109159（8.2 分，只持目录加条目权限就能创建无约束委派服务主体，收割别人的票据授予票据）。四条各自都能把域内普通身份抬到域管理员。

**这四条至今没有已发布修复版本。** 红帽对 RHEL 8、9、10 的包状态全为受影响且无勘误；上游虽打了 `release-4-13-5` 与 `release-4-13-6` 两个标签，但提交说明里没提这几个编号。官方镜像最新仍是 4.13.4。缓解只有配置侧：不开 AD 信任、收紧 389 与 636 与 445 的暴露、收窄能新增目录条目的委派角色、审计带前后空格的 `krbPrincipalName`。

本周新报的 CVE-2026-102498（8.1 分）不一样：VLV 条目的访问控制指令把代理权授予未认证客户端，未认证 LDAP 客户端能借此以内置管理员身份操作，配合另一处已委托权限写入 `cn=Configuration`，配置在重启后加载，等于完整管理员接管。红帽 11-30 已出勘误，`almalinux-9`、`almalinux-10`、`rocky-9` 三个标签 12-02 重建，晚于勘误，据此判定含修复。核对方便：容器内 `rpm -q ipa-server` 应落到 `el9_9.2` 或 `el10_3.2` 及以后。

所以这个镜像现在是「一个已修、四个没修」的状态，别因为 12-02 重建过就认为整组干净了。

**依据**：[Red Hat CVE-2026-108122](https://access.redhat.com/security/cve/CVE-2026-108122)｜[Red Hat CVE-2026-102498](https://access.redhat.com/security/cve/CVE-2026-102498)

### `glpi/glpi`

CVE-2026-139990（CVSS 4.0 为 8.7 分，CVSS 3.1 为 7.5 分）。`front/planning.php` 的可用性检查在未认证状态下把 `begin` 与 `end` 拼进 SQL，配合 `genical` 与 `checkavailability` 可做时间盲注读库。影响 11.0.0 至 11.0.9 之前。

只要 `front/planning.php` 对公网可达就成立，门户型部署通常直接开放。库里是资产、账号、工单与配置。

修复 11.0.9 或 12.x。镜像 `latest` 与 `12.0.2`（11-29）、`11.0.13` 已修，`11.0.8` 到 `11.0.0` 共 9 个标签受影响。`10.0.28` 及更早不在公告区间，但长期不更新的 10.0 分支建议一并升。

**依据**：[GLPI 11.0.9](https://github.com/glpi-project/glpi/releases/tag/11.0.9)｜[CERTFR-2026-AVI-1389](https://www.cert.cyber.gouv.fr/avis/CERTFR-2026-AVI-1389/)

### `grafana/grafana`

九个数据源插件漏洞，最高 8.7 分。CVE-2026-96433（8.7）、CVE-2026-110338（8.2）、CVE-2026-106473、CVE-2026-106480、CVE-2026-106481、CVE-2026-106478（均 7.7）、CVE-2026-106474、CVE-2026-106476、CVE-2026-106477（均 7.1）。

问题出在同一处设计：数据源插件把「用户能否用这个数据源」与「这个数据源的凭据能做什么」混在一起。Snowflake 那条能用 SQL 宏绕过文件传输检查在服务器写文件；Zabbix 那条 Viewer 可借存的凭据对监控主机跑脚本；Azure Data Explorer 那条能改写集群地址把访问令牌送到攻击者主机；Dynatrace、Wavefront、Datadog 三个的资源代理放行了配置端点之外的路径；OpenSearch、Amazon Managed Prometheus、Azure Monitor 托管 Prometheus 三个属同类越权代理。

门槛是「能进面板」而不是「能进服务器」，Viewer 角色就够。修复要求把各插件升到对应版本（Snowflake 1.17.0、Zabbix 6.10.3、Azure Data Explorer 8.0.0 等）。

这里有个判断不能省：`grafana/grafana:13.0.14` 与 `grafana-enterprise` 同版本都晚于插件修复，但**插件是否已随镜像升级无法按镜像标签断言**，必须进面板 Plugins 页看实际版本号。企业版把 Snowflake、Zabbix、Datadog、Dynatrace、Wavefront、Azure Data Explorer 随镜像打包，开源版要自己装才会引入，所以开源用户很可能根本没这九个。

**依据**：[Grafana 安全公告](https://grafana.com/security/security-advisories/)

### `graylog/graylog`

两个，性质完全不同，别当成一个。

CVE-2026-142307（7.1 分）：Data Node 的 `bulk_stop`、`bulk_start`、`bulk_remove` 三个批量接口不做权限校验。任何已登录用户，包括只有 Reader 角色的，都能停掉 OpenSearch 进程或把节点踢出集群。Reader 常被当成看板与值班的默认角色，等于把集群启停交给了只读用户。影响至 7.2.3，就是当前最新发行版，**没有修复版本**，官方安全公告页返回 403，状态按 GitHub 发行标签判定。

CVE-2026-144463（7.2 分）：用户管理接口不校验「管理人是否持有被授予的权限」，持有被委派用户管理权限的人能建出带通配符或管理员角色的账号，提到超级管理员。影响 7.0.13 之前与 7.1.9 之前，**这个已修**，镜像 `7.1.13` 与 `7.2.3` 都在修复线内。

所以升到 7.2.3 只解决第二个。第一个要等上游，在此之前收紧 Reader 角色、把 9000 端口限源、给 Data Node 管理接口加前置鉴权。

**依据**：[NVD CVE-2026-142307](https://nvd.nist.gov/vuln/detail/CVE-2026-142307)｜[NVD CVE-2026-144463](https://nvd.nist.gov/vuln/detail/CVE-2026-144463)

### `hashicorp/consul`

CVE-2026-135265（7.5 分）。server 的 RPC 事务端点收到畸形事务请求可打崩 Consul server；同一端点对部分操作类型也没统一执行访问控制列表授权。

影响社区版与企业版直至 2.1.0，未认证就能触发崩溃，取决于 server 端口是否只在集群网内。修复社区版与企业版都是 2.1.1，企业版另有 1.21.20。镜像 `2.1.1` 于 12-01 推送，`2.1` 与 `latest` 同摘要。

**依据**：[HCSEC-2026-61](https://discuss.hashicorp.com/c/security/48)

### `hugomods/hugo`

CVE-2026-140395（8.7 分）。`_vendor/modules.txt` 的导入路径里塞 `..` 片段，可让 Hugo 把任意目录当模块根，再经读文件或静态挂载把构建机上的密钥、凭据、系统文件发布进生成的站点。影响 0.56.0 至 0.169.x。

这属于供应链侧：只在构建阶段成立，前提是引入了攻击者可控的主题或模块（fork 的主题、接受外部 PR 的主题改动）。官方主题或来自 Go module 的主题不受影响。损失面是 CI 里的环境变量与部署凭据，这类东西一旦被发布到静态站点就基本等于公开。

修复 0.170.0。镜像 `hugomods/hugo` 最近推送 2026-09-01，之后没有更新，仍停 0.165.0，**受影响且 Hub 上没有修复标签**。

同一串还有四个：CVE-2026-50135（0.162.0 修）、CVE-2026-89258（0.165.0 修）、CVE-2026-100692（0.166.0 修）、CVE-2026-109574（0.167.0 修），都是主题与模块边界失守。停在 2026 年上半年的镜像会同时命中多个，直接对齐当前最新版比逐个追更省事。

**依据**：[GHSA-r48v-r4vw-h9v8](https://github.com/gohugoio/hugo/security/advisories/GHSA-r48v-r4vw-h9v8)

### `instantlinux/samba-dc`

两个，都没有修复版本。

CVE-2026-125628（7.5 分）：`ldapsrv_do_call()` 把未认证连接上的扩展响应当成扩展请求读，类型混淆。发一条扩展响应作为首包就能让服务进程退出，并连带踢掉同进程的其他 LDAP 客户端，重复发送会让 LDAP 服务陷入起不来的循环。纯拒绝服务，不需要凭据。上游合并请求仍是 open 状态，samba.org 安全公告页也没收录这个编号。

CVE-2026-135109（7.5 分）：`dcesrv_samr_ChangePasswordUser4` 的资源分配没有上限。服务器在判断口令变更真假之前必须先按当前口令派生密钥，而派生工作量由调用方选择，最高到协议允许值。未登录的攻击者报一个已存在的账号名就能持续打满该进程，目录写入停滞，只要不停就一直持续。

第二条的暴露面比名字看起来宽：Red Hat 明确缺陷既在 AD 域控制器路径也在文件服务器路径（随 `rpcd_lsad` 分发），默认配置即可触达，不是只有域控角色要管。四条白名单 Samba 仓库里，`instantlinux/samba-dc` 默认跑 LDAP 389 与 636，两个全中；`crazymax/samba`、`dockurr/samba`、`elswork/samba` 默认是文件服务，不启 AD DC 的 LDAP，第一个不受影响、第二个仍可能触及。

镜像 `4.23.10` 与 `latest` 都在区间内，没有可升的版本。现在只能把 389 与 636 限在受信网段。

**依据**：[Samba 缺陷 16306](https://bugzilla.samba.org/show_bug.cgi?id=16306)｜[Red Hat CVE-2026-135109](https://access.redhat.com/security/cve/CVE-2026-135109)


### `istio/pilot`

十一个，分三批修复线。这一组最容易误判，因为不是「升到最新」一个动作能解决的。

**第一批，修 1.29.9 / 1.30.6 / 1.31.2。** CVE-2026-144419（7.4 分）：AuthorizationPolicy 的 DENY methods 与 ALLOW notMethods 编译成大小写敏感的 `:method` 匹配器，HTTP/2 请求把方法名改成小写（`post`）即可绕过规则到达工作负载；HTTP/1.1 因编解码器拒收非大写方法而不受影响。CVE-2026-144420（7.7 分）：ambient 模式下租户可控的 ServiceEntry 地址等于 waypoint 集群地址时产生两条匹配，istiod 崩溃循环直到该 ServiceEntry 被删。

**第二批，修 1.30.8 / 1.31.4（1.32.0 起已含）。** CVE-2026-145364（8.2 分）：PeerAuthentication 转换的运算符优先级错误漏掉守卫，工作负载级 PERMISSIVE 带 portLevelMtls STRICT、命名空间无 STRICT、网格级 STRICT 三者同时成立时，ztunnel 在该端口接受明文。CVE-2026-145238（7.7 分）：`istio.io/debug` 资源名解析忽略错误并解引用空指针，形如 `%zz` 的名字经 15012 端口发来即崩。CVE-2026-145240（7.4 分）：TPROXY 把 conntrack 快路径放在重定向之前，复用同一四元组的新连接命中陈旧表项，明文直送应用，绕过 STRICT 双向认证与授权策略。

**第三批，修 1.30.9 / 1.31.5 / 1.32.1。** CVE-2026-145366（8.2 分）：SAN 解析把未映射的 ASN.1 标签当 DNS 身份，配合外部签名方把整段 SAN 复制进叶证书的场景，可伪造出 istiod 认账、TLS 层看不见的身份，跨命名空间取到受保护的私钥乃至网格签名密钥。CVE-2026-145367 与 CVE-2026-145371（均 7.7 分）描述完全相同，是两个公告指向同一修复，挂在 waypoint 上的 DNS ServiceEntry 解析不到端点时解引用空集群。CVE-2026-145368（7.7 分）：对未订阅的资源类型发否定确认即崩，15010 端口无需鉴权。CVE-2026-145370（7.7 分）：远程密钥集与 OpenID 发现响应用无界读取，可耗尽 istiod 内存并因后台刷新器反复重取而反复被终止。CVE-2026-145372（7.7 分）：关闭 Gateway API 支持时对未初始化控制器调方法，给注入的 Pod 加标签或让 Gateway 跨命名空间引用凭据即可打崩 istiod，攻击者收手后崩溃仍持续。

四个能让双向认证或授权策略失效，六个能被单点打崩导致全网格控制面停摆。镜像 `istio/pilot` 与 `istio/proxyv2` 的 1.32.1、1.31.5、1.30.9 于 12-02 推送，distroless 与 debug 变体同日齐备。

判断处置只看一件事：你现在的版本落在哪一批。跑 1.31.4 的要升到 1.31.5 才能覆盖第三批，升到 1.31.2 只解决第一批。

**依据**：[Istio 安全公告](https://istio.io/latest/news/security/)

### `jpomdocker/jpom`

CVE-2026-139856（CVSS 3.1 为 7.3 分，CVSS 4.0 为 5.5 分）。`listPage` 把 `order_field` 直接拼进 SQL，构成注入，公开利用代码已放出。Jpom 存的是节点凭据与部署脚本，拿库往往等于拿节点。

修复 2.11.14，镜像 `2.11.14`（11-15）与 `latest`（即 2.11.15）已修，`2.11.13` 及更早受影响。

**依据**：[Jpom v2.11.14](https://github.com/dromara/Jpom/releases/tag/v2.11.14)

### `kong/kong-gateway`

七个，最高 8.6 分，五个分支同日修补。CVE-2026-125019（8.6 分）Admins API 权限管理不当，被委派的非超管可拿到完整管理接口权限；CVE-2026-125088（8.6 分）工作区管理员借通配作用域改其他工作区管理员；CVE-2026-125089（8.3 分）`graphql-proxy-cache-advanced` 缓存 GraphQL mutation 不转发上游；CVE-2026-125083（7.6 分）`vault-auth` 未转义访问令牌，可读旧版密钥；CVE-2026-125092（7.0 分）路由匹配含 URI 片段，命中放行路由却访问受保护路径；CVE-2026-128967（7.0 分）`ldap-auth` 凭据缓存键不含 TLS 设置，可被中间人利用；CVE-2026-92440（7.0 分）`route_match_calculation=original` 时路由优先级算错，路由级认证插件不执行。

两个管理面提权等于交出网关配置权。开源版 `kong/kong` 不受影响，这一批只打企业版。

修复是 11-30 同日的五个分支补丁：3.16.0.4、3.15.0.10、3.14.0.20、3.13.0.14、3.10.0.22，镜像 05:51 至 05:52 全部推送。92440 在 3.13.0.14 里的修复是把 `original` 配置打成警告，属配置侧收敛。

**3.12 及更早分支本轮没有补丁**，Hub 上 `3.12.0.5` 仍停在 2026-04-15。跑 3.12 的只有跨线升级一条路。

**依据**：[Kong Gateway 变更日志](https://developer.konghq.com/gateway/changelog/)

### `langflowai/langflow`

IBM 作为编号授权机构一次性发出 29 个，其中 13 个落在高危与严重档。

两个 9.9 分：CVE-2026-115550 是进程内沙箱逃逸，抽象语法树过滤器可绕过；CVE-2026-115555 是导入任意 Python 模块时对代码生成缺乏控制。七个 8.8 分：CVE-2026-120069（代码即数据绕过黑名单）、CVE-2026-127065（代码特殊元素未中和）、CVE-2026-122088（表达式求值注入）、CVE-2026-120601（借输入校验缺失以更高权限执行命令）、CVE-2026-128867 与 CVE-2026-128876（MCP 接口的工具调用与工具列表在管理员校验之前实例化执行存储的组件）、CVE-2026-127067（用户与流程存储命名空间冲突，可读写删他人数据）。未认证入口三个：CVE-2026-120068（8.1 分，公共流程构建缺授权检查即可执行代码）、CVE-2026-120078（7.5 分，管理员专属代码执行策略对已存流程未生效）、CVE-2026-115549（7.5 分，输入校验不当导致信息泄露）。CVE-2026-128877（8.5 分）是按请求方给的 Host 头拼内部调用地址，能把认证头与运维密钥发到攻击者主机。

影响 1.0.0 至 1.13.0，统一修复版本 1.13.1，11-04 就上架了。

镜像 `1.13.0` 与 `1.12.7` 受影响，`1.13.1` 已修，`latest` 现为 1.13.5。仓库没有 `1.13` 与 `1.12` 浮动标签，拉次版本号不等于安全，必须写全三位。升级前备份数据库、密钥与上传文件，公告明确写了没有临时缓解措施。

**依据**：[IBM 公告 7297616](https://www.ibm.com/support/pages/node/7297616)

### `library/ghost`

四个。CVE-2026-140406（官方 8.1 分高危，编号授权机构给出的 CVSS 4.0 度量是 9.2 分严重）：暴力破解防护在并发请求下被部分绕过，管理后台或会员入口可达就成立，不需要凭据，波及员工登录、员工二次验证码、会员登录邮件、私有站点访问码。同批 CVE-2026-140396（管理员或导入集成可造出 Owner 角色用户）、CVE-2026-140399（Revue 导入器把进程占满）、CVE-2026-140403（`express-hbs` 渲染含特定异步 helper ID 的页面即卡死站点）。

影响面最大的是 CVE-2026-140406，覆盖 1.0.0-alpha.8 至 6.75.0。修复分两层：6.76.0 覆盖前三个，6.77.0 才覆盖 CVE-2026-140403。所以处置写 6.77.0，不写 6.76.0。

镜像 `library/ghost` 的 `latest` 于 12-01 重建，但配置里没有版本标注，只能按构建时间推断在修复线之上。**这个属于推断，不是核对。** 确认方法：`docker image inspect` 看标签，或读站点 `/ghost/api/admin/site/` 的 `version`。

**依据**：[GHSA-fxxr-gqx3-p253](https://github.com/TryGhost/Ghost/security/advisories/GHSA-fxxr-gqx3-p253)

### `library/kibana`

CVE-2026-118062 与 CVE-2026-118499（均 7.3 分），Fleet 两处相对路径穿越。有 Fleet 下载源管理权限的用户在更新下载源时把穿越载荷塞进属性，管理员随后删除该源时请求被重定向，导致工作空间等资源被误删；第二个同理，先建正常输出再用更新接口替换标识，管理员在界面删除时请求被导向非预期内部端点。

影响 8.0.0 至 8.19.21，9.4.0 至 9.4.7，9.5.0 至 9.5.4。9.0.0 至 9.3.x 不在区间。

需要同时具备 Kibana 账号、Fleet 下载源或输出管理权限，以及管理员执行删除动作，属内部人与社工组合，不是未认证可达。修复 8.19.22 / 9.4.8 / 9.5.5，`library/kibana` 已有 8.19.26 与 9.4.10、9.5.7。升不了的把 Fleet 下载源与输出管理权限从普通运维账号摘掉。

**依据**：[Elastic 公告 392157](https://discuss.elastic.co/t/392157)

### `library/nginx`（补录）

CVE-2026-42533（8.1 分，CVSS 4.0 给 9.2 分严重）。`map` 用正则匹配、且字符串表达式先引用该 map 的捕获变量再引用输出变量时，触发堆缓冲区溢出，worker 重启；关闭地址空间布局随机化或可绕过时能执行代码。纯数据面问题。

影响 0.9.6 至 1.31.2，1.31.3 与 1.30.4 起不受影响。这个 7 月 15 日就已发布，本周因记录重分析才补进清单。

镜像 `library/nginx` 的 `latest` 与 `1.31.10`（11-24、11-25）已修。用 `1.31.2` 及更早固定标签的要动。

**依据**：[NVD CVE-2026-42533](https://nvd.nist.gov/vuln/detail/CVE-2026-42533)

### `library/rabbitmq`

两个都还没有 CVE 编号，分数取自公告的 CVSS 4.0 度量。

第一条 9.1 分（GHSA-cfvg-5q96-8mhm，阿里云 AVD-2026-1976591 是同一缺陷）：管理插件在 `/js/oidc-oauth/token-endpoint/` 上代理 OAuth2 令牌请求，这条路由没实现授权回调，匿名 POST 直接被接受。broker 此时是机密客户端，调用方没给客户端密钥时会把配置里的密钥塞进转发请求，其余参数（含 scope）原样转给身份提供方，于是换回一张签名令牌。这张令牌可调管理接口，也能当 AMQP 的 SASL PLAIN 密码用。验证过程是在 `4.4.0-management` 上匿名 POST 拿到令牌、确认带管理员标签，再建了一个持久管理员。

第二个 7.6 分（GHSA-c22p-g5xq-x5jm）：管理接口缺跨站请求伪造防护，且对 `text/plain` 存在解释冲突，第三方站点可借已登录管理员的会话执行管理动作。

两个都只在启用管理插件、且按官方文档配好 OAuth2 时成立。这是文档推荐的接法，不是配置错误。

修复第一个升 4.4.1 或 4.3.8（均 11-16 发布）。这里有个坑要写清：4.2 线社区支持 2026-07-31 就结束了，上游最后一版是 4.2.9；4.1 线停在 4.1.8；3.13 线更早。公告列出的 4.2.13、4.1.18、3.13.22 没有以社区发行版出现（4.2.13 只走商业渠道）。**停在 4.0、4.1、4.2、3.13 的只能跨线升级。** 镜像 `4.2` 与 `4.1` 的浮动标签 12-04 重建过，仍定格 4.2.9 与 4.1.8，即受影响版本。

临时缓解：删掉 `management.oauth_client_secret`（部分身份提供方登录会中断），或给管理端口加认证反向代理并撤出不可信网络。

**依据**：[GHSA-cfvg-5q96-8mhm](https://github.com/rabbitmq/rabbitmq-server/security/advisories/GHSA-cfvg-5q96-8mhm)｜[RabbitMQ 发行信息](https://www.rabbitmq.com/release-information)

### `library/solr`

CVE-2026-48963，Apache 标 important，NVD 尚无评分，这一条按官方级别入档。

`RuleBasedAuthorizationPlugin` 把几个端点关联到了错误的权限。复制处理器的备份、恢复、删备份、关闭复制四个接口只要只读权限就放行，本应要求更新权限；`/update/extract` 同样只校验只读，只读账号因此能把文档写进索引。

影响 6.0.0 至 9.10.1 以及 10.0.0，修 9.11.0 与 10.1.0。要三个条件同时成立才可利用：启用了规则授权插件、权限表依赖只读预定义权限、存在只有只读而没有更新或集合管理权限的角色。Solr 自带示例的 `security.json` 正是按这个思路写的，实际集群里这种角色不算罕见。

镜像 `latest` 与 `10.1.0`、`9.11.0` 已修。**但 `9.10` 与 `10.0` 两个浮动标签仍指向受影响版本**，拉这两个标签的等于没修。已经按 11-23 那次 9.11.0 升过的部署，本条一并覆盖，不必再升一次。

**依据**：[Apache Solr 安全](https://solr.apache.org/security.html)

### `linuxserver/ffmpeg`

CVE-2026-145314（7.2 分，仅 CVSS 4.0 度量）。MPEG-1 与 MPEG-2 解码器的堆越界写。多核主机命令行默认开着 slice threading，解析扩展数据期间排队的切片作业在首包解码前没被冲刷，带着不匹配的场与帧几何运行，把逆离散余弦变换的输出写到亮度与色度平面之外，字节由输入控制。

处理构造的 MPEG-1 或 MPEG-2 文件即破坏堆内存，先崩后可能利用。接受外部上传并转码的服务是主要暴露面：媒体库转码、用户上传转码、录制转封装。

修复按支线走 6.1.7 / 7.1.6 / 8.0.4 / 8.1.4 / 9.0.3 / 9.1。`linuxserver/ffmpeg` 的 `9.0.2` 与 `latest` **仍在受影响区间**，因为 9.0 线的修复版本是 9.0.3，Hub 上没有这个标签。`jrottenberg/ffmpeg:9.1` 于 11-30 推送，已过线。

这一条是「修复版存在但镜像没跟上」的典型：上游 9.0.3 发了，`linuxserver` 还没重建。要用就换 `jrottenberg`，或者自己构建。

**依据**：[FFmpeg 安全页](https://ffmpeg.org/security.html)

### `litellm/litellm`

四个，最高 10.0 分，是本周分数最高的一个。

CVE-2026-145672（10.0 分）：企业授权版代理存在未认证文件读取。请求 LLM 路由时带 `gcs_path_service_account` 这类回调参数，代理会把它当本地路径读，再把内容发到攻击者指定的地址。常规利用是读 `/proc/self/environ`，取到主密钥、云凭据与数据库口令。受影响 `<1.103.10`、`1.104.x <1.104.8`、`1.105.x <1.105.6`、`1.106.x <1.106.5`，修 1.106.5。

CVE-2026-145676（8.1 分）：`/user/info`、`/user/update`、`/spend/users` 返回未加盐的 SHA-256 口令哈希，把哈希提交到 `/v2/login` 就能登录成对方。`<1.83.0` 受影响，修 1.83.0。

CVE-2026-145673（8.1 分）：`/utils/transform_request` 的请求体黑名单漏了 `vertex_ai_credentials`，已认证用户可借 Vertex 凭据参数读本地文件。编号按分支写到 1.94.3，官方公告写首个修复版 1.95.0，按后者更保守。

CVE-2026-145671（7.7 分）：同一处黑名单漏了 Azure Entra ID 凭据参数，`client_id` 可填环境变量引用，报错信息里带出主密钥。`<1.106.9`、`1.108.x <1.108.6`、`1.109.x <1.109.1` 受影响。

镜像 `v1.108.26` 与 `lts` 同摘要（12-05 21:02），四个全修。`latest` 是独立构建（12-04 22:42），配置里没写版本号，按构建时间推断已含修复，锁 `v1.108.26` 更稳。`serhiimandrykin/litellm` 停在 2025 年 9 月，受影响。

这四个的共同点：都能从外部输入走到本地文件读取或凭据泄露，而 LiteLLM 这类网关本身就存着所有上游模型的密钥。网关一旦失守，跟着丢的是全部下游供应商的凭据。

**依据**：[GHSA-w4c7-34wj-hqm8](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8)

### `machines/filestash`

CVE-2026-142275（8.1 分）。MCP OAuth 流程不校验回调地址。已登录用户被诱导打开构造的授权链接后，授权码能被换成受害者的会话令牌。开了 MCP 服务的实例才成立，需要用户点一次链接，不需要凭据。

修复提交 `a6347229` 于 11-25 加了授权页确认屏。这个仓库不带版本标签，`latest` 构建于 11-30，晚于修复提交，按构建时间推断已含修复。**这个属于推断，不是核对**，建议进容器确认一次再下结论。

**依据**：[NVD CVE-2026-142275](https://nvd.nist.gov/vuln/detail/CVE-2026-142275)

### `martialblog/limesurvey`

两个，都没有干净的升级路径。

CVE-2026-141590（8.1 分）：参与者表还原用 `old_tokens_<调研编号>_%` 模糊匹配拼表名，既不校验表属于哪个调研，也不校验调用者权限。已登录用户在自己有参与者创建权限的调研里提交还原请求、把旧表名写成别人的调研编号，即可整表复制对方参与者数据，拿到姓名、邮箱、自定义属性和仍然有效的参与码，直接代答问卷。影响 6.16.0 及之后、7.10.0 之前。修 7.10.0，**6 系没有回补**，上游最新 6 系标签仍无对应函数。

CVE-2026-142254（7.4 分，CVSS 4.0 给 9.1 分）：口令重置的过期判断用了不计月与年的日期差函数，只在「每月同一时段」返回 0。持有一封旧的、从未用过的重置或邀请邮件的人，在该时段提交旧密钥即可过校验，设定新口令接管账号。公告写「through 7.12.1」，没有给修复版本，**至今无补丁**。

镜像 `latest` 与 `7-apache` 是 7.12.1（11-30），已过 CVE-2026-141590 的修复线，但仍受 CVE-2026-142254 影响；`6-apache` 与 `6-fpm` 停在 6.17.18，两个全中且 6 系没有补丁，只能跨线升到 7.x。

6 系的用户别等 6.x 更新，那个分支的回补已经停了。

**依据**：[NVD CVE-2026-141590](https://nvd.nist.gov/vuln/detail/CVE-2026-141590)｜[PR #5531](https://github.com/LimeSurvey/LimeSurvey/pull/5531)

### `mcp/kubernetes`

CVE-2026-102735（7.5 分）。SSE 传输不校验 Host 头，可被 DNS 重绑定利用，借浏览器把请求打到本机 MCP 服务端口，进而操作集群。需要浏览器做跳板，但不需要凭据。

修复 4.0.8，上游已到 4.2.3。`mcp/kubernetes` 只有 1 个标签，构建自 3.9.3 那次提交，此后没更新。**这个仓库没有可用的修复标签**，处置只能是放弃它，从上游仓库自建并锁 4.0.8 以上。

同一镜像本周还报了 CVE-2026-134817（7.1 分，命令行参数注入，修 4.2.0），同一个攻击面，不重复立项。两个汇合起来看：这个镜像停在 3.9.3，等于同时挂着两个已知的口子。

**依据**：[GHSA-9j3p-gvw3-h8r8](https://github.com/Flux159/mcp-server-kubernetes/security/advisories/GHSA-9j3p-gvw3-h8r8)


### `papermerge/papermerge`

CVE-2026-142278（8.8 分）。`POST /tokens` 允许请求体自选 scope 造接口令牌。普通用户造一枚带 `user.update` 的令牌，再 `PATCH /users/{id}` 把 `is_superuser` 置真，就是一步到位的超级用户提权。

影响 3.6.0a5 至 3.6.0a16，**没有修复版本**，上游没发 a17，Hub 上最新仍是 `3.6.0a16`（2026-01-15）。`latest` 停在 2.x（2023 年 4 月），属另一条大版本线，不在公告区间。

在补丁出来之前，能做的只有把令牌签发接口对普通用户关掉，或者干脆不对外提供这个服务。文档系统里通常存着合同与凭证，8.8 分的超级用户提权值这个谨慎。

**依据**：[NVD CVE-2026-142278](https://nvd.nist.gov/vuln/detail/CVE-2026-142278)

### `postgis/postgis`

CVE-2026-144603（7.6 分）。`rt_raster_generate_new_band` 计算栅格波段缓冲区时没校验乘法溢出。用 `ST_MakeEmptyRaster` 与 `ST_AddBand` 造超大尺寸波段，再用 `ST_Value` 与 `ST_SetValue` 读写越界内存，可打崩后端进程、读到后端堆内存。

只需要一个能调用栅格函数的普通数据库角色，只读账号也能触发，不需要超级用户。这个的可怕之处在于它不要求任何特权。

修复 3.7.0。`postgis/postgis:16-3.7` 于 12-04 当日推送，`16-3.6`（10-26）受影响；`kartoza/postgis` 的 `latest` 已是 19-3.7（11-29）。暂时缓解是撤销业务账号对 `ST_AddBand` 与 `ST_MakeEmptyRaster` 的执行权限。

**依据**：[NVD CVE-2026-144603](https://nvd.nist.gov/vuln/detail/CVE-2026-144603)

### `rancher/fleet-agent`

CVE-2026-104616（8.2 分）。Bundle 的 `downstreamResources` 里列的 Secret 与 ConfigMap 会被 Fleet 从管理集群复制到下游，而 Fleet 不校验发起该 Bundle 的租户是否有权使用这些对象，直接用自己的凭据读出来复制。

文档推荐的多租户配置恰好不给租户该命名空间的 Secret 读权限，运维却常把租户的 Git、Helm、OCI 凭据放在那里。于是一个只能创建 Bundle、GitRepo、HelmOp 的租户，就能把任意 Secret 复制到自己工作负载所在的下游命名空间读走。

影响 v0.16.0 至 v0.16.3（对应 Rancher 2.15，默认安装即受影响）、v0.15.0 至 v0.15.8、v0.14.0 至 v0.14.12（后两个要开启实验性复制开关）、v0.17.0-rc.1。只在多租户安装下成立。

修复 v0.16.4 / v0.15.9 / v0.14.13 / v0.17.0，均 11-20 推送。**`rancher/fleet-agent` 没有 `latest` 标签**，必须写死版本号。升级前先核查下游集群上带 bundle deployment 标签的 Secret，并轮换存放在里面的凭据。`rancher/rancher` 内置 Fleet 控制器，近期标签全是 head 构建，无法按标签断言内含的 Fleet 版本，要按 Rancher 发行说明核对。

**依据**：[GHSA-v78r-6474-h7fm](https://github.com/rancher/fleet/security/advisories/GHSA-v78r-6474-h7fm)

### `requarks/wiki`

CVE-2026-145189（7.1 分）。3.0.0 至 3.3.0 之前，资产接口的目录权限判断对路径大小写敏感。上传或移动资产时改变大小写即可绕过按前缀组写的规则，往被禁止目录写文件，并在保持资产编号与 URL 不变的前提下替换受保护内容，可植入脚本到受信页面。

修复 3.3.0。镜像 `3.8.1` 与 `latest`（12-04 推送）已修，3.2.x 及更早受影响。

**依据**：[NVD CVE-2026-145189](https://nvd.nist.gov/vuln/detail/CVE-2026-145189)

### `serversideup/proftpd`

两个都没有稳定版补丁。

CVE-2026-143862（8.3 分）：`mod_auth.c` 的 `auth_user` 认证判断不当，可远程绕过认证，公开验证代码已流传。三条度量分歧明显（CVSS 3.1 为 8.3、4.0 为 5.5、2 为 7.5），按主评分取高危，处置按保守侧执行。影响 1.3.10rc5 及之前，即目前全部稳定版。只在 1.3.10rc6 修，候选版不算稳定安全版本。

CVE-2026-145555（7.5 分）：登录超时判断可被绕过。未认证攻击者按节奏发 `HOST` 命令在多个名称虚拟主机间切换，每次切换重置登录超时计时器，进程被无限期占住。修复 PR 12-04 才合并，上游最近发行是 11-19，合并后没有新版本。

两个镜像的处境更差：`serversideup/proftpd` 的 `latest` 停在 2025-03-25，是 `FROM ubuntu:24.04` 加 `apt install proftpd-basic`，走发行版 1.3.8 线，两个都在区间内；`vipconsult/proftpd` 停在 2017 年 7 月，标签不带版本号，只能进容器 `proftpd -v` 自查。

匿名登录开启或 21 端口对公网开放的实例风险最高。限源地址的内网部署风险低。

**依据**：[ProFTPD PR #2532](https://github.com/proftpd/proftpd/pull/2532)

### `snipe/snipe-it`

七个落在正文，另有 28 个不足 7.0 分不单列。

12-06 一批 34 个编号，全部是 8.8.0 之前。主分过 7.0 的六个：CVE-2026-145620（8.7 分，上传文件备注编码一次解析两次，有文件权限的用户可在管理员打开图库灯箱时执行脚本）、CVE-2026-145627（8.7 分，自定义 CSS 过滤器可被转义绕过，超级管理员写入的导入语句让所有登录页加载外部样式表并用属性选择器外带跨站请求伪造令牌）、CVE-2026-145617（7.7 分，批量删除未按公司作用域过滤，可删掉别家公司的配件借出记录且不留审计）、CVE-2026-145635（7.7 分，维护记录接口接受 `item_id` 而非 `asset_id`，可挂到别家资产上）、CVE-2026-145637（7.7 分，公司表的父级编号未做作用域校验，可把本公司挂到外部租户下）、CVE-2026-145625（7.4 分，状态标签颜色未校验，低权用户可写 CSS 造成全屏遮罩并强制外链）。

后三个跨租户问题只在开启完整多公司支持时成立。另有一个 CVE-2026-145088（8.1 分）是 12-05 报的：只有 8.8.0 这一个版本受影响，OpenID Connect 的 bearer 令牌解析按用户名做 SQL 查找时用了排序规则折叠匹配，之后没做精确校验，`preferred_username` 为 `admín` 这类重音变体的人可被认证成对应超级管理员。

修复：CVE-2026-145088 升 8.8.1，那批 34 个统一修 8.8.0。镜像 `v8.8.6`（12-04）两条修复线都过了。`grokability/snipe-it` 停 v8.1.2（2025 年 5 月）、`linuxserver/snipe-it` 停 8.0.4（2025 年 4 月），两个都已停更且受影响。

**依据**：[GHSA-f32g-98wf-c63c](https://github.com/grokability/snipe-it/security/advisories/GHSA-f32g-98wf-c63c)

### `sonatype/nexus3`

六个，两个修复版本。CVE-2026-136954（8.7 分）是前一个修复不完整，持许可证创建权限的账号上传构造许可证，命令在许可证校验前就以 Nexus 服务账号执行；CVE-2026-113367（8.6 分）默认角色的能力只用一条过宽权限控制，持能力创建或更新权限即可拿管理员级权限且重启后仍在；CVE-2026-136957（8.2 分）开启 XET 的 HuggingFace 代理仓库不校验下载令牌与内容是否对应；CVE-2026-136955（7.7 分）持任务启动权限可在脚本执行关闭时通过 REST 跑既有脚本任务；CVE-2026-136959（7.7 分）代理的 CocoaPods 包内 git 子模块未按不可信处理，可执行代码；CVE-2026-136952（7.1 分）OCI 清单附带的额外标签不做权限校验。

分组要记清：4 个修在 3.99.0，2 个修在 3.98.0。**3.98.x 只补两个**，其余四个必须上 3.99.0。

镜像 `latest` 与 `3.99.0` 于 12-01 深夜推送，六个全覆盖；`3.98.3` 只含前两个；`3.97.5` 及更早六个全中。构件仓库里存的是构建产物与凭据，这类权限漏洞的价值比一般 web 应用高。

**依据**：[Sonatype 安全公告](https://help.sonatype.com/en/sonatype-nexus-repository-security.html)

### `sosedoff/pgweb`

CVE-2026-138429（CVSS 3.1 为 7.3 分，CVSS 4.0 为 5.5 分）。`pkg/api/routes.go` 的 `RunQuery` 缺认证校验，`/api/query` 可直接执行任意 SQL，公开利用代码已把链路推到命令执行。

pgweb 设计上是「连上就能操作库」的单人工具，没有额外认证又暴露端口即中招。**没有修复版本**，上游最新发行就是受影响的 0.17.0（2025-11-22），厂商被提前联系但无回应。

镜像 `latest` 与 `0.17.0` 同一份，47 个标签无更新版本。处置只有两个：加反向代理认证，或不对外暴露。

**依据**：[VulDB 445253](https://vuldb.com/vuln/445253)

### `sysadminsmedia/homebox`

CVE-2026-144598（8.1 分，CVSS 4.0 给 9.2 分严重）。`UserService.LoginOIDC` 只拿身份提供方返回的邮箱比对本地账号，不检查邮箱是否已验证。攻击者用受害者邮箱在身份提供方自助注册，就能登录为受害者，包括超级管理员，并把账号绑到自己的身份上。

影响 0.22.0-rc.2 至 0.27.1，要开启 OIDC 登录（默认关闭）且身份提供方允许未验证邮箱注册。只开本地账号的实例不受影响。

**没有已发行修复版本**，上游最新发行 v0.27.1（10-23）正是受影响版。镜像 `0.27.1` 与 `latest` 同一份。缓解：关闭 OIDC，或要求身份提供方强制邮箱验证，已开启的逐个核对账号绑定记录。

**依据**：[NVD CVE-2026-144598](https://nvd.nist.gov/vuln/detail/CVE-2026-144598)

### `umamisoftware/umami`

CVE-2026-138445（9.9 分，CVSS 4.0 为 9.4 分）。兼容报表接口把请求里的前缀当占位符名，不加引号就并进 Postgres 的 WHERE 子句；前端校验用透传模式接受任意键与嵌套结构，构造的前缀能闭合原表达式并带入任意 SQL。注入位于表达式内，不堆叠语句即可成立，可读写被请求网站之外的数据：同库的其他站点、用户与账号表。

影响 3.5.0 及以前。前提是持有分享令牌或已登录，但按同一接口的上一个公告，分享令牌可由未认证的接口换取。**若这个前提在 3.5.0 同样成立，公开过分享链接的部署等于未认证可达。** 这一个按「低权限」口径记录，没有替厂商抬高。

**没有已发布的修复版本。** 上游修复提交 11-25 才落地，未进入任何发行版，GitHub 最新发行仍是 v3.5.0（11-12）。

镜像 `umamisoftware/umami` 的 `latest`、`3.5.0`、`3.5`、`3` 四个标签同一份（11-12），受影响，仓库里没有 3.5.1 及以上的标签；`elestio/umami` 的 `v3.5.0` 同样受影响。

本周分数第二高、且完全没有补丁的一个。公开过分享链接的实例，先把报表接口收回内网，再把分享链接撤掉。

**依据**：[VulnCheck 公告](https://www.vulncheck.com/advisories/umami-through-3.5.0-sql-injection-via-reports-api-filter-prefix)

### `unclecode/crawl4ai`

CVE-2026-145589（7.5 分）。镜像内的 brotli 受解码器越界写影响。抓取恶意站点时，对返回带 `Content-Encoding: br` 的构造响应，aiohttp 解码即内存破坏。

`<0.9.6` 受影响，修 0.9.6。镜像 `0.9.6`（11-20，与 `latest` 同摘要）已修；`eunginx/crawl4ai` 的 `latest` 停在 2026-01-09，早于 0.9.6 近十个月，标签不带版本号，按区间判断受影响。

**依据**：[GHSA-phmg-6873-j3gj](https://github.com/unclecode/crawl4ai/security/advisories/GHSA-phmg-6873-j3gj)

### `uozi/nginx-ui`

CVE-2026-144962（7.2 分）。2.4.1 至 2.9.1，配置校验的指令黑名单可被绕过，把被禁指令放在含 `#;` 的 token 之后即可混入。有配置写权限的已认证用户可加载 njs 或 perl 模块，在 nginx worker 里执行代码。

修复 2.9.2。镜像 `v2.9.5` 与 `2.9.5`、`v2.9.4`、`2.9.4` 已修，`v2.9.1`（10-22）受影响。

**依据**：[NVD CVE-2026-144962](https://nvd.nist.gov/vuln/detail/CVE-2026-144962)

### `xxxxrt666/gpt-sovits`

CVE-2026-140281（CVSS 4.0 为 9.2 分严重，CVSS 3.1 为 8.1 分高危）。`api.py` 的 `/set_model` 接口把模型路径直接交给反序列化加载，攻击者让服务器读到自己可控的 pickle 文件即可在服务进程内执行代码，容器内完全可控。

暴露面要说清：镜像默认入口是 WebUI（9874），`api.py` 要自己起并把 9880 放出去才会暴露该接口。只跑 WebUI 的部署不受影响。判断方法：启动命令是否包含 `api.py`、有没有映射 9880、反向代理有没有把它挂到公网。

**上游未修。** 主分支截至 11-30 的源码仍是危险的反序列化写法，镜像最新标签构建于 2026-06-17，同样受影响。缓解只有一条路：不把接口端口对公网开，必须开放时加反向代理认证。

**依据**：[VulnCheck 公告](https://www.vulncheck.com/advisories/gpt-sovits-through-20250606v2pro-unsafe-deserialization-via-api-py-set-model)

---

## 三、补丁还没到手的十八个

到 12 月 6 日 22:00，下面这些镜像要么上游没有修复版本，要么修复版发了但镜像里没有。分两类写，是为了排期时知道在等谁。

| 镜像 | 卡在哪 | 现在做什么 | 复查节点 |
|------|--------|------------|----------|
| [`umamisoftware/umami`](https://xuanyuan.cloud/r/umamisoftware/umami) | 9.9 分的那个无修复版本，修复只进主干 | 报表接口收回内网，撤掉公开分享链接 | 3.5.1 上架 |
| [`freeipa/freeipa-server`](https://xuanyuan.cloud/r/freeipa/freeipa-server) | 四个提权漏洞红帽无勘误 | 不开 AD 信任，收紧 389 与 636 与 445 | RHSA 发布 |
| [`xxxxrt666/gpt-sovits`](https://xuanyuan.cloud/r/xxxxrt666/gpt-sovits) | 上游未修，镜像停在 2026-06 | 9880 端口不对外，或加反代认证 | 上游发版 |
| [`library/rabbitmq`](https://xuanyuan.cloud/r/library/rabbitmq) | 4.2 与 4.1 线无社区补丁，4.2.13 只走商业渠道 | 升 4.3.8 或 4.4.1，或删掉客户端密钥配置 | 跨线升级 |
| [`martialblog/limesurvey`](https://xuanyuan.cloud/r/martialblog/limesurvey) | 6 系无回补；CVE-2026-142254 至今无补丁 | 6 系跨线升 7.12.1，失效历史重置与邀请链接 | 7.13 发行 |
| [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr) | 修复只进主干，24.0.5 未发 | 关 DAV_ALLOW_PUBLIC_DIR，拦匿名 MOVE 与 COPY | 24.0.5 发布 |
| [`eosphorosai/dbgpt`](https://xuanyuan.cloud/r/eosphorosai/dbgpt) | 连接器路由无鉴权，上游 issue 未合 | 5670 端口收回内网，停用 connector 组件 | issue 合并 |
| [`papermerge/papermerge`](https://xuanyuan.cloud/r/papermerge/papermerge) | 无修复，停在 3.6.0a16 | 令牌签发接口对普通用户关闭 | a17 发布 |
| [`sysadminsmedia/homebox`](https://xuanyuan.cloud/r/sysadminsmedia/homebox) | 无修复，v0.27.1 即受影响版 | 关 OIDC，或要求身份提供方强制验邮箱 | 0.28 发布 |
| [`instantlinux/samba-dc`](https://xuanyuan.cloud/r/instantlinux/samba-dc) | 两个都无修复版本 | 389 与 636 限受信网段，开登录失败锁定 | Samba 安全页收录 |
| [`sosedoff/pgweb`](https://xuanyuan.cloud/r/sosedoff/pgweb) | 厂商无回应，0.17.0 即受影响版 | 加反代认证，或不对外暴露 | 上游回应 |
| [`serversideup/proftpd`](https://xuanyuan.cloud/r/serversideup/proftpd) | 只在 1.3.10rc6 修，无稳定版 | FTP 收回内网，关闭匿名，改只读 SFTP | 1.3.9g 发行 |
| [`mcp/kubernetes`](https://xuanyuan.cloud/r/mcp/kubernetes) | 镜像只有 3.9.3，上游已到 4.2.3 | 换自建镜像并锁 4.0.8 以上 | 无，建议替换 |
| [`hugomods/hugo`](https://xuanyuan.cloud/r/hugomods/hugo) | 需 0.170.0，仓库停 0.165.0 | 构建前审 themes 与 vendor 目录，CI 不留长期凭据 | 镜像重建 |
| [`linuxserver/ffmpeg`](https://xuanyuan.cloud/r/linuxserver/ffmpeg) | 9.0.3 已发布，Hub 无此标签 | 换 `jrottenberg/ffmpeg:9.1` 或自建 | linuxserver 重建 |
| [`b3log/siyuan`](https://xuanyuan.cloud/r/b3log/siyuan) | CVE-2026-145556 只修在 3.9.0 预发布版 | 不导入外部归档，导入前解压检查文件名 | 3.9.0 正式版 |
| [`graylog/graylog`](https://xuanyuan.cloud/r/graylog/graylog) | Data Node 批量接口那个无修复 | 收紧 Reader 角色，9000 端口限源 | 7.2.4 发布 |
| [`kong/kong-gateway`](https://xuanyuan.cloud/r/kong/kong-gateway) | 3.12 及更早分支本轮无补丁 | 升 3.13.0.14 以上，管理接口不暴露公网 | 3.12 分支补丁 |

---

## 四、确认你拉的是哪一份

这一周有三处「标签还在、内容已经变了」的情况：`library/rabbitmq` 的 `4.2` 与 `4.1` 浮动标签 12-04 重建，仍定格在受影响的 4.2.9 与 4.1.8；`library/solr` 12-05 整批重建 12 个标签，`latest` 仍指 10.1.0；`apache/unomi` 与 `rancher/fleet-agent` 根本没有 `latest`，写 `latest` 的 compose 文件直接拉不到。

三条命令能确认。

```bash
# 1) 看构建时间与版本标注
docker image inspect <镜像> --format '{{.Created}} {{index .Config.Labels "org.opencontainers.image.version"}}'

# 2) 进容器看实际组件版本，比标签可靠
docker run --rm --entrypoint sh <镜像> -c 'ghost --version 2>/dev/null; ffmpeg -version | head -1; proftpd -v; rpm -q ipa-server'

# 3) 固定到具体摘要
docker pull <镜像>@sha256:<摘要>
```

对 `library/ghost`、`machines/filestash`、`grafana/grafana` 这三个，标签和时间都不足以判定，必须走第二条命令。

---


## 五、信源索引

| 产品 | 官方入口 | 备注 |
|------|----------|------|
| LiteLLM | [GHSA-w4c7-34wj-hqm8](https://github.com/BerriAI/litellm/security/advisories/GHSA-w4c7-34wj-hqm8) | 10.0 分的那个是企业授权版代理，开源版不受影响 |
| Calico | [GHSA-pr25-2m58-c8mp](https://github.com/advisories/GHSA-pr25-2m58-c8mp) | 3.31 线尚无补丁版，3.32 线齐备 |
| Umami | [VulnCheck 公告](https://www.vulncheck.com/advisories/umami-through-3.5.0-sql-injection-via-reports-api-filter-prefix) | 无已发布修复版本 |
| FreeIPA | [Red Hat CVE-2026-108122](https://access.redhat.com/security/cve/CVE-2026-108122) | 四个提权漏洞无勘误，CVE-2026-102498 已出勘误 |
| Istio | [Istio 安全公告](https://istio.io/latest/news/security/) | 三批修复线，按版本对号 |
| Langflow | [IBM 公告 7297616](https://www.ibm.com/support/pages/node/7297616) | 29 个编号同一条公告 |
| Kong Gateway | [变更日志](https://developer.konghq.com/gateway/changelog/) | 五分支同日补丁，3.12 及更早无 |
| Sonatype Nexus | [Sonatype 安全](https://help.sonatype.com/en/sonatype-nexus-repository-security.html) | 3.98.3 只补两个，其余要 3.99.0 |
| Samba | [缺陷 16306](https://bugzilla.samba.org/show_bug.cgi?id=16306) | CVE-2026-135109 的暴露面含文件服务器路径 |
| ProFTPD | [PR #2532](https://github.com/proftpd/proftpd/pull/2532) | 修复已合，未发版 |
| FFmpeg | [FFmpeg 安全页](https://ffmpeg.org/security.html) | 9.0 线修在 9.0.3，Hub 无此标签 |
| Apache Solr | [Solr 安全](https://solr.apache.org/security.html) | 浮动标签 9.10 与 10.0 仍指旧版 |
| CISA 已知被利用漏洞目录 | [已知被利用漏洞目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 本周 1810 升至 1814，新增四个均无对应镜像 |
| 其余 | 各项目 GitHub 的 security/advisories | 逐节链接已给到具体编号 |

本周覆盖 2026-11-29 09:00 至 2026-12-06 22:00，共 15 份巡检档（12-04 上午档未出具，当晚 22 点档回退覆盖约 24.7 小时，无漏扫区间；12-06 22 点档无新增条目）。

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/container-security-weekly-2026-12-06-security-advisory)

---

**轩辕镜像安全团队**
2026 年 12 月 6 日


