# پارامترهای نماد

> کتابچه قوانین هر نماد: تعداد رقم اعشار، محدودیت لات، سطح استاپ، ارزش تیک، حالت معامله و بیشتر — برای یک نماد یا همه آن‌ها.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.symbol_params_many(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **بار داده:** `SymbolParamsManyData`

## 💬 فقط نکات ضروری

* **چیست.** مشخصات معاملاتی نمادها — اعدادی که برای اندازه‌گذاری، گرد کردن و اعتبارسنجی سفارش لازم دارید.
* **چرا لازم است.** برای نرمال‌سازی حجم/قیمت، رعایت حداقل فاصله استاپ کارگزار، و محاسبه پول به‌ازای هر پیپ.
* **چه زمانی استفاده شود.** پیش از اندازه‌گذاری یا ارسال سفارش؛ نتیجه را کش کنید و گاه‌به‌گاه تازه‌سازی کنید.

---

## 🎯 هدف

* حداقل / حداکثر / گام / سقف حجم
* تعداد رقم اعشار و اندازه پوینت (دقت)
* سطوح استاپ و فریز (حداقل فاصله SL/TP)
* ارزش تیک / اندازه تیک / اندازه قرارداد (محاسبات سود/زیان)
* حالت معامله، حالت اجرا، حالت محاسبه مارجین
* سواپ، مارجین، ارزهای پایه/سود/مارجین

---

## امضای متد

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // یک نماد؛ برای همه حذف/خالی بگذارید
}
```

**پیام بار داده:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` دارای ۶۷ فیلد است؛ موارد مرتبط با معامله در پایین آمده‌اند.

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbol_name` | str، اختیاری | محدود به یک نماد؛ برای همه نمادها حذف کنید. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `SymbolParamsManyData`

`symbol_infos` — فهرستی از `SymbolParamsManyInfo`. فیلدهای کلیدی (به نام‌های PascalCase توجه کنید):

**هویت و دقت**

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `SymbolName` | `str` | نام نماد |
| `Digits` | `int` | تعداد رقم اعشار قیمت |
| `Point` | `float` | اندازه پوینت (مثلاً ۰٫۰۰۰01) |
| `SymDescription` | `str` | توضیح قابل‌فهم برای انسان |
| `Path` | `str` | مسیر/دسته Market Watch |

**حجم (لات)**

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | حداقل / حداکثر لات هر سفارش |
| `VolumeStep` | `float` | گام افزایش لات |
| `VolumeLimit` | `float` | حداکثر حجم کل هر نماد (۰ = بدون سقف) |

**قوانین معامله**

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | حداقل فاصله (پوینت) SL/TP از قیمت |
| `TradeFreezeLevel` | `int` | فاصله فریز (پوینت) نزدیک قیمت |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | آنچه مجاز است (کامل / فقط خرید / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | مدل اجرا |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | حالت محاسبه مارجین |

**محاسبات سود/زیان و هزینه**

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | پول هر تیک برای ۱ لات |
| `TradeTickSize` | `float` | تغییر قیمت یک تیک |
| `TradeContractSize` | `float` | واحد در هر لات |
| `SwapLong` / `SwapShort` | `float` | نرخ‌های سواپ |
| `MarginInitial` | `float` | مارجین اولیه هر لات |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | ارزهای نماد |

**قیمت‌ها** (`Bid`، `BidHigh`، `BidLow`، `AskHigh`، `AskLow`، `SessionOpen`، `SessionClose`، …) نیز برای راحتی موجودند.

---

## 🧱 enumهای مرتبط (از proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — فیلد `TradeMode`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | معامله غیرفعال |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | فقط خرید |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | فقط فروش |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | فقط بستن |
| `SYMBOL_TRADE_MODE_FULL` | 4 | دسترسی کامل |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — فیلد `TradeExeMode`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | اجرای درخواستی |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | اجرای فوری |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | اجرای بازار |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | اجرای بورس |

### `SP_ENUM_TRADE_CALC_MODE` — فیلد `TradeCalcMode`

| ثابت | مقدار | معنی |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | محاسبه مارجین فارکس |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | محاسبه مارجین آتی |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | محاسبه مارجین CFD |

> دسترسی از طریق `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` و مانند آن.

---

## 🧩 نکات و راهنماها

* **نام فیلدها PascalCase است.** بیشتر فیلدها `Digits`، `Point`، `VolumeMin`، `TradeMode` هستند — با حرف بزرگ، برخلاف snake_case در جاهای دیگر API.
* **سطح استاپ بر حسب پوینت است، نه پیپ.** `TradeStopsLevel` حداقل فاصله SL/TP بر حسب پوینت است — با `Point` تبدیل کنید (و به‌خاطر داشته باشید روی نمادهای ۵ رقمی ۱ پیپ = ۱۰ پوینت).
* **این منبع نرمال‌سازی است.** `VolumeMin/Max/Step` لات را گرد می‌کنند؛ `Digits`/`Point` قیمت را گرد می‌کنند. `normalize_lot` / `normalize_price` در MT4Sugar روی همین‌ها ساخته شده‌اند.
* **یکی یا همه را درخواست کنید.** برای یک نماد `symbol_name` را بفرستید؛ آن را حذف کنید تا کل جدول گرفته شود (ممکن است بزرگ باشد).
* **کش کنید.** این‌ها در طول روز به‌ندرت تغییر می‌کنند — یک‌بار بگیرید و دوباره استفاده کنید، و گاه‌به‌گاه تازه‌سازی کنید.

---

## 🔗 نمونه‌های استفاده

### 1) نرمال‌سازی لات طبق قوانین کارگزار

هر حجم موردنظر را به محدوده مجاز `[min, max]` روی گام درست گرد کنید.

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) آیا SL من به‌اندازه کافی از قیمت دور است؟

فاصله استاپ را پیش از ارسال سفارش در برابر `TradeStopsLevel` اعتبارسنجی کنید.

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL خیلی نزدیک است: {sl_distance_price:.5f} < حداقل {min_distance:.5f}")
        return False
    return True
```

