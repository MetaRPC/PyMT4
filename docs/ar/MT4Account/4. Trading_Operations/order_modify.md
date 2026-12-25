# تعديل الأمر

> غيّر SL أو TP أو سعر الأمر المعلّق أو انتهاء صلاحية أمر قائم.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.order_modify(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **الحمولة:** `OrderModifyData`

## 💬 الأساسيات فقط

* **ما هو.** يحدّث SL/TP (وللأوامر المعلّقة سعر الدخول / انتهاء الصلاحية) لأمر موجود مسبقًا.
* **لماذا تحتاجه.** لإدارة الأوامر الحيّة دون إغلاقها — وقف الخسارة المتحرك، نقطة التعادل، إعادة تسعير الأوامر المعلّقة.
* **متى تستخدمه.** كلما عدّلت الحماية أو سعر أمر معلّق. يغلّف `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` في MT4Sugar هذه الطريقة.

---

## 🎯 الغرض

* تغيير SL / TP على أمر حي
* إعادة تسعير أمر معلّق
* تحديث انتهاء صلاحية أمر معلّق

---

## توقيع الطريقة

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // pending-order price
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**رسالة الحمولة:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `order_ticket` | `int` | التذكرة المراد تعديلها. |
| `new_price` | float, اختياري | السعر الجديد للأمر المعلّق (يُتجاهل لأوامر السوق المنفَّذة). |
| `new_stop_loss` | float, اختياري | سعر SL الجديد. |
| `new_take_profit` | float, اختياري | سعر TP الجديد. |
| `new_expiration` | datetime, اختياري | انتهاء الصلاحية الجديد (الأوامر المعلّقة). |
| `deadline` | datetime, اختياري | موعد نهائي مطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OrderModifyData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True إذا طُبّق التغيير |

> عند الفشل يرفع الاستدعاء `ApiExceptionMT4` — مثلًا `ERR_INVALID_STOPS` (130) عندما يكون SL/TP قريبًا جدًا، أو `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) عندما لا يتغيّر شيء أو يكون الأمر قريبًا جدًا من السوق.

---

## 🧩 ملاحظات ونصائح

* **أسعار وليست نقاطًا.** `new_stop_loss` / `new_take_profit` أسعار مطلقة — حوّلها من النقاط بنفسك (أو استخدم `modify_sl_tp_by_pips` في MT4Sugar).
* **مرّر ما يتغيّر فقط.** قدّم الحقول التي تريد تحديثها فحسب؛ واترك الباقي `None`.
* **التزم بمستوى الوقف.** يجب أن يبعد SL/TP الجديدان عن السعر بمقدار `TradeStopsLevel` نقطة على الأقل ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **المعلّق مقابل السوق.** `new_price`/`new_expiration` لهما معنى فقط للأوامر المعلّقة؛ لأوامر السوق المنفَّذة عدّل SL/TP.
* **عدم التغيير خطأ لدى بعض الوسطاء.** إرسال قيم لم تتغيّر قد يرفع استثناءً بدل النجاح الصامت — استدعِ فقط عندما يتغيّر شيء فعلًا.

---

## 🔗 أمثلة الاستخدام

### 1) تعيين SL وTP على أمر

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("عُدّل" if res.order_was_modified else "لا تغيير")
    return res.order_was_modified
```

### 2) تحريك الوقف (نقل SL فقط)

ارفع الوقف على مركز شراء مع تقدّم السعر — خطوة تحريك واحدة.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # لمركز BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) إعادة تسعير أمر معلّق

انقل BUY LIMIT المنتظر إلى مستوى جديد.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ المزالق

* **أسعار مطلقة.** SL/TP/السعر أسعار وليست مسافات — احسبها قبل الاستدعاء.
* **وقف قريب جدًا.** مخالفة `TradeStopsLevel` ترفع `ERR_INVALID_STOPS` (130).
* **استدعاءات بلا تغيير.** إعادة إرسال القيم نفسها قد ترفع استثناءً (`ERR_TRADE_MODIFY_DENIED` 145 / لا نتيجة) — احمِ نفسك من ذلك.
* **استثناءات وليست رموزًا.** حالات الفشل ترفع `ApiExceptionMT4`؛ غلّف في `try/except`.

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (السوق مفتوح).** تعديل SL/TP لأمر مفتوح يعيد `order_was_modified == True` وتظهر القيم الجديدة في [opened_orders](../2. Orders_History/opened_orders.md).
* **SL قريب جدًا.** وقف داخل `TradeStopsLevel` يرفع `ERR_INVALID_STOPS` (130).
* **عدم التغيير.** إعادة تطبيق SL/TP نفسيهما إما تعيد False أو ترفع استثناءً — تحقق أن شيفرتك تتحمّل الحالتين.

---

## 📚 انظر أيضًا

* [إرسال الأمر](order_send.md)
* [إغلاق / حذف الأمر](order_close_delete.md)
* [الأوامر المفتوحة](../2. Orders_History/opened_orders.md)

* **العودة إلى:** [عمليات التداول — نظرة عامة](Trading_Operations.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
