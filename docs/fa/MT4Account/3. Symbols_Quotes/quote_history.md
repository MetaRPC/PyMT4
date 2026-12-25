# تاریخچه قیمت (OHLC)

> تاریخچه میله‌های OHLC برای یک نماد و بازه زمانی در یک محدوده زمانی — کندل برای نمودار، اندیکاتور و بک‌تست.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.quote_history(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **بار داده:** `QuoteHistoryData`

## 💬 فقط نکات ضروری

* **چیست.** فهرستی از میله‌های OHLC برای یک نماد در بازه زمانی انتخاب‌شده، بین `from_time` و `to_time`.
* **چرا لازم است.** رسم نمودار، اندیکاتورها (SMA/ATR/…) و بک‌تست.
* **چه زمانی استفاده شود.** هر تحلیلی که به‌جای یک قیمت زنده تکی به کندل نیاز دارد.

---

## 🎯 هدف

* میله‌های OHLC برای یک بازه زمانی (M1 … MN1)
* محدود به محدوده زمانی از/تا
* حجم تیک و اسپرد هر میله
* تغذیه اندیکاتورها، نمودارها و بک‌تست‌ها

---

## امضای متد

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

**پیام درخواست:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // توجه: camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**پیام بار داده:**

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

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbol` | `str` | نام نماد. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | بازه زمانی میله (`QH_PERIOD_*`). |
| `from_time` | datetime | شروع محدوده (UTC). |
| `to_time` | datetime | پایان محدوده (UTC). |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `QuoteHistoryData`

`historical_quotes` — فهرستی از میله‌های `HistoryQuote`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | زمان باز شدن میله (سرور / UTC) |
| `open` / `high` / `low` / `close` | `float` | قیمت‌های OHLC |
| `tick_volume` | `int` | تعداد تیک‌ها در میله |
| `real_volume` | `int` | حجم واقعی (۰ اگر کارگزار آن را ارائه نکند) |
| `spread` | `int` | اسپرد در میله، بر حسب پوینت |
| `symbol` | `str` | نماد |
| `index` | `int` | اندیس میله در سری |

---

## 🧱 enumهای مرتبط (از proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — ورودی `timeframe`

| ثابت | معنی |
|----------|---------|
| `QH_PERIOD_M1` | ۱ دقیقه |
| `QH_PERIOD_M5` | ۵ دقیقه |
| `QH_PERIOD_M15` | ۱۵ دقیقه |
| `QH_PERIOD_M30` | ۳۰ دقیقه |
| `QH_PERIOD_H1` | ۱ ساعت |
| `QH_PERIOD_H4` | ۴ ساعت |
| `QH_PERIOD_D1` | ۱ روز |
| `QH_PERIOD_W1` | ۱ هفته |
| `QH_PERIOD_MN1` | ۱ ماه |

> دسترسی از طریق `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (توجه: این همان
> enum مربوط به `market_info` است که متد انتظار دارد — نه `QHB_PERIOD_*` با نام مشابه از
> ماژول مستقل `quote_history`.)

---

## 🧩 نکات و راهنماها

* **از enum درست استفاده کنید.** متد `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) را انتظار دارد. ارسال مقدار از ماژول دیگر مطابقت ندارد.
* **`from_time` / `to_time` الزامی‌اند** و از نوع datetime (UTC) هستند — محدوده تعداد میله‌های برگشتی را تعیین می‌کند.
* **`tick_volume` در برابر `real_volume`.** در فارکس بیشتر کارگزاران حجم تیک را گزارش می‌کنند؛ `real_volume` اغلب ۰ است.
* **میله‌ها بر اساس `time` مرتب‌اند**؛ `index` موقعیت آن‌ها در سری است.
* **برای یک قیمت زنده تکی** از [quote](quote.md) استفاده کنید؛ برای جریان زنده از [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 نمونه‌های استفاده

### 1) دریافت N میله ساعتی آخر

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
    print(f"{len(bars)} میله H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} حجم={b.tick_volume}")
    return bars
```

### 2) میانگین متحرک ساده قیمت‌های بسته شدن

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

### 3) میانگین محدوده روزانه (۱۴ روز آخر)

خواندن سریع نوسان به سبک ATR از میله‌های روزانه.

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

## ⚠️ مشکلات رایج

* **enum بازه زمانی نادرست.** از `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` استفاده کنید — نه `QHB_PERIOD_*` از ماژول دیگر.
* **محدوده خیلی گسترده.** بازه زمانی تنگ روی محدوده طولانی میله‌های زیادی برمی‌گرداند — پنجره را به آنچه نیاز دارید محدود کنید.
* **میله آخر ناقص.** جدیدترین میله ممکن است هنوز در حال شکل‌گیری باشد؛ آن را موقت در نظر بگیرید.
* **نتیجه خالی.** آخر هفته/تعطیلات یا محدوده خارج از نشست ممکن است میله کم یا هیچ میله‌ای برنگرداند — پیش از ایندکس‌کردن محافظ بگذارید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق.** H1 روی ۴۸ ساعت اخیر تعداد معقولی میله با `high >= low` و `low <= close <= high` برمی‌گرداند.
* **ترتیب.** میله‌ها در `time` صعودی‌اند؛ زمان آخرین میله نزدیک به اکنون است.
* **مقیاس بازه زمانی.** D1 روی ۱۴ روز حدود ۱۰–۱۴ میله برمی‌گرداند (روزهای معاملاتی)، خیلی کمتر از H1.

---

## 📚 همچنین ببینید

* [قیمت](quote.md)
* [چند قیمت](quote_many.md)
* [تیک نماد (جریان)](../5. Streaming_Methods/on_symbol_tick.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
