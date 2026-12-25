# gRPC Streaming மற்றும் Subscription மேலாண்மை வழிகாட்டி

> PyMT4-இல் நேரடி subscription-களுடன் பணிபுரிய **முழுமையான வழிகாட்டி**

இந்த ஆவணம் பின்வருவனவற்றை உள்ளடக்குகிறது:

- ✅ சந்தைத் தரவு stream-களுக்கு **சரியாக subscribe செய்வது எப்படி**
- ✅ வளக் கசிவு இல்லாமல் **subscription-களை நிறுத்துவது எப்படி**
- ✅ எளியதிலிருந்து மேம்பட்டது வரையிலான **பொதுவான முறைகள்**
- ✅ **கட்டமைப்பு** மற்றும் உள்ளமைந்த பாதுகாப்புப் பொறிமுறைகள்
- ✅ **சிக்கல் தீர்வு** மற்றும் சிறந்த நடைமுறைகள்

---

## உள்ளடக்கம் {#விரைவு-தொடக்கம்-எளிய-subscription}

1. [விரைவு தொடக்கம் - எளிய Subscription](#விரைவு-தொடக்கம்-எளிய-subscription)
2. [கிடைக்கும் Streaming முறைகள்](#கிடைக்கும்-streaming-முறைகள்)
3. [முழுமையான முறைகள் (எளிய → மேம்பட்ட)](#முழுமையான-முறைகள்-எளிய-மேம்பட்ட)
4. [சிக்கல்: Stream-களுக்கு ஏன் மேலாண்மை தேவை](#சிக்கல்-stream-களுக்கு-ஏன்-மேலாண்மை-தேவை)
5. [தீர்வுகள் மற்றும் சிறந்த நடைமுறைகள்](#தீர்வுகள்-மற்றும்-சிறந்த-நடைமுறைகள்)
6. [Enum-களுடன் மேம்பட்ட எடுத்துக்காட்டுகள்](#enum-களுடன்-மேம்பட்ட-எடுத்துக்காட்டுகள்)
7. [பல ஒரேநேர Stream-கள்](#பல-ஒரேநேர-stream-கள்)
8. [கட்டமைப்பு மற்றும் பாதுகாப்பு](#கட்டமைப்பு-குறிப்புகள்)
9. [சிக்கல் தீர்வு](#சிக்கல்-தீர்வு-மற்றும்-async-பணி-கசிவுகள்)

---

## விரைவு தொடக்கம் - எளிய Subscription {#கிடைக்கும்-streaming-முறைகள்}

### 1️⃣ எளிய முறை (தானியங்கி timeout)

**asyncio.wait_for பயன்படுத்துங்கள்** - நேரம் முடிந்ததும் தானாக நிறுத்தும்:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # இணைப்பை அமைக்கவும்
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 10 வினாடிகள் stream - தானாக நிறுத்தும்!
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
        print("Stream முடிந்தது")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(main())
```

**எப்போது பயன்படுத்தலாம்:** விரைவு எடுத்துக்காட்டுகள், சோதனை, குறுகிய கண்காணிப்பு அமர்வுகள்

---

### 2️⃣ கைமுறை கட்டுப்பாட்டு முறை

**முழுக் கட்டுப்பாட்டிற்கு** - எப்போது நிறுத்துவது என்பதை நீங்களே முடிவு செய்யுங்கள்:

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

    # ✅ ரத்து நிகழ்வை உருவாக்கவும்
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"விலை: {tick.bid:.5f}")

    # பின்னணியில் கண்காணிப்பைத் தொடங்கவும்
    monitor_task = asyncio.create_task(monitor_prices())

    # ... பிற பணியைச் செய்யவும் ...

    # தேவைப்படும்போது நிறுத்தவும்
    await asyncio.sleep(5)
    cancel_event.set()  # stream-ஐ நிறுத்த சமிக்ஞை அனுப்பவும்
    await asyncio.sleep(0.5)  # stream சுத்தம் செய்ய நேரம் கொடுக்கவும்

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(main())
```

**எப்போது பயன்படுத்தலாம்:** நீண்டகால கண்காணிப்பு, பின்னணி சேவைகள், production பயன்பாடுகள்

---

## கிடைக்கும் Streaming முறைகள் {#முழுமையான-முறைகள்-எளிய-மேம்பட்ட}

### MT4Account (கீழ்நிலை Stream-கள்)

அனைத்து streaming முறைகளும் தரவுப் பொருள்களை yield செய்யும் **async generator**-களைத் திருப்பி அளிக்கின்றன.

| முறை | விளக்கம் | திருப்பி அளிப்பது (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | symbol-களுக்கான நேரடி விலை tick-கள் | `OnSymbolTickData` |
| `on_trade()` | வர்த்தக நிகழ்வுகள் (order திறப்பு, புதுப்பிப்பு, நீக்கம்) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | திறந்த மற்றும் pending order ticket-களின் நேரடிப் பட்டியல்கள் | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | திறந்த order P&L புதுப்பிப்புகள் (+ கணக்கு snapshot) | `OnOpenedOrdersProfitData` |

**அனைத்தும் சீரான நிறுத்தத்திற்கு `cancellation_event` அளவுருவை ஆதரிக்கின்றன.**

> MT4-இல் நான்கு streaming முறைகள் உள்ளன. `on_trade_transaction` /
> `on_position_profit` / DOM streaming இல்லை — அவை MT5-க்கு மட்டும்.

**ஆவணங்கள்:**
- [Streaming முறைகள் மேலோட்டம்](../MT4Account/MT4Account.Master.Overview.md)

**எடுத்துக்காட்டுகள்:**

- `examples/1_lowlevel/03_streaming_methods.py` - கீழ்நிலை streaming எடுத்துக்காட்டுகள்
- `examples/main.py streaming` - ஒரே நுழைவுப் புள்ளி வழியாக அதையே இயக்கும்

---

## முழுமையான முறைகள் (எளிய → மேம்பட்ட) {#சிக்கல்-stream-களுக்கு-ஏன்-மேலாண்மை-தேவை}

### முறை 1: விரைவு எடுத்துக்காட்டு (5-10 வினாடிகள்)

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
        # ✅ தானியங்கி timeout - சோதனைக்கு ஏற்றது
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
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(quick_stream_example())
# 5 tick-கள் அல்லது 10 வினாடிகளுக்குப் பிறகு தானாக நிறுத்தும் ✅
```

---

### முறை 2: நிகழ்வு எண்ணிக்கை வரம்புடன் Streaming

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
                print(f"அதிகபட்ச நிகழ்வுகள் ({max_events}) எட்டப்பட்டன - நிறுத்துகிறது")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # சீரான சுத்தத்திற்காகக் காத்திருக்கவும்
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(event_limited_streaming())
```

---

### முறை 3: நிபந்தனை அடிப்படையிலான நிறுத்தம்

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
        # ✅ குறிப்பிட்ட நிபந்தனை நிறைவேறும்போது நிறுத்தவும்
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"விலை: {tick.bid:.5f}")

            # விலை வரம்பைக் கடந்தால் நிறுத்தவும்
            if tick.bid > 1.10000:
                print("இலக்கு விலை எட்டப்பட்டது!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(condition_based_stop())
```

---

### முறை 4: கைமுறை கட்டுப்பாட்டுடன் பின்னணி சேவை

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """பின்னணியில் கண்காணிப்பைத் தொடங்கவும்"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """உள் கண்காணிப்பு சுழற்சி"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """ஒவ்வொரு tick-ஐயும் செயலாக்கவும்"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # உங்கள் தர்க்கம் இங்கே...

    async def stop(self):
        """கண்காணிப்பைச் சீராக நிறுத்தவும்"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # சுத்தம் செய்ய நேரம் கொடுக்கவும்
            await self.task

# பயன்பாடு:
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

    print("கண்காணிக்கிறது... நிறுத்த Ctrl+C அழுத்தவும்")
    await asyncio.sleep(30)  # 30 வினாடிகள் கண்காணிக்கவும்

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(main())
```

---

## சிக்கல்: Stream-களுக்கு ஏன் மேலாண்மை தேவை {#தீர்வுகள்-மற்றும்-சிறந்த-நடைமுறைகள்}

PyMT4-இல் gRPC streaming-உடன் பணிபுரியும்போது, stream வாழ்க்கைச் சுழற்சியைப் புரிந்துகொள்வது முக்கியமானது:

**Stream subscription-கள்** (`on_symbol_tick`, `on_trade` போன்றவை) **பிணைய இணைப்புகளுடன் கூடிய செயலில் உள்ள async பணிகள்**; வெளிப்படையாக நிறுத்தும் வரை அவை தொடர்ந்து இயங்கும்.

---

## சிக்கல் விளக்கம் {#enum-களுடன்-மேம்பட்ட-எடுத்துக்காட்டுகள்}

### சரியான சுத்தம் இல்லாதபோது என்ன நடக்கும்

```python
# ❌ தவறு: Stream எப்போதும் தொடர்ந்து இயங்கும்
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ சிக்கல்: Stream இன்னும் பின்னணியில் இயங்குகிறது!
                   # ❌ சிக்கல்: gRPC இணைப்பு மூடப்படவில்லை!

    # ❌ Stream தொடர்ந்து வளங்களைப் பயன்படுத்துகிறது
    # ❌ பிணைய இணைப்பு திறந்தே உள்ளது
    # ❌ நினைவகம் படிப்படியாகக் குவிகிறது
```

**விளைவு:**

- பின்னணி async பணி தொடர்ந்து வளங்களைப் பயன்படுத்தும்
- MT4 terminal தொடர்ந்து புதுப்பிப்புகளை அனுப்பும்
- **Async பணி கசிவு** - பணிகள் event loop-இல் குவியும்
- பிணைய இணைப்பு திறந்தே இருக்கும்
- பல கைவிடப்பட்ட stream-கள் = **கடுமையான வளக் கசிவு**

---

## தீர்வுகள் மற்றும் சிறந்த நடைமுறைகள் {#பல-ஒரேநேர-stream-கள்}

## தீர்வு 1: எப்போதும் cancellation_event பயன்படுத்துங்கள் ✅ {#கட்டமைப்பு-குறிப்புகள்}

### முறை 1: cancellation_event-ஐ முன்கூட்டியே உருவாக்குங்கள்

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ முக்கியம்: ரத்து நிகழ்வை உருவாக்கவும்
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ stream-க்கு அனுப்பவும்
        ):
            tick = tick_data.symbol_tick
            print(f"விலை: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ சரி: நிறுத்த சமிக்ஞை
                break

    finally:
        # ✅ முக்கியம்: stream சுத்தம் செய்ய நேரம் கொடுக்கவும்
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(proper_cancellation())
```

### முறை 2: asyncio.wait_for உடன் timeout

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
                print(f"விலை: {tick_data.symbol_tick.bid:.5f}")

        # ✅ 30 வினாடிகளுக்குப் பிறகு தானாக நிறுத்தும்
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("Stream timeout-ஐ எட்டியது")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(timeout_pattern())
```

---

## தீர்வு 2: எப்போதும் finally தொகுதியில் சுத்தம் செய்யுங்கள் ✅ {#சிக்கல்-தீர்வு-மற்றும்-async-பணி-கசிவுகள்}

**முக்கியம்:** எப்போதும் channel-ஐ மூடி, stream சுத்தம் முடியும் வரை காத்திருங்கள்

### ✅ சரி - முறையான சுத்தம்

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
            # தரவைச் செயலாக்கவும்...
            pass

    finally:
        # ✅ முக்கியம்: முறையான சுத்த வரிசை
        # படி 1: அனைத்து stream-களுக்கும் நிறுத்த சமிக்ஞை அனுப்பவும்
        cancel_event.set()

        # படி 2: சீரான சுத்தத்திற்காகக் காத்திருக்கவும் (0.5-1.0 வினாடிகள்)
        await asyncio.sleep(0.5)

        # படி 3: gRPC channel-ஐ மூடவும்
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(proper_cleanup())
```

---

## பொதுவான Streaming தவறுகள்

### ❌ தவறு 1: Cancellation Event இல்லை

```python
# ❌ தவறு: stream-ஐச் சீராக நிறுத்த வழி இல்லை
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # நிறுத்த விரும்பினால் - சீராக நிறுத்த முடியாது!
```

**திருத்தம்:**
```python
# ✅ சரி: எப்போது வேண்டுமானாலும் சீராக நிறுத்தலாம்
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # இப்போது நிறுத்த cancel_event.set() அழைக்கலாம்
```

---

### ❌ தவறு 2: சுத்தம் செய்யாமல் Break

```python
# ❌ தவறு: Break வளங்களைச் சுத்தம் செய்யாது
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Stream இன்னும் இயங்குகிறது!

    # ❌ சுத்தம் இல்லை - வளங்கள் கசியும்!
```

**திருத்தம்:**
```python
# ✅ சரி: finally-இல் முறையான சுத்தம்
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
        await asyncio.sleep(0.5)  # ✅ சுத்த நேரம்
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")
```

---

### ❌ தவறு 3: Channel மூடப்படவில்லை

```python
# ❌ தவறு: Channel ஒருபோதும் மூடப்படவில்லை
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # செயலாக்கவும்...
        pass

    # ❌ channel-ஐ மூட மறந்துவிட்டீர்கள் - இணைப்பு கசிவு!
```

**திருத்தம்:**
```python
# ✅ சரி: எப்போதும் finally-இல் மூடவும்
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # செயலாக்கவும்...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ முக்கியம்: எப்போதும் மூடவும்
```

---

## Enum-களுடன் மேம்பட்ட எடுத்துக்காட்டுகள்

### எடுத்துக்காட்டு 1: வர்த்தக நிகழ்வுகளைக் கண்காணித்தல்

`on_trade` ஆனது `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) மற்றும்
`event_data` payload (`OnTadeEventData`) கொண்ட `OnTradeData`-ஐ yield செய்கிறது; அதில் நான்கு பட்டியல்கள் உள்ளன: `new_orders`,
`updated_orders`, `removed_orders` மற்றும் `new_history_orders`. ஒவ்வொரு order-உம்
`type` புலத்தைக் கொண்டுள்ளது (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """வர்த்தக நிகழ்வுகளைக் கண்காணித்து, protobuf enum-களைப் பயன்படுத்தி order செயல்பாட்டைக் குறிக்கவும்."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ செயல்பாட்டு-வகை enum மதிப்புகள் (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("வர்த்தக நிகழ்வுகளைக் கண்காணிக்கிறது...")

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
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(monitor_trade_events())
```

---

### எடுத்துக்காட்டு 2: லாபத்தின் அடிப்படையில் திறந்த Order-களை வரிசைப்படுத்துதல்

`on_opened_orders_profit` ஆனது `OnOpenedOrdersProfitData`-ஐ yield செய்கிறது; புதுப்பிக்கப்பட்ட order-கள்
`opened_orders_with_profit_updated`-இல் உள்ளன, ஒவ்வொரு உருப்படியும் `ticket`, `symbol`,
`order_profit`, `lots`, `type` போன்றவற்றை வெளிப்படுத்துகிறது.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """திறந்த order P&L-ஐக் கண்காணித்து லாபத்தின் அடிப்படையில் வரிசைப்படுத்தவும்."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("திறந்த order-களைக் கண்காணிக்கிறது (லாபத்தின் அடிப்படையில் வரிசைப்படுத்தப்பட்டது)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ புதுப்பிக்கப்பட்ட அனைத்து order-களையும் சேகரிக்கவும்
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ லாபத்தின் அடிப்படையில் வரிசைப்படுத்தவும் (இறங்குவரிசை - வெற்றியாளர்கள் முதலில்)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] மொத்த திறந்த order-கள்: {len(orders_sorted)}")
            print(f"{'Symbol':<10} {'Ticket':<10} {'லாபம்':<12} {'நிலை':<10}")
            print("-" * 60)

            # ✅ முதல் 5 வெற்றியாளர்களையும் முதல் 5 தோல்வியாளர்களையும் காட்டவும்
            for o in orders_sorted[:5]:  # முதல் 5 வெற்றியாளர்கள்
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... நடு order-கள் தவிர்க்கப்பட்டன ...")

            for o in orders_sorted[-5:]:  # முதல் 5 தோல்வியாளர்கள்
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ LOSS"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ புள்ளிவிவரங்களைக் கணக்கிடவும்
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"மொத்த P&L: {total_profit:+.2f} | வெற்றியாளர்கள்: {winners} | தோல்வியாளர்கள்: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### எடுத்துக்காட்டு 3: செயல்பாட்டு வகையின் அடிப்படையில் Pending Order-களை வடிகட்டுதல்

MT4 order-கள் MT5 பாணி order *நிலை* அல்லாமல், செயல்பாட்டு **வகையை** (`SUB_ORDER_OPERATION_TYPE`) கொண்டுள்ளன.
pending order-களைத் தேர்ந்தெடுக்க `SUB_OP_*LIMIT` / `SUB_OP_*STOP` மதிப்புகளைப் பயன்படுத்துங்கள்,
SL/TP மாற்றங்களுக்கு `updated_orders`-ஐப் படியுங்கள் (ஒவ்வொன்றிலும் `previous` / `current` உள்ளது).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """வர்த்தக நிகழ்வுகளைக் கண்காணித்து pending (limit/stop) order-களைத் தேர்ந்தெடுக்கவும்."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Pending செயல்பாட்டு-வகை enum மதிப்புகள்
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("Pending order-களைக் கண்காணிக்கிறது...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ புதிய order-கள் - pending ஆனவற்றை மட்டும் வைத்திருக்கவும்
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ புதுப்பிக்கப்பட்ட order-கள் - SL/TP மாற்றங்களை அறிவிக்கவும்
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[MODIFIED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ நீக்கப்பட்ட order-கள் (நிரப்பப்பட்டவை அல்லது ரத்து செய்யப்பட்டவை)
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(filter_pending_orders())
```

---

### எடுத்துக்காட்டு 4: பல Symbol Tick-களைத் தொகுத்து வரிசைப்படுத்துதல்

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    பல symbol-களிலிருந்து tick-களைத் தொகுத்து spread அடிப்படையில் வரிசைப்படுத்தவும்.
    பல symbol-களுடன் மேம்பட்ட தரவுச் செயலாக்கத்தைக் காட்டுகிறது.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ஒவ்வொரு symbol-க்கும் சமீபத்திய tick-ஐக் கண்காணிக்கவும்
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"{len(symbols)} symbol-களைக் கண்காணிக்கிறது, spread அடிப்படையில் வரிசைப்படுத்துகிறது...")
        print("-" * 80)

        update_interval = 5  # ஒவ்வொரு 5 tick-களுக்கும் வரிசைப்படுத்திய முடிவுகளை அச்சிடவும்
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ symbol-க்கான சமீபத்திய tick-ஐப் புதுப்பிக்கவும்
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ ஒவ்வொரு N tick-களுக்கும் வரிசைப்படுத்திய சுருக்கத்தைக் காட்டவும்
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Tick சுருக்கம் (spread அடிப்படையில் வரிசைப்படுத்தப்பட்டது):")
                print("-" * 80)
                print(f"{'தரவரிசை':<6} {'Symbol':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'Ticks':<8}")
                print("-" * 80)

                # ✅ spread-களைக் கணக்கிட்டு வரிசைப்படுத்தவும்
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # spread அடிப்படையில் வரிசைப்படுத்தவும் (ஏறுவரிசை - இறுக்கமானவை முதலில்)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ வரிசைப்படுத்திய முடிவுகளைக் காட்டவும்
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # 4-இலக்க ஜோடிகளுக்கு
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"பெறப்பட்ட மொத்த tick-கள்: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## பல ஒரேநேர Stream-கள்

### எடுத்துக்காட்டு: பல Stream-களை ஒரே நேரத்தில் இயக்குதல்

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    பல streaming முறைகளை ஒரே நேரத்தில் இயக்கவும்.
    பல stream-களின் முறையான மேலாண்மையைக் காட்டுகிறது.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ அனைத்து stream-களுக்கும் ஒரே ரத்து நிகழ்வு
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """tick தரவைக் கண்காணிக்கவும்"""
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
        """வர்த்தக நிகழ்வுகளைக் கண்காணிக்கவும்"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] நிகழ்வு பெறப்பட்டது: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """திறந்த order லாபங்களைக் கண்காணிக்கவும்"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders} order-கள் புதுப்பிக்கப்பட்டன")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """கால அளவிற்குப் பிறகு தானாக நிறுத்தவும்"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration} வினாடிகளுக்குப் பிறகு தானாக நிறுத்துகிறது...")
        cancel_event.set()

    try:
        print("பல ஒரேநேர stream-களைத் தொடங்குகிறது...")
        print("-" * 60)

        # ✅ அனைத்து stream-களையும் ஒரே நேரத்தில் இயக்கவும்
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # 30 வினாடிகளுக்குப் பிறகு அனைத்தையும் நிறுத்தவும்
        )

    finally:
        # ✅ ரத்து நிகழ்வு அமைக்கப்பட்டுள்ளதை உறுதிசெய்யவும்
        cancel_event.set()

        # ✅ அனைத்து stream-களும் சுத்தம் செய்யும் வரை காத்திருக்கவும்
        await asyncio.sleep(0.5)

        # ✅ channel-ஐ மூடவும்
        try:
            await account.channel.close()
            print("[DONE] அனைத்து stream-களும் சீராக நிறுத்தப்பட்டன")
        except Exception as e:
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## கட்டமைப்பு குறிப்புகள்

### MT4Account-இல் Python Streaming எவ்வாறு செயல்படுகிறது

**🔑 முக்கியப் புரிதல்:**

**அனைத்து streaming முறைகளும்** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) உள்ளகமாக **அதே மறைக்கப்பட்ட பொறிமுறையைப்** பயன்படுத்துகின்றன: `execute_stream_with_reconnect`.

இதனால்தான்:
- while சுழற்சி நடத்தை **அனைத்து** streaming செயல்பாடுகளுக்கும் பொருந்தும்
- `cancellation_event` பொறிமுறை **அனைத்து** streaming முறைகளுக்கும் தேவை
- வளச் சுத்த விதிகள் அனைத்து streaming செயல்பாடுகளுக்கும் **ஒரே மாதிரி**

**பயனர்கள் இதை நேரடியாகப் பார்க்க மாட்டார்கள்** - நீங்கள் `account.on_symbol_tick()`-ஐ அழைக்கும்போது, உள்ளகமாக அது `execute_stream_with_reconnect`-ஐ அழைக்கிறது; அதில் முடிவில்லாத மறுஇணைப்பு சுழற்சி உள்ளது.

**தரவு ஓட்டம்:**

```
User code (async for loop)
    ↓
Async generator (yields data)
    ↓
execute_stream_with_reconnect (background async task)
    ↓
gRPC ClientStream
    ↓
Network (to MT4 terminal)
```

**ரத்து பரவல்:**
```
User code → cancellation_event → async generator → gRPC call → Network
```

**நீங்கள் cancellation_event-ஐ அமைக்கும்போது:**

1. பயனர் தங்கள் code-இல் `cancel_event.set()`-ஐ அழைக்கிறார்
2. அடுத்த சுற்றில் while சுழற்சி நிபந்தனையைச் சரிபார்க்கிறது:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # .set() பிறகு → இரண்டு நிபந்தனைகளும் False → சுழற்சி நிறுத்தம்
   ```
3. தற்போதைய சுற்று முடிவடைகிறது (async for கடைசித் தரவை yield செய்கிறது)
4. `finally` தொகுதி இயங்குகிறது → `stream.cancel()` gRPC stream-ஐ மூடுகிறது ✅
5. சுழற்சி வெளியேறுகிறது (புதிய stream-கள் உருவாக்கப்படுவதில்லை)
6. பிணைய இணைப்பு மூடப்படுகிறது
7. வளங்கள் விடுவிக்கப்படுகின்றன ✅

**முக்கிய நுண்ணறிவு:** while சுழற்சி **ஒவ்வொரு சுற்றிலும்** `cancellation_event.is_set()`-ஐச் சரிபார்க்கிறது. `.set()` அழைப்பது தற்போதைய stream முடிந்ததும் சுழற்சியை வெளியேறச் செய்கிறது.

### MT4Account சுத்தம் செய்யும் பொறிமுறை

⚠️ **முக்கியம்:** இந்தப் பொறிமுறை **அனைத்து streaming முறைகளுக்கும் உள்ளகமானது**. நீங்கள் எந்த streaming முறையையும் (`on_symbol_tick`, `on_trade` போன்றவை) அழைக்கும்போது, பின்னணியில் உண்மையில் `execute_stream_with_reconnect`-ஐப் பயன்படுத்துகிறீர்கள்.

`execute_stream_with_reconnect` முறையில் உள்ளமைந்த மறுஇணைப்பு தர்க்கமும் தானியங்கி stream சுத்தமும் உள்ளன:

```python
# MT4Account-இல் (உண்மையான அமைப்பு)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ முக்கியம்: முடிவில்லாத மறுஇணைப்பு சுழற்சி
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # பயனருக்குத் தரவை yield செய்யவும்
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # பிணையப் பிழை → மீண்டும் இணைக்க முயலவும்
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ எப்போதும் தற்போதைய gRPC stream-ஐ மூடும்

        # மறுஇணைப்பு தர்க்கம்
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ சுழற்சி தொடரும் → புதிய stream உருவாக்கும்
        else:
            break  # இங்கே மட்டும் வெளியேறவும்
```

**இதன் பொருள்:**

✅ **இது செய்யும் செயல்கள்:**
- தற்போதைய gRPC stream-ஐத் தானாக மூடும் (`finally` தொகுதியில்)
- தானியங்கி மறுஇணைப்புடன் பிணையப் பிழைகளைக் கையாளும்
- ஒவ்வொரு தனி stream-க்கும் வளங்களைச் சுத்தம் செய்யும்

⚠️ **இது செய்யாத செயல்கள்:**
- `cancellation_event` இல்லாமல் **மறுஇணைப்பு சுழற்சியை நிறுத்துதல்**
- புதிய stream-கள் உருவாவதைத் **தடுத்தல்**

**முக்கியப் புரிதல்:**

```python
# ❌ cancellation_event இல்லாமல்:
async for tick in account.on_symbol_tick(["EURUSD"]):  # cancellation_event இல்லை!
    if count >= 10:
        break  # பயனர் வெளியேறுகிறார் → தற்போதைய stream மூடப்படும் ✅
                # ஆனால் while சுழற்சி தொடரும் → புதிய stream உருவாக்கும் ❌
                # → கசிவு: கைவிடப்பட்ட stream தொடர்ந்து இயங்கும்

# ✅ cancellation_event உடன்:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while சுழற்சியை நிறுத்தும் ✅
        break               # தற்போதைய stream மூடப்படும் ✅
                            # → சுத்தம்: புதிய stream-கள் உருவாக்கப்படாது
```

**சுருக்கம்:**
- ✅ `stream.cancel()` **தற்போதைய** stream-ஐச் சுத்தம் செய்கிறது
- ❌ **மறுஇணைப்பு while சுழற்சியை** நிறுத்துவது `cancellation_event.set()` **மட்டுமே**
- 🔑 **எப்படி செயல்படுகிறது**: `while cancellation_event is None or not cancellation_event.is_set()` ஒவ்வொரு சுற்றிலும் சரிபார்க்கிறது
- 🔴 **cancellation_event இல்லாமல்** → while நிபந்தனை எப்போதும் True → சுழற்சி எப்போதும் இயங்கும் → **கசிவு**
- 🔴 **cancellation_event உடன் ஆனால் .set() இல்லாமல்** → while நிபந்தனை True ஆகவே இருக்கும் → சுழற்சி எப்போதும் இயங்கும் → **கசிவு**
- ✅ **cancellation_event.set() உடன்** → while நிபந்தனை False ஆகும் → சுழற்சி நிறுத்தும் → **சுத்தம்**
- ✅ gRPC இணைப்பை விடுவிக்க **channel-ஐ மூட வேண்டும்**

---

## பரிந்துரைகள்

### ✅ செய்யுங்கள்:

1. streaming முறைகளுடன் **எப்போதும் `cancellation_event` பயன்படுத்துங்கள்**
2. வெளியேறும் முன் **எப்போதும் `cancel_event.set()` அழைக்கவும்**
3. சுத்தத்திற்கு **எப்போதும் `try/finally` தொகுதிகளைப் பயன்படுத்துங்கள்**
4. cancellation_event அமைத்த பிறகு **எப்போதும் 0.5-1.0 வினாடிகள் காத்திருங்கள்**
5. finally தொகுதியில் **எப்போதும் channel-ஐ மூடுங்கள்**: `await account.channel.close()`
6. தானியங்கி timeout-களுக்கு **`asyncio.wait_for()` பயன்படுத்துங்கள்**
7. பல stream-களை ஒரே நேரத்தில் இயக்க **`asyncio.gather()` பயன்படுத்துங்கள்**

### ❌ செய்யாதீர்கள்:

1. **cancellation_event இல்லாமல் streaming-ஐ ஒருபோதும் தொடங்காதீர்கள்**
2. **cancellation_event அமைக்காமல் சுழற்சியிலிருந்து ஒருபோதும் வெளியேறாதீர்கள்**
3. சுத்த code உடன் **finally தொகுதியை ஒருபோதும் மறக்காதீர்கள்**
4. ரத்துக்குப் பிறகு **காத்திருப்புக் காலத்தை ஒருபோதும் தவிர்க்காதீர்கள்**
5. streaming-க்குப் பிறகு **channel-ஐ திறந்தே விடாதீர்கள்**
6. stream-களிலிருந்து வரும் **exception-களை ஒருபோதும் புறக்கணிக்காதீர்கள்**

---

## சிக்கல் தீர்வு மற்றும் Async பணி கசிவுகள்

### பணி கசிவுகளைச் சரிபார்த்தல்

```python
import asyncio

async def check_task_leaks():
    # Streaming-க்கு முன்
    before = len(asyncio.all_tasks())
    print(f"முன் பணிகள்: {before}")

    # உங்கள் streaming code இங்கே...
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
            print(f"⚠️  இணைப்பு துண்டிப்பு எச்சரிக்கை: {e}")

    # Streaming-க்குப் பிறகு (சுத்தத்திற்காக சிறிது காத்திருக்கவும்)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"பின் பணிகள்: {after}")
    print(f"கசிந்த பணிகள்: {after - before}")
    # முறையாகச் சுத்தம் செய்திருந்தால் 0-1 ஆக இருக்க வேண்டும்

asyncio.run(check_task_leaks())
```

### நிலுவையில் உள்ள பணிகளைப் பிழைத்திருத்தம் செய்தல்

```python
import asyncio

async def debug_pending_tasks():
    # அனைத்து பணிகளையும் பெறவும்
    tasks = asyncio.all_tasks()

    print(f"மொத்த நிலுவைப் பணிகள்: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"பணி {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  முடிந்தது: {task.done()}")
        if not task.done():
            print(f"  ⚠️  இன்னும் இயங்குகிறது!")
        print()
```

### பொதுவான கசிவு முறைகள்

1. **cancellation_event பயன்படுத்தாதது:**
   ```python
   # ❌ கசிவு: stream ஒருபோதும் நிறுத்தாது
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event அளவுருவை மறந்துவிட்டீர்கள்
       pass
   ```

2. **cancellation_event அமைக்காதது:**
   ```python
   # ❌ கசிவு: break-க்குப் பிறகும் stream தொடர்ந்து இயங்கும்
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() மறந்துவிட்டீர்கள்
   ```

3. **channel மூடாதது:**
   ```python
   # ❌ கசிவு: இணைப்பு திறந்தே இருக்கும்
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() மறந்துவிட்டீர்கள்
   ```

---

## மேலும் பார்க்க

* **[Streaming முறைகள் மேலோட்டம்](../MT4Account/MT4Account.Master.Overview.md)** - முழுமையான streaming முறைகள் ஆவணம்
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Tick streaming குறிப்பு
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - வர்த்தக நிகழ்வுகள் குறிப்பு
* **[Python asyncio ஆவணம்](https://docs.python.org/3/library/asyncio.html)** - அதிகாரப்பூர்வ asyncio வழிகாட்டி
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - அதிகாரப்பூர்வ gRPC Python வழிகாட்டி

---

**நினைவில் கொள்ளுங்கள்:** Stream-கள் நேரடி சந்தைத் தரவுக்கான சக்திவாய்ந்த கருவிகள், ஆனால் அவற்றுக்கு முறையான வாழ்க்கைச் சுழற்சி மேலாண்மை தேவை. cancellation_event-ஐ நன்கு கையாளுங்கள், எப்போதும் finally தொகுதிகளில் சுத்தம் செய்யுங்கள்; அப்போது உங்கள் streaming code வலுவாகவும் கசிவு இல்லாமலும் இருக்கும். மகிழ்ச்சியான streaming! 🚀
