# قیمت

> آخرین قیمت یک نماد — bid، ask، بالاترین/پایین‌ترین روز و مهر زمانی.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.quote(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **بار داده:** `QuoteData`

## 💬 فقط نکات ضروری

* **چیست.** یک خواندن یک‌باره قیمت برای یک نماد: `bid`/`ask` جاری، `high`/`low` نشست، و زمان قیمت.
* **چرا لازم است.** برای خواندن بازار پیش از ثبت یا مدیریت سفارش.
* **چه زمانی استفاده شود.** خواندن‌های تکی. برای جریان پیوسته از [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) استفاده کنید.

---

## 🎯 هدف

* bid / ask جاری یک نماد
* بالاترین / پایین‌ترین نشست
* مهر زمانی قیمت (سرور / UTC)
* محاسبه اسپرد و بررسی قابلیت معامله

---

## امضای متد

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**پیام بار داده:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // بالاترین نشست
  double low = 6;       // پایین‌ترین نشست
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbol` | `str` | نام نماد، مثلاً `"EURUSD"`. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `QuoteData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `symbol` | `str` | نماد |
| `bid` | `float` | bid جاری (شما با bid می‌فروشید) |
| `ask` | `float` | ask جاری (شما با ask می‌خرید) |
| `high` / `low` | `float` | بالاترین / پایین‌ترین نشست |
| `date_time` / `date_time_utc` | `datetime` | زمان قیمت (سرور / UTC) |

---

## 🧩 نکات و راهنماها

* **اسپرد = `ask − bid`.** بر حسب واحد قیمت؛ برای بیان آن به پیپ، بر اندازه پیپ نماد تقسیم کنید.
* **خرید با ask، فروش با bid.** خرید بازار نزدیک `ask` پر می‌شود و فروش بازار نزدیک `bid` — اسپرد هزینه فوری ورود است.
* **نام فیلد زمان `date_time` است** (نه `time`). این یک Timestamp از نوع protobuf است — با `.ToDatetime()` تبدیل کنید.
* **هر فراخوانی یک نماد.** برای چند نماد از [quote_many](quote_many.md) استفاده کنید؛ برای جریان زنده از [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** اگر کارگزار قیمت برنگرداند، ممکن است ابتدا لازم باشد نماد انتخاب شود — نگاه کنید به [symbol_select](symbol_select.md).

---

## 🔗 نمونه‌های استفاده

### 1) Bid / ask / اسپرد

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} اسپرد={spread:.5f}")
    return q
```

### 2) فقط وقتی اسپرد تنگ است معامله کنید

محافظی که پیش از ورود فراخوانی می‌کنید — وقتی اسپرد به‌طور غیرعادی باز است (اخبار، ساعات کم‌نقدینگی) از ورود صرف‌نظر کنید.

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: اسپرد {spread:.5f} > {max_spread:.5f} — از ورود صرف‌نظر شد")
        return False
    return True

# کاربرد: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) قیمت در محدوده امروز کجاست؟

میانگین جاری را داخل بالاترین/پایین‌ترین نشست قرار دهید (۰٪ = پایین، ۱۰۰٪ = بالا).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: میانگین={mid:.5f} در [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}٪ از محدوده")
    return pct
```

---

## ⚠️ مشکلات رایج

* **تصویر لحظه‌ای است، نه جریان.** قیمت همان قیمت زمان فراخوانی است؛ آن را در حلقه تنگ نظرسنجی نکنید — برای به‌روزرسانی زنده از [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) استفاده کنید.
* **اسپرد بر حسب واحد قیمت است.** پیش از مقایسه بین نمادها، آن را با اندازه پیپ نماد به پیپ تبدیل کنید (نگاه کنید به [symbol_params_many](symbol_params_many.md)).
* **نمادهای انتخاب‌نشده.** برخی کارگزاران تا وقتی نماد در Market Watch نباشد خطا/قیمت خالی برمی‌گردانند.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق.** `ask >= bid` و هر دو مثبت؛ در طول نشست تقریباً `low <= bid <= high`.
* **نماد ناشناخته.** نام ساختگی `ApiExceptionMT4` را آشکار می‌کند، نه صفر خاموش.
* **بررسی اسپرد.** `spread_ok()` برای `max_spread` خیلی کوچک False و برای مقدار سخاوتمندانه True برمی‌گرداند.

---

## 📚 همچنین ببینید

* [چند قیمت](quote_many.md)
* [تاریخچه قیمت (OHLC)](quote_history.md)
* [تیک نماد (جریان)](../5. Streaming_Methods/on_symbol_tick.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
