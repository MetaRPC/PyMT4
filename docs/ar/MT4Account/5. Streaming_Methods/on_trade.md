# بث أحداث التداول

> بث async مباشر لأحداث التداول — أوامر فُتحت وحُدّثت وأُزيلت.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.on_trade(...)` (معرّفة في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **الحمولة:** `OnTradeData`

## 💬 الأساسيات فقط

* **ما هي.** مولّد async ينطلق كلما تغيّرت دورة حياة أمر — جديد، أو معدَّل، أو مغلق/مُزال.
* **لماذا تحتاجها.** للتفاعل فورًا مع نشاط الأوامر (المراقبات، وروبوتات النسخ، ولوحات المعلومات) بدل الاستطلاع.
* **متى تستخدمها.** أي منطق مدفوع بالأحداث حول الأوامر. شغّلها مع `cancellation_event`.

---

## 🎯 الغرض

* أحداث الأوامر الجديدة / المحدَّثة / المُزالة
* نوع العملية لكل أمر (`SUB_OP_*`)
* نوع مجموعة الحدث (ربح مقابل تحديث)
* لقطة الحساب مع كل حدث

---

## توقيع الطريقة

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OnTradeRequest {}
```

**رسالة الحمولة:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // لكل عنصر previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event، اختياري | عيّنه لإيقاف البث. |

---

## ⬆️ المخرجات — مولّد async من `OnTradeData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | مجموعة الحدث (ربح مقابل تحديث) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | الأوامر المفتوحة/الموضوعة حديثًا |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | الأوامر المتغيّرة (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | الأوامر المغلقة / المحذوفة |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | الأوامر التي انتقلت إلى السجل |

يحمل كل `OnTradeOrderInfo` الحقول `ticket` و`symbol` و`lots` و`open_price` و`stop_loss` و`take_profit` و`order_profit` و`type` (`SUB_ORDER_OPERATION_TYPE`).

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 ملاحظات ونصائح

* **أربع مجموعات لكل حدث.** يقسم `event_data` التغيّرات إلى `new_orders` و`updated_orders` و`removed_orders` و`new_history_orders` — كرّر على ما يهمّك.
* **التحديثات تحمل قبل/بعد.** لكل عنصر في `updated_orders` الحقلان `.previous` و`.current` (كلاهما `OnTradeOrderInfo`) — قارنهما لترى بدقة ما تغيّر (مثل SL/TP).
* **تعداد عمليات الأمر يختلف عن التداول.** يستخدم البث `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`)، وليس `OC_OP_*` الذي تستخدمه [order_send](../4. Trading_Operations/order_send.md) — العمليات نفسها، تعداد مختلف.
* **مرّر دائمًا `cancellation_event`** واستدعِ `.set()` عليه للإيقاف — انظر [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **لا أحداث بلا نشاط.** إن لم يحدث تداول فلن يُنتج شيء — استخدم مهلة عندما تتوقع الهدوء.

---

## 🔗 أمثلة الاستخدام

### 1) سجّل الأوامر الجديدة

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[جديد] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) راقب تغيّرات SL/TP

استخدم زوج `previous`/`current` للإبلاغ بدقة عمّا تحرّك.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[تعديل] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) شغّل دالة رد عند أي إغلاق

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ المزالق

* **تعداد خاطئ.** عمليات الأوامر هنا هي `SUB_OP_*` وليست `OC_OP_*` — خلطها يسبّب عدم تطابق صامت.
* **بلا إلغاء = تسريب.** أوقف البث دائمًا بـ `cancellation_event` تستدعي عليه `.set()`.
* **فترات الهدوء.** لا نشاط تداول → لا أحداث؛ لا تحجب إلى الأبد، استخدم مهلة.
* **التحديثات تحتاج قبل/بعد.** قارن `previous` مع `current` بدل افتراض ما تغيّر.

---

## 🧪 اقتراحات الاختبار

* **السوق مفتوح.** افتح ثم أغلق أمرًا بحجم 0.01 أثناء الاشتراك — تراه في `new_orders` ثم في `removed_orders`.
* **التعديل.** غيّر SL لأمر وتأكّد أنه يظهر في `updated_orders` مع اختلاف `previous`/`current`.
* **إيقاف نظيف.** `cancellation_event.set()` ينهي `async for` دون تسريب المهام.

---

## 📚 انظر أيضًا

* [بث تيك الرمز](on_symbol_tick.md)
* [بث ربح الأوامر المفتوحة](on_opened_orders_profit.md)
* [إرسال الأمر](../4. Trading_Operations/order_send.md)
* [إدارة بث gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **العودة إلى:** [طرق البث — نظرة عامة](Streaming_Methods.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
