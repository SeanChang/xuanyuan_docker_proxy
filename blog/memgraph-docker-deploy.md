# Docker 部署 Memgraph：轻松搭建实时图数据库平台

![Docker 部署 Memgraph：轻松搭建实时图数据库平台](https://img.xuanyuan.cloud/docker/blog/memgraph/memgraph.webp)

*分类: Docker部署教程 | 标签: Memgraph,Docker,轩辕镜像,图数据库,Cypher,实时图计算,私有化部署,部署教程 | 发布时间: 2026-12-29 14:12:22*

> Memgraph 是一款内存优先的图数据库，面向实时图计算、图分析与流数据处理，用属性图模型和 Cypher 组织节点、关系及其属性，并通过 Bolt 协议接入客户端。本文将介绍如何通过 Docker Compose 快速部署 Memgraph，搭建自托管图数据库平台，帮助开发者在自己的服务器上完成图数据建模、查询与持久化验证，适合知识图谱、关系分析及实时推荐等场景。

## Memgraph 是什么

Memgraph 是一款内存优先的图数据库，面向实时图计算、图分析和流数据处理。它用属性图模型保存节点、关系和属性，查询语言为 Cypher，客户端通过 Bolt 协议连接；官方文档主要介绍它在 GraphRAG、AI 记忆、智能体和实时图分析中的用法。

与关系数据库用中间表和 JOIN 拼接多层关系不同，Memgraph 把关系直接保存为图中的边，多跳查询可以沿着边遍历。和偏重离线批处理的图计算框架相比，Memgraph 强调持续写入后的即时查询，数据主要驻留在内存中，同时用快照和 WAL 保证持久化。

## Memgraph 能做什么

- **实时图查询**：数据写入后即可查询，用 Cypher 完成筛选、聚合和多跳遍历。
- **关系与路径分析**：沿关系直接遍历，适合依赖分析、社交关系、异常关联等需要连续跳转的场景。
- **多种数据导入方式**：支持 CSV、Parquet、JSONL 等文件导入，也可对接 Kafka、Pulsar 等流数据源持续写入。
- **持久化与基础安全**：用快照和 WAL 保存数据，社区版即可使用用户密码、复制、向量检索和文本检索。
- **终端与 AI 辅助**：提供命令行客户端和可连接大模型的终端助手，方便执行查询和排查问题。

## 为什么要使用 Memgraph

用关系数据库维护多层关系，每增加一种关联就要建中间表，查询语句也跟着变长，改一处关系定义往往要连带调整多条 SQL。把数据导出到离线图计算框架，又难以支撑持续写入后的即时查询。Memgraph 把关系保存为边，查询时沿边遍历，节点和关系常驻内存，写入后即可查询，适合关系变化频繁、查询需要及时返回的场景。

部署方面，Memgraph 提供单容器 Docker 镜像，数据库和命令行客户端在同一个容器里，不需要额外安装运行时，也不依赖外部数据库。社区版可免费使用，源码按 BSL 1.1 许可开放；需要细粒度权限、多租户或高可用时再按需切换到企业版。它适合想在自有服务器上搭建知识图谱、GraphRAG 原型、关系分析或实时推荐服务的开发者和小团队。

## 使用 Docker 部署 Memgraph

Memgraph 官方提供了 Docker 镜像，部署前准备好 Docker 运行环境，并确认宿主机有足够的内存和磁盘空间保存图数据。

接下来用 Docker Compose 部署 Memgraph，配置运行参数，并完成服务启动与查询验证。

## 环境要求

本文使用 **`memgraph/memgraph:3.15.0`** 版本实测，测试平台 **Ubuntu 24.04**。`3.15.0` 是 Docker Hub 上 2026-12-09 更新的最新稳定版本标签。

| 项目     | 建议                                                                |
| ------ | ----------------------------------------------------------------- |
| 系统     | Linux（Ubuntu 24.04 实测；命令目录按 `/www/wwwroot/memgraph`）              |
| Docker | 已安装 Docker Engine 与 **Compose V2**（`docker compose`）              |
| 架构     | **linux/amd64**、**linux/arm64**                                   |
| CPU    | 最低 1 vCPU；官方推荐生产环境 ≥ 8 vCPU（≥ 4 物理核）                              |
| 内存     | 最低 1 GB；官方推荐生产环境 ≥ 16 GB ECC，按图数据规模增加                             |
| 磁盘     | 最低 1 GB；官方建议磁盘容量至少为内存的 3 倍，用于快照和 WAL                              |
| 工作目录   | `/www/wwwroot/memgraph`                                           |
| 数据     | 命名卷 `mg_lib` → `/var/lib/memgraph`，`mg_log` → `/var/log/memgraph` |
| 账号     | 没有默认账号；通过环境变量 `MEMGRAPH_USER` 和 `MEMGRAPH_PASSWORD` 创建            |
| 工具     | `openssl`（用于生成随机密码）                                               |

```bash
docker --version
docker compose version
```

Linux 未装 Docker 可使用轩辕镜像一键安装脚本：

```bash
bash <(wget -qO- https://get.xuanyuan.cloud/docker.sh)
```

备用地址：

```bash
bash <(wget -qO- https://get.xuanyuan.me/docker.sh)
```

更多见 [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=memgraph-docker-deploy)。

图数据较大时，按官方建议提高宿主机内存映射区数量。以 8 GB～64 GB 内存的机器为例，可把 `vm.max_map_count` 设为 `524288`：

```bash
sudo sysctl -w vm.max_map_count=524288
```

需要重启后仍然生效，把 `vm.max_map_count=524288` 写入 `/etc/sysctl.conf`，再执行 `sudo sysctl -p`。

Memgraph 使用以下端口，按需放行：

| 端口       | 用途                                  | 暴露建议               |
| -------- | ----------------------------------- | ------------------ |
| **7687** | Bolt 协议，客户端、驱动和 `mgconsole` 连接数据库   | 需要远程访问时放行，并限制来源 IP |
| **7444** | WebSocket 监控与日志流，Memgraph Lab 等工具使用 | 可选；不需要时不要在公网放行     |
| **9091** | HTTP 指标接口                           | 可选；生产接入监控时再开放      |

## 标签怎么选

新安装使用 **`3.15.0`**。命令里写这个版本标签，不写 `latest`。

| 标签                      | 说明                                                      | 是否写入本文命令 |
| ----------------------- | ------------------------------------------------------- | -------- |
| **`3.15.0`**            | 2026-12-09 更新，包含数据库和 `mgconsole`；3.15 起内置终端助手 `mgagent` | **是**    |
| `latest`                | 浮动标签，当前指向 `3.15.0`，后续发布新版本后会改变                          | 否        |
| `3.14.0`                | 上一稳定版本                                                  | 否        |
| `3.15.0-relwithdebinfo` | 带调试信息的构建，镜像更大，用于排查问题                                    | 否        |
| `3.15.0-fips`           | FIPS 140-3 实验性镜像，需要企业版许可证，不包含 `mgagent`                 | 否        |

`memgraph/memgraph` 是精简镜像，只包含数据库和命令行客户端，不包含 MAGE 图算法库。需要 PageRank、社区发现等算法时，改用 `memgraph/memgraph-mage` 的同版本标签；只做 Cypher 查询和持久化，用本文镜像更轻量。

完整列表见 [标签列表](https://xuanyuan.cloud/r/memgraph/memgraph/tags?xy_from=memgraph-docker-deploy)。

## 拉取镜像

用 [轩辕镜像](https://xuanyuan.cloud/?xy_from=memgraph-docker-deploy) **加速拉取**：

```bash
docker pull docker.xuanyuan.run/memgraph/memgraph:3.15.0
```

Ubuntu 24.04 实测输出：

```text
3.15.0: Pulling from memgraph/memgraph
4f4fb700ef54: Pull complete
0a844f9d2465: Pull complete
19d292854cf7: Pull complete
5775acad70e7: Pull complete
09dde4064374: Pull complete
2f6e63982701: Pull complete
Digest: sha256:ef5353310857d9f3b7d706b5648dc52dd11d9bd8f0864304ba6ce9e533166ac7
Status: Downloaded newer image for docker.xuanyuan.run/memgraph/memgraph:3.15.0
docker.xuanyuan.run/memgraph/memgraph:3.15.0
```

6 个层拉取完成后，本地镜像摘要与 Docker Hub 上 `3.15.0` 的摘要一致。

拉取完成后，确认本地镜像标签：

```bash
docker images docker.xuanyuan.run/memgraph/memgraph:3.15.0
```

```text
IMAGE                                          ID             DISK USAGE   CONTENT SIZE   EXTRA
docker.xuanyuan.run/memgraph/memgraph:3.15.0   ef5353310857       1.09GB          262MB
```

`CONTENT SIZE` 约 262 MB 是压缩后的镜像内容大小，解压后磁盘占用约 1.09 GB。

## Docker Compose 部署

工作目录：**`/www/wwwroot/memgraph`**。

数据卷使用 Docker 命名卷，符合 Memgraph 官方建议，也避免容器内 `memgraph` 用户对宿主机目录没有写权限的问题。

| 宿主机          | 容器内                 | 用途                   |
| ------------ | ------------------- | -------------------- |
| 命名卷 `mg_lib` | `/var/lib/memgraph` | 图数据、快照和 WAL          |
| 命名卷 `mg_log` | `/var/log/memgraph` | 数据库日志文件              |
| **7687**     | **7687**            | Bolt 协议端口            |
| **7444**     | **7444**            | WebSocket 监控与日志端口，可选 |

### 1. 创建目录并生成密码

`.env` 用于保存随机生成的管理员密码。第一次启动时，Compose 会把这个变量传给容器。

```bash
sudo mkdir -p /www/wwwroot/memgraph
sudo chown -R "$USER":"$USER" /www/wwwroot/memgraph
cd /www/wwwroot/memgraph
printf 'MEMGRAPH_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env
chmod 600 .env
```

`chmod 600` 让 `.env` 只允许当前用户读写。之后需要登录时，执行 `cat .env` 查看密码；不要把 `.env` 提交到公开仓库。

### 2. 写入 compose.yaml

```bash
cd /www/wwwroot/memgraph
cat > compose.yaml <<'EOF'
services:
  memgraph:
    image: docker.xuanyuan.run/memgraph/memgraph:3.15.0
    container_name: memgraph
    restart: unless-stopped
    ports:
      - "7687:7687"
      - "7444:7444"
    environment:
      MEMGRAPH_USER: memgraph
      MEMGRAPH_PASSWORD: "${MEMGRAPH_PASSWORD:?set MEMGRAPH_PASSWORD in .env}"
    command:
      - "--log-level=INFO"
      - "--also-log-to-stderr=true"
      # 按宿主机可用内存调整上限（MiB）；不写时未启用 swap 默认约 90% 物理内存
      # - "--memory-limit=2048"
    volumes:
      - mg_lib:/var/lib/memgraph
      - mg_log:/var/log/memgraph
    ulimits:
      nofile:
        soft: 1048576
        hard: 1048576

volumes:
  mg_lib:
  mg_log:
EOF
```

| 配置                                  | 作用                                                  |
| ----------------------------------- | --------------------------------------------------- |
| `image`                             | `memgraph/memgraph:3.15.0` 的轩辕镜像坐标                  |
| `MEMGRAPH_USER`、`MEMGRAPH_PASSWORD` | 首次启动时创建用户；用户已存在时不会修改原密码                             |
| `--log-level=INFO`                  | 日志级别设为 `INFO`；默认是 `WARNING`，`INFO` 会多输出启动和运行信息      |
| `--also-log-to-stderr=true`         | 日志同时输出到容器标准错误，方便 `docker compose logs` 查看           |
| `--memory-limit`                    | 可选，单位 MiB；不写时 Memgraph 按系统可用内存自动决定上限                |
| `mg_lib`                            | 持久化图数据、快照和 WAL                                      |
| `mg_log`                            | 保存日志文件                                              |
| `ulimits.nofile`                    | 提高打开文件数上限，Memgraph 建议至少 `65536`，这里按官方示例设为 `1048576` |
| `7687:7687`                         | 宿主机 **7687** 对应容器 **7687**，客户端通过 Bolt 连接            |
| `7444:7444`                         | 宿主机 **7444** 对应容器 **7444**，日志与监控使用；不需要可删除这一行        |

### 3. 启动与查看日志

```bash
cd /www/wwwroot/memgraph
docker compose up -d
docker compose ps
docker compose logs --tail 50
```

首次启动时，Compose 创建网络和两个命名卷，然后启动容器：

```text
[+] up 4/4
 ✔ Network memgraph_default Created
 ✔ Volume memgraph_mg_log   Created
 ✔ Volume memgraph_mg_lib   Created
 ✔ Container memgraph       Started
```

`docker compose ps` 中容器状态应为 `Up`，端口映射包含 `0.0.0.0:7687->7687/tcp` 和 `0.0.0.0:7444->7444/tcp`：

```text
NAME       IMAGE                                          COMMAND                  SERVICE    CREATED         STATUS        PORTS
memgraph   docker.xuanyuan.run/memgraph/memgraph:3.15.0   "/usr/lib/memgraph/m…"   memgraph   4 seconds ago   Up 1 second   0.0.0.0:7444->7444/tcp, [::]:7444->7444/tcp, 0.0.0.0:7687->7687/tcp, [::]:7687->7687/tcp
```

启动日志中与部署相关的关键行：

```text
memgraph  | [2026-12-29 05:56:52.183] [memgraph_log] [info] Memgraph 3.15.0 (build-id: 37ab7984cfa7e307c7a23f85251b4f654c06b779, build-type: RelWithDebInfo)
memgraph  | You are running Memgraph v3.15.0
memgraph  | [2026-12-29 05:56:52.468] [memgraph_log] [info] Open files limit (RLIMIT_NOFILE): soft 1048576, hard 1048576.
memgraph  | [2026-12-29 05:56:52.493] [memgraph_log] [info] Memory limit in config is set to 1.76GiB
memgraph  | [2026-12-29 05:56:54.519] [memgraph_log] [info] memgraph is the first created user. Granting all privileges. The official advice and intention is to use this first user as the superuser with full privileges and capabilities on the Memgraph database.
```

- `You are running Memgraph v3.15.0`：镜像版本正确，数据库已启动。
- `Open files limit` 为 `1048576`：`ulimits.nofile` 已生效。
- `Memory limit` 为 `1.76GiB`：本次实测没有设置 `--memory-limit`，这个值由 Memgraph 根据宿主机可用内存自动计算。
- 最后一条说明 `memgraph` 是第一个创建的用户，已授予全部权限；首次启动完成后，连接数据库需要使用这组用户名和密码。

## 用 mgconsole 连接与写入数据

`mgconsole` 已包含在 `memgraph/memgraph` 镜像中，直接在容器内执行即可，不需要额外安装客户端。


### 1. 连接数据库

先加载 `.env` 里的密码，再进入 `mgconsole`：

```bash
cd /www/wwwroot/memgraph
set -a; . ./.env; set +a
docker exec -it memgraph mgconsole --username memgraph --password "$MEMGRAPH_PASSWORD"
```

进入后会看到客户端版本、连接地址和 `memgraph>` 提示符：

```text
mgconsole 1.7.3
Connected to 'memgraph://127.0.0.1:7687'
Type :help for shell usage
Quit the shell by typing Ctrl-D(eof) or :quit
memgraph>
```

也可以非交互执行一条查询，用来确认端口、认证和查询引擎都正常：

```bash
echo "RETURN 1;" | docker exec -i memgraph mgconsole --username memgraph --password "$MEMGRAPH_PASSWORD"
```

返回一张单列结果表，值为 `1`，即表示连接成功：

```text
+----+
| 1  |
+----+
| 1  |
+----+
```

|  |  |
| --- | --- |
`echo "RETURN 1;" | docker exec ...` 在宿主机的系统终端执行；不要输入到 `memgraph>` 提示符里，`mgconsole` 只接受 Cypher 语句和 `:help`、`:quit` 这类客户端命令。

### 2. 写入节点和关系

在 `memgraph>` 提示符下执行下面语句，创建两个 `Person` 节点和一条 `FOLLOWS` 关系。每条 Cypher 语句以分号结尾：

```cypher
CREATE (alice:Person {name: "Alice", role: "Engineer"})-[:FOLLOWS]->(bob:Person {name: "Bob", role: "Designer"});
```

实测输出：

```text
Empty set (round trip in 0.072 sec)
2 labels have been created.
2 nodes have been created.
1 relationships have been created.
```

查询全部节点：

```cypher
MATCH (p:Person) RETURN p.name AS name, p.role AS role ORDER BY name;
```

```text
+------------+------------+
| name       | role       |
+------------+------------+
| "Alice"    | "Engineer" |
| "Bob"      | "Designer" |
+------------+------------+
2 rows in set (round trip in 0.011 sec)
INFO: Sequential scan will be used on symbol `p` although there is a filter on labels :Person. Consider creating a label index.
```

结果包含 `Alice` 和 `Bob` 两行。

查询从 `Alice` 出发的关系：

```cypher
MATCH (a:Person {name: "Alice"})-[r:FOLLOWS]->(b:Person) RETURN type(r) AS relation, b.name AS name;
```

```text
+-----------+-------+
| relation  | name  |
+-----------+-------+
| "FOLLOWS" | "Bob" |
+-----------+-------+
1 row in set (round trip in 0.014 sec)
INFO: Sequential scan will be used on symbol `a` although there is a filter on labels :Person and properties name. Consider creating a label-property index.
```

结果中的 `relation` 为 `FOLLOWS`，`name` 为 `Bob`。

两条 `MATCH` 后面都带了一行 `INFO: Sequential scan ...`。这是执行计划提示，不是报错，示例只有两个节点，直接扫描即可。数据量变大后，可按提示执行 `CREATE INDEX ON :Person;` 建标签索引，或执行 `CREATE INDEX ON :Person(name);` 建标签属性索引。

### 3. 重启后确认数据仍在

输入 `:quit` 或按 `Ctrl+D` 退出 `mgconsole`，然后重启容器并重新连接：

```bash
cd /www/wwwroot/memgraph
set -a; . ./.env; set +a
docker compose restart
docker compose logs --tail 50
docker exec -it memgraph mgconsole --username memgraph --password "$MEMGRAPH_PASSWORD"
```

`docker compose restart` 返回时容器刚重启，Bolt 端口可能还没有开始监听。此时立即执行 `docker exec ... mgconsole` 会看到：

```text
Connection failure: couldn't connect to host: Connection refused
```

等 `docker compose logs --tail 50` 再次出现 `You are running Memgraph v3.15.0` 后，重新执行同一条连接命令即可。

再次进入后执行：

```cypher
MATCH (p:Person) RETURN count(p) AS total;
```

实测返回：

```text
+-------+
| total |
+-------+
| 2     |
+-------+
1 row in set (round trip in 0.060 sec)
```

`total` 为 `2`，说明数据已写入命名卷 `mg_lib`，重启容器没有丢失。

## 安全与运行参数

镜像通过 `MEMGRAPH_USER` 和 `MEMGRAPH_PASSWORD` 创建第一个用户，这个用户拥有全部权限。部署到有公网地址的服务器时，至少处理下面几项。

- **限制来源**：只对需要访问的 IP 放行 **7687**；**7444** 和 **9091** 非必需时不要对公网开放。
- **修改密码**：环境变量只在用户不存在时生效。需要改密码时，先在 `mgconsole` 执行 `SET PASSWORD FOR memgraph TO '新密码';`，再把 `.env` 里的密码同步改成新值；两边保持一致，否则后续命令会拿旧密码登录失败。
- **调整内存上限**：在 `compose.yaml` 里取消 `--memory-limit` 的注释，按宿主机内存填 MiB 值，再执行 `docker compose up -d`。不写该参数时，未启用 swap 的机器默认最多使用约 90% 物理内存，启用 swap 时使用 100%；机器上还跑其他服务时建议手动调低。
- **生产权限**：社区版支持用户和密码，但不支持细粒度角色权限；需要 RBAC、多租户或高可用时使用企业版。

## 数据持久化、备份与升级

### 1. 数据放在哪里

图数据和持久化文件在容器内 `/var/lib/memgraph`，包括 `snapshots/` 和 `wal/` 两个目录，映射到命名卷 `mg_lib`；日志在 `/var/log/memgraph`，映射到命名卷 `mg_log`。执行 `docker compose down` 不会删除这两个命名卷，只有 `docker compose down -v` 会删除。删除数据卷前先备份。

### 2. 备份

先进入 `mgconsole` 生成一次快照，再停止容器并复制数据目录：

```bash
cd /www/wwwroot/memgraph
set -a; . ./.env; set +a
docker exec -it memgraph mgconsole --username memgraph --password "$MEMGRAPH_PASSWORD"
```

在 `mgconsole` 中执行：

```cypher
CREATE SNAPSHOT;
```

实测会返回快照文件在容器内的路径：

```text
+----------------------------------------------------------------+
| path                                                           |
+----------------------------------------------------------------+
| "/var/lib/memgraph/snapshots/20261229055843142879_timestamp_2" |
+----------------------------------------------------------------+
1 row in set (round trip in 0.058 sec)
```

该文件位于 `mg_lib` 卷对应的 `/var/lib/memgraph/snapshots/` 目录下，后面复制 `mg_lib` 时会一并保存。

退出 `mgconsole` 后停止服务并复制数据：

```bash
cd /www/wwwroot/memgraph
docker compose stop
docker cp memgraph:/var/lib/memgraph "./memgraph-backup-$(date +%F)"
docker compose start
```

备份目录中包含快照和 WAL；同时把 `.env` 和 `compose.yaml` 一并保存，恢复时密码和运行参数也要用到。

### 3. 恢复

需要恢复时，先执行 `docker compose stop` 停止服务，清空容器内 `/var/lib/memgraph` 的现有文件，再把备份目录里的 `snapshots/` 和 `wal/` 复制回去，最后执行 `docker compose start`。启动后用 `mgconsole` 执行 `MATCH (p:Person) RETURN count(p);` 检查数据。跨版本恢复前先确认快照兼容性。

### 4. 升级

1. 按上面的方法备份数据目录、`.env` 和 `compose.yaml`。
2. 编辑 `compose.yaml`，把 `image` 里的 `3.15.0` 改成新版本标签。
3. 执行 `docker compose pull` 拉取新镜像，再执行 `docker compose up -d`。
4. 用 `mgconsole` 执行 `MATCH (p:Person) RETURN count(p);` 检查原有数据是否还在。

跨版本升级前先查看官方发布说明。Memgraph 不同版本之间的快照不保证可以直接加载，升级前保留备份；升级完成后如果连接异常，先把 `image` 改回旧标签并恢复备份。

## 备选：docker run

没有 Compose，或只想临时试跑时，可以使用 `docker run`。Compose 已在运行的话，先在工作目录执行 `docker compose down`，避免容器名和端口冲突。

```bash
docker volume create memgraph_lib
docker volume create memgraph_log

docker run -d \
  --name memgraph \
  --restart unless-stopped \
  -p 7687:7687 \
  -p 7444:7444 \
  -e MEMGRAPH_USER=memgraph \
  -e MEMGRAPH_PASSWORD='请换成强密码' \
  --ulimit nofile=1048576:1048576 \
  -v memgraph_lib:/var/lib/memgraph \
  -v memgraph_log:/var/log/memgraph \
  docker.xuanyuan.run/memgraph/memgraph:3.15.0 \
  --log-level=INFO --also-log-to-stderr=true
```

查看状态和日志：

```bash
docker ps --filter name=memgraph
docker logs --tail 50 memgraph
```

进入客户端：

```bash
docker exec -it memgraph mgconsole --username memgraph --password '请换成强密码'
```

不需要持久化时，去掉两个 `-v` 和 `--restart`，用完执行 `docker rm -f memgraph`。`docker run` 创建的容器名与 Compose 相同，两者不要同时运行。

## 常见问题

**Q1：为什么用 `3.15.0`，不用 `latest`？**

`latest` 当前也指向 `3.15.0`，但它会随新版本发布而改变。教程使用明确的版本标签，镜像内容和后续操作可复现；升级时主动修改标签并先做备份。

**Q2：`memgraph/memgraph` 和 `memgraph/memgraph-mage` 有什么区别？**

`memgraph/memgraph` 是精简镜像，包含数据库和 `mgconsole`，不包含 MAGE 图算法库；`memgraph/memgraph-mage` 在其基础上加入 PageRank、社区发现等算法和过程。只做 Cypher 查询和存储用本文镜像，需要调用图算法时改用 `memgraph/memgraph-mage`。两者从 3.15 起都内置 `mgagent`。

**Q3：`docker compose ps` 显示运行中，但 7687 连不上？**

先确认端口映射和日志：

```bash
cd /www/wwwroot/memgraph
docker compose ps
docker compose logs --tail 100
```

确认输出里有 `0.0.0.0:7687->7687/tcp`。再从其他机器测试时，检查云服务器安全组和系统防火墙是否放行 **7687**。连接地址写 `bolt://服务器IP:7687`，认证使用 `memgraph` 和 `.env` 中的密码。

**Q4：`docker compose restart` 后马上连接，提示 `Connection refused`？**

`docker compose restart` 返回时容器刚重启，数据库可能还在初始化，**7687** 尚未开始监听。实测重启后第一次执行 `mgconsole` 就遇到：

```text
Connection failure: couldn't connect to host: Connection refused
```

等 `docker compose logs --tail 50` 再次出现 `You are running Memgraph v3.15.0` 后，重新执行同一条连接命令即可。如果日志迟迟不出现版本行，用 `docker compose ps` 检查容器是否在反复重启，再用 `docker compose logs --tail 100` 查看报错。

**Q5：在 `mgconsole` 里执行 `echo "RETURN 1;"` 报解析错误？**

|  |  |
| --- | --- |
`echo "RETURN 1;" | docker exec -i ...` 是宿主机 shell 的管道命令，不是 Cypher。把它输入到 `memgraph>` 提示符后面时，`mgconsole` 会把 `echo` 当作查询解析，实测报错：

```text
Client received query exception: Error on line 1 position 1. The underlying parsing error is mismatched input 'echo' expecting {ADD, ALTER, ANALYZE, ...}
```

输入 `:quit` 或按 `Ctrl+D` 退出 `mgconsole`，回到系统终端后再执行这条命令；`memgraph>` 提示符下只输入 Cypher 语句和 `:help`、`:quit` 这类客户端命令。

**Q6：查询结果后面出现 `INFO: Sequential scan will be used...` 要不要处理？**

这是执行计划提示，不是错误。它说明当前查询没有可用的标签索引或标签属性索引，Memgraph 会顺序扫描匹配标签或属性下的节点。示例只有两个节点，直接扫描即可，可以忽略这行提示。数据量变大后，按提示执行 `CREATE INDEX ON :Person;` 建标签索引，或执行 `CREATE INDEX ON :Person(name);` 建标签属性索引。

**Q7：日志出现 `Open files limit is too low` 或内存映射相关报错？**

打开文件数不足时，确认 `compose.yaml` 中的 `ulimits.nofile` 已生效，并检查宿主机 `cat /proc/sys/fs/nr_open` 是否足够大。内存映射相关报错时提高宿主机的 `vm.max_map_count`：

```bash
sudo sysctl -w vm.max_map_count=524288
```

需要持久化就把该值写入 `/etc/sysctl.conf`。官方建议 8 GB～64 GB 内存的机器使用 `524288`，更高内存按官方表格继续调大。

**Q8：修改 `.env` 里的密码后不生效？**

环境变量只在首次启动、用户不存在时创建用户。用户已经存在时，`MEMGRAPH_PASSWORD` 不会更新密码。先登录执行：

```cypher
SET PASSWORD FOR memgraph TO '新密码';
```

然后把 `.env` 里的 `MEMGRAPH_PASSWORD` 改成同一个新密码，后续命令才能加载正确的密码。

**Q9：数据在哪里？执行 `docker compose down` 会删数据吗？**

|  |  |
| --- | --- |
数据在命名卷 `mg_lib` 和 `mg_log`，实际名称带 Compose 项目前缀，可用 `docker volume ls | grep memgraph` 查看。`docker compose down` 会保留命名卷；`docker compose down -v` 会删除命名卷和数据，执行前先备份。

**Q10：能用 Memgraph Lab 在浏览器里看图吗？**

可以。Memgraph Lab 是独立工具，镜像名为 `memgraph/lab`，不包含在本文的 `memgraph/memgraph` 镜像中。连接时填写 Memgraph 的 Bolt 地址（宿主机 IP 或容器网络中的服务名）和端口 **7687**，再填 `MEMGRAPH_USER` 与密码。Lab 的页面端口默认是 **3000**，如果要映射到宿主机，建议改用其他端口，例如 `13300:3000`，并只在可信网络中开放。

**Q11：可以用 Neo4j 的驱动连接吗？**

Memgraph 使用 Bolt 协议，Cypher 语法与 Neo4j 兼容程度较高，常见 Neo4j 驱动通常可以直接连接 `bolt://服务器IP:7687`。具体语法差异见官方文档中的 Cypher 实现差异说明；复杂查询迁移前先在测试数据上验证结果。

**Q12：镜像里的 `mgagent` 是什么？**

从 3.15 起，`memgraph/memgraph` 镜像内置终端 AI 助手 `mgagent`。它连接数据库后可以辅助编写 Cypher、导入数据和排查问题，需要接入你选择的大模型。它不是数据库运行的必要组件，不配置模型时只使用 `mgconsole` 即可。

## 命令速查

```bash
docker pull docker.xuanyuan.run/memgraph/memgraph:3.15.0

cd /www/wwwroot/memgraph
docker compose up -d
docker compose ps
docker compose logs --tail 50

set -a; . ./.env; set +a
echo "RETURN 1;" | docker exec -i memgraph mgconsole --username memgraph --password "$MEMGRAPH_PASSWORD"
docker exec -it memgraph mgconsole --username memgraph --password "$MEMGRAPH_PASSWORD"

docker compose restart
docker compose stop
docker compose start
docker compose down
```

`docker compose down` 保留数据卷；需要连同数据一起删除时才执行 `docker compose down -v`。


## 延伸阅读

| 资源 | 链接 |
|------|------|
| [memgraph/memgraph 镜像页](https://xuanyuan.cloud/zh/r/memgraph/memgraph?xy_from=memgraph-docker-deploy) | [https://xuanyuan.cloud/zh/r/memgraph/memgraph](https://xuanyuan.cloud/zh/r/memgraph/memgraph?xy_from=memgraph-docker-deploy) |
| [memgraph/memgraph 概览](https://xuanyuan.cloud/r/memgraph/memgraph?xy_from=memgraph-docker-deploy) | [https://xuanyuan.cloud/r/memgraph/memgraph](https://xuanyuan.cloud/r/memgraph/memgraph?xy_from=memgraph-docker-deploy) |
| [memgraph/memgraph 标签列表](https://xuanyuan.cloud/r/memgraph/memgraph/tags?xy_from=memgraph-docker-deploy) | [https://xuanyuan.cloud/r/memgraph/memgraph/tags](https://xuanyuan.cloud/r/memgraph/memgraph/tags?xy_from=memgraph-docker-deploy) |
| [Docker Hub · memgraph/memgraph](https://hub.docker.com/r/memgraph/memgraph) | [https://hub.docker.com/r/memgraph/memgraph](https://hub.docker.com/r/memgraph/memgraph) |
| [GitHub · memgraph/memgraph](https://github.com/memgraph/memgraph) | [https://github.com/memgraph/memgraph](https://github.com/memgraph/memgraph) |
| [Memgraph Docker 安装](https://memgraph.com/docs/database/getting-started/install-memgraph/docker) | [https://memgraph.com/docs/database/getting-started/install-memgraph/docker](https://memgraph.com/docs/database/getting-started/install-memgraph/docker) |
| [Memgraph Docker Compose](https://memgraph.com/docs/database/getting-started/install-memgraph/docker-compose) | [https://memgraph.com/docs/database/getting-started/install-memgraph/docker-compose](https://memgraph.com/docs/database/getting-started/install-memgraph/docker-compose) |
| [Memgraph 配置说明](https://memgraph.com/docs/database/database-management/configuration) | [https://memgraph.com/docs/database/database-management/configuration](https://memgraph.com/docs/database/database-management/configuration) |
| [Memgraph 备份与恢复](https://memgraph.com/docs/database/database-management/backup-and-restore) | [https://memgraph.com/docs/database/database-management/backup-and-restore](https://memgraph.com/docs/database/database-management/backup-and-restore) |
| [Memgraph 系统配置](https://memgraph.com/docs/database/database-management/system-configuration) | [https://memgraph.com/docs/database/database-management/system-configuration](https://memgraph.com/docs/database/database-management/system-configuration) |
| [Memgraph 命令行客户端](https://memgraph.com/docs/database/getting-started/cli) | [https://memgraph.com/docs/database/getting-started/cli](https://memgraph.com/docs/database/getting-started/cli) |
| [轩辕镜像使用手册](https://xuanyuan.cloud/usage?xy_from=memgraph-docker-deploy) | [https://xuanyuan.cloud/usage](https://xuanyuan.cloud/usage?xy_from=memgraph-docker-deploy) |

## 阅读原文

- [轩辕镜像官方博客](https://xuanyuan.cloud/blog/memgraph-docker-deploy?xy_from=memgraph-docker-deploy)

*本文基于 [memgraph/memgraph:3.15.0](https://xuanyuan.cloud/zh/r/memgraph/memgraph?xy_from=memgraph-docker-deploy)，以 **3.15.0** 版本实测，测试平台 **Ubuntu 24.04** Linux。*


