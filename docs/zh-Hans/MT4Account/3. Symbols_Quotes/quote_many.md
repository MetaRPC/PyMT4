# 批量获取报价

> 一次调用即可获取多个品种的最新报价。

**API 信息：**

* **底层 API：** `MT4Account.quote_many(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.MarketInfo`
* **RPC：** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload：** `QuoteManyData`

## 💬 要点速览

* **功能。**批量读取价格——一次调用为每个请求的品种返回一条 `QuoteData`。
* **用途。**查询一组品种时只需一次往返，而不用分别调用 N 次 [quote](quote.md)。
* **适用场景。**行情面板、多品种策略，以及相关性/Spread 扫描。

---

## 🎯 用途

* 一次获取多个品种的报价
* 比循环调用 [quote](quote.md) 减少往返次数
* 每个品种返回的字段与单独查询报价相同

---

## 方法签名

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload 消息：**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // 每个品种对应一条 QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 品种名称，例如 `["EURUSD", "GBPUSD"]`。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `QuoteManyData`

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | 每个请求品种对应一条报价 |

每条 `QuoteData` 包含 `symbol`、`bid`、`ask`、`high`、`low`、`date_time` / `date_time_utc`；字段说明参见 [quote](quote.md)。

---

## 🧩 注意事项与提示

* **多个品种优先用此方法批量查询。**一次 `quote_many` 调用比 N 次 `quote` 调用往返更少，而且得到的快照时间更一致。
* **按 `symbol` 匹配结果，不要按位置匹配。**使用 `q.symbol` 建立索引，不要假定响应顺序与请求顺序一致。
* **返回结构与单个报价相同。**Spread 为 `ask − bid`，时间字段是 protobuf Timestamp。
* **品种数量较多时。**一次请求多个品种没有问题，但只传入实际需要的品种即可。

---

## 🔗 使用示例

### 1）将一组报价整理成字典

按品种名称建立索引，因此查找不受返回顺序影响。

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} Bid={bid} Ask={ask}")
    return by_symbol
```

### 2）按 Spread 给品种排序

找出当前进场成本最低和最高的品种。

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} Spread={sp:.5f}")
    return rows
```

### 3）刷新自选列表快照

在仪表板每次刷新时一次性获取整个自选列表的报价。

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} 中间价={mid:.5f}（Bid {q.bid:.5f} / Ask {q.ask:.5f}）")
```

---

## ⚠️ 常见问题

* **不要假定返回顺序。**按 `q.symbol` 建立映射；响应列表顺序可能与请求不同，而且未知品种可能不会出现在结果中。
* **这是快照，不是行情流。**持续接收更新请对一组品种使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。
* **不同品种的 Spread 不宜直接比较。**比较不同 pip 大小的品种时，应先换算成点数（使用 [symbol_params_many](symbol_params_many.md) 获取相关参数）。

---

## 🧪 测试建议

* **覆盖情况。**请求 3 个有效品种时，最多返回 3 条报价；每条记录的 `symbol` 都应属于请求列表。
* **不依赖顺序。**建立字典后，确认无论响应顺序如何，都能按名称查到报价。
* **与单个报价一致。**某品种的 `quote_many` 结果应与同一时刻单独调用 [quote](quote.md) 的结果相符（允许存在 tick 变化）。

---

## 📚 另请参阅

* [最新报价](quote.md)
* [报价历史（OHLC）](quote_history.md)
* [品种 Tick 流](../5. Streaming_Methods/on_symbol_tick.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
