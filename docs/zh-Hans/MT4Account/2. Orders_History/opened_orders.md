# 未结订单

> 按你选择的排序顺序，获取当前所有未结订单（市价单**和**挂单）的完整详情。

**API 信息：**

* **底层 API：** `MT4Account.opened_orders(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.AccountHelper`
* **RPC：** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload：** `OpenedOrdersData`

## 💬 核心要点

* **功能。**返回账户中所有有效订单的完整列表，包括市价单和等待成交的挂单；每项均包含价格、SL/TP、利润、magic 和时间。
* **用途。**检查、管理或平掉当前敞口。
* **使用时机。**需要订单详情时使用。如果只需要 ticket 编号，请改用轻量一些的 [opened_orders_tickets](opened_orders_tickets.md)。

---

## 🎯 用途

* 一次获取所有未结市价单和挂单
* 每笔订单的完整详情（价格、SL/TP、利润、swap、magic）
* 指定排序顺序
* 在代码中按品种 / magic / 方向筛选

---

## 方法签名

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload 消息：**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | 排序方式；默认值为 `SORT_BY_OPEN_TIME_ASC`。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OpenedOrdersData`

`order_infos` —— `OpenedOrderInfo` 列表：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `ticket` | `int` | 订单 ticket |
| `symbol` | `str` | 品种 |
| `order_type` | `OpenedOrderType` (`int`) | 操作类型（`OO_OP_*`） |
| `lots` | `float` | 交易量 |
| `open_price` | `float` | 开仓 / 挂单价格 |
| `stop_loss` / `take_profit` | `float` | SL / TP 价格（未设置时为 0） |
| `profit` | `float` | 当前浮动利润 |
| `swap` / `commision` | `float` | swap / commission（注意 proto 拼写为 `commision`） |
| `magic_number` | `int` | Expert/magic 编号 |
| `comment` | `str` | 订单 comment |
| `open_time` / `_utc` | `datetime` | 开立时间（服务器时间 / UTC） |
| `expiration_time` / `_utc` | `datetime` | 挂单到期时间 |

---

## 🧱 相关 enum（来自 proto）

### `EnumOpenedOrderSortType` — 输入参数 `sort_mode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | 按开立时间升序 |
| `SORT_BY_OPEN_TIME_DESC` | 1 | 按开立时间降序 |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | 按 ticket ID 升序 |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | 按 ticket ID 降序 |

### `OpenedOrderType` — 字段 `order_type`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | 市价买入 |
| `OO_OP_SELL` | 1 | 市价卖出 |
| `OO_OP_BUYLIMIT` | 2 | Buy Limit（挂单） |
| `OO_OP_SELLLIMIT` | 3 | Sell Limit（挂单） |
| `OO_OP_BUYSTOP` | 4 | Buy Stop（挂单） |
| `OO_OP_SELLSTOP` | 5 | Sell Stop（挂单） |
| `OO_OP_BALANCE` | 6 | 余额记录（不可交易） |
| `OO_OP_CREDIT` | 7 | credit 记录（不可交易） |

> 在 Python 中通过以下方式访问 enum 值： `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 注意事项与提示

* **市价单和挂单在同一列表中。**通过 `order_type` 区分：`OO_OP_BUY` / `OO_OP_SELL` 是已成交的市价单；`*LIMIT` / `*STOP` 类型表示等待成交的挂单。
* **买入与卖出方向。**买入方向包括 `OO_OP_BUY`、`OO_OP_BUYLIMIT`、`OO_OP_BUYSTOP`；奇数值（1、3、5）表示卖出方向。
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** 是账务记录，不是可交易订单；汇总敞口时应跳过。
* **`profit` 是浮动利润**，不含 `swap` / `commision`；计算实际持仓成本时应将它们计入。
* **Proto 拼写：**佣金字段为 `commision`（只有一个 s），请按此名称使用。
* **轻量替代方案：**[opened_orders_tickets](opened_orders_tickets.md) 只返回 ticket 编号，适合快速轮询。

---

## 🔗 使用示例

### 1）未结订单表

打印当前所有未结订单的清晰快照。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'品种':<8} {'Type':<10} {'Lots':>6} {'Price':>10} {'Profit':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"浮动利润合计：{sum(o.profit for o in data.order_infos):+.2f}")
```

### 2）仅查看本交易机器人的订单

按 `magic_number` 筛选指定策略开立的订单。

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}：{len(mine)} 个订单，净 P/L {floating:+.2f}")
    return mine
```

### 3）按品种汇总净敞口

按品种汇总带方向的手数，查看实际方向性敞口（仅统计市价单）。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "long" if lots > 0 else "short" if lots < 0 else "flat"
        print(f"{sym:<8} {lots:+.2f} 手（{'多' if lots > 0 else '空' if lots < 0 else '无'}）")
    return dict(net)
```

---

## ⚠️ 常见问题

* **挂单尚无利润。**`*LIMIT` / `*STOP` 订单还未成交，因此 `profit` 为 0；不要将其计入敞口。
* **跳过余额/credit 记录。**这里可能会出现 `OO_OP_BALANCE` / `OO_OP_CREDIT`，但它们不是交易；计算手数或敞口时应排除。
* **SL/TP 为 0 表示“未设置”**，而不是价格为零。
* **快照。**列表反映调用时刻的状态；如需实时响应变化，请使用 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)。

---

## 🧪 测试建议

* **没有未结订单时。**`order_infos` 为空；表格应正常显示零合计。
* **存在未结市价单时。**新 ticket 会出现，且 `order_type == OO_OP_BUY` / `OO_OP_SELL`，`open_price` 数值合理。
* **Magic 筛选。**开立两个 magic 不同的订单，确认 `my_orders()` 只返回匹配的订单。

---

## 📚 另请参阅

* [未结订单 Ticket 列表](opened_orders_tickets.md)
* [订单历史](orders_history.md)
* [发送订单](../4. Trading_Operations/order_send.md)

* **返回：**[订单与历史记录 — 概览](Orders_History.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
