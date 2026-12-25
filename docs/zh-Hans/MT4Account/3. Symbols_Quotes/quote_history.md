# 报价历史（OHLC）

> 按时间范围获取指定品种和周期的 OHLC 柱线历史，用于绘制图表、计算指标和回测。

**API 信息：**

* **底层 API：** `MT4Account.quote_history(...)`（定义于 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服务：** `mt4_term_api.MarketInfo`
* **RPC：** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload：** `QuoteHistoryData`

## 💬 要点速览

* **功能。**返回指定品种和周期在 `from_time` 到 `to_time` 之间的一组 OHLC 柱线。
* **用途。**绘制图表、计算指标（SMA/ATR 等）和执行回测。
* **适用时机。**需要使用 K 线分析，而不是只读取当前价格时。

---

## 🎯 用途

* 获取指定周期的 OHLC 柱线（M1 至 MN1）
* 限定起止时间范围
* 获取每根柱线的 Tick volume 和 Spread
* 为指标、图表和回测提供数据

---

## 方法签名

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**请求消息：**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // 注意：camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload 消息：**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 输入参数

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `symbol` | `str` | 品种名称。 |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | 柱线周期（`QH_PERIOD_*`）。 |
| `from_time` | datetime | 时间范围起点（UTC）。 |
| `to_time` | datetime | 时间范围终点（UTC）。 |
| `deadline` | datetime，可选 | gRPC 调用的绝对 UTC 截止时间。 |
| `cancellation_event` | asyncio.Event，可选 | 设置后中止请求。 |

---

## ⬆️ 输出 — `QuoteHistoryData`

`historical_quotes` 是 `HistoryQuote` 柱线列表：

| 字段 | Python 类型 | 说明 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | 柱线开盘时间（服务器时间 / UTC） |
| `open` / `high` / `low` / `close` | `float` | OHLC 价格 |
| `tick_volume` | `int` | 柱线内的 Tick 数量 |
| `real_volume` | `int` | 实际成交量（经纪商未提供时为 0） |
| `spread` | `int` | 柱线对应的 Spread，单位为 points |
| `symbol` | `str` | 品种名称 |
| `index` | `int` | 柱线在序列中的索引 |

---

## 🧱 相关 enum（来自 proto）

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — 输入参数 `timeframe`

| 常量 | 含义 |
|----------|---------|
| `QH_PERIOD_M1` | 1 分钟 |
| `QH_PERIOD_M5` | 5 分钟 |
| `QH_PERIOD_M15` | 15 分钟 |
| `QH_PERIOD_M30` | 30 分钟 |
| `QH_PERIOD_H1` | 1 小时 |
| `QH_PERIOD_H4` | 4 小时 |
| `QH_PERIOD_D1` | 1 天 |
| `QH_PERIOD_W1` | 1 周 |
| `QH_PERIOD_MN1` | 1 个月 |

> 通过 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` 访问。注意：此方法要求使用 `market_info` 中的 enum，而不是独立 `quote_history` 模块里名称相似的 `QHB_PERIOD_*`。

---

## 🧩 注意事项与提示

* **使用正确的 enum。**此方法要求 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME`（`QH_PERIOD_*`）；传入其他模块的值无法匹配。
* **必须提供 `from_time` / `to_time`，**二者均为 UTC datetime；时间范围决定返回的柱线数量。
* **区分 `tick_volume` 和 `real_volume`。**外汇市场的大多数经纪商提供 Tick volume；`real_volume` 通常为 0。
* **柱线按 `time` 排序，**`index` 表示它在序列中的位置。
* **只需要当前价格时**请使用 [quote](quote.md)；需要实时行情流时请使用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。

---

## 🔗 使用示例

### 1）获取最近 N 根小时柱线

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"共获取 {len(bars)} 根 H1 柱线")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} Tick量={b.tick_volume}")
    return bars
```

### 2）计算收盘价的简单移动平均线

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"{symbol} 的 SMA({period}) = {value:.5f}")
    return value
```

### 3）计算最近 14 天的平均日波幅

使用日线柱线快速估算类似 ATR 的波动幅度。

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"{symbol} 最近 {days} 天的 ADR = {adr:.5f}")
    return adr
```

---

## ⚠️ 常见问题

* **周期 enum 不正确。**使用 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*`，不要传入另一模块中的 `QHB_PERIOD_*`。
* **时间范围过大。**较短周期配上很长的时间范围会返回大量柱线；请只查询实际需要的时段。
* **最后一根柱线可能尚未完成。**最近的柱线仍可能在形成，应视为暂定数据。
* **结果为空。**周末、节假日或非交易时段可能只返回少量柱线或不返回数据；访问列表元素前先检查长度。

---

## 🧪 测试建议

* **正常情况。**查询最近 48 小时的 H1 数据应返回合理数量的柱线，并满足 `high >= low` 和 `low <= close <= high`。
* **时间顺序。**柱线的 `time` 应按升序排列；最后一根的时间应接近当前时间。
* **周期差异。**查询最近 14 天的 D1 数据应返回约 10–14 根（交易日）柱线，明显少于 H1。

---

## 📚 另请参阅

* [最新报价](quote.md)
* [批量获取报价](quote_many.md)
* [品种 Tick 流](../5. Streaming_Methods/on_symbol_tick.md)

* **返回：**[品种与报价概览](Symbols_Quotes.Overview.md) · [MT4Account 总览](../MT4Account.Master.Overview.md)
