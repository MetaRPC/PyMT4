# مخالف آرڈر سے بند کرنا

> اسی سمبل کے مخالف آرڈر سے ایک آرڈر بند کریں — ایک آپریشن میں ہیج نیٹ کریں۔

**API معلومات:**

* **لو لیول API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **پے لوڈ:** `OrderCloseByData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** اسی سمبل کے مخالف سمت والے آرڈر سے ایک آرڈر بند کرتا ہے، دونوں کو ایک دوسرے کے مقابل نیٹ کرتا ہے۔
* **آپ کو اس کی ضرورت کیوں ہے۔** ہر لیگ الگ بند کرنے کے بجائے ایک آپریشن میں ہیج ختم کرنے کے لیے (اسی سمبل پر ایک خرید اور ایک فروخت)۔
* **کب استعمال کریں۔** جب ایک سمبل پر مخالف آرڈرز ہوں اور آپ انہیں نیٹ کرنا چاہیں۔

---

## 🎯 مقصد

* دو مخالف tickets کے درمیان close-by
* ایک کال میں ہیج نیٹ کرنا
* نتیجے کی بند قیمت / منافع حاصل کرنا

---

## میتھڈ دستخط

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**پے لوڈ پیغام:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `ticket_to_close` | `int` | وہ ticket جسے بند کرنا ہے۔ |
| `opposite_ticket_closing_by` | `int` | اسے بند کرنے کے لیے استعمال ہونے والا مخالف سمت کا ticket۔ |
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OrderCloseByData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `close_price` | `float` | وہ قیمت جس پر close-by طے ہوا |
| `profit` | `float` | آپریشن سے حاصل شدہ منافع |
| `close_time` / `close_time_utc` | `datetime` | بند ہونے کا وقت (سرور / UTC) |

---

## 🧩 نوٹس اور تجاویز

* **دونوں لیگز مخالف اور ایک ہی سمبل کی ہونی چاہئیں۔** ایک ہی آلے پر ایک BUY اور ایک SELL؛ close-by انہیں نیٹ کرتا ہے۔
* **tickets کی ترتیب اہم ہے۔** `ticket_to_close` وہ ہے جو بند ہو رہا ہے؛ `opposite_ticket_closing_by` مقابل آرڈر ہے۔
* **بروکر کی حمایت مختلف ہوتی ہے۔** ہر بروکر close-by کی اجازت نہیں دیتا (اور ہیجنگ کی اجازت ہونی چاہیے)؛ غیر معاون سیٹ اپ `ApiExceptionMT4` اٹھاتے ہیں۔
* **متبادل:** اگر close-by دستیاب نہ ہو تو ہر لیگ الگ [order_close_delete](order_close_delete.md) سے بند کریں۔
* **مارکیٹ کھلی ہونی چاہیے** — بند سیشن `ERR_MARKET_CLOSED` (132) اٹھاتا ہے۔

---

## 🔗 استعمال کی مثالیں

### 1) ایک آرڈر دوسرے سے بند کرنا

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{ticket} کو #{opposite} سے بند کیا: منافع={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) ایک سمبل پر ہیج نیٹ کرنا

اسی سمبل پر ایک خرید اور ایک فروخت تلاش کریں اور انہیں ایک دوسرے کے مقابل بند کریں۔

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} نیٹ ہوا: منافع={res.profit:+.2f}")
        return res
    print(f"{symbol} پر کوئی مخالف جوڑا نہیں")
```

---

## ⚠️ عام غلطیاں

* **حقیقی مخالف جوڑا ہونا چاہیے۔** ایک ہی سمبل، مخالف سمتیں — ورنہ کال مسترد ہوتی ہے۔
* **ہیجنگ بند ہو سکتی ہے۔** جو بروکر ہیجنگ (یا close-by) منع کرتے ہیں وہ `ApiExceptionMT4` اٹھاتے ہیں؛ [order_close_delete](order_close_delete.md) پر واپس جائیں۔
* **مارکیٹ بند۔** بند سیشن پر `ERR_MARKET_CLOSED` (132) اٹھتا ہے۔
* **exceptions، کوڈز نہیں۔** `try/except` میں لپیٹیں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **خوشگوار راستہ (مارکیٹ کھلا، ہیجنگ کی اجازت)۔** ایک سمبل پر 0.01 BUY اور SELL کھولیں، پھر `order_close_by` → دونوں [opened_orders](../2. Orders_History/opened_orders.md) سے نکل جاتے ہیں۔
* **غیر معاون۔** ہیجنگ نہ کرنے والے بروکر پر تصدیق کریں کہ کال خاموش کچھ کیے بغیر exception اٹھاتی ہے۔
* **نتیجے کے فیلڈز۔** کامیابی پر `close_price` اور `close_time` بھرے ہوتے ہیں۔

---

## 📚 یہ بھی دیکھیں

* [آرڈر بھیجنا](order_send.md)
* [آرڈر بند / حذف](order_close_delete.md)
* [آرڈر میں ترمیم](order_modify.md)

* **واپس جائیں:** [ٹریڈنگ آپریشنز — جائزہ](Trading_Operations.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
