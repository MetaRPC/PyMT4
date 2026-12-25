# بث تذاكر الأوامر المفتوحة

> بث دوري لقوائم التذاكر المفتوحة المباشرة — المراكز والأوامر المعلّقة.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.on_opened_orders_tickets(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **الحمولة:** `OnOpenedOrdersTicketsData`

## 💬 الأساسيات فقط

* **ما هي.** نبضة حياة خفيفة: كل `pull_interval_milliseconds` تُنتج القوائم الحالية لتذاكر المراكز المفتوحة والأوامر المعلّقة.
* **لماذا تحتاجها.** مراقبة رخيصة لسؤال «ما المفتوح الآن؟» دون سحب تفاصيل الأمر الكاملة.
* **متى تستخدمها.** اكتشاف التغيّر والحياة. للتفاصيل الكاملة اجلب [opened_orders](../2. Orders_History/opened_orders.md) عند حدوث تغيّر.

---

## 🎯 الغرض

* قوائم تذاكر منفصلة للمراكز والأوامر المعلّقة
* فاصل أخذ العيّنات من جهة الخادم
* حمولة دنيا لحلقات المراقبة

---

## توقيع الطريقة

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**رسالة الحمولة:**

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

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | مدى تكرار أخذ الخادم لعيّنات قوائم التذاكر. الافتراضي 500. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإيقاف البث. |

---

## ⬆️ المخرجات — مولّد async من `OnOpenedOrdersTicketsData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | تذاكر المراكز المفتوحة (أوامر السوق) |
| `pending_order_tickets` | `list[int]` | تذاكر الأوامر المعلّقة |
| `server_time` / `server_time_utc` | `datetime` | وقت العيّنة (الخادم / UTC) |

---

## 🧩 ملاحظات ونصائح

* **المراكز والمعلّقات مفصولة هنا** — بخلاف [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) لمرة واحدة، التي تُرجع قائمة مسطّحة واحدة.
* **اضبط `pull_interval_milliseconds`.** 500 ملّي ثانية سريعة الاستجابة؛ ارفعها (مثلًا 2000) لتقليل الكثافة للاستراتيجيات البطيئة.
* **اجلب التفاصيل عند التغيّر.** عندما تتغيّر مجموعة التذاكر، استدعِ [opened_orders](../2. Orders_History/opened_orders.md) مرة واحدة — ولا تبث التفاصيل الكاملة.
* **مرّر دائمًا `cancellation_event`** واستدعِ `.set()` عليه للإيقاف — انظر [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **نبضة الحياة هذه تعمل حتى على سوق مغلق** (تأخذ عيّنة من الحالة الحالية، لا من التيكات).

---

## 🔗 أمثلة الاستخدام

### 1) نبضة حياة للتذاكر المفتوحة

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"المراكز={list(ev.position_tickets)} المعلّقة={list(ev.pending_order_tickets)}")
```

### 2) اكتشف المراكز المفتوحة / المغلقة

قارن العيّنات المتتالية وتصرّف فقط عند التغيّر.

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
                print("مفتوح:", now - prev, "مغلق:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) تفاعل عند ظهور أمر معلّق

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

## ⚠️ المزالق

* **المعرّفات فقط.** لا أسعار/ربح هنا — اجلب [opened_orders](../2. Orders_History/opened_orders.md) للتفاصيل.
* **بلا إلغاء = تسريب.** أوقف البث بـ `cancellation_event` تستدعي عليه `.set()`.
* **مفاضلة الفاصل.** `pull_interval_milliseconds` الصغير جدًا كثيف؛ والكبير جدًا متأخر — اضبطه وفق حاجتك.

---

## 🧪 اقتراحات الاختبار

* **أوامر موجودة.** مع أوامر مفتوحة، تطابق `position_tickets` نتيجة [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) لمرة واحدة.
* **اكتشاف التغيّر.** افتح ثم أغلق أمرًا وتأكّد أن الفرق يبلّغ عنه مرة عند الفتح ومرة عند الإغلاق.
* **إيقاف نظيف.** `cancellation_event.set()` ينهي الحلقة دون تسريب المهام.

---

## 📚 انظر أيضًا

* [تذاكر الأوامر المفتوحة](../2. Orders_History/opened_orders_tickets.md)
* [بث ربح الأوامر المفتوحة](on_opened_orders_profit.md)
* [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **العودة إلى:** [طرق البث — نظرة عامة](Streaming_Methods.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
