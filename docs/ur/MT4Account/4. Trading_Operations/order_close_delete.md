# آرڈر بند / حذف

> مارکیٹ آرڈر (مکمل یا جزوی) بند کریں یا پینڈنگ آرڈر حذف کریں — دونوں کے لیے ایک کال۔

**API معلومات:**

* **لو لیول API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **پے لوڈ:** `OrderCloseDeleteData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** بھرے ہوئے مارکیٹ آرڈر (پورا یا حصہ) بند کرتا ہے یا منتظر پینڈنگ آرڈر ہٹاتا ہے — سرور آرڈر کی قسم دیکھ کر درست عمل چنتا ہے۔
* **آپ کو اس کی ضرورت کیوں ہے۔** پوزیشنز سے نکلنے، جزوی منافع لینے، یا پینڈنگ منسوخ کرنے کے لیے۔
* **کب استعمال کریں۔** منافع/نقصان لینا، مرحلہ وار نکلنا، یا صفائی۔ MT4Sugar کے `close` / `close_all` / `cancel_pendings` اسے لپیٹتے ہیں۔

---

## 🎯 مقصد

* مارکیٹ آرڈر مکمل بند کرنا
* مارکیٹ آرڈر جزوی بند کرنا (`lots` بھیجیں)
* پینڈنگ آرڈر حذف کرنا
* `mode` سے جاننا کہ کون سا عمل ہوا

---

## میتھڈ دستخط

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // جزوی بند کا حجم؛ مکمل کے لیے چھوڑ دیں
  double closing_price = 3;   // مارکیٹ بند کی قیمت (اختیاری)
  int32 slippage = 4;
}
```

**پے لوڈ پیغام:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // کون سا عمل ہوا
  string history_order_comment = 2;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `order_ticket` | `int` | جس ticket کو بند یا حذف کرنا ہے۔ |
| `lots` | float، اختیاری | بند کرنے کے لاٹس (جزوی)؛ مکمل بند کے لیے چھوڑ دیں۔ |
| `closing_price` | float، اختیاری | مارکیٹ آرڈرز کی بند کرنے کی قیمت۔ |
| `slippage` | int، اختیاری | پوائنٹس میں زیادہ سے زیادہ سلیپج۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OrderCloseDeleteData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | مارکیٹ آرڈر بند ہوا یا پینڈنگ حذف ہوا |
| `history_order_comment` | `str` | نتیجے کا تاریخ/بند کا تبصرہ |

---

## 🧱 متعلقہ enums (proto سے)

### `OrderCloseDeleteMode` — فیلڈ `mode`

| مستقل | قدر | معنی |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | ایک مارکیٹ آرڈر بند ہوا |
| `OCD_PENDING_ORDER` | 1 | ایک پینڈنگ آرڈر حذف ہوا |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` کے ذریعے حاصل کریں۔

---

## 🧩 نوٹس اور تجاویز

* **ایک کال، دونوں عمل۔** بند بمقابلہ حذف آپ نہیں چنتے — سرور آرڈر کی قسم دیکھ کر کرتا ہے اور `mode` میں بتاتا ہے۔
* **جزوی بند۔** آرڈر کے حجم سے چھوٹا `lots` بھیجیں؛ باقی حصہ الگ ticket کے طور پر کھلا رہتا ہے۔
* **پینڈنگ حذف `lots` نظرانداز کرتا ہے۔** پینڈنگ آرڈر پورا ہٹایا جاتا ہے۔
* **مارکیٹ آرڈر بند کرنے کے لیے مارکیٹ کھلی ہونی چاہیے** — ویک اینڈ/بند مارکیٹ `ERR_MARKET_CLOSED` (132) اٹھاتی ہے۔
* **اجتماعی اخراج۔** بہت سے آرڈرز بند کرنے کے لیے ہاتھ سے لوپ چلانے کے بجائے MT4Sugar کے `close_all` / `cancel_pendings` استعمال کریں۔

---

## 🔗 استعمال کی مثالیں

### 1) آرڈر مکمل بند کرنا

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "مارکیٹ بند" if res.mode == 0 else "پینڈنگ حذف"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) جزوی بند (مرحلہ وار نکلنا)

پوزیشن کا آدھا بند کریں، باقی چلنے دیں۔

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} لاٹ بند، باقی کھلا چھوڑا گیا")
```

### 3) ایک سمبل کے تمام آرڈرز بند کرنا

کھلے آرڈرز لیں، پھر مماثل ہر ticket بند کریں۔

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"بند ہوا #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} ناکام: {e}")
```

---

## ⚠️ عام غلطیاں

* **مارکیٹ بند۔** سیشن بند ہو تو مارکیٹ آرڈر بند کرنا `ERR_MARKET_CLOSED` (132) اٹھاتا ہے — پینڈنگ عموماً پھر بھی حذف ہو سکتے ہیں۔
* **جزوی بند کی حدیں۔** `lots` کو سمبل کے حجم کے step کا خیال رکھنا چاہیے اور آرڈر کے حجم سے ≤ ہونا چاہیے۔
* **exceptions، کوڈز نہیں۔** ناکامیاں `ApiExceptionMT4` اٹھاتی ہیں؛ `try/except` میں لپیٹیں۔
* **پہلے سے بند۔** جو ticket اب موجود نہیں اسے بند کرنے پر exception اٹھتی ہے — صفائی کے لوپس میں اسے برداشت کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **راؤنڈ ٹرپ (مارکیٹ کھلا)۔** [order_send](order_send.md) پھر `order_close_delete` → `mode == OCD_MARKET_ORDER`؛ ticket [opened_orders](../2. Orders_History/opened_orders.md) سے نکل جاتا ہے۔
* **پینڈنگ حذف۔** ایک پینڈنگ آرڈر رکھیں اور حذف کریں → `mode == OCD_PENDING_ORDER`۔
* **جزوی۔** 0.02 پوزیشن کا حصہ بند کریں اور تصدیق کریں کہ 0.01 باقی کھلا رہتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [آرڈر بھیجنا](order_send.md)
* [آرڈر میں ترمیم](order_modify.md)
* [مخالف آرڈر سے بند کرنا](order_close_by.md)

* **واپس جائیں:** [ٹریڈنگ آپریشنز — جائزہ](Trading_Operations.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
