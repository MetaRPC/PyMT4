# ارزش و اندازه تیک

> ارزش تیک، اندازه تیک و اندازه قرارداد هر نماد — ورودی‌های محاسبه سود/زیان و اندازه‌گذاری موقعیت بر اساس ریسک.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.tick_value_with_size(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **بار داده:** `TickValueWithSizeData`

## 💬 فقط نکات ضروری

* **چیست.** برای هر نماد درخواست‌شده: ارزش پولی یک تیک، اندازه قیمتی یک تیک، و اندازه قرارداد (واحد در هر لات).
* **چرا لازم است.** برای تبدیل پیپ به پول — ارزش هر پیپ، برآورد سود/زیان، و اندازه‌گذاری لات بر اساس ریسک.
* **چه زمانی استفاده شود.** هنگام محاسبه اندازه موقعیت از ریسک دلاری/درصدی، یا ارزش‌گذاری یک حرکت.

---

## 🎯 هدف

* ارزش تیک (پول هر تیک برای ۱ لات)
* اندازه تیک (تغییر قیمت یک تیک)
* اندازه قرارداد (واحد در هر لات)
* سبک — فقط اعداد لازم برای اندازه‌گذاری

---

## امضای متد

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**پیام بار داده:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // پول هر تیک، ۱ لات
  double TradeTickSize = 4;       // تغییر قیمت هر تیک
  double TradeContractSize = 5;   // واحد در هر لات
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | نمادهای مورد پرسش، مثلاً `["EURUSD", "XAUUSD"]`. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم کنید. |

---

## ⬆️ خروجی — `TickValueWithSizeData`

`infos` — فهرستی از `SymbolTickValueWithSizeInfo`:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `symbolName` | `str` | نماد (توجه: camelCase) |
| `TradeTickValue` | `float` | ارزش پولی یک تیک، برای ۱ لات (به ارز سپرده) |
| `TradeTickSize` | `float` | تغییر قیمت یک تیک |
| `TradeContractSize` | `float` | واحد در هر لات |
| `index` | `int` | موقعیت در درخواست |

---

## 🧩 نکات و راهنماها

* **این زیرمجموعه‌ای از [symbol_params_many](symbol_params_many.md) است** که برای اندازه‌گذاری لازم است — وقتی فقط اعداد تیک/قرارداد چند نماد را یکجا می‌خواهید از این استفاده کنید.
* **پول هر پیپ** = `TradeTickValue × (pip_size / TradeTickSize)`، که در فارکس ۳/۵ رقمی `pip_size` برابر ۱۰ × پوینت است (`Point`/`Digits` را از [symbol_params_many](symbol_params_many.md) بگیرید).
* **نام فیلدها ترکیبی از حروف بزرگ و کوچک است.** `symbolName` به camelCase است؛ `TradeTickValue` / `TradeTickSize` / `TradeContractSize` به PascalCase هستند.
* **مقادیر برای ۱ لات‌اند** و به ارز سپرده حساب هستند — در اندازه لات خود ضرب کنید.
* **MT4Sugar روی این ساخته شده** برای `calc_lot_by_risk` / `calc_cash_risk`.

---

## 🔗 نمونه‌های استفاده

### 1) ارزش تیک برای یک سبد

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} ارزش_تیک={i.TradeTickValue:.5f} "
              f"اندازه_تیک={i.TradeTickSize:.5f} قرارداد={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) پول هر پیپ

ارزش تیک را به ارزش هر پیپ تبدیل کنید (به اندازه پیپ نماد نیاز دارد).

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} به ازای هر پیپ برای {lots} لات")
    return value
```

### 3) اندازه لات بر اساس ریسک

موقعیت را طوری اندازه بگیرید که برخورد به حد ضرر هزینه ثابتی داشته باشد.

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # ارزش هر پیپ برای ۱ لات
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # گرد کردن به گام حجم کارگزار
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"ریسک {risk_amount:.2f} @ حد ضرر {sl_pips} پیپ -> {lots:.2f} لات")
    return round(lots, 2)
```

---

## ⚠️ مشکلات رایج

* **فیلدهای با حروف ترکیبی.** `symbolName` (camelCase) اما `TradeTickValue` (PascalCase) — دقیقاً همان‌ها را بنویسید.
* **برای ۱ لات.** به‌خاطر داشته باشید با اندازه لات مقیاس کنید؛ مقادیر خام یک لات را فرض می‌کنند.
* **پیپ در برابر تیک.** تیک ≠ پیپ. با اندازه پیپ نماد تبدیل کنید (`Point`/`Digits` از [symbol_params_many](symbol_params_many.md)).
* **ارز سپرده.** `TradeTickValue` از قبل به ارز حساب شماست — تبدیل ارزی لازم نیست.

---

## 🧪 پیشنهادهای آزمایش

* **نماد شناخته‌شده.** برای EURUSD روی حساب USD، `TradeTickValue` ≈ ۱٫۰ برای ۱ لات با اندازه تیک ۰٫۰۰۰01.
* **دسته‌ای.** درخواست ۳ نماد تا ۳ `infos` برمی‌گرداند؛ با `symbolName` تطبیق دهید.
* **عقلانی بودن اندازه‌گذاری.** `lot_for_risk(risk=50, sl_pips=50)` روی EURUSD حدود ۰٫۱۰ لات برمی‌گرداند (≈ ۱ دلار/پیپ) — با ارزش تیک واقعی تنظیم کنید.

---

## 📚 همچنین ببینید

* [پارامترهای نماد](symbol_params_many.md)
* [نمادها](symbols.md)
* [خلاصه حساب](../1. Account_Information/account_summary.md)

* **بازگشت به:** [نمادها و قیمت‌ها — نمای کلی](Symbols_Quotes.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
