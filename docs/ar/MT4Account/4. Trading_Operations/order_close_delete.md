# إغلاق / حذف الأمر

> أغلق أمر سوق (كليًا أو جزئيًا) أو احذف أمرًا معلّقًا — استدعاء واحد لكليهما.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.order_close_delete(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **الحمولة:** `OrderCloseDeleteData`

## 💬 الأساسيات فقط

* **ما هو.** يغلق أمر سوق منفَّذًا (كاملًا أو جزءًا منه) أو يزيل أمرًا معلّقًا منتظرًا — يختار الخادم الإجراء الصحيح حسب نوع الأمر.
* **لماذا تحتاجه.** للخروج من المراكز، أو أخذ ربح جزئي، أو إلغاء الأوامر المعلّقة.
* **متى تستخدمه.** أخذ الربح/الخسارة، أو التخفيض التدريجي، أو التنظيف. يغلّف `close` / `close_all` / `cancel_pendings` في MT4Sugar هذه الطريقة.

---

## 🎯 الغرض

* إغلاق أمر سوق بالكامل
* إغلاق جزئي لأمر سوق (مرّر `lots`)
* حذف أمر معلّق
* معرفة الإجراء الذي حدث عبر `mode`

---

## توقيع الطريقة

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // partial close volume; omit for full
  double closing_price = 3;   // market close price (optional)
  int32 slippage = 4;
}
```

**رسالة الحمولة:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // which action happened
  string history_order_comment = 2;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `order_ticket` | `int` | التذكرة المراد إغلاقها أو حذفها. |
| `lots` | float, اختياري | اللوتات المراد إغلاقها (جزئي)؛ احذفها للإغلاق الكامل. |
| `closing_price` | float, اختياري | سعر الإغلاق لأوامر السوق. |
| `slippage` | int, اختياري | أقصى انزلاق سعري بالنقاط. |
| `deadline` | datetime, اختياري | موعد نهائي مطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OrderCloseDeleteData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | هل أُغلق أمر سوق أم حُذف أمر معلّق |
| `history_order_comment` | `str` | تعليق السجل/الإغلاق الناتج |

---

## 🧱 التعدادات ذات الصلة (من proto)

### `OrderCloseDeleteMode` — الحقل `mode`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | أُغلق أمر سوق |
| `OCD_PENDING_ORDER` | 1 | حُذف أمر معلّق |

> الوصول عبر `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 ملاحظات ونصائح

* **استدعاء واحد، إجراءان.** أنت لا تختار الإغلاق مقابل الحذف — يفعل الخادم ذلك حسب نوع الأمر ويبلّغ عنه في `mode`.
* **إغلاق جزئي.** مرّر `lots` أصغر من حجم الأمر؛ يبقى الباقي مفتوحًا كتذكرة منفصلة.
* **حذف المعلّق يتجاهل `lots`.** بالنسبة إلى الأمر المعلّق يُزال الأمر بأكمله.
* **يجب أن يكون السوق مفتوحًا** لإغلاق أمر سوق — عطلة نهاية الأسبوع/السوق المغلق يرفع `ERR_MARKET_CLOSED` (132).
* **خروج جماعي.** لإغلاق أوامر كثيرة استخدم `close_all` / `cancel_pendings` في MT4Sugar بدل تكرار هذه الطريقة يدويًا.

---

## 🔗 أمثلة الاستخدام

### 1) إغلاق أمر بالكامل

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "أُغلق أمر سوق" if res.mode == 0 else "حُذف أمر معلّق"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) إغلاق جزئي (تخفيض تدريجي)

أغلق نصف المركز واترك الباقي يستمر.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: أُغلق {half} لوت، وبقي الباقي مفتوحًا")
```

### 3) إغلاق كل شيء على رمز

اسحب الأوامر المفتوحة، ثم أغلق كل تذكرة مطابقة.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"أُغلق #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} فشل: {e}")
```

---

## ⚠️ المزالق

* **السوق مغلق.** إغلاق أمر سوق عندما تكون الجلسة مغلقة يرفع `ERR_MARKET_CLOSED` (132) — يمكن عادةً حذف الأوامر المعلّقة رغم ذلك.
* **حدود الإغلاق الجزئي.** يجب أن يلتزم `lots` بخطوة حجم الرمز وأن يكون ≤ حجم الأمر.
* **استثناءات وليست رموزًا.** حالات الفشل ترفع `ApiExceptionMT4`؛ غلّف في `try/except`.
* **أُغلق مسبقًا.** إغلاق تذكرة لم تعد موجودة يرفع استثناءً — تحمّل ذلك في حلقات التنظيف.

---

## 🧪 اقتراحات الاختبار

* **دورة كاملة (السوق مفتوح).** [order_send](order_send.md) ثم `order_close_delete` → `mode == OCD_MARKET_ORDER`؛ تغادر التذكرة [opened_orders](../2. Orders_History/opened_orders.md).
* **حذف معلّق.** ضع أمرًا معلّقًا واحذفه → `mode == OCD_PENDING_ORDER`.
* **جزئي.** أغلق جزءًا من مركز بحجم 0.02 وتحقق أن الباقي 0.01 يبقى مفتوحًا.

---

## 📚 انظر أيضًا

* [إرسال الأمر](order_send.md)
* [تعديل الأمر](order_modify.md)
* [إغلاق الأمر بأمر معاكس](order_close_by.md)

* **العودة إلى:** [عمليات التداول — نظرة عامة](Trading_Operations.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
