# 平仓/删除订单

> 一次调用即可全部或部分平掉市价单，或删除挂单。

**API 信息：**

* **底层 API：** `MT4Account.order_close_delete(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload：** `OrderCloseDeleteData`

## 💬 要点速览

* **功能。**全部或部分平掉已成交的市价单，或删除尚未成交的挂单；服务器会根据订单类型选择相应操作。
* **用途。**平仓离场、部分止盈或取消挂单。
* **适用时机。**止盈/止损、分批平仓或清理订单时使用。MT4Sugar 的 `close` / `close_all` / `cancel_pendings` 对这些操作进行了封装。

---

## 🎯 用途

* 全部平掉市价单
* 部分平掉市价单（传入 `lots`）
* 删除挂单
* 通过 `mode` 判断实际执行的操作

---

## 方法签名

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // 部分平仓手数；全部平仓时省略
  double closing_price = 3;   // 市价单的平仓价格（可选）
  int32 slippage = 4;
}
```

**Payload 消息：**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // 实际执行的操作
  string history_order_comment = 2;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `order_ticket` | `int` | 要平仓或删除的订单 ticket。 |
| `lots` | float，可选 | 部分平仓的手数；全部平仓时省略。 |
| `closing_price` | float，可选 | 市价单的平仓价格。 |
| `slippage` | int，可选 | 最大滑点，单位为 points。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OrderCloseDeleteData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode`（`int`） | 市价单已平仓，还是挂单已删除 |
| `history_order_comment` | `str` | 结果对应的历史/平仓 comment |

---

## 🧱 相关 enum（来自 proto）

### `OrderCloseDeleteMode` — 字段 `mode`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | 市价单已平仓 |
| `OCD_PENDING_ORDER` | 1 | 挂单已删除 |

> 通过 `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` 访问。

---

## 🧩 注意事项与提示

* **一次调用处理两种操作。**无需指定平仓还是删除；服务器会根据订单类型执行，并通过 `mode` 报告结果。
* **部分平仓。**传入小于订单当前手数的 `lots`；剩余部分会作为单独的 ticket 继续保持未结状态。
* **删除挂单时 `lots` 无效。**挂单会被整体删除。
* **平掉市价单时市场必须开市。**周末或休市期间会抛出 `ERR_MARKET_CLOSED`（132）。
* **批量退出。**需要处理多笔订单时，请使用 MT4Sugar 的 `close_all` / `cancel_pendings`，不要手动循环调用此方法。

---

## 🔗 使用示例

### 1）全部平掉一笔订单

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "市价单已平仓" if res.mode == 0 else "挂单已删除"
    print(f"#{ticket}：{kind}")
    return res
```

### 2）部分平仓（分批退出）

平掉一半仓位，另一半继续持有。

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}：已平 {half} 手，剩余部分继续持有")
```

### 3）平掉某个品种的所有订单

获取当前未结订单，再逐笔处理匹配的 ticket。

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"已平仓 #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} 平仓失败：{e}")
```

---

## ⚠️ 常见问题

* **市场休市。**休市时平掉市价单会触发 `ERR_MARKET_CLOSED`（132）；通常仍可删除挂单。
* **部分平仓限制。**`lots` 必须符合该品种的交易量步长，且不能大于订单当前手数。
* **失败通过异常报告，而不是返回码。**失败时会抛出 `ApiExceptionMT4`；请用 `try/except` 处理。
* **订单可能已平仓。**如果 ticket 对应的订单已不存在，再次平仓会抛出异常；清理循环应能处理这种情况。

---

## 🧪 测试建议

* **完整流程（市场开市）。**先调用 [order_send](order_send.md) 下单，再调用 `order_close_delete`；结果应为 `mode == OCD_MARKET_ORDER`，且该 ticket 会从 [opened_orders](../2. Orders_History/opened_orders.md) 的结果中消失。
* **删除挂单。**创建一笔挂单并删除；结果应为 `mode == OCD_PENDING_ORDER`。
* **部分平仓。**平掉 0.02 手仓位的一部分，并确认剩余 0.01 手仍处于未结状态。

---

## 📚 另请参阅

* [发送订单](order_send.md)
* [修改订单](order_modify.md)
* [对冲平仓](order_close_by.md)

* **返回：**[交易操作概览](Trading_Operations.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
