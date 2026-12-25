# gRPC स्ट्रीमिंग और सदस्यता प्रबंधन गाइड

> PyMT4 में रीयल-टाइम सदस्यताओं के साथ काम करने की **पूरी गाइड**

यह दस्तावेज़ कवर करता है:

- ✅ बाज़ार डेटा स्ट्रीम की **सही सदस्यता कैसे लें**
- ✅ संसाधन रिसाव के बिना **सदस्यताएँ कैसे रोकें**
- ✅ सरल से उन्नत तक के **सामान्य पैटर्न**
- ✅ **आर्किटेक्चर** और अंतर्निहित सुरक्षा तंत्र
- ✅ **समस्या निवारण** और सर्वोत्तम अभ्यास

---

## विषय सूची {#त्वरित-शुरुआत-सरल-सदस्यता}

1. [त्वरित शुरुआत - सरल सदस्यता](#त्वरित-शुरुआत-सरल-सदस्यता)
2. [उपलब्ध स्ट्रीमिंग मेथड](#उपलब्ध-स्ट्रीमिंग-मेथड)
3. [पूर्ण पैटर्न (सरल → उन्नत)](#पूर्ण-पैटर्न-सरल-उन्नत)
4. [समस्या: स्ट्रीम को प्रबंधन की आवश्यकता क्यों है](#समस्या-स्ट्रीम-को-प्रबंधन-की-आवश्यकता-क्यों-है)
5. [समाधान और सर्वोत्तम अभ्यास](#समाधान-और-सर्वोत्तम-अभ्यास)
6. [Enums के साथ उन्नत उदाहरण](#enums-के-साथ-उन्नत-उदाहरण)
7. [एकाधिक समवर्ती स्ट्रीम](#एकाधिक-समवर्ती-स्ट्रीम)
8. [आर्किटेक्चर और सुरक्षा](#आर्किटेक्चर-नोट्स)
9. [समस्या निवारण](#समस्या-निवारण-और-async-कार्य-रिसाव)

---

## त्वरित शुरुआत - सरल सदस्यता {#उपलब्ध-स्ट्रीमिंग-मेथड}

### 1️⃣ सबसे सरल पैटर्न (स्वचालित टाइमआउट)

**asyncio.wait_for का उपयोग करें** - समय समाप्त होने पर अपने आप रुक जाता है:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # कनेक्शन सेटअप
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 10 सेकंड तक स्ट्रीम - अपने आप रुक जाती है!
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
        print("स्ट्रीम समाप्त")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(main())
```

**कब उपयोग करें:** त्वरित उदाहरण, परीक्षण, छोटी निगरानी सत्र

---

### 2️⃣ मैनुअल नियंत्रण पैटर्न

**पूर्ण नियंत्रण के लिए** - आप तय करते हैं कि कब रोकना है:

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

    # ✅ रद्दीकरण इवेंट बनाएँ
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"भाव: {tick.bid:.5f}")

    # पृष्ठभूमि में निगरानी शुरू करें
    monitor_task = asyncio.create_task(monitor_prices())

    # ... अन्य कार्य करें ...

    # आवश्यकता होने पर रोकें
    await asyncio.sleep(5)
    cancel_event.set()  # स्ट्रीम को रुकने का संकेत दें
    await asyncio.sleep(0.5)  # स्ट्रीम को सफाई का समय दें

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(main())
```

**कब उपयोग करें:** दीर्घकालिक निगरानी, पृष्ठभूमि सेवाएँ, प्रोडक्शन अनुप्रयोग

---

## उपलब्ध स्ट्रीमिंग मेथड {#पूर्ण-पैटर्न-सरल-उन्नत}

### MT4Account (लो-लेवल स्ट्रीम)

सभी स्ट्रीमिंग मेथड **async जनरेटर** लौटाते हैं जो डेटा ऑब्जेक्ट देते हैं।

| मेथड | विवरण | लौटाता है (async जनरेटर) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | प्रतीकों के रीयल-टाइम भाव टिक | `OnSymbolTickData` |
| `on_trade()` | ट्रेड इवेंट (ऑर्डर खुले, अपडेट हुए, हटाए गए) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | खुले और लंबित ऑर्डर टिकट की लाइव सूचियाँ | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | खुले ऑर्डर के लाभ-हानि अपडेट (+ खाता स्नैपशॉट) | `OnOpenedOrdersProfitData` |

**सभी सुव्यवस्थित रोक के लिए `cancellation_event` पैरामीटर का समर्थन करते हैं।**

> MT4 में चार स्ट्रीमिंग मेथड हैं। `on_trade_transaction` /
> `on_position_profit` / DOM स्ट्रीमिंग नहीं है — वे केवल MT5 में हैं।

**दस्तावेज़:**
- [स्ट्रीमिंग मेथड अवलोकन](../MT4Account/MT4Account.Master.Overview.md)

**उदाहरण:**

- `examples/1_lowlevel/03_streaming_methods.py` - लो-लेवल स्ट्रीमिंग उदाहरण
- `examples/main.py streaming` - एकल प्रवेश बिंदु से वही चलाता है

---

## पूर्ण पैटर्न (सरल → उन्नत) {#समस्या-स्ट्रीम-को-प्रबंधन-की-आवश्यकता-क्यों-है}

### पैटर्न 1: त्वरित उदाहरण (5-10 सेकंड)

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
        # ✅ स्वचालित टाइमआउट - परीक्षण के लिए आदर्श
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"टिक #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(quick_stream_example())
# 5 टिक या 10 सेकंड के बाद अपने आप रुकता है ✅
```

---

### पैटर्न 2: इवेंट-सीमित स्ट्रीमिंग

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
                print(f"अधिकतम इवेंट ({max_events}) पूरे हुए - रोक रहे हैं")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # सुव्यवस्थित सफाई की प्रतीक्षा करें
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(event_limited_streaming())
```

---

### पैटर्न 3: शर्त-आधारित रोक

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
        # ✅ विशिष्ट शर्त पूरी होने पर रोकें
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"भाव: {tick.bid:.5f}")

            # यदि भाव सीमा पार करे तो रोकें
            if tick.bid > 1.10000:
                print("लक्ष्य भाव पहुँच गया!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(condition_based_stop())
```

---

### पैटर्न 4: मैनुअल नियंत्रण वाली पृष्ठभूमि सेवा

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """पृष्ठभूमि में निगरानी शुरू करें"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """आंतरिक निगरानी लूप"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """प्रत्येक टिक संसाधित करें"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # आपका लॉजिक यहाँ...

    async def stop(self):
        """निगरानी सुव्यवस्थित रूप से रोकें"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # सफाई का समय दें
            await self.task

# उपयोग:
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

    print("निगरानी चल रही है... रोकने के लिए Ctrl+C दबाएँ")
    await asyncio.sleep(30)  # 30 सेकंड तक निगरानी करें

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(main())
```

---

## समस्या: स्ट्रीम को प्रबंधन की आवश्यकता क्यों है {#समाधान-और-सर्वोत्तम-अभ्यास}

PyMT4 में gRPC स्ट्रीमिंग के साथ काम करते समय स्ट्रीम जीवनचक्र समझना अत्यंत महत्वपूर्ण है:

**स्ट्रीम सदस्यताएँ** (`on_symbol_tick`, `on_trade`, आदि) **नेटवर्क कनेक्शन वाले सक्रिय async कार्य** हैं जो स्पष्ट रूप से रोके जाने तक चलती रहती हैं।

---

## समस्या की व्याख्या {#enums-के-साथ-उन्नत-उदाहरण}

### उचित सफाई के बिना क्या होता है

```python
# ❌ खराब: स्ट्रीम हमेशा चलती रहती है
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"टिक: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ समस्या: स्ट्रीम अभी भी पृष्ठभूमि में चल रही है!
                   # ❌ समस्या: gRPC कनेक्शन बंद नहीं हुआ!

    # ❌ स्ट्रीम संसाधन खपत करती रहती है
    # ❌ नेटवर्क कनेक्शन खुला रहता है
    # ❌ मेमोरी धीरे-धीरे जमा होती है
```

**परिणाम:**

- पृष्ठभूमि async कार्य संसाधन खपत करता रहता है
- MT4 टर्मिनल अपडेट भेजता रहता है
- **async कार्य रिसाव** - कार्य इवेंट लूप में जमा होते हैं
- नेटवर्क कनेक्शन खुला रहता है
- कई छोड़ी गई स्ट्रीम = **गंभीर संसाधन रिसाव**

---

## समाधान और सर्वोत्तम अभ्यास {#एकाधिक-समवर्ती-स्ट्रीम}

## समाधान 1: हमेशा cancellation_event का उपयोग करें ✅ {#आर्किटेक्चर-नोट्स}

### पैटर्न 1: cancellation_event जल्दी बनाएँ

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ अत्यंत महत्वपूर्ण: रद्दीकरण इवेंट बनाएँ
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ स्ट्रीम को दें
        ):
            tick = tick_data.symbol_tick
            print(f"भाव: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ सही: रुकने का संकेत
                break

    finally:
        # ✅ अत्यंत महत्वपूर्ण: स्ट्रीम को सफाई का समय दें
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(proper_cancellation())
```

### पैटर्न 2: asyncio.wait_for के साथ टाइमआउट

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
                print(f"भाव: {tick_data.symbol_tick.bid:.5f}")

        # ✅ 30 सेकंड के बाद अपने आप रुक जाता है
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("स्ट्रीम टाइमआउट तक पहुँची")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(timeout_pattern())
```

---

## समाधान 2: हमेशा finally ब्लॉक में सफाई करें ✅ {#समस्या-निवारण-और-async-कार्य-रिसाव}

**अत्यंत महत्वपूर्ण:** हमेशा चैनल बंद करें और स्ट्रीम सफाई की प्रतीक्षा करें

### ✅ सही - उचित सफाई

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
            # डेटा संसाधित करें...
            pass

    finally:
        # ✅ अत्यंत महत्वपूर्ण: उचित सफाई क्रम
        # चरण 1: सभी स्ट्रीम को रुकने का संकेत दें
        cancel_event.set()

        # चरण 2: सुव्यवस्थित सफाई की प्रतीक्षा करें (0.5-1.0 सेकंड)
        await asyncio.sleep(0.5)

        # चरण 3: gRPC चैनल बंद करें
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(proper_cleanup())
```

---

## सामान्य स्ट्रीमिंग गलतियाँ

### ❌ गलती 1: रद्दीकरण इवेंट नहीं

```python
# ❌ गलत: स्ट्रीम को सुव्यवस्थित रूप से रोकने का कोई तरीका नहीं
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # यदि आप रोकना चाहते हैं - आप सुव्यवस्थित रूप से रोक नहीं सकते!
```

**सुधार:**
```python
# ✅ सही: कभी भी सुव्यवस्थित रूप से रोक सकते हैं
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # अब रोकने के लिए cancel_event.set() कॉल कर सकते हैं
```

---

### ❌ गलती 2: सफाई के बिना Break

```python
# ❌ गलत: Break संसाधनों की सफाई नहीं करता
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ स्ट्रीम अभी भी चल रही है!

    # ❌ कोई सफाई नहीं - संसाधन रिसते हैं!
```

**सुधार:**
```python
# ✅ सही: finally में उचित सफाई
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
        await asyncio.sleep(0.5)  # ✅ सफाई का समय
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")
```

---

### ❌ गलती 3: चैनल बंद नहीं

```python
# ❌ गलत: चैनल कभी बंद नहीं होता
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # संसाधित करें...
        pass

    # ❌ चैनल बंद करना भूल गए - कनेक्शन रिसाव!
```

**सुधार:**
```python
# ✅ सही: हमेशा finally में बंद करें
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # संसाधित करें...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ अत्यंत महत्वपूर्ण: हमेशा बंद करें
```

---

## Enums के साथ उन्नत उदाहरण

### उदाहरण 1: ट्रेड इवेंट की निगरानी

`on_trade` `OnTradeData` देता है जिसमें `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) और
`event_data` पेलोड (`OnTadeEventData`) होता है जिसमें चार सूचियाँ हैं: `new_orders`,
`updated_orders`, `removed_orders` और `new_history_orders`। प्रत्येक ऑर्डर में
`type` फ़ील्ड होता है (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …)।

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """ट्रेड इवेंट की निगरानी करें और protobuf enum से ऑर्डर ऑपरेशन लेबल करें।"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ऑपरेशन-प्रकार enum मान (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("ट्रेड इवेंट की निगरानी...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[नया] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[अपडेट] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[हटाया] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(monitor_trade_events())
```

---

### उदाहरण 2: खुले ऑर्डर लाभ के अनुसार क्रमबद्ध करें

`on_opened_orders_profit` `OnOpenedOrdersProfitData` देता है; अपडेट किए गए ऑर्डर
`opened_orders_with_profit_updated` में रहते हैं, और प्रत्येक आइटम `ticket`, `symbol`,
`order_profit`, `lots`, `type` आदि दिखाता है।

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """खुले ऑर्डर के लाभ-हानि की निगरानी करें और लाभ के अनुसार क्रमबद्ध करें।"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("खुले ऑर्डर की निगरानी (लाभ के अनुसार क्रमबद्ध)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ सभी अपडेट किए गए ऑर्डर एकत्र करें
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ लाभ के अनुसार क्रमबद्ध करें (अवरोही - विजेता पहले)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[अपडेट] कुल खुले ऑर्डर: {len(orders_sorted)}")
            print(f"{'प्रतीक':<10} {'टिकट':<10} {'लाभ':<12} {'स्थिति':<10}")
            print("-" * 60)

            # ✅ शीर्ष 5 विजेता और शीर्ष 5 हारने वाले दिखाएँ
            for o in orders_sorted[:5]:  # शीर्ष 5 विजेता
                status = "✅ लाभ" if o.order_profit > 0 else "❌ हानि"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... बीच के ऑर्डर छोड़ दिए गए ...")

            for o in orders_sorted[-5:]:  # शीर्ष 5 हारने वाले
                status = "✅ लाभ" if o.order_profit > 0 else "❌ हानि"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ आँकड़े गणना करें
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"कुल लाभ-हानि: {total_profit:+.2f} | विजेता: {winners} | हारने वाले: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### उदाहरण 3: ऑपरेशन प्रकार से लंबित ऑर्डर फ़िल्टर करें

MT4 ऑर्डर ऑपरेशन **प्रकार** (`SUB_ORDER_OPERATION_TYPE`) रखते हैं, MT5-शैली की
ऑर्डर *स्थिति* नहीं। लंबित ऑर्डर चुनने के लिए `SUB_OP_*LIMIT` / `SUB_OP_*STOP` मान
उपयोग करें, और SL/TP परिवर्तन के लिए `updated_orders` पढ़ें (प्रत्येक में `previous` / `current` होता है)।

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """ट्रेड इवेंट की निगरानी करें और लंबित (limit/stop) ऑर्डर चुनें।"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ लंबित ऑपरेशन-प्रकार enum मान
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("लंबित ऑर्डर की निगरानी...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ नए ऑर्डर - केवल लंबित रखें
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[नया लंबित] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ अपडेट किए गए ऑर्डर - SL/TP परिवर्तन रिपोर्ट करें
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[संशोधित] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ हटाए गए ऑर्डर (भरे गए या रद्द)
            for order in event.removed_orders:
                print(f"[हटाया] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(filter_pending_orders())
```

---

### उदाहरण 4: क्रमबद्धता के साथ बहु-प्रतीक टिक एकत्रीकरण

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    कई प्रतीकों से टिक एकत्र करें और स्प्रेड के अनुसार क्रमबद्ध करें।
    कई प्रतीकों के साथ उन्नत डेटा प्रसंस्करण दिखाता है।
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ प्रत्येक प्रतीक का नवीनतम टिक ट्रैक करें
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"{len(symbols)} प्रतीकों की निगरानी, स्प्रेड के अनुसार क्रमबद्ध...")
        print("-" * 80)

        update_interval = 5  # हर 5 टिक पर क्रमबद्ध परिणाम छापें
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ प्रतीक का नवीनतम टिक अपडेट करें
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ हर N टिक पर क्रमबद्ध सारांश दिखाएँ
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] टिक सारांश (स्प्रेड के अनुसार क्रमबद्ध):")
                print("-" * 80)
                print(f"{'रैंक':<6} {'प्रतीक':<10} {'Bid':<12} {'Ask':<12} {'स्प्रेड':<10} {'टिक':<8}")
                print("-" * 80)

                # ✅ स्प्रेड गणना करें और क्रमबद्ध करें
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # स्प्रेड के अनुसार क्रमबद्ध करें (आरोही - सबसे संकरा पहले)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ क्रमबद्ध परिणाम दिखाएँ
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # 4-अंकीय जोड़ों के लिए
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"प्राप्त कुल टिक: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## एकाधिक समवर्ती स्ट्रीम

### उदाहरण: कई स्ट्रीम एक साथ चलाएँ

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    कई स्ट्रीमिंग मेथड समवर्ती रूप से चलाएँ।
    कई स्ट्रीम का उचित प्रबंधन दिखाता है।
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ सभी स्ट्रीम के लिए एक ही रद्दीकरण इवेंट
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """टिक डेटा की निगरानी करें"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[टिक] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[टिक त्रुटि] {e}")

    async def stream_trades():
        """ट्रेड इवेंट की निगरानी करें"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[ट्रेड] इवेंट प्राप्त: {trade_data.type}")
        except Exception as e:
            print(f"[ट्रेड त्रुटि] {e}")

    async def stream_profits():
        """खुले ऑर्डर लाभ की निगरानी करें"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[लाभ] {total_orders} ऑर्डर अपडेट हुए")
        except Exception as e:
            print(f"[लाभ त्रुटि] {e}")

    async def auto_stop(duration: float):
        """अवधि के बाद स्वचालित रोक"""
        await asyncio.sleep(duration)
        print(f"\n[रोक] {duration} सेकंड के बाद स्वचालित रोक...")
        cancel_event.set()

    try:
        print("एकाधिक समवर्ती स्ट्रीम शुरू हो रही हैं...")
        print("-" * 60)

        # ✅ सभी स्ट्रीम समवर्ती रूप से चलाएँ
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # 30 सेकंड के बाद सभी रोकें
        )

    finally:
        # ✅ सुनिश्चित करें कि रद्दीकरण इवेंट सेट है
        cancel_event.set()

        # ✅ सभी स्ट्रीम की सफाई की प्रतीक्षा करें
        await asyncio.sleep(0.5)

        # ✅ चैनल बंद करें
        try:
            await account.channel.close()
            print("[पूर्ण] सभी स्ट्रीम सुव्यवस्थित रूप से रुकीं")
        except Exception as e:
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## आर्किटेक्चर नोट्स

### MT4Account में Python स्ट्रीमिंग कैसे काम करती है

**🔑 महत्वपूर्ण समझ:**

**सभी स्ट्रीमिंग मेथड** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) आंतरिक रूप से **एक ही छिपा तंत्र** उपयोग करते हैं: `execute_stream_with_reconnect`।

यही कारण है कि:
- while लूप व्यवहार **सभी** स्ट्रीमिंग ऑपरेशन पर लागू होता है
- `cancellation_event` तंत्र **सभी** स्ट्रीमिंग मेथड के लिए आवश्यक है
- संसाधन सफाई नियम सभी स्ट्रीमिंग ऑपरेशन के लिए **समान** हैं

**उपयोगकर्ता इसे सीधे नहीं देखते** - जब आप `account.on_symbol_tick()` कॉल करते हैं, तो आंतरिक रूप से यह `execute_stream_with_reconnect` कॉल करता है जिसमें अनंत पुनःकनेक्शन लूप होता है।

**डेटा प्रवाह:**

```
उपयोगकर्ता कोड (async for लूप)
    ↓
Async जनरेटर (डेटा देता है)
    ↓
execute_stream_with_reconnect (पृष्ठभूमि async कार्य)
    ↓
gRPC ClientStream
    ↓
नेटवर्क (MT4 टर्मिनल तक)
```

**रद्दीकरण प्रसार:**
```
उपयोगकर्ता कोड → cancellation_event → async जनरेटर → gRPC कॉल → नेटवर्क
```

**जब आप cancellation_event सेट करते हैं:**

1. उपयोगकर्ता अपने कोड में `cancel_event.set()` कॉल करता है
2. while लूप अगले पुनरावृत्ति पर शर्त जाँचता है:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # .set() के बाद → दोनों शर्तें False → लूप रुकता है
   ```
3. वर्तमान पुनरावृत्ति समाप्त होती है (async for अंतिम डेटा देता है)
4. `finally` ब्लॉक चलता है → `stream.cancel()` gRPC स्ट्रीम बंद करता है ✅
5. लूप टूटता है (नई स्ट्रीम नहीं बनतीं)
6. नेटवर्क कनेक्शन बंद होता है
7. संसाधन मुक्त होते हैं ✅

**मुख्य अंतर्दृष्टि:** while लूप **प्रत्येक पुनरावृत्ति पर** `cancellation_event.is_set()` जाँचता है। `.set()` कॉल करने से वर्तमान स्ट्रीम समाप्त होने के बाद लूप बाहर निकलता है।

### MT4Account सफाई तंत्र

⚠️ **महत्वपूर्ण:** यह तंत्र **सभी स्ट्रीमिंग मेथड के आंतरिक** है। जब आप कोई भी स्ट्रीमिंग मेथड (`on_symbol_tick`, `on_trade`, आदि) कॉल करते हैं, तो आप वास्तव में पर्दे के पीछे `execute_stream_with_reconnect` उपयोग कर रहे होते हैं।

`execute_stream_with_reconnect` मेथड में स्वचालित स्ट्रीम सफाई के साथ अंतर्निहित पुनःकनेक्शन लॉजिक है:

```python
# MT4Account में (वास्तविक संरचना)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ अत्यंत महत्वपूर्ण: अनंत पुनःकनेक्शन लूप
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # उपयोगकर्ता को डेटा दें
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # नेटवर्क त्रुटि → पुनःकनेक्शन का प्रयास
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ हमेशा वर्तमान gRPC स्ट्रीम बंद करता है

        # पुनःकनेक्शन लॉजिक
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ लूप जारी रहता है → नई स्ट्रीम बनाता है
        else:
            break  # केवल यहाँ बाहर निकलें
```

**इसका अर्थ:**

✅ **यह क्या करता है:**
- वर्तमान gRPC स्ट्रीम अपने आप बंद करता है (`finally` ब्लॉक में)
- स्वचालित पुनःकनेक्शन से नेटवर्क त्रुटियाँ संभालता है
- प्रत्येक अलग स्ट्रीम के संसाधन साफ़ करता है

⚠️ **यह क्या नहीं करता:**
- `cancellation_event` के बिना **पुनःकनेक्शन लूप रोकना**
- नई स्ट्रीम बनने से **रोकना**

**महत्वपूर्ण समझ:**

```python
# ❌ cancellation_event के बिना:
async for tick in account.on_symbol_tick(["EURUSD"]):  # कोई cancellation_event नहीं!
    if count >= 10:
        break  # उपयोगकर्ता बाहर निकलता है → वर्तमान स्ट्रीम बंद ✅
                # लेकिन while लूप जारी रहता है → नई स्ट्रीम बनाता है ❌
                # → रिसाव: अनाथ स्ट्रीम चलती रहती है

# ✅ cancellation_event के साथ:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while लूप रोकता है ✅
        break               # वर्तमान स्ट्रीम बंद ✅
                            # → साफ़: कोई नई स्ट्रीम नहीं बनती
```

**निष्कर्ष:**
- ✅ `stream.cancel()` **वर्तमान** स्ट्रीम साफ़ करता है
- ❌ **केवल** `cancellation_event.set()` **पुनःकनेक्शन while लूप** रोकता है
- 🔑 **यह कैसे काम करता है**: `while cancellation_event is None or not cancellation_event.is_set()` प्रत्येक पुनरावृत्ति पर जाँचता है
- 🔴 **cancellation_event के बिना** → while शर्त हमेशा True → लूप हमेशा चलता है → **रिसाव**
- 🔴 **cancellation_event के साथ लेकिन .set() नहीं** → while शर्त True रहती है → लूप हमेशा चलता है → **रिसाव**
- ✅ **cancellation_event.set() के साथ** → while शर्त False हो जाती है → लूप रुकता है → **साफ़**
- ✅ gRPC कनेक्शन मुक्त करने के लिए **आपको चैनल बंद करना होगा**

---

## सिफ़ारिशें

### ✅ करें:

1. स्ट्रीमिंग मेथड के साथ **हमेशा `cancellation_event` उपयोग करें**
2. बाहर निकलने से पहले **हमेशा `cancel_event.set()` कॉल करें**
3. सफाई के लिए **हमेशा `try/finally` ब्लॉक उपयोग करें**
4. cancellation_event सेट करने के बाद **हमेशा 0.5-1.0 सेकंड प्रतीक्षा करें**
5. finally ब्लॉक में **हमेशा चैनल बंद करें**: `await account.channel.close()`
6. स्वचालित टाइमआउट के लिए **`asyncio.wait_for()` उपयोग करें**
7. कई स्ट्रीम समवर्ती चलाने के लिए **`asyncio.gather()` उपयोग करें**

### ❌ न करें:

1. **cancellation_event के बिना स्ट्रीमिंग कभी शुरू न करें**
2. **cancellation_event सेट किए बिना लूप से कभी बाहर न निकलें**
3. सफाई कोड वाला **finally ब्लॉक कभी न भूलें**
4. रद्दीकरण के बाद **प्रतीक्षा अवधि कभी न छोड़ें**
5. स्ट्रीमिंग के बाद **चैनल कभी खुला न छोड़ें**
6. स्ट्रीम से आने वाले **अपवाद कभी नज़रअंदाज़ न करें**

---

## समस्या निवारण और async कार्य रिसाव

### कार्य रिसाव की जाँच

```python
import asyncio

async def check_task_leaks():
    # स्ट्रीमिंग से पहले
    before = len(asyncio.all_tasks())
    print(f"पहले कार्य: {before}")

    # आपका स्ट्रीमिंग कोड यहाँ...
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
            print(f"⚠️  डिस्कनेक्ट चेतावनी: {e}")

    # स्ट्रीमिंग के बाद (सफाई के लिए थोड़ा प्रतीक्षा करें)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"बाद में कार्य: {after}")
    print(f"रिसे कार्य: {after - before}")
    # यदि सफाई सही हुई तो 0-1 होना चाहिए

asyncio.run(check_task_leaks())
```

### लंबित कार्यों का डिबगिंग

```python
import asyncio

async def debug_pending_tasks():
    # सभी कार्य प्राप्त करें
    tasks = asyncio.all_tasks()

    print(f"कुल लंबित कार्य: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"कार्य {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  पूर्ण: {task.done()}")
        if not task.done():
            print(f"  ⚠️  अभी भी चल रहा है!")
        print()
```

### सामान्य रिसाव पैटर्न

1. **cancellation_event का उपयोग न करना:**
   ```python
   # ❌ रिसाव: स्ट्रीम कभी नहीं रुकती
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event पैरामीटर भूल गए
       pass
   ```

2. **cancellation_event सेट न करना:**
   ```python
   # ❌ रिसाव: break के बाद स्ट्रीम चलती रहती है
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() भूल गए
   ```

3. **चैनल बंद न करना:**
   ```python
   # ❌ रिसाव: कनेक्शन खुला रहता है
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() भूल गए
   ```

---

## यह भी देखें

* **[स्ट्रीमिंग मेथड अवलोकन](../MT4Account/MT4Account.Master.Overview.md)** - स्ट्रीमिंग मेथड का पूरा दस्तावेज़
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - टिक स्ट्रीमिंग संदर्भ
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - ट्रेड इवेंट संदर्भ
* **[Python asyncio दस्तावेज़](https://docs.python.org/3/library/asyncio.html)** - आधिकारिक asyncio गाइड
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - आधिकारिक gRPC Python गाइड

---

**याद रखें:** स्ट्रीम रीयल-टाइम बाज़ार डेटा के शक्तिशाली उपकरण हैं, लेकिन उन्हें उचित जीवनचक्र प्रबंधन चाहिए। cancellation_event में महारत हासिल करें, हमेशा finally ब्लॉक में सफाई करें, और आपका स्ट्रीमिंग कोड मज़बूत तथा रिसाव-मुक्त होगा। शुभ स्ट्रीमिंग! 🚀
