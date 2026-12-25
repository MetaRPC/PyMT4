# 订单历史

> 按时间范围、分页和排序方式获取已平仓（历史）订单，可用作交易日志。

**API 信息：**

* **底层 API：** `MT4Account.orders_history(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.AccountHelper`
* **RPC：** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload：** `OrdersHistoryData`

## 💬 核心要点

* **功能。**返回指定时间范围内的已平仓订单，每项都包含开仓/平仓价格与时间，以及已实现利润。
* **用途。**生成报告、分析 P/L、统计胜率和验证策略。
* **使用时机。**交易时段结束后，或需要复盘实际交易情况时。

---

## 🎯 用途

* 指定日期范围内的已平仓订单
* 每笔订单的开仓/平仓价格、开仓/平仓时间和已实现利润
* 对大量历史记录进行分页（`total_count`、`next_page_token`）
* 指定排序顺序

---

## 方法签名

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息（关键字段）：**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // 时间范围起点
  Timestamp input_to = 3;          // 时间范围终点
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload 消息：**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto 原始拼写（一个 s）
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | 排序方式；默认值为 `HISTORY_SORT_BY_CLOSE_TIME_DESC`。 |
| `from_time` | datetime，可选 | 时间范围起点（UTC）。 |
| `to_time` | datetime，可选 | 时间范围终点（UTC）。 |
| `page_number` | int，可选 | 从 0 开始的页码索引。 |
| `items_per_page` | int，可选 | 每页项目数。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OrdersHistoryData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | 当前页的已平仓订单 |
| `total_count` | `int` | 符合查询条件的订单总数（所有页合计） |
| `next_page_token` | `str` | 下一页的 token/cursor（按 token 分页时） |

每个 `HistoryOrderInfo` 数据项（在未结订单结构上增加平仓字段）：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `ticket` | `int` | 订单 ticket |
| `symbol` | `str` | 品种 |
| `order_type` | `OpenedOrderType` (`int`) | 操作类型（`OO_OP_*`） |
| `lots` | `float` | 交易量 |
| `open_price` / `close_price` | `float` | 入场 / 出场价格 |
| `stop_loss` / `take_profit` | `float` | SL / TP 价格（未设置时为 0） |
| `profit` | `float` | 已实现利润（不含 swap / commission） |
| `swap` / `commision` | `float` | 成本（注意 proto 拼写为 `commision`） |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | 入场 / 出场时间 |
| `magic_number` | `int` | Expert/magic 编号 |
| `comment` | `str` | 订单 comment |

---

## 🧱 相关 enum（来自 proto）

### `EnumOrderHistorySortType` — 输入参数 `sort_mode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | 按开仓时间升序 |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | 按开仓时间降序 |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | 按平仓时间升序 |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | 按平仓时间降序（默认） |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | 按 ticket ID 升序 |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | 按 ticket ID 降序 |

> `order_type` 使用的 `OpenedOrderType`（`OO_OP_*`）enum 与 [opened_orders](opened_orders.md) 相同。

---

## 🧩 注意事项与提示

* **限定时间范围。**同时传入 `from_time` 和 `to_time`；省略时会返回所有历史记录的默认页。
* **使用 `total_count` 控制分页。**该值是匹配结果总数；当 `page_number * items_per_page < total_count` 时继续遍历各页。
* **每笔交易的净结果**为 `profit + swap + commision`（成本通常为负数）。
* **余额/credit 记录。**与未结订单一样，结果中可能出现 `OO_OP_BALANCE` / `OO_OP_CREDIT`；统计交易数据时请跳过。
* **统计比率时优先使用 [trade_stats](../1. Account_Information/trade_stats.md)。**它会计算 profit factor、胜率和回撤；需要原始订单明细时再使用 `orders_history`。

---

## 🔗 使用示例

### 1）最近 30 天的已平仓交易表

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"最近 {days} 天内共有 {hist.total_count} 笔已平仓订单")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} 手 "
              f"{o.open_price:.5f}->{o.close_price:.5f}  净 P/L={net:+.2f}")
```

### 2）指定时间范围内的已实现 P/L 和胜率

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} 笔交易 | 已实现 P/L {realized:+.2f} | 胜率 {wr:.1f}%")
    return realized
```

### 3）遍历较长的历史记录

使用 `total_count` 和 `items_per_page` 遍历每一页。

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"已获取 {len(out)} / {res.total_count} 笔订单")
    return out
```

---

## ⚠️ 常见问题

* **费用需单独计入。**`profit` 不包含 `swap`/`commision`；要得到实际净值，需要将它们加上。
* **要获得有意义的结果，必须指定时间范围。**如果不传 `from_time`/`to_time`，返回的是默认页，而不是“全部”历史记录。
* **分页边界。**收集到 `total_count` 条记录（或某一页为空）后应停止，以免陷入无限循环。
* **Proto 中的拼写：**`commision`（只有一个 s）。

---

## 🧪 测试建议

* **指定时间范围。**在有历史记录的模拟账户上，`len(orders_info) <= total_count`，且时间戳应落在 `[from_time, to_time]` 范围内。
* **完整交易流程。**开仓后再平仓，然后查询覆盖当前时间的范围；结果中应包含该 ticket，并带有 `close_time` 和已实现的 `profit`。
* **分页。**当 `items_per_page` 小于 `total_count` 时，合并各页结果应得到完整数据集，且没有重复项。

---

## 📚 另请参阅

* [当前未结订单](opened_orders.md)
* [当前未结订单的 Ticket](opened_orders_tickets.md)
* [交易统计](../1. Account_Information/trade_stats.md)

* **返回：**[订单与历史记录概览](Orders_History.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
