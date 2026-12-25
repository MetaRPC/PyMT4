# 对冲平仓

> 使用同一品种的反向订单平掉一个订单，一次操作即可抵消一组对冲仓位。

**API 信息：**

* **底层 API：** `MT4Account.order_close_by(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload：** `OrderCloseByData`

## 💬 要点速览

* **功能。**使用同一品种、方向相反的订单平掉一个订单，让两个订单相互抵消。
* **用途。**一次操作解除一组对冲仓位（同一品种的一笔买单和一笔卖单），无需分别平掉两边。
* **适用时机。**同一品种同时持有方向相反的订单，并希望将其相互抵消时。

---

## 🎯 用途

* 对两个方向相反的 ticket 执行对冲平仓
* 一次调用抵消一组对冲仓位
* 获取平仓后的价格和利润

---

## 方法签名

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload 消息：**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `ticket_to_close` | `int` | 要平掉的订单 ticket。 |
| `opposite_ticket_closing_by` | `int` | 用于执行对冲平仓的反向订单 ticket。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OrderCloseByData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `close_price` | `float` | 对冲平仓成交价格 |
| `profit` | `float` | 此操作实现的利润 |
| `close_time` / `close_time_utc` | `datetime` | 平仓时间（服务器时间 / UTC） |

---

## 🧩 注意事项与提示

* **两笔订单必须属于同一品种且方向相反。**例如同一品种的一笔 BUY 和一笔 SELL；对冲平仓会将二者抵消。
* **ticket 的顺序有意义。**`ticket_to_close` 是要平掉的订单；`opposite_ticket_closing_by` 是用于抵消它的反向订单。
* **经纪商支持情况不同。**并非所有经纪商都允许对冲平仓，且账户必须允许对冲；不支持时会抛出 `ApiExceptionMT4`。
* **替代方式：**如果无法使用对冲平仓，可分别通过 [order_close_delete](order_close_delete.md) 平掉两笔订单。
* **市场必须处于开市状态。**休市时会抛出 `ERR_MARKET_CLOSED`（132）。

---

## 🔗 使用示例

### 1）用一笔订单平掉另一笔

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"已用 #{opposite} 对 #{ticket} 执行对冲平仓：利润={res.profit:+.2f}，价格={res.close_price:.5f}")
    return res
```

### 2）抵消同一品种的对冲仓位

找到同一品种的一笔买单和一笔卖单，并让二者相互平仓。

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} 对冲已抵消：利润={res.profit:+.2f}")
        return res
    print(f"{symbol} 没有方向相反的订单对")
```

---

## ⚠️ 常见问题

* **必须是真正的反向订单对。**两笔订单应属于同一品种且方向相反，否则调用会被拒绝。
* **账户可能不允许对冲。**禁止对冲（或对冲平仓）的经纪商会抛出 `ApiExceptionMT4`；此时可改用 [order_close_delete](order_close_delete.md)。
* **市场休市。**休市期间调用会抛出 `ERR_MARKET_CLOSED`（132）。
* **错误通过异常报告，而不是返回码。**请用 `try/except` 处理。

---

## 🧪 测试建议

* **正常流程（市场开市且允许对冲）。**在同一品种上分别开立 0.01 手 BUY 和 SELL，再调用 `order_close_by`；两笔订单都应从 [opened_orders](../2. Orders_History/opened_orders.md) 的结果中消失。
* **不支持的情况。**在不允许对冲的经纪商账户上测试，确认调用会抛出异常，而不是静默无操作。
* **结果字段。**调用成功后应填充 `close_price` 和 `close_time`。

---

## 📚 另请参阅

* [发送订单](order_send.md)
* [平仓/删除订单](order_close_delete.md)
* [修改订单](order_modify.md)

* **返回：**[交易操作概览](Trading_Operations.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
