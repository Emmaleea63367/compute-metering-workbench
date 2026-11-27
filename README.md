# 联合算力的工作身份与配额结清

算力协作站的作业尝试、人员资格和补助余额来自不同系统。示例用整数 GPU 秒记账。 数据只在本地演练使用。

## 运行

使用 Python 3.11 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务默认监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

## 容器运行

以下命令从当前目录构建镜像并启动资料服务。镜像固定为 Python 3.11.14，首次构建会取得公开基础镜像。端口仅映射到宿主机的回环地址，收件记录保存在命名卷。

```sh
docker build -t compute-metering-workbench . && \
  docker run --rm -p 127.0.0.1:8765:8765 -v compute-metering-workbench-data:/data compute-metering-workbench
```

服务启动后仍可从宿主机查询上述 `/health` 地址。构建镜像后可以独立运行资料和接口测试。

```sh
docker run --rm --network none compute-metering-workbench python3 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `budget` | `balance`、`request`、`stop-new` |
| `identity` | `attestation`、`authority`、`suspension` |
| `station` | `cumulative`、`partial`、`request`、`requested`、`started`、`stopped` |

预算账户 `account` 和运行站点 `station` 分别标识实际出资和执行地点。每次下发的 `attempt` 得到独立 `execution`；执行实例证明由本地登记方提供，记录节点、实例、期次和可以处理的任务类型。含 `start_s`、`end_s` 的用量以左闭右开窗口计费。`partial` 对指定窗口补充或替换，`cumulative` 覆盖起止区间的累计量，`revision` 指本执行内该范围的修订。算力站发来的 `requested`、`started`、`stopped`、`not-started` 是不同事实。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `station`。启动及停机请求分别引用作业、尝试、节点、实例与账户。
- `budget`。额度接口收到作业、额度账号、执行标识及核算区间。