### 3) پول هر پیپ برای یک لات

ارزش سود/زیان یک پیپ را برای اندازه‌گذاری بر اساس ریسک محاسبه کنید.

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # پیپ = ۱۰ پوینت روی نمادهای ۵/۳ رقمی، وگرنه ۱ پوینت
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: حدود {value:.2f} {info.CurrencyProfit} به ازای هر پیپ برای {lots} لات")
    return value
```

---

## ⚠️ مشکلات رایج

* **PascalCase، نه snake_case.** `info.VolumeMin`، نه `info.volume_min` — یک `AttributeError` آسان.
* **پوینت در برابر پیپ.** `TradeStopsLevel`، `TradeFreezeLevel` و `Point` بر حسب پوینت‌اند؛ پیش از مقایسه با SL/TP مبتنی بر پیپ به پیپ تبدیل کنید.
* **`TradeStopsLevel` ممکن است ۰ باشد.** برخی کارگزاران ۰ گزارش می‌کنند (بدون حداقل) — آنگاه SL/TP می‌تواند هر جا باشد، اما همچنان به `Digits` نرمال کنید.
* **بار داده بزرگ برای «همه».** حذف `symbol_name` همه نمادها را برمی‌گرداند — وقتی فقط یکی لازم است همان یکی را درخواست کنید.

---

## 🧪 پیشنهادهای آزمایش

* **یک نماد.** `symbol_params_many("EURUSD").symbol_infos` یک ورودی با `SymbolName == "EURUSD"` دارد.
* **نرمال‌سازی.** `normalize_lot(..., 0.0234)` مضربی از `VolumeStep` داخل `[VolumeMin, VolumeMax]` برمی‌گرداند.
* **همه نمادها.** حذف `symbol_name` چند ورودی برمی‌گرداند؛ هر کدام `Digits` و `VolumeStep` مثبت دارند.

---

## 📚 همچنین ببینید

* [ارزش و اندازه تیک](tick_value_with_size.md)
* [نمادها](symbols.md)
* [قیمت](quote.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
