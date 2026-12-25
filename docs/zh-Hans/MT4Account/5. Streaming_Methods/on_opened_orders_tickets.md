# 未结订单 Ticket 流

> 定期推送当前未结订单 ticket 列表，包括持仓和挂单。

**API 信息：**

* **底层 API：** `MT4Account.on_opened_orders_tickets(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.SubscriptionService`
* **RPC：** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> OnOpenedOrdersTicketsReply stream`
* **Payload：** `OnOpenedOrdersTicketsData`

## 💬 要点速览

* **功能。**轻量 heartbeat；每隔 `pull_interval_milliseconds` 返回当前未结持仓和挂单的 ticket 列表。
* **用途。**以较低开销监控“当前有哪些未结订单”，无需不断获取完整订单详情。
* **适用时机。**检测状态变化和确认连接存活。发现变化后，再调用 [opened_orders](../2. Orders_History/opened_orders.md) 获取完整详情。

---

## 🎯 用途

* 分别获取持仓和挂单的 ticket 列表
* 设置服务器端采样间隔
* 为监控循环提供精简 Payload

---

## 方法签名

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload 消息：**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | 服务器采样 ticket 列表的间隔。默认值为 500。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后停止 stream。 |

---

## ⬆️ 输出 — `OnOpenedOrdersTicketsData` 异步生成器

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | 未结持仓（市价单）的 ticket |
| `pending_order_tickets` | `list[int]` | 挂单 ticket |
| `server_time` / `server_time_utc` | `datetime` | 采样时间（服务器时间 / UTC） |

---

## 🧩 注意事项与提示

* **持仓与挂单分开返回，**而一次性调用 [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) 返回的是一组扁平列表。
* **合理设置 `pull_interval_milliseconds`。**500 ms 响应较快；策略不需要频繁更新时可调大（例如 2000），减少请求活动。
* **检测到变化后再获取详情。**ticket 集合变化时调用一次 [opened_orders](../2. Orders_History/opened_orders.md)；不要通过 stream 持续获取完整详情。
* **始终传入 `cancellation_event`，**并调用 `.set()` 停止 stream；参见 [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)。
* **市场休市时 heartbeat 仍会工作，**因为它采样的是当前状态，而不是 Tick。

---

## 🔗 使用示例

### 1）定期查看未结 ticket

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"持仓={list(ev.position_tickets)}，挂单={list(ev.pending_order_tickets)}")
```

### 2）检测持仓开立/平仓

比较连续两次采样结果，只在发生变化时处理。

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("新开：", now - prev, "已平：", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3）有新挂单时作出响应

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ 常见问题

* **这里只返回 ID。**没有价格或利润；需要详情时请调用 [opened_orders](../2. Orders_History/opened_orders.md)。
* **不取消会造成资源泄漏。**停止时设置 `cancellation_event`。
* **采样间隔需要权衡。**`pull_interval_milliseconds` 太小会产生过多请求，太大则更新滞后；应根据实际需求调整。

---

## 🧪 测试建议

* **已有订单。**存在未结订单时，`position_tickets` 应与一次性调用 [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) 的结果相符。
* **检测变化。**开立后平掉一笔订单，确认差异检测分别报告一次新开和一次平仓。
* **正常停止。**调用 `cancellation_event.set()` 后循环应结束，且不遗留 task。

---

## 📚 另请参阅

* [未结订单 Ticket 列表](../2. Orders_History/opened_orders_tickets.md)
* [未结订单盈亏流](on_opened_orders_profit.md)
* [gRPC Stream 管理](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **返回：**[Streaming 方法概览](Streaming_Methods.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
