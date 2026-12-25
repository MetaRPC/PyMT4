# تذاكر الأوامر المفتوحة

> أرقام تذاكر الأوامر المفتوحة حاليًا فقط — أرخص طريقة لاستطلاع «ما المفتوح الآن».

**معلومات API:**

* **واجهة API منخفضة المستوى:** `MT4Account.opened_orders_tickets(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **الحمولة:** `OpenedOrdersTicketsData`

## 💬 الأساسيات فقط

* **ما هو.** قائمة مسطّحة بأرقام التذاكر المفتوحة — بلا أسعار، بلا ربح، المعرّفات فقط.
* **لماذا تحتاجه.** حمولة دنيا لفحوصات عالية التكرار: «هل هناك شيء مفتوح / هل تغيّر؟».
* **متى تستخدمه.** حلقات الاستطلاع. عندما تحتاج التفاصيل الفعلية، استدعِ [opened_orders](opened_orders.md).

---

## 🎯 الغرض

* حمولة دنيا — معرّفات التذاكر فقط
* رخيص الاستدعاء في حلقة ضيّقة
* اقرنه مع [opened_orders](opened_orders.md) لجلب التفاصيل فقط عند تغيّر شيء

---

## توقيع الطريقة

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**رسالة الحمولة:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // تذاكر الأوامر المفتوحة (السوق + المعلّقة)
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `deadline` | datetime، اختياري | الموعد النهائي المطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OpenedOrdersTicketsData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `tickets` | `list[int]` | أرقام تذاكر جميع الأوامر المفتوحة (السوق + المعلّقة) |

---

## 🧩 ملاحظات ونصائح

* **قائمة مسطّحة واحدة.** بخلاف البث [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (الذي يفصل المراكز عن المعلّق)، يعيد هذا قائمة `tickets` واحدة تغطي الاثنين.
* **حساب المجموعات يفيدك.** حوّل إلى `set` للمقارنة مع استطلاع سابق واكتشاف ما فُتح أو أُغلق.
* **اجلب التفاصيل عند التغيير فقط.** استطلع هذا؛ وعندما تتغيّر المجموعة، استدعِ [opened_orders](opened_orders.md) مرة واحدة للحصول على التفاصيل الجديدة — أرخص بكثير من سحب التفاصيل الكاملة في كل tick.

---

## 🔗 أمثلة الاستخدام

### 1) هل هناك شيء مفتوح؟

فحص حيوية/تعرّض بسطر واحد.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) اكتشاف المفتوح / المغلق بين الاستطلاعات

قارن لقطتين للتفاعل فقط عندما تتغيّر مجموعة الأوامر المفتوحة.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("مفتوح:", sorted(opened))
        if closed:
            print("مغلق:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) استطلع بتكلفة منخفضة، واجلب التفاصيل عند التغيير

اسحب تفاصيل الأمر الكاملة فقط عندما تتغيّر مجموعة التذاكر فعليًا.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # استدعاء تفصيلي واحد، فقط عند الحاجة
        print(f"{len(details.order_infos)} أمر مفتوح الآن")
        return now, details
    return now, None
```

---

## ⚠️ المزالق

* **المعرّفات فقط.** لا أسعار ولا SL/TP ولا ربح هنا — لا تحاول اتخاذ قرارات مخاطر من هذا الاستدعاء وحده.
* **السوق + المعلّق مختلطان.** لا تخبرك القائمة أي التذاكر منفّذة وأيها منتظرة؛ استخدم [opened_orders](opened_orders.md) لذلك.
* **فارغة عند عدم وجود مراكز.** لا أوامر مفتوحة → قائمة `tickets` فارغة.

---

## 🧪 اقتراحات الاختبار

* **حساب بلا مراكز.** `tickets` فارغة.
* **بعد فتح أمر.** تظهر التذكرة الجديدة في `tickets` وتطابق التذكرة التي يعيدها [order_send](../4. Trading_Operations/order_send.md).
* **منطق الفرق.** افتح ثم أغلق أمرًا عبر استطلاعين وتحقّق أن كاشف التغيير يبلّغ عنه مرة كمفتوح ومرة كمغلق.

---

## 📚 انظر أيضًا

* [الأوامر المفتوحة](opened_orders.md)
* [سجل الأوامر](orders_history.md)
* [تذاكر الأوامر المفتوحة (بث)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **العودة إلى:** [الأوامر والسجل — نظرة عامة](Orders_History.Overview.md) · [MT4Account — النظرة العامة الرئيسية](../MT4Account.Master.Overview.md)
