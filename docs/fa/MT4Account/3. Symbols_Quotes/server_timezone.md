# منطقه زمانی سرور

> منطقه زمانی / اختلاف UTC سرور معاملاتی — مهرهای زمانی و نشست‌ها را با زمان کارگزار هم‌تراز کنید.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.server_timezone(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **بار داده:** `ServerTimezoneData`

## 💬 فقط نکات ضروری

* **چیست.** اختلاف UTC سرور کارگزار (و برچسب/منبع آن).
* **چرا لازم است.** مهرهای زمانی سرور به وقت کارگزارند؛ این متد امکان تبدیل به/از UTC و استدلال درباره نشست‌های معاملاتی را می‌دهد.
* **چه زمانی استفاده شود.** هنگام نمایش زمان‌ها، زمان‌بندی پیرامون نشست‌ها، یا مقایسه زمان سرور با UTC.

---

## 🎯 هدف

* اختلاف UTC سرور (ثانیه)
* برچسب سرور/منطقه زمانی
* منبع و اطلاعات اعتبارسنجی اختلاف

---

## امضای متد

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message ServerTimezoneRequest {
}
```

**پیام بار داده:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // برچسب سرور / منطقه زمانی
  int32 utc_offset_seconds = 2;       // اختلاف از UTC، بر حسب ثانیه
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: نحوه تعیین اختلاف
  Timestamp validated_utc = 4;        // آخرین اعتبارسنجی اختلاف (UTC)
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `ServerTimezoneData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `server` | `str` | برچسب سرور / منطقه زمانی |
| `utc_offset_seconds` | `int` | اختلاف از UTC، بر حسب ثانیه (مثلاً ۳۶۰۰ = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | نحوه تعیین اختلاف (enum، پایین را ببینید) |
| `validated_utc` | `datetime` | آخرین اعتبارسنجی اختلاف (Timestamp از نوع protobuf — از `.ToDatetime()` استفاده کنید) |

---

## 🧱 enumهای مرتبط (از proto)

### `SERVER_TIMEZONE_SOURCE` — فیلد `source`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | منبع نامشخص |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | اختلاف به‌صورت زنده از سرور خوانده شده |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | آخرین اختلاف اعتبارسنجی‌شده (کش‌شده) |

> دسترسی از طریق `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`.

---

## 🧩 نکات و راهنماها

* **اختلاف بر حسب ثانیه است.** برای ساعت بر ۳۶۰۰ تقسیم کنید (مثلاً `3600 → UTC+1`، `10800 → UTC+3`).
* **زمان سرور در برابر UTC.** `account_summary` هم `server_time` و هم `server_time_utc` را برمی‌گرداند؛ این فراخوانی اختلاف را می‌دهد تا هر مهر زمانی سرور را خودتان تبدیل کنید.
* **ساعت تابستانی.** بسیاری از سرورهای فارکس با ساعت تابستانی جابه‌جا می‌شوند — این را در شروع نشست بخوانید و اختلاف را در کد ثابت ننویسید.
* **در طول یک نشست به‌ندرت تغییر می‌کند** — یک‌بار بگیرید و کش کنید؛ روزانه یا هنگام اتصال مجدد تازه‌سازی کنید.

---

## 🔗 نمونه‌های استفاده

### 1) چاپ اختلاف سرور

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}ث)  منبع={tz.source}")
    return tz
```

### 2) تبدیل زمان سرور ↔ UTC

از اختلاف برای تبدیل مهر زمانی سرور به UTC (و برعکس) استفاده کنید.

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) آیا آخر هفته است (به وقت سرور)؟

معامله را پیرامون هفته کارگزار و با زمان محلی سرور فعال یا غیرفعال کنید.

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # شنبه/یکشنبه به وقت سرور
```

---

## ⚠️ مشکلات رایج

* **ثانیه، نه ساعت.** `utc_offset_seconds` بر حسب ثانیه است — پیش از قالب‌بندی تبدیل کنید.
* **رانش ساعت تابستانی.** اختلاف را در طول چند روز کش نکنید؛ کارگزاران با ساعت تابستانی جابه‌جا می‌شوند.
* **محاسبات نشست.** نشست‌های معاملاتی و رول‌اور به وقت سرور تعریف می‌شوند — پیش از مقایسه با زمان‌بندی UTC تبدیل کنید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق.** `utc_offset_seconds` مقداری معقول است (معمولاً مضرب ۱۸۰۰) و `server` غیرخالی است.
* **سازگاری.** `account_summary().server_time` منهای `server_time_utc` تقریباً برابر `utc_offset_seconds` است.
* **رفت‌وبرگشت تبدیل.** `utc_to_server(server_to_utc(dt))` همان datetime اصلی را برمی‌گرداند.

---

## 📚 همچنین ببینید

* [خلاصه حساب](../1. Account_Information/account_summary.md)
* [تاریخچه قیمت (OHLC)](quote_history.md)
* [نمادها](symbols.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
