# راهنمای مدیریت جریان‌سازی و اشتراک gRPC

> **راهنمای کامل** کار با اشتراک‌های بلادرنگ در PyMT4

این سند شامل موارد زیر است:

- ✅ **نحوه اشتراک درست** در جریان‌های داده بازار
- ✅ **نحوه توقف اشتراک‌ها** بدون نشت منابع
- ✅ **الگوهای رایج** از ساده تا پیشرفته
- ✅ **معماری** و سازوکارهای ایمنی داخلی
- ✅ **عیب‌یابی** و بهترین شیوه‌ها

---

## فهرست مطالب

1. [شروع سریع - اشتراک ساده](#شروع-سریع-اشتراک-ساده)
2. [روش‌های جریان‌سازی موجود](#روشهای-جریانسازی-موجود)
3. [الگوهای کامل (ساده → پیشرفته)](#الگوهای-کامل-ساده-پیشرفته)
4. [مشکل: چرا جریان‌ها به مدیریت نیاز دارند](#مشکل-چرا-جریانها-به-مدیریت-نیاز-دارند)
5. [راه‌حل‌ها و بهترین شیوه‌ها](#راهحلها-و-بهترین-شیوهها)
6. [نمونه‌های پیشرفته با Enum](#نمونههای-پیشرفته-با-enum)
7. [چند جریان همزمان](#چند-جریان-همزمان)
8. [معماری و ایمنی](#یادداشتهای-معماری)
9. [عیب‌یابی](#عیبیابی-و-نشت-وظایف-ناهمگام)

---

## شروع سریع - اشتراک ساده {#شروع-سریع-اشتراک-ساده}

### 1️⃣ ساده‌ترین الگو (مهلت خودکار)

**از asyncio.wait_for استفاده کنید** - پس از پایان زمان به‌طور خودکار متوقف می‌شود:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # برقراری اتصال
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ جریان به مدت ۱۰ ثانیه - به‌طور خودکار متوقف می‌شود!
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
        print("جریان پایان یافت")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(main())
```

**زمان استفاده:** نمونه‌های سریع، آزمایش، نشست‌های کوتاه پایش

---

### 2️⃣ الگوی کنترل دستی

**برای کنترل کامل** - شما تصمیم می‌گیرید چه زمانی متوقف شود:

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

    # ✅ ایجاد رویداد لغو
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"قیمت: {tick.bid:.5f}")

    # شروع پایش در پس‌زمینه
    monitor_task = asyncio.create_task(monitor_prices())

    # ... انجام کارهای دیگر ...

    # توقف در زمان لازم
    await asyncio.sleep(5)
    cancel_event.set()  # علامت توقف به جریان
    await asyncio.sleep(0.5)  # فرصت پاک‌سازی به جریان بدهید

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(main())
```

**زمان استفاده:** پایش بلندمدت، سرویس‌های پس‌زمینه، برنامه‌های تولیدی

---

## روش‌های جریان‌سازی موجود {#روشهای-جریانسازی-موجود}

### MT4Account (جریان‌های سطح پایین)

همه روش‌های جریان‌سازی **مولدهای ناهمگام** برمی‌گردانند که اشیای داده را yield می‌کنند.

| روش | توضیح | مقدار بازگشتی (مولد ناهمگام) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | تیک‌های قیمت بلادرنگ برای نمادها | `OnSymbolTickData` |
| `on_trade()` | رویدادهای معامله (سفارش‌های بازشده، به‌روزشده، حذف‌شده) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | فهرست زنده تیکت سفارش‌های باز و معلق | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | به‌روزرسانی سود و زیان سفارش‌های باز (+ تصویر لحظه‌ای حساب) | `OnOpenedOrdersProfitData` |

**همه از پارامتر `cancellation_event` برای توقف آرام پشتیبانی می‌کنند.**

> MT4 چهار روش جریان‌سازی دارد. جریان `on_trade_transaction` /
> `on_position_profit` / DOM وجود ندارد — این‌ها فقط مخصوص MT5 هستند.

**مستندات:**
- [نمای کلی روش‌های جریان‌سازی](../MT4Account/MT4Account.Master.Overview.md)

**نمونه‌ها:**

- `examples/1_lowlevel/03_streaming_methods.py` - نمونه‌های جریان‌سازی سطح پایین
- `examples/main.py streaming` - همان نمونه‌ها را از طریق نقطه ورود واحد اجرا می‌کند

---

## الگوهای کامل (ساده → پیشرفته) {#الگوهای-کامل-ساده-پیشرفته}

### الگوی ۱: نمونه سریع (۵ تا ۱۰ ثانیه)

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
        # ✅ مهلت خودکار - مناسب برای آزمایش
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"تیک #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(quick_stream_example())
# پس از ۵ تیک یا ۱۰ ثانیه به‌طور خودکار متوقف می‌شود ✅
```

---

### الگوی ۲: جریان‌سازی محدود به تعداد رویداد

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
                print(f"به حداکثر رویداد ({max_events}) رسید - در حال توقف")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # انتظار برای پاک‌سازی آرام
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(event_limited_streaming())
```

---

### الگوی ۳: توقف بر اساس شرط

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
        # ✅ توقف وقتی شرط مشخص برقرار شود
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"قیمت: {tick.bid:.5f}")

            # توقف اگر قیمت از آستانه عبور کند
            if tick.bid > 1.10000:
                print("قیمت هدف رسید!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(condition_based_stop())
```

---

### الگوی ۴: سرویس پس‌زمینه با کنترل دستی

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """شروع پایش در پس‌زمینه"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """حلقه داخلی پایش"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """پردازش هر تیک"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # منطق شما اینجا...

    async def stop(self):
        """توقف آرام پایش"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # فرصت پاک‌سازی
            await self.task

# کاربرد:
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

    print("در حال پایش... برای توقف Ctrl+C را فشار دهید")
    await asyncio.sleep(30)  # پایش به مدت ۳۰ ثانیه

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(main())
```

---

## مشکل: چرا جریان‌ها به مدیریت نیاز دارند {#مشکل-چرا-جریانها-به-مدیریت-نیاز-دارند}

هنگام کار با جریان‌سازی gRPC در PyMT4، درک چرخه عمر جریان حیاتی است:

**اشتراک‌های جریان** (`on_symbol_tick`، `on_trade` و غیره) **وظایف ناهمگام فعال با اتصال شبکه** هستند که تا توقف صریح به اجرا ادامه می‌دهند.

---

## توضیح مشکل {#راهحلها-و-بهترین-شیوهها}

### بدون پاک‌سازی درست چه رخ می‌دهد

```python
# ❌ بد: جریان برای همیشه به اجرا ادامه می‌دهد
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"تیک: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ مشکل: جریان هنوز در پس‌زمینه در حال اجراست!
                   # ❌ مشکل: اتصال gRPC بسته نشده است!

    # ❌ جریان همچنان منابع مصرف می‌کند
    # ❌ اتصال شبکه باز می‌ماند
    # ❌ حافظه به‌تدریج انباشته می‌شود
```

**نتیجه:**

- وظیفه ناهمگام پس‌زمینه همچنان منابع مصرف می‌کند
- ترمینال MT4 همچنان به‌روزرسانی می‌فرستد
- **نشت وظیفه ناهمگام** - وظایف در حلقه رویداد انباشته می‌شوند
- اتصال شبکه باز می‌ماند
- چند جریان رهاشده = **نشت جدی منابع**

---

## راه‌حل‌ها و بهترین شیوه‌ها {#نمونههای-پیشرفته-با-enum}

## راه‌حل ۱: همیشه از cancellation_event استفاده کنید ✅ {#چند-جریان-همزمان}

### الگو ۱: cancellation_event را زود ایجاد کنید

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ حیاتی: ایجاد رویداد لغو
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ به جریان بدهید
        ):
            tick = tick_data.symbol_tick
            print(f"قیمت: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ درست: علامت توقف
                break

    finally:
        # ✅ حیاتی: فرصت پاک‌سازی به جریان بدهید
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(proper_cancellation())
```

### الگو ۲: مهلت زمانی با asyncio.wait_for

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
                print(f"قیمت: {tick_data.symbol_tick.bid:.5f}")

        # ✅ پس از ۳۰ ثانیه به‌طور خودکار متوقف می‌شود
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("جریان به مهلت زمانی رسید")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(timeout_pattern())
```

---

## راه‌حل ۲: همیشه در بلوک finally پاک‌سازی کنید ✅ {#یادداشتهای-معماری}

**حیاتی:** همیشه کانال را ببندید و منتظر پاک‌سازی جریان بمانید

### ✅ درست - پاک‌سازی مناسب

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
            # پردازش داده...
            pass

    finally:
        # ✅ حیاتی: ترتیب درست پاک‌سازی
        # گام ۱: به همه جریان‌ها علامت توقف بدهید
        cancel_event.set()

        # گام ۲: انتظار برای پاک‌سازی آرام (۰٫۵ تا ۱٫۰ ثانیه)
        await asyncio.sleep(0.5)

        # گام ۳: بستن کانال gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(proper_cleanup())
```

---

## اشتباه‌های رایج جریان‌سازی {#عیبیابی-و-نشت-وظایف-ناهمگام}

### ❌ اشتباه ۱: نبود رویداد لغو

```python
# ❌ نادرست: راهی برای توقف آرام جریان نیست
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # اگر بخواهید متوقف کنید - نمی‌توانید آرام متوقف کنید!
```

**اصلاح:**
```python
# ✅ درست: می‌توان هر زمان آرام متوقف کرد
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # اکنون می‌توان cancel_event.set() را برای توقف فراخوانی کرد
```

---

### ❌ اشتباه ۲: break بدون پاک‌سازی

```python
# ❌ نادرست: break منابع را پاک‌سازی نمی‌کند
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ جریان هنوز در حال اجراست!

    # ❌ بدون پاک‌سازی - منابع نشت می‌کنند!
```

**اصلاح:**
```python
# ✅ درست: پاک‌سازی مناسب در finally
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
        await asyncio.sleep(0.5)  # ✅ زمان پاک‌سازی
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")
```

---

### ❌ اشتباه ۳: بستن نشدن کانال

```python
# ❌ نادرست: کانال هرگز بسته نمی‌شود
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # پردازش...
        pass

    # ❌ فراموش شد کانال بسته شود - نشت اتصال!
```

**اصلاح:**
```python
# ✅ درست: همیشه در finally ببندید
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # پردازش...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ حیاتی: همیشه ببندید
```

---

## نمونه‌های پیشرفته با Enum

### نمونه ۱: پایش رویدادهای معامله

`on_trade` مقدار `OnTradeData` را با `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) و محموله
`event_data` (`OnTadeEventData`) yield می‌کند که چهار فهرست دارد: `new_orders`،
`updated_orders`، `removed_orders` و `new_history_orders`. هر سفارش فیلد
`type` را دارد (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`، `SUB_OP_SELL`، …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """پایش رویدادهای معامله و برچسب‌گذاری عملیات سفارش با enumهای protobuf."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ مقادیر enum نوع عملیات (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("در حال پایش رویدادهای معامله...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "خرید" if o.type == BUY else ("فروش" if o.type == SELL else str(o.type))
                print(f"[جدید] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[به‌روزشده] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[حذف‌شده] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(monitor_trade_events())
```

---

### نمونه ۲: مرتب‌سازی سفارش‌های باز بر اساس سود

`on_opened_orders_profit` مقدار `OnOpenedOrdersProfitData` را yield می‌کند؛ سفارش‌های به‌روزشده
در `opened_orders_with_profit_updated` هستند و هر مورد `ticket`، `symbol`،
`order_profit`، `lots`، `type` و غیره را در اختیار می‌گذارد.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """پایش سود و زیان سفارش‌های باز و مرتب‌سازی بر اساس سود."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("در حال پایش سفارش‌های باز (مرتب‌شده بر اساس سود)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ جمع‌آوری همه سفارش‌های به‌روزشده
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ مرتب‌سازی بر اساس سود (نزولی - برنده‌ها اول)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[به‌روزرسانی] مجموع سفارش‌های باز: {len(orders_sorted)}")
            print(f"{'نماد':<10} {'تیکت':<10} {'سود':<12} {'وضعیت':<10}")
            print("-" * 60)

            # ✅ نمایش ۵ برنده برتر و ۵ بازنده برتر
            for o in orders_sorted[:5]:  # ۵ برنده برتر
                status = "✅ سود" if o.order_profit > 0 else "❌ زیان"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... سفارش‌های میانی حذف شدند ...")

            for o in orders_sorted[-5:]:  # ۵ بازنده برتر
                status = "✅ سود" if o.order_profit > 0 else "❌ زیان"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ محاسبه آمار
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"مجموع سود و زیان: {total_profit:+.2f} | برنده‌ها: {winners} | بازنده‌ها: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### نمونه ۳: فیلتر سفارش‌های معلق بر اساس نوع عملیات

سفارش‌های MT4 یک **نوع** عملیات (`SUB_ORDER_OPERATION_TYPE`) دارند، نه *وضعیت* سفارش به سبک MT5.
از مقادیر `SUB_OP_*LIMIT` / `SUB_OP_*STOP` برای جدا کردن سفارش‌های معلق استفاده کنید
و برای تغییرات SL/TP مقدار `updated_orders` را بخوانید (هر کدام `previous` / `current` دارد).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """پایش رویدادهای معامله و جدا کردن سفارش‌های معلق (limit/stop)."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ مقادیر enum نوع عملیات معلق
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "خرید LIMIT",
        OP.SUB_OP_SELLLIMIT: "فروش LIMIT",
        OP.SUB_OP_BUYSTOP:   "خرید STOP",
        OP.SUB_OP_SELLSTOP:  "فروش STOP",
    }

    try:
        print("در حال پایش سفارش‌های معلق...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ سفارش‌های جدید - فقط موارد معلق را نگه دارید
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[معلق جدید] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ سفارش‌های به‌روزشده - گزارش تغییرات SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[تغییریافته] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ سفارش‌های حذف‌شده (پر شده یا لغو شده)
            for order in event.removed_orders:
                print(f"[حذف‌شده] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(filter_pending_orders())
```

---

### نمونه ۴: تجمیع تیک چند نماد همراه با مرتب‌سازی

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    تجمیع تیک‌ها از چند نماد و مرتب‌سازی بر اساس اسپرد.
    پردازش پیشرفته داده با چند نماد را نشان می‌دهد.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ پیگیری آخرین تیک برای هر نماد
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"پایش {len(symbols)} نماد، مرتب‌سازی بر اساس اسپرد...")
        print("-" * 80)

        update_interval = 5  # چاپ نتایج مرتب‌شده هر ۵ تیک
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ به‌روزرسانی آخرین تیک نماد
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ هر N تیک، خلاصه مرتب‌شده را نشان بده
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] خلاصه تیک (مرتب‌شده بر اساس اسپرد):")
                print("-" * 80)
                print(f"{'رتبه':<6} {'نماد':<10} {'Bid':<12} {'Ask':<12} {'اسپرد':<10} {'تیک‌ها':<8}")
                print("-" * 80)

                # ✅ محاسبه اسپردها و مرتب‌سازی
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # مرتب‌سازی بر اساس اسپرد (صعودی - تنگ‌ترین اول)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ نمایش نتایج مرتب‌شده
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # برای جفت‌های ۴ رقمی
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"مجموع تیک‌های دریافت‌شده: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## چند جریان همزمان

### نمونه: اجرای همزمان چند جریان

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    اجرای همزمان چند روش جریان‌سازی.
    مدیریت درست چند جریان را نشان می‌دهد.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ یک رویداد لغو برای همه جریان‌ها
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """پایش داده تیک"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[تیک] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[خطای تیک] {e}")

    async def stream_trades():
        """پایش رویدادهای معامله"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[معامله] رویداد دریافت شد: {trade_data.type}")
        except Exception as e:
            print(f"[خطای معامله] {e}")

    async def stream_profits():
        """پایش سود سفارش‌های باز"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[سود] {total_orders} سفارش به‌روز شد")
        except Exception as e:
            print(f"[خطای سود] {e}")

    async def auto_stop(duration: float):
        """توقف خودکار پس از مدت"""
        await asyncio.sleep(duration)
        print(f"\n[توقف] توقف خودکار پس از {duration} ثانیه...")
        cancel_event.set()

    try:
        print("شروع چند جریان همزمان...")
        print("-" * 60)

        # ✅ اجرای همه جریان‌ها به‌صورت همزمان
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # توقف همه پس از ۳۰ ثانیه
        )

    finally:
        # ✅ اطمینان از تنظیم رویداد لغو
        cancel_event.set()

        # ✅ انتظار برای پاک‌سازی همه جریان‌ها
        await asyncio.sleep(0.5)

        # ✅ بستن کانال
        try:
            await account.channel.close()
            print("[انجام شد] همه جریان‌ها به‌آرامی متوقف شدند")
        except Exception as e:
            print(f"⚠️  هشدار قطع اتصال: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## یادداشت‌های معماری

### جریان‌سازی پایتون در MT4Account چگونه کار می‌کند

**🔑 درک حیاتی:**

**همه روش‌های جریان‌سازی** (`on_symbol_tick`، `on_trade`، `on_opened_orders_tickets`، `on_opened_orders_profit`) در داخل از **همان سازوکار پنهان** استفاده می‌کنند: `execute_stream_with_reconnect`.

به همین دلیل:
- رفتار حلقه while برای **همه** عملیات جریان‌سازی اعمال می‌شود
- سازوکار `cancellation_event` برای **همه** روش‌های جریان‌سازی لازم است
- قواعد پاک‌سازی منابع برای همه عملیات جریان‌سازی **یکسان** است

**کاربران این را مستقیم نمی‌بینند** - وقتی `account.on_symbol_tick()` را فراخوانی می‌کنید، در داخل `execute_stream_with_reconnect` فراخوانی می‌شود که حلقه اتصال مجدد بی‌پایان را دارد.

**جریان داده:**

```
کد کاربر (حلقه async for)
    ↓
مولد ناهمگام (داده را yield می‌کند)
    ↓
execute_stream_with_reconnect (وظیفه ناهمگام پس‌زمینه)
    ↓
gRPC ClientStream
    ↓
شبکه (به ترمینال MT4)
```

**انتشار لغو:**
```
کد کاربر → cancellation_event → مولد ناهمگام → فراخوانی gRPC → شبکه
```

**وقتی cancellation_event را تنظیم می‌کنید:**

1. کاربر در کد خود `cancel_event.set()` را فراخوانی می‌کند
2. حلقه while در تکرار بعدی شرط را بررسی می‌کند:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # پس از .set() → هر دو شرط False → حلقه متوقف می‌شود
   ```
3. تکرار جاری تمام می‌شود (async for آخرین داده را yield می‌کند)
4. بلوک `finally` اجرا می‌شود → `stream.cancel()` جریان gRPC را می‌بندد ✅
5. حلقه خارج می‌شود (جریان جدیدی ساخته نمی‌شود)
6. اتصال شبکه بسته می‌شود
7. منابع آزاد می‌شوند ✅

**نکته کلیدی:** حلقه while در **هر تکرار** مقدار `cancellation_event.is_set()` را بررسی می‌کند. فراخوانی `.set()` باعث می‌شود حلقه پس از پایان جریان جاری خارج شود.

### سازوکار پاک‌سازی MT4Account

⚠️ **مهم:** این سازوکار **داخلی همه روش‌های جریان‌سازی** است. وقتی هر روش جریان‌سازی (`on_symbol_tick`، `on_trade` و غیره) را فراخوانی می‌کنید، در پشت صحنه در واقع از `execute_stream_with_reconnect` استفاده می‌کنید.

روش `execute_stream_with_reconnect` منطق اتصال مجدد داخلی همراه با پاک‌سازی خودکار جریان دارد:

```python
# در MT4Account (ساختار واقعی)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ حیاتی: حلقه اتصال مجدد بی‌پایان
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # تحویل داده به کاربر
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # خطای شبکه → تلاش برای اتصال مجدد
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ همیشه جریان gRPC جاری را می‌بندد

        # منطق اتصال مجدد
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ حلقه ادامه می‌یابد → جریان جدید می‌سازد
        else:
            break  # فقط اینجا خارج شوید
```

**معنای این موضوع:**

✅ **کاری که انجام می‌دهد:**
- جریان gRPC جاری را به‌طور خودکار می‌بندد (در بلوک `finally`)
- خطاهای شبکه را با اتصال مجدد خودکار مدیریت می‌کند
- منابع هر جریان جداگانه را پاک‌سازی می‌کند

⚠️ **کاری که انجام نمی‌دهد:**
- **توقف حلقه اتصال مجدد** بدون `cancellation_event`
- **جلوگیری از ساخته شدن جریان‌های جدید**

**درک حیاتی:**

```python
# ❌ بدون cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # بدون cancellation_event!
    if count >= 10:
        break  # کاربر خارج می‌شود → جریان جاری بسته می‌شود ✅
                # اما حلقه while ادامه می‌یابد → جریان جدید می‌سازد ❌
                # → نشت: جریان یتیم به اجرا ادامه می‌دهد

# ✅ با cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # حلقه while را متوقف می‌کند ✅
        break               # جریان جاری بسته می‌شود ✅
                            # → پاک: جریان جدیدی ساخته نمی‌شود
```

**جمع‌بندی:**
- ✅ `stream.cancel()` جریان **جاری** را پاک‌سازی می‌کند
- ❌ **فقط** `cancellation_event.set()` حلقه **while اتصال مجدد** را متوقف می‌کند
- 🔑 **نحوه کار**: `while cancellation_event is None or not cancellation_event.is_set()` در هر تکرار بررسی می‌شود
- 🔴 **بدون cancellation_event** → شرط while همیشه True است → حلقه برای همیشه اجرا می‌شود → **نشت**
- 🔴 **با cancellation_event اما بدون .set()** → شرط while True می‌ماند → حلقه برای همیشه اجرا می‌شود → **نشت**
- ✅ **با cancellation_event.set()** → شرط while برابر False می‌شود → حلقه متوقف می‌شود → **پاک**
- ✅ **باید کانال را ببندید** تا اتصال gRPC آزاد شود

---

## توصیه‌ها

### ✅ انجام دهید:

1. **همیشه از `cancellation_event`** با روش‌های جریان‌سازی استفاده کنید
2. **همیشه `cancel_event.set()` را** پیش از خروج فراخوانی کنید
3. **همیشه از بلوک‌های `try/finally`** برای پاک‌سازی استفاده کنید
4. **همیشه ۰٫۵ تا ۱٫۰ ثانیه** پس از تنظیم cancellation_event صبر کنید
5. **همیشه کانال را** در بلوک finally ببندید: `await account.channel.close()`
6. **از `asyncio.wait_for()`** برای مهلت‌های خودکار استفاده کنید
7. **از `asyncio.gather()`** برای اجرای همزمان چند جریان استفاده کنید

### ❌ انجام ندهید:

1. **هرگز جریان‌سازی را بدون cancellation_event شروع نکنید**
2. **هرگز بدون تنظیم cancellation_event از حلقه خارج نشوید**
3. **هرگز بلوک finally** را با کد پاک‌سازی فراموش نکنید
4. **هرگز دوره انتظار** پس از لغو را رد نکنید
5. **هرگز کانال را** پس از جریان‌سازی باز نگذارید
6. **هرگز استثناهای** جریان‌ها را نادیده نگیرید

---

## عیب‌یابی و نشت وظایف ناهمگام

### بررسی نشت وظایف

```python
import asyncio

async def check_task_leaks():
    # پیش از جریان‌سازی
    before = len(asyncio.all_tasks())
    print(f"وظایف پیش از اجرا: {before}")

    # کد جریان‌سازی شما اینجا...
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
            print(f"⚠️  هشدار قطع اتصال: {e}")

    # پس از جریان‌سازی (کمی برای پاک‌سازی صبر کنید)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"وظایف پس از اجرا: {after}")
    print(f"وظایف نشت‌کرده: {after - before}")
    # اگر پاک‌سازی درست انجام شده باشد باید ۰ تا ۱ باشد

asyncio.run(check_task_leaks())
```

### اشکال‌زدایی وظایف در انتظار

```python
import asyncio

async def debug_pending_tasks():
    # دریافت همه وظایف
    tasks = asyncio.all_tasks()

    print(f"مجموع وظایف در انتظار: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"وظیفه {i}: {task.get_name()}")
        print(f"  کوروتین: {task.get_coro()}")
        print(f"  انجام‌شده: {task.done()}")
        if not task.done():
            print(f"  ⚠️  هنوز در حال اجرا!")
        print()
```

### الگوهای رایج نشت

1. **استفاده نکردن از cancellation_event:**
   ```python
   # ❌ نشت: جریان هرگز متوقف نمی‌شود
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # پارامتر cancellation_event فراموش شده
       pass
   ```

2. **تنظیم نکردن cancellation_event:**
   ```python
   # ❌ نشت: جریان پس از break به اجرا ادامه می‌دهد
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # فراموش شد cancel_event.set()
   ```

3. **نبستن کانال:**
   ```python
   # ❌ نشت: اتصال باز می‌ماند
   cancel_event.set()
   await asyncio.sleep(0.5)
   # فراموش شد await account.channel.close()
   ```

---

## همچنین ببینید

* **[نمای کلی روش‌های جریان‌سازی](../MT4Account/MT4Account.Master.Overview.md)** - مستندات کامل روش‌های جریان‌سازی
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - مرجع جریان‌سازی تیک
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - مرجع رویدادهای معامله
* **[مستندات Python asyncio](https://docs.python.org/3/library/asyncio.html)** - راهنمای رسمی asyncio
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - راهنمای رسمی gRPC پایتون

---

**به یاد داشته باشید:** جریان‌ها ابزارهای قدرتمندی برای قیمت‌های زنده بازار هستند، اما به مدیریت درست چرخه عمر نیاز دارند. cancellation_event را مسلط شوید، همیشه در بلوک‌های finally پاک‌سازی کنید، و کد جریان‌سازی شما پایدار و بدون نشت خواهد بود. جریان‌سازی خوش! 🚀
