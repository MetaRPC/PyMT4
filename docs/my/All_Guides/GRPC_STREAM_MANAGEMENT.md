# gRPC streaming နှင့် subscription စီမံခန့်ခွဲမှု လမ်းညွှန်

> PyMT4 တွင် အချိန်နှင့်တစ်ပြေးညီ subscription များနှင့် အလုပ်လုပ်ရန် **ပြည့်စုံသော လမ်းညွှန်**

ဤစာရွက်စာတမ်းတွင် အောက်ပါအကြောင်းအရာများ ပါဝင်သည်-

- ✅ ဈေးကွက်ဒေတာ stream များကို **မှန်ကန်စွာ subscribe လုပ်နည်း**
- ✅ resource ယိုစိမ့်မှု မရှိဘဲ **subscription များကို ရပ်နည်း**
- ✅ ရိုးရှင်းသည်မှ အဆင့်မြင့်အထိ **အသုံးများသော ပုံစံများ**
- ✅ **Architecture** နှင့် ထည့်သွင်းထားသော လုံခြုံရေး ယန္တရားများ
- ✅ **ပြဿနာဖြေရှင်းခြင်း** နှင့် အကောင်းဆုံး လုပ်ထုံးလုပ်နည်းများ

---

## မာတိကာ

1. [အမြန်စတင်ရန် - ရိုးရှင်းသော subscription](#အမြန်စတင်ရန်-ရိုးရှင်းသော-subscription)
2. [ရရှိနိုင်သော streaming method များ](#ရရှိနိုင်သော-streaming-method-များ)
3. [ပြည့်စုံသော ပုံစံများ (ရိုးရှင်း → အဆင့်မြင့်)](#ပြည့်စုံသော-ပုံစံများ-ရိုးရှင်း-အဆင့်မြင့်)
4. [ပြဿနာ: stream များကို စီမံရန် လိုအပ်သည့် အကြောင်းရင်း](#ပြဿနာ-stream-များကို-စီမံရန်-လိုအပ်သည့်-အကြောင်းရင်း)
5. [ဖြေရှင်းချက်များနှင့် အကောင်းဆုံး လုပ်ထုံးလုပ်နည်းများ](#ဖြေရှင်းချက်များနှင့်-အကောင်းဆုံး-လုပ်ထုံးလုပ်နည်းများ)
6. [Enum များဖြင့် အဆင့်မြင့် ဥပမာများ](#enum-များဖြင့်-အဆင့်မြင့်-ဥပမာများ)
7. [တစ်ပြိုင်နက် stream အများအပြား](#တစ်ပြိုင်နက်-stream-အများအပြား)
8. [Architecture နှင့် လုံခြုံရေး](#architecture-မှတ်ချက်များ)
9. [ပြဿနာဖြေရှင်းခြင်း](#ပြဿနာဖြေရှင်းခြင်းနှင့်-async-task-ယိုစိမ့်မှုများ)

---

## အမြန်စတင်ရန် - ရိုးရှင်းသော subscription {#အမြန်စတင်ရန်-ရိုးရှင်းသော-subscription}

### 1️⃣ အရိုးရှင်းဆုံး ပုံစံ (အလိုအလျောက် အချိန်ကုန်)

**asyncio.wait_for ကို သုံးပါ** - သတ်မှတ်ချိန် ကုန်ပြီးနောက် အလိုအလျောက် ရပ်သည်-

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ချိတ်ဆက်မှု ပြင်ဆင်ရန်
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ ၁၀ စက္ကန့် stream လုပ်သည် - အလိုအလျောက် ရပ်သည်။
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
        print("Stream ပြီးဆုံးပါပြီ")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(main())
```

**အသုံးပြုသင့်သည့် အချိန်:** အမြန် ဥပမာများ၊ စမ်းသပ်ခြင်း၊ တိုတောင်းသော စောင့်ကြည့်မှု အစည်းအဝေးများ

---

### 2️⃣ လက်ဖြင့် ထိန်းချုပ်သော ပုံစံ

**အပြည့်အဝ ထိန်းချုပ်ရန်** - မည်သည့်အချိန် ရပ်မည်ကို သင် ဆုံးဖြတ်သည်-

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

    # ✅ ပယ်ဖျက်မှု event ဖန်တီးရန်
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"ဈေးနှုန်း: {tick.bid:.5f}")

    # နောက်ခံတွင် စောင့်ကြည့်မှု စတင်ရန်
    monitor_task = asyncio.create_task(monitor_prices())

    # ... အခြားအလုပ် လုပ်ရန် ...

    # လိုအပ်သည့်အခါ ရပ်ရန်
    await asyncio.sleep(5)
    cancel_event.set()  # stream ရပ်ရန် အချက်ပြသည်
    await asyncio.sleep(0.5)  # stream ရှင်းလင်းရန် အချိန်ပေးသည်

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(main())
```

**အသုံးပြုသင့်သည့် အချိန်:** ရေရှည် စောင့်ကြည့်ခြင်း၊ နောက်ခံ ဝန်ဆောင်မှုများ၊ production application များ

---

## ရရှိနိုင်သော streaming method များ {#ရရှိနိုင်သော-streaming-method-များ}

### MT4Account (low-level stream များ)

streaming method အားလုံးသည် ဒေတာ object များကို yield လုပ်သော **async generator** များကို ပြန်ပေးသည်။

| Method | ဖော်ပြချက် | ပြန်ပေးချက် (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | symbol များအတွက် အချိန်နှင့်တစ်ပြေးညီ ဈေးနှုန်း tick များ | `OnSymbolTickData` |
| `on_trade()` | Trade event များ (order ဖွင့်ခြင်း၊ အပ်ဒိတ်လုပ်ခြင်း၊ ဖယ်ရှားခြင်း) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | ဖွင့်ထားသော နှင့် pending order ticket များ၏ live စာရင်းများ | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | ဖွင့်ထားသော order ၏ P&L အပ်ဒိတ်များ (+ account snapshot) | `OnOpenedOrdersProfitData` |

**အားလုံးသည် ညင်သာစွာ ရပ်ရန် `cancellation_event` ပါရာမီတာကို ပံ့ပိုးသည်။**

> MT4 တွင် streaming method လေးခု ရှိသည်။ `on_trade_transaction` /
> `on_position_profit` / DOM streaming မရှိပါ — ၎င်းတို့သည် MT5 အတွက်သာ ဖြစ်သည်။

**စာရွက်စာတမ်း:**
- [Streaming method များ အကျဉ်းချုပ်](../MT4Account/MT4Account.Master.Overview.md)

**ဥပမာများ:**

- `examples/1_lowlevel/03_streaming_methods.py` - Low-level streaming ဥပမာများ
- `examples/main.py streaming` - တစ်ခုတည်းသော ဝင်ပေါက်မှတစ်ဆင့် အတူတူပင် လည်ပတ်သည်

---

## ပြည့်စုံသော ပုံစံများ (ရိုးရှင်း → အဆင့်မြင့်) {#ပြည့်စုံသော-ပုံစံများ-ရိုးရှင်း-အဆင့်မြင့်}

### ပုံစံ 1: အမြန် ဥပမာ (5-10 စက္ကန့်)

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
        # ✅ အလိုအလျောက် အချိန်ကုန် - စမ်းသပ်ရန် အကောင်းဆုံး
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"Tick #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(quick_stream_example())
# tick ၅ ခု သို့မဟုတ် ၁၀ စက္ကန့်ပြီးနောက် အလိုအလျောက် ရပ်သည် ✅
```

---

### ပုံစံ 2: event အရေအတွက် ကန့်သတ် streaming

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
                print(f"အများဆုံး event ({max_events}) ရောက်ရှိပြီ - ရပ်နေသည်")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ညင်သာစွာ ရှင်းလင်းရန် စောင့်သည်
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(event_limited_streaming())
```

---

### ပုံစံ 3: အခြေအနေအလိုက် ရပ်ခြင်း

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
        # ✅ သတ်မှတ်ထားသော အခြေအနေ ပြည့်မီသည့်အခါ ရပ်သည်
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"ဈေးနှုန်း: {tick.bid:.5f}")

            # ဈေးနှုန်းသည် သတ်မှတ်တန်ဖိုးကို ကျော်လွန်ပါက ရပ်သည်
            if tick.bid > 1.10000:
                print("ပစ်မှတ်ဈေးနှုန်း ရောက်ရှိပါပြီ။")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(condition_based_stop())
```

---

### ပုံစံ 4: လက်ဖြင့် ထိန်းချုပ်သော နောက်ခံ ဝန်ဆောင်မှု

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """နောက်ခံတွင် စောင့်ကြည့်မှု စတင်ရန်"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """အတွင်းပိုင်း စောင့်ကြည့်မှု loop"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """tick တစ်ခုချင်းစီကို လုပ်ဆောင်ရန်"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # သင့် logic ကို ဤနေရာတွင် ရေးပါ...

    async def stop(self):
        """စောင့်ကြည့်မှုကို ညင်သာစွာ ရပ်ရန်"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # ရှင်းလင်းရန် အချိန်ပေးသည်
            await self.task

# အသုံးပြုပုံ:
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

    print("စောင့်ကြည့်နေသည်... ရပ်ရန် Ctrl+C နှိပ်ပါ")
    await asyncio.sleep(30)  # ၃၀ စက္ကန့် စောင့်ကြည့်သည်

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(main())
```

---

## ပြဿနာ: stream များကို စီမံရန် လိုအပ်သည့် အကြောင်းရင်း {#ပြဿနာ-stream-များကို-စီမံရန်-လိုအပ်သည့်-အကြောင်းရင်း}

PyMT4 တွင် gRPC streaming နှင့် အလုပ်လုပ်သည့်အခါ stream ၏ သက်တမ်းစက်ဝန်းကို နားလည်ရန် အရေးကြီးသည်-

**Stream subscription များ** (`on_symbol_tick`၊ `on_trade` စသည်) သည် **ကွန်ရက်ချိတ်ဆက်မှုပါသော လက်ရှိ async task များ** ဖြစ်ပြီး ရှင်းလင်းစွာ မရပ်မချင်း ဆက်လက် လည်ပတ်နေသည်။

---

## ပြဿနာ ရှင်းလင်းချက် {#ဖြေရှင်းချက်များနှင့်-အကောင်းဆုံး-လုပ်ထုံးလုပ်နည်းများ}

### မှန်ကန်စွာ မရှင်းလင်းပါက ဖြစ်ပေါ်လာမည့် အရာ

```python
# ❌ မကောင်း: stream သည် အမြဲ လည်ပတ်နေသည်
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ ပြဿနာ: stream သည် နောက်ခံတွင် ဆက်လက် လည်ပတ်နေသည်။
                   # ❌ ပြဿနာ: gRPC ချိတ်ဆက်မှု မပိတ်ရသေးပါ။

    # ❌ Stream သည် resource များကို ဆက်လက် သုံးစွဲနေသည်
    # ❌ ကွန်ရက်ချိတ်ဆက်မှု ဖွင့်ထားဆဲ ဖြစ်သည်
    # ❌ Memory သည် တဖြည်းဖြည်း စုပုံလာသည်
```

**ရလဒ်:**

- နောက်ခံ async task သည် resource များကို ဆက်လက် သုံးစွဲနေသည်
- MT4 terminal သည် အပ်ဒိတ်များကို ဆက်လက် ပို့နေသည်
- **Async task ယိုစိမ့်မှု** - task များသည် event loop တွင် စုပုံလာသည်
- ကွန်ရက်ချိတ်ဆက်မှု ဖွင့်ထားဆဲ ဖြစ်သည်
- စွန့်ပစ်ထားသော stream အများအပြား = **ပြင်းထန်သော resource ယိုစိမ့်မှု**

---

## ဖြေရှင်းချက်များနှင့် အကောင်းဆုံး လုပ်ထုံးလုပ်နည်းများ {#enum-များဖြင့်-အဆင့်မြင့်-ဥပမာများ}

## ဖြေရှင်းချက် 1: cancellation_event ကို အမြဲသုံးပါ ✅ {#တစ်ပြိုင်နက်-stream-အများအပြား}

### ပုံစံ 1: cancellation_event ကို စောစီးစွာ ဖန်တီးပါ

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ အရေးကြီး: ပယ်ဖျက်မှု event ဖန်တီးရန်
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ stream သို့ ပေးပို့ရန်
        ):
            tick = tick_data.symbol_tick
            print(f"ဈေးနှုန်း: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ မှန်ကန်: ရပ်ရန် အချက်ပြသည်
                break

    finally:
        # ✅ အရေးကြီး: stream ရှင်းလင်းရန် အချိန်ပေးရန်
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(proper_cancellation())
```

### ပုံစံ 2: asyncio.wait_for ဖြင့် အချိန်ကန့်သတ်ခြင်း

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
                print(f"ဈေးနှုန်း: {tick_data.symbol_tick.bid:.5f}")

        # ✅ ၃၀ စက္ကန့်ပြီးနောက် အလိုအလျောက် ရပ်သည်
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("Stream သည် အချိန်ကုန်သွားပါပြီ")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(timeout_pattern())
```

---

## ဖြေရှင်းချက် 2: finally block တွင် အမြဲ ရှင်းလင်းပါ ✅ {#architecture-မှတ်ချက်များ}

**အရေးကြီး:** channel ကို အမြဲပိတ်ပြီး stream ရှင်းလင်းမှုကို စောင့်ပါ

### ✅ မှန်ကန်သည် - မှန်ကန်သော ရှင်းလင်းခြင်း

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
            # ဒေတာကို လုပ်ဆောင်ရန်...
            pass

    finally:
        # ✅ အရေးကြီး: မှန်ကန်သော ရှင်းလင်းမှု အစဉ်
        # အဆင့် 1: stream အားလုံးကို ရပ်ရန် အချက်ပြသည်
        cancel_event.set()

        # အဆင့် 2: ညင်သာစွာ ရှင်းလင်းရန် စောင့်သည် (0.5-1.0 စက္ကန့်)
        await asyncio.sleep(0.5)

        # အဆင့် 3: gRPC channel ကို ပိတ်သည်
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(proper_cleanup())
```

---

## streaming တွင် အဖြစ်များသော အမှားများ {#ပြဿနာဖြေရှင်းခြင်းနှင့်-async-task-ယိုစိမ့်မှုများ}

### ❌ အမှား 1: cancellation event မရှိခြင်း

```python
# ❌ မှား: stream ကို ညင်သာစွာ ရပ်ရန် နည်းလမ်း မရှိ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # ရပ်လိုပါက - ညင်သာစွာ မရပ်နိုင်ပါ။
```

**ပြင်ဆင်ချက်:**
```python
# ✅ မှန်ကန်: မည်သည့်အချိန်မဆို ညင်သာစွာ ရပ်နိုင်သည်
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # ယခု ရပ်ရန် cancel_event.set() ကို ခေါ်နိုင်သည်
```

---

### ❌ အမှား 2: ရှင်းလင်းခြင်းမရှိဘဲ break လုပ်ခြင်း

```python
# ❌ မှား: Break သည် resource များကို မရှင်းလင်းပါ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Stream ဆက်လက် လည်ပတ်နေသည်။

    # ❌ ရှင်းလင်းမှု မရှိ - resource များ ယိုစိမ့်သည်။
```

**ပြင်ဆင်ချက်:**
```python
# ✅ မှန်ကန်: finally တွင် မှန်ကန်စွာ ရှင်းလင်းသည်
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
        await asyncio.sleep(0.5)  # ✅ ရှင်းလင်းရန် အချိန်
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")
```

---

### ❌ အမှား 3: channel မပိတ်ခြင်း

```python
# ❌ မှား: channel ကို ဘယ်တော့မှ မပိတ်ပါ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # လုပ်ဆောင်ရန်...
        pass

    # ❌ channel ပိတ်ရန် မေ့သွားသည် - ချိတ်ဆက်မှု ယိုစိမ့်သည်။
```

**ပြင်ဆင်ချက်:**
```python
# ✅ မှန်ကန်: finally တွင် အမြဲ ပိတ်ပါ
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # လုပ်ဆောင်ရန်...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ အရေးကြီး: အမြဲ ပိတ်ပါ
```

---

## Enum များဖြင့် အဆင့်မြင့် ဥပမာများ

### ဥပမာ 1: trade event များကို စောင့်ကြည့်ခြင်း

`on_trade` သည် `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) နှင့်
`event_data` payload (`OnTadeEventData`) ပါသော `OnTradeData` ကို yield လုပ်သည်။ payload တွင် စာရင်းလေးခု ရှိသည်- `new_orders`၊
`updated_orders`၊ `removed_orders` နှင့် `new_history_orders`။ order တစ်ခုချင်းစီတွင်
`type` field (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`၊ `SUB_OP_SELL`၊ …) ပါသည်။

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """Trade event များကို စောင့်ကြည့်ပြီး protobuf enum များဖြင့် order လုပ်ဆောင်မှုကို အညွှန်းတပ်ရန်။"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ လုပ်ဆောင်မှု အမျိုးအစား enum တန်ဖိုးများ (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("Trade event များကို စောင့်ကြည့်နေသည်...")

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
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(monitor_trade_events())
```

---

### ဥပမာ 2: ဖွင့်ထားသော order များကို အမြတ်အလိုက် စီခြင်း

`on_opened_orders_profit` သည် `OnOpenedOrdersProfitData` ကို yield လုပ်သည်။ အပ်ဒိတ်လုပ်ထားသော order များသည်
`opened_orders_with_profit_updated` တွင် ရှိပြီး အရာတစ်ခုချင်းစီတွင် `ticket`၊ `symbol`၊
`order_profit`၊ `lots`၊ `type` စသည်တို့ ပါသည်။

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """ဖွင့်ထားသော order ၏ P&L ကို စောင့်ကြည့်ပြီး အမြတ်အလိုက် စီရန်။"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("ဖွင့်ထားသော order များကို စောင့်ကြည့်နေသည် (အမြတ်အလိုက် စီထားသည်)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ အပ်ဒိတ်လုပ်ထားသော order အားလုံးကို စုဆောင်းရန်
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ အမြတ်အလိုက် စီရန် (အဆင်း - အနိုင်ရသူများ ရှေ့တွင်)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] ဖွင့်ထားသော order စုစုပေါင်း: {len(orders_sorted)}")
            print(f"{'Symbol':<10} {'Ticket':<10} {'အမြတ်':<12} {'အခြေအနေ':<10}")
            print("-" * 60)

            # ✅ အနိုင်ရဆုံး ၅ ခုနှင့် အရှုံးအများဆုံး ၅ ခုကို ပြရန်
            for o in orders_sorted[:5]:  # အနိုင်ရဆုံး ၅ ခု
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... အလယ်ပိုင်း order များကို ချန်လှပ်ထားသည် ...")

            for o in orders_sorted[-5:]:  # အရှုံးအများဆုံး ၅ ခု
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ စာရင်းအင်း တွက်ချက်ရန်
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"စုစုပေါင်း P&L: {total_profit:+.2f} | အနိုင်ရသူ: {winners} | အရှုံးခံရသူ: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### ဥပမာ 3: လုပ်ဆောင်မှု အမျိုးအစားအလိုက် pending order များ စစ်ထုတ်ခြင်း

MT4 order များတွင် လုပ်ဆောင်မှု **type** (`SUB_ORDER_OPERATION_TYPE`) ပါပြီး MT5 ပုံစံ
order *state* မဟုတ်ပါ။ pending order များကို ရွေးရန် `SUB_OP_*LIMIT` / `SUB_OP_*STOP` တန်ဖိုးများကို သုံးပြီး
SL/TP ပြောင်းလဲမှုများအတွက် `updated_orders` (တစ်ခုချင်းစီတွင် `previous` / `current` ပါသည်) ကို ဖတ်ပါ။

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """Trade event များကို စောင့်ကြည့်ပြီး pending (limit/stop) order များကို ရွေးရန်။"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Pending လုပ်ဆောင်မှု အမျိုးအစား enum တန်ဖိုးများ
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("Pending order များကို စောင့်ကြည့်နေသည်...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ order အသစ်များ - pending များကိုသာ ထားရန်
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ အပ်ဒိတ်လုပ်ထားသော order များ - SL/TP ပြောင်းလဲမှုများကို အစီရင်ခံရန်
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ ဖယ်ရှားထားသော order များ (fill ဖြစ်ပြီး သို့မဟုတ် ပယ်ဖျက်ပြီး)
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(filter_pending_orders())
```

---

### ဥပမာ 4: symbol အများအပြား၏ tick များကို စုစည်း၍ စီခြင်း

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    symbol အများအပြားမှ tick များကို စုစည်းပြီး spread အလိုက် စီရန်။
    symbol အများအပြားဖြင့် အဆင့်မြင့် ဒေတာ လုပ်ဆောင်မှုကို ပြသည်။
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ symbol တစ်ခုချင်းစီအတွက် နောက်ဆုံး tick ကို ခြေရာခံရန်
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"symbol {len(symbols)} ခုကို စောင့်ကြည့်နေပြီး spread အလိုက် စီနေသည်...")
        print("-" * 80)

        update_interval = 5  # tick ၅ ခုတိုင်း စီထားသော ရလဒ်များကို ပရင့်ထုတ်သည်
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ symbol အတွက် နောက်ဆုံး tick ကို အပ်ဒိတ်လုပ်ရန်
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ tick N ခုတိုင်း စီထားသော အကျဉ်းချုပ်ကို ပြရန်
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Tick အကျဉ်းချုပ် (spread အလိုက် စီထားသည်):")
                print("-" * 80)
                print(f"{'အဆင့်':<6} {'Symbol':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'Ticks':<8}")
                print("-" * 80)

                # ✅ spread များကို တွက်ချက်ပြီး စီရန်
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # spread အလိုက် စီရန် (အတက် - အကျဉ်းဆုံး ရှေ့တွင်)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ စီထားသော ရလဒ်များကို ပြရန်
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # ဂဏန်း ၄ လုံး pair များအတွက်
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"လက်ခံရရှိသော tick စုစုပေါင်း: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## တစ်ပြိုင်နက် stream အများအပြား

### ဥပမာ: stream အများအပြားကို တစ်ပြိုင်နက် လည်ပတ်ခြင်း

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    streaming method အများအပြားကို တစ်ပြိုင်နက် လည်ပတ်ရန်။
    stream အများအပြားကို မှန်ကန်စွာ စီမံပုံကို ပြသည်။
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ stream အားလုံးအတွက် ပယ်ဖျက်မှု event တစ်ခုတည်း
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """tick ဒေတာကို စောင့်ကြည့်ရန်"""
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
        """trade event များကို စောင့်ကြည့်ရန်"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] Event လက်ခံရရှိသည်: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """ဖွင့်ထားသော order ၏ အမြတ်များကို စောင့်ကြည့်ရန်"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] order {total_orders} ခု အပ်ဒိတ်လုပ်ပြီး")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """သတ်မှတ်ချိန်ပြီးနောက် အလိုအလျောက် ရပ်ရန်"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration} စက္ကန့်ပြီးနောက် အလိုအလျောက် ရပ်နေသည်...")
        cancel_event.set()

    try:
        print("တစ်ပြိုင်နက် stream အများအပြားကို စတင်နေသည်...")
        print("-" * 60)

        # ✅ stream အားလုံးကို တစ်ပြိုင်နက် လည်ပတ်ရန်
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # ၃၀ စက္ကန့်ပြီးနောက် အားလုံး ရပ်သည်
        )

    finally:
        # ✅ ပယ်ဖျက်မှု event ကို သတ်မှတ်ထားကြောင်း သေချာစေရန်
        cancel_event.set()

        # ✅ stream အားလုံး ရှင်းလင်းရန် စောင့်ရန်
        await asyncio.sleep(0.5)

        # ✅ channel ကို ပိတ်ရန်
        try:
            await account.channel.close()
            print("[DONE] stream အားလုံး ညင်သာစွာ ရပ်ပြီးပါပြီ")
        except Exception as e:
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## Architecture မှတ်ချက်များ

### MT4Account တွင် Python streaming အလုပ်လုပ်ပုံ

**🔑 အရေးကြီးသော နားလည်မှု:**

**streaming method အားလုံး** (`on_symbol_tick`၊ `on_trade`၊ `on_opened_orders_tickets`၊ `on_opened_orders_profit`) သည် အတွင်းပိုင်းတွင် **တူညီသော ဖုံးကွယ်ထားသည့် ယန္တရား** ကို သုံးသည်- `execute_stream_with_reconnect`။

ဤအကြောင်းကြောင့်-
- while loop အပြုအမူသည် streaming လုပ်ဆောင်မှု **အားလုံး** အတွက် သက်ရောက်သည်
- `cancellation_event` ယန္တရားသည် streaming method **အားလုံး** အတွက် လိုအပ်သည်
- resource ရှင်းလင်းမှု စည်းမျဉ်းများသည် streaming လုပ်ဆောင်မှု အားလုံးအတွက် **တူညီသည်**

**အသုံးပြုသူများသည် ဤအရာကို တိုက်ရိုက် မမြင်ရပါ** - `account.on_symbol_tick()` ကို ခေါ်သည့်အခါ အတွင်းပိုင်းတွင် အဆုံးမရှိ ပြန်ချိတ်ဆက်မှု loop ပါသော `execute_stream_with_reconnect` ကို ခေါ်သည်။

**ဒေတာ စီးဆင်းမှု:**

```
အသုံးပြုသူ ကုဒ် (async for loop)
    ↓
Async generator (ဒေတာကို yield လုပ်သည်)
    ↓
execute_stream_with_reconnect (နောက်ခံ async task)
    ↓
gRPC ClientStream
    ↓
ကွန်ရက် (MT4 terminal သို့)
```

**ပယ်ဖျက်မှု ပျံ့နှံ့ပုံ:**
```
အသုံးပြုသူ ကုဒ် → cancellation_event → async generator → gRPC ခေါ်ဆိုမှု → ကွန်ရက်
```

**cancellation_event ကို သတ်မှတ်သည့်အခါ:**

1. အသုံးပြုသူသည် မိမိကုဒ်တွင် `cancel_event.set()` ကို ခေါ်သည်
2. While loop သည် နောက် iteration တွင် အခြေအနေကို စစ်သည်-
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # .set() ပြီးနောက် → အခြေအနေ နှစ်ခုလုံး False → loop ရပ်သည်
   ```
3. လက်ရှိ iteration ပြီးဆုံးသည် (async for သည် နောက်ဆုံး ဒေတာကို yield လုပ်သည်)
4. `finally` block လည်ပတ်သည် → `stream.cancel()` သည် gRPC stream ကို ပိတ်သည် ✅
5. Loop ထွက်သည် (stream အသစ်များ မဖန်တီးတော့ပါ)
6. ကွန်ရက်ချိတ်ဆက်မှု ပိတ်သည်
7. Resource များ လွတ်မြောက်သည် ✅

**အဓိက အချက်:** While loop သည် **iteration တိုင်းတွင်** `cancellation_event.is_set()` ကို စစ်သည်။ `.set()` ကို ခေါ်ခြင်းဖြင့် လက်ရှိ stream ပြီးဆုံးပြီးနောက် loop ထွက်သည်။

### MT4Account ရှင်းလင်းမှု ယန္တရား

⚠️ **အရေးကြီး:** ဤယန္တရားသည် **streaming method အားလုံး၏ အတွင်းပိုင်း** ဖြစ်သည်။ streaming method တစ်ခုခု (`on_symbol_tick`၊ `on_trade` စသည်) ကို ခေါ်သည့်အခါ နောက်ကွယ်တွင် `execute_stream_with_reconnect` ကို အမှန်တကယ် သုံးနေခြင်း ဖြစ်သည်။

`execute_stream_with_reconnect` method တွင် stream ကို အလိုအလျောက် ရှင်းလင်းသော ပြန်ချိတ်ဆက်မှု logic ထည့်သွင်းထားသည်-

```python
# MT4Account အတွင်း (အမှန်တကယ် ဖွဲ့စည်းပုံ)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ အရေးကြီး: အဆုံးမရှိ ပြန်ချိတ်ဆက်မှု loop
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # အသုံးပြုသူထံ ဒေတာ yield လုပ်ရန်
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # ကွန်ရက် အမှား → ပြန်ချိတ်ဆက်ရန် ကြိုးစားသည်
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ လက်ရှိ gRPC stream ကို အမြဲ ပိတ်သည်

        # ပြန်ချိတ်ဆက်မှု logic
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ Loop ဆက်လက် လည်ပတ်သည် → stream အသစ် ဖန်တီးသည်
        else:
            break  # ဤနေရာတွင်သာ ထွက်သည်
```

**ဤအဓိပ္ပာယ်မှာ:**

✅ **လုပ်ဆောင်သည့် အရာများ:**
- လက်ရှိ gRPC stream ကို အလိုအလျောက် ပိတ်သည် (`finally` block တွင်)
- ကွန်ရက် အမှားများကို အလိုအလျောက် ပြန်ချိတ်ဆက်ခြင်းဖြင့် ကိုင်တွယ်သည်
- stream တစ်ခုချင်းစီအတွက် resource များကို ရှင်းလင်းသည်

⚠️ **မလုပ်ဆောင်သည့် အရာများ:**
- `cancellation_event` မရှိဘဲ **ပြန်ချိတ်ဆက်မှု loop ကို ရပ်ခြင်း**
- **stream အသစ်များ** ဖန်တီးခြင်းကို **တားဆီးခြင်း**

**အရေးကြီးသော နားလည်မှု:**

```python
# ❌ cancellation_event မရှိဘဲ:
async for tick in account.on_symbol_tick(["EURUSD"]):  # cancellation_event မရှိပါ။
    if count >= 10:
        break  # အသုံးပြုသူ break လုပ်သည် → လက်ရှိ stream ပိတ်သည် ✅
                # သို့သော် while loop ဆက်လက် လည်ပတ်သည် → stream အသစ် ဖန်တီးသည် ❌
                # → ယိုစိမ့်မှု: ပိုင်ရှင်မဲ့ stream ဆက်လက် လည်ပတ်နေသည်

# ✅ cancellation_event ရှိလျှင်:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while loop ကို ရပ်သည် ✅
        break               # လက်ရှိ stream ပိတ်သည် ✅
                            # → သန့်ရှင်း: stream အသစ်များ မဖန်တီးပါ
```

**အဓိက အနှစ်ချုပ်:**
- ✅ `stream.cancel()` သည် **လက်ရှိ** stream ကို ရှင်းလင်းသည်
- ❌ **`cancellation_event.set()` သာလျှင်** **ပြန်ချိတ်ဆက်မှု while loop** ကို ရပ်သည်
- 🔑 **အလုပ်လုပ်ပုံ**: `while cancellation_event is None or not cancellation_event.is_set()` သည် iteration တိုင်းတွင် စစ်သည်
- 🔴 **cancellation_event မရှိ** → while အခြေအနေသည် အမြဲ True → loop အမြဲ လည်ပတ်သည် → **ယိုစိမ့်မှု**
- 🔴 **cancellation_event ရှိသော်လည်း .set() မလုပ်** → while အခြေအနေသည် True အဖြစ် ကျန်သည် → loop အမြဲ လည်ပတ်သည် → **ယိုစိမ့်မှု**
- ✅ **cancellation_event.set() လုပ်လျှင်** → while အခြေအနေသည် False ဖြစ်သည် → loop ရပ်သည် → **သန့်ရှင်း**
- ✅ gRPC ချိတ်ဆက်မှုကို လွှတ်ရန် **channel ကို ပိတ်ရမည်**

---

## အကြံပြုချက်များ

### ✅ လုပ်သင့်သည်များ:

1. streaming method များနှင့် **`cancellation_event` ကို အမြဲသုံးပါ**
2. ထွက်ခွာမီ **`cancel_event.set()` ကို အမြဲခေါ်ပါ**
3. ရှင်းလင်းရန် **`try/finally` block များကို အမြဲသုံးပါ**
4. cancellation_event သတ်မှတ်ပြီးနောက် **0.5-1.0 စက္ကန့် အမြဲစောင့်ပါ**
5. finally block တွင် **channel ကို အမြဲပိတ်ပါ**: `await account.channel.close()`
6. အလိုအလျောက် အချိန်ကန့်သတ်ရန် **`asyncio.wait_for()` ကို သုံးပါ**
7. stream အများအပြားကို တစ်ပြိုင်နက် လည်ပတ်ရန် **`asyncio.gather()` ကို သုံးပါ**

### ❌ မလုပ်သင့်သည်များ:

1. **cancellation_event မရှိဘဲ streaming ကို ဘယ်တော့မှ မစတင်ပါနှင့်**
2. **cancellation_event မသတ်မှတ်ဘဲ loop မှ ဘယ်တော့မှ မထွက်ပါနှင့်**
3. ရှင်းလင်းရေး ကုဒ်ပါသော **finally block ကို ဘယ်တော့မှ မမေ့ပါနှင့်**
4. ပယ်ဖျက်ပြီးနောက် **စောင့်ဆိုင်းချိန်ကို ဘယ်တော့မှ မကျော်ပါနှင့်**
5. streaming ပြီးနောက် **channel ကို ဖွင့်ထားခြင်း ဘယ်တော့မှ မထားပါနှင့်**
6. stream များမှ **exception များကို ဘယ်တော့မှ လျစ်လျူမရှုပါနှင့်**

---

## ပြဿနာဖြေရှင်းခြင်းနှင့် async task ယိုစိမ့်မှုများ

### task ယိုစိမ့်မှု စစ်ဆေးခြင်း

```python
import asyncio

async def check_task_leaks():
    # streaming မလုပ်မီ
    before = len(asyncio.all_tasks())
    print(f"မလုပ်မီ task များ: {before}")

    # သင့် streaming ကုဒ်ကို ဤနေရာတွင် ထည့်ပါ...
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
            print(f"⚠️  ချိတ်ဆက်မှု ဖြတ်တောက်ခြင်း သတိပေးချက်: {e}")

    # streaming ပြီးနောက် (ရှင်းလင်းရန် အနည်းငယ် စောင့်ပါ)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"ပြီးနောက် task များ: {after}")
    print(f"ယိုစိမ့်သော task များ: {after - before}")
    # မှန်ကန်စွာ ရှင်းလင်းပြီးပါက 0-1 ဖြစ်သင့်သည်

asyncio.run(check_task_leaks())
```

### ဆိုင်းငံ့နေသော task များ debug လုပ်ခြင်း

```python
import asyncio

async def debug_pending_tasks():
    # task အားလုံးကို ရယူရန်
    tasks = asyncio.all_tasks()

    print(f"ဆိုင်းငံ့နေသော task စုစုပေါင်း: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"Task {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  ပြီးဆုံး: {task.done()}")
        if not task.done():
            print(f"  ⚠️  ဆက်လက် လည်ပတ်နေသည်။")
        print()
```

### အဖြစ်များသော ယိုစိမ့်မှု ပုံစံများ

1. **cancellation_event မသုံးခြင်း:**
   ```python
   # ❌ ယိုစိမ့်မှု: stream ဘယ်တော့မှ မရပ်ပါ
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event ပါရာမီတာ မေ့သွားသည်
       pass
   ```

2. **cancellation_event မသတ်မှတ်ခြင်း:**
   ```python
   # ❌ ယိုစိမ့်မှု: break ပြီးနောက် stream ဆက်လက် လည်ပတ်သည်
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() မေ့သွားသည်
   ```

3. **channel မပိတ်ခြင်း:**
   ```python
   # ❌ ယိုစိမ့်မှု: ချိတ်ဆက်မှု ဖွင့်ထားဆဲ
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() မေ့သွားသည်
   ```

---

## ဆက်လက်ကြည့်ရန်

* **[Streaming method များ အကျဉ်းချုပ်](../MT4Account/MT4Account.Master.Overview.md)** - streaming method စာရွက်စာတမ်း အပြည့်အစုံ
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Tick streaming ကိုးကားချက်
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - Trade event ကိုးကားချက်
* **[Python asyncio စာရွက်စာတမ်း](https://docs.python.org/3/library/asyncio.html)** - တရားဝင် asyncio လမ်းညွှန်
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - တရားဝင် gRPC Python လမ်းညွှန်

---

**မှတ်ထားပါ:** Stream များသည် အချိန်နှင့်တစ်ပြေးညီ ဈေးကွက်ဒေတာအတွက် အစွမ်းထက်သော ကိရိယာများ ဖြစ်သော်လည်း သက်တမ်းစက်ဝန်းကို မှန်ကန်စွာ စီမံရန် လိုအပ်သည်။ cancellation_event ကို ကျွမ်းကျင်စွာ သုံးပြီး finally block များတွင် အမြဲ ရှင်းလင်းပါက သင့် streaming ကုဒ်သည် ခိုင်မာပြီး ယိုစိမ့်မှု ကင်းမည်။ ပျော်ရွှင်စွာ streaming လုပ်ပါ။ 🚀
