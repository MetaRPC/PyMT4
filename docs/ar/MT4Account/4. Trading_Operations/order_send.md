# إرسال الأمر

> أرسل أمر سوق أو أمرًا معلّقًا — نقطة الدخول منخفضة المستوى لفتح الصفقات.

**معلومات API:**

* **API بمستوى منخفض:** `MT4Account.order_send(...)` (معرّف في `package/MetaRpcMT4/mt4_account.py`)
* **خدمة gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **الحمولة:** `OrderSendData`

## 💬 الأساسيات فقط

* **ما هو.** يفتح أمر سوق أو يضع أمرًا معلّقًا، مع SL/TP وتعليق وmagic اختيارية.
* **لماذا تحتاجه.** تحكم كامل في كل حقل من حقول الأمر عند أدنى مستوى.
* **متى تستخدمه.** عندما تحتاج تحكمًا خامًا. لـ SL/TP المستندين إلى النقاط، والتطبيع، وتحجيم المخاطر، فضّل MT4Sugar (`buy_market`، `buy_limit`، …) الذي يغلّف هذه الطريقة.

---

## 🎯 الغرض

* فتح أوامر السوق (BUY / SELL)
* وضع الأوامر المعلّقة (LIMIT / STOP)
* إرفاق SL / TP والتعليق ورقم magic
* تعيين الانزلاق السعري وانتهاء صلاحية الأمر المعلّق

---

## توقيع الطريقة

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**رسالة الطلب:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**رسالة الحمولة:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 المدخلات

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `symbol` | `str` | اسم الرمز. |
| `operation_type` | `OrderSendOperationType` | شراء/بيع، سوق أو معلّق (انظر التعداد). |
| `volume` | `float` | اللوتات. |
| `price` | float, اختياري | سعر الدخول — **مطلوب للأوامر المعلّقة**؛ يمكن حذفه لأوامر السوق. |
| `slippage` | int, اختياري | أقصى انزلاق سعري بالنقاط (أوامر السوق). |
| `stoploss` | float, اختياري | سعر وقف الخسارة (0 / احذفه إن لم يكن مطلوبًا). |
| `takeprofit` | float, اختياري | سعر جني الأرباح (0 / احذفه إن لم يكن مطلوبًا). |
| `comment` | str, اختياري | تعليق الأمر. |
| `magic_number` | int, اختياري | معرّف الخبير/magic لوسم الأمر. |
| `expiration` | datetime, اختياري | انتهاء الصلاحية للأوامر المعلّقة. |
| `deadline` | datetime, اختياري | موعد نهائي مطلق بتوقيت UTC لاستدعاء gRPC. |
| `cancellation_event` | asyncio.Event, اختياري | عيّنه لإلغاء الطلب. |

---

## ⬆️ المخرجات — `OrderSendData`

| الحقل | نوع Python | الوصف |
|-------|-------------|-------------|
| `ticket` | `int` | تذكرة الأمر الجديد |
| `volume` | `float` | الحجم المنفَّذ/الموضوع |
| `price` | `float` | سعر التنفيذ (سوق) أو سعر الأمر المعلّق |
| `open_time` / `open_time_utc` | `datetime` | وقت الفتح/الوضع (الخادم / UTC) |

> عند الفشل يرفع الاستدعاء `ApiExceptionMT4` — افحص `e.error.mql_error_int_code` / `e.error.mql_error_description` (انظر [مرجع رموز الإرجاع](../../All_Guides/RETURN_CODES_REFERENCE.md)).

---

## 🧱 التعدادات ذات الصلة (من proto)

### `OrderSendOperationType` — المدخل `operation_type`

| الثابت | القيمة | المعنى |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | شراء سوق |
| `OC_OP_SELL` | 1 | بيع سوق |
| `OC_OP_BUYLIMIT` | 2 | حد شراء (معلّق، تحت السعر) |
| `OC_OP_SELLLIMIT` | 3 | حد بيع (معلّق، فوق السعر) |
| `OC_OP_BUYSTOP` | 4 | إيقاف شراء (معلّق، فوق السعر) |
| `OC_OP_SELLSTOP` | 5 | إيقاف بيع (معلّق، تحت السعر) |

