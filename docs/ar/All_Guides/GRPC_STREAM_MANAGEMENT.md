# دليل إدارة التدفق والاشتراكات في gRPC

> **دليل كامل** للعمل مع الاشتراكات الفورية في PyMT4

يغطي هذا المستند:

- ✅ **كيفية الاشتراك بشكل صحيح** في تدفقات بيانات السوق
- ✅ **كيفية إيقاف الاشتراكات** دون تسرب الموارد
- ✅ **الأنماط الشائعة** من البسيط إلى المتقدم
- ✅ **المعمارية** وآليات الأمان المدمجة
- ✅ **استكشاف الأخطاء وإصلاحها** وأفضل الممارسات

---

## جدول المحتويات

1. [البدء السريع - اشتراك بسيط](#البدء-السريع-اشتراك-بسيط)
2. [طرق التدفق المتاحة](#طرق-التدفق-المتاحة)
3. [الأنماط الكاملة (بسيط → متقدم)](#الأنماط-الكاملة-بسيط-متقدم)
4. [المشكلة: لماذا تحتاج التدفقات إلى إدارة](#المشكلة-لماذا-تحتاج-التدفقات-إلى-إدارة)
5. [الحلول وأفضل الممارسات](#الحلول-وأفضل-الممارسات)
6. [أمثلة متقدمة مع Enums](#أمثلة-متقدمة-مع-enums)
7. [تدفقات متزامنة متعددة](#تدفقات-متزامنة-متعددة)
8. [المعمارية والسلامة](#ملاحظات-المعمارية)
9. [استكشاف الأخطاء وإصلاحها](#استكشاف-الأخطاء-وإصلاحها-وتسرب-مهام-async)

---

## البدء السريع - اشتراك بسيط {#البدء-السريع-اشتراك-بسيط}

### 1️⃣ أبسط نمط (مهلة تلقائية)

**استخدم asyncio.wait_for** - يتوقف تلقائيًا بعد انتهاء الوقت:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # إعداد الاتصال
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ تدفق لمدة 10 ثوانٍ - يتوقف تلقائيًا!
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: Bid={tick.bid:.5f}, Ask={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("انتهى التدفق")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(main())
```

**متى تستخدمه:** أمثلة سريعة، والاختبار، وجلسات المراقبة القصيرة

---

### 2️⃣ نمط التحكم اليدوي

**للتحكم الكامل** - أنت تقرر متى تتوقف:

```python
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ إنشاء حدث الإلغاء
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"السعر: {tick.bid:.5f}")

    # بدء المراقبة في الخلفية
    monitor_task = asyncio.create_task(monitor_prices())

    # ... نفّذ عملًا آخر ...

    # الإيقاف عند الحاجة
    await asyncio.sleep(5)
    cancel_event.set()  # إشارة للتدفق بالتوقف
    await asyncio.sleep(0.5)  # امنح التدفق وقتًا للتنظيف

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(main())
```

**متى تستخدمه:** المراقبة طويلة الأمد، وخدمات الخلفية، وتطبيقات الإنتاج

---

## طرق التدفق المتاحة {#طرق-التدفق-المتاحة}

### MT4Account (تدفقات المستوى المنخفض)

تعيد جميع طرق التدفق **مولّدات غير متزامنة** تُنتج كائنات البيانات.

| الطريقة | الوصف | القيمة المعادة (مولّد غير متزامن) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | تيكات الأسعار المباشرة للرموز | `OnSymbolTickData` |
| `on_trade()` | أحداث التداول (الأوامر المفتوحة والمحدَّثة والمحذوفة) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | قوائم مباشرة لتذاكر الأوامر المفتوحة والمعلّقة | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | تحديثات الربح والخسارة للأوامر المفتوحة (+ لقطة الحساب) | `OnOpenedOrdersProfitData` |

**جميعها تدعم المعامل `cancellation_event` للإيقاف المنظّم.**

> لدى MT4 أربع طرق تدفق. لا يوجد `on_trade_transaction` /
> `on_position_profit` / تدفق DOM — تلك خاصة بـ MT5 فقط.

**التوثيق:**
- [نظرة عامة على طرق التدفق](../MT4Account/MT4Account.Master.Overview.md)

**الأمثلة:**

- `examples/1_lowlevel/03_streaming_methods.py` - أمثلة التدفق منخفضة المستوى
- `examples/main.py streaming` - يشغّل الأمر نفسه عبر نقطة الدخول الواحدة

---

## الأنماط الكاملة (بسيط → متقدم) {#الأنماط-الكاملة-بسيط-متقدم}

### النمط 1: مثال سريع (5-10 ثوانٍ)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def quick_stream_example():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    try:
        # ✅ مهلة تلقائية - مثالية للاختبار
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"تيك #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(quick_stream_example())
# يتوقف بعد 5 تيكات أو 10 ثوانٍ تلقائيًا ✅
```

---

### النمط 2: تدفق محدود بعدد الأحداث

```python
async def event_limited_streaming():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()
    max_events = 100
    count = 0

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            tick = tick_data.symbol_tick
            print(f"[{count}] {tick.symbol}: {tick.bid:.5f}")

            if count >= max_events:
                print(f"تم بلوغ الحد الأقصى للأحداث ({max_events}) - جارٍ الإيقاف")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # انتظر التنظيف المنظّم
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(event_limited_streaming())
```

---

### النمط 3: إيقاف حسب شرط

```python
async def condition_based_stop():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()

    try:
        # ✅ أوقف عند تحقق شرط محدد
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"السعر: {tick.bid:.5f}")

            # أوقف إذا تجاوز السعر العتبة
            if tick.bid > 1.10000:
                print("تم بلوغ السعر المستهدف!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(condition_based_stop())
```

---

### النمط 4: خدمة خلفية مع تحكم يدوي

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """بدء المراقبة في الخلفية"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """حلقة المراقبة الداخلية"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """معالجة كل تيك"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # منطقك هنا...

    async def stop(self):
        """إيقاف المراقبة بشكل منظّم"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # امنح وقتًا للتنظيف
            await self.task

# الاستخدام:
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    monitor = PriceMonitor(account)
    await monitor.start(["EURUSD", "GBPUSD"])

    print("جارٍ المراقبة... اضغط Ctrl+C للإيقاف")
    await asyncio.sleep(30)  # راقب لمدة 30 ثانية

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(main())
```

---

## المشكلة: لماذا تحتاج التدفقات إلى إدارة {#المشكلة-لماذا-تحتاج-التدفقات-إلى-إدارة}

عند العمل مع تدفق gRPC في PyMT4، فإن فهم دورة حياة التدفق أمر بالغ الأهمية:

**اشتراكات التدفق** (`on_symbol_tick`، `on_trade`، وغيرها) هي **مهام async نشطة مع اتصالات شبكة** تستمر في العمل حتى يتم إيقافها صراحة.

---

## شرح المشكلة {#الحلول-وأفضل-الممارسات}

### ماذا يحدث دون تنظيف سليم

```python
# ❌ سيئ: التدفق يستمر في العمل إلى الأبد
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"تيك: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ مشكلة: التدفق ما زال يعمل في الخلفية!
                   # ❌ مشكلة: اتصال gRPC غير مغلق!

    # ❌ التدفق يستمر في استهلاك الموارد
    # ❌ اتصال الشبكة يبقى مفتوحًا
    # ❌ الذاكرة تتراكم تدريجيًا
```

**النتيجة:**

- مهمة async في الخلفية تستمر في استهلاك الموارد
- طرفية MT4 تستمر في إرسال التحديثات
- **تسرب مهام async** - تتراكم المهام في حلقة الأحداث
- اتصال الشبكة يبقى مفتوحًا
- تدفقات مهجورة متعددة = **تسرب موارد خطير**

---

## الحلول وأفضل الممارسات {#أمثلة-متقدمة-مع-enums}

## الحل 1: استخدم دائمًا cancellation_event ✅ {#تدفقات-متزامنة-متعددة}

### النمط 1: أنشئ cancellation_event مبكرًا

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ حاسم: أنشئ حدث الإلغاء
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ مرّره إلى التدفق
        ):
            tick = tick_data.symbol_tick
            print(f"السعر: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ صحيح: إشارة للتوقف
                break

    finally:
        # ✅ حاسم: امنح التدفق وقتًا للتنظيف
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(proper_cancellation())
```

### النمط 2: مهلة مع asyncio.wait_for

```python
async def timeout_pattern():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async def stream_with_limit():
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                print(f"السعر: {tick_data.symbol_tick.bid:.5f}")

        # ✅ يتوقف تلقائيًا بعد 30 ثانية
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("بلغ التدفق المهلة")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(timeout_pattern())
```

---

## الحل 2: نظّف دائمًا في كتلة finally ✅ {#ملاحظات-المعمارية}

**حاسم:** أغلق القناة دائمًا وانتظر تنظيف التدفق

### ✅ صحيح - تنظيف سليم

```python
async def proper_cleanup():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # عالج البيانات...
            pass

    finally:
        # ✅ حاسم: تسلسل التنظيف السليم
        # الخطوة 1: أشر إلى جميع التدفقات بالتوقف
        cancel_event.set()

        # الخطوة 2: انتظر التنظيف المنظّم (0.5-1.0 ثانية)
        await asyncio.sleep(0.5)

        # الخطوة 3: أغلق قناة gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(proper_cleanup())
```

---

## أخطاء التدفق الشائعة {#استكشاف-الأخطاء-وإصلاحها-وتسرب-مهام-async}

### ❌ الخطأ 1: لا يوجد حدث إلغاء

```python
# ❌ خطأ: لا توجد طريقة لإيقاف التدفق بشكل منظّم
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # إذا أردت الإيقاف - لا يمكنك الإيقاف بشكل منظّم!
```

**الإصلاح:**
```python
# ✅ صحيح: يمكن الإيقاف بشكل منظّم في أي وقت
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # الآن يمكن استدعاء cancel_event.set() للإيقاف
```

---

### ❌ الخطأ 2: الخروج بـ break دون تنظيف

```python
# ❌ خطأ: break لا ينظّف الموارد
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ التدفق ما زال يعمل!

    # ❌ لا يوجد تنظيف - تتسرب الموارد!
```

**الإصلاح:**
```python
# ✅ صحيح: تنظيف سليم في finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            if some_condition:
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ✅ وقت التنظيف
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")
```

---

### ❌ الخطأ 3: عدم إغلاق القناة

```python
# ❌ خطأ: القناة لا تُغلق أبدًا
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # عالج...
        pass

    # ❌ نسيت إغلاق القناة - تسرب الاتصال!
```

**الإصلاح:**
```python
# ✅ صحيح: أغلق دائمًا في finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # عالج...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ حاسم: أغلق دائمًا
```

---

## أمثلة متقدمة مع Enums

### المثال 1: مراقبة أحداث التداول

يُنتج `on_trade` كائن `OnTradeData` مع `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) وحمولة
`event_data` (`OnTadeEventData`) تحمل أربع قوائم: `new_orders`،
`updated_orders`، `removed_orders` و`new_history_orders`. يحمل كل أمر
حقل `type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`، `SUB_OP_SELL`، …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """راقب أحداث التداول وسمِّ عملية الأمر باستخدام enums الخاصة بـ protobuf."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ قيم enum لنوع العملية (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("جارٍ مراقبة أحداث التداول...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[جديد] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[محدَّث] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[محذوف] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(monitor_trade_events())
```

---

### المثال 2: فرز الأوامر المفتوحة حسب الربح

يُنتج `on_opened_orders_profit` كائن `OnOpenedOrdersProfitData`؛ توجد الأوامر المحدَّثة
في `opened_orders_with_profit_updated`، ويعرض كل عنصر `ticket` و`symbol` و
`order_profit` و`lots` و`type` وغيرها.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """راقب الربح والخسارة للأوامر المفتوحة وافرز حسب الربح."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("جارٍ مراقبة الأوامر المفتوحة (مرتبة حسب الربح)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ اجمع جميع الأوامر المحدَّثة
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ افرز حسب الربح (تنازليًا - الرابحون أولًا)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[تحديث] إجمالي الأوامر المفتوحة: {len(orders_sorted)}")
            print(f"{'الرمز':<10} {'التذكرة':<10} {'الربح':<12} {'الحالة':<10}")
            print("-" * 60)

            # ✅ اعرض أفضل 5 رابحين وأفضل 5 خاسرين
            for o in orders_sorted[:5]:  # أفضل 5 رابحين
                status = "✅ ربح" if o.order_profit > 0 else "❌ خسارة"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... تم حذف الأوامر الوسطى ...")

            for o in orders_sorted[-5:]:  # أفضل 5 خاسرين
                status = "✅ ربح" if o.order_profit > 0 else "❌ خسارة"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ احسب الإحصاءات
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"إجمالي الربح والخسارة: {total_profit:+.2f} | الرابحون: {winners} | الخاسرون: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### المثال 3: تصفية الأوامر المعلّقة حسب نوع العملية

تحمل أوامر MT4 **نوع** العملية (`SUB_ORDER_OPERATION_TYPE`)، وليس *حالة* أمر
بأسلوب MT5. استخدم قيم `SUB_OP_*LIMIT` / `SUB_OP_*STOP` لاختيار الأوامر
المعلّقة، واقرأ `updated_orders` (لكل منها `previous` / `current`) لتغييرات SL/TP.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """راقب أحداث التداول واختر الأوامر المعلّقة (limit/stop)."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ قيم enum لنوع العملية المعلّقة
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("جارٍ مراقبة الأوامر المعلّقة...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ الأوامر الجديدة - احتفظ بالمعلّقة فقط
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[معلّق جديد] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ الأوامر المحدَّثة - أبلغ عن تغييرات SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[معدَّل] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ الأوامر المحذوفة (نُفِّذت أو أُلغيت)
            for order in event.removed_orders:
                print(f"[محذوف] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(filter_pending_orders())
```

---

### المثال 4: تجميع تيكات رموز متعددة مع الفرز

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    جمّع التيكات من رموز متعددة وافرز حسب الفارق السعري.
    يعرض معالجة بيانات متقدمة مع رموز متعددة.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ تتبّع أحدث تيك لكل رمز
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"جارٍ مراقبة {len(symbols)} رموز، والفرز حسب الفارق السعري...")
        print("-" * 80)

        update_interval = 5  # اطبع النتائج المرتبة كل 5 تيكات
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ حدّث أحدث تيك للرمز
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ كل N تيكات، اعرض ملخصًا مرتبًا
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] ملخص التيكات (مرتب حسب الفارق السعري):")
                print("-" * 80)
                print(f"{'الترتيب':<6} {'الرمز':<10} {'Bid':<12} {'Ask':<12} {'الفارق':<10} {'التيكات':<8}")
                print("-" * 80)

                # ✅ احسب الفوارق السعرية وافرز
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # افرز حسب الفارق السعري (تصاعديًا - الأضيق أولًا)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ اعرض النتائج المرتبة
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # لأزواج الأربع خانات
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"إجمالي التيكات المستلمة: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## تدفقات متزامنة متعددة

### مثال: تشغيل تدفقات متعددة في الوقت نفسه

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    شغّل طرق تدفق متعددة بشكل متزامن.
    يعرض الإدارة السليمة لتدفقات متعددة.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ حدث إلغاء واحد لجميع التدفقات
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """راقب بيانات التيك"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[تيك] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[خطأ التيك] {e}")

    async def stream_trades():
        """راقب أحداث التداول"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[تداول] تم استلام حدث: {trade_data.type}")
        except Exception as e:
            print(f"[خطأ التداول] {e}")

    async def stream_profits():
        """راقب أرباح الأوامر المفتوحة"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[ربح] تم تحديث {total_orders} أوامر")
        except Exception as e:
            print(f"[خطأ الربح] {e}")

    async def auto_stop(duration: float):
        """إيقاف تلقائي بعد المدة"""
        await asyncio.sleep(duration)
        print(f"\n[إيقاف] إيقاف تلقائي بعد {duration} ثانية...")
        cancel_event.set()

    try:
        print("جارٍ بدء تدفقات متزامنة متعددة...")
        print("-" * 60)

        # ✅ شغّل جميع التدفقات بشكل متزامن
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # أوقف الجميع بعد 30 ثانية
        )

    finally:
        # ✅ تأكد من تعيين حدث الإلغاء
        cancel_event.set()

        # ✅ انتظر تنظيف جميع التدفقات
        await asyncio.sleep(0.5)

        # ✅ أغلق القناة
        try:
            await account.channel.close()
            print("[تم] أُوقفت جميع التدفقات بشكل منظّم")
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## ملاحظات المعمارية

### كيف يعمل تدفق Python في MT4Account

**🔑 فهم حاسم:**

**جميع طرق التدفق** (`on_symbol_tick`، `on_trade`، `on_opened_orders_tickets`، `on_opened_orders_profit`) تستخدم داخليًا **الآلية المخفية نفسها**: `execute_stream_with_reconnect`.

لهذا السبب:
- ينطبق سلوك حلقة while على **جميع** عمليات التدفق
- آلية `cancellation_event` مطلوبة لـ **جميع** طرق التدفق
- قواعد تنظيف الموارد **متطابقة** لجميع عمليات التدفق

**لا يرى المستخدمون هذا مباشرة** - عندما تستدعي `account.on_symbol_tick()`، فإنها تستدعي داخليًا `execute_stream_with_reconnect` التي تحتوي على حلقة إعادة الاتصال اللانهائية.

**تدفق البيانات:**

```
شيفرة المستخدم (حلقة async for)
    ↓
مولّد غير متزامن (يُنتج البيانات)
    ↓
execute_stream_with_reconnect (مهمة async في الخلفية)
    ↓
gRPC ClientStream
    ↓
الشبكة (إلى طرفية MT4)
```

**انتشار الإلغاء:**
```
شيفرة المستخدم → cancellation_event → مولّد غير متزامن → استدعاء gRPC → الشبكة
```

**عندما تعيّن cancellation_event:**

1. يستدعي المستخدم `cancel_event.set()` في شيفرته
2. تتحقق حلقة while من الشرط في التكرار التالي:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # بعد .set() → كلا الشرطين False → الحلقة تتوقف
   ```
3. ينتهي التكرار الحالي (تُنتج async for آخر البيانات)
4. تُنفَّذ كتلة `finally` → يغلق `stream.cancel()` تدفق gRPC ✅
5. تنكسر الحلقة (لا تُنشأ تدفقات جديدة)
6. يُغلق اتصال الشبكة
7. تُحرَّر الموارد ✅

**رؤية أساسية:** تتحقق حلقة while من `cancellation_event.is_set()` **في كل تكرار**. استدعاء `.set()` يجعل الحلقة تخرج بعد انتهاء التدفق الحالي.

### آلية التنظيف في MT4Account

⚠️ **مهم:** هذه الآلية **داخلية لجميع طرق التدفق**. عندما تستدعي أي طريقة تدفق (`on_symbol_tick`، `on_trade`، وغيرها)، فأنت في الواقع تستخدم `execute_stream_with_reconnect` خلف الكواليس.

تملك الطريقة `execute_stream_with_reconnect` منطق إعادة اتصال مدمجًا مع تنظيف تلقائي للتدفق:

```python
# في MT4Account (البنية الحقيقية)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ حاسم: حلقة إعادة اتصال لانهائية
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # أنتج البيانات للمستخدم
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # خطأ شبكة → حاول إعادة الاتصال
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ يغلق دائمًا تدفق gRPC الحالي

        # منطق إعادة الاتصال
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ تستمر الحلقة → تنشئ تدفقًا جديدًا
        else:
            break  # الخروج هنا فقط
```

**ماذا يعني هذا:**

✅ **ما تفعله:**
- تغلق تدفق gRPC الحالي تلقائيًا (في كتلة `finally`)
- تتعامل مع أخطاء الشبكة بإعادة اتصال تلقائية
- تنظّف الموارد لكل تدفق على حدة

⚠️ **ما لا تفعله:**
- **إيقاف حلقة إعادة الاتصال** دون `cancellation_event`
- **منع إنشاء تدفقات جديدة**

**فهم حاسم:**

```python
# ❌ دون cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # لا يوجد cancellation_event!
    if count >= 10:
        break  # يخرج المستخدم → يُغلق التدفق الحالي ✅
                # لكن حلقة while تستمر → تنشئ تدفقًا جديدًا ❌
                # → تسرب: التدفق اليتيم يستمر في العمل

# ✅ مع cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # يوقف حلقة while ✅
        break               # يُغلق التدفق الحالي ✅
                            # → نظيف: لا تُنشأ تدفقات جديدة
```

**الخلاصة:**
- ✅ `stream.cancel()` ينظّف التدفق **الحالي**
- ❌ **فقط** `cancellation_event.set()` يوقف **حلقة while لإعادة الاتصال**
- 🔑 **كيف يعمل**: `while cancellation_event is None or not cancellation_event.is_set()` يتحقق في كل تكرار
- 🔴 **دون cancellation_event** → شرط while دائمًا True → الحلقة تعمل إلى الأبد → **تسرب**
- 🔴 **مع cancellation_event دون .set()** → شرط while يبقى True → الحلقة تعمل إلى الأبد → **تسرب**
- ✅ **مع cancellation_event.set()** → شرط while يصبح False → الحلقة تتوقف → **نظيف**
- ✅ **يجب إغلاق القناة** لتحرير اتصال gRPC

---

## التوصيات

### ✅ افعل:

1. **استخدم دائمًا `cancellation_event`** مع طرق التدفق
2. **استدعِ دائمًا `cancel_event.set()`** قبل الخروج
3. **استخدم دائمًا كتل `try/finally`** للتنظيف
4. **انتظر دائمًا 0.5-1.0 ثانية** بعد تعيين cancellation_event
5. **أغلق القناة دائمًا** في كتلة finally: `await account.channel.close()`
6. **استخدم `asyncio.wait_for()`** للمهلات التلقائية
7. **استخدم `asyncio.gather()`** لتشغيل تدفقات متعددة بشكل متزامن

### ❌ لا تفعل:

1. **لا تبدأ التدفق أبدًا دون cancellation_event**
2. **لا تخرج من الحلقة أبدًا دون تعيين cancellation_event**
3. **لا تنسَ أبدًا كتلة finally** مع شيفرة التنظيف
4. **لا تتخطَّ أبدًا فترة الانتظار** بعد الإلغاء
5. **لا تترك القناة مفتوحة أبدًا** بعد التدفق
6. **لا تتجاهل أبدًا الاستثناءات** الصادرة من التدفقات

---

## استكشاف الأخطاء وإصلاحها وتسرب مهام async

### التحقق من تسرب المهام

```python
import asyncio

async def check_task_leaks():
    # قبل التدفق
    before = len(asyncio.all_tasks())
    print(f"المهام قبل: {before}")

    # شيفرة التدفق هنا...
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        count = 0
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            if count >= 5:
                break

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  تحذير قطع الاتصال: {e}")

    # بعد التدفق (انتظر قليلًا للتنظيف)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"المهام بعد: {after}")
    print(f"المهام المتسربة: {after - before}")
    # يجب أن تكون 0-1 إذا تم التنظيف بشكل صحيح

asyncio.run(check_task_leaks())
```

### تصحيح المهام المعلّقة

```python
import asyncio

async def debug_pending_tasks():
    # احصل على جميع المهام
    tasks = asyncio.all_tasks()

    print(f"إجمالي المهام المعلّقة: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"المهمة {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  منتهية: {task.done()}")
        if not task.done():
            print(f"  ⚠️  ما زالت تعمل!")
        print()
```

### أنماط التسرب الشائعة

1. **عدم استخدام cancellation_event:**
   ```python
   # ❌ تسرب: التدفق لا يتوقف أبدًا
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # نسيت معامل cancellation_event
       pass
   ```

2. **عدم تعيين cancellation_event:**
   ```python
   # ❌ تسرب: التدفق يستمر في العمل بعد break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # نسيت cancel_event.set()
   ```

3. **عدم إغلاق القناة:**
   ```python
   # ❌ تسرب: الاتصال يبقى مفتوحًا
   cancel_event.set()
   await asyncio.sleep(0.5)
   # نسيت await account.channel.close()
   ```

---

## انظر أيضًا

* **[نظرة عامة على طرق التدفق](../MT4Account/MT4Account.Master.Overview.md)** - توثيق كامل لطرق التدفق
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - مرجع تدفق التيك
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - مرجع أحداث التداول
* **[توثيق Python asyncio](https://docs.python.org/3/library/asyncio.html)** - دليل asyncio الرسمي
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - دليل gRPC Python الرسمي

---

**تذكّر:** التدفقات أدوات قوية لبيانات السوق المباشرة، لكنها تتطلب إدارة سليمة لدورة الحياة. أتقن cancellation_event، ونظّف دائمًا في كتل finally، وستكون شيفرة التدفق لديك متينة وخالية من التسرب. تدفقًا سعيدًا! 🚀
