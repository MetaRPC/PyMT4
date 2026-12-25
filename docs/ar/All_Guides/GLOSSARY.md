# مسرد مصطلحات PyMT4

> مصطلحات ومفاهيم خاصة بالمشروع. يغطي مسرد المصطلحات هذا معمارية PyMT4 ومكوّناته ومصطلحات أتمتة التداول المستخدمة في الشيفرة كلها.

---

## 🏗️ مصطلحات المعمارية

### المعمارية ثلاثية الطبقات

نمط التصميم الأساسي في PyMT4 بثلاثة مستويات تجريد:

- **المستوى 1 (MT4Account):** اتصال gRPC بمستوى منخفض مع طرفية MT4
- **المستوى 2 (MT4Service):** واجهة ذات أنواع بمستوى متوسط فوق MT4Account مع مساعدات تداول ميسّرة
- **المستوى 3 (MT4Sugar):** واجهة برمجة بمستوى عالٍ بسطر واحد مع أنماط جاهزة

---

### MT4Account

**🔹 المستوى 1 - واجهة برمجة بمستوى منخفض**

الطبقة الأساسية التي توفّر وصولًا مباشرًا إلى طرفية MT4 عبر بروتوكول gRPC.

**الخصائص الرئيسية:**

- استدعاءات gRPC خام إلى طرفية MT4
- مرونة اتصال مدمجة مع إعادة اتصال تلقائية (`execute_with_reconnect`)
- تعمل مع كائنات protobuf من نوع Request/Response
- تحكم كامل، وتعقيد أقصى
- **18 طريقة API أساسية** (الحساب، الأوامر، السجل، الرموز/الأسعار، التداول، البث) إضافة إلى مساعدات الاتصال والبث
- تُرجع كائنات Data من protobuf
- إدارة الجلسة عبر GUID جلسة الطرفية (`terminalInstanceGuid`)

**متى تستخدم:** المستخدمون المتقدمون الذين يحتاجون تحكمًا دقيقًا، أو تكاملات مخصّصة، أو بناء أغلفة مخصّصة.

**الموقع:** `package/MetaRpcMT4/mt4_account.py` (~1200 سطرًا)

