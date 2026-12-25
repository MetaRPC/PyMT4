# 交易事件流

> 实时异步 stream，用于接收订单开立、更新和移除等交易事件。

**API 信息：**

* **底层 API：** `MT4Account.on_trade(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnTrade(OnTradeRequest) -> OnTradeReply stream`
* **Payload：** `OnTradeData`

## 💬 要点速览

* **功能。**订单生命周期发生变化时，async generator 会产出事件，例如新建、修改、平仓或移除。
* **用途。**无需轮询即可立即响应订单活动，适用于监控、复制交易和仪表板。
* **适用时机。**任何围绕订单的事件驱动逻辑；通过 `cancellation_event` 控制 stream。

---

## 🎯 用途

* 接收订单新建、更新和移除事件
* 获取每笔订单的操作类型（`SUB_OP_*`）
* 获取事件组类型（利润更新或订单更新）
* 每个事件附带账户快照

---

## 方法签名

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OnTradeRequest {}
```

**Payload 消息：**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // 每项包含 previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index、is_history、comment、commission、magic_number、open_time、swap、close_price、close_time、account_login
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event，可选 | 设置后停止 stream。 |

---

## ⬆️ 输出 — `OnTradeData` 异步生成器

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 事件组类型（利润更新或订单更新） |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | 新开立/创建的订单 |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | 已更改订单（`.previous` / `.current`） |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | 已平仓/删除的订单 |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | 已转入历史记录的订单 |

每个 `OnTradeOrderInfo` 包含 `ticket`、`symbol`、`lots`、`open_price`、`stop_loss`、`take_profit`、`order_profit` 和 `type`（`SUB_ORDER_OPERATION_TYPE`）。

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

> 通过 `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` 和 `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` 访问。

---

## 🧩 注意事项与提示

* **每个事件包含四类订单变化。**`event_data` 将变化分为 `new_orders`、`updated_orders`、`removed_orders` 和 `new_history_orders`；按需遍历相应列表。
* **更新事件包含变更前后数据。**每个 `updated_orders` 项都有 `.previous` 和 `.current`（均为 `OnTradeOrderInfo`）；比较二者即可准确识别变化内容，例如 SL/TP。
* **订单操作 enum 与下单方法不同。**stream 使用 `SUB_OP_*`（`SUB_ORDER_OPERATION_TYPE`），而 [order_send](../4. Trading_Operations/order_send.md) 使用 `OC_OP_*`；操作含义相同，但 enum 不同。
* **始终传入 `cancellation_event`，**并调用 `.set()` 停止 stream；参见 [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。
* **没有交易活动就不会有事件。**预期长时间安静时，应设置 timeout，避免无限等待。

---

## 🔗 使用示例

### 1）记录新订单

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[NEW] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol}，价格 {o.open_price:.5f}")
```

### 2）监控 SL/TP 变化

比较 `previous` / `current`，准确报告发生变化的值。

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[MOD] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}→{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}→{cur.take_profit:.5f}")
```

### 3）任何订单平仓时触发 callback

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ 常见问题

* **enum 类型错误。**此处订单操作使用 `SUB_OP_*`，而不是 `OC_OP_*`；混用会导致值不匹配。
* **不取消会造成资源泄漏。**始终通过 `cancellation_event` 停止 stream。
* **安静时段。**没有交易活动就没有事件；不要无限等待，请设置 timeout。
* **更新应比较变更前后值。**比较 `previous` 和 `current`，不要自行假设具体变化内容。

---

## 🧪 测试建议

* **市场开市时。**订阅期间开立并平掉一笔 0.01 手订单；应先在 `new_orders` 中看到，再出现在 `removed_orders` 中。
* **修改订单。**修改订单的 SL，并确认其出现在 `updated_orders` 中，且 `previous` / `current` 不同。
* **正常停止。**调用 `cancellation_event.set()` 后，`async for` 应结束且不遗留 task。

---

## 📚 另请参阅

* [品种 Tick 流](on_symbol_tick.md)
* [未结订单盈亏流](on_opened_orders_profit.md)
* [发送订单](../4. Trading_Operations/order_send.md)
* [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **返回：**[Streaming 方法概览](Streaming_Methods.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
