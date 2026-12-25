# سمبل منتخب کریں (Market Watch)

> سمبل کو Market Watch میں شامل کریں، یا وہاں سے ہٹائیں۔

**API معلومات:**

* **لو لیول API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ٹرمینل کے Market Watch میں سمبل کو ٹوگل کریں (select = شامل، deselect = ہٹانا)۔
* **اس کی ضرورت کیوں ہے۔** کچھ بروکرز سمبل کا کوٹ یا ٹریڈ تب تک نہیں دیتے جب تک اسے منتخب نہ کیا جائے۔
* **کب استعمال کریں۔** ایسے سمبل پر کوٹ/ٹریڈ سے پہلے جو ابھی Market Watch میں نہ ہو۔

---

## 🎯 مقصد

* سمبل کو Market Watch میں شامل کرنا
* سمبل کو Market Watch سے ہٹانا
* `success` کے ذریعے عمل کی تصدیق

---

## طریقے کا دستخط

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch میں شامل، False = ہٹائیں
}
```

**Payload پیغام:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `symbol` | `str` | سمبل کا نام۔ |
| `select` | `bool` | Market Watch میں شامل کرنے کے لیے `True`، ہٹانے کے لیے `False`۔ ڈیفالٹ `True`۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `SymbolSelectData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `success` | `bool` | اگر select/deselect لاگو ہو گیا تو True |

---

## 🧩 نوٹس اور تجاویز

* **کوٹ/ٹریڈ سے پہلے منتخب کریں** ان سمبلز کو جو Market Watch میں نہیں — کچھ بروکرز غیر منتخب سمبلز کا ڈیٹا/آرڈر مسترد کرتے ہیں۔
* **صفائی کے لیے deselect کریں** (`select=False`)، لیکن ایسا سمبل نہ ہٹائیں جس کے ابھی کھلے آرڈر یا فعال سبسکرپشنز ہوں۔
* **تقریباً idempotent۔** پہلے سے منتخب سمبل کو دوبارہ منتخب کرنے پر صرف `success=True` واپس آتا ہے۔
* **پہلے نام کی تصدیق کریں** [symbols](symbols.md) سے — غیر موجود سمبل منتخب کرنا ناکام ہوتا ہے۔

---

## 🔗 استعمال کی مثالیں

### 1) یقینی بنائیں کہ سمبل استعمال کے لیے تیار ہے

کسی نامانوس سمبل پر کوٹ/ٹریڈ سے پہلے کال کرنے والا ہیلپر۔

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol} منتخب نہیں ہو سکا")
    return res.success

# استعمال:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) شامل کریں پھر ہٹائیں

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # صفائی
```

### 3) واچ لسٹ تیار کریں

حکمتِ عملی کو جن سمبلز کی ضرورت ہے، انہیں پہلے سے منتخب کریں۔

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("منتخب کرنے میں ناکامی:", missing)
    return ok
```

---

## ⚠️ عام غلطیاں

* **غلط سمبل۔** اکاؤنٹ پر موجود نہ ہونے والا نام منتخب کرنا ناکام ہوتا ہے (یا استثنا اٹھاتا ہے) — پہلے [symbols](symbols.md) کے مطابق حل کریں۔
* **فعال سمبلز کو deselect نہ کریں۔** کھلے آرڈر یا لائیو اسٹریمز والے سمبل کو ہٹانے سے وہ متاثر ہو سکتے ہیں۔
* **انتخاب ≠ ڈیٹا کی ضمانت۔** `success=True` کا مطلب ہے کہ یہ Market Watch میں ہے؛ پہلا کوٹ ڈیٹا بھرنے تک ایک لمحہ تاخیر کر سکتا ہے۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **درست سمبل منتخب کریں۔** `success=True` واپس آئے؛ اس کے بعد [quote](quote.md) کام کرے۔
* **Deselect۔** منتخب سمبل کے لیے `select=False` پر `success=True` واپس آئے۔
* **غلط نام۔** جعلی سمبل `success=False` واپس کرے یا `ApiExceptionMT4` اٹھائے۔

---

## 📚 یہ بھی دیکھیں

* [سمبلز](symbols.md)
* [کوٹ](quote.md)
* [سمبل پیرامیٹرز](symbol_params_many.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
