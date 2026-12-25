# چند قیمت

> آخرین قیمت چند نماد در یک رفت‌وبرگشت.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.quote_many(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **بار داده:** `QuoteManyData`

## 💬 فقط نکات ضروری

* **چیست.** خواندن دسته‌ای قیمت — یک فراخوانی برای هر نماد درخواست‌شده یک `QuoteData` برمی‌گرداند.
* **چرا لازم است.** یک رفت‌وبرگشت برای یک سبد، به‌جای N فراخوانی جداگانه [quote](quote.md).
* **چه زمانی استفاده شود.** داشبوردها، استراتژی‌های چندنمادی، پویش همبستگی/اسپرد.

---

## 🎯 هدف

* قیمت فهرست نمادها به‌یکباره
* رفت‌وبرگشت کمتر از حلقه روی [quote](quote.md)
* همان فیلدهای هر نماد مانند یک قیمت تکی

---

## امضای متد

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**پیام بار داده:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // یک QuoteData برای هر نماد
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbols` | `list[str]` | نام نمادها، مثلاً `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `QuoteManyData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | یک قیمت برای هر نماد درخواست‌شده |

هر `QuoteData` دارای `symbol`، `bid`، `ask`، `high`، `low`، `date_time` / `date_time_utc` است — جزئیات فیلد را در [quote](quote.md) ببینید.

---

## 🧩 نکات و راهنماها

* **این را بر حلقه ترجیح دهید.** برای چند نماد، یک `quote_many` بهتر از N فراخوانی `quote` است — رفت‌وبرگشت کمتر و تصویر لحظه‌ای سازگار.
* **با `symbol` تطبیق دهید، نه با موقعیت.** نتیجه را با `q.symbol` ایندکس کنید و فرض نکنید ترتیب پاسخ با ترتیب درخواست یکی است.
* **همان شکل یک قیمت تکی** — اسپرد `ask − bid` است و زمان‌ها Timestamp از نوع protobuf هستند.
* **سبدهای بزرگ.** درخواست نمادهای زیاد اشکالی ندارد، اما فهرست را به آنچه واقعاً استفاده می‌کنید محدود کنید.

---

## 🔗 نمونه‌های استفاده

### 1) قیمت یک سبد در یک دیکشنری

با نماد ایندکس کنید تا جست‌وجوها مستقل از ترتیب باشند.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) رتبه‌بندی نمادها بر اساس اسپرد

ببینید ورود به کدام ابزارها همین حالا ارزان‌تر/گران‌تر است.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} اسپرد={sp:.5f}")
    return rows
```

### 3) تازه‌سازی تصویر فهرست دیده‌بانی

کل فهرست دیده‌بانی را یکجا برای یک تیک داشبورد بگیرید.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ مشکلات رایج

* **ترتیب را فرض نکنید.** نتایج را با `q.symbol` نگاشت کنید؛ فهرست پاسخ ممکن است ترتیب درخواست را بازتاب ندهد و نمادهای ناشناخته ممکن است حذف شوند.
* **تصویر لحظه‌ای است، نه جریان.** برای به‌روزرسانی پیوسته از [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) با فهرست نمادها استفاده کنید.
* **اسپرد بین نمادها فرق دارد.** هنگام رتبه‌بندی ابزارهایی با اندازه پیپ متفاوت، مقایسه را به پیپ انجام دهید (از طریق [symbol_params_many](symbol_params_many.md)).

---

## 🧪 پیشنهادهای آزمایش

* **پوشش.** درخواست ۳ نماد معتبر تا ۳ قیمت برمی‌گرداند؛ هر `symbol` یکی از همان درخواست‌شده‌هاست.
* **استقلال از ترتیب.** دیکشنری را بسازید و تأیید کنید جست‌وجو با نام، صرف‌نظر از ترتیب پاسخ، موفق است.
* **هم‌خوانی با قیمت تکی.** ورودی `quote_many` یک نماد با فراخوانی جداگانه [quote](quote.md) در همان لحظه مطابقت دارد (در حد نویز تیک).

---

## 📚 همچنین ببینید

* [قیمت](quote.md)
* [تاریخچه قیمت (OHLC)](quote_history.md)
* [تیک نماد (جریان)](../5. Streaming_Methods/on_symbol_tick.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