> الوصول عبر `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 ملاحظات ونصائح

* **السوق مقابل المعلّق.** يُنفَّذ `OC_OP_BUY`/`OC_OP_SELL` فورًا (السعر اختياري)؛ أما متغيرات `*LIMIT`/`*STOP` فمعلّقة و**تتطلب** `price`.
* **أسعار SL/TP مطلقة.** `stoploss`/`takeprofit` أسعار وليست مسافات بالنقاط. التزم بـ `TradeStopsLevel` للرمز ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) وإلا ستحصل على `ERR_INVALID_STOPS` (130).
* **طبّع أولًا.** قرّب `volume` إلى `VolumeStep` والأسعار إلى `Digits`؛ يفعل MT4Sugar ذلك تلقائيًا.
* **وسم بـ `magic_number`.** هكذا تميّز لاحقًا أوامرك في [opened_orders](../2. Orders_History/opened_orders.md).
* **يعيد تذكرة** عند النجاح — لا يوجد `returned_code` رقمي (ذلك خاص بـ MT5)؛ الأخطاء استثناءات.

---

## 🔗 أمثلة الاستخدام

> ⚠️ تضع هذه الأمثلة **أوامر حقيقية على الحساب (التجريبي) المتصل**. استخدم 0.01 لوت ونظّف بعدها.

### 1) فتح شراء سوق

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"فُتح #{res.ticket} {res.volume} لوت @ {res.price:.5f}")
    return res.ticket
```

### 2) بيع سوق مع SL/TP وتعليق وmagic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 20 نقطة فوق السعر لمركز بيع
    tp = round(q.bid - 0.0030, 5)   # 30 نقطة تحت السعر
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo sell", magic_number=777,
    )
    print(f"فُتح #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) وضع BUY LIMIT تحت السوق

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 30 نقطة تحت سعر العرض الحالي
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"وُضع BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) إرسال متين مع معالجة الأخطاء

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("الرصيد غير كافٍ")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP قريبان جدًا من السعر")
        else:
            print(f"رُفض: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ المزالق

* **الأوامر المعلّقة تحتاج `price`.** حذفه لأمر `*LIMIT`/`*STOP` يؤدي إلى الفشل.
* **SL/TP أسعار.** ويجب أن تلتزم بـ `TradeStopsLevel` — الوقف القريب جدًا يرفع `ERR_INVALID_STOPS` (130).
* **حجم/سعر غير مطبّع.** القيم الخارجة عن خطوة/منازل الوسيط تُرفض (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **الرفض استثناءات** وليست رمز إرجاع — غلّف دائمًا استدعاءات التداول في `try/except ApiExceptionMT4`.
* **نظّف الحسابات التجريبية.** أغلق ما تفتحه باستخدام [order_close_delete](order_close_delete.md).

---

## 🧪 اقتراحات الاختبار

* **المسار الناجح (تجريبي).** شراء سوق بحجم 0.01 يعيد `ticket` موجبًا؛ تظهر التذكرة في [opened_orders](../2. Orders_History/opened_orders.md).
* **دورة كاملة.** افتح ثم [order_close_delete](order_close_delete.md) التذكرة؛ تغادر `opened_orders`.
* **مسار الفشل.** أرسل حجمًا مفرطًا وتحقق من رفع `ApiExceptionMT4` مع `mql_error_int_code` معقول.

---

## 📚 انظر أيضًا

* [تعديل الأمر](order_modify.md)
* [إغلاق / حذف الأمر](order_close_delete.md)
* [إغلاق الأمر بأمر معاكس](order_close_by.md)
* [الأوامر المفتوحة](../2. Orders_History/opened_orders.md)

* **العودة إلى:** [عمليات التداول — نظرة عامة](Trading_Operations.Overview.md) · [MT4Account — نظرة عامة شاملة](../MT4Account.Master.Overview.md)
