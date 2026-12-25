# مرجع أخطاء / رموز إرجاع MT4 - Python

## 🛡️ كيف يبلّغ MT4 عن الأخطاء

على عكس MT5 (الذي يعيد `returned_code` / `TRADE_RETCODE_*` رقميًا مع كل نتيجة
تداول)، **يبلّغ MT4 عن الإخفاقات كاستثناءات Python**. استدعاء التداول إما:

- **ينجح** — ويعيد بياناته (مثلًا يعيد `order_send` تذكرة)، أو
- **يفشل** — ويرفع استثناءً يحمل خطأً منظّمًا.

> **لا يوجد** حقل `returned_code` و**لا توجد** ثوابت `TRADE_RETCODE_*` في
> PyMT4. رموز أخطاء MQL4 الكلاسيكية موجودة في enum `MqlErrorCode` (انظر أدناه).

### مثال سريع

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ فُتح الأمر: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error هو Error protobuf المنظّم
    print(f"✗ فشل التداول: {e.error.mql_error_description} "
          f"(الرمز {e.error.mql_error_int_code})")
```

**النقطة الأساسية:** غياب الاستثناء = نجح التداول؛ والاستثناء يخبرك *لماذا*
لم ينجح.

---

## من أين تأتي الرموز؟

رموز الأخطاء هي **رموز أخطاء MQL4** القياسية، المعرَّفة في enum protobuf
`MqlErrorCode` داخل `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. يعيدها
خادم التداول وهي تطابق الرموز التي يعيدها `GetLastError()` داخل EA مكتوب بـ MQL4.

---

## كيف تظهر الأخطاء في الواجهة البرمجية

### مستوى منخفض — `MT4Account`

يرفع `MT4Account` نوعين من الاستثناءات (معرَّفين في `MetaRpcMT4.mt4_account`):

| الاستثناء | متى |
|-----------|------|
| `ConnectExceptionMT4` | استُدعيت طريقة قبل `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | أعاد الخادم خطأً للطلب |

`ApiExceptionMT4.error` رسالة protobuf من النوع `Error` بهذه الحقول:

| الحقل | النوع | المعنى |
|-------|------|---------|
| `type` | `ErrorType` | فئة عليا: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | رمز خطأ البوابة (مثلًا `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | رسالة البوابة المقروءة للبشر |
| `mql_error_code` | `MqlErrorCode` | خطأ MQL4 رمزي (مثلًا `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | خطأ MQL4 رقمي (مثلًا `134`) |
| `mql_error_description` | `string` | وصف خطأ MQL4 |
| `stack_trace` | `string` | تتبّع المكدس من جهة الخادم (للتشخيص) |
| `command_type_name` | `string` | أي RPC أنتج الخطأ |

### مستوى عالٍ — `MT4Service` / `MT4Sugar`

تترجم طبقة Sugar أخطاء الخلفية إلى استثناءات المجال من
`app/Helper/errors.py`:

| الاستثناء | يُرفع من أجل (حسب السياق) |
|-----------|-------------------------|
| `OrderRejected` | إخفاقات `order_send` / `place_order` |
| `ModifyRejected` | إخفاقات `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | مشكلات إعادة الاتصال / الجلسة / المصافحة |
| `RateLimitExceeded` | تفعيل حارس حد المعدل من جهة العميل |
| `MT4Error` | الصنف الأساسي / أي شيء آخر |

لكل `MT4Error` سمتان اختياريتان `.code` و`.details`، ورسالته تلفّ
خطأ المستوى المنخفض الأصلي.

---

## رموز أخطاء MQL4 (`MqlErrorCode`)

### خادم التداول والرموز الشائعة

| الرمز | الثابت | المعنى |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | لا يوجد خطأ (نجاح) |
| **1** | `ERR_NO_RESULT` | لا يوجد خطأ، لكن النتيجة غير معروفة |
| **2** | `ERR_COMMON_ERROR` | خطأ عام |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | معاملات تداول غير صالحة |
| **4** | `ERR_SERVER_BUSY` | خادم التداول مشغول |
| **5** | `ERR_OLD_VERSION` | إصدار الطرفية قديم |
| **6** | `ERR_NO_CONNECTION` | لا يوجد اتصال بخادم التداول |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | الصلاحيات غير كافية |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | الطلبات متكررة أكثر من اللازم |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | عملية تداول معطّلة |
| **64** | `ERR_ACCOUNT_DISABLED` | الحساب معطّل |
| **65** | `ERR_INVALID_ACCOUNT` | حساب غير صالح |
| **128** | `ERR_TRADE_TIMEOUT` | انتهت مهلة التداول |
| **129** | `ERR_INVALID_PRICE` | سعر غير صالح |
| **130** | `ERR_INVALID_STOPS` | أوامر وقف غير صالحة (SL/TP قريبة جدًا من السعر) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | حجم تداول غير صالح |
| **132** | `ERR_MARKET_CLOSED` | السوق مغلق |
| **133** | `ERR_TRADE_DISABLED` | التداول معطّل |
| **134** | `ERR_NOT_ENOUGH_MONEY` | المال غير كافٍ |
| **135** | `ERR_PRICE_CHANGED` | تغيّر السعر |
| **136** | `ERR_OFF_QUOTES` | لا توجد أسعار (لا تسعير) |
| **137** | `ERR_BROKER_BUSY` | الوسيط مشغول |
| **138** | `ERR_REQUOTE` | إعادة تسعير |
| **139** | `ERR_ORDER_LOCKED` | الأمر مقفل |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | يُسمح فقط بمراكز الشراء |
| **141** | `ERR_TOO_MANY_REQUESTS` | طلبات كثيرة جدًا |
| **145** | `ERR_TRADE_MODIFY_DENIED` | رُفض التعديل (الأمر قريب جدًا من السوق) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | سياق التداول مشغول |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | رفض الوسيط إعداد انتهاء الصلاحية |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | أوامر مفتوحة / معلّقة كثيرة جدًا |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | التحوط محظور |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | محظور بقاعدة FIFO |

> الرموز **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) هي أخطاء *وقت التشغيل*
> في MQL4 ونادرًا ما تظهر في تداول الواجهة البرمجية. يحتوي enum الكامل على 112 إدخالًا — استكشف
> `MqlErrorCode` في `mrpc_mt4_error_pb2` للقائمة الكاملة.

