# quote の履歴（OHLC）

> 指定した期間と timeframe に対応する symbol の OHLC bar 履歴を取得します。chart、indicator、backtest に使う candle data です。

**API 情報：**

* **low-level API：** `MT4Account.quote_history(...)`（定義元：`package/MetaRpcMT4/mt4_account.py`）
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 要点

* **概要：** `from_time` と `to_time` の間にある、指定 symbol / timeframe の OHLC bar 一覧です。
* **利点：** chart 作成、indicator（SMA / ATR など）、backtest に使えます。
* **用途：** 単一の live price ではなく candle data が必要な分析に使います。

---

## 🎯 取得できる情報

* timeframe ごとの OHLC bar（M1 … MN1）
* from / to で取得期間を指定
* bar ごとの tick volume と spread
* indicator、chart、backtest に data を提供

---

## method の形式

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

**Request message：**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase に注意
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload message：**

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

## 🔽 入力

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `symbol` | `str` | symbol 名。 |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | bar timeframe（`QH_PERIOD_*`）。 |
| `from_time` | datetime | 取得期間の開始（UTC）。 |
| `to_time` | datetime | 取得期間の終了（UTC）。 |
| `deadline` | datetime, optional | gRPC call の UTC 絶対 deadline。 |
| `cancellation_event` | asyncio.Event, optional | set すると request をキャンセルします。 |

---

## ⬆️ 出力 — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` bar の list：

| 項目 | Python 型 | 説明 |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | bar の開始時刻（server / UTC） |
| `open` / `high` / `low` / `close` | `float` | OHLC price |
| `tick_volume` | `int` | bar 内の tick 数 |
| `real_volume` | `int` | 実 volume（broker が提供しない場合は0） |
| `spread` | `int` | bar 時点の spread（point 単位） |
| `symbol` | `str` | symbol |
| `index` | `int` | series 内の bar index |

---

## 🧱 関連 enum（proto 定義）

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — 入力 `timeframe`

| Constant | 意味 |
|----------|---------|
| `QH_PERIOD_M1` | 1分 |
| `QH_PERIOD_M5` | 5分 |
| `QH_PERIOD_M15` | 15分 |
| `QH_PERIOD_M30` | 30分 |
| `QH_PERIOD_H1` | 1時間 |
| `QH_PERIOD_H4` | 4時間 |
| `QH_PERIOD_D1` | 1日 |
| `QH_PERIOD_W1` | 1週間 |
| `QH_PERIOD_MN1` | 1か月 |

> `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` でアクセスします。この method が要求するのは `market_info` の enum です。単独の `quote_history` module にある類似名の `QHB_PERIOD_*` ではありません。

---

## 🧩 補足とヒント

* **正しい enum を使います。** method が要求するのは `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME`（`QH_PERIOD_*`）です。他の module の値は一致しません。
* **`from_time` / `to_time` は必須**で、UTC の datetime を指定します。期間によって返される bar 数が決まります。
* **`tick_volume` と `real_volume` の違い。** FX では多くの broker が tick volume を返し、`real_volume` は0の場合がよくあります。
* **bar は `time` の昇順**です。`index` は series 内での位置です。
* **単一の live price** には [quote](quote.md)、live stream には [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) を使います。

---

## 🔗 使用例

### 1）直近 N 時間分の bar を取得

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
    print(f"1時間足: {len(bars)}本")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2）close price の単純移動平均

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
    print(f"{symbol} の SMA({period}) = {value:.5f}")
    return value
```

### 3）平均日中値幅（直近14日）

daily bar から ATR 型の volatility を簡易計算します。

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
    print(f"{symbol} の ADR({days}) = {adr:.5f}")
    return adr
```

---

## ⚠️ 注意点

* **timeframe enum を間違えないでください。** 他の module の `QHB_PERIOD_*` ではなく、`market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` を使います。
* **期間を広げすぎない。** 短い timeframe で長期間を指定すると大量の bar が返ります。必要な範囲に絞ってください。
* **最後の bar は未確定の場合があります。** 最新 bar はまだ形成中かもしれないため、暫定値として扱います。
* **結果が空の場合。** weekend / holiday や取引時間外の期間では、bar が少数または0件になることがあります。index 参照前に確認してください。

---

## 🧪 確認項目

* **正常系。** 直近48時間の H1 で妥当な件数の bar が返り、`high >= low` および `low <= close <= high` となること。
* **順序。** bar が `time` の昇順で、最後の bar の時刻が現在に近いこと。
* **timeframe ごとの件数。** 14日間の D1 は約10〜14件（取引日）で、H1 より大幅に少ないこと。

---

## 📚 関連項目

* [現在の quote](quote.md)
* [複数 symbol の quote](quote_many.md)
* [symbol tick の stream](../5. Streaming_Methods/on_symbol_tick.md)

* **戻る：** [symbol と quote — 概要](Symbols_Quotes.Overview.md) · [MT4Account — 全体 overview](../MT4Account.Master.Overview.md)
