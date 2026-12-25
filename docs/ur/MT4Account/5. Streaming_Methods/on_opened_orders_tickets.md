# کھلے آرڈر ٹکٹس اسٹریم

> لائیو کھلی ticket فہرستوں کا وقفہ وار stream — پوزیشنز اور پینڈنگ آرڈرز۔

**API معلومات:**

* **لو لیول API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **پے لوڈ:** `OnOpenedOrdersTicketsData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک ہلکا heartbeat: ہر `pull_interval_milliseconds` پر یہ کھلی پوزیشن اور پینڈنگ آرڈر tickets کی موجودہ فہرستیں دیتا ہے۔
* **کیوں درکار ہے۔** مکمل آرڈر تفصیل کھینچے بغیر سستا "اب کیا کھلا ہے؟" مانیٹرنگ۔
* **کب استعمال کریں۔** تبدیلی کی شناخت اور زندہ رہنے کی جانچ۔ مکمل تفصیل کے لیے جب کچھ بدلے تو [opened_orders](../2. Orders_History/opened_orders.md) حاصل کریں۔

---

## 🎯 مقصد

* پوزیشن اور پینڈنگ ticket فہرستیں الگ
* سرور کی طرف سے نمونہ لینے کا وقفہ
* مانیٹرنگ لوپس کے لیے کم سے کم پے لوڈ

---

## طریقے کا دستخط

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست پیغام:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**پے لوڈ پیغام:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | سرور ticket فہرستوں کا کتنی بار نمونہ لیتا ہے۔ ڈیفالٹ 500۔ |
| `cancellation_event` | asyncio.Event، اختیاری | stream روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `OnOpenedOrdersTicketsData` کا async generator

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | کھلی پوزیشن (مارکیٹ آرڈر) tickets |
| `pending_order_tickets` | `list[int]` | پینڈنگ آرڈر tickets |
| `server_time` / `server_time_utc` | `datetime` | نمونے کا وقت (سرور / UTC) |

---

## 🧩 نوٹس اور تجاویز

* **یہاں پوزیشنز اور پینڈنگز الگ ہیں** — ایک بار والے [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) کے برعکس، جو ایک ہی فلیٹ فہرست دیتا ہے۔
* **`pull_interval_milliseconds` ٹیون کریں۔** 500 ms جوابدہ ہے؛ سست حکمتِ عملیوں کے لیے شور کم کرنے کو اسے بڑھائیں (مثلاً 2000)۔
* **تبدیلی پر تفصیل حاصل کریں۔** جب ticket سیٹ بدلے تو ایک بار [opened_orders](../2. Orders_History/opened_orders.md) کال کریں — مکمل تفصیل stream نہ کریں۔
* **ہمیشہ ایک `cancellation_event` دیں** اور روکنے کے لیے `.set()` کریں — دیکھیں [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)۔
* **یہ heartbeat بند مارکیٹ پر بھی کام کرتا ہے** (یہ موجودہ حالت کا نمونہ لیتا ہے، ticks کا نہیں)۔

---

## 🔗 استعمال کی مثالیں

### 1) کھلی tickets کا heartbeat

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"پوزیشنز={list(ev.position_tickets)} پینڈنگ={list(ev.pending_order_tickets)}")
```

### 2) کھلی / بند پوزیشنز پہچانیں

مسلسل نمونوں کا فرق نکالیں اور صرف تبدیلی پر عمل کریں۔

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("کھلی:", now - prev, "بند:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) پینڈنگ آرڈر ظاہر ہونے پر ردعمل دیں

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ عام غلطیاں

* **صرف IDs۔** یہاں قیمتیں/منافع نہیں — تفصیل کے لیے [opened_orders](../2. Orders_History/opened_orders.md) حاصل کریں۔
* **منسوخی نہ ہو تو لیک۔** اپنے `.set()` کیے ہوئے `cancellation_event` سے روکیں۔
* **وقفے کا سمجھوتہ۔** بہت چھوٹا `pull_interval_milliseconds` شور مچاتا ہے؛ بہت بڑا تاخیر دیتا ہے — اپنی ضرورت کے مطابق ٹیون کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **موجودہ آرڈرز۔** کھلے آرڈرز ہوں تو `position_tickets` ایک بار والے [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) سے میل کھاتا ہے۔
* **تبدیلی کی شناخت۔** ایک آرڈر کھولیں پھر بند کریں اور تصدیق کریں کہ فرق ایک بار کھلنے اور ایک بار بند ہونے کی اطلاع دیتا ہے۔
* **صاف رکنا۔** `cancellation_event.set()` tasks لیک کیے بغیر لوپ ختم کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [کھلے آرڈر ٹکٹس](../2. Orders_History/opened_orders_tickets.md)
* [کھلے آرڈر منافع اسٹریم](on_opened_orders_profit.md)
* [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **واپس:** [اسٹریمنگ طریقے — جائزہ](Streaming_Methods.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
