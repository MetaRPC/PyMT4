# gRPC স্ট্রিমিং ও সাবস্ক্রিপশন ব্যবস্থাপনা নির্দেশিকা

> PyMT4-এ রিয়েল-টাইম সাবস্ক্রিপশন নিয়ে কাজ করার **পূর্ণাঙ্গ নির্দেশিকা**

এই নথিতে যা আছে:

- ✅ মার্কেট ডেটা স্ট্রিমে **সঠিকভাবে সাবস্ক্রাইব করার উপায়**
- ✅ রিসোর্স লিক ছাড়া **সাবস্ক্রিপশন বন্ধ করার উপায়**
- ✅ সহজ থেকে উন্নত পর্যন্ত **সাধারণ প্যাটার্ন**
- ✅ **আর্কিটেকচার** ও অন্তর্নির্মিত নিরাপত্তা ব্যবস্থা
- ✅ **সমস্যা সমাধান** ও সেরা অনুশীলন

---

## সূচিপত্র

1. [দ্রুত শুরু - সহজ সাবস্ক্রিপশন](#দ্রুত-শুরু-সহজ-সাবস্ক্রিপশন)
2. [উপলব্ধ স্ট্রিমিং মেথড](#উপলব্ধ-স্ট্রিমিং-মেথড)
3. [সম্পূর্ণ প্যাটার্ন (সহজ → উন্নত)](#সম্পূর্ণ-প্যাটার্ন-সহজ-উন্নত)
4. [সমস্যা: স্ট্রিমের ব্যবস্থাপনা কেন প্রয়োজন](#সমস্যা-স্ট্রিমের-ব্যবস্থাপনা-কেন-প্রয়োজন)
5. [সমাধান ও সেরা অনুশীলন](#সমাধান-ও-সেরা-অনুশীলন)
6. [Enum সহ উন্নত উদাহরণ](#enum-সহ-উন্নত-উদাহরণ)
7. [একাধিক সমসাময়িক স্ট্রিম](#একাধিক-সমসাময়িক-স্ট্রিম)
8. [আর্কিটেকচার ও নিরাপত্তা](#আর্কিটেকচার-নোট)
9. [সমস্যা সমাধান](#সমস্যা-সমাধান-ও-অ্যাসিঙ্ক-টাস্ক-লিক)

---

## দ্রুত শুরু - সহজ সাবস্ক্রিপশন {#দ্রুত-শুরু-সহজ-সাবস্ক্রিপশন}

### 1️⃣ সবচেয়ে সহজ প্যাটার্ন (স্বয়ংক্রিয় টাইমআউট)

**asyncio.wait_for ব্যবহার করুন** - নির্ধারিত সময় শেষ হলে স্বয়ংক্রিয়ভাবে বন্ধ হয়:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # সংযোগ সেটআপ করুন
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ ১০ সেকেন্ড স্ট্রিম - স্বয়ংক্রিয়ভাবে বন্ধ হয়!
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
        print("স্ট্রিম শেষ হয়েছে")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(main())
```

**কখন ব্যবহার করবেন:** দ্রুত উদাহরণ, পরীক্ষা, স্বল্প সময়ের মনিটরিং সেশন

---

### 2️⃣ ম্যানুয়াল নিয়ন্ত্রণ প্যাটার্ন

**পূর্ণ নিয়ন্ত্রণের জন্য** - কখন বন্ধ করবেন তা আপনিই ঠিক করবেন:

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

    # ✅ ক্যানসেলেশন ইভেন্ট তৈরি করুন
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"দাম: {tick.bid:.5f}")

    # ব্যাকগ্রাউন্ডে মনিটরিং শুরু করুন
    monitor_task = asyncio.create_task(monitor_prices())

    # ... অন্য কাজ করুন ...

    # প্রয়োজন হলে বন্ধ করুন
    await asyncio.sleep(5)
    cancel_event.set()  # স্ট্রিম বন্ধের সংকেত দিন
    await asyncio.sleep(0.5)  # স্ট্রিমকে পরিষ্কারের সময় দিন

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(main())
```

**কখন ব্যবহার করবেন:** দীর্ঘমেয়াদি মনিটরিং, ব্যাকগ্রাউন্ড সার্ভিস, প্রোডাকশন অ্যাপ্লিকেশন

---

## উপলব্ধ স্ট্রিমিং মেথড {#উপলব্ধ-স্ট্রিমিং-মেথড}

### MT4Account (লো-লেভেল স্ট্রিম)

সব স্ট্রিমিং মেথড **async generator** ফেরত দেয়, যা ডেটা অবজেক্ট yield করে।

| মেথড | বিবরণ | রিটার্ন (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | সিম্বলের রিয়েল-টাইম দামের টিক | `OnSymbolTickData` |
| `on_trade()` | ট্রেড ইভেন্ট (অর্ডার খোলা, আপডেট, সরানো) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | খোলা ও পেন্ডিং অর্ডার টিকেটের লাইভ তালিকা | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | খোলা অর্ডারের P&L আপডেট (+ অ্যাকাউন্ট স্ন্যাপশট) | `OnOpenedOrdersProfitData` |

**সবগুলোই মসৃণভাবে বন্ধ করার জন্য `cancellation_event` প্যারামিটার সমর্থন করে।**

> MT4-এ চারটি স্ট্রিমিং মেথড আছে। `on_trade_transaction` /
> `on_position_profit` / DOM স্ট্রিমিং নেই — সেগুলো শুধু MT5-এর জন্য।

**ডকুমেন্টেশন:**
- [স্ট্রিমিং মেথডের ওভারভিউ](../MT4Account/MT4Account.Master.Overview.md)

**উদাহরণ:**

- `examples/1_lowlevel/03_streaming_methods.py` - লো-লেভেল স্ট্রিমিং উদাহরণ
- `examples/main.py streaming` - একই এন্ট্রি পয়েন্ট দিয়ে একই উদাহরণ চালায়

---

## সম্পূর্ণ প্যাটার্ন (সহজ → উন্নত) {#সম্পূর্ণ-প্যাটার্ন-সহজ-উন্নত}

### প্যাটার্ন ১: দ্রুত উদাহরণ (৫-১০ সেকেন্ড)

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
        # ✅ স্বয়ংক্রিয় টাইমআউট - পরীক্ষার জন্য আদর্শ
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"টিক #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(quick_stream_example())
# ৫টি টিক বা ১০ সেকেন্ড পর স্বয়ংক্রিয়ভাবে বন্ধ হয় ✅
```

---

### প্যাটার্ন ২: ইভেন্ট-সীমিত স্ট্রিমিং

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
                print(f"সর্বোচ্চ ইভেন্ট ({max_events}) পৌঁছেছে - বন্ধ করা হচ্ছে")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # মসৃণ পরিষ্কারের জন্য অপেক্ষা করুন
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(event_limited_streaming())
```

---

### প্যাটার্ন ৩: শর্তভিত্তিক বন্ধ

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
        # ✅ নির্দিষ্ট শর্ত পূরণ হলে বন্ধ করুন
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"দাম: {tick.bid:.5f}")

            # দাম থ্রেশহোল্ড অতিক্রম করলে বন্ধ করুন
            if tick.bid > 1.10000:
                print("লক্ষ্য দামে পৌঁছেছে!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(condition_based_stop())
```

---

### প্যাটার্ন ৪: ম্যানুয়াল নিয়ন্ত্রণসহ ব্যাকগ্রাউন্ড সার্ভিস

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """ব্যাকগ্রাউন্ডে মনিটরিং শুরু করুন"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """অভ্যন্তরীণ মনিটরিং লুপ"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """প্রতিটি টিক প্রক্রিয়া করুন"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # আপনার লজিক এখানে...

    async def stop(self):
        """মসৃণভাবে মনিটরিং বন্ধ করুন"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # পরিষ্কারের সময় দিন
            await self.task

# ব্যবহার:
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

    print("মনিটরিং চলছে... বন্ধ করতে Ctrl+C চাপুন")
    await asyncio.sleep(30)  # ৩০ সেকেন্ড মনিটর করুন

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(main())
```

---

## সমস্যা: স্ট্রিমের ব্যবস্থাপনা কেন প্রয়োজন {#সমস্যা-স্ট্রিমের-ব্যবস্থাপনা-কেন-প্রয়োজন}

PyMT4-এ gRPC স্ট্রিমিং নিয়ে কাজ করার সময় স্ট্রিমের জীবনচক্র বোঝা অত্যন্ত জরুরি:

**স্ট্রিম সাবস্ক্রিপশন** (`on_symbol_tick`, `on_trade` ইত্যাদি) হলো **নেটওয়ার্ক সংযোগসহ সক্রিয় অ্যাসিঙ্ক টাস্ক**, যা স্পষ্টভাবে বন্ধ না করা পর্যন্ত চলতে থাকে।

---

## সমস্যার ব্যাখ্যা {#সমাধান-ও-সেরা-অনুশীলন}

### সঠিক ক্লিনআপ না হলে কী ঘটে

```python
# ❌ খারাপ: স্ট্রিম চিরকাল চলতে থাকে
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"টিক: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ সমস্যা: স্ট্রিম এখনও ব্যাকগ্রাউন্ডে চলছে!
                   # ❌ সমস্যা: gRPC সংযোগ বন্ধ হয়নি!

    # ❌ স্ট্রিম রিসোর্স খরচ করতে থাকে
    # ❌ নেটওয়ার্ক সংযোগ খোলা থাকে
    # ❌ মেমরি ধীরে ধীরে জমতে থাকে
```

**ফলাফল:**

- ব্যাকগ্রাউন্ড অ্যাসিঙ্ক টাস্ক রিসোর্স খরচ করতে থাকে
- MT4 টার্মিনাল আপডেট পাঠাতে থাকে
- **অ্যাসিঙ্ক টাস্ক লিক** - ইভেন্ট লুপে টাস্ক জমতে থাকে
- নেটওয়ার্ক সংযোগ খোলা থাকে
- একাধিক পরিত্যক্ত স্ট্রিম = **গুরুতর রিসোর্স লিক**

---

## সমাধান ও সেরা অনুশীলন {#enum-সহ-উন্নত-উদাহরণ}

## সমাধান ১: সবসময় cancellation_event ব্যবহার করুন ✅ {#একাধিক-সমসাময়িক-স্ট্রিম}

### প্যাটার্ন ১: cancellation_event আগে তৈরি করুন

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ জরুরি: ক্যানসেলেশন ইভেন্ট তৈরি করুন
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ স্ট্রিমে পাস করুন
        ):
            tick = tick_data.symbol_tick
            print(f"দাম: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ সঠিক: বন্ধের সংকেত দিন
                break

    finally:
        # ✅ জরুরি: স্ট্রিমকে পরিষ্কারের সময় দিন
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(proper_cancellation())
```

### প্যাটার্ন ২: asyncio.wait_for দিয়ে টাইমআউট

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
                print(f"দাম: {tick_data.symbol_tick.bid:.5f}")

        # ✅ ৩০ সেকেন্ড পর স্বয়ংক্রিয়ভাবে বন্ধ হয়
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("স্ট্রিম টাইমআউটে পৌঁছেছে")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(timeout_pattern())
```

---

## সমাধান ২: সবসময় finally ব্লকে ক্লিনআপ করুন ✅ {#আর্কিটেকচার-নোট}

**জরুরি:** সবসময় চ্যানেল বন্ধ করুন এবং স্ট্রিম পরিষ্কারের জন্য অপেক্ষা করুন

### ✅ সঠিক - যথাযথ ক্লিনআপ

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
            # ডেটা প্রক্রিয়া করুন...
            pass

    finally:
        # ✅ জরুরি: সঠিক ক্লিনআপ ক্রম
        # ধাপ ১: সব স্ট্রিমকে বন্ধের সংকেত দিন
        cancel_event.set()

        # ধাপ ২: মসৃণ পরিষ্কারের জন্য অপেক্ষা করুন (০.৫-১.০ সেকেন্ড)
        await asyncio.sleep(0.5)

        # ধাপ ৩: gRPC চ্যানেল বন্ধ করুন
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(proper_cleanup())
```

---

## স্ট্রিমিংয়ের সাধারণ ভুল {#সমস্যা-সমাধান-ও-অ্যাসিঙ্ক-টাস্ক-লিক}

### ❌ ভুল ১: ক্যানসেলেশন ইভেন্ট নেই

```python
# ❌ ভুল: স্ট্রিম মসৃণভাবে বন্ধ করার উপায় নেই
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # বন্ধ করতে চাইলে - মসৃণভাবে বন্ধ করতে পারবেন না!
```

**সমাধান:**
```python
# ✅ সঠিক: যেকোনো সময় মসৃণভাবে বন্ধ করা যায়
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # এখন বন্ধ করতে cancel_event.set() কল করা যায়
```

---

### ❌ ভুল ২: ক্লিনআপ ছাড়া Break

```python
# ❌ ভুল: Break রিসোর্স পরিষ্কার করে না
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ স্ট্রিম এখনও চলছে!

    # ❌ কোনো ক্লিনআপ নেই - রিসোর্স লিক হয়!
```

**সমাধান:**
```python
# ✅ সঠিক: finally-তে যথাযথ ক্লিনআপ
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
        await asyncio.sleep(0.5)  # ✅ পরিষ্কারের সময়
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")
```

---

### ❌ ভুল ৩: চ্যানেল বন্ধ করা হয়নি

```python
# ❌ ভুল: চ্যানেল কখনো বন্ধ হয়নি
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # প্রক্রিয়া করুন...
        pass

    # ❌ চ্যানেল বন্ধ করতে ভুলে গেছেন - সংযোগ লিক!
```

**সমাধান:**
```python
# ✅ সঠিক: সবসময় finally-তে বন্ধ করুন
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # প্রক্রিয়া করুন...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ জরুরি: সবসময় বন্ধ করুন
```

---

## Enum সহ উন্নত উদাহরণ

### উদাহরণ ১: ট্রেড ইভেন্ট মনিটর করুন

`on_trade` `OnTradeData` yield করে, যাতে `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) এবং একটি
`event_data` পেলোড (`OnTadeEventData`) থাকে; পেলোডে চারটি তালিকা আছে: `new_orders`,
`updated_orders`, `removed_orders` এবং `new_history_orders`। প্রতিটি অর্ডারে
`type` ফিল্ড থাকে (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …)।

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """ট্রেড ইভেন্ট মনিটর করুন এবং protobuf enum দিয়ে অর্ডার অপারেশন চিহ্নিত করুন।"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ অপারেশন-টাইপ enum মান (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("ট্রেড ইভেন্ট মনিটর করা হচ্ছে...")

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
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(monitor_trade_events())
```

---

### উদাহরণ ২: লাভ অনুযায়ী খোলা অর্ডার সাজান

`on_opened_orders_profit` `OnOpenedOrdersProfitData` yield করে; আপডেট হওয়া অর্ডারগুলো
`opened_orders_with_profit_updated`-এ থাকে, এবং প্রতিটি আইটেমে `ticket`, `symbol`,
`order_profit`, `lots`, `type` ইত্যাদি থাকে।

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """খোলা অর্ডারের P&L মনিটর করুন এবং লাভ অনুযায়ী সাজান।"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("খোলা অর্ডার মনিটর করা হচ্ছে (লাভ অনুযায়ী সাজানো)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ সব আপডেট হওয়া অর্ডার সংগ্রহ করুন
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ লাভ অনুযায়ী সাজান (অবরোহী - লাভজনকগুলো আগে)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] মোট খোলা অর্ডার: {len(orders_sorted)}")
            print(f"{'সিম্বল':<10} {'টিকেট':<10} {'লাভ':<12} {'স্ট্যাটাস':<10}")
            print("-" * 60)

            # ✅ শীর্ষ ৫টি লাভজনক ও শীর্ষ ৫টি ক্ষতির অর্ডার দেখান
            for o in orders_sorted[:5]:  # শীর্ষ ৫ লাভজনক
                status = "✅ লাভ" if o.order_profit > 0 else "❌ ক্ষতি"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... মাঝের অর্ডার বাদ দেওয়া হয়েছে ...")

            for o in orders_sorted[-5:]:  # শীর্ষ ৫ ক্ষতির
                status = "✅ লাভ" if o.order_profit > 0 else "❌ ক্ষতি"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ পরিসংখ্যান হিসাব করুন
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"মোট P&L: {total_profit:+.2f} | লাভজনক: {winners} | ক্ষতির: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### উদাহরণ ৩: অপারেশন টাইপ অনুযায়ী পেন্ডিং অর্ডার ফিল্টার করুন

MT4 অর্ডারে অপারেশন **type** (`SUB_ORDER_OPERATION_TYPE`) থাকে, MT5-ধাঁচের
অর্ডার *state* নয়। পেন্ডিং অর্ডার বেছে নিতে `SUB_OP_*LIMIT` / `SUB_OP_*STOP` মান ব্যবহার করুন,
এবং SL/TP পরিবর্তনের জন্য `updated_orders` পড়ুন (প্রতিটিতে `previous` / `current` থাকে)।

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """ট্রেড ইভেন্ট মনিটর করুন এবং পেন্ডিং (limit/stop) অর্ডার বেছে নিন।"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ পেন্ডিং অপারেশন-টাইপ enum মান
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("পেন্ডিং অর্ডার মনিটর করা হচ্ছে...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ নতুন অর্ডার - শুধু পেন্ডিংগুলো রাখুন
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ আপডেট হওয়া অর্ডার - SL/TP পরিবর্তন জানান
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ সরানো অর্ডার (ফিল বা বাতিল)
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(filter_pending_orders())
```

---

### উদাহরণ ৪: একাধিক সিম্বলের টিক একত্র করে সাজানো

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    একাধিক সিম্বল থেকে টিক একত্র করুন এবং স্প্রেড অনুযায়ী সাজান।
    একাধিক সিম্বল নিয়ে উন্নত ডেটা প্রক্রিয়াকরণ দেখায়।
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ প্রতিটি সিম্বলের সর্বশেষ টিক ট্র্যাক করুন
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"{len(symbols)}টি সিম্বল মনিটর করা হচ্ছে, স্প্রেড অনুযায়ী সাজানো হচ্ছে...")
        print("-" * 80)

        update_interval = 5  # প্রতি ৫ টিকে সাজানো ফলাফল প্রিন্ট করুন
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ সিম্বলের সর্বশেষ টিক আপডেট করুন
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ প্রতি N টিকে সাজানো সারাংশ দেখান
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] টিক সারাংশ (স্প্রেড অনুযায়ী সাজানো):")
                print("-" * 80)
                print(f"{'র‍্যাঙ্ক':<6} {'সিম্বল':<10} {'Bid':<12} {'Ask':<12} {'স্প্রেড':<10} {'টিক':<8}")
                print("-" * 80)

                # ✅ স্প্রেড হিসাব করুন এবং সাজান
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # স্প্রেড অনুযায়ী সাজান (আরোহী - সবচেয়ে সংকীর্ণ আগে)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ সাজানো ফলাফল দেখান
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # ৪-অঙ্কের পেয়ারের জন্য
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"মোট প্রাপ্ত টিক: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## একাধিক সমসাময়িক স্ট্রিম

### উদাহরণ: একসঙ্গে একাধিক স্ট্রিম চালানো

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    একাধিক স্ট্রিমিং মেথড সমসাময়িকভাবে চালান।
    একাধিক স্ট্রিমের সঠিক ব্যবস্থাপনা দেখায়।
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ সব স্ট্রিমের জন্য একটি ক্যানসেলেশন ইভেন্ট
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """টিক ডেটা মনিটর করুন"""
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
        """ট্রেড ইভেন্ট মনিটর করুন"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] ইভেন্ট পাওয়া গেছে: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """খোলা অর্ডারের লাভ মনিটর করুন"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders}টি অর্ডার আপডেট হয়েছে")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """নির্দিষ্ট সময় পর স্বয়ংক্রিয়ভাবে বন্ধ করুন"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration} সেকেন্ড পর স্বয়ংক্রিয়ভাবে বন্ধ করা হচ্ছে...")
        cancel_event.set()

    try:
        print("একাধিক সমসাময়িক স্ট্রিম শুরু হচ্ছে...")
        print("-" * 60)

        # ✅ সব স্ট্রিম সমসাময়িকভাবে চালান
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # ৩০ সেকেন্ড পর সব বন্ধ করুন
        )

    finally:
        # ✅ নিশ্চিত করুন ক্যানসেলেশন ইভেন্ট সেট হয়েছে
        cancel_event.set()

        # ✅ সব স্ট্রিম পরিষ্কার হওয়ার জন্য অপেক্ষা করুন
        await asyncio.sleep(0.5)

        # ✅ চ্যানেল বন্ধ করুন
        try:
            await account.channel.close()
            print("[DONE] সব স্ট্রিম মসৃণভাবে বন্ধ হয়েছে")
        except Exception as e:
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## আর্কিটেকচার নোট

### MT4Account-এ Python স্ট্রিমিং কীভাবে কাজ করে

**🔑 গুরুত্বপূর্ণ বোঝাপড়া:**

**সব স্ট্রিমিং মেথড** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) অভ্যন্তরীণভাবে **একই লুকানো ব্যবস্থা** ব্যবহার করে: `execute_stream_with_reconnect`।

এজন্যই:
- while লুপের আচরণ **সব** স্ট্রিমিং অপারেশনে প্রযোজ্য
- `cancellation_event` ব্যবস্থা **সব** স্ট্রিমিং মেথডের জন্য প্রয়োজন
- সব স্ট্রিমিং অপারেশনের রিসোর্স পরিষ্কারের নিয়ম **একই**

**ব্যবহারকারীরা এটি সরাসরি দেখেন না** - আপনি `account.on_symbol_tick()` কল করলে অভ্যন্তরীণভাবে `execute_stream_with_reconnect` কল হয়, যাতে অসীম পুনঃসংযোগ লুপ থাকে।

**ডেটা প্রবাহ:**

```
ব্যবহারকারীর কোড (async for লুপ)
    ↓
Async generator (ডেটা yield করে)
    ↓
execute_stream_with_reconnect (ব্যাকগ্রাউন্ড অ্যাসিঙ্ক টাস্ক)
    ↓
gRPC ClientStream
    ↓
নেটওয়ার্ক (MT4 টার্মিনালে)
```

**ক্যানসেলেশন প্রচার:**
```
ব্যবহারকারীর কোড → cancellation_event → async generator → gRPC কল → নেটওয়ার্ক
```

**cancellation_event সেট করলে:**

1. ব্যবহারকারী নিজের কোডে `cancel_event.set()` কল করেন
2. পরের পুনরাবৃত্তিতে while লুপ শর্ত পরীক্ষা করে:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # .set() এর পর → দুই শর্তই False → লুপ বন্ধ
   ```
3. বর্তমান পুনরাবৃত্তি শেষ হয় (async for শেষ ডেটা yield করে)
4. `finally` ব্লক চলে → `stream.cancel()` gRPC স্ট্রিম বন্ধ করে ✅
5. লুপ বের হয় (নতুন স্ট্রিম তৈরি হয় না)
6. নেটওয়ার্ক সংযোগ বন্ধ হয়
7. রিসোর্স মুক্ত হয় ✅

**মূল অন্তর্দৃষ্টি:** while লুপ **প্রতিটি পুনরাবৃত্তিতে** `cancellation_event.is_set()` পরীক্ষা করে। `.set()` কল করলে বর্তমান স্ট্রিম শেষ হওয়ার পর লুপ বের হয়।

### MT4Account ক্লিনআপ ব্যবস্থা

⚠️ **গুরুত্বপূর্ণ:** এই ব্যবস্থা **সব স্ট্রিমিং মেথডের অভ্যন্তরীণ**। আপনি যেকোনো স্ট্রিমিং মেথড (`on_symbol_tick`, `on_trade` ইত্যাদি) কল করলে আসলে পেছনে `execute_stream_with_reconnect` ব্যবহার করছেন।

`execute_stream_with_reconnect` মেথডে অন্তর্নির্মিত পুনঃসংযোগ লজিক আছে, সঙ্গে স্বয়ংক্রিয় স্ট্রিম পরিষ্কার:

```python
# MT4Account-এ (প্রকৃত কাঠামো)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ জরুরি: অসীম পুনঃসংযোগ লুপ
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # ব্যবহারকারীর কাছে ডেটা yield করুন
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # নেটওয়ার্ক ত্রুটি → পুনঃসংযোগ চেষ্টা করুন
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ সবসময় বর্তমান gRPC স্ট্রিম বন্ধ করে

        # পুনঃসংযোগ লজিক
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ লুপ চলতে থাকে → নতুন স্ট্রিম তৈরি করে
        else:
            break  # শুধু এখানেই বের হয়
```

**এর অর্থ:**

✅ **এটি যা করে:**
- `finally` ব্লকে বর্তমান gRPC স্ট্রিম স্বয়ংক্রিয়ভাবে বন্ধ করে
- স্বয়ংক্রিয় পুনঃসংযোগ দিয়ে নেটওয়ার্ক ত্রুটি সামলায়
- প্রতিটি পৃথক স্ট্রিমের রিসোর্স পরিষ্কার করে

⚠️ **এটি যা করে না:**
- `cancellation_event` ছাড়া **পুনঃসংযোগ লুপ বন্ধ করা**
- **নতুন স্ট্রিম তৈরি হওয়া রোধ করা**

**গুরুত্বপূর্ণ বোঝাপড়া:**

```python
# ❌ cancellation_event ছাড়া:
async for tick in account.on_symbol_tick(["EURUSD"]):  # cancellation_event নেই!
    if count >= 10:
        break  # ব্যবহারকারী বের হন → বর্তমান স্ট্রিম বন্ধ ✅
                # কিন্তু while লুপ চলতে থাকে → নতুন স্ট্রিম তৈরি করে ❌
                # → লিক: পরিত্যক্ত স্ট্রিম চলতে থাকে

# ✅ cancellation_event সহ:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while লুপ বন্ধ করে ✅
        break               # বর্তমান স্ট্রিম বন্ধ হয় ✅
                            # → পরিষ্কার: নতুন স্ট্রিম তৈরি হয় না
```

**সারাংশ:**
- ✅ `stream.cancel()` **বর্তমান** স্ট্রিম পরিষ্কার করে
- ❌ **শুধু** `cancellation_event.set()` **পুনঃসংযোগ while লুপ** বন্ধ করে
- 🔑 **কীভাবে কাজ করে**: প্রতিটি পুনরাবৃত্তিতে `while cancellation_event is None or not cancellation_event.is_set()` পরীক্ষা করে
- 🔴 **cancellation_event ছাড়া** → while শর্ত সবসময় True → লুপ চিরকাল চলে → **লিক**
- 🔴 **cancellation_event আছে কিন্তু .set() নেই** → while শর্ত True থাকে → লুপ চিরকাল চলে → **লিক**
- ✅ **cancellation_event.set() সহ** → while শর্ত False হয় → লুপ বন্ধ → **পরিষ্কার**
- ✅ gRPC সংযোগ মুক্ত করতে **চ্যানেল বন্ধ করতেই হবে**

---

## সুপারিশ

### ✅ করুন:

1. স্ট্রিমিং মেথডে **সবসময় `cancellation_event` ব্যবহার করুন**
2. বের হওয়ার আগে **সবসময় `cancel_event.set()` কল করুন**
3. পরিষ্কারের জন্য **সবসময় `try/finally` ব্লক ব্যবহার করুন**
4. cancellation_event সেট করার পর **সবসময় ০.৫-১.০ সেকেন্ড অপেক্ষা করুন**
5. finally ব্লকে **সবসময় চ্যানেল বন্ধ করুন**: `await account.channel.close()`
6. স্বয়ংক্রিয় টাইমআউটের জন্য **`asyncio.wait_for()` ব্যবহার করুন**
7. একাধিক স্ট্রিম সমসাময়িকভাবে চালাতে **`asyncio.gather()` ব্যবহার করুন**

### ❌ করবেন না:

1. **cancellation_event ছাড়া কখনো স্ট্রিমিং শুরু করবেন না**
2. **cancellation_event সেট না করে লুপ থেকে কখনো বের হবেন না**
3. **পরিষ্কারের কোডসহ finally ব্লক কখনো ভুলবেন না**
4. **ক্যানসেলেশনের পর অপেক্ষার সময় কখনো এড়াবেন না**
5. **স্ট্রিমিংয়ের পর চ্যানেল খোলা রাখবেন না**
6. **স্ট্রিম থেকে আসা exception কখনো উপেক্ষা করবেন না**

---

## সমস্যা সমাধান ও অ্যাসিঙ্ক টাস্ক লিক

### টাস্ক লিক পরীক্ষা করা

```python
import asyncio

async def check_task_leaks():
    # স্ট্রিমিংয়ের আগে
    before = len(asyncio.all_tasks())
    print(f"আগের টাস্ক: {before}")

    # আপনার স্ট্রিমিং কোড এখানে...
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
            print(f"⚠️  সংযোগ বিচ্ছিন্ন করার সতর্কতা: {e}")

    # স্ট্রিমিংয়ের পর (পরিষ্কারের জন্য একটু অপেক্ষা করুন)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"পরের টাস্ক: {after}")
    print(f"লিক হওয়া টাস্ক: {after - before}")
    # সঠিকভাবে পরিষ্কার হলে ০-১ হওয়া উচিত

asyncio.run(check_task_leaks())
```

### পেন্ডিং টাস্ক ডিবাগ করা

```python
import asyncio

async def debug_pending_tasks():
    # সব টাস্ক নিন
    tasks = asyncio.all_tasks()

    print(f"মোট পেন্ডিং টাস্ক: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"টাস্ক {i}: {task.get_name()}")
        print(f"  কোরুটিন: {task.get_coro()}")
        print(f"  সম্পন্ন: {task.done()}")
        if not task.done():
            print(f"  ⚠️  এখনও চলছে!")
        print()
```

### সাধারণ লিক প্যাটার্ন

1. **cancellation_event ব্যবহার না করা:**
   ```python
   # ❌ লিক: স্ট্রিম কখনো বন্ধ হয় না
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event প্যারামিটার ভুলে গেছেন
       pass
   ```

2. **cancellation_event সেট না করা:**
   ```python
   # ❌ লিক: break-এর পর স্ট্রিম চলতে থাকে
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() ভুলে গেছেন
   ```

3. **চ্যানেল বন্ধ না করা:**
   ```python
   # ❌ লিক: সংযোগ খোলা থাকে
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() ভুলে গেছেন
   ```

---

## আরও দেখুন

* **[স্ট্রিমিং মেথডের ওভারভিউ](../MT4Account/MT4Account.Master.Overview.md)** - স্ট্রিমিং মেথডের পূর্ণাঙ্গ ডকুমেন্টেশন
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - টিক স্ট্রিমিং রেফারেন্স
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - ট্রেড ইভেন্ট রেফারেন্স
* **[Python asyncio ডকুমেন্টেশন](https://docs.python.org/3/library/asyncio.html)** - অফিসিয়াল asyncio নির্দেশিকা
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - অফিসিয়াল gRPC Python নির্দেশিকা

---

**মনে রাখবেন:** রিয়েল-টাইম মার্কেট ডেটার জন্য স্ট্রিম শক্তিশালী টুল, কিন্তু এগুলোর সঠিক জীবনচক্র ব্যবস্থাপনা প্রয়োজন। cancellation_event আয়ত্ত করুন, সবসময় finally ব্লকে পরিষ্কার করুন, তাহলে আপনার স্ট্রিমিং কোড মজবুত ও লিকমুক্ত থাকবে। শুভ স্ট্রিমিং! 🚀
