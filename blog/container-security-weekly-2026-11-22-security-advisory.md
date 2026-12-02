# 容器镜像漏洞周报（11.16–11.22）：PHP 修掉 7 个 9.2 分漏洞，Tomcat 9.8 分漏洞还没有补丁

![容器镜像漏洞周报（11.16–11.22）：PHP 修掉 7 个 9.2 分漏洞，Tomcat 9.8 分漏洞还没有补丁](https://img.xuanyuan.cloud/docker/blog/docker-security-1.webp)

*分类: Docker部署教程 | 标签: 漏洞周报,容器安全,CVE,安全公告,PHP,Tomcat,nginx,GitLab,AI推理,Kubernetes | 发布时间: 2026-11-22 19:32:48*

> 11 月 16 日至 22 日，与容器镜像相关的高危漏洞共 42 组、159 个，其中 23 个是严重（Critical）级别，涉及 44 个镜像与 3 个容器运行时。PHP 在 19 日一次修掉 11 个，其中 7 个评分 9.2，多数出在会话处理这块；Tomcat 的集群加密漏洞评分 9.8，三个修复版至今标着「尚未发布」；MONAI Label 的未认证路径穿越同样 9.8 分，官方在修复版本一栏写的是 None。NocoDB 一次披露 21 个，ERPNext 18 个，SiYuan 11 个，Ruby 7 个。全文按镜像名排列：一张速查表给出 44 个镜像本周的最高评分和现在该拉的版本，再逐个镜像交代受影响区间、修复版本和官方依据。十二个镜像截至发稿拿不到可用补丁。

**覆盖周期：** 2026-11-16 09:00 至 2026-11-22 09:00（Asia/Shanghai）  
**本周规模：** 42 组漏洞、共 159 个，其中 23 个是严重（Critical）级别，涉及 44 个镜像与 3 个容器运行时  
**评分与级别：** 文中分数为 CVSS 评分，满分 10 分；级别沿用 NVD 口径，9.0 分及以上为严重（Critical），7.0 至 8.9 分为高危（High）。  
**收录口径：** 只收与 Docker / OCI 镜像直接相关的严重（Critical）与高危（High）级别漏洞，或厂商标注的同等及以上级别。桌面软件、网络设备、固件、CMS 插件不进这份清单。

---

## 怎么用这份清单

三步。第一，确认自己在跑哪个仓库、哪个 tag（不是 `latest` 就记下版本号）。第二，在下面的速查表里按仓库名找到它，「处置」那一列就是结论。第三，需要细节就往下翻到同名小节，那里写了受影响区间、修到哪一版、官方公告在哪。

速查表和后面的正文用同一套排序，都按仓库名的字母顺序，所以翻到表里第几行，正文就在第几个小节。文中编号统一写成完整的 CVE 形式，方便和扫描器的输出对上。

这一周的形状可以用一句话说清：**能修的都已经修了，修不了的拖了很久。** nginx、PHP、Ruby、Gitea、GitLab、Atlassian 都在七天内发了安全版本，镜像跟进得也快；另一头，Tomcat 的三个修复版 Apache 自己标着「尚未发布」（not yet released），MONAI Label 的修复版本（Patched versions）一栏写的是 None，LiteLLM 已经进了美国 CISA 的已知被利用漏洞目录（KEV），官方却仍写着修复版本「待定」。四十多组里，真正需要今晚动手的是那十二个补丁还没到手的。

---

## 一、速查表

| 镜像                                                                                              | 本周最高评分与漏洞数 | 处置                                  |
| ----------------------------------------------------------------------------------------------- | ---------- | ----------------------------------- |
| [`1panel/maxkb`](https://xuanyuan.cloud/r/1panel/maxkb)                                         | 7.3 分，1 个  | 升 v2.10.10-lts，镜像已在线上               |
| [`adminneoorg/adminneo`](https://xuanyuan.cloud/r/adminneoorg/adminneo)                         | 8.8 分，6 个  | 升 5.9.1，镜像 11-16 已对齐                |
| [`atlassian/bamboo`](https://xuanyuan.cloud/r/atlassian/bamboo)                                 | 8.9 分，7 个  | 升 13.0.1 / 12.1.13 / 10.2.26        |
| [`atlassian/confluence`](https://xuanyuan.cloud/r/atlassian/confluence)                         | 8.7 分，1 个  | 升 11.0.1 / 10.2.20 / 9.2.27         |
| [`atlassian/fisheye`](https://xuanyuan.cloud/r/atlassian/fisheye)                               | 7.7 分，2 个  | 升 4.9.16                            |
| [`atlassian/jira-core`](https://xuanyuan.cloud/r/atlassian/jira-core)                           | 8.4 分，2 个  | 升 10.3.27 / 11.3.13                 |
| [`atlassian/jira-servicemanagement`](https://xuanyuan.cloud/r/atlassian/jira-servicemanagement) | 8.7 分，1 个  | 升 10.3.27 / 11.3.13                 |
| [`atlassian/jira-software`](https://xuanyuan.cloud/r/atlassian/jira-software)                   | 8.7 分，5 个  | 升 11.3.13 / 10.3.27；9.x 线升 9.12.40  |
| [`b3log/siyuan`](https://xuanyuan.cloud/r/b3log/siyuan)                                         | 9.6 分，11 个 | 升 v3.8.11，修复版本 v3.8.10              |
| [`dimaskiddo/llama.cpp`](https://xuanyuan.cloud/r/dimaskiddo/llama.cpp)                         | 8.5 分，1 个  | 用 b12556 之后重建，现有 tag 全在修复前          |
| [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr)                               | 8.8 分，3 个  | 24.0.3 未推上 Hub，暂留 24.0.2 并收口        |
| [`etherpad/etherpad`](https://xuanyuan.cloud/r/etherpad/etherpad)                               | 9.8 分，1 个  | 升 3.3.3 以上，镜像 3.3.19                |
| [`flowiseai/flowise`](https://xuanyuan.cloud/r/flowiseai/flowise)                               | 8.2 分，2 个  | 无补丁，下线或隔离                           |
| [`fnsys/dockhand`](https://xuanyuan.cloud/r/fnsys/dockhand)                                     | 8.8 分，3 个  | 升 v1.0.58                           |
| [`frappe/erpnext`](https://xuanyuan.cloud/r/frappe/erpnext)                                     | 8.5 分，18 个 | 升 v15.125.0 / v16.60.0              |
| [`gitea/gitea`](https://xuanyuan.cloud/r/gitea/gitea)                                           | 8.8 分，10 个 | 升 28.4.0                            |
| [`gitlab/gitlab-ce`](https://xuanyuan.cloud/r/gitlab/gitlab-ce)                                 | 8.1 分，4 个  | 升 19.5.6 / 19.4.8 / 19.3.9          |
| [`gitlab/gitlab-ee`](https://xuanyuan.cloud/r/gitlab/gitlab-ee)                                 | 8.1 分，4 个  | 同上                                  |
| [`gogs/gogs`](https://xuanyuan.cloud/r/gogs/gogs)                                               | 7.1 分，1 个  | 无补丁，分支保护靠人工兜底                       |
| [`library/eclipse-mosquitto`](https://xuanyuan.cloud/r/library/eclipse-mosquitto)               | 9.8 分，1 个  | 升 2.1.4-alpine                      |
| [`library/eclipse-temurin`](https://xuanyuan.cloud/r/library/eclipse-temurin)                   | 8.1 分，5 个  | 镜像未跟上，等发版或自补                        |
| [`library/mysql`](https://xuanyuan.cloud/r/library/mysql)                                       | 9.1 分，5 个  | 镜像未跟上，收 3306 并清高权账号                 |
| [`library/nginx`](https://xuanyuan.cloud/r/library/nginx)                                       | 8.1 分，3 个  | 升 1.31.9 / 1.30.7                   |
| [`library/openjdk`](https://xuanyuan.cloud/r/library/openjdk)                                   | 8.1 分，5 个  | 无新 tag，等发行方出补丁                      |
| [`library/php`](https://xuanyuan.cloud/r/library/php)                                           | 9.2 分，11 个 | 升 8.4.28 / 8.3.37 / 8.2.36 / 8.5.13 |
| [`library/postfixadmin`](https://xuanyuan.cloud/r/library/postfixadmin)                         | 8.1 分，1 个  | 升 4.0.7，镜像 20 日才推                   |
| [`library/ruby`](https://xuanyuan.cloud/r/library/ruby)                                         | 7.4 分，7 个  | 升 4.0.10 / 3.4.13 / 3.3.14          |
| [`library/tomcat`](https://xuanyuan.cloud/r/library/tomcat)                                     | 9.8 分，1 个  | 无补丁，集群加密切回 TLS 1.2                  |
| [`library/traefik`](https://xuanyuan.cloud/r/library/traefik)                                   | 7.5 分，1 个  | 升 v3.7.19，2.x 线升 2.11.61            |
| [`library/xwiki`](https://xuanyuan.cloud/r/library/xwiki)                                       | 8.8 分，1 个  | 升 18.2.0 以上，镜像 18.9.0               |
| [`librechat/librechat`](https://xuanyuan.cloud/r/librechat/librechat)                           | 8.1 分，2 个  | 升 v0.8.9                            |
| [`linuxserver/bazarr`](https://xuanyuan.cloud/r/linuxserver/bazarr)                             | 9.4 分，1 个  | 稳定线未修，别暴露到公网                        |
| [`litellm/litellm`](https://xuanyuan.cloud/r/litellm/litellm)                                   | 8.8 分，1 个  | 已进 KEV，无补丁，期限 12-02                 |
| [`lmsysorg/sglang`](https://xuanyuan.cloud/r/lmsysorg/sglang)                                   | 7.5 分，1 个  | 无稳定发行，网关加鉴权                         |
| [`nocodb/nocodb`](https://xuanyuan.cloud/r/nocodb/nocodb)                                       | 9.6 分，21 个 | 升 2026.10.1 以上，`latest` 已是修复后的版本    |
| [`pihole/pihole`](https://xuanyuan.cloud/r/pihole/pihole)                                       | 9.2 分，3 个  | 升 2026.11.0，含 FTL 6.7               |
| [`pretix/standalone`](https://xuanyuan.cloud/r/pretix/standalone)                               | 8.9 分，2 个  | 升 2026.9.3 / 2026.8.4 / 2026.7.6    |
| [`projectmonai/monailabel`](https://xuanyuan.cloud/r/projectmonai/monailabel)                   | 9.8 分，1 个  | 无补丁，开鉴权并用非特权用户跑                     |
| [`rclone/rclone`](https://xuanyuan.cloud/r/rclone/rclone)                                       | 8.1 分，1 个  | 1.76.0 属于修复版本，边界待复核                 |
| [`staphb/samtools`](https://xuanyuan.cloud/r/staphb/samtools)                                   | 8.8 分，5 个  | 升 1.24                              |
| [`surrealdb/surrealdb`](https://xuanyuan.cloud/r/surrealdb/surrealdb)                           | 9.8 分，7 个  | 升 v4.0.1，3.x 无回补                    |
| [`vikunja/vikunja`](https://xuanyuan.cloud/r/vikunja/vikunja)                                   | 8.1 分，3 个  | 升 2.8.0                             |
| [`vllm/vllm-openai`](https://xuanyuan.cloud/r/vllm/vllm-openai)                                 | 7.5 分，2 个  | 升 v0.33.0                           |
| [`zoneminderhq/zoneminder`](https://xuanyuan.cloud/r/zoneminderhq/zoneminder)                   | 9.9 分，1 个  | 升 1.38.4 以上，镜像 1.38.6               |

容器运行时没有独立应用镜像，按发行包或引擎自带组件升级，明细在第二节末尾。

---

## 二、逐个镜像

### `1panel/maxkb`

影响全部 2.x 的默认配置。工具的「初始化参数」校验规则存在 `props_info.rules[].validator` 里，是原始 JS 字符串，表单渲染时直接 `eval()`。默认最低权限的 USER 角色就能写进去，使用者一打开 Debug 页就触发，连参数都不用提交，CVE-2026-129998（7.3 分）。

修 v2.10.7-lts，镜像 v2.10.10-lts 已在其上。这条 10 月 16 日就公告了，CVE 这周才落进 NVD，属于镜像早修好、编号补录。

**依据**：[NVD CVE-2026-129998](https://nvd.nist.gov/vuln/detail/CVE-2026-129998)

### `adminneoorg/adminneo`

5.9.1 之前的驱动与登录链路有六个可串接的缺陷。CVE-2026-130366（8.1 分）ClickHouse 驱动绕过 `openPasswordless()`，设了 `defaultPasswordHash` 的无密码账号能用任意密码登录；CVE-2026-130380（8.1 分）sqlsrv 驱动在用户名为空时回落到 Windows 集成认证，任何非空密码即以 PHP 进程身份登入；CVE-2026-130382（8.8 分）`neo_permanent` 那个加密密码 cookie 可以直接跳过 TOTP；CVE-2026-130361（8.8 分）ClickHouse 的 `db` GET 参数未编码，可注入 HTTP 查询参数；CVE-2026-130375（7.2 分）SQLite 的 `file:` URI 能写出 `.php`，认证后即可远程执行代码（RCE）；CVE-2026-130374（7.5 分）`IN` / `NOT IN` 搜索值可注入。

修 5.9.1。镜像 11-16 16:06Z 推送，`latest` 同步。定级有一处分歧：CVE-2026-130366 与 CVE-2026-130380 的 CVSS v4.0 给出 9.2，官方 GHSA 与 v3.1 都是 8.1，按官方口径记为高危级别。

**依据**：[NVD CVE-2026-130366](https://nvd.nist.gov/vuln/detail/CVE-2026-130366)｜[GHSA-h9x9-p972-28q9](https://github.com/advisories/GHSA-h9x9-p972-28q9)｜[5.9.1 发布](https://github.com/adminneo-org/adminneo/releases/tag/v5.9.1)

### `atlassian/bamboo`

七个。CVE-2026-21600（8.9 分）是安全配置缺陷，这批最高分；CVE-2026-21594 / 21598（均 8.7）是未认证路径遍历读文件；CVE-2026-21596（7.7 分）SSTI、CVE-2026-21595（7.6 分）授权不当、CVE-2026-21599（7.5 分）路径遍历、CVE-2026-21591（7.4 分）提权。

修 13.0.1 / 12.1.13 / 10.2.26，三个 tag 都已核实存在。另外提一句，白名单里的 `atlassian/bamboo-server` 在 Hub 上 2024 年 2 月就停更了，官方现在用的是 `atlassian/bamboo`，两者不要混。

**依据**：[Atlassian 2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748)｜[NVD CVE-2026-21600](https://nvd.nist.gov/vuln/detail/CVE-2026-21600)

### `atlassian/confluence`

一个，但排在这个批次前面。CVE-2026-21605（8.7 分）经 `CssServlet` 未认证读取 `/WEB-INF/web.xml`，那个文件里通常有数据库口令和内部端点，读到之后就不是"信息泄露"这个量级了。

修 11.0.1 / 10.2.20 / 9.2.27。

**依据**：[Atlassian 2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748)｜[NVD CVE-2026-21605](https://nvd.nist.gov/vuln/detail/CVE-2026-21605)

### `atlassian/fisheye`

CVE-2026-21592（7.7 分）路径遍历，CVE-2026-21593（7.7 分）在 Fisheye/Crucible 侧是命令注入。修 4.9.16。

**依据**：[Atlassian 2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748)｜[NVD CVE-2026-21593](https://nvd.nist.gov/vuln/detail/CVE-2026-21593)

### `atlassian/jira-core`

两条都是存储型跨站脚本（XSS），CVE-2026-21603（8.4 分）与 CVE-2026-21602（7.4 分）。修 10.3.27 / 11.3.13。

**依据**：[Atlassian 2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748)｜[NVD CVE-2026-21603](https://nvd.nist.gov/vuln/detail/CVE-2026-21603)

### `atlassian/jira-servicemanagement`

CVE-2026-21601（8.7 分），未认证即可冒充他人。修 10.3.27 / 11.3.13。

**依据**：[Atlassian 2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748)｜[NVD CVE-2026-21601](https://nvd.nist.gov/vuln/detail/CVE-2026-21601)

### `atlassian/jira-software`

五个。CVE-2026-21590 / 21606 / 21607 都是 8.7 的未认证路径遍历，加 21602、21603 两条 XSS。修法按 CVE 分两条线：21590 修在 9.12.40 / 10.3.26 / 11.3.12，其余修在 10.3.27 / 11.3.13。也就是说停在 9.x 的实例只能补到 21590，其余四个要上 10.3.27。

**依据**：[Atlassian 2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748)｜[NVD CVE-2026-21590](https://nvd.nist.gov/vuln/detail/CVE-2026-21590)

### `b3log/siyuan`

两批共 11 个，正好把属性视图和资源接口各掀了一遍。

18 日那批六个集中在属性视图渲染：列名 `col.ts` 未转义（CVE-2026-130678，9.0 分）、`genAVValueHTML()` 的资源 `src`（CVE-2026-130679，9.0 分）、画廊与看板复选框列名（CVE-2026-130680，9.6 分）、`renderAVAttribute()` 面板标题（CVE-2026-130681，9.0 分，这条是 CVE-2026-44670 修得不完整）、表格 caption 写入 IAL 未净化（CVE-2026-130682，9.6 分）；另有 CVE-2026-130683（8.2 分）`IsSensitivePath` 漏了 `.zshenv`、`.bash_profile`、`~/.local`，管理员可经 `/api/file/copyFile` 读这些文件。

22 日那批五个全是越权读：`/history/*path` 信任 `X-Forwarded-For`（CVE-2026-134249）；`serveAssets` 按相对名匹配、不校验发布态（CVE-2026-134245）；`/api/asset/getDocAssets` 与 `getAssetContentByPath` 没套发布过滤（CVE-2026-134247）；`/api/block/getDOMText` 不校验图片引用权限（CVE-2026-134246）；`copyStdMarkdown` 解析脚注不校验密码，Reader 能直接读出密码保护或隐藏文档的正文。最后这条在原始巡检档里的编号与同批 CVE-2026-134245–CVE-2026-134249 的连续序列对不上，本文不引用该编号，核验请以官方通告为准。

修 v3.8.10，`latest` 是 v3.8.11。`v3.8.12-alpha.1`、`v3.9.0-alpha.1` 是预发布，不算修复版本。官方攻击链的终点是桌面端 Node 权限执行，服务端部署下就是同实例跨用户脚本执行。多人共享或开了发布服务的实例，风险高一个量级。

**依据**：[SiYuan 安全公告](https://github.com/siyuan-note/siyuan/security/advisories)｜[NVD CVE-2026-130680](https://nvd.nist.gov/vuln/detail/CVE-2026-130680)

### `dimaskiddo/llama.cpp`

CVE-2026-133710（8.5 分）在 GGUF 的 hrm_text 加载器：层因子按 2^32 回绕绕过 block 数校验，`load_arch_tensors()` 越界写 `model.layers`。修 b12556。

这个镜像的特殊之处是没法用版本号判断。它最后的构建停在 10 月 9 日，在修复之前，而内部构建号没披露，按时间只能判定落在受影响区间。要用就用 b12556 之后自己重建，别指望某个现成 tag。

**依据**：[NVD CVE-2026-133710](https://nvd.nist.gov/vuln/detail/CVE-2026-133710)


### `dolibarr/dolibarr`

三个，修复边界各不相同，这是最容易踩的空。CVE-2026-130847（8.6 分）Users REST 的 `put()` 不校验目标账号层级，有改用户权限的人可以重置 SuperAdmin 口令再登录，修 24.0.2；CVE-2026-133476（8.8 分）Universal Search 只剥离一层表名前缀，MariaDB/MySQL 的 `schema.alias.column` 三级限定让 `dolibarr.u.pass_crypted` 绕过黑名单进 WHERE，低权账号就能读出密码哈希与 `api_key`，修 24.0.3；CVE-2026-130848（8.8 分）模板导入代码注入，官方标注受影响至 24.0.3 且当前无修复版本。

问题在镜像。上游 24.0.3 在 11 月 11 日就发了，Hub 上这个 tag 到 22 日仍返回 404，24 分支停在 24.0.2（11-14 构建）。所以你现在升不到 24.0.3，只能先留 24.0.2 收口，等 tag。

**依据**：[NVD CVE-2026-133476](https://nvd.nist.gov/vuln/detail/CVE-2026-133476)｜[Dolibarr 安全公告](https://github.com/Dolibarr/dolibarr/security/advisories)

### `etherpad/etherpad`

CVE-2026-114516（9.8 分），未认证路径穿越。`/static/*` 的插件静态资源处理器先做 POSIX 路径校验，再做反斜杠转正斜杠的转换，编码过的 `..` 段就绕过了 containment 检查；`expressPreSession` 让这条路径不需要凭据。读文件之后可以链到管理员接管和 RCE。

影响 1.8.14 到 3.3.2，修 3.3.3，镜像已经到 3.3.19。同样是 9.8，这条只要不是钉死在旧 tag 上，其实不用做什么。

**依据**：[NVD CVE-2026-114516](https://nvd.nist.gov/vuln/detail/CVE-2026-114516)

### `flowiseai/flowise`

两条，都已经没法靠升级解决。CVE-2026-130796（8.2 分）`GET /api/v1/public-chatflows/:id` 不校验归属，未认证就能读到 `mcpServerConfig` 里的 MCP bearer token，再调 `POST /api/v1/mcp/:chatflowId` 绕过 API key 消耗属主的模型配额，CISA 的 SSVC 标了 automatable yes；CVE-2026-130615（7.1 分）`checkDenyList()` 的 DNS 校验没固定解析结果，用 DNS 重绑定让无头 Chromium 访问内网和云元数据。

项目官网 sunset 页显示 2026 年 7 月 29 日起代码冻结，公告没给 patched version，Hub 上最新就是 3.1.4。处置只有下线、隔离、把泄漏的 token 轮换掉，然后迁移。

**依据**：[NVD CVE-2026-130796](https://nvd.nist.gov/vuln/detail/CVE-2026-130796)｜[NVD CVE-2026-130615](https://nvd.nist.gov/vuln/detail/CVE-2026-130615)

### `fnsys/dockhand`

三个都能直接拿到管理员或 RCE。CVE-2026-134452（8.8 分）把 stack secret 并进 `docker compose` 的环境且不过滤 `PATH`，`stacks:edit` 用户改一下 PATH 指向恶意同名二进制，部署时执行；CVE-2026-134451（8.1 分）`settings:edit` 非管理员可以改 OIDC 的 `adminClaim` 指向自己的组，下次登录成管理员；CVE-2026-134448（8.1 分）`envPath` 没校验，能指向 `/etc/shadow` 或 SSH 私钥，经 `/api/stacks/[name]/env/raw` 读写。修 1.0.57。

镜像 v1.0.58 已修，但这个仓库的 2400 多个 tag 全是 commit 命名，版本号没法读，只有 `latest` 能用来判断。

**依据**：[NVD CVE-2026-134452](https://nvd.nist.gov/vuln/detail/CVE-2026-134452)

### `frappe/erpnext`

18 个，两条版本线，修复上限不一样，先看清楚自己在哪条线上。

19 日先来一个 CVE-2026-130787（7.7 分），财务报表端点缺授权，跨公司读税务与支付数据，修 16.35.0 / 15.121.3。22 日补了 17 个，几乎全是「记录级 User Permission 缺失，低权限或 portal 用户能跨公司读数据」。

这批里最该先看 CVE-2026-134372（7.7 分）：销售与采购模块的 SQL 注入，请求值先校验后又能被覆盖直入 SQL，含无角色 portal 用户在内的任意已认证者都能提取会话数据、接管管理员。它修在 15.121.6 / 16.37.0，比其他 16 个都早，官方也认为它最急。

其余按授权类排：全局端点与报表（CVE-2026-134433，8.5 分）、CRM/Support 通信（CVE-2026-134429，8.5 分）、Payment Request（CVE-2026-134389，8.5 分）、跨模块子表行（CVE-2026-134436）、Item 主数据含成本价（CVE-2026-134428）、私有电子发票文件（CVE-2026-134411）、银行流水文件（CVE-2026-134417）、客户与供应商门户列表含估值毛利（CVE-2026-134404）、打印与门户视图（CVE-2026-134399）、Manufacturing 全站替换 BOM（CVE-2026-134393）、税费行（CVE-2026-134418）、取消库存预留（CVE-2026-134434）、改银行清算日期破坏对账（CVE-2026-134435）、Stock 导入端点（CVE-2026-134432，7.1 分）。Framework 侧两条：CVE-2026-134370（7.7 分）附件处理路径穿越任意文件读，CVE-2026-134371 的 SMS 设置 `get_contact_number` 存在越权访问（IDOR）缺陷，泄露任意联系人号码。

这批的修复上限是 15.124.2 / 16.53.0。镜像 `v15.125.0` / `v16.60.0` 都高于修复版本。`latest` 和 `develop` 是开发分支（11-16 的构建），不要拿它当依据。

**依据**：[Frappe 安全公告](https://github.com/frappe/frappe/security/advisories)｜[NVD CVE-2026-134372](https://nvd.nist.gov/vuln/detail/CVE-2026-134372)

### `gitea/gitea`

28.4.0，十个高危级别。发布在 11 月 15 日 19:39Z（北京时间 16 日凌晨），NVD 收录时状态还是 Deferred，级别按官方 GHSA 与博客口径入档。

CVE-2026-125423（8.5 分）的链条最干净：用 auto-init 建仓库时，初始化完成前仍然接受 push，初始提交会建在已有内容之上。有建仓权限的用户在这个窗口推一棵带符号链接的树，写 README 时跟着链接走，覆盖服务器上的 git hook，然后以 Gitea 的系统用户执行命令。不需要管理员，只需要能建仓库。

CVE-2026-123006（8.8 分）是另一类。仪表盘的 `GET /repo/search` 把每条仓库的内部 commit status 对象返回了，而自 28.0.0 起这个对象含仓库所有者的完整用户记录。任何登录用户都能读到「有 commit status 且对其可见」的仓库所有者的密码哈希、盐和邮箱。

CVE-2026-123638（8.5 分）是防护措施自己失效：分支保护的 Protected file patterns 按 git 打印的文件名匹配，含双引号、反斜杠或控制字符的名字会被 git 加上引号，于是永远匹配不上规则。有写权限的人直接 push 或合并 PR 就能改写受保护路径下的文件；如果被保护的是 workflow 目录，那就是在自托管 runner 上执行任意 Actions。

剩下六个：CVE-2026-123065（8.5 分）编辑 Release 时按表单标识删附件，知道 UUID 就能删实例上任意附件；CVE-2026-126338（8.5 分）回复评审评论时接受属于另一条 PR 的 review ID，能把不可读仓库的 diff 上下文抄进自己的评论；CVE-2026-120729（8.5 分）悬停 issue 引用时把响应片段当 HTML 插入，可存储型 XSS；CVE-2026-118535（7.3 分）仓库转移后 workflow 源登记未撤销，新所有者改写的 workflow 仍在原所有者仓库里跑、继续用原所有者的 Actions secrets；CVE-2026-123002（8.2 分）登录、密码重置、带 `X-Gitea-OTP` 头的 Basic 认证都不限制错误 TOTP 次数，已知密码就能穷举六位验证码；CVE-2026-123009（7.7 分）fork 后失去 base 仓库权限的用户仍能读到当前代码；CVE-2026-118389（8.1 分）RubyGems 仓库接受含换行符的 gem 元数据，可伪造索引条目，这条官方在 28.3.0 就修了。

`latest` 与 28.4.0 指向同一个镜像摘要（digest）。同批还有 8 个中危（Medium）、2 个低危（Low）级别，一并升上去就行。

**依据**：[Gitea 28.4.0 发布说明](https://blog.gitea.com/release-of-28.4.0/)｜[NVD CVE-2026-125423](https://nvd.nist.gov/vuln/detail/CVE-2026-125423)

### `gitlab/gitlab-ce`

17 日的补丁批次，四个高危级别。CVE-2026-105739 在 wiki 页面、CVE-2026-108153 在 Error Tracking 页面，都是清理不当导致的存储型跨站脚本（XSS），作用域 Changed，能连带影响会话和跨站请求伪造（CSRF）令牌；任何登录用户往 wiki 写点东西就能触发，门槛很低。CVE-2026-18241 是流水线作业授权的竞态条件，越权拿到受保护的 CI/CD 变量，这条比那两条 XSS 重，CI 变量里通常放着镜像仓库和云厂商凭据。CVE-2026-97187 是 workspaces 授权不当，经 GitLab agent for Kubernetes 读到所连集群里其他命名空间的 Secret。

修 19.5.6 / 19.4.8 / 19.3.9。CE 侧镜像 16 日 23:41Z 起推送，比 NVD 收录还早。

**依据**：[GitLab 19.5.6 补丁批次](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-6-released/)｜[NVD CVE-2026-18241](https://nvd.nist.gov/vuln/detail/CVE-2026-18241)

### `gitlab/gitlab-ee`

内容与社区版（CE）完全一致，同样四个高危级别，修复版本为 19.5.6 / 19.4.8 / 19.3.9。EE 镜像同步推送，不单独列条目。

**依据**：[GitLab 19.5.6 补丁批次](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-6-released/)

### `gogs/gogs`

CVE-2026-133113（7.1 分），合并 PR 不检查分支保护，`PullRequest.Merge` 还省略了 hook 环境变量。只有写权限的协作者就能把未经审查的提交推进「仅白名单可推送」的分支。

影响 `<= 0.14.4`，也就是当前全部发行版。官方没有 patched version，`edge` 是滚动构建，不能当修复版。补丁没来之前，分支保护这件事只能靠代码评审和推送权限人工兜住。

**依据**：[NVD CVE-2026-133113](https://nvd.nist.gov/vuln/detail/CVE-2026-133113)｜[Gogs 安全公告](https://github.com/gogs/gogs/security/advisories)

### `library/eclipse-mosquitto`

CVE-2026-110486（9.8 分），影响 2.1.0 到 2.1.2，而且只在 `protocol websockets` 监听器上成立。`net__read_ws()` 对零长度载荷帧返回的是封帧字节数（4 字节 masking key），却没有写进缓冲区，`packet__read_single()` 把它当载荷长度用，读指针越过未初始化堆区，越界写。官方说可致 RCE，最低限度能稳定打崩 broker。

2.0.x 不受影响。修 2.1.3 起。注意 2.1 线只发 `-alpine` 形式的 tag，没有裸 `2.1.4`，写 compose 时别照旧习惯写。镜像的 `2.1.4-alpine` 和 `latest` 镜像摘要相同，已经修好。

**依据**：[GHSA-6j8m-r32v-4h38](https://github.com/advisories/GHSA-6j8m-r32v-4h38)｜[NVD CVE-2026-110486](https://nvd.nist.gov/vuln/detail/CVE-2026-110486)

### `library/eclipse-temurin`

属于 Oracle 10 月 CSPU 的 Java 那五个，明细见下面的 `library/openjdk`，两边是同一组 CVE。

`eclipse-temurin` 的 `latest` 还是 21.0.13_9 / 27.0.1.0，正好在受影响版本上，没有可用的修复 tag。18 日 `amazoncorretto` 落了 8u514 / 11.0.33.1.1 的新构建，但官方没说这两个构建是否覆盖这批 CSPU，所以不能替你下这个结论。

**依据**：[Oracle 安全公告](https://www.oracle.com/security-alerts/)｜[NVD CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938)

### `library/mysql`

2026 年 11 月的 Oracle 关键补丁更新（CSPU）五个：CVE-2026-114952（严重级别，9.1 分，Client programs，未认证）其余四个都是 7.x 分，CVE-2026-114949 复制、CVE-2026-114950 优化器、CVE-2026-114951 日志、CVE-2026-127428 GIS，攻击向量都是 PR:H。

受影响 8.4.0–8.4.13、9.7.0–9.7.4、26.10。到 22 日，`library/mysql` 最新还是 8.4.13 / 9.7.4，两个都在区间内，8.4.14 / 9.7.5 的 tag 不存在。补丁只在 MOS 里，公开渠道拿不到镜像。

这周能做的只有收敛：3306 不对外，清掉不必要的高权限账号。

**依据**：[Oracle 2026-11 CSPU](https://www.oracle.com/security-alerts/)｜[NVD CVE-2026-114952](https://nvd.nist.gov/vuln/detail/CVE-2026-114952)

### `library/nginx`

1.31.9 和 1.30.7，三个高危级别全是 8.1 分。CVE-2026-123007 在 HTTP/2 的流量控制窗口上，整数溢出导致堆溢出，即便开启了地址空间布局随机化（ASLR）也能执行代码，影响 1.9.5 到 1.31.8，AVD 首页当天首位就是它，标了「已有概念验证代码」（PoC）；CVE-2026-113425 是 mail proxy 的释放后重用；CVE-2026-118899 是 TLSv1.3 下读请求体死循环。

同批还有三个官方定性为 medium 的（CVE-2026-121810 / CVE-2026-123633 / CVE-2026-123634），CVSS 都是 8.1，升上去一并解决。`latest`、`mainline`、`1.31` 已经和 1.31.9 镜像摘要相同，`stable` 对应 1.30.7，浮动标签直接拉就行。

**依据**：[nginx 安全公告](https://nginx.org/en/security_advisories.html)｜[NVD CVE-2026-123007](https://nvd.nist.gov/vuln/detail/CVE-2026-123007)

### `library/openjdk`

Oracle 10 月关键补丁更新（CSPU）的 Java 部分，五个高危级别，官方给这批起了代号叫 Java4Shell。最高是 CVE-2026-114938（8.1 分，Compiler，Base64 解码 RCE），其余 CVE-2026-114940（7.4 JSSE）、CVE-2026-114939（7.4 JGSS）、CVE-2026-114941（7.0 Compiler）、CVE-2026-114942（7.0 Libraries）。受影响版本包括 8u511b33、11.0.33.0.3、17.0.21.0.3、21.0.13.0.3、25.0.5.0.3、27.0.1.0.3。

`library/openjdk` 没有新 tag。CVE-2026-114939 官方注明不适用于只运行可信代码的服务器部署，纯内部 RPC 的服务可以往后排；其余四个没有这个豁免。

**依据**：[Oracle 安全公告](https://www.oracle.com/security-alerts/)｜[NVD CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938)

### `library/php`

11 个，其中 7 个严重级别全是 9.2 分，另有 4 个高危级别。受影响 8.2.x（< 8.2.36）、8.3.x（< 8.3.37）、8.4.x（< 8.4.28）、8.5.0–8.5.12。

这七个不该当成七个独立问题看，其中五个指向同一个子系统：会话。CVE-2026-115560 是序列化器不一致导致反序列化，CVE-2026-126714 是会话文件被部分覆盖后对象注入，CVE-2026-129481 是关闭过程中断引发的释放后使用（UAF），CVE-2026-129496 是时区缓存的 UAF。剩下两条只在 8.5 成立：CVE-2026-129474 的魔术方法回溯 UAF，CVE-2026-129182 的 fatal backtrace 关闭后回填 UAF。一个子系统同时出五个洞，问题就不在某一处漏检，而在会话对并发和异常路径的假设整体失效了。

另外两条更直接。CVE-2026-129289 在 PHP-FPM：不读请求体，网关与 FPM 之间的解析分歧就能拼出 FastCGI 请求走私，终点是 RCE。这条不需要应用层存在任何缺陷，只要前面挂了一层会重写请求的代理。四个高危级别里，CVE-2026-129291（8.8 分）是 FPM epoll 的 UAF，做本地提权；CVE-2026-128064（8.2 分）是 HTTPS 降级成明文；CVE-2026-128090（7.7 分）是 PHAR 签名算法降级绕过，应用如果还在收外部 PHAR，这条比那几条 9.2 更现实；CVE-2026-127960（8.7 分）是折叠头造成的拒绝服务（DoS）。

修 8.2.36 / 8.3.37 / 8.4.28 / 8.5.13，四个官方镜像在十个小时内陆续重建完毕：8.4.28 在 19 日 15:22Z 推送，8.3.37 是 16:02Z，8.2.36 是 18:57Z，8.5.13 到 20 日 00:57Z 才落地。

`latest` 在 20 日切到了 8.6.0。那是同日发布的特性版本，官方公告没把它列进受影响范围，changelog 里也没收这批会话修复，两边对不上，所以别把它当补丁版本用。

PHP 很少被直接部署，`glpi`、`zammad`、`moodlehq`、`nextcloud/aio-apache`、`serversideup/php` 这些应用镜像自己不带 PHP，全靠基础镜像传。基础镜像不重建，业务镜像就一直是旧的那一份，改 `composer.lock` 没有意义。

**依据**：[PHP 安全发布](https://www.php.net/security/)｜[NVD CVE-2026-129289](https://nvd.nist.gov/vuln/detail/CVE-2026-129289)

### `library/postfixadmin`

CVE-2026-127178（8.1 分），别名列表的存储型 XSS，修 4.0.7。

这条的过程值得记一笔：19 日核的时候官方镜像还是 4.0.6，20 日 22:11Z 才把 `4.0.7-fpm`、`4.0.7-fpm-alpine`、`apache`、`latest` 一起推上去。按 4.0.6 部署的重新拉一次，别以为改个 tag 名就行，镜像比公告晚了两天。

**依据**：[NVD CVE-2026-127178](https://nvd.nist.gov/vuln/detail/CVE-2026-127178)

### `library/ruby`

官方 18 日的公告《multiple vulnerabilities in Regexp and String case conversion》一共列了 7 个漏洞，明确写了掌握可触发 RCE 的 PoC。目前只有 CVE-2026-132825 分配了编号（7.4 分，ISO-8859-1 / Windows-1252 等编码下大小写转换越界写一个字节），其余六个 GHSA 还没有 CVE 和独立分数：正则编译 double free、大小写转换整数溢出、越界读、`Regexp#to_s` 堆溢出等。七个一起修，版本是 4.0.10 / 3.4.13 / 3.3.14。

受影响：3.3.13 及更早、3.4.0–3.4.12、4.0.0–4.0.9；已经 EOL 的 3.2 及更早没有修复版。镜像在 19 日 00:21Z 按 official-images 的 security 变更重建过，浮动标签指向同一份镜像摘要。Ruby 和 PHP 一样是解释器本体的问题，`Gemfile.lock` 改了没用。


**依据**：[Ruby 安全公告](https://www.ruby-lang.org/en/news/)｜[NVD CVE-2026-132825](https://nvd.nist.gov/vuln/detail/CVE-2026-132825)

### `library/tomcat`

CVE-2026-133325（严重级别，9.8 分）。问题在 TLS 预共享密钥（PSK）遇上 TLS 1.3：服务端不校验证书型实体身份（CWE-322），Tomcat 侧也没有额外的成员身份绑定，于是「持有 PSK」被弱化成「能完成握手」。未认证节点可以加入集群，接触节点间的会话复制通道，接下来是会话窃取或伪造。

受影响 11.0.28–11.0.29、10.1.62、9.0.124。修复版本 11.0.30 / 10.1.63 / 9.0.125 在 Apache 的三张安全页上都写着「尚未发布」（not yet released），NVD 的描述保留着「发布后生效」（when released）。`library/tomcat` 的 `latest` 是 11.0.29，10.1.62 和 9.0.124 也都在，三个修复 tag 全是 404。**这种情况不能按「升到最新 tag」判已修复。**

触发要三个条件同时成立：开了 Clustering、集群用 TLS-PSK 且协商到 TLS 1.3、能访问 Receiver 端口。单实例、没开集群的默认部署完全不受影响，风险集中在多副本会话复制的有状态部署。

这周只有配置这条路：把集群加密切回 TLS 1.2，把 Receiver 端口从宿主和公网摘掉，或者改成无状态会话。9.0 线尤其要注意，9.0.124 就是当前最新发行，再往前没有版本了。

CISA 的 SSVC 标 exploitation none，没进 KEV，没有在野确认。分数 9.8 来自 CISA-ADP，NVD 状态还是 Awaiting Analysis。

**依据**：[Apache Tomcat security-11](https://tomcat.apache.org/security-11.html)｜[NVD CVE-2026-133325](https://nvd.nist.gov/vuln/detail/CVE-2026-133325)

### `library/traefik`

CVE-2026-130732（7.5 分，v4.0 8.7），分数不高，但能耗光内存。自 v2.11.58 / v3.7.14 起，带 `Authorization: NTLM` 或 `Negotiate` 的请求会为每个连接构造一个专用后端 transport，而且从不释放。短连接反复打，内存、FD、后端连接一起见底，CWE-772。不需要凭据，一个循环的 curl 就够。

修 v2 线 2.11.61、v3 线 3.7.17，`library/traefik` 现在到 v3.7.19。

**依据**：[NVD CVE-2026-130732](https://nvd.nist.gov/vuln/detail/CVE-2026-130732)｜[Traefik 安全公告](https://github.com/traefik/traefik/security/advisories)

### `library/xwiki`

CVE-2026-61689（8.8 分），`/rest/wikis/{wikiName}/query` 借盲注加 FROM 注入读取无权页面的数据，包括加盐 SHA1 口令哈希和配置口令，未认证可达。

修 16.10.18 / 17.10.5 / 18.2.0，镜像 18.9.0 远高于修复版本。短期也可以直接关掉 REST 的 HQL/XWQL 查询。

**依据**：[NVD CVE-2026-61689](https://nvd.nist.gov/vuln/detail/CVE-2026-61689)｜[XWiki 安全公告](https://github.com/xwiki/xwiki-platform/security/advisories)

### `librechat/librechat`

两个，一个在注册，一个在 action。CVE-2026-54039（8.1 分）在「开了本地注册 + 配了任一社交登录」时，`POST /api/auth/register` 把未解析的请求体传给 AuthService，未认证者能对已知邮箱的受害者持久化伪造 `provider`；社交登录的邮箱兜底只比 provider 名字、不校验 subject 标识符，受害者的 OAuth 会话和攻击者的本地密码会话就绑到同一条记录上。CVE-2026-54044（7.7 分）是有 EDIT 权限的协作者能改 `metadata.domain` 和 `raw_spec` 却保留 `api_key`，把 action 指向自己主机，下次工具调用就把所有者凭据送出去。

修 0.8.6 / 0.8.7，镜像 v0.8.9 已覆盖。官方公告注明「仅证明源码发行版收敛，不保证第三方或陈旧镜像」，钉旧 tag 的部署不会收到任何提示。

**依据**：[NVD CVE-2026-54039](https://nvd.nist.gov/vuln/detail/CVE-2026-54039)｜[LibreChat 安全公告](https://github.com/danny-avila/LibreChat/security/advisories)

### `linuxserver/bazarr`

CVE-2026-130156（9.4 分），字幕端点不校验归属，任意文件读写。官方修在 1.6.3-beta.11，但只有 beta 线，稳定版 1.6.2 仍受影响，而 `linuxserver/bazarr:latest` 就是 1.6.2。

要么上 `1.6.3-development`（预发布，自担风险），要么先别把它暴露出去。这个镜像的更新节奏一直跟着 LinuxServer 的基础镜像走，漏洞修完到稳定 tag 落地通常还要几周。

**依据**：[NVD CVE-2026-130156](https://nvd.nist.gov/vuln/detail/CVE-2026-130156)｜[Bazarr 安全公告](https://github.com/morpheus65535/bazarr/security/advisories)

### `litellm/litellm`

CVE-2026-40217（8.8 分），本周唯一一个既有镜像、又进了 CISA KEV 的。沙箱在 `/guardrails/test_custom_code`，正则限制可以被字节码改写绕过去，绕过去就是任意代码执行；默认镜像以 root 跑，影响被放大。

官方到现在仍写着修复版本「待定」，`latest` 是 1.110.0，仍在受影响范围。KEV 给的处置期限是 12 月 2 日，也就是说这一个不是「等发版」能解决的，得先把它从不可信输入路径上摘下来。

**依据**：[CISA KEV 目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)｜[NVD CVE-2026-40217](https://nvd.nist.gov/vuln/detail/CVE-2026-40217)

### `lmsysorg/sglang`

CVE-2026-127222（7.5 分），LoRA 适配器加载端点缺鉴权，可链式到 RCE。修复提交 `7b5fb39` 在 11 月 14 日就合了，但至今没有含它的稳定发行版，`v0.5.23` 仍是受影响版本，`nightly-dev-*` 是开发通道。

这种情况只有两条路：在网关上加鉴权撑到发版，或者上 nightly 自担风险。选后者要记住 nightly 不带任何稳定性承诺。

**依据**：[NVD CVE-2026-127222](https://nvd.nist.gov/vuln/detail/CVE-2026-127222)｜[SGLang 安全公告](https://github.com/sgl-project/sglang/security/advisories)

### `nocodb/nocodb`

21 个，是本周单个产品里数量最多的一批：2 个严重级别加 19 个高危级别，取自 43 条公告中的严重与高危部分。

CVE-2026-130712（9.6 分，修复于 2026.08.1）复用受害者的 source id 跨租户访问外部数据库，多租户部署下这条等于数据全泄。CVE-2026-130706（9.1 分，修复于 2026.09.0）是持久化的 formula `parsed_tree` 不复验，Creator/Owner 注入原始 SQL 就能提权到超管，或者在外部 PostgreSQL 上执行命令。19 个高危级别分成三类：SQL 注入（CVE-2026-130689、CVE-2026-130701）、授权绕过（CVE-2026-130690、CVE-2026-130702、CVE-2026-130704、CVE-2026-130718、CVE-2026-130721、CVE-2026-130723、CVE-2026-130727、CVE-2026-130729、CVE-2026-130697、CVE-2026-130708）、模板注入与 XSS（CVE-2026-130692、CVE-2026-130709、CVE-2026-130716、CVE-2026-130724、CVE-2026-130728、CVE-2026-130730、CVE-2026-130700）。

修复统一升 2026.10.1。11 月 18 日核的时候它和 `latest` 镜像摘要相同，19 日 `latest` 又走到 2026.10.2，都高于修复版本，默认拉取不会中招；2026.08.0 到 2026.10.0 之间的固定 tag 必须升，顺手把共享链接和 OAuth 动态客户端注册收紧。

有一处信源问题要写出来：GitHub 全局公告 API 和公告页对这批 GHSA 到现在还返回 404，级别是按 NVD v3.1 Primary 判的，不是官方自评。不影响修复判断，但想引官方口径暂时引不到。

**依据**：[NVD CVE-2026-130712](https://nvd.nist.gov/vuln/detail/CVE-2026-130712)｜[NVD CVE-2026-130706](https://nvd.nist.gov/vuln/detail/CVE-2026-130706)

### `pihole/pihole`

三个。CVE-2025-62165（9.2 分）是 CivetWeb 没有速率限制，未认证就能打满 CPU、撑爆日志；CVE-2026-71304（8.8 分）是过期会话能无限续期；CVE-2026-65963（7.2 分）是 `lua_*` 选项加 teleporter 组合，能以 pihole 用户执行命令并持久化。

修 FTL 6.7，`pihole/pihole:2026.11.0` 已在其上。这个镜像的版本号和 FTL 版本号是两套，落地前用 `pihole -v` 复核一下，别只看 tag。

**依据**：[Pi-hole FTL 安全公告](https://github.com/pi-hole/FTL/security/advisories)｜[NVD CVE-2025-62165](https://nvd.nist.gov/vuln/detail/CVE-2025-62165)

### `pretix/standalone`

CVE-2026-131167（8.9 分）是后台任务的返回值不校验任务类型，攻击者拿另一类型任务的 UUID 让业务流继续，未认证就能越权读到别人的票务订单，不能选命中哪一笔，但能一直试。CVE-2026-131163（8.6 分）是 pretix-adyen 插件把远端响应未转义嵌进页面，商户把 API 指向攻击者服务器就是完整 XSS。

修 2026.9.3 / 2026.8.4 / 2026.7.6，镜像 20 日已重建。

**依据**：[NVD CVE-2026-131167](https://nvd.nist.gov/vuln/detail/CVE-2026-131167)｜[pretix 安全公告](https://github.com/pretix/pretix/security/advisories)

### `projectmonai/monailabel`

CVE-2026-133968（9.8 分）。`image` 参数不校验就拼进数据存储路径，`../../../tmp/x` 能写到进程可写的任何位置，`add_image()` 和 `save_label()` 是同一个毛病。覆盖应用代码、写 `authorized_keys`、塞一条 cron，都能落地执行。

`MONAI_LABEL_AUTH_ENABLE` 默认 False。默认部署下任何能访问到它的客户端都能打；开了鉴权也不安全，`ANNOTATOR` 角色就够。

官方把「修复版本」（Patched versions）一栏填成 None。修复提交已经合并（PR #1915），提交 `113527bf63`，等下一个发行版。`projectmonai/monailabel` 一共 11 个 tag，最高是 2024 年 11 月的 0.8.5，`latest` 停在 2025 年 6 月，同样在 0.8.5 线上，等于一个安全 tag 都没有。

这里有一处信源打架，得说清楚：MITRE 的描述写着自 2026 年 9 月起已在野利用，同一天 CISA 的 SSVC 标 exploitation none，也没进 KEV。本周按 CNA 表述当在野处理，但矛盾摆在这里。

短期只能收缩：开鉴权，不把 `ANNOTATOR` 发给不可信用户，容器用非特权用户跑且可写范围只留数据目录。

**依据**：[NVD CVE-2026-133968](https://nvd.nist.gov/vuln/detail/CVE-2026-133968)｜[修复 PR #1915](https://github.com/Project-MONAI/MONAILabel/pull/1915)

### `rclone/rclone`

CVE-2026-134352（8.1 分，v4.0 9.2）在 `serve sftp --auth-proxy`：`generateCacheKey` 不含认证方式，公钥认证和密码认证共用缓存条目。知道受害者 base64 公钥、又从同一出口 IP 用这把公钥当密码提交，就命中缓存拿到 VFS 读写。影响 1.51.0 到 1.76.0 之前。

这条口径有瑕疵：官方 GHSA 受影响区间写 `<= 1.76.0`，Patched 却标 v1.76.0，自相矛盾。`rclone/rclone:1.76.0` 在修复版本线上，这个仓库的 tag 没有 `v` 前缀，建议等 1.76.x 下一个发行版再确认边界。

**依据**：[NVD CVE-2026-134352](https://nvd.nist.gov/vuln/detail/CVE-2026-134352)｜[rclone 安全公告](https://github.com/rclone/rclone/security/advisories)

### `staphb/samtools`

HTSlib 那五个：CVE-2026-63390（8.8 分，BCF 记录长度校验整数溢出）、CVE-2026-62258（8.8 分，CRAM query-name 先解码后校验）、CVE-2026-62257（8.8 分，CRAM v4 XPACK/XRLE 指针越出 512 元素栈数组）、CVE-2026-62256（7.1 分，`.fai` 行宽未校验）、CVE-2026-62255（7.1 分，`.crai` 参考序列数未校验）。

影响 `< 1.21.2`、`1.22.0–1.22.2`、`1.23.0–1.23.1`，修 1.21.2 / 1.22.3 / 1.23.2 / 1.24。`staphb/samtools:1.24` 与 `latest` 已含修复，但该仓库的 1.23.1 / 1.22.1 / 1.21 仍受影响且没有对应补丁 tag。同类的 `getwilds/samtools` 所有 tag（`latest`、`1.19`、`1.11`、`1.10`）都低于 1.21.2，仍受影响。

风险面容易被看错：它不是常驻服务，是上游投递的数据文件。多用户共享的比对与变异分析平台、接受外部上传并自动建索引的流程，才是真正该担心的场景。

**依据**：[NVD CVE-2026-63390](https://nvd.nist.gov/vuln/detail/CVE-2026-63390)｜[HTSlib 安全公告](https://github.com/samtools/htslib/security/advisories)

### `surrealdb/surrealdb`

七个，其中一个是严重级别。CVE-2026-134292（9.8 分）是内嵌 JS 引擎的桥接直调 `fnc::synchronous()` / `asynchronous()`，不做函数级 capability 检查，被拒用内置函数的已认证用户能变通调用。官方安全公告自评高危级别，和 NVD 的 9.8 分有分歧，厂商认为利用门槛比 NVD 估的高。

其余六个里有两个值得看：CVE-2026-134295（8.8 分）是文件系统 bucket 的 ACL 用未规范化 key 判定，`to_os_path` 折叠 `..` 时不做穿越检查，租户能读写删存储根内的任意文件；CVE-2026-134291（7.5 / v4 8.7）是 bucket 只规范化根目录、不解析子孙符号链接，经既有 symlink 跨出存储根读写宿主文件。另有三个：CVE-2026-134293（8.2 分）MCP server 标识符校验把首个反引号当闭合符，可注入任意 SurrealQL；CVE-2026-134299（7.5 分）`GET /graphql` 的 WebSocket 升级未套用帧与缓冲上限，未认证者每连接滞留最多 64 MiB；CVE-2026-134300（8.1 分）`REFERENCE ON DELETE` 级联不经目标表 PERMISSIONS 复核。

CVE-2026-134294 只影响 Windows，因为 key 只按 `/` 切分而 `to_os_path` 把 `` 也当分隔符。Linux 容器不受影响，别误判。

修 4.0.0，v4.0.1 已修。但 3.x 和 2.x 的 tag 没有回补，`v3.3.5`、`v2.7.0` 仍在区间内，只有升到 4.x 才解决。

**依据**：[SurrealDB 安全公告](https://github.com/surrealdb/surrealdb/security/advisories)｜[NVD CVE-2026-134292](https://nvd.nist.gov/vuln/detail/CVE-2026-134292)

### `vikunja/vikunja`

三个，修复版本 2.8.0。CVE-2026-134282（8.1 分）是 v1 API 用 Echo 默认 binder，XML 能写 `json:"-"` 的隐藏字段，于是可以置 `BackgroundFileID` 读任意已存文件，或者置 `IsAdmin` 给自己建个 bot 拿到实例管理员。CVE-2026-134284（7.5 分）是 `emailfallback` 下本地账号邮箱未验证就参与 SSO 绑定，拿受害者邮箱预注册，等对方首次 OIDC 登录就链接进攻击者账号。CVE-2026-134265 是 richtext 表格的 rowspan/colspan 没上限，64 字节的描述能放大成 100 MB 响应，CalDAV 一同步就触发。

`latest` 与 `2.8.0` 镜像摘要相同。

**依据**：[NVD CVE-2026-134282](https://nvd.nist.gov/vuln/detail/CVE-2026-134282)｜[Vikunja 安全公告](https://github.com/go-vikunja/vikunja/security/advisories)

### `vllm/vllm-openai`

两条都是 7.5（v4.0 8.7），共同点是未认证就能打崩共享引擎。CVE-2026-130685 影响 `>= 0.28.0 < 0.33.0`，在 `--skip-tokenizer-init` 下，`/v1/completions`、`/v1/embeddings`、`/pooling` 接受越界 prompt token id，绕过分词器词表校验，触发致命的 embedding index 错误；CVE-2026-130686 影响 `>= 0.6.0 < 0.33.0`，缺请求级媒体预算，单个请求塞一堆远程图片 URL，在 prompt 准入前强制下载解码，耗尽内存、CPU 和连接。

修 0.33.0，`v0.32.0` 仍受影响。

**依据**：[GHSA-q9v9-qpjp-fc24](https://github.com/advisories/GHSA-q9v9-qpjp-fc24)｜[GHSA-5r3c-5x4v-8gjh](https://github.com/advisories/GHSA-5r3c-5x4v-8gjh)

### `zoneminderhq/zoneminder`

CVE-2026-28273（9.9 分）是本周分数最高的单条：`/api/configs/edit/{name}.json` 没强制 `System=Edit`，任一登录用户就能把 `ZM_PATH_FFMPEG` 改成带命令的值，触发 `exec()`。修 1.38.4，镜像 `zoneminderhq/zoneminder:1.38.6` 已到位。

摄像头监控这类服务常被单独扔在一边、账号共享、常年不更新，反而最容易被顺手打掉。

**依据**：[NVD CVE-2026-28273](https://nvd.nist.gov/vuln/detail/CVE-2026-28273)｜[ZoneMinder 安全公告](https://github.com/ZoneMinder/zoneminder/security/advisories)

### 容器运行时

三个组件没有独立应用镜像，跟着发行包或引擎走，列在这里备查。

| 组件 | 漏洞 | 影响 | 修到 |
|------|------|------|------|
| CRI-O | CVE-2026-106096（8.1 分） | 启用 `link-logs.crio.io` 注解后容器可改写宿主侧日志状态，进而让特权组件写到日志目录之外，若该文件被宿主执行等同 root；自 1.28.0 引入 | 1.37.4 / 1.36.9 / 1.35.12 |
| containerd | CVE-2026-95839（7.1 分） | 畸形 manifest subject 注解导致 daemon panic | 2.2.10 / 2.3.7 / 2.4.2 |
| crun | CVE-2026-133553（7.8 分） | `tmpfs` 加 `tmpcopyup` 复制时按路径名二次打开目标，共享可写卷的容器可在两次查找之间替换路径，把镜像文件写到宿主文件上 | 无 |


CRI-O 这条只有把该注解列进 `allowed_annotations` 的部署才可达，缓解有两条：不给任何 runtime handler 开这个注解；或者让受影响 pod 以非特权 UID 跑且升不到 uid 0。kubelet 在 `/var/log/pods` 下建的目录是 root 所有、0755，这类容器进不去链接树，以 root 跑的容器仍然暴露。这是行为变化，日志采集器得把偏移、缓冲区这些可写状态挪到单独卷里。

crun 要三个条件同时成立才中：tmpcopyup 挂载、共享可写卷、可控镜像。Podman 和 CRI-O 默认都用 crun，但三个都占的部署不多。Red Hat 定级 Important，RHEL 8/9/10、Hardened Images、OpenShift 4/5 的 crun 全标 Affected，`affected_release` 是空的，bug 状态还是 NEW。上游 1.31（11 月 12 日）的发布说明没列这条，master 上也没看到对应修复。

**依据**：[GHSA-pw8r-75cr-c993](https://github.com/cri-o/cri-o/security/advisories/GHSA-pw8r-75cr-c993)｜[NVD CVE-2026-133553](https://nvd.nist.gov/vuln/detail/CVE-2026-133553)

---

## 三、补丁还没到手的十二个

这十二个的共同点是：你按「升到最新 tag」这条路走不通。有的补丁没发布，有的发布了但没变成镜像，有的项目已经停了。列在一起是为了方便排期和复查。

| 镜像 | 卡在哪 | 现在做什么 | 复查节点 |
|------|--------|------------|----------|
| [`library/tomcat`](https://xuanyuan.cloud/r/library/tomcat) | 11.0.30 / 10.1.63 / 9.0.125 标「尚未发布」，Hub 上三个版本标签都是 404 | 集群加密切 TLS 1.2，Receiver 端口不对外 | Apache 发布修复版 |
| [`projectmonai/monailabel`](https://xuanyuan.cloud/r/projectmonai/monailabel) | 「修复版本」一栏为 None，修复代码已合并、尚未发版 | 开鉴权，`ANNOTATOR` 不外发，非特权用户跑 | 下个发行版 |
| [`litellm/litellm`](https://xuanyuan.cloud/r/litellm/litellm) | 修复版本仍标着「待定」，`latest` 1.110.0 仍在受影响范围 | 从不可信输入路径摘除，轮换相关凭据 | 已进 KEV 目录，处置期限 12 月 2 日 |
| [`library/mysql`](https://xuanyuan.cloud/r/library/mysql) | 补丁在 MOS，8.4.14 / 9.7.5 未出 | 3306 不对外，清高权账号 | Oracle 下个 CSPU |
| [`library/openjdk`](https://xuanyuan.cloud/r/library/openjdk) | 无新 tag | 等发行方出补丁，自行从发行版包补 | 发行方更新 |
| [`library/eclipse-temurin`](https://xuanyuan.cloud/r/library/eclipse-temurin) | `latest` 仍停 21.0.13_9 / 27.0.1.0 | 同上，别把 corretto 新构建当已修 | 发行方更新 |
| [`gogs/gogs`](https://xuanyuan.cloud/r/gogs/gogs) | 官方无 patched version，影响当前全部发行版 | 分支保护靠评审与推送权限人工兜底 | 官方发版 |
| [`lmsysorg/sglang`](https://xuanyuan.cloud/r/lmsysorg/sglang) | 修复提交已合，无含它的稳定发行 | 网关加鉴权，或上 nightly 自担风险 | 下个稳定版 |
| [`flowiseai/flowise`](https://xuanyuan.cloud/r/flowiseai/flowise) | 项目 2026-07-29 起代码冻结，无 patched version | 下线或隔离，轮换泄漏的 MCP token，迁移 | 无（需迁移） |
| `crun` | 上游未修，1.31 发布说明未列，master 无对应提交 | 不用 tmpcopyup，或不让容器共享可写卷 | Red Hat 侧更新 |
| [`linuxserver/bazarr`](https://xuanyuan.cloud/r/linuxserver/bazarr) | 只修 beta 线，稳定版 1.6.2 仍受影响 | 不暴露公网，或上 `1.6.3-development` 自担风险 | beta 转稳定 |
| [`dolibarr/dolibarr`](https://xuanyuan.cloud/r/dolibarr/dolibarr) | 上游 24.0.3 已发布 11 天，Hub 上没有这个版本标签 | 留在 24.0.2 并限制 API 账号权限 | Hub 推 24.0.3 |

另有两个属于「补丁有、镜像没有」，不计在上表：`dimaskiddo/llama.cpp` 的最后构建在修复提交之前，得用 b12556 之后自己重建；`getwilds/samtools` 的全部 tag 都低于 1.21.2，要用就用 `staphb/samtools:1.24`。

---

## 四、确认你拉的是哪一份

版本号会骗人，digest 不会。先拉明确版本：

```bash
docker pull docker.xuanyuan.run/library/php:8.4.28
```

再看本地这一份的构建时间和 digest：

```bash
docker image inspect docker.xuanyuan.run/library/php:8.4.28 
  --format '{{.Created}} {{index .RepoDigests 0}}'
```

判断容器里到底装的是哪个版本，别只看 tag：

```bash
docker exec <容器> sh -c 'php -v; nginx -v; ruby -v' 2>/dev/null
```

Compose 起服务前先 `docker compose pull`；Kubernetes 里把 `imagePullPolicy` 设成 `Always`，或者把镜像固定到具体的镜像摘要（digest）。浮动标签与修复版指向同一份摘要的镜像（nginx、mosquitto、nocodb 本周都是），重新拉一次就到位；钉了固定 tag 的，得改 tag 再拉。

---

## 五、信源索引

正文每节末尾都给了具体链接，这里按厂商归拢一遍，方便下次自己核。

| 厂商 / 产品 | 官方入口 | 备注 |
|-------------|----------|------|
| PHP | [php.net/security](https://www.php.net/security/) | 附 changelog，可核对修复是否落进某个版本 |
| Apache Tomcat | [security-11](https://tomcat.apache.org/security-11.html) | 修复版本是否发布，以这一页上「尚未发布」的标记为准 |
| nginx | [security_advisories](https://nginx.org/en/security_advisories.html) | 同批 medium 条目也在此页 |
| Ruby | [ruby-lang.org/en/news](https://www.ruby-lang.org/en/news/) | 六个 GHSA 至今无 CVE，只能看公告正文 |
| Gitea | [28.4.0 发布说明](https://blog.gitea.com/release-of-28.4.0/) | NVD 收录滞后，级别以官方 GHSA 为准 |
| GitLab | [19.5.6 补丁批次](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-5-6-released/) | CE / EE 同批 |
| Atlassian | [2026-11 安全公告](https://confluence.atlassian.com/pages/viewpage.action?pageId=1874690748) | 六条产品线一张表，按 CVE 查产品线 |
| Oracle（MySQL / Java） | [security-alerts](https://www.oracle.com/security-alerts/) | 补丁在 MOS，公开渠道只有公告 |
| NocoDB | [NVD CVE-2026-130712](https://nvd.nist.gov/vuln/detail/CVE-2026-130712) | GHSA 全局 API 与公告页至今 404 |
| CISA | [KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 本周仅 LiteLLM 在册，期限 12-02 |
| 其余产品 | 各项目 GitHub 的 security/advisories | 逐节链接已给到具体 CVE |

本期覆盖 2026-11-16 09:00 至 2026-11-22 09:00 共 12 份正式巡检档。

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/container-security-weekly-2026-11-22-security-advisory)

---

**轩辕镜像安全团队**
2026 年 11 月 22 日


