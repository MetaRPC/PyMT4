# 未结订单 Ticket 列表

> 仅返回当前未结订单的 ticket 编号——轮询“目前有哪些未结订单”的最轻量方式。

**API 信息：**

* **底层 API：** `MT4Account.opened_orders_tickets(...)` （定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.AccountHelper`
* **RPC：** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload：** `OpenedOrdersTicketsData`

## 💬 核心要点

* **功能。**返回未结订单 ticket 编号的简单列表——不含价格或利润，只有 ID。
* **用途。**以最小 payload 高频检查“是否有未结订单 / 列表是否变化”。
* **使用时机。**用于轮询循环。需要订单详情时，调用 [opened_orders](opened_orders.md)。

---

## 🎯 用途

* payload 最小——仅返回 ticket ID
* 适合在紧密循环中频繁调用
* 与 [opened_orders](opened_orders.md) 搭配，仅在订单发生变化时获取详情

---

## 方法签名

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload 消息：**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // 未结订单 ticket（市价单 + 挂单）
}
```

---

## 🔽 输入

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OpenedOrdersTicketsData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `tickets` | `list[int]` | 所有未结订单的 ticket 编号（市价单 + 挂单） |

---

## 🧩 注意事项与提示

* **统一列表。**不同于流式方法 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)（它会区分持仓与挂单），此方法返回的 `tickets` 列表同时包含两者。
* **用 set 做差集。**将列表转换为 `set`，与上次轮询结果比较，即可发现新开或已平仓的订单。
* **仅在变化时获取详情。**轮询此方法；当 set 发生变化时，再调用一次 [opened_orders](opened_orders.md) 获取详情，比每个 tick 都拉取完整详情轻量得多。

---

## 🔗 使用示例

### 1）是否有未结订单？

用一行代码检查是否有未结订单以及当前敞口。

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2）检测两次轮询之间新开或平仓的订单

比较两次快照，仅在未结订单集合变化时作出响应。

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("新开订单：", sorted(opened))
        if closed:
            print("已平仓订单：", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3）轻量轮询，变化时获取详情

仅在 ticket 集合确实发生变化时，才获取完整订单详情。

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # 仅在需要时调用一次获取详情
        print(f"当前有 {len(details.order_infos)} 个未结订单")
        return now, details
    return now, None
```

---

## ⚠️ 常见问题

* **仅包含 ID。**这里没有价格、SL/TP 或利润信息，不要只根据此调用结果作风险判断。
* **市价单和挂单混在一起。**列表不会指出哪些 ticket 已成交、哪些仍在等待；请调用 [opened_orders](opened_orders.md) 查看。
* **没有未结订单时列表为空。**无未结订单 → 返回空 `tickets` 列表。

---

## 🧪 测试建议

* **没有未结订单时。**`tickets` 为空。
* **开立订单后。**新 ticket 会出现在 `tickets` 中，并与 [order_send](../4. Trading_Operations/order_send.md) 返回的 ticket 一致。
* **差集逻辑。**在两次轮询之间开立再平掉一个订单，确认变化检测器分别报告一次新开和一次平仓。

---

## 📚 另请参阅

* [未结订单](opened_orders.md)
* [订单历史](orders_history.md)
* [未结订单 Ticket 流](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **返回：**[订单与历史记录 — 概览](Orders_History.Overview.md) · [MT4Account — 总览](../MT4Account.Master.Overview.md)
