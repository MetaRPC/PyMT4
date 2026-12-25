# Quote வரலாறு (OHLC)

> ஒரு symbol மற்றும் timeframe-க்கு, ஒரு கால வரம்பில் OHLC bar வரலாறு — chart-கள், indicator-கள் மற்றும் backtest-களுக்கான candles.

**API தகவல்:**

* **கீழ்நிலை API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py`-இல் வரையறுக்கப்பட்டுள்ளது)
* **gRPC சேவை:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 முக்கிய சுருக்கம்

* **இது என்ன.** தேர்ந்தெடுத்த timeframe-இல் ஒரு symbol-க்கான OHLC bar-களின் பட்டியல், `from_time` மற்றும் `to_time` இடையே.
* **இது ஏன் தேவை.** Charting, indicator-கள் (SMA/ATR/…), மற்றும் backtest-கள்.
* **எப்போது பயன்படுத்த வேண்டும்.** ஒரே நேரடி விலைக்குப் பதிலாக candles தேவைப்படும் எந்தப் பகுப்பாய்வும்.

---

## 🎯 நோக்கம்

* ஒரு timeframe-க்கான OHLC bar-கள் (M1 … MN1)
* from/to கால வரம்பால் வரையறுக்கப்பட்டது
* ஒவ்வொரு bar-க்கும் tick volume மற்றும் spread
* Indicator-கள், chart-கள் மற்றும் backtest-களுக்கு ஊட்டம்

---

## Method கையொப்பம்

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

**Request செய்தி:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase-ஐக் கவனியுங்கள்
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload செய்தி:**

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

## 🔽 உள்ளீடு

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `symbol` | `str` | Symbol பெயர். |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | Bar timeframe (`QH_PERIOD_*`). |
| `from_time` | datetime | வரம்பின் தொடக்கம் (UTC). |
| `to_time` | datetime | வரம்பின் முடிவு (UTC). |
| `deadline` | datetime, விருப்பமானது | gRPC அழைப்புக்கான முழுமையான UTC காலக்கெடு. |
| `cancellation_event` | asyncio.Event, விருப்பமானது | request-ஐ நிறுத்த அமைக்கவும். |

---

## ⬆️ வெளியீடு — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` bar-களின் பட்டியல்:

| புலம் | Python Type | விளக்கம் |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Bar திறப்பு நேரம் (server / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC விலைகள் |
| `tick_volume` | `int` | Bar-இல் உள்ள tick-களின் எண்ணிக்கை |
| `real_volume` | `int` | உண்மையான volume (broker வழங்காவிட்டால் 0) |
| `spread` | `int` | Bar-இல் உள்ள spread, points-இல் |
| `symbol` | `str` | Symbol |
| `index` | `int` | தொடரில் bar index |

---

## 🧱 தொடர்புடைய enum-கள் (proto-இலிருந்து)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — உள்ளீடு `timeframe`

| மாறிலி | பொருள் |
|----------|---------|
| `QH_PERIOD_M1` | 1 நிமிடம் |
| `QH_PERIOD_M5` | 5 நிமிடங்கள் |
| `QH_PERIOD_M15` | 15 நிமிடங்கள் |
| `QH_PERIOD_M30` | 30 நிமிடங்கள் |
| `QH_PERIOD_H1` | 1 மணி |
| `QH_PERIOD_H4` | 4 மணிகள் |
| `QH_PERIOD_D1` | 1 நாள் |
| `QH_PERIOD_W1` | 1 வாரம் |
| `QH_PERIOD_MN1` | 1 மாதம் |

> `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` வழியாக அணுகவும். (குறிப்பு: இது
> method எதிர்பார்க்கும் `market_info` enum — தனித்த `quote_history` module-இலிருந்து
> ஒத்த பெயருடைய `QHB_PERIOD_*` அல்ல.)

---

## 🧩 குறிப்புகள் & உதவிக்குறிப்புகள்

* **சரியான enum-ஐப் பயன்படுத்துங்கள்.** Method `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`)-ஐ எதிர்பார்க்கிறது. வேறு module-இலிருந்து மதிப்பை அனுப்பினால் பொருந்தாது.
* **`from_time` / `to_time` கட்டாயம்** மேலும் அவை datetime-கள் (UTC) — வரம்பு நீங்கள் திரும்பப் பெறும் bar-களின் எண்ணிக்கையை வரையறுக்கும்.
* **`tick_volume` மற்றும் `real_volume`.** FX-இல் பெரும்பாலான broker-கள் tick volume-ஐத் தெரிவிக்கும்; `real_volume` பெரும்பாலும் 0.
* **Bar-கள் `time`-ஆல் காலவரிசைப்படுத்தப்பட்டுள்ளன;** `index` என்பது தொடரில் அவற்றின் நிலை.
* **ஒரே நேரடி விலைக்கு** [quote](quote.md)-ஐப் பயன்படுத்துங்கள்; நேரடி stream-க்கு [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)-ஐப் பயன்படுத்துங்கள்.

---

## 🔗 பயன்பாட்டு எடுத்துக்காட்டுகள்

### 1) கடைசி N மணிநேர bar-களைப் பெறுதல்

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
    print(f"{len(bars)} H1 bar-கள்")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) Close-களின் எளிய நகரும் சராசரி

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

### 3) சராசரி தினசரி வரம்பு (கடைசி 14 நாட்கள்)

தினசரி bar-களிலிருந்து விரைவான ATR-பாணி ஏற்ற இறக்க வாசிப்பு.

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

## ⚠️ கவனிக்க வேண்டியவை

* **தவறான timeframe enum.** `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*`-ஐப் பயன்படுத்துங்கள் — மற்ற module-இலிருந்து `QHB_PERIOD_*` அல்ல.
* **வரம்பு மிக அகலம்.** நீண்ட வரம்பில் இறுக்கமான timeframe நிறைய bar-களைத் திருப்பி அளிக்கும் — தேவைப்படும் சாளரத்திற்கு மட்டும் வரையறுங்கள்.
* **பகுதி கடைசி bar.** சமீபத்திய bar இன்னும் உருவாகிக்கொண்டிருக்கலாம்; அதை தற்காலிகமாகக் கருதுங்கள்.
* **காலி முடிவு.** வார இறுதி/விடுமுறைகள் அல்லது session-க்கு வெளியே உள்ள வரம்பு சில அல்லது எந்த bar-களையும் தராமல் இருக்கலாம் — index செய்யும் முன் பாதுகாப்பு வைக்கவும்.

---

## 🧪 சோதனை பரிந்துரைகள்

* **இயல்பான பாதை.** கடைசி 48 மணிநேரத்திற்கு H1, `high >= low` மற்றும் `low <= close <= high` உடன் நியாயமான bar எண்ணிக்கையைத் திருப்பி அளிக்கும்.
* **வரிசை.** Bar-கள் `time`-இல் ஏறுவரிசையில் உள்ளன; கடைசி bar-இன் நேரம் இப்போதைக்கு அருகில் உள்ளது.
* **Timeframe அளவீடு.** 14 நாட்களுக்கு D1 சுமார் 10–14 bar-களைத் திருப்பி அளிக்கும் (வர்த்தக நாட்கள்), H1-ஐ விட மிகக் குறைவு.

---

## 📚 மேலும் பார்க்க

* [சமீபத்திய Quote](quote.md)
* [பல Quotes](quote_many.md)
* [On Symbol Tick (நேரடி stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **திரும்ப:** [Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](Symbols_Quotes.Overview.md) · [MT4Account — முதன்மை மேலோட்டம்](../MT4Account.Master.Overview.md)
