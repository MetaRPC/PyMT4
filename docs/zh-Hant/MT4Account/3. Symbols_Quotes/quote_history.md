# 報價歷史（OHLC）

> 依時間範圍取得指定商品與週期的 OHLC K 線歷史——供圖表、指標與回測使用的 K 線。

**API 資訊：**

* **低階 API：** `MT4Account.quote_history(...)`（定義於 `package/MetaRpcMT4/mt4_account.py`）
* **gRPC 服務：** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload：** `QuoteHistoryData`

## 💬 核心要點

* **功能。** 單一商品在指定週期、介於 `from_time` 與 `to_time` 之間的 OHLC K 線清單。
* **用途。** 繪製圖表、計算指標（SMA/ATR/…）以及回測。
* **使用時機。** 任何需要 K 線、而不只是單一即時價格的分析。

---

## 🎯 用途

* 指定週期的 OHLC K 線（M1 … MN1）
* 以起迄時間範圍限定
* 每根 K 線的 Tick volume 與點差
* 提供指標、圖表與回測資料

---

## 方法簽章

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

**請求訊息：**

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

**Payload 訊息：**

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

## 🔽 輸入

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `symbol` | `str` | 商品名稱。 |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | K 線週期（`QH_PERIOD_*`）。 |
| `from_time` | datetime | 時間範圍起點（UTC）。 |
| `to_time` | datetime | 時間範圍終點（UTC）。 |
| `deadline` | datetime，選用 | gRPC 呼叫的絕對 UTC 截止時間。 |
| `cancellation_event` | asyncio.Event，選用 | 設定後中止請求。 |

---

## ⬆️ 輸出 — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` K 線清單：

| 欄位 | Python 型別 | 說明 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | K 線開盤時間（伺服器時間 / UTC） |
| `open` / `high` / `low` / `close` | `float` | OHLC 價格 |
| `tick_volume` | `int` | 該根 K 線內的 Tick 數量 |
| `real_volume` | `int` | 實際成交量（經紀商未提供時為 0） |
| `spread` | `int` | 該根 K 線的點差，單位為 points |
| `symbol` | `str` | 商品 |
| `index` | `int` | K 線在序列中的索引 |

---

## 🧱 相關 enum（來自 proto）

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — 輸入 `timeframe`

| 常數 | 含義 |
|----------|---------|
| `QH_PERIOD_M1` | 1 分鐘 |
| `QH_PERIOD_M5` | 5 分鐘 |
| `QH_PERIOD_M15` | 15 分鐘 |
| `QH_PERIOD_M30` | 30 分鐘 |
| `QH_PERIOD_H1` | 1 小時 |
| `QH_PERIOD_H4` | 4 小時 |
| `QH_PERIOD_D1` | 1 天 |
| `QH_PERIOD_W1` | 1 週 |
| `QH_PERIOD_MN1` | 1 個月 |

> 透過 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` 存取。（注意：這是此方法預期的
> `market_info` enum——不是獨立 `quote_history` 模組中名稱相近的
> `QHB_PERIOD_*`。）

---

## 🧩 注意事項與提示

* **使用正確的 enum。** 此方法預期 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME`（`QH_PERIOD_*`）。傳入其他模組的值無法對應。
* **必須提供 `from_time` / `to_time`**，且皆為 datetime（UTC）——時間範圍決定傳回的 K 線數量。
* **`tick_volume` 與 `real_volume`。** 外匯市場多數經紀商提供 Tick volume；`real_volume` 通常為 0。
* **K 線依 `time` 排序**；`index` 是它們在序列中的位置。
* **只需要單一即時價格時**請用 [quote](quote.md)；需要即時串流時請用 [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)。

---

## 🔗 使用範例

### 1) 取得最近 N 根小時 K 線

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
    print(f"共 {len(bars)} 根 H1 K 線")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) 收盤價的簡單移動平均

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
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) 平均日波幅（最近 14 天）

用日線快速估算類似 ATR 的波動幅度。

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
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ 常見問題

* **週期 enum 不正確。** 請使用 `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*`——不要用另一模組的 `QHB_PERIOD_*`。
* **時間範圍過大。** 較短週期配上很長的時間範圍會傳回大量 K 線——請把時間窗限定在實際需要的範圍。
* **最後一根 K 線可能尚未完成。** 最近一根 K 線可能仍在形成；請視為暫定資料。
* **結果為空。** 週末／假日或非交易時段可能只傳回少量或不傳回 K 線——索引前請先檢查。

---

## 🧪 測試建議

* **正常情況。** 最近 48 小時的 H1 應傳回合理數量的 K 線，並滿足 `high >= low` 與 `low <= close <= high`。
* **時間順序。** K 線的 `time` 應遞增；最後一根的時間應接近目前時間。
* **週期差異。** 最近 14 天的 D1 應傳回約 10–14 根（交易日）K 線，明顯少於 H1。

---

## 📚 另請參閱

* [最新報價](quote.md)
* [多筆報價](quote_many.md)
* [商品 Tick 串流](../5. Streaming_Methods/on_symbol_tick.md)

* **返回：** [商品與報價 — 總覽](Symbols_Quotes.Overview.md) · [MT4Account — 總覽](../MT4Account.Master.Overview.md)
