# کھلے آرڈرز کے tickets

> صرف فی الحال کھلے آرڈرز کے ticket نمبر — "اب کیا کھلا ہے" پول کرنے کا سب سے سستا طریقہ۔

**API معلومات:**

* **لو لیول API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** کھلے ticket نمبروں کی سیدھی فہرست — نہ قیمتیں، نہ منافع، صرف شناختیں۔
* **آپ کو اس کی ضرورت کیوں ہے۔** زیادہ تعدد والی "کیا کچھ کھلا ہے / کیا یہ بدلا؟" جانچ کے لیے کم سے کم payload۔
* **کب استعمال کریں۔** پولنگ لوپس۔ جب اصل تفصیل درکار ہو تو [opened_orders](opened_orders.md) کال کریں۔

---

## 🎯 مقصد

* کم سے کم payload — صرف ticket شناختیں
* تنگ لوپ میں کال کرنا سستا
* جب کچھ بدلے تو تفصیل لانے کے لیے [opened_orders](opened_orders.md) کے ساتھ جوڑیں

---

## طریقے کا دستخط

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست کا پیغام:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload پیغام:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // کھلے آرڈر tickets (مارکیٹ + پینڈنگ)
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `deadline` | datetime، اختیاری | gRPC کال کی مطلق UTC آخری حد۔ |
| `cancellation_event` | asyncio.Event، اختیاری | درخواست منسوخ کرنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OpenedOrdersTicketsData`

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `tickets` | `list[int]` | تمام کھلے آرڈرز کے ticket نمبر (مارکیٹ + پینڈنگ) |

---

## 🧩 نوٹس اور تجاویز

* **ایک سیدھی فہرست۔** اسٹریمنگ [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) کے برعکس (جو پوزیشنز کو پینڈنگ سے الگ کرتا ہے)، یہ دونوں پر مشتمل ایک واحد `tickets` فہرست واپس کرتا ہے۔
* **سیٹ ریاضی آپ کی دوست ہے۔** پچھلی پول سے فرق نکالنے اور یہ دیکھنے کے لیے کہ کیا کھلا یا بند ہوا، اسے `set` میں بدلیں۔
* **تفصیل صرف تبدیلی پر لائیں۔** اسے پول کریں؛ جب سیٹ بدلے تو نئی تفصیل کے لیے ایک بار [opened_orders](opened_orders.md) کال کریں — ہر tick پر مکمل تفصیل کھینچنے سے کہیں سستا۔

---

## 🔗 استعمال کی مثالیں

### 1) کیا کچھ کھلا ہے؟

ایک سطری لائیونیس/ایکسپوژر جانچ۔

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) پولز کے درمیان کھلے / بند کا پتہ لگائیں

صرف تب ردعمل دیں جب کھلے آرڈرز کا سیٹ بدلے، اس کے لیے دو اسنیپ شاٹس کا فرق نکالیں۔

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("کھلے:", sorted(opened))
        if closed:
            print("بند:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) سستا پول کریں، تبدیلی پر تفصیل لائیں

مکمل آرڈر تفصیل صرف تب کھینچیں جب ticket سیٹ واقعی بدلے۔

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # صرف ضرورت پر ایک تفصیلی کال
        print(f"اب {len(details.order_infos)} کھلے آرڈر")
        return now, details
    return now, None
```

---

## ⚠️ عام غلطیاں

* **صرف شناختیں۔** یہاں قیمتیں، SL/TP یا منافع نہیں — صرف اس کال سے رسک کے فیصلے کرنے کی کوشش نہ کریں۔
* **مارکیٹ + پینڈنگ مخلوط۔** فہرست نہیں بتاتی کہ کون سے tickets بھرے ہوئے ہیں اور کون منتظر؛ اس کے لیے [opened_orders](opened_orders.md) استعمال کریں۔
* **فلیٹ ہونے پر خالی۔** کوئی کھلا آرڈر نہیں → خالی `tickets` فہرست۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **فلیٹ اکاؤنٹ۔** `tickets` خالی ہے۔
* **آرڈر کھولنے کے بعد۔** نیا ticket `tickets` میں نظر آتا ہے اور [order_send](../4. Trading_Operations/order_send.md) کے واپس کردہ ticket سے ملتا ہے۔
* **فرق کی منطق۔** دو پولز کے درمیان ایک آرڈر کھولیں پھر بند کریں اور تصدیق کریں کہ تبدیلی کا پتہ لگانے والا اسے ایک بار کھلا اور ایک بار بند رپورٹ کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [کھلے آرڈرز](opened_orders.md)
* [آرڈرز کی تاریخ](orders_history.md)
* [کھلے آرڈرز کے tickets پر (اسٹریم)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **واپس جائیں:** [آرڈرز اور تاریخ — جائزہ](Orders_History.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
