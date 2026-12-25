# gRPC اسٹریمنگ اور سبسکرپشن کے انتظام کی رہنمائی

> PyMT4 میں ریئل ٹائم سبسکرپشنز کے ساتھ کام کرنے کی **مکمل رہنمائی**

اس دستاویز میں یہ موضوعات شامل ہیں:

- ✅ مارکیٹ ڈیٹا اسٹریمز پر **درست طریقے سے سبسکرائب کرنا**
- ✅ وسائل کے لیک کے بغیر **سبسکرپشنز روکنا**
- ✅ سادہ سے اعلیٰ تک **عام پیٹرنز**
- ✅ **آرکیٹیکچر** اور اندرونی حفاظتی طریقہ کار
- ✅ **مسائل کا حل** اور بہترین طریقے

---

## فہرستِ مضامین {#فوری-آغاز-سادہ-سبسکرپشن}

1. [فوری آغاز - سادہ سبسکرپشن](#فوری-آغاز-سادہ-سبسکرپشن)
2. [دستیاب اسٹریمنگ طریقے](#دستیاب-اسٹریمنگ-طریقے)
3. [مکمل پیٹرنز (سادہ → اعلیٰ)](#مکمل-پیٹرنز-سادہ-اعلیٰ)
4. [مسئلہ: اسٹریمز کو انتظام کی ضرورت کیوں ہے](#مسئلہ-اسٹریمز-کو-انتظام-کی-ضرورت-کیوں-ہے)
5. [حل اور بہترین طریقے](#حل-اور-بہترین-طریقے)
6. [Enums کے ساتھ اعلیٰ مثالیں](#enums-کے-ساتھ-اعلیٰ-مثالیں)
7. [متعدد ہم وقتی اسٹریمز](#متعدد-ہم-وقتی-اسٹریمز)
8. [آرکیٹیکچر اور حفاظت](#آرکیٹیکچر-نوٹس)
9. [مسائل کا حل](#مسائل-کا-حل-اور-async-ٹاسک-لیکس)

---

## فوری آغاز - سادہ سبسکرپشن {#دستیاب-اسٹریمنگ-طریقے}

### 1️⃣ سب سے سادہ پیٹرن (خودکار ٹائم آؤٹ)

**asyncio.wait_for استعمال کریں** — وقت ختم ہونے پر خود بخود رک جاتا ہے:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # کنکشن سیٹ اپ کریں
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 10 سیکنڈ اسٹریم کریں — خود بخود رک جائے گی!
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
        print("اسٹریم ختم ہو گئی")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(main())
```

**کب استعمال کریں:** فوری مثالیں، ٹیسٹنگ، مختصر نگرانی کے سیشن

---

### 2️⃣ دستی کنٹرول پیٹرن

**مکمل کنٹرول کے لیے** — آپ خود طے کرتے ہیں کہ کب روکنا ہے:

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

    # ✅ منسوخی کا ایونٹ بنائیں
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"قیمت: {tick.bid:.5f}")

    # پس منظر میں نگرانی شروع کریں
    monitor_task = asyncio.create_task(monitor_prices())

    # ... دیگر کام کریں ...

    # ضرورت پر روکیں
    await asyncio.sleep(5)
    cancel_event.set()  # اسٹریم کو رکنے کا اشارہ دیں
    await asyncio.sleep(0.5)  # اسٹریم کو صفائی کا وقت دیں

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(main())
```

**کب استعمال کریں:** طویل مدتی نگرانی، پس منظر کی سروسز، پروڈکشن ایپلیکیشنز

---

## دستیاب اسٹریمنگ طریقے {#مکمل-پیٹرنز-سادہ-اعلیٰ}

### MT4Account (لو لیول اسٹریمز)

تمام اسٹریمنگ طریقے **async جنریٹرز** واپس کرتے ہیں جو ڈیٹا آبجیکٹس yield کرتے ہیں۔

| طریقہ | تفصیل | واپسی (async جنریٹر) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | علامات کے ریئل ٹائم قیمت کے ٹکس | `OnSymbolTickData` |
| `on_trade()` | ٹریڈ ایونٹس (آرڈر کھلنا، اپ ڈیٹ ہونا، ہٹایا جانا) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | کھلے اور پینڈنگ آرڈر ٹکٹس کی لائیو فہرستیں | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | کھلے آرڈرز کے P&L اپ ڈیٹس (+ اکاؤنٹ اسنیپ شاٹ) | `OnOpenedOrdersProfitData` |

**سب طریقے ہموار توقف کے لیے `cancellation_event` پیرامیٹر سپورٹ کرتے ہیں۔**

> MT4 میں چار اسٹریمنگ طریقے ہیں۔ `on_trade_transaction` /
> `on_position_profit` / DOM اسٹریمنگ موجود نہیں — یہ صرف MT5 میں ہیں۔

**دستاویزات:**
- [اسٹریمنگ طریقوں کا جائزہ](../MT4Account/MT4Account.Master.Overview.md)

**مثالیں:**

- `examples/1_lowlevel/03_streaming_methods.py` - لو لیول اسٹریمنگ کی مثالیں
- `examples/main.py streaming` - واحد داخلی نقطے سے وہی مثالیں چلاتا ہے

---

## مکمل پیٹرنز (سادہ → اعلیٰ) {#مسئلہ-اسٹریمز-کو-انتظام-کی-ضرورت-کیوں-ہے}

### پیٹرن 1: فوری مثال (5-10 سیکنڈ)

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
        # ✅ خودکار ٹائم آؤٹ — ٹیسٹنگ کے لیے بہترین
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"ٹک #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(quick_stream_example())
# 5 ٹکس یا 10 سیکنڈ کے بعد خود بخود رک جاتی ہے ✅
```

---

### پیٹرن 2: ایونٹس کی حد والی اسٹریمنگ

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
                print(f"زیادہ سے زیادہ ایونٹس ({max_events}) پورے ہو گئے — روکا جا رہا ہے")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ہموار صفائی کا انتظار کریں
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(event_limited_streaming())
```

---

### پیٹرن 3: شرط پر مبنی توقف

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
        # ✅ مخصوص شرط پوری ہونے پر روکیں
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"قیمت: {tick.bid:.5f}")

            # اگر قیمت حد عبور کرے تو روکیں
            if tick.bid > 1.10000:
                print("ہدف قیمت حاصل ہو گئی!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(condition_based_stop())
```

---

### پیٹرن 4: دستی کنٹرول کے ساتھ پس منظر سروس

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """پس منظر میں نگرانی شروع کریں"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """اندرونی نگرانی کا لوپ"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """ہر ٹک پر کارروائی کریں"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # آپ کی منطق یہاں...

    async def stop(self):
        """نگرانی ہمواری سے روکیں"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # صفائی کا وقت دیں
            await self.task

# استعمال:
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

    print("نگرانی جاری ہے... روکنے کے لیے Ctrl+C دبائیں")
    await asyncio.sleep(30)  # 30 سیکنڈ نگرانی کریں

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(main())
```

---

## مسئلہ: اسٹریمز کو انتظام کی ضرورت کیوں ہے {#حل-اور-بہترین-طریقے}

PyMT4 میں gRPC اسٹریمنگ کے ساتھ کام کرتے وقت اسٹریم کے لائف سائیکل کو سمجھنا انتہائی اہم ہے:

**اسٹریم سبسکرپشنز** (`on_symbol_tick`، `on_trade` وغیرہ) **نیٹ ورک کنکشنز والے فعال async ٹاسکس** ہیں جو واضح طور پر روکے جانے تک چلتے رہتے ہیں۔

---

## مسئلے کی وضاحت {#enums-کے-ساتھ-اعلیٰ-مثالیں}

### مناسب صفائی کے بغیر کیا ہوتا ہے

```python
# ❌ غلط: اسٹریم ہمیشہ چلتی رہتی ہے
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"ٹک: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ مسئلہ: اسٹریم اب بھی پس منظر میں چل رہی ہے!
                   # ❌ مسئلہ: gRPC کنکشن بند نہیں ہوا!

    # ❌ اسٹریم وسائل استعمال کرتی رہتی ہے
    # ❌ نیٹ ورک کنکشن کھلا رہتا ہے
    # ❌ میموری بتدریج جمع ہوتی رہتی ہے
```

**نتیجہ:**

- پس منظر کا async ٹاسک وسائل استعمال کرتا رہتا ہے
- MT4 ٹرمینل اپ ڈیٹس بھیجتا رہتا ہے
- **async ٹاسک لیک** — ٹاسکس ایونٹ لوپ میں جمع ہوتے رہتے ہیں
- نیٹ ورک کنکشن کھلا رہتا ہے
- کئی چھوڑی ہوئی اسٹریمز = **سنگین وسائل کا لیک**

---

## حل اور بہترین طریقے {#متعدد-ہم-وقتی-اسٹریمز}

## حل 1: ہمیشہ cancellation_event استعمال کریں ✅ {#آرکیٹیکچر-نوٹس}

### پیٹرن 1: cancellation_event جلد بنائیں

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ انتہائی اہم: منسوخی کا ایونٹ بنائیں
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ اسٹریم کو دیں
        ):
            tick = tick_data.symbol_tick
            print(f"قیمت: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ درست: رکنے کا اشارہ دیں
                break

    finally:
        # ✅ انتہائی اہم: اسٹریم کو صفائی کا وقت دیں
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(proper_cancellation())
```

### پیٹرن 2: asyncio.wait_for کے ساتھ ٹائم آؤٹ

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

        # ✅ 30 سیکنڈ کے بعد خود بخود رک جاتی ہے
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("اسٹریم کا ٹائم آؤٹ ہو گیا")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(timeout_pattern())
```

---

## حل 2: ہمیشہ finally بلاک میں صفائی کریں ✅ {#مسائل-کا-حل-اور-async-ٹاسک-لیکس}

**انتہائی اہم:** ہمیشہ چینل بند کریں اور اسٹریم کی صفائی کا انتظار کریں

### ✅ درست — مناسب صفائی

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
            # ڈیٹا پر کارروائی کریں...
            pass

    finally:
        # ✅ انتہائی اہم: صفائی کی درست ترتیب
        # مرحلہ 1: تمام اسٹریمز کو رکنے کا اشارہ دیں
        cancel_event.set()

        # مرحلہ 2: ہموار صفائی کا انتظار کریں (0.5-1.0 سیکنڈ)
        await asyncio.sleep(0.5)

        # مرحلہ 3: gRPC چینل بند کریں
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(proper_cleanup())
```

---

## اسٹریمنگ کی عام غلطیاں

### ❌ غلطی 1: منسوخی کا ایونٹ نہیں

```python
# ❌ غلط: اسٹریم کو ہمواری سے روکنے کا کوئی طریقہ نہیں
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # اگر آپ روکنا چاہیں تو ہمواری سے نہیں روک سکتے!
```

**اصلاح:**
```python
# ✅ درست: کسی بھی وقت ہمواری سے روک سکتے ہیں
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # اب روکنے کے لیے cancel_event.set() کال کر سکتے ہیں
```

---

### ❌ غلطی 2: صفائی کے بغیر break

```python
# ❌ غلط: break وسائل صاف نہیں کرتا
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ اسٹریم اب بھی چل رہی ہے!

    # ❌ کوئی صفائی نہیں — وسائل لیک ہوتے ہیں!
```

**اصلاح:**
```python
# ✅ درست: finally میں مناسب صفائی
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
        await asyncio.sleep(0.5)  # ✅ صفائی کا وقت
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")
```

---

### ❌ غلطی 3: چینل بند نہیں کیا

```python
# ❌ غلط: چینل کبھی بند نہیں ہوا
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # کارروائی کریں...
        pass

    # ❌ چینل بند کرنا بھول گئے — کنکشن لیک!
```

**اصلاح:**
```python
# ✅ درست: ہمیشہ finally میں بند کریں
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # کارروائی کریں...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ انتہائی اہم: ہمیشہ بند کریں
```

---

## Enums کے ساتھ اعلیٰ مثالیں

### مثال 1: ٹریڈ ایونٹس کی نگرانی

`on_trade` `OnTradeData` yield کرتا ہے جس میں `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) اور
`event_data` پے لوڈ (`OnTadeEventData`) ہوتا ہے؛ اس میں چار فہرستیں ہیں: `new_orders`،
`updated_orders`، `removed_orders` اور `new_history_orders`۔ ہر آرڈر میں
`type` فیلڈ ہوتا ہے (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`، `SUB_OP_SELL`، …)۔

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """ٹریڈ ایونٹس کی نگرانی کریں اور protobuf enums سے آرڈر آپریشن کا لیبل لگائیں۔"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ آپریشن کی قسم کے enum اقدار (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("ٹریڈ ایونٹس کی نگرانی جاری ہے...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[NEW] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[UPDATED] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[REMOVED] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(monitor_trade_events())
```

---

### مثال 2: منافع کے مطابق کھلے آرڈرز ترتیب دیں

`on_opened_orders_profit` `OnOpenedOrdersProfitData` yield کرتا ہے؛ اپ ڈیٹ شدہ آرڈرز
`opened_orders_with_profit_updated` میں ہوتے ہیں، اور ہر آئٹم میں `ticket`، `symbol`،
`order_profit`، `lots`، `type` وغیرہ دستیاب ہوتے ہیں۔

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """کھلے آرڈرز کے P&L کی نگرانی کریں اور منافع کے مطابق ترتیب دیں۔"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("کھلے آرڈرز کی نگرانی جاری ہے (منافع کے مطابق ترتیب)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ تمام اپ ڈیٹ شدہ آرڈرز جمع کریں
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ منافع کے مطابق ترتیب دیں (نزولی — منافع والے پہلے)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] کل کھلے آرڈرز: {len(orders_sorted)}")
            print(f"{'علامت':<10} {'ٹکٹ':<10} {'منافع':<12} {'حالت':<10}")
            print("-" * 60)

            # ✅ سب سے زیادہ منافع والے 5 اور سب سے زیادہ نقصان والے 5 دکھائیں
            for o in orders_sorted[:5]:  # سب سے زیادہ منافع والے 5
                status = "✅ منافع" if o.order_profit > 0 else "❌ نقصان"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... درمیانی آرڈرز چھوڑ دیے گئے ...")

            for o in orders_sorted[-5:]:  # سب سے زیادہ نقصان والے 5
                status = "✅ منافع" if o.order_profit > 0 else "❌ نقصان"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ اعداد و شمار نکالیں
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"کل P&L: {total_profit:+.2f} | منافع والے: {winners} | نقصان والے: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### مثال 3: آپریشن کی قسم کے مطابق پینڈنگ آرڈرز فلٹر کریں

MT4 آرڈرز میں آپریشن کی **قسم** (`SUB_ORDER_OPERATION_TYPE`) ہوتی ہے، MT5 طرز کی
آرڈر *حالت* نہیں۔ پینڈنگ آرڈرز نکالنے کے لیے `SUB_OP_*LIMIT` / `SUB_OP_*STOP` اقدار استعمال کریں،
اور SL/TP تبدیلیوں کے لیے `updated_orders` پڑھیں (ہر ایک میں `previous` / `current` ہوتا ہے)۔

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """ٹریڈ ایونٹس کی نگرانی کریں اور پینڈنگ (limit/stop) آرڈرز نکالیں۔"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ پینڈنگ آپریشن کی قسم کے enum اقدار
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("پینڈنگ آرڈرز کی نگرانی جاری ہے...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ نئے آرڈرز — صرف پینڈنگ رکھیں
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ اپ ڈیٹ شدہ آرڈرز — SL/TP تبدیلیاں رپورٹ کریں
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ ہٹائے گئے آرڈرز (فل یا منسوخ)
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(filter_pending_orders())
```

---

### مثال 4: کئی علامات کے ٹکس جمع کر کے ترتیب دیں

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    کئی علامات سے ٹکس جمع کریں اور اسپریڈ کے مطابق ترتیب دیں۔
    کئی علامات کے ساتھ اعلیٰ ڈیٹا پروسیسنگ دکھاتا ہے۔
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ہر علامت کا تازہ ترین ٹک محفوظ رکھیں
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"{len(symbols)} علامات کی نگرانی، اسپریڈ کے مطابق ترتیب...")
        print("-" * 80)

        update_interval = 5  # ہر 5 ٹکس پر ترتیب شدہ نتائج پرنٹ کریں
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ علامت کا تازہ ترین ٹک اپ ڈیٹ کریں
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ ہر N ٹکس پر ترتیب شدہ خلاصہ دکھائیں
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] ٹک خلاصہ (اسپریڈ کے مطابق ترتیب):")
                print("-" * 80)
                print(f"{'درجہ':<6} {'علامت':<10} {'Bid':<12} {'Ask':<12} {'اسپریڈ':<10} {'ٹکس':<8}")
                print("-" * 80)

                # ✅ اسپریڈز نکالیں اور ترتیب دیں
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # اسپریڈ کے مطابق ترتیب (صعودی — سب سے تنگ پہلے)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ ترتیب شدہ نتائج دکھائیں
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # 4 ہندسوں والے جوڑوں کے لیے
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"موصول شدہ کل ٹکس: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## متعدد ہم وقتی اسٹریمز

### مثال: کئی اسٹریمز بیک وقت چلائیں

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    کئی اسٹریمنگ طریقے ہم وقتی طور پر چلائیں۔
    متعدد اسٹریمز کا درست انتظام دکھاتا ہے۔
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ تمام اسٹریمز کے لیے ایک ہی منسوخی ایونٹ
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """ٹک ڈیٹا کی نگرانی کریں"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[TICK] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[TICK ERROR] {e}")

    async def stream_trades():
        """ٹریڈ ایونٹس کی نگرانی کریں"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] ایونٹ موصول ہوا: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """کھلے آرڈرز کے منافع کی نگرانی کریں"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders} آرڈرز اپ ڈیٹ ہوئے")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """مدت کے بعد خود بخود روکیں"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration} سیکنڈ کے بعد خود بخود روکا جا رہا ہے...")
        cancel_event.set()

    try:
        print("متعدد ہم وقتی اسٹریمز شروع ہو رہی ہیں...")
        print("-" * 60)

        # ✅ تمام اسٹریمز ہم وقتی طور پر چلائیں
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # 30 سیکنڈ کے بعد سب روکیں
        )

    finally:
        # ✅ یقینی بنائیں کہ منسوخی ایونٹ سیٹ ہے
        cancel_event.set()

        # ✅ تمام اسٹریمز کی صفائی کا انتظار کریں
        await asyncio.sleep(0.5)

        # ✅ چینل بند کریں
        try:
            await account.channel.close()
            print("[DONE] تمام اسٹریمز ہمواری سے رک گئیں")
        except Exception as e:
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## آرکیٹیکچر نوٹس

### MT4Account میں Python اسٹریمنگ کیسے کام کرتی ہے

**🔑 اہم فہم:**

**تمام اسٹریمنگ طریقے** (`on_symbol_tick`، `on_trade`، `on_opened_orders_tickets`، `on_opened_orders_profit`) اندرونی طور پر **ایک ہی پوشیدہ طریقہ کار** استعمال کرتے ہیں: `execute_stream_with_reconnect`۔

اسی لیے:
- while لوپ کا رویہ **تمام** اسٹریمنگ آپریشنز پر لاگو ہوتا ہے
- `cancellation_event` طریقہ کار **تمام** اسٹریمنگ طریقوں کے لیے ضروری ہے
- وسائل کی صفائی کے قواعد تمام اسٹریمنگ آپریشنز کے لیے **یکساں** ہیں

**صارفین یہ براہِ راست نہیں دیکھتے** — جب آپ `account.on_symbol_tick()` کال کرتے ہیں تو اندرونی طور پر `execute_stream_with_reconnect` کال ہوتا ہے جس میں لامحدود دوبارہ کنکشن کا لوپ ہوتا ہے۔

**ڈیٹا کا بہاؤ:**

```
صارف کا کوڈ (async for لوپ)
    ↓
Async جنریٹر (ڈیٹا yield کرتا ہے)
    ↓
execute_stream_with_reconnect (پس منظر async ٹاسک)
    ↓
gRPC ClientStream
    ↓
نیٹ ورک (MT4 ٹرمینل تک)
```

**منسوخی کی ترسیل:**
```
صارف کا کوڈ → cancellation_event → async جنریٹر → gRPC کال → نیٹ ورک
```

**جب آپ cancellation_event سیٹ کرتے ہیں:**

1. صارف اپنے کوڈ میں `cancel_event.set()` کال کرتا ہے
2. while لوپ اگلی تکرار پر شرط چیک کرتا ہے:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # .set() کے بعد → دونوں شرائط False → لوپ رک جاتا ہے
   ```
3. موجودہ تکرار ختم ہوتی ہے (async for آخری ڈیٹا yield کرتا ہے)
4. `finally` بلاک چلتا ہے → `stream.cancel()` gRPC اسٹریم بند کرتا ہے ✅
5. لوپ ٹوٹ جاتا ہے (نئی اسٹریمز نہیں بنتیں)
6. نیٹ ورک کنکشن بند ہوتا ہے
7. وسائل آزاد ہوتے ہیں ✅

**اہم نکتہ:** while لوپ **ہر تکرار پر** `cancellation_event.is_set()` چیک کرتا ہے۔ `.set()` کال کرنے سے موجودہ اسٹریم ختم ہونے کے بعد لوپ باہر نکل جاتا ہے۔

### MT4Account صفائی کا طریقہ کار

⚠️ **اہم:** یہ طریقہ کار **تمام اسٹریمنگ طریقوں کا اندرونی حصہ** ہے۔ جب آپ کوئی بھی اسٹریمنگ طریقہ (`on_symbol_tick`، `on_trade` وغیرہ) کال کرتے ہیں تو پس پردہ دراصل `execute_stream_with_reconnect` استعمال ہو رہا ہوتا ہے۔

`execute_stream_with_reconnect` طریقے میں خودکار اسٹریم صفائی کے ساتھ اندرونی دوبارہ کنکشن کی منطق ہے:

```python
# MT4Account میں (اصل ساخت)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ انتہائی اہم: لامحدود دوبارہ کنکشن لوپ
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # صارف کو ڈیٹا yield کریں
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # نیٹ ورک خرابی → دوبارہ کنکشن آزمائیں
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ ہمیشہ موجودہ gRPC اسٹریم بند کرتا ہے

        # دوبارہ کنکشن کی منطق
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ لوپ جاری رہتا ہے → نئی اسٹریم بناتا ہے
        else:
            break  # صرف یہاں سے باہر نکلیں
```

**اس کا مطلب:**

✅ **یہ کیا کرتا ہے:**
- موجودہ gRPC اسٹریم خود بخود بند کرتا ہے (`finally` بلاک میں)
- نیٹ ورک خرابیوں کو خودکار دوبارہ کنکشن سے سنبھالتا ہے
- ہر انفرادی اسٹریم کے وسائل صاف کرتا ہے

⚠️ **یہ کیا نہیں کرتا:**
- `cancellation_event` کے بغیر **دوبارہ کنکشن لوپ روکنا**
- نئی اسٹریمز بننے سے **روکنا**

**اہم فہم:**

```python
# ❌ cancellation_event کے بغیر:
async for tick in account.on_symbol_tick(["EURUSD"]):  # cancellation_event نہیں!
    if count >= 10:
        break  # صارف break کرتا ہے → موجودہ اسٹریم بند ہوتی ہے ✅
                # لیکن while لوپ جاری رہتا ہے → نئی اسٹریم بناتا ہے ❌
                # → لیک: یتیم اسٹریم چلتی رہتی ہے

# ✅ cancellation_event کے ساتھ:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while لوپ روکتا ہے ✅
        break               # موجودہ اسٹریم بند ہوتی ہے ✅
                            # → صاف: نئی اسٹریمز نہیں بنتیں
```

**خلاصہ:**
- ✅ `stream.cancel()` **موجودہ** اسٹریم صاف کرتا ہے
- ❌ **صرف** `cancellation_event.set()` **دوبارہ کنکشن while لوپ** روکتا ہے
- 🔑 **یہ کیسے کام کرتا ہے:** ہر تکرار پر `while cancellation_event is None or not cancellation_event.is_set()` چیک ہوتا ہے
- 🔴 **cancellation_event کے بغیر** → while شرط ہمیشہ True → لوپ ہمیشہ چلتا ہے → **لیک**
- 🔴 **cancellation_event ہے لیکن .set() نہیں** → while شرط True رہتی ہے → لوپ ہمیشہ چلتا ہے → **لیک**
- ✅ **cancellation_event.set() کے ساتھ** → while شرط False ہو جاتی ہے → لوپ رکتا ہے → **صاف**
- ✅ gRPC کنکشن آزاد کرنے کے لیے **چینل بند کرنا ضروری ہے**

---

## سفارشات

### ✅ کریں:

1. اسٹریمنگ طریقوں کے ساتھ **ہمیشہ `cancellation_event` استعمال کریں**
2. باہر نکلنے سے پہلے **ہمیشہ `cancel_event.set()` کال کریں**
3. صفائی کے لیے **ہمیشہ `try/finally` بلاکس استعمال کریں**
4. cancellation_event سیٹ کرنے کے بعد **ہمیشہ 0.5-1.0 سیکنڈ انتظار کریں**
5. finally بلاک میں **ہمیشہ چینل بند کریں**: `await account.channel.close()`
6. خودکار ٹائم آؤٹ کے لیے **`asyncio.wait_for()` استعمال کریں**
7. متعدد اسٹریمز ہم وقتی طور پر چلانے کے لیے **`asyncio.gather()` استعمال کریں**

### ❌ نہ کریں:

1. **cancellation_event کے بغیر کبھی اسٹریمنگ شروع نہ کریں**
2. **cancellation_event سیٹ کیے بغیر کبھی لوپ سے باہر نہ نکلیں**
3. **صفائی کے کوڈ والا finally بلاک کبھی نہ بھولیں**
4. **منسوخی کے بعد انتظار کا وقفہ کبھی نہ چھوڑیں**
5. **اسٹریمنگ کے بعد چینل کبھی کھلا نہ چھوڑیں**
6. **اسٹریمز سے آنے والے exceptions کبھی نظر انداز نہ کریں**

---

## مسائل کا حل اور async ٹاسک لیکس

### ٹاسک لیکس کی جانچ

```python
import asyncio

async def check_task_leaks():
    # اسٹریمنگ سے پہلے
    before = len(asyncio.all_tasks())
    print(f"پہلے ٹاسکس: {before}")

    # آپ کا اسٹریمنگ کوڈ یہاں...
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
            print(f"⚠️  منقطع ہونے کا انتباہ: {e}")

    # اسٹریمنگ کے بعد (صفائی کے لیے تھوڑا انتظار کریں)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"بعد میں ٹاسکس: {after}")
    print(f"لیک شدہ ٹاسکس: {after - before}")
    # درست صفائی کے بعد 0-1 ہونا چاہیے

asyncio.run(check_task_leaks())
```

### زیرِ التوا ٹاسکس کی ڈیبگنگ

```python
import asyncio

async def debug_pending_tasks():
    # تمام ٹاسکس حاصل کریں
    tasks = asyncio.all_tasks()

    print(f"کل زیرِ التوا ٹاسکس: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"ٹاسک {i}: {task.get_name()}")
        print(f"  کوروٹین: {task.get_coro()}")
        print(f"  مکمل: {task.done()}")
        if not task.done():
            print(f"  ⚠️  اب بھی چل رہا ہے!")
        print()
```

### عام لیک پیٹرنز

1. **cancellation_event استعمال نہ کرنا:**
   ```python
   # ❌ لیک: اسٹریم کبھی نہیں رکتی
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event پیرامیٹر بھول گئے
       pass
   ```

2. **cancellation_event سیٹ نہ کرنا:**
   ```python
   # ❌ لیک: break کے بعد اسٹریم چلتی رہتی ہے
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() بھول گئے
   ```

3. **چینل بند نہ کرنا:**
   ```python
   # ❌ لیک: کنکشن کھلا رہتا ہے
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() بھول گئے
   ```

---

## یہ بھی دیکھیں

* **[اسٹریمنگ طریقوں کا جائزہ](../MT4Account/MT4Account.Master.Overview.md)** — اسٹریمنگ طریقوں کی مکمل دستاویزات
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** — ٹک اسٹریمنگ حوالہ
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** — ٹریڈ ایونٹس حوالہ
* **[Python asyncio دستاویزات](https://docs.python.org/3/library/asyncio.html)** — سرکاری asyncio رہنمائی
* **[gRPC Python](https://grpc.io/docs/languages/python/)** — سرکاری gRPC Python رہنمائی

---

**یاد رکھیں:** اسٹریمز ریئل ٹائم مارکیٹ ڈیٹا کے طاقتور اوزار ہیں، لیکن انہیں لائف سائیکل کے درست انتظام کی ضرورت ہوتی ہے۔ cancellation_event پر عبور حاصل کریں، ہمیشہ finally بلاکس میں صفائی کریں، اور آپ کا اسٹریمنگ کوڈ مضبوط اور لیک سے پاک رہے گا۔ خوشگوار اسٹریمنگ! 🚀
