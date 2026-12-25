# دليل الصندوق المعزول لشيفرة المستخدم

## ما هذا؟

هذا **صندوقك المعزول** لكتابة شيفرة تداول MT4 مخصّصة بلغة Python. إعداد الاتصال منجَز مسبقًا، وما عليك سوى إضافة منطق التداول!

## 🏁 البدء السريع

1. **موصول مسبقًا في main.py**
   - افتح `examples/main.py`
   - المدخل **17** ("صندوقك المعزول") جاهز للاستخدام

2. **افتح `examples/5_usercode/17_usercode.py`**
   - اكتب شيفرتك أو ألغِ تعليق الأمثلة داخل `run_user_code(account, service, sugar)`

3. **شغّل:**
   ```bash
   cd examples
   python main.py usercode
   ```

هذا كل شيء! تعمل شيفرتك مع اتصال MT4 مباشر قائم مسبقًا.

## كيفية الاستخدام

يسلّمك الصندوق المعزول ثلاثة كائنات جاهزة داخل `run_user_code(account, service, sugar)`:

- `account` - عميل gRPC بمستوى منخفض (`MT4Account`)
- `service` - واجهة مبسّطة ذات أنواع (`MT4Service`)
- `sugar` - دوال مساعدة بمستوى عالٍ (`MT4Sugar`)

### الخيار 1: ألغِ تعليق مثال

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

ما عليك سوى إزالة `#` لتفعيله.

### الخيار 2: اكتب شيفرتك الخاصة

```python
# =================================================================
# شيفرتك هنا
# =================================================================

# استراتيجية التداول الخاصة بك هنا...

# =================================================================
```

## الأوامر المتاحة

```bash
# من مجلد examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## ما هو مُعدّ مسبقًا

+ **الاتصال** - طرفية MT4 متصلة عبر gRPC
+ **الإعداد** - يُحمَّل من `examples/0_common/settings.json`
+ **account** - عميل gRPC بمستوى منخفض (`MT4Account`)
+ **service** - واجهة مبسّطة ذات أنواع (`MT4Service`)
+ **sugar** - واجهة Sugar بمستوى عالٍ (`MT4Sugar`)
+ **async/await** - جميع الطرق غير متزامنة

## 🧩 هل يمكنني مزج مستويات API؟

**نعم!** تتحدث الكائنات الثلاثة إلى الاتصال نفسه:

```python
# مستوى منخفض (protobuf عبر gRPC مباشرة)
summary = await account.account_summary()
balance_pb = summary.account_balance

# مستوى متوسط (MT4Service) - كائن protobuf نفسه، عبر الواجهة المبسّطة
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# مستوى عالٍ (MT4Sugar) - دوال مساعدة مريحة
q = await sugar.last_quote("EURUSD")
```

- `account` - للتحكم الكامل (protobuf عبر gRPC)
- `service` - الواجهة المبسّطة ذات الأنواع فوق MT4Account
- `sugar` - لأبسط العمليات بسطر واحد

## مرجع سريع

### الحصول على معلومات الحساب

```python
# حالة الحساب تأتي من account_summary() (كائن protobuf)
summary = await service.account_summary()
print(f"الرصيد: {summary.account_balance:.2f} {summary.account_currency}")
print(f"حقوق الملكية:  {summary.account_equity:.2f}")
print(f"الهامش المتاح: {summary.account_margin_free:.2f}")
```

### الحصول على السعر الحالي

```python
# واجهة Sugar
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# واجهة Service
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### فتح أمر سوق

```python
# واجهة Sugar (lots وسيط مسمّى فقط)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"فُتح الأمر: #{ticket}")
except Exception as e:
    print(f"فشل الأمر: {e}")

# مع SL/TP بالنقاط
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# حجم اللوت وفق المخاطر (2% مع وقف خسارة 50 نقطة)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### وضع أمر معلّق

```python
# Buy Limit بسعر مطلق وSL/TP بالنقاط
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop بسعر مطلق
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit بأسعار SL/TP مطلقة
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### سرد الأوامر المفتوحة

```python
# واجهة Sugar - تُرجع قائمة من القواميس
orders = await sugar.find_orders(symbol="EURUSD")
print(f"الأوامر المفتوحة: {len(orders)}")
for o in orders:
    print(o)

# واجهة Service - protobuf بمستوى منخفض
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, الربح: {o.profit:.2f}")
```

### إغلاق الأوامر

```python
# أغلق أمرًا محددًا (سوق) أو احذف أمرًا معلّقًا
await sugar.close(ticket)

# أغلق جميع الأوامر لرمز معيّن
await sugar.close_all(symbol="EURUSD")

# أغلق جميع الأوامر (كل الرموز)
await sugar.close_all()

# ألغِ الأوامر المعلّقة فقط
await sugar.cancel_pendings(symbol="EURUSD")
```

### تعديل أمر

