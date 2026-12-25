# 发送订单

> 发送市价单或挂单——这是开仓交易的底层入口。

**API 信息：**

* **底层 API：** `MT4Account.order_send(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.TradingHelper`
* **RPC：** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload：** `OrderSendData`

## 💬 要点速览

* **功能。**开立市价单或挂单，并可设置 SL/TP、comment 和 magic。
* **用途。**在底层直接控制订单的每个字段。
* **适用时机。**需要直接控制订单参数时使用。若需按 pip 设置 SL/TP、规范化价格/手数并按风险计算仓位，建议使用 MT4Sugar 的 `buy_market`、`buy_limit` 等封装方法。

---

## 🎯 用途

* 开立市价单（BUY / SELL）
* 创建挂单（LIMIT / STOP）
* 设置 SL / TP、comment 和 magic number
* 设置滑点和挂单到期时间

---

## 方法签名

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // （另有 expiration_utc）
}
```

**Payload 消息：**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbol` | `str` | 品种名称。 |
| `operation_type` | `OrderSendOperationType` | 买入/卖出、市价或挂单类型（参见 enum）。 |
| `volume` | `float` | 手数。 |
| `price` | float，可选 | 入场价格——挂单必须提供；市价单可省略。 |
| `slippage` | int，可选 | 最大滑点，单位为 points（用于市价单）。 |
| `stoploss` | float，可选 | 止损价格（不设时传 0 或省略）。 |
| `takeprofit` | float，可选 | 止盈价格（不设时传 0 或省略）。 |
| `comment` | str，可选 | 订单 comment。 |
| `magic_number` | int，可选 | 用于标记订单的 EA/magic ID。 |
| `expiration` | datetime，可选 | 挂单到期时间。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `OrderSendData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `ticket` | `int` | 新订单的 ticket |
| `volume` | `float` | 成交/挂单手数 |
| `price` | `float` | 成交价格（市价单）或挂单价格 |
| `open_time` / `open_time_utc` | `datetime` | 开仓/挂单时间（服务器时间 / UTC） |

> 调用失败时会抛出 `ApiExceptionMT4`。请查看 `e.error.mql_error_int_code` / `e.error.mql_error_description`（参见 [返回码参考](../../All_Guides/RETURN_CODES_REFERENCE.md)）。

---

## 🧱 相关 enum（来自 proto）

### `OrderSendOperationType` — 输入参数 `operation_type`

| 常量 | 值 | 含义 |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | 市价 BUY |
| `OC_OP_SELL` | 1 | 市价 SELL |
| `OC_OP_BUYLIMIT` | 2 | BUY LIMIT（低于当前价格的挂单） |
| `OC_OP_SELLLIMIT` | 3 | SELL LIMIT（高于当前价格的挂单） |
| `OC_OP_BUYSTOP` | 4 | BUY STOP（高于当前价格的挂单） |
| `OC_OP_SELLSTOP` | 5 | SELL STOP（低于当前价格的挂单） |

> 通过 `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` 访问。

---

## 🧩 注意事项与提示

* **区分市价单和挂单。**`OC_OP_BUY` / `OC_OP_SELL` 会立即成交（`price` 可省略）；`*LIMIT` / `*STOP` 类型属于挂单，必须提供 `price`。
* **SL/TP 使用绝对价格。**`stoploss` / `takeprofit` 是价格，不是 pip 距离。应遵守品种的 `TradeStopsLevel`（参见 [symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)），否则会触发 `ERR_INVALID_STOPS`（130）。
* **先规范化参数。**将 `volume` 按 `VolumeStep` 取整，将价格按 `Digits` 取整；MT4Sugar 会自动处理。
* **使用 `magic_number` 标记订单。**之后可通过该字段在 [opened_orders](../2. Orders_History/opened_orders.md) 中识别“自己的”订单。
* **成功时返回 ticket。**此方法没有数值型 `returned_code`（那是 MT5 的行为）；错误通过异常报告。

---

## 🔗 使用示例

> ⚠️ 以下示例会在当前连接的（模拟）账户上创建真实订单。请使用 0.01 手，并在测试后清理订单。

### 1）开立市价 BUY

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"已开仓 #{res.ticket}，{res.volume} 手，价格 {res.price:.5f}")
    return res.ticket
```

### 2）带 SL/TP、comment 和 magic 的市价 SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 空单上方 20 pips
    tp = round(q.bid - 0.0030, 5)   # 下方 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="模拟卖出", magic_number=777,
    )
    print(f"已开仓 #{res.ticket}，SL={sl}，TP={tp}")
    return res.ticket
```

### 3）在当前价格下方设置 BUY LIMIT

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 低于当前 Ask 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"已设置 BUY LIMIT #{res.ticket}，价格 {price}")
    return res.ticket
```

### 4）带 error-handling 的安全下单

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("资金不足")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP 距离价格过近")
        else:
            print(f"下单被拒：{e.error.mql_error_description}（{code}）")
        return None
```

---

## ⚠️ 常见问题

* **挂单必须提供 `price`。**对 `*LIMIT` / `*STOP` 类型省略该参数会导致下单失败。
* **SL/TP 是价格值。**它们必须符合 `TradeStopsLevel`；距离过近会触发 `ERR_INVALID_STOPS`（130）。
* **手数/价格未规范化。**不符合经纪商步长或小数位要求的数值会被拒绝（`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129）。
* **拒单通过异常报告，**而不是返回码；交易调用始终应使用 `try/except ApiExceptionMT4` 处理。
* **清理模拟账户订单。**使用 [order_close_delete](order_close_delete.md) 平掉刚创建的订单。

---

## 🧪 测试建议

* **正常流程（模拟账户）。**发送 0.01 手市价 BUY 应返回正数 `ticket`；该 ticket 应出现在 [opened_orders](../2. Orders_History/opened_orders.md) 中。
* **完整流程。**开仓后调用 [order_close_delete](order_close_delete.md) 平仓；该 ticket 应从 `opened_orders` 结果中消失。
* **失败流程。**发送超出允许范围的手数，确认会抛出 `ApiExceptionMT4`，且 `mql_error_int_code` 有合理值。

---

## 📚 另请参阅

* [修改订单](order_modify.md)
* [平仓/删除订单](order_close_delete.md)
* [对冲平仓](order_close_by.md)
* [未结订单](../2. Orders_History/opened_orders.md)

* **返回：**[交易操作概览](Trading_Operations.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
