# إغلاق الأمر بأمر معاكس

> أغلق أمرًا بأمر معاكس على الرمز نفسه — صفِّ تحوطًا في عملية واحدة.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.order_close_by(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **الحمولة:** `OrderCloseByData`

## 💬 الأساسيات فقط

* **ما هو.** يغلق أمرًا باستخدام أمر في الاتجاه المعاكس على الرمز نفسه، ويصفّيهما أحدهما مقابل الآخر.
* **لماذا تحتاجه.** لفك تحوط (شراء وبيع على الرمز نفسه) في عملية واحدة بدل إغلاق كل رجل على حدة.
* **متى تستخدمه.** عندما تحتفظ بأوامر متعاكسة على رمز واحد وتريد تصفيتها.

---

## 🎯 الغرض

* الإغلاق بأمر معاكس بين تذكرتين متعاكستين
* تصفية تحوط في استدعاء واحد
* الحصول على سعر الإغلاق / الربح الناتج

---

## توقيع الطريقة

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**رسالة الحمولة:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `ticket_to_close` | `int` | التذكرة المراد إغلاقها. |
| `opposite_ticket_closing_by` | `int` | تذكرة الاتجاه المعاكس المستخدمة لإغلاقها. |
| `deadline` | datetime, اختياري | موعد نهائي مطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OrderCloseByData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `close_price` | `float` | السعر الذي استقر عنده الإغلاق بأمر معاكس |
| `profit` | `float` | الربح المحقَّق من العملية |
| `close_time` / `close_time_utc` | `datetime` | وقت الإغلاق (الخادم / UTC) |

---

## 🧩 ملاحظات ونصائح

* **يجب أن تكون الرجلان متعاكستين وعلى الرمز نفسه.** BUY وSELL على الأداة نفسها؛ يصفّيهما الإغلاق بأمر معاكس.
* **ترتيب التذاكر مهم.** `ticket_to_close` هي التي تُغلق؛ و`opposite_ticket_closing_by` هي الأمر المقابل.
* **دعم الوسطاء متفاوت.** لا يسمح كل الوسطاء بالإغلاق بأمر معاكس (ويجب أن يكون التحوط مسموحًا)؛ الإعدادات غير المدعومة ترفع `ApiExceptionMT4`.
* **بديل:** أغلق كل رجل بشكل مستقل باستخدام [order_close_delete](order_close_delete.md) إذا لم يكن الإغلاق بأمر معاكس متاحًا.
* **يجب أن يكون السوق مفتوحًا** — الجلسة المغلقة ترفع `ERR_MARKET_CLOSED` (132).

---

## 🔗 أمثلة الاستخدام

### 1) إغلاق أمر بآخر

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"أُغلق #{ticket} بواسطة #{opposite}: الربح={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) تصفية تحوط على رمز

اعثر على شراء وبيع على الرمز نفسه وأغلقهما أحدهما مقابل الآخر.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"صُفّي {symbol}: الربح={res.profit:+.2f}")
        return res
    print(f"لا يوجد زوج معاكس على {symbol}")
```

---

## ⚠️ المزالق

* **يجب أن يكون زوجًا معاكسًا حقيقيًا.** الرمز نفسه، واتجاهان متعاكسان — وإلا يُرفض الاستدعاء.
* **قد يكون التحوط معطّلًا.** الوسطاء الذين يمنعون التحوط (أو الإغلاق بأمر معاكس) يرفعون `ApiExceptionMT4`؛ ارجع إلى [order_close_delete](order_close_delete.md).
* **السوق مغلق.** يرفع `ERR_MARKET_CLOSED` (132) في جلسة مغلقة.
* **استثناءات وليست رموزًا.** غلّف في `try/except`.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (السوق مفتوح، التحوط مسموح).** افتح BUY وSELL بحجم 0.01 على رمز واحد، ثم `order_close_by` → يغادر كلاهما [opened_orders](../2. Orders_History/opened_orders.md).
* **غير مدعوم.** على وسيط بلا تحوط، تحقق أن الاستدعاء يرفع استثناءً بدل ألا يفعل شيئًا بصمت.
* **حقول النتيجة.** يُملأ `close_price` و`close_time` عند النجاح.

---

## 📚 انظر أيضًا

* [إرسال الأمر](order_send.md)
* [إغلاق / حذف الأمر](order_close_delete.md)
* [تعديل الأمر](order_modify.md)

* **العودة إلى:** [عمليات التداول — نظرة عامة](Trading_Operations.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