**التوثيق:** [مرجع API لـ MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 المستوى 2 - واجهة ذات أنواع بمستوى متوسط**

الطبقة الوسطى بمستوى متوسط التي توفّر تواقيع طرق مبسّطة دون شيفرة proto المتكررة.

**الخصائص الرئيسية:**

- تغلف **جميع عمليات MT4Account الثماني عشرة** واحدًا لواحد (الأسماء نفسها: `account_summary`، `opened_orders`، `orders_history`، `order_send`، `quote`، …)
- تضيف **مساعدات تداول** ميسّرة: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`، `close`، `close_by`، `close_partial`، `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` لقيم الأوامر الافتراضية المشتركة
- تكشف الطبقة بمستوى عالٍ عبر الخاصية `service.sugar`
- الغرض الأساسي: طبقة وسيطة معمارية بُنيت عليها MT4Sugar

**متى تستخدم:** بناء استراتيجيات مخصّصة تحتاج تحكمًا أكبر من Sugar وشيفرة متكررة أقل من MT4Account.

**الموقع:** `app/MT4Service.py` (~985 سطرًا)

**التوثيق:** [نظرة عامة على MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 المستوى 3 - واجهة برمجة ميسّرة**

واجهة برمجة بمستوى عالٍ لعمليات التداول الشائعة.

**الخصائص الرئيسية:**

- دعم مدير السياق غير المتزامن (`async with MT4Sugar(service) as sugar`)
- مساعدات تعتمد النقاط (pips) أولًا (`sl_pips` / `tp_pips`، `pips_to_price`، `price_to_pips`)
- إدخال أوامر موحّد (`place_order`) مع قيم افتراضية ذكية (`set_defaults` / `with_defaults`)
- عمليات بسطر واحد ومراقبات في الخلفية
- تلميحات الأنواع في كل مكان
- **~60 طريقة بمستوى عالٍ**
- **أفضل نقطة بداية** لمعظم حالات الاستخدام

**الميزات الرئيسية:**

- `buy_market(symbol, lots=...)` - سطر واحد لفتح أمر سوق
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - تحجيم تلقائي للوت وفق المخاطر
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - فتح مع SL/TP بالنقاط
- `set_trailing_stop(ticket, distance_pips=...)` - تحريك بأسلوب جهة الخادم
- `close_all(symbol=...)` - إغلاق جماعي / خروج طارئ

**متى تستخدم:** التطوير السريع، والنماذج الأولية، والاستراتيجيات البسيطة، والسكربتات السريعة.

**الموقع:** `app/MT4Sugar.py` (~2230 سطرًا)

**التوثيق:** [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 مفاهيم خاصة بـ Python

### نمط Async/Await
نموذج البرمجة غير المتزامنة المدمج في Python.

**جميع الطرق في PyMT4 غير متزامنة:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # أنشئ واتصل
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # يجب استخدام 'await' لجميع العمليات غير المتزامنة
    summary = await account.account_summary()
    print(f"الرصيد: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# شغّل الدالة غير المتزامنة
asyncio.run(main())
```

**لماذا async؟**

- إدخال/إخراج غير حاجب لاستدعاءات gRPC
- أداء أفضل لعمليات متعددة
- يمكنه التعامل مع بيانات البث بكفاءة
- نمط Python القياسي لعمليات الشبكة

**التوثيق:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclasses
حاويات بيانات منظّمة في Python.

**تستخدم طبقة الاستراتيجية إعدادات مسبقة من نوع `@dataclass`** لتهيئة نظيفة وذات أنواع:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> تعود بيانات الحساب (`account_summary`) كـ **كائن protobuf**، وليست dataclass.
> ادخل إلى حقولها ذات الأنواع مباشرة:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**فوائد dataclasses:**

- تلميحات الأنواع للإكمال التلقائي في بيئة التطوير
- وصول نظيف إلى السمات (دون مفاتيح dict)
- `__repr__` و`__eq__` تلقائيان

---

### المولّدات غير المتزامنة
طريقة Python لبث البيانات بشكل غير متزامن.

**طرق البث بمستوى منخفض تُرجع مولّدات غير متزامنة:**
```python
# البث يُرجع مولّدًا غير متزامن
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # يمكن التوقف في أي وقت
    if some_condition:
        break

# تنظيف تلقائي عند خروج الحلقة
```

**قواعد حاسمة:**

- استخدم `async for` لاستهلاك البيانات
- يتوقف المولّد تلقائيًا عند استخدام break
- لا حاجة إلى تنظيف يدوي

**مثال مع مهلة:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("انتهت مهلة المعالجة")
```

---

### قراءة حالة الحساب
لا تكشف MT4Sugar الرصيد/حقوق الملكية كخصائص. تأتي حالة الحساب من
`account_summary()` (عبر Service أو Account)، التي تُرجع كائن protobuf:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

بالنسبة إلى الأسعار المباشرة، استخدم مساعدات الأسعار في Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # الفارق بالنقاط
```

---

### مدراء السياق
نمط Python للتنظيف التلقائي للموارد.

**تدعم MT4Sugar `async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# استخدم sugar مع مدير سياق
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# ما زال يُستحسن تنظيف القناة يدويًا
await account.channel.close()
```

**لماذا مدراء السياق؟**

- بنية شيفرة أنظف
- نمط Python القياسي
- استخدام موارد ضمن نطاق محدد

**مهم: تنظيف القناة يدويًا**

`account.channel` هو اتصال gRPC بطرفية MT4. استدعِ `await account.channel.close()` من أجل:

- إغلاق اتصال gRPC المستمر
- تحرير موارد الشبكة
- منع تسرّب الاتصالات

**النمط الموصى به مع تنظيف سليم:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # العمل هنا
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # نظّف دائمًا
```

---

## 📦 مفاهيم تقنية

### التسوية
ضبط معاملات التداول وفق متطلبات الوسيط.

**ما الذي يُسوّى:**

- **الأحجام (اللوتات):** تُقرَّب إلى خطوة الحجم لدى الوسيط (مثل 0.01)
- **الأسعار:** تُقرَّب إلى خانات الرمز/حجم التيك (مثل 5 خانات عشرية لـ EURUSD)

**في PyMT4:** تكشف MT4Sugar مساعدات صريحة حتى لا تحتاج إلى التخمين:

```python
# قرّب حجم اللوت إلى خطوة الحجم لدى الوسيط
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# قرّب السعر إلى خانات الرمز
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# حجم Point / pip للرمز
point = await sugar.point("EURUSD")       # مثل 0.00001 (وسيط بخمس خانات)
pip   = await sugar.pip_size("EURUSD")    # مثل 0.0001
```

> تقوم `buy_market` / `buy_limit` / … بتسوية اللوتات والأسعار داخليًا، لذا تلزم
> التسوية اليدوية فقط لحساباتك الخاصة.

---

### حساب اللوت وفق المخاطر
احسب حجم المركز استنادًا إلى مخاطر الحساب بدل حجم لوت ثابت.

**الطرق (MT4Sugar):**

```python
# حجم اللوت لنسبة مخاطر معيّنة ومسافة SL بالنقاط
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# افتح باستخدام اللوت المحسوب وفق المخاطر
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# المخاطر النقدية للوت معيّن + مسافة SL
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**حالة الاستخدام:** إدارة مخاطر متسقة عبر جميع الصفقات.

---

### النقاط السعرية (Points) مقابل النقاط (Pips)
**Point:** أصغر حركة سعر للرمز (تيك واحد).

**Pip:** وحدة الفوركس التقليدية (0.0001 لمعظم الأزواج).

**العلاقة:**

- **وسطاء بخمس خانات:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **وسطاء بثلاث خانات:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**في PyMT4:** تعتمد MT4Sugar **النقاط (pips) أولًا** — حوّل بالمساعدات بدل الحساب اليدوي:

```python
# حجم pip / حجم point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# حوّل النقاط <-> فرق السعر المطلق
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### إدخال الأوامر وفق النقاط
افتح الأوامر مع SL/TP معبّر عنهما بالنقاط (مألوف لدى متداولي الفوركس).

**الطرق (MT4Sugar):**

```python
# أوامر سوق مع SL/TP بالنقاط
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# أوامر معلّقة: سعر مطلق + SL/TP بالنقاط
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> يمكنك أيضًا تمرير `sl_price=` / `tp_price=` المطلقين بدل متغيرات النقاط.

---

### الوقف المتحرك
وقف خسارة ديناميكي يتبع السعر في اتجاه الربح.

**في PyMT4:** تشغّل MT4Sugar عامل تحريك في الخلفية نيابة عنك:

```python
# ابدأ التحريك: أبقِ SL على بعد نحو 20 نقطة خلف السعر، وحدّث بخطوات من 5 نقاط
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# أوقف تحريك تلك التذكرة
await sugar.unset_trailing_stop(ticket)
```

**حالة الاستخدام:** تثبيت الربح في الأسواق ذات الاتجاه.

---

### نقطة التعادل
نقل وقف الخسارة إلى سعر الدخول (أو بعده) لإلغاء المخاطر.

**الطرق (MT4Sugar):**
```python
# احسب سعر التعادل من سعر الدخول (مساعد متزامن — بلا await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# انقل SL تلقائيًا إلى التعادل عندما يبتعد الأمر بما يكفي في الربح
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# أو انقل SL إلى سعر مطلق يدويًا
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### التحوط
فتح أمر معاكس لتثبيت مستوى الربح/الخسارة الحالي.

**التنفيذ:**
```python
# الأمر الرئيسي
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... يتحرك السعر ضدك ...

# تحوّط
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**تحذير:** لا يسمح جميع الوسطاء/اللوائح بالتحوط. وسطاء الولايات المتحدة عادة لا يدعمونه.

---

### الأمر المعلّق
أمر يُنفَّذ تلقائيًا عندما يصل السعر إلى مستوى محدّد.

**الأنواع:**

- **BUY LIMIT:** الشراء بسعر أدنى من الحالي (توقّع تراجعًا ثم صعودًا)
- **SELL LIMIT:** البيع بسعر أعلى من الحالي (توقّع ارتفاعًا ثم هبوطًا)
- **BUY STOP:** الشراء بسعر أعلى من الحالي (اختراق صاعد)
- **SELL STOP:** البيع بسعر أدنى من الحالي (اختراق هابط)

**الطرق (MT4Sugar):**
```python
# أمر شراء محدّد بلا SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# أمر شراء محدّد مع SL/TP بالنقاط
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# أمر بيع وقف مع SL/TP مطلقين
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# ألغِ الأوامر المعلّقة (مع تصفية اختيارية حسب الرمز/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 مصطلحات gRPC والبروتوكول

### gRPC
إطار RPC (استدعاء إجراء عن بُعد) عالي الأداء يستخدم HTTP/2.

**في PyMT4:**

- يرسل مستوى MT4Account طلبات gRPC إلى بوابة MetaRPC
- نمط Request/Response لجميع العمليات
- Async/await للاستدعاءات غير الحاجبة

**إعداد الاتصال:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**التوثيق:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - صيغة تسلسل بيانات محايدة لغويًا من Google.

**في PyMT4:**

- تستخدم جميع طرق MT4Account رسائل protobuf من نوع Request/Response
- تُولَّد في وحدات `MetaRpcMT4.mt4_term_api_*_pb2`
- تسلسل ثنائي فعّال، وبُنى رسائل آمنة الأنواع

**مثال:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# قيم ENUM موجودة على وحدات pb2 المولَّدة
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> تُرجع MT4Account كائنات Data من protobuf. تفكّ MT4Service وMT4Sugar الأجزاء
> التي تحتاجها عادة إلى أنواع Python العادية (float وint وdict وتذكرة int).

---

### رموز الإرجاع والأخطاء
كيف تظهر إخفاقات التداول في PyMT4.

- **MT4Account** ترفع `ApiExceptionMT4` عندما يُرجع الخادم خطأ، و
  `ConnectExceptionMT4` إذا استدعيت طريقة قبل الاتصال.
- **MT4Sugar** ترفع أصنافًا فرعية من `MT4Error` (`OrderRejected`، `ModifyRejected`،
  `ConnectivityError`، `RateLimitExceeded`) مع تفاصيل منظّمة.
- تُرجع مساعدات الأوامر **رقم التذكرة** (`int`) عند النجاح.

**مثال:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"نجحت الصفقة! التذكرة: {ticket}")
except OrderRejected as e:
    print(f"رُفض الأمر: {e}")
except ApiExceptionMT4 as e:
    print(f"خطأ الخادم: {e}")
```

**التوثيق:** [مرجع رموز الإرجاع](RETURN_CODES_REFERENCE.md)

---

### 📡 نمط البث
تدفقات بيانات في الوقت الفعلي.

**مستوى منخفض (مولّدات غير متزامنة على MT4Account):**
```python
# بث بيانات التيك
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # تنظيف تلقائي

# بث أحداث التداول
async for ev in account.on_trade():
    print(f"النوع: {ev.type}")

# بث تحديثات الربح/الخسارة للأوامر المفتوحة
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**مستوى عالٍ (مراقبات الاستدعاء الراجع على MT4Sugar):**
```python
# سجّل استدعاءً راجعًا؛ يُرجع معرّف مراقبة
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... لاحقًا ...
await sugar.unwatch(watch_id)
```

**مع مهلة (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # 60 ثانية كحد أقصى
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**التوثيق:** [إدارة بث gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ مصطلحات التداول

### مصطلحات التداول الأساسية

مفاهيم التداول الأساسية التي يجب أن يفهمها كل متداول قبل العمل مع MT4.

| المصطلح | الوصف | مثال / التفاصيل |
|------|-------------|-------------------|
| **Bid** | السعر الذي **يشتري** به الوسيط منك (أنت **تبيع** عند Bid) | EURUSD Bid: 1.10000 |
| **Ask** | السعر الذي **يبيع** به الوسيط لك (أنت **تشتري** عند Ask) | EURUSD Ask: 1.10002 |
| **Spread** | الفرق بين Ask وBid (عمولة الوسيط) | Ask 1.10002 − Bid 1.10000 = فارق نقطتين |
| **Long / Buy** | فتح أمر BUY (الربح عندما يرتفع السعر) | اشترِ EURUSD عند 1.10000، أغلق عند 1.10050 = +50 نقطة |
| **Short / Sell** | فتح أمر SELL (الربح عندما ينخفض السعر) | بع EURUSD عند 1.10000، أغلق عند 1.09950 = +50 نقطة |
| **Order** | صفقة على الحساب — سوق أو معلّقة (لدى MT4 قائمة أوامر واحدة) | BUY 0.1 لوت EURUSD عند 1.10000 |
| **Market Order** | أمر يُنفَّذ فورًا بالسعر الحالي | BUY EURUSD بسعر Ask الحالي |
| **Pending Order** | أمر يُفعَّل تلقائيًا عندما يصل السعر إلى مستوى | BUY LIMIT عند 1.09950 |
| **Lot / Volume** | حجم المركز (1 لوت = 100,000 وحدة من العملة الأساسية) | 0.01 لوت = 1,000 وحدة (لوت مصغّر) |
| **Stop Loss (SL)** | مستوى سعر للخروج التلقائي للحد من الخسارة | SL عند 1.09950 يحد الخسارة إلى 50 نقطة |
| **Take Profit (TP)** | مستوى سعر للخروج التلقائي لجني الربح | TP عند 1.10050 يثبّت ربح 50 نقطة |
| **Pip** | الوحدة القياسية لحركة السعر (0.0001 لمعظم أزواج الفوركس) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | أصغر حركة سعر (تيك واحد) | لوسيط بخمس خانات: 1 pip = 10 points |
| **Leverage** | رأس مال مقترض من الوسيط (مثل 1:100) | مع 1:100، تتحكم في $100,000 بهامش $1,000 |
| **Margin** | أموال مقفلة كضمان للأوامر المفتوحة | 1 لوت EURUSD عند 1:100 ≈ هامش $1,000 |
| **Free Margin** | الأموال المتاحة لفتح أوامر جديدة | حقوق الملكية − الهامش |
| **Balance** | أموال الحساب دون احتساب الأوامر المفتوحة | الإيداع الأولي + ربح/خسارة الصفقات المغلقة |
| **Equity** | قيمة الحساب الحالية (الرصيد ± الربح/الخسارة العائمة) | الرصيد $10,000 + عائم $500 = حقوق الملكية $10,500 |
| **Floating P/L** | الربح/الخسارة غير المحققة للأوامر المفتوحة | الأمر حاليًا +$50 (لم يُغلق بعد) |
| **Margin Level** | نسبة حقوق الملكية إلى الهامش (%) | حقوق الملكية $10,500 / الهامش $1,000 = 1050% |
| **Margin Call** | تحذير عندما ينخفض مستوى الهامش دون عتبة | يحذّر الوسيط عند مستوى هامش 100% |
| **Stop Out** | إغلاق قسري عندما يكون مستوى الهامش منخفضًا بشكل حرج | يغلق الوسيط الأوامر عند مستوى هامش ~50% |
| **Drawdown** | الانخفاض عن ذروة الرصيد/حقوق الملكية | الذروة $11,000 → $10,000 = تراجع $1,000 |
| **Slippage** | الفرق بين السعر المتوقع والسعر المنفَّذ | طُلب 1.10000، ونُفّذ 1.10003 = انزلاق 3 pts |

**حاسم لاستخدام API:**

```python
# الأسعار
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# حالة الحساب
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# الأوامر المفتوحة
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# إغلاق الأمر
await sugar.close(buy_ticket)

# تعديل SL/TP (أسعار مطلقة)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### مبلغ المخاطر
مبلغ الحساب الذي أنت مستعد للمخاطرة به إذا ضُرب وقف الخسارة.

**يُستخدم في:**

```python
# حجم اللوت لمخاطر 2% مع SL بمقدار 50 نقطة
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# افتح باللوت المحسوب وفق المخاطر
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### تداول الشبكة
استراتيجية تضع عدة أوامر معلّقة على فواصل متساوية حول السعر الحالي.

**كيف تعمل:**

1. ضع أوامر Buy Limit تحت السعر الحالي (مثل كل 20 نقطة)
2. ضع أوامر Sell Limit فوق السعر الحالي (مثل كل 20 نقطة)
3. مع تذبذب السعر، تُفعَّل الأوامر وتُغلق عند TP
4. تعمل بأفضل شكل في الأسواق ذات النطاق

**التنفيذ:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit تحت Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit فوق Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> يوفّر المشروع منسّق `grid_dca` جاهزًا — راجع توثيق الاستراتيجيات.

**تحذير:** يمكن أن يؤدي التقلب العالي إلى تفعيل أوامر كثيرة، مما يزيد التعرّض.

---

### المضاربة السريعة
استراتيجية سريعة بأرباح صغيرة (5–25 نقطة) ووقفات ضيقة (10–20 نقطة).

**التنفيذ:**
```python
# مضاربة سريعة مع SL بمقدار 10 نقاط وTP بمقدار 15 نقطة
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### تداول الأخبار (سترادل OCO)
وضع أوامر وقف على جانبي السعر قبل حدث إخباري كبير.

**التنفيذ:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 نقطة

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... بعد تفعيل أحد الجانبين، أزل الأمر المعلّق المتبقي ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> يوفّر المشروع منسّق `oco_straddle` جاهزًا — راجع توثيق الاستراتيجيات.

**تحذير:** يمكن أن يؤدي الانزلاق أثناء الأخبار إلى تفعيل الأمرين معًا.

---

### حدود الحجم
قيود الوسيط على حجم الأمر (الحد الأدنى / الأقصى / الخطوة).

**في PyMT4:** تثبّت `normalize_lot` أي قيمة ضمن النطاق والخطوة المسموحين لدى الوسيط:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (الخطوة 0.01)
```

تأتي قيم الحد الأدنى/الأقصى/الخطوة الخام من `symbol_params_many` على مستوى MT4Account إذا
احتجت إليها صراحة.

---

## 🔑 مصطلحات التهيئة

### ملف الإعدادات
تقرأ الأمثلة إعدادات الاتصال من `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

يحمّل `examples/0_common/demo_helpers.py` هذا الملف ويراعي أيضًا متغيري بيئة
يتجاوزان الملف عند تعيينهما:

```bash
MRPC_API_KEY=mrpc_live_...        # يتجاوز api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # يتجاوز grpc_server
```

**التحميل في Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **لا تُودِع أبدًا بيانات اعتماد حقيقية.** يُرفق `settings.json` المودَع مع
> عناصر نائبة؛ ويُتجاهل `.terminal_id` بواسطة git.

---

## مصطلحات عبر المكوّنات

### العمليات الدفعية
تنفيذ إجراء على عدة أوامر دفعة واحدة.

**الطرق (MT4Sugar):**
```python
# أغلق جميع الأوامر المفتوحة (مع تصفية اختيارية)
await sugar.close_all()                    # كل شيء
await sugar.close_all(symbol="EURUSD")     # حسب الرمز
await sugar.close_all(only_profit=True)    # الرابحة فقط

# ألغِ الأوامر المعلّقة
await sugar.cancel_pendings(symbol="EURUSD")
```

**حالة الاستخدام:** الخروج الطارئ، وتنظيف نهاية الجلسة، وإعادة ضبط الاستراتيجية.

---

### 📝 استعلامات السجل
استرجاع الأوامر السابقة للتحليل.

**مستوى منخفض (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**مستوى عالٍ (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**حالة الاستخدام:** تحليل الأداء، وسجلات التداول، والتحقق من الاستراتيجية.

---

### مشروع تعليمي

أمثلة ومساعدات PyMT4 مواد تعليمية وعروض توضيحية لواجهة البرمجة، وليست أنظمة تداول جاهزة للإنتاج.

**الآثار:**

- ادرس الشيفرة والأنماط ✅
- عدّل حسب احتياجاتك ✅
- اختبر على الحسابات التجريبية ✅
- استخدمها قوالب لاستراتيجياتك ✅
- لا تستخدمها كما هي بأموال حقيقية ❌
- لا تتوقع إدارة مخاطر بمستوى الإنتاج ❌

**تذكّر:** هذه أمثلة تعليمية، وليست أنظمة إنتاج مجرّبة في ظروف حقيقية.

---

## أنماط خاصة بـ Python

### معالجة الاستثناءات
آلية Python لمعالجة أخطاء API.

**استثناءات الاتصال / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"فشل الاتصال: {e}")
except ApiExceptionMT4 as e:
    print(f"خطأ API: {e}")
```

**أخطاء عمليات التداول (طبقة Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"فُتح الأمر: التذكرة {ticket}")
except OrderRejected as e:
    print(f"رُفض الأمر: {e}")
except MT4Error as e:
    print(f"خطأ SDK: {e}")
```

---

### تلميحات الأنواع
الكتابة الثابتة الاختيارية في Python لدعم أفضل في بيئة التطوير.

**تستخدم شيفرة PyMT4 كلها تلميحات الأنواع:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """افتح أمر سوق BUY. تُرجع رقم التذكرة."""
    ...
```

**الفوائد:**

- الإكمال التلقائي في بيئة التطوير
- فحص الأنواع الثابت (mypy)
- اكتشاف الأخطاء قبل وقت التشغيل

---

### 🧱 Enums
ثوابت مسماة لقيم protobuf.

**توجد enums في PyMT4 على وحدات `mt4_term_api_*_pb2` المولَّدة:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# عملية الأمر (تستخدمها order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# وضع فرز السجل
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> على مستوى Sugar نادرًا ما تلمس enums مباشرة — تمرّر `"buy"` / `"sell"`،
> ومسافات النقاط والأسعار، ويربطها SDK بقيم enum الصحيحة.

**التوثيق:** [مرجع استخدام Enums](ENUMS_USAGE_REFERENCE.md)

---

## انظر أيضًا

- **[مرجع API لـ MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - مرجع API بمستوى منخفض
- **[نظرة عامة على MT4Service](../MT4Service/MT4Service.Overview.md)** - واجهة API ذات أنواع
- **[مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - واجهة Sugar بمستوى عالٍ
- **[إدارة بث gRPC](GRPC_STREAM_MANAGEMENT.md)** - دليل اشتراكات البث
- **[مرجع رموز الإرجاع](RETURN_CODES_REFERENCE.md)** - مرجع رموز الإرجاع
- **[دليل User Code Sandbox](USERCODE_SANDBOX_GUIDE.md)** - كيفية كتابة شيفرة مخصّصة
- **[مشروعك الأول](Your_First_Project.md)** - دليل الإعداد والبدء السريع
- **[مرجع استخدام Enums](ENUMS_USAGE_REFERENCE.md)** - جميع enums المتاحة
- **[دليل Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - استكشف أنواع protobuf

---

"تداول بأمان، واكتب شيفرة نظيفة، ولتكن دوالك غير المتزامنة دائمًا في انتظار أنيق."
