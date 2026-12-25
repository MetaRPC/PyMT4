# 最新报价

> 获取单个品种的最新报价——包括 Bid、Ask、当日最高/最低价和时间戳。

**API 信息：**

* **底层 API：** `MT4Account.quote(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.MarketInfo`
* **RPC：** `Quote(QuoteRequest) -> QuoteReply`
* **Payload：** `QuoteData`

## 💬 要点速览

* **功能。**一次性读取一个品种的价格：当前 `bid`/`ask`、本交易时段的 `high`/`low`，以及报价时间。
* **用途。**下单或管理订单前查看市场价格。
* **适用时机。**只需读取一次报价时使用。需要持续接收行情时，请使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。

---

## 🎯 用途

* 获取品种当前的 Bid / Ask
* 获取本交易时段的最高价 / 最低价
* 获取报价时间戳（服务器时间 / UTC）
* 计算 Spread 并检查品种是否可交易

---

## 方法签名

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload 消息：**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // 本交易时段最高价
  double low = 6;       // 本交易时段最低价
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbol` | `str` | 品种名称，例如 `"EURUSD"`。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `QuoteData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `symbol` | `str` | 品种名称 |
| `bid` | `float` | 当前 Bid（以此价格卖出） |
| `ask` | `float` | 当前 Ask（以此价格买入） |
| `high` / `low` | `float` | 本交易时段最高价 / 最低价 |
| `date_time` / `date_time_utc` | `datetime` | 报价时间（服务器时间 / UTC） |

---

## 🧩 注意事项与提示

* **Spread = `ask − bid`。**这是价格差；如需换算成 pip 数，请用它除以该品种的 pip 大小。
* **买入看 Ask，卖出看 Bid。**市价买单通常在 `ask` 附近成交，市价卖单通常在 `bid` 附近成交；Spread 是进场时立即产生的成本。
* **时间字段名是 `date_time`**（不是 `time`）。其类型为 protobuf Timestamp，可通过 `.ToDatetime()` 转换。
* **每次调用查询一个品种。**查询多个品种请使用 [quote_many](quote_many.md)；需要实时行情流请使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。
* **Market Watch。**如果经纪商没有返回价格，可能需要先选择该品种；参见 [symbol_select](symbol_select.md)。

---

## 🔗 使用示例

### 1）查看 Bid、Ask 和 Spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: Bid={q.bid:.5f} Ask={q.ask:.5f} Spread={spread:.5f}")
    return q
```

### 2）仅在 Spread 较小时交易

进场前调用此检查；Spread 异常扩大时（例如新闻发布期间或流动性较低的时段）跳过交易。

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: Spread {spread:.5f} > {max_spread:.5f} — 跳过进场")
        return False
    return True

# 用法：if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3）当前价格处于今日区间的什么位置？

计算当前中间价在本交易时段最高价和最低价之间的位置（0% = 最低价，100% = 最高价）。

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: 中间价={mid:.5f}，区间=[{q.low:.5f}, {q.high:.5f}]，位于区间的 {pct:.0f}% 处")
    return pct
```

---

## ⚠️ 常见问题

* **这是快照，不是行情流。**返回的是调用时的价格；不要用紧密循环反复轮询。实时更新请使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。
* **Spread 的单位是价格。**跨品种比较前，应按各自的 pip 大小换算成 pip 数（参见 [symbol_params_many](symbol_params_many.md)）。
* **尚未选择的品种。**某些经纪商会在品种尚未加入 Market Watch 时返回 error 或空价格。

---

## 🧪 测试建议

* **正常情况。**`ask >= bid` 且二者均为正数；交易时段内通常满足 `low <= bid <= high`。
* **未知品种。**传入无效名称时应抛出 `ApiExceptionMT4`，而不是静默返回零值。
* **Spread 检查。**`spread_ok()` 在 `max_spread` 很小时返回 `False`，阈值足够宽松时返回 `True`。

---

## 📚 另请参阅

* [多个品种的报价](quote_many.md)
* [报价历史（OHLC）](quote_history.md)
* [品种 Tick 流](../5. Streaming_Methods/on_symbol_tick.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
