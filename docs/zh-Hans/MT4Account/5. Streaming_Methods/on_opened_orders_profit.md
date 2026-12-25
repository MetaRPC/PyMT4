# 未结订单盈亏流

> 定时推送未结订单的实时 P/L，同时附带账户快照。

**API 信息：**

* **底层 API：** `MT4Account.on_opened_orders_profit(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> OnOpenedOrdersProfitReply stream`
* **Payload：** `OnOpenedOrdersProfitData`

## 💬 要点速览

* **功能。**每隔 `timer_period_milliseconds` 返回每笔未结订单当前的浮动 P/L。
* **用途。**无需轮询即可监控实时浮动 P/L，可用于风险面板、移动止损和退出逻辑。
* **适用时机。**实时监控 P/L 或自动执行止盈目标时使用；通过 `cancellation_event` 控制 stream。

---

## 🎯 用途

* 实时获取每笔订单的利润
* 控制事件推送间隔
* 每次更新同时获取账户快照

---

## 方法签名

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload 消息：**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index、comment、commission、expiration、magic_number、open_time、swap
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | 更新推送间隔。默认值为 1000。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后停止 stream。 |

---

## ⬆️ 输出 — `OnOpenedOrdersProfitData` 异步生成器

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 事件组类型 |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | 带实时 P/L 的未结订单 |

每个 `OnOpenedOrdersProfitOrderInfo` 包含 `ticket`、`symbol`、`order_profit`、`lots`、`open_price`、`stop_loss`、`take_profit` 和 `type`（`SUB_ORDER_OPERATION_TYPE`）。

---

## 🧱 相关 enum（来自 proto）

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — 字段 `type`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `OrderProfit` | 0 | 利润更新事件组 |
| `OrderUpdate` | 1 | 订单生命周期变化 |

### `SUB_ORDER_OPERATION_TYPE` — 订单 `type`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | 市价 BUY |
| `SUB_OP_SELL` | 1 | 市价 SELL |
| `SUB_OP_BUYLIMIT` | 2 | BUY LIMIT |
| `SUB_OP_SELLLIMIT` | 3 | SELL LIMIT |
| `SUB_OP_BUYSTOP` | 4 | BUY STOP |
| `SUB_OP_SELLSTOP` | 5 | SELL STOP |

> 通过 `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` 和 `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` 访问。

---

## 🧩 注意事项与提示

* **利润字段名是 `order_profit`，**不是 `profit`。
* **由 timer 定时推送。**更新按 `timer_period_milliseconds` 到达，与 Tick 无关；因此即使价格没有变化，也会收到 P/L 更新。
* **订单操作 enum 与 [on_trade](on_trade.md) 相同。**订单 `type` 使用 `SUB_ORDER_OPERATION_TYPE`（`SUB_OP_*`）。
* **市场休市时仍可运行，**因为它会按 timer 重新计算当前订单价值；但没有价格变化时，P/L 也不会变动。
* **始终传入 `cancellation_event`，**并调用 `.set()` 停止 stream；参见 [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。

---

## 🔗 使用示例

### 1）实时查看每笔订单的 P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2）总浮动亏损超过限额时提醒

汇总浮动 P/L 超过亏损限额时停止监控并发出提醒。

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"浮动 P/L：{total:+.2f}")
        if total <= max_loss:
            print(f"[ALERT] 浮动 P/L {total:.2f} <= {max_loss} — 请降低风险！")
            cancel.set()
            break
```

### 3）达到利润目标时平仓

监控 stream，订单利润达到目标后平掉对应 ticket。

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} 已达到目标 {target:.2f}，已平仓")
                cancel.set()
                return
```

---

## ⚠️ 常见问题

* **字段名是 `order_profit`，**不是 `profit`；写错会导致常见的 `AttributeError`。
* **不取消会造成资源泄漏。**停止时设置 `cancellation_event`。
* **在循环中执行操作。**可以在 stream 循环中平仓/修改订单，但每次处理应尽量轻量。
* **账户没有未结订单时。**`opened_orders_with_profit_updated` 为空。

---

## 🧪 测试建议

* **存在未结订单时。**每次更新都会列出未结 ticket；`order_profit` 会随价格变化。
* **总额核对。**`order_profit` 的合计应与 [account_summary](../1. Account_Information/account_summary.md) 中的 `equity − balance` 大致相符。
* **正常停止。**调用 `cancellation_event.set()` 后循环应结束，且不遗留 task。

---

## 📚 另请参阅

* [未结订单 Ticket 流](on_opened_orders_tickets.md)
* [交易事件流](on_trade.md)
* [账户摘要](../1. Account_Information/account_summary.md)
* [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **返回：**[Streaming 方法概览](Streaming_Methods.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
