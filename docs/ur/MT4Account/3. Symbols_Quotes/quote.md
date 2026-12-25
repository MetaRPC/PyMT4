# کوٹ

> ایک سمبل کا تازہ ترین کوٹ — bid، ask، دن کا high/low اور ٹائم اسٹیمپ۔

**API معلومات:**

* **لو لیول API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک سمبل کی ایک بار قیمت پڑھنا: موجودہ `bid`/`ask`، سیشن کا `high`/`low`، اور کوٹ کا وقت۔
* **اس کی ضرورت کیوں ہے۔** آرڈر رکھنے یا منظم کرنے سے پہلے مارکیٹ پڑھنے کے لیے۔
* **کب استعمال کریں۔** ایک بار پڑھنے کے لیے۔ مسلسل فیڈ کے لیے [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) استعمال کریں۔

---

## 🎯 مقصد

* سمبل کا موجودہ bid / ask
* سیشن کا high / low
* کوٹ کا ٹائم اسٹیمپ (سرور / UTC)
* اسپریڈ کا حساب اور تجارت کی اہلیت چیک کرنا

---

## طریقے کا دستخط

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload پیغام:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // سیشن کا high
  double low = 6;       // سیشن کا low
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbol` | `str` | سمبل کا نام، مثلاً `"EURUSD"`۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `QuoteData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `symbol` | `str` | سمبل |
| `bid` | `float` | موجودہ bid (آپ bid پر بیچتے ہیں) |
| `ask` | `float` | موجودہ ask (آپ ask پر خریدتے ہیں) |
| `high` / `low` | `float` | سیشن کا high / low |
| `date_time` / `date_time_utc` | `datetime` | کوٹ کا وقت (سرور / UTC) |

---

## 🧩 نوٹس اور تجاویز

* **اسپریڈ = `ask − bid`۔** قیمت کی اکائیوں میں؛ pips میں ظاہر کرنے کے لیے سمبل کے pip سائز سے تقسیم کریں۔
* **ask پر خریدیں، bid پر بیچیں۔** مارکیٹ خرید `ask` کے قریب فل ہوتی ہے، مارکیٹ فروخت `bid` کے قریب — اسپریڈ داخلے کی فوری لاگت ہے۔
* **وقت کا فیلڈ `date_time` ہے** (`time` نہیں)۔ یہ protobuf Timestamp ہے — `.ToDatetime()` سے تبدیل کریں۔
* **ہر کال میں ایک سمبل۔** کئی سمبلز کے لیے [quote_many](quote_many.md) استعمال کریں؛ لائیو اسٹریم کے لیے [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)۔
* **Market Watch۔** اگر بروکر قیمت نہ دے، تو سمبل کو پہلے منتخب کرنا پڑ سکتا ہے — دیکھیں [symbol_select](symbol_select.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) Bid / ask / اسپریڈ

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} اسپریڈ={spread:.5f}")
    return q
```

### 2) صرف تب ٹریڈ کریں جب اسپریڈ تنگ ہو

داخلے سے پہلے کال کرنے والا گارڈ — جب اسپریڈ غیر معمولی طور پر چوڑا ہو (خبریں، کم لیکویڈیٹی کے اوقات) تو داخلہ چھوڑ دیں۔

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: اسپریڈ {spread:.5f} > {max_spread:.5f} — داخلہ چھوڑیں")
        return False
    return True

# استعمال: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) قیمت آج کی رینج میں کہاں ہے؟

موجودہ mid کو سیشن کے high/low کے اندر رکھیں (0% = low، 100% = high)۔

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} [{q.low:.5f}, {q.high:.5f}] میں -> رینج کا {pct:.0f}%")
    return pct
```

---

## ⚠️ عام غلطیاں

* **اسنیپ شاٹ، اسٹریم نہیں۔** کوٹ کال کے وقت کی قیمت ہے؛ اسے تنگ لوپ میں پول نہ کریں — لائیو اپ ڈیٹس کے لیے [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) استعمال کریں۔
* **اسپریڈ قیمت کی اکائیوں میں ہے۔** سمبلز کے درمیان موازنے سے پہلے سمبل کے pip سائز سے pips میں تبدیل کریں (دیکھیں [symbol_params_many](symbol_params_many.md))۔
* **غیر منتخب سمبلز۔** کچھ بروکرز تب تک خرابی/خالی قیمت واپس کرتے ہیں جب تک سمبل Market Watch میں نہ ہو۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **کامیاب راستہ۔** `ask >= bid`، دونوں مثبت؛ سیشن کے دوران تقریباً `low <= bid <= high`۔
* **نامعلوم سمبل۔** جعلی نام `ApiExceptionMT4` دکھائے، خاموش صفر نہیں۔
* **اسپریڈ کی جانچ۔** `spread_ok()` بہت چھوٹے `max_spread` پر False اور فراخ حد پر True واپس کرے۔

---

## 📚 یہ بھی دیکھیں

* [کئی کوٹس](quote_many.md)
* [کوٹ کی تاریخ (OHLC)](quote_history.md)
* [سمبل ٹک (اسٹریم)](../5. Streaming_Methods/on_symbol_tick.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
