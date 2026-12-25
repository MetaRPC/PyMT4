# History ng quote (OHLC)

> History ng OHLC bar para sa isang symbol at timeframe sa loob ng time range — mga candle para sa chart, indicator, at backtest.

**Impormasyon ng API:**

* **Low-level API:** `MT4Account.quote_history(...)` (tinukoy sa `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 Ang mahahalaga lang

* **Ano ito.** Listahan ng OHLC bar para sa isang symbol sa napiling timeframe, sa pagitan ng `from_time` at `to_time`.
* **Bakit kailangan mo ito.** Charting, mga indicator (SMA/ATR/…), at mga backtest.
* **Kailan gagamitin.** Anumang analysis na kailangan ng candle sa halip na iisang live price.

---

## 🎯 Layunin

* Mga OHLC bar para sa timeframe (M1 … MN1)
* Nililimitahan ng from/to time range
* Tick volume at spread bawat bar
* Pakainin ang mga indicator, chart, at backtest

---

## Lagda ng method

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

**Mensahe ng request:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // tandaan ang camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Mensahe ng payload:**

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

## 🔽 Input

| Parameter | Type | Paglalarawan |
|-----------|------|-------------|
| `symbol` | `str` | Pangalan ng symbol. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | Timeframe ng bar (`QH_PERIOD_*`). |
| `from_time` | datetime | Simula ng range (UTC). |
| `to_time` | datetime | Wakas ng range (UTC). |
| `deadline` | datetime, optional | Absolute UTC deadline para sa gRPC call. |
| `cancellation_event` | asyncio.Event, optional | I-set para i-abort ang request. |

---

## ⬆️ Output — `QuoteHistoryData`

`historical_quotes` — isang listahan ng mga `HistoryQuote` bar:

| Field | Python Type | Paglalarawan |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Oras ng pagbukas ng bar (server / UTC) |
| `open` / `high` / `low` / `close` | `float` | Mga presyo ng OHLC |
| `tick_volume` | `int` | Bilang ng tick sa bar |
| `real_volume` | `int` | Real volume (0 kung hindi ito ibinibigay ng broker) |
| `spread` | `int` | Spread sa bar, sa points |
| `symbol` | `str` | Symbol |
| `index` | `int` | Index ng bar sa series |

---

## 🧱 Mga kaugnay na enum (mula sa proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — input `timeframe`

| Constant | Kahulugan |
|----------|---------|
| `QH_PERIOD_M1` | 1 minuto |
| `QH_PERIOD_M5` | 5 minuto |
| `QH_PERIOD_M15` | 15 minuto |
| `QH_PERIOD_M30` | 30 minuto |
| `QH_PERIOD_H1` | 1 oras |
| `QH_PERIOD_H4` | 4 na oras |
| `QH_PERIOD_D1` | 1 araw |
| `QH_PERIOD_W1` | 1 linggo |
| `QH_PERIOD_MN1` | 1 buwan |

> I-access sa pamamagitan ng `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (Tandaan: ito ang
> enum ng `market_info` na inaasahan ng method — hindi ang katulad na pangalang `QHB_PERIOD_*` mula sa
> standalone na module na `quote_history`.)

---

## 🧩 Mga tala at tip

* **Gamitin ang tamang enum.** Inaasahan ng method ang `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`). Ang pagpasa ng value mula sa ibang module ay hindi tutugma.
* **Kailangan ang `from_time` / `to_time`** at ang mga ito ay datetime (UTC) — nililimitahan ng range ang bilang ng bar na makukuha mo.
* **`tick_volume` vs `real_volume`.** Sa FX, karamihan sa broker ay nag-uulat ng tick volume; madalas 0 ang `real_volume`.
* **Nakaayos ang mga bar ayon sa oras** sa pamamagitan ng `time`; ang `index` ang posisyon nila sa series.
* **Para sa iisang live price** gamitin ang [quote](quote.md); para sa live stream gamitin ang [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 Mga halimbawa ng paggamit

### 1) Kunin ang huling N na hourly bar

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
    print(f"{len(bars)} na H1 bar")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) Simple moving average ng mga close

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

### 3) Average daily range (huling 14 na araw)

Mabilisang pagbasa ng volatility na parang ATR mula sa daily bars.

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

## ⚠️ Mga dapat iwasan

* **Maling timeframe enum.** Gamitin ang `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — hindi ang `QHB_PERIOD_*` mula sa kabilang module.
* **Masyadong malapad ang range.** Ang masikip na timeframe sa mahabang range ay nagbabalik ng maraming bar — limitahan ang window sa kailangan mo.
* **Partial ang huling bar.** Maaaring nabubuo pa ang pinakabagong bar; ituring itong provisional.
* **Empty na resulta.** Ang weekend/holiday o range na wala sa session ay maaaring magbigay ng kaunti o walang bar — mag-guard bago mag-index.

---

## 🧪 Mga mungkahi sa pagsubok

* **Karaniwang kaso.** Ang H1 sa huling 48h ay nagbabalik ng makatwirang bilang ng bar na may `high >= low` at `low <= close <= high`.
* **Pagkakasunod-sunod.** Pataas ang mga bar sa `time`; malapit sa ngayon ang oras ng huling bar.
* **Scaling ng timeframe.** Ang D1 sa 14 na araw ay nagbabalik ng ~10–14 na bar (trading days), mas kaunti kaysa sa H1.

---

## 📚 Tingnan din

* [Quote](quote.md)
* [Maraming quote](quote_many.md)
* [Stream ng Symbol Tick](../5. Streaming_Methods/on_symbol_tick.md)

* **Bumalik sa:** [Mga Symbol at Quote — Pangkalahatang-ideya](Symbols_Quotes.Overview.md) · [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
