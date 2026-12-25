# اکسترمم‌های P/L تحقق‌نیافته

> برای هر سفارش باز، **بهترین و بدترین P/L شناور** که به آن رسیده است (همراه با مهر زمانی) — داده کلاسیک نوسان MFE / MAE.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.trade_unrealized_pl(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 فقط نکات ضروری

* **چیست.** برای هر سفارش باز، بیشترین P/L شناور مطلوب (`max_unrealized_pl`) و بیشترین P/L شناور نامطلوب (`min_unrealized_pl`) از زمان باز شدن، هر کدام با مهر زمانی.
* **چرا لازم است.** تحلیل MFE/MAE — معاملات پیش از خروج چقدر به نفع شما پیش می‌روند، و پیش از بازگشت چقدر عمیق فرو می‌روند.
* **چه زمانی استفاده شود.** تنظیم محل حد ضرر / حد سود و منطق دنبال‌کننده بر اساس رفتار واقعی.

---

## 🎯 هدف

* دیدن اوج سودی که هر سفارش باز به آن رسیده (MFE)
* دیدن عمیق‌ترین افت سرمایه‌ای که هر سفارش باز تحمل کرده (MAE)
* مهر زمانی هر دو اکسترمم (سرور و UTC)
* هدایت تصمیم‌های SL/TP و دنبال‌کننده بر پایه داده

---

## امضای متد

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // شروع ISO-8601؛ خالی = کل تاریخچه
  string from_utc = 2;   // شروع ISO-8601 به UTC
}
```

**پیام Payload:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // زمان رسیدن به اوج سود
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — بهترین P/L شناور
  Timestamp min_unrealized_time = 6;      // زمان رسیدن به عمیق‌ترین زیان
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — بدترین P/L شناور
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `from_time` | datetime، اختیاری | آغاز بازه؛ به رشته ISO-8601 سریال می‌شود. برای کل تاریخچه حذف کنید. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `TradeUnrealizedPLData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | یک ورودی برای هر سفارش با داده نوسان |

هر `TradeUnrealizedExtremaData`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `ticket` | `int` | تیکت سفارش |
| `symbol` | `str` | نماد |
| `max_unrealized_pl` | `float` | **MFE** — بالاترین P/L شناور رسیده‌شده |
| `max_unrealized_time` / `_utc` | `datetime` | زمان وقوع MFE (سرور / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — پایین‌ترین P/L شناور رسیده‌شده |
| `min_unrealized_time` / `_utc` | `datetime` | زمان وقوع MAE (سرور / UTC) |

---

## 🧩 نکات و توصیه‌ها

* **MFE در برابر MAE.** `max_unrealized_pl` نشان می‌دهد معامله چقدر خوب شده (Maximum Favorable Excursion)؛ `min_unrealized_pl` نشان می‌دهد چقدر بد شده (Maximum Adverse Excursion). هر دو مقدار *شناور* دیده‌شده هنگام باز بودن سفارش‌اند، نه نتیجه تحقق‌یافته.
* **برای اندازه حد ضرر از آن استفاده کنید.** اگر برنده‌ها معمولاً تا −15 پیپ (MAE) فرو می‌روند و بعد حرکت می‌کنند، حد ضرر −10 پیپ خیلی تنگ بوده است. اگر MFE خیلی بیشتر از خروج‌های واقعی شماست، TP شما پول را روی میز جا می‌گذارد.
* **علامت‌ها مهم‌اند.** `max_unrealized_pl` معمولاً ≥ 0 و `min_unrealized_pl` معمولاً ≤ 0 است، اما معامله‌ای که هرگز در سود نبوده می‌تواند MFE منفی داشته باشد — مثبت بودن را فرض نکنید.
* **مهرهای زمانی از نوع Timestamp در protobuf هستند** — با `.ToDatetime()` تبدیل کنید.
* **`from_time` مجموعه را محدود می‌کند**؛ برای همه موارد موجود حذف کنید.

---

## 🔗 نمونه‌های استفاده

### 1) جدول MFE / MAE

برای هر سفارش نشان دهید چقدر به نفع شما پیش رفته و چقدر عمیق فرو رفته است.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'تیکت':>10} {'نماد':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) آیا حد ضررهایم خیلی تنگ بودند؟

برنده‌هایی را پیدا کنید که اول زیر آب رفتند — MAE آن‌ها فاصله حد ضرری را که واقعاً لازم داشتند نشان می‌دهد.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # عمیق‌ترین اول
    print(f"{len(deep)} سفارش پیش از این به زیر {threshold:.2f} فرو رفت:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} در {when:%Y-%m-%d %H:%M}")
```

### 3) آشکارساز پس‌دادن سود

سفارش‌هایی را برجسته کنید که به اوج محکمی رسیده‌اند — نامزدهایی که حد ضرر دنبال‌کننده یا TP زودتر سود بیشتری را قفل می‌کرد.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: اوج در {e.max_unrealized_pl:.2f} "
                  f"(بدترین {e.min_unrealized_pl:.2f}) — خروج/دنبال‌کننده را بازبینی کنید")
```

---

## ⚠️ دام‌ها

* **فقط سفارش‌های باز.** این اکسترمم‌ها مسیر تاکنون سفارش‌های هم‌اکنون باز را توصیف می‌کنند؛ برای نتایج معامله بسته‌شده از [orders_history](../2. Orders_History/orders_history.md) یا [trade_stats](trade_stats.md) استفاده کنید.
* **شناور است، نه تحقق‌یافته.** MFE بالا به این معنا نیست که آن سود را گرفته‌اید — دقیقاً همین نکته بررسی پس‌دادن سود است.
* **وقتی سفارش بازی نیست خالی است.** بدون سفارش باز، `extrema` خالی است — حالت صفر را مدیریت کنید.

---

## 🧪 پیشنهادهای آزمایش

* **با سفارش باز.** `extrema` غیرخالی است؛ برای هر ورودی `max_unrealized_pl >= min_unrealized_pl`.
* **حساب بدون سفارش باز.** فهرست خالی `extrema` را بدون خطا برمی‌گرداند.
* **صحت مهر زمانی.** `min_unrealized_time` / `max_unrealized_time` به datetimeهایی تبدیل می‌شوند که پس از زمان باز شدن سفارش قرار دارند.

---

## 📚 همچنین ببینید

* [خلاصه حساب](account_summary.md)
* [آمار معاملات](trade_stats.md)
* [منحنی ارزش ویژه](equity_history.md)
* [آمار + ارزش ویژه + معاملات](trade_stats_equity_history.md)

* **بازگشت به:** [اطلاعات حساب — نمای کلی](Account_Information.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
