# بث حالة الاتصال

> بث async مباشر لتغيّرات حالة اتصال الطرفية.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.on_connect_state(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **الحمولة:** `ConnectStateData`

## 💬 الأساسيات فقط

* **ما هي.** مولّد async يُنتج حالة اتصال الطرفية — أعلام الاتصال/الحياة، والخادم والحساب، مع طابع زمني.
* **لماذا تحتاجها.** للتفاعل مع تغيّرات الاتصال (الانقطاع والاستعادة) لمراقبة الحالة والاستعادة التلقائية.
* **متى تستخدمها.** عند الإشراف على روبوت يعمل لفترة طويلة. شغّلها مع `cancellation_event`.

---

## 🎯 الغرض

* أعلام الاتصال / الحياة لجلسة الطرفية
* سياق الخادم والحساب
* الطوابع الزمنية للأحداث وأي رسالة خطأ

---

## توقيع الطريقة

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // احذفها للجلسة الحالية
}
```

**رسالة الحمولة:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // مثل "Connected"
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

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `terminal_ids` | list[str]، اختياري | اقتصر على معرّفات طرفيات محددة؛ احذفها للجلسة الحالية. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإيقاف البث. |

---

## ⬆️ المخرجات — مولّد async من `ConnectStateData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `state` | `str` | تسمية الحالة (مثل `"Connected"`) |
| `is_connected` | `bool` | الجلسة متصلة بالخادم |
| `is_alive` | `bool` | الطرفية حيّة |
| `api_is_alive` | `bool` | طبقة API حيّة |
| `server` | `str` | اسم الخادم |
| `account` | `int` | تسجيل دخول الحساب |
| `error_message` | `str` | نص الخطأ، إن وُجد |
| `timestamp` | `datetime` | وقت الحدث |
| `id` | `str` | معرّف الطرفية/الجلسة |

---

## 🧩 ملاحظات ونصائح

* **`state` سلسلة نصية** وليست enum — قارنها بتسميات مثل `"Connected"`، أو اعتمد على القيم المنطقية `is_connected` / `is_alive`.
* **ثلاثة أعلام للحياة.** `is_connected` (إلى الوسيط)، و`is_alive` (الطرفية)، و`api_is_alive` (البوابة) — الجلسة السليمة تكون فيها الثلاثة true.
* **افحص `error_message`** عندما ينقلب علم إلى false — فهو يحمل السبب.
* **تعمل بغض النظر عن ساعات السوق** — فهي تبلّغ عن حالة الجلسة لا عن الأسعار.
* **مرّر دائمًا `cancellation_event`** واستدعِ `.set()` عليه للإيقاف — انظر [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 أمثلة الاستخدام

### 1) راقب حالة الاتصال

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} متصل={ev.is_connected} حي={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) انتظر حتى يتم الاتصال

احجب التنفيذ حتى تبلّغ الجلسة عن حالة سليمة (مع مهلة).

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

### 3) نبّه عند انقطاع الاتصال

شغّل دالة رد فور انقطاع الاتصال.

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

## ⚠️ المزالق

* **`state` نص حر.** فضّل الأعلام المنطقية على مطابقة السلاسل حيثما أمكن.
* **بلا إلغاء = تسريب.** أوقف البث بـ `cancellation_event` تستدعي عليه `.set()`.
* **الأحداث متباعدة.** تُبلَّغ الحالة عند التغيّر/نبضة الحياة — لا تتوقع بثًا ثابتًا؛ استخدم مهلة عند الانتظار.

---

## 🧪 اقتراحات الاختبار

* **جلسة سليمة.** بعد الاتصال بوقت قصير، يكون لدى حدث `state == "Connected"` مع كون أعلام الحياة الثلاثة true.
* **`wait_connected`.** تُرجع True على جلسة تجريبية حيّة ضمن المهلة.
* **إيقاف نظيف.** `cancellation_event.set()` ينهي الحلقة دون تسريب المهام.

---

## 📚 انظر أيضًا

* [بث أحداث التداول](on_trade.md)
* [بث ربح الأوامر المفتوحة](on_opened_orders_profit.md)
* [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **العودة إلى:** [طرق البث — نظرة عامة](Streaming_Methods.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
