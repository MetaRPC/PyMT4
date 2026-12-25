# کوٹ کی تاریخ (OHLC)

> وقت کی حد میں کسی سمبل اور ٹائم فریم کی OHLC بار تاریخ — چارٹس، انڈیکیٹرز اور بیک ٹیسٹس کے لیے کینڈلز۔

**API معلومات:**

* **لو لیول API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک سمبل کی منتخب ٹائم فریم پر `from_time` اور `to_time` کے درمیان OHLC بارز کی فہرست۔
* **اس کی ضرورت کیوں ہے۔** چارٹنگ، انڈیکیٹرز (SMA/ATR/…)، اور بیک ٹیسٹس۔
* **کب استعمال کریں۔** ہر وہ تجزیہ جسے ایک لائیو قیمت کی بجائے کینڈلز درکار ہوں۔

---

## 🎯 مقصد

* کسی ٹائم فریم کی OHLC بارز (M1 … MN1)
* from/to وقت کی حد سے محدود
* ہر بار کا ٹک والیوم اور اسپریڈ
* انڈیکیٹرز، چارٹس اور بیک ٹیسٹس کو ڈیٹا دینا

---

## طریقے کا دستخط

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

**درخواست کا پیغام:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase نوٹ کریں
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload پیغام:**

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

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbol` | `str` | سمبل کا نام۔ |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | بار کا ٹائم فریم (`QH_PERIOD_*`)۔ |
| `from_time` | datetime | حد کا آغاز (UTC)۔ |
| `to_time` | datetime | حد کا اختتام (UTC)۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` بارز کی فہرست:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | بار کھلنے کا وقت (سرور / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC قیمتیں |
| `tick_volume` | `int` | بار میں ٹکس کی تعداد |
| `real_volume` | `int` | حقیقی والیوم (اگر بروکر نہ دے تو 0) |
| `spread` | `int` | بار پر اسپریڈ، پوائنٹس میں |
| `symbol` | `str` | سمبل |
| `index` | `int` | سیریز میں بار کا انڈیکس |

---

## 🧱 متعلقہ enums (proto سے)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — ان پٹ `timeframe`

| مستقل | معنی |
|----------|---------|
| `QH_PERIOD_M1` | 1 منٹ |
| `QH_PERIOD_M5` | 5 منٹ |
| `QH_PERIOD_M15` | 15 منٹ |
| `QH_PERIOD_M30` | 30 منٹ |
| `QH_PERIOD_H1` | 1 گھنٹہ |
| `QH_PERIOD_H4` | 4 گھنٹے |
| `QH_PERIOD_D1` | 1 دن |
| `QH_PERIOD_W1` | 1 ہفتہ |
| `QH_PERIOD_MN1` | 1 مہینہ |

> رسائی `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` کے ذریعے۔ (نوٹ: یہ وہ
> `market_info` enum ہے جس کی طریقہ توقع رکھتا ہے — آزاد `quote_history` ماڈیول کے ملتے جلتے نام والے
> `QHB_PERIOD_*` نہیں۔)

---

## 🧩 نوٹس اور تجاویز

* **صحیح enum استعمال کریں۔** طریقہ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) کی توقع رکھتا ہے۔ کسی اور ماڈیول کی قدر پاس کرنے سے میل نہیں کھائے گی۔
* **`from_time` / `to_time` لازمی ہیں** اور یہ datetimes (UTC) ہیں — حد واپس آنے والی بارز کی تعداد محدود کرتی ہے۔
* **`tick_volume` بمقابلہ `real_volume`۔** FX پر زیادہ تر بروکرز ٹک والیوم رپورٹ کرتے ہیں؛ `real_volume` اکثر 0 ہوتا ہے۔
* **بارز `time` کے مطابق ترتیب میں ہیں**؛ `index` سیریز میں ان کی پوزیشن ہے۔
* **ایک لائیو قیمت کے لیے** [quote](quote.md) استعمال کریں؛ لائیو اسٹریم کے لیے [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) آخری N گھنٹہ وار بارز حاصل کریں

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
    print(f"{len(bars)} H1 بارز")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) کلوزز کا سادہ موونگ ایوریج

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

### 3) اوسط روزانہ رینج (آخری 14 دن)

روزانہ بارز سے ATR طرز کی اتار چڑھاؤ کی فوری پڑھائی۔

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

## ⚠️ عام غلطیاں

* **غلط ٹائم فریم enum۔** `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` استعمال کریں — دوسرے ماڈیول کا `QHB_PERIOD_*` نہیں۔
* **حد بہت وسیع۔** لمبی حد پر تنگ ٹائم فریم بہت سی بارز واپس کرتا ہے — ونڈو کو اپنی ضرورت تک محدود رکھیں۔
* **آخری بار نامکمل۔** تازہ ترین بار ابھی بن رہی ہو سکتی ہے؛ اسے عارضی سمجھیں۔
* **خالی نتیجہ۔** ہفتہ وار تعطیلات/چھٹیاں یا سیشن سے باہر کی حد کم یا کوئی بار نہ دے سکتی ہے — انڈیکس کرنے سے پہلے چیک کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **کامیاب راستہ۔** آخری 48 گھنٹوں کی H1 معقول تعداد میں بارز واپس کرے جن میں `high >= low` اور `low <= close <= high` ہو۔
* **ترتیب۔** بارز `time` میں بڑھتی ہوئی ہوں؛ آخری بار کا وقت اب کے قریب ہو۔
* **ٹائم فریم کا پیمانہ۔** 14 دنوں کی D1 تقریباً 10–14 بارز (ٹریڈنگ دن) واپس کرے، H1 سے کہیں کم۔

---

## 📚 یہ بھی دیکھیں

* [کوٹ](quote.md)
* [کئی کوٹس](quote_many.md)
* [سمبل ٹک (اسٹریم)](../5. Streaming_Methods/on_symbol_tick.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
