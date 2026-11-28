# 监护争议期间的代理核身与原件领用

照护窗口、代理登记处和档案保管方之间的申请资料。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

verified_people 的 person 是核验台证据指向的稳定登记主体。subject 由 issuer 唯一指定，两个不同 subject 可能经登记回指同一人。来文的有效期限为左闭右开，received_at 以前窗口无法看到该来文。
orders 的 issued_at 是来文标注的生效依据，received_at 是窗口收悉时间，ends 为期限上界。“mandate”是代理事实。“hold”用 residents 和 purposes 表示暂缓披露范围，supersedes 指明该来文修订的旧来文。“lift”用 supersedes 指明已解除的暂缓来文。代表批准以请求版本和目的地为单位。documents 提供档案索引和可交付对象引用，保管方持有对应原件。
delivery_facts 是保管方已知的外部受理事实。committed_at 有值表示原件已实际交付。accepted_at 有值且 committed_at 为 null 表示其是否最终交付仍须向保管方核实。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。

