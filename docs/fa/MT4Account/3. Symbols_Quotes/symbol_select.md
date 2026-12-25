# انتخاب نماد (Market Watch)

> افزودن نماد به Market Watch یا حذف آن از آنجا.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.symbol_select(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **بار داده:** `SymbolSelectData`

## 💬 فقط نکات ضروری

* **چیست.** روشن/خاموش کردن نماد در Market Watch ترمینال (انتخاب = افزودن، لغو انتخاب = حذف).
* **چرا لازم است.** برخی کارگزاران تا وقتی نماد انتخاب نشده باشد، قیمت نمی‌دهند یا معامله را نمی‌پذیرند.
* **چه زمانی استفاده شود.** پیش از گرفتن قیمت/معامله روی نمادی که ممکن است هنوز در Market Watch نباشد.

---

## 🎯 هدف

* افزودن نماد به Market Watch
* حذف نماد از Market Watch
* تأیید عملیات از طریق `success`

---

## امضای متد

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = افزودن به Market Watch، False = حذف
}
```

**پیام بار داده:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbol` | `str` | نام نماد. |
| `select` | `bool` | `True` برای افزودن به Market Watch، `False` برای حذف. پیش‌فرض `True`. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `SymbolSelectData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `success` | `bool` | True اگر انتخاب/لغو انتخاب اعمال شده باشد |

---

## 🧩 نکات و راهنماها

* **پیش از گرفتن قیمت/معامله انتخاب کنید** نمادهایی را که در Market Watch نیستند — برخی کارگزاران داده/سفارش نمادهای انتخاب‌نشده را رد می‌کنند.
* **برای مرتب‌سازی لغو انتخاب کنید** (`select=False`)، اما نمادی را که هنوز سفارش باز یا اشتراک فعال دارد حذف نکنید.
* **تقریباً بی‌اثر در تکرار.** انتخاب نمادی که از قبل انتخاب شده فقط `success=True` برمی‌گرداند.
* **ابتدا نام را اعتبارسنجی کنید** با [symbols](symbols.md) — انتخاب نماد ناموجود شکست می‌خورد.

---

## 🔗 نمونه‌های استفاده

### 1) اطمینان از آماده بودن نماد برای استفاده

تابعی کمکی که پیش از گرفتن قیمت/معامله روی نماد ناآشنا فراخوانی می‌شود.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"انتخاب {symbol} ممکن نشد")
    return res.success

# کاربرد:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) افزودن و سپس حذف

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # مرتب‌سازی
```

### 3) آماده‌سازی فهرست دیده‌بانی

همه نمادهای موردنیاز استراتژی را از ابتدا انتخاب کنید.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("انتخاب ناموفق بود:", missing)
    return ok
```

---

## ⚠️ مشکلات رایج

* **نماد نامعتبر.** انتخاب نامی که روی حساب نیست شکست می‌خورد (یا استثنا پرتاب می‌کند) — ابتدا آن را با [symbols](symbols.md) تطبیق دهید.
* **نمادهای فعال را لغو انتخاب نکنید.** حذف نمادی با سفارش باز یا جریان زنده می‌تواند آن‌ها را مختل کند.
* **انتخاب ≠ تضمین داده.** `success=True` یعنی نماد در Market Watch است؛ ممکن است اولین قیمت هنوز لحظه‌ای تأخیر داشته باشد تا پر شود.

---

## 🧪 پیشنهادهای آزمایش

* **انتخاب نماد معتبر.** `success=True` برمی‌گرداند؛ [quote](quote.md) بعدی کار می‌کند.
* **لغو انتخاب.** `select=False` برای نماد انتخاب‌شده `success=True` برمی‌گرداند.
* **نام نامعتبر.** نماد ساختگی `success=False` برمی‌گرداند یا `ApiExceptionMT4` پرتاب می‌کند.

---

## 📚 همچنین ببینید

* [نمادها](symbols.md)
* [قیمت](quote.md)
* [پارامترهای نماد](symbol_params_many.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
