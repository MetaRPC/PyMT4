# بث ربح الأوامر المفتوحة

> مؤشّر ربح/خسارة مباشر للأوامر المفتوحة، يُرسل وفق مؤقّت — مع لقطة للحساب.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.on_opened_orders_profit(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **الحمولة:** `OnOpenedOrdersProfitData`

## 💬 الأساسيات فقط

* **ما هي.** كل `timer_period_milliseconds` تُنتج الربح/الخسارة العائم الحالي لكل أمر مفتوح.
* **لماذا تحتاجها.** ربح/خسارة عائم في الوقت الفعلي دون استطلاع — لوحات المخاطر، ومنطق الوقف المتحرك/الخروج.
* **متى تستخدمها.** مراقبة الربح/الخسارة المباشرة وأتمتة هدف الربح. شغّلها مع `cancellation_event`.

---

## 🎯 الغرض

* ربح مباشر لكل أمر
* التحكم في فاصل الإرسال
* لقطة الحساب مع كل تحديث

---

## توقيع الطريقة

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**رسالة الحمولة:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | مدى تكرار إرسال التحديثات. الافتراضي 1000. |
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإيقاف البث. |

---

## ⬆️ المخرجات — مولّد async من `OnOpenedOrdersProfitData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | مجموعة الحدث |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | الأوامر المفتوحة مع ربح/خسارة مباشر |

يحمل كل `OnOpenedOrdersProfitOrderInfo` الحقول `ticket` و`symbol` و`order_profit` و`lots` و`open_price` و`stop_loss` و`take_profit` و`type` (`SUB_ORDER_OPERATION_TYPE`).

---

## 🧱 التعدادات ذات الصلة (من proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — الحقل `type`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `OrderProfit` | 0 | مجموعة تحديث الربح |
| `OrderUpdate` | 1 | تغيّر دورة حياة الأمر |

### `SUB_ORDER_OPERATION_TYPE` — `type` الأمر

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | شراء سوق |
| `SUB_OP_SELL` | 1 | بيع سوق |
| `SUB_OP_BUYLIMIT` | 2 | شراء معلّق حدّي |
| `SUB_OP_SELLLIMIT` | 3 | بيع معلّق حدّي |
| `SUB_OP_BUYSTOP` | 4 | شراء معلّق إيقاف |
| `SUB_OP_SELLSTOP` | 5 | بيع معلّق إيقاف |

> الوصول عبر `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` و
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 ملاحظات ونصائح

* **حقل الربح هو `order_profit`** (وليس `profit`) على هذه العناصر.
* **مدفوع بمؤقّت.** تصل التحديثات وفق `timer_period_milliseconds`، بمعزل عن التيكات — لذلك تحصل على تحديثات الربح/الخسارة حتى بين تغيّرات السعر.
* **نفس تعداد العمليات كما في [on_trade](on_trade.md).** `type` الأمر هو `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **تعمل على سوق مغلق** (تعيد تقييم الأوامر الحالية وفق مؤقّت)، وإن كان الربح/الخسارة لن يتحرك دون تغيّر السعر.
* **مرّر دائمًا `cancellation_event`** واستدعِ `.set()` عليه للإيقاف — انظر [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 أمثلة الاستخدام

### 1) ربح/خسارة مباشر لكل أمر

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) نبّه عند إجمالي الخسارة العائمة

توقّف ونبّه عندما يتجاوز الربح/الخسارة العائم المجمّع حدًا معيّنًا.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"عائم: {total:+.2f}")
        if total <= max_loss:
            print(f"[تنبيه] عائم {total:.2f} <= {max_loss} — خفّض المخاطر!")
            cancel.set()
            break
```

### 3) أغلق أمرًا عندما يبلغ هدف الربح

راقب البث وأغلق التذكرة فور وصول ربحها إلى الهدف.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} بلغ {target:.2f} -> أُغلق")
                cancel.set()
                return
```

---

## ⚠️ المزالق

* **الحقل هو `order_profit`.** وليس `profit` — وهذا `AttributeError` شائع.
* **بلا إلغاء = تسريب.** أوقف البث بـ `cancellation_event` تستدعي عليه `.set()`.
* **التصرّف داخل الحلقة.** الإغلاق/التعديل من داخل البث مقبول، لكن أبقِ العمل لكل تيك خفيفًا.
* **حساب بلا أوامر.** عند عدم وجود شيء مفتوح، تكون `opened_orders_with_profit_updated` فارغة.

---

## 🧪 اقتراحات الاختبار

* **مع أوامر مفتوحة.** يسرد كل تحديث تذاكرك المفتوحة؛ ويتحرك `order_profit` مع السعر.
* **الإجمالي.** مجموع `order_profit` يطابق تقريبًا `equity − balance` من [account_summary](../1. Account_Information/account_summary.md).
* **إيقاف نظيف.** `cancellation_event.set()` ينهي الحلقة دون تسريب المهام.

---

## 📚 انظر أيضًا

* [بث تذاكر الأوامر المفتوحة](on_opened_orders_tickets.md)
* [بث أحداث التداول](on_trade.md)
* [ملخص الحساب](../1. Account_Information/account_summary.md)
* [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **العودة إلى:** [طرق البث — نظرة عامة](Streaming_Methods.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
