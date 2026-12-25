# آرڈر میں ترمیم

> موجودہ آرڈر کا SL، TP، پینڈنگ قیمت یا میعاد تبدیل کریں۔

**API معلومات:**

* **لو لیول API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **پے لوڈ:** `OrderModifyData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** پہلے سے موجود آرڈر کا SL/TP (اور پینڈنگ آرڈرز کے لیے داخلے کی قیمت / میعاد) اپ ڈیٹ کرتا ہے۔
* **آپ کو اس کی ضرورت کیوں ہے۔** بند کیے بغیر لائیو آرڈرز سنبھالنے کے لیے — ٹریلنگ اسٹاپ، بریک ایون، پینڈنگ کی قیمت بدلنا۔
* **کب استعمال کریں۔** جب بھی تحفظ یا پینڈنگ قیمت ایڈجسٹ کریں۔ MT4Sugar کے `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` اسے لپیٹتے ہیں۔

---

## 🎯 مقصد

* لائیو آرڈر پر SL / TP تبدیل کرنا
* پینڈنگ آرڈر کی قیمت بدلنا
* پینڈنگ آرڈر کی میعاد اپ ڈیٹ کرنا

---

## میتھڈ دستخط

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // پینڈنگ آرڈر کی قیمت
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc بھی)
}
```

**پے لوڈ پیغام:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `order_ticket` | `int` | جس ticket میں ترمیم کرنی ہے۔ |
| `new_price` | float، اختیاری | نئی پینڈنگ آرڈر قیمت (بھرے ہوئے مارکیٹ آرڈرز پر نظرانداز)۔ |
| `new_stop_loss` | float، اختیاری | نئی SL قیمت۔ |
| `new_take_profit` | float، اختیاری | نئی TP قیمت۔ |
| `new_expiration` | datetime، اختیاری | نئی میعاد (پینڈنگ آرڈرز)۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OrderModifyData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | تبدیلی لاگو ہوئی تو True |

> ناکامی پر کال `ApiExceptionMT4` اٹھاتی ہے — مثلاً SL/TP بہت قریب ہو تو `ERR_INVALID_STOPS` (130)، یا کچھ نہ بدلا ہو یا آرڈر مارکیٹ کے بہت قریب ہو تو `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145)۔

---

## 🧩 نوٹس اور تجاویز

* **قیمتیں، pips نہیں۔** `new_stop_loss` / `new_take_profit` مطلق قیمتیں ہیں — pips سے خود تبدیل کریں (یا MT4Sugar کا `modify_sl_tp_by_pips` استعمال کریں)۔
* **صرف وہ بھیجیں جو بدلتا ہے۔** صرف وہ فیلڈز دیں جنہیں اپ ڈیٹ کرنا ہے؛ باقی `None` رہنے دیں۔
* **اسٹاپس لیول کا خیال رکھیں۔** نئی SL/TP قیمت سے کم از کم `TradeStopsLevel` پوائنٹس دور ہونی چاہیے ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))۔
* **پینڈنگ بمقابلہ مارکیٹ۔** `new_price`/`new_expiration` صرف پینڈنگ آرڈرز پر معنی رکھتے ہیں؛ بھرے ہوئے مارکیٹ آرڈرز پر SL/TP میں ترمیم کریں۔
* **کچھ بروکرز پر کوئی تبدیلی نہ ہونا خرابی ہے۔** غیر تبدیل شدہ قدریں بھیجنے پر خاموش کامیابی کے بجائے exception اٹھ سکتی ہے — صرف تب کال کریں جب واقعی کچھ بدلے۔

---

## 🔗 استعمال کی مثالیں

### 1) آرڈر پر SL اور TP سیٹ کرنا

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("ترمیم ہوئی" if res.order_was_modified else "کوئی تبدیلی نہیں")
    return res.order_was_modified
```

### 2) اسٹاپ ٹریل کرنا (صرف SL ہٹانا)

لانگ پر قیمت آگے بڑھے تو اسٹاپ اوپر کریں — ایک ٹریلنگ قدم۔

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY کے لیے
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) پینڈنگ آرڈر کی قیمت بدلنا

منتظر BUY LIMIT کو نئی سطح پر منتقل کریں۔

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ عام غلطیاں

* **مطلق قیمتیں۔** SL/TP/price قیمتیں ہیں، فاصلے نہیں — کال سے پہلے انہیں حساب کریں۔
* **بہت قریب اسٹاپ۔** `TradeStopsLevel` کی خلاف ورزی `ERR_INVALID_STOPS` (130) اٹھاتی ہے۔
* **بغیر تبدیلی کی کالز۔** وہی قدریں دوبارہ بھیجنا exception اٹھا سکتا ہے (`ERR_TRADE_MODIFY_DENIED` 145 / کوئی نتیجہ نہیں) — اس سے بچیں۔
* **exceptions، کوڈز نہیں۔** ناکامیاں `ApiExceptionMT4` اٹھاتی ہیں؛ `try/except` میں لپیٹیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (مارکیٹ کھلا)۔** کھلے آرڈر کا SL/TP بدلنے پر `order_was_modified == True` واپس آتا ہے اور نئی قدریں [opened_orders](../2. Orders_History/opened_orders.md) میں نظر آتی ہیں۔
* **بہت قریب SL۔** `TradeStopsLevel` کے اندر اسٹاپ `ERR_INVALID_STOPS` (130) اٹھاتا ہے۔
* **کوئی تبدیلی نہیں۔** وہی SL/TP دوبارہ لگانے پر False واپس آتا ہے یا exception اٹھتی ہے — تصدیق کریں کہ آپ کا کوڈ دونوں برداشت کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [آرڈر بھیجنا](order_send.md)
* [آرڈر بند / حذف](order_close_delete.md)
* [کھلے آرڈرز](../2. Orders_History/opened_orders.md)

* **واپس جائیں:** [ٹریڈنگ آپریشنز — جائزہ](Trading_Operations.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
