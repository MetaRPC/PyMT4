# ប្រវត្តិ quote (OHLC)

> ប្រវត្តិ bar OHLC សម្រាប់ symbol និង timeframe ក្នុងចន្លោះពេល — ទៀនសម្រាប់ក្រាហ្វ, សូចនាករ និង backtest។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.quote_history(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.MarketInfo`
* **RPC៖** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload៖** `QuoteHistoryData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បញ្ជី bar OHLC សម្រាប់ symbol មួយនៅ timeframe ដែលបានជ្រើស រវាង `from_time` និង `to_time`។
* **ហេតុអ្វីត្រូវការ។** ការគូរក្រាហ្វ, សូចនាករ (SMA/ATR/…), និង backtest។
* **ពេលណាត្រូវប្រើ។** ការវិភាគណាមួយដែលត្រូវការទៀន ជំនួសតម្លៃផ្ទាល់តែមួយ។

---

## 🎯 គោលបំណង

* bar OHLC សម្រាប់ timeframe (M1 … MN1)
* កំណត់ដោយចន្លោះពេលពី/ដល់
* tick volume និង spread ក្នុងមួយ bar
* ផ្តល់ទិន្នន័យដល់សូចនាករ, ក្រាហ្វ និង backtest

---

## ទម្រង់ហៅ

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

**សារ request៖**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // ប្រុងប្រយ័ត្ន camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**សារ payload៖**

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

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbol` | `str` | ឈ្មោះ symbol។ |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | timeframe នៃ bar (`QH_PERIOD_*`)។ |
| `from_time` | datetime | ចាប់ផ្តើមចន្លោះ (UTC)។ |
| `to_time` | datetime | បញ្ចប់ចន្លោះ (UTC)។ |
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `QuoteHistoryData`

`historical_quotes` — បញ្ជី bar `HistoryQuote`៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | ពេលបើក bar (server / UTC) |
| `open` / `high` / `low` / `close` | `float` | តម្លៃ OHLC |
| `tick_volume` | `int` | ចំនួន tick ក្នុង bar |
| `real_volume` | `int` | volume ពិត (0 បើ broker មិនផ្តល់) |
| `spread` | `int` | spread នៅ bar ជា points |
| `symbol` | `str` | ឈ្មោះ symbol |
| `index` | `int` | លេខសន្ទស្សន៍ bar ក្នុងស៊េរី |

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — ទិន្នន័យចូល `timeframe`

| ថេរ | អត្ថន័យ |
|----------|---------|
| `QH_PERIOD_M1` | 1 នាទី |
| `QH_PERIOD_M5` | 5 នាទី |
| `QH_PERIOD_M15` | 15 នាទី |
| `QH_PERIOD_M30` | 30 នាទី |
| `QH_PERIOD_H1` | 1 ម៉ោង |
| `QH_PERIOD_H4` | 4 ម៉ោង |
| `QH_PERIOD_D1` | 1 ថ្ងៃ |
| `QH_PERIOD_W1` | 1 សប្តាហ៍ |
| `QH_PERIOD_MN1` | 1 ខែ |

> ចូលប្រើតាម `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`។ (ចំណាំ៖ នេះជា
> enum `market_info` ដែលវិធីនេះរំពឹង — មិនមែន `QHB_PERIOD_*` ដែលឈ្មោះស្រដៀងពី
> ម៉ូឌុល `quote_history` ឯករាជ្យទេ។)

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ប្រើ enum ត្រឹមត្រូវ។** វិធីនេះរំពឹង `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`)។ ការបញ្ជូនតម្លៃពីម៉ូឌុលផ្សេងនឹងមិនត្រូវគ្នា។
* **`from_time` / `to_time` ត្រូវការ** ហើយជា datetime (UTC) — ចន្លោះកំណត់ចំនួន bar ដែលអ្នកទទួលបាន។
* **`tick_volume` និង `real_volume`។** លើ FX broker ភាគច្រើនរាយការណ៍ tick volume; `real_volume` ជាញឹកញាប់ជា 0។
* **bar ត្រូវបានរៀបតាមពេល** ដោយ `time`; `index` គឺជាទីតាំងរបស់ពួកវាក្នុងស៊េរី។
* **សម្រាប់តម្លៃផ្ទាល់តែមួយ** ប្រើ [quote](quote.md); សម្រាប់លំហូរផ្ទាល់ ប្រើ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) យក bar ម៉ោង N ចុងក្រោយ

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
    print(f"មាន {len(bars)} bar H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  បើក={b.open:.5f} ខ្ពស់={b.high:.5f} "
              f"ទាប={b.low:.5f} បិទ={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) មធ្យមចល័តសាមញ្ញនៃតម្លៃបិទ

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
    print(f"SMA({period}) {symbol} = {value:.5f} (មធ្យមចល័ត)")
    return value
```

### 3) ចន្លោះប្រចាំថ្ងៃមធ្យម (14 ថ្ងៃចុងក្រោយ)

ការអានភាពប្រែប្រួលបែប ATR រហ័សពី bar ប្រចាំថ្ងៃ។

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
    print(f"ADR({days}) {symbol} = {adr:.5f} (ចន្លោះប្រចាំថ្ងៃមធ្យម)")
    return adr
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **enum timeframe ខុស។** ប្រើ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — មិនមែន `QHB_PERIOD_*` ពីម៉ូឌុលផ្សេងទេ។
* **ចន្លោះធំពេក។** timeframe តូចលើចន្លោះវែងត្រឡប់ bar ច្រើន — កំណត់បង្អួចតាមអ្វីដែលអ្នកត្រូវការ។
* **bar ចុងក្រោយមិនពេញ។** bar ថ្មីបំផុតអាចនៅកំពុងបង្កើត; ចាត់ទុកថាជាបណ្តោះអាសន្ន។
* **លទ្ធផលទទេ។** ចុងសប្តាហ៍/ថ្ងៃឈប់សម្រាក ឬចន្លោះក្រៅ session អាចផ្តល់ bar តិច ឬគ្មាន — ពិនិត្យមុនពេលចូលប្រើតាមសន្ទស្សន៍។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា។** H1 លើ 48 ម៉ោងចុងក្រោយត្រឡប់ចំនួន bar សមហេតុផល ជាមួយ `high >= low` និង `low <= close <= high`។
* **លំដាប់។** bar ឡើងតាម `time`; ពេល bar ចុងក្រោយនៅជិតឥឡូវនេះ។
* **ការប្រែប្រួលតាម timeframe។** D1 លើ 14 ថ្ងៃត្រឡប់ bar ប្រហែល 10–14 (ថ្ងៃជួញដូរ) តិចជាង H1 ឆ្ងាយ។

---

## 📚 មើលផងដែរ

* [Quote ចុងក្រោយ](quote.md)
* [Quote ច្រើន](quote_many.md)
* [លំហូរ tick របស់ symbol](../5. Streaming_Methods/on_symbol_tick.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