```python
# عدّل SL/TP بأسعار مطلقة
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# عدّل SL/TP بالنقاط نسبةً إلى سعر الدخول
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### حساب حجم اللوت

```python
# حجم اللوت وفق المخاطر
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"اللوتات لمخاطر 2% مع وقف خسارة 20 نقطة: {lots:.2f}")

# ثم استخدمه
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ معالجة الأخطاء

يعرض PyMT4 حالات الفشل على شكل **استثناءات Python** (لا يوجد
`returned_code` بأسلوب MT5 للاستعلام عنه). تُرجع دوال الأوامر المساعدة **رقم التذكرة** عند النجاح.

- يرفع `MT4Account` الاستثناء `ApiExceptionMT4` عند أخطاء الخادم، و`ConnectExceptionMT4`
  إذا استدعيت طريقة قبل الاتصال.
- يرفع `MT4Sugar` فئات فرعية من `MT4Error` (`OrderRejected`، `ModifyRejected`،
  `ConnectivityError`، `RateLimitExceeded`).

### النمط الموصى به

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] فُتح الأمر: #{ticket}")
except OrderRejected as e:
    print(f"[X] رُفض الأمر: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] خطأ: {e}")
```

## 📝 التوثيق

- [مرجع API لـ MT4Account](../MT4Account/MT4Account.Master.Overview.md) - واجهة بمستوى منخفض (18 طريقة أساسية)
- [نظرة عامة على MT4Service](../MT4Service/MT4Service.Overview.md) - واجهة مبسّطة ذات أنواع + دوال مساعدة للتداول
- [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - واجهة Sugar بمستوى عالٍ (~60 طريقة)
- [مرجع استخدام ENUMS](ENUMS_USAGE_REFERENCE.md) - جميع قيم ENUM في مكان واحد
- [مرجع رموز الإرجاع](RETURN_CODES_REFERENCE.md) - رموز الأخطاء / الإرجاع

## 🔑 الإعداد

### settings.json

عدّل `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### تجاوزات متغيرات البيئة

يتيح `examples/0_common/demo_helpers.py` لمتغيرَي بيئة تجاوز
الملف عند تعيينهما (مفيد لـ CI أو لتبديل الخوادم دون تعديل JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## نصائح

1. **ابدأ ببساطة** - ألغِ تعليق مثال واحد في كل مرة
2. **استخدم واجهة Sugar** - `buy_market(..., sl_pips=, tp_pips=)` و`calc_lot_by_risk()` أسهل من الاستدعاءات بمستوى منخفض
3. **عالج الاستثناءات** - غلّف استدعاءات التداول في `try/except`
4. **اختبر على الحساب التجريبي** - تأكد أولًا أنك على حساب تجريبي
5. **اقرأ التوثيق** - يشرح [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) رموز الأخطاء
6. **استخدم async/await** - جميع الطرق غير متزامنة
7. **تلميحات الأنواع** - اعتمد على الإكمال التلقائي في بيئة التطوير
8. **راجع الأمثلة** - يحتوي مجلد `examples/` على مجموعة كاملة من الأمثلة العاملة

## أخطاء شائعة

[X] **نسيان استخدام await**
```python
q = sugar.last_quote("EURUSD")  # لا تنسَ await!
```

[+] **استخدم await دائمًا**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **تمرير lots حسب الموضع**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots وسيط مسمّى فقط!
```

[+] **مرّر lots كوسيط مسمّى**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **عدم معالجة الاستثناءات**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # بلا try/except!
```

[+] **عالج الاستثناءات دائمًا**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"فُتح الأمر: #{ticket}")
except Exception as e:
    print(f"خطأ: {e}")
```

## الحصول على المساعدة

- **أنواع protobuf**: راجع مجلد `package/MetaRpcMT4/` لجميع تعريفات protobuf
- **رموز الأخطاء**: انظر [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **الأمثلة**: راجع مجلد `examples/` للشيفرة العاملة
- **توثيق API**: انظر قسم مرجع API

## مثال: دالة الصندوق المعزول الكاملة

يعكس هذا الدالة الحقيقية `run_user_code(account, service, sugar)` في
`examples/5_usercode/17_usercode.py` — الاتصال منجَز لك مسبقًا، لذا
ما عليك سوى إضافة المنطق:

```python
async def run_user_code(account, service, sugar):
    """صندوقك المعزول. `account` و`service` و`sugar` متصلة وجاهزة."""

    # حالة الحساب
    try:
        summary = await service.account_summary()
        print(f"الرصيد: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"خطأ في الرصيد: {e}")
        return

    # حجم اللوت وفق المخاطر (1% مع وقف خسارة 50 نقطة)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"خطأ في حجم اللوت: {e}")
        return

    # افتح أمر سوق مع SL/TP بالنقاط
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] فُتح الأمر: #{ticket} بحجم {lots:.2f} لوت")
    except Exception as e:
        print(f"خطأ في الأمر: {e}")
        return

    print("اكتمل تنفيذ الاستراتيجية!")
```

**تداولًا موفقًا!**
