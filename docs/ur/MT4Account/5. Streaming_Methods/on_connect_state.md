# کنکشن حالت اسٹریم

> ٹرمینل کی کنکشن حالت کی تبدیلیوں کا لائیو async stream۔

**API معلومات:**

* **لو لیول API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py` میں متعین)
* **gRPC سروس:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **پے لوڈ:** `ConnectStateData`

## 💬 صرف ضروری باتیں

* **یہ کیا ہے۔** ایک async generator جو ٹرمینل کی کنکشن حالت دیتا ہے — connected/alive فلیگز، سرور اور اکاؤنٹ، ٹائم اسٹیمپ کے ساتھ۔
* **کیوں درکار ہے۔** کنکشن کی حالت کی نگرانی اور خودکار بحالی کے لیے کنکٹیویٹی تبدیلیوں (منقطع ہونا، بحالی) پر ردعمل دینے کے لیے۔
* **کب استعمال کریں۔** طویل چلنے والے بوٹ کی نگرانی۔ اسے `cancellation_event` سے چلائیں۔

---

## 🎯 مقصد

* ٹرمینل سیشن کے connected / alive فلیگز
* سرور اور اکاؤنٹ کا سیاق
* ایونٹ ٹائم اسٹیمپس اور کوئی بھی غلطی کا پیغام

---

## طریقے کا دستخط

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**درخواست پیغام:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // موجودہ سیشن کے لیے چھوڑ دیں
}
```

**پے لوڈ پیغام:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // مثلاً "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 ان پٹ

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `terminal_ids` | list[str]، اختیاری | مخصوص ٹرمینل ids تک محدود کریں؛ موجودہ سیشن کے لیے چھوڑ دیں۔ |
| `cancellation_event` | asyncio.Event، اختیاری | stream روکنے کے لیے سیٹ کریں۔ |

---

## ⬆️ آؤٹ پٹ — `ConnectStateData` کا async generator

| فیلڈ | Python قسم | تفصیل |
|-------|-------------|-------------|
| `state` | `str` | حالت کا لیبل (مثلاً `"Connected"`) |
| `is_connected` | `bool` | سیشن سرور سے منسلک ہے |
| `is_alive` | `bool` | ٹرمینل زندہ ہے |
| `api_is_alive` | `bool` | API تہہ زندہ ہے |
| `server` | `str` | سرور کا نام |
| `account` | `int` | اکاؤنٹ لاگ ان |
| `error_message` | `str` | غلطی کا متن، اگر ہو |
| `timestamp` | `datetime` | ایونٹ کا وقت |
| `id` | `str` | ٹرمینل/سیشن id |

---

## 🧩 نوٹس اور تجاویز

* **`state` ایک سٹرنگ ہے**، enum نہیں — `"Connected"` جیسے لیبلز سے موازنہ کریں، یا `is_connected` / `is_alive` بولینز پر انحصار کریں۔
* **تین زندہ رہنے کے فلیگز۔** `is_connected` (بروکر سے)، `is_alive` (ٹرمینل)، `api_is_alive` (گیٹ وے) — معمول کے سیشن میں تینوں true ہوتے ہیں۔
* **جب کوئی فلیگ false ہو تو `error_message` دیکھیں** — اس میں وجہ ہوتی ہے۔
* **مارکیٹ اوقات سے قطع نظر کام کرتا ہے** — یہ سیشن کی حالت بتاتا ہے، قیمتیں نہیں۔
* **ہمیشہ ایک `cancellation_event` دیں** اور روکنے کے لیے `.set()` کریں — دیکھیں [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)۔

---

## 🔗 استعمال کی مثالیں

### 1) کنکشن حالت دیکھیں

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} منسلک={ev.is_connected} زندہ={ev.is_alive} "
                  f"سرور={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) منسلک ہونے تک انتظار کریں

سیشن کی معمول کی حالت بتانے تک بلاک رہیں (timeout کے ساتھ)۔

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) منقطع ہونے پر الرٹ

کنکٹیویٹی گرتے ہی ایک callback چلائیں۔

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ عام غلطیاں

* **`state` آزاد متن ہے۔** جہاں ممکن ہو سٹرنگ میل کے بجائے بولین فلیگز کو ترجیح دیں۔
* **منسوخی نہ ہو تو لیک۔** اپنے `.set()` کیے ہوئے `cancellation_event` سے روکیں۔
* **ایونٹس کم آتے ہیں۔** حالت تبدیلی/heartbeat پر بتائی جاتی ہے — مسلسل stream کی توقع نہ کریں؛ انتظار کرتے وقت timeout استعمال کریں۔

---

## 🧪 ٹیسٹنگ کی تجاویز

* **معمول کا سیشن۔** کنکشن کے تھوڑی دیر بعد ایک ایونٹ میں `state == "Connected"` ہوتا ہے اور تینوں زندہ رہنے کے فلیگز true ہوتے ہیں۔
* **`wait_connected`۔** لائیو ڈیمو سیشن پر timeout کے اندر True واپس کرتا ہے۔
* **صاف رکنا۔** `cancellation_event.set()` tasks لیک کیے بغیر لوپ ختم کرتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [ٹریڈ ایونٹس اسٹریم](on_trade.md)
* [کھلے آرڈر منافع اسٹریم](on_opened_orders_profit.md)
* [gRPC Stream کا انتظام](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **واپس:** [اسٹریمنگ طریقے — جائزہ](Streaming_Methods.Overview.md) · [MT4Account — مرکزی جائزہ](../MT4Account.Master.Overview.md)