---

## فحص الأخطاء

### مستوى منخفض (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ الأمر #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("المال غير كافٍ — قلّل الحجم أو أضف هامشًا")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("السوق مغلق — حاول خلال ساعات التداول")
    else:
        print(f"فشل التداول: {e.error.mql_error_description} (الرمز {code})")
```

### مستوى عالٍ (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ فُتح الأمر #{ticket}")
except OrderRejected as e:
    print(f"رُفض الأمر: {e}")      # الرسالة تلفّ خطأ الخادم
    print(f"التفاصيل: {e.details}")     # الحمولة (الرمز، اللوتات، …)
except MT4Error as e:
    print(f"خطأ SDK: {e}")
```

---

## إعادة محاولة الأخطاء العابرة

بعض الرموز **مؤقتة** وآمنة لإعادة المحاولة (ويُفضَّل مع تراجع قصير):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1ث، 2ث، …
                continue
            raise
    raise RuntimeError(f"فشل بعد {max_retries} محاولات")
```

الأخطاء **الدائمة** (لا تُعد المحاولة): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). أصلح الطلب أو الشروط.

---

## أفضل الممارسات

### ✅ افعل

1. **غلّف استدعاءات التداول في `try/except`** — هكذا يبلّغ MT4 عن الإخفاقات.
2. **افحص `e.error.mql_error_int_code`** للتفرّع حسب السبب الدقيق.
3. **استخدم enum `MqlErrorCode`** بدل الأرقام السحرية (`ERR_NOT_ENOUGH_MONEY`، وليس `134`).
4. **أعد محاولة الرموز العابرة فقط** مع تراجع قصير.

### ❌ لا تفعل

1. **لا تستطلع `returned_code`** — لا يوجد في MT4؛ والتذكرة المُعادة تعني النجاح أصلًا.
2. **لا تُعد محاولة الأخطاء الدائمة** (مال غير كافٍ، أوامر وقف غير صالحة، سوق مغلق).
3. **لا تبتلع الاستثناءات بصمت** — سجّل `e.error.mql_error_description`.

---

## جدول مرجعي سريع

| الفئة | الرموز | الإجراء |
|----------|-------|--------|
| **نجاح** | 0 (`ERR_NO_ERROR`) + تذكرة مُعادة | تابع |
| **عابرة** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | أعد المحاولة مع تأخير |
| **طلب غير صالح** | 3, 129, 130, 131 | أصلح المعاملات |
| **قيود** | 132, 133, 140, 149, 150 | تحقق من شروط التداول |
| **حدود** | 134, 148 | قلّل الحجم / أغلق الأوامر |
| **الحساب / الصلاحيات** | 7, 64, 65 | تحقق من الحساب والأذونات |

---

## انظر أيضًا

- [مرجع استخدام ENUM](ENUMS_USAGE_REFERENCE.md) - جميع enum الخاصة بـ protobuf
- [مرجع API لـ MT4Account](../MT4Account/MT4Account.Master.Overview.md) - واجهة مستوى منخفض
- [دليل صندوق الشيفرة المعزول](USERCODE_SANDBOX_GUIDE.md) - أنماط معالجة الأخطاء عمليًا
