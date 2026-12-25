# 修改订单

> 修改现有订单的 SL、TP、挂单价格或到期时间。

**API 信息：**

* **底层 API：** `MT4Account.order_modify(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload：** `OrderModifyData`

## 💬 要点速览

* **功能。**更新现有订单的 SL/TP；对于挂单，还可以修改入场价格和到期时间。
* **用途。**无需平仓即可管理当前订单，例如移动止损、保本和调整挂单价格。
* **适用时机。**需要调整保护价或挂单价格时使用。MT4Sugar 的 `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` 是对此方法的封装。

---

## 🎯 用途

* 修改当前订单的 SL / TP
* 调整挂单价格
* 修改挂单到期时间

---

## 方法签名

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // 挂单价格
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // （另有 new_expiration_utc）
}
```

**Payload 消息：**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `order_ticket` | `int` | 要修改的订单 ticket。 |
| `new_price` | float，可选 | 新的挂单价格（对已成交的市价单无效）。 |
| `new_stop_loss` | float，可选 | 新的 SL 价格。 |
| `new_take_profit` | float，可选 | 新的 TP 价格。 |
| `new_expiration` | datetime，可选 | 新的到期时间（用于挂单）。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OrderModifyData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | 修改成功时为 True |

> 调用失败时会抛出 `ApiExceptionMT4`。例如，SL/TP 距离过近会触发 `ERR_INVALID_STOPS`（130）；未发生变化或订单离市场价格过近时，可能触发 `ERR_NO_RESULT` / `ERR_TRADE_MODIFY_DENIED`（145）。

---

## 🧩 注意事项与提示

* **传入价格，不是 pip 数。**`new_stop_loss` / `new_take_profit` 是绝对价格；请自行从 pip 换算（或使用 MT4Sugar 的 `modify_sl_tp_by_pips`）。
* **只传入需要修改的字段。**仅填写要更新的参数，其余保持 `None`。
* **遵守 Stops 级别。**新的 SL/TP 与价格之间至少要相隔 `TradeStopsLevel` 个 points（参见 [symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)）。
* **区分挂单和市价单。**`new_price` / `new_expiration` 只适用于挂单；市价单成交后应修改 SL/TP。
* **有些经纪商会将无实际变化的调用视为错误。**重新提交相同值可能抛出异常，而不是静默成功；只有在值确实变化时才调用。

---

## 🔗 使用示例

### 1）为订单设置 SL 和 TP

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("已修改" if res.order_was_modified else "没有变化")
    return res.order_was_modified
```

### 2）跟踪止损（只移动 SL）

多单价格上涨时上调止损；此示例执行一次移动。

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # 用于 BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL → {new_sl}")
```

### 3）调整挂单价格

将尚未成交的 BUY LIMIT 移到新价位。

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ 常见问题

* **传入的是绝对价格。**SL/TP/price 都是价格，不是距离；调用前应先计算好具体价格。
* **止损距离过近。**违反 `TradeStopsLevel` 会触发 `ERR_INVALID_STOPS`（130）。
* **调用没有变化。**重复提交相同值可能抛出异常（`ERR_TRADE_MODIFY_DENIED` 145 / no result）；调用前先检查值是否变化。
* **失败通过异常报告，而不是返回码。**失败时会抛出 `ApiExceptionMT4`；请用 `try/except` 处理。

---

## 🧪 测试建议

* **正常流程（市场开市）。**修改未结订单的 SL/TP 后应返回 `order_was_modified == True`，且新值应出现在 [opened_orders](../2. Orders_History/opened_orders.md) 的结果中。
* **SL 距离过近。**将止损设在 `TradeStopsLevel` 范围内，应触发 `ERR_INVALID_STOPS`（130）。
* **无变化。**再次提交相同的 SL/TP 可能返回 False 或抛出异常；应确认代码能处理两种情况。

---

## 📚 另请参阅

* [发送订单](order_send.md)
* [平仓/删除订单](order_close_delete.md)
* [未结订单](../2. Orders_History/opened_orders.md)

* **返回：**[交易操作概览](Trading_Operations.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
