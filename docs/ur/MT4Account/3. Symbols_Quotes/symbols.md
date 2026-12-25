# سمبلز

> اکاؤنٹ پر دستیاب سمبلز کی مکمل فہرست — نام اور ان کا انڈیکس۔

**API معلومات:**

* **لو لیول API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** اس اکاؤنٹ پر بروکر جو آلات دکھاتا ہے، وہ سب `(name, index)` جوڑوں کی صورت میں۔
* **اس کی ضرورت کیوں ہے۔** رن ٹائم پر قابلِ تجارت سمبلز دریافت کرنے اور صارف کے ان پٹ کی تصدیق کے لیے۔
* **کب استعمال کریں۔** آغاز پر، سمبل منتخب کرنے والی فہرست بناتے وقت، یا کسی نامعلوم نام پر کوٹ/ٹریڈ سے پہلے۔

---

## 🎯 مقصد

* بروکر سے سمبلز کی مکمل فہرست
* استعمال سے پہلے سمبل کے نام کی تصدیق
* دیگر کالز کے لیے تلاش کی فہرست (نام → انڈیکس) بنانا

---

## طریقے کا دستخط

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message SymbolsRequest {
}
```

**Payload پیغام:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `SymbolsData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | تمام دستیاب سمبلز |

ہر `SymbolNameInfo`:

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `symbol_name` | `str` | سمبل کا نام (مثلاً `"EURUSD"`) |
| `symbol_index` | `int` | بروکر کا تفویض کردہ انڈیکس |

---

## 🧩 نوٹس اور تجاویز

* **فیلڈ کے نام کا خیال رکھیں۔** دہرایا جانے والا فیلڈ `SymbolNameInfos` ہے (PascalCase) — `data.SymbolNameInfos`، `symbol_name_infos` نہیں۔
* **نام بروکر کے ہیں۔** سمبلز کے ساتھ لاحقے ہو سکتے ہیں (`EURUSD.m`، `EURUSD-ECN`) — کبھی یہ نہ سمجھیں کہ خالی `"EURUSD"` موجود ہے؛ فہرست چیک کریں۔
* **یہ کیٹلاگ ہے، قواعد نہیں۔** لاٹ کی حدیں، ڈِجٹس اور ٹریڈ موڈ کے لیے [symbol_params_many](symbol_params_many.md) استعمال کریں؛ قیمتوں کے لیے [quote](quote.md)۔
* **Market Watch۔** کچھ بروکرز کوٹ سے پہلے سمبل کا انتخاب ضروری سمجھتے ہیں — دیکھیں [symbol_select](symbol_select.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) فہرست اور گنتی

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} سمبلز، مثلاً {names[:8]}")
    return names
```

### 2) کیا سمبل موجود ہے (لاحقوں کی اجازت کے ساتھ)؟

مطلوبہ سمبل کی تصدیق کریں، اور بروکر کے لاحقوں کو برداشت کریں۔

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # اس پہلے نام پر واپس جائیں جو بنیادی سمبل سے شروع ہوتا ہے
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' نہیں ملا؛ '{matches[0]}' استعمال ہو رہا ہے")
        return matches[0]
    raise ValueError(f"{wanted!r} سے مماثل کوئی سمبل نہیں")
```

### 3) نام → انڈیکس نقشہ

ایسی تلاش بنائیں جسے آپ کہیں اور دوبارہ استعمال کر سکیں۔

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ عام غلطیاں

* **غلط فیلڈ نام۔** یہ `SymbolNameInfos` ہے (بڑا S، جمع) — `AttributeError` کا عام سبب۔
* **لاحقے۔** `"EURUSD"` کو ہارڈ کوڈ نہ کریں؛ اصل فہرست کے مطابق حل کریں تاکہ لاحقے استعمال کرنے والے بروکرز پر بھی کام چلے۔
* **صرف کیٹلاگ۔** یہاں قیمتیں یا ٹریڈنگ قواعد نہیں — [quote](quote.md) / [symbol_params_many](symbol_params_many.md) کے ساتھ جوڑیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خالی نہیں۔** منسلک ڈیمو اکاؤنٹ پر `SymbolNameInfos` میں کئی اندراجات ہوں اور نام منفرد ہوں۔
* **حل۔** `resolve_symbol("EURUSD")` فہرست میں موجود حقیقی نام واپس کرے۔
* **نقشے کی سالمیت۔** نام→انڈیکس نقشے کی لمبائی سمبل فہرست کے برابر ہو (کوئی دہرایا ہوا نام نہ ہو)۔

---

## 📚 یہ بھی دیکھیں

* [کوٹ](quote.md)
* [سمبل پیرامیٹرز](symbol_params_many.md)
* [سمبل منتخب کریں (Market Watch)](symbol_select.md)

* **واپس:** [سمبلز اور کوٹس — جائزہ](Symbols_Quotes.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
