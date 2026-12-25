# سجل الأسعار (OHLC)

> سجل شموع OHLC لرمز وإطار زمني ضمن نطاق زمني — شموع للرسوم البيانية والمؤشرات والاختبارات الخلفية.

**معلومات API:**

* **واجهة API (مستوى منخفض):** `MT4Account.quote_history(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **الحمولة:** `QuoteHistoryData`

## 💬 الأساسيات فقط

* **ما هو.** قائمة شموع OHLC لرمز واحد بإطار زمني مختار، بين `from_time` و`to_time`.
* **لماذا تحتاجه.** الرسوم البيانية، والمؤشرات (SMA/ATR/…)، والاختبارات الخلفية.
* **متى تستخدمه.** أي تحليل يحتاج شموعًا بدل سعر من الأسعار المباشرة.

---

## 🎯 الغرض

* شموع OHLC لإطار زمني (M1 … MN1)
* محدودة بنطاق زمني من/إلى
* حجم التيك والسبريد لكل شمعة
* تغذية المؤشرات والرسوم البيانية والاختبارات الخلفية

---

## توقيع الطريقة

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

**رسالة الطلب:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // لاحظ camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**رسالة الحمولة:**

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

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbol` | `str` | اسم الرمز. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | الإطار الزمني للشمعة (`QH_PERIOD_*`). |
| `from_time` | datetime | بداية النطاق (UTC). |
| `to_time` | datetime | نهاية النطاق (UTC). |
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `QuoteHistoryData`

`historical_quotes` — قائمة شموع `HistoryQuote`:

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | وقت فتح الشمعة (الخادم / UTC) |
| `open` / `high` / `low` / `close` | `float` | أسعار OHLC |
| `tick_volume` | `int` | عدد التيكات في الشمعة |
| `real_volume` | `int` | الحجم الحقيقي (0 إذا لم يوفّره الوسيط) |
| `spread` | `int` | السبريد عند الشمعة، بالنقاط |
| `symbol` | `str` | الرمز |
| `index` | `int` | فهرس الشمعة في السلسلة |

---

## 🧱 التعدادات ذات الصلة (من proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — المدخل `timeframe`

| الثابت | المعنى |
|----------|---------|
| `QH_PERIOD_M1` | دقيقة واحدة |
| `QH_PERIOD_M5` | 5 دقائق |
| `QH_PERIOD_M15` | 15 دقيقة |
| `QH_PERIOD_M30` | 30 دقيقة |
| `QH_PERIOD_H1` | ساعة واحدة |
| `QH_PERIOD_H4` | 4 ساعات |
| `QH_PERIOD_D1` | يوم واحد |
| `QH_PERIOD_W1` | أسبوع واحد |
| `QH_PERIOD_MN1` | شهر واحد |

> الوصول عبر `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (ملاحظة: هذا هو
> تعداد `market_info` الذي تتوقعه الطريقة — وليس `QHB_PERIOD_*` ذا الاسم المشابه من
> وحدة `quote_history` المستقلة.)

---

## 🧩 ملاحظات ونصائح

* **استخدم التعداد الصحيح.** تتوقع الطريقة `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`). تمرير قيمة من وحدة أخرى لن يتطابق.
* **`from_time` / `to_time` مطلوبان** وهما datetime (UTC) — النطاق يحدّ عدد الشموع التي تحصل عليها.
* **`tick_volume` مقابل `real_volume`.** في الفوركس يبلغ معظم الوسطاء عن حجم التيك؛ وغالبًا ما يكون `real_volume` صفرًا.
* **الشموع مرتبة زمنيًا** حسب `time`؛ و`index` هو موضعها في السلسلة.
* **لسعر واحد من الأسعار المباشرة** استخدم [quote](quote.md)؛ ولتدفق مباشر استخدم [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 أمثلة الاستخدام

### 1) جلب آخر N شمعة ساعية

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
    print(f"{len(bars)} شمعة H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) المتوسط المتحرك البسيط لأسعار الإغلاق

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

### 3) متوسط النطاق اليومي (آخر 14 يومًا)

قراءة سريعة للتقلب بأسلوب ATR من الشموع اليومية.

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

## ⚠️ المزالق

* **تعداد إطار زمني خاطئ.** استخدم `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — وليس `QHB_PERIOD_*` من الوحدة الأخرى.
* **نطاق واسع جدًا.** إطار زمني ضيق على نطاق طويل يعيد شموعًا كثيرة — حدّد النافذة بما تحتاجه.
* **الشمعة الأخيرة جزئية.** قد تكون أحدث شمعة ما زالت تتشكل؛ عاملها على أنها مؤقتة.
* **نتيجة فارغة.** عطلات نهاية الأسبوع/العطل أو نطاق خارج الجلسة قد ينتج شموعًا قليلة أو لا شيء — تحقق قبل الفهرسة.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح.** H1 على آخر 48 ساعة يعيد عدد شموع معقولًا مع `high >= low` و`low <= close <= high`.
* **الترتيب.** الشموع تصاعدية حسب `time`؛ ووقت آخر شمعة قريب من الآن.
* **تحجيم الإطار الزمني.** D1 على 14 يومًا يعيد ~10–14 شمعة (أيام التداول)، أقل بكثير من H1.

---

## 📚 انظر أيضًا

* [السعر](quote.md)
* [أسعار متعددة](quote_many.md)
* [تدفق تيك الرمز](../5. Streaming_Methods/on_symbol_tick.md)

* **العودة إلى:** [الرموز والأسعار — نظرة عامة](Symbols_Quotes.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
