# មគ្គុទេសក៍គ្រប់គ្រងស្ទ្រីម gRPC និងការជាវ

> **មគ្គុទេសក៍ពេញលេញ** សម្រាប់ធ្វើការជាមួយការជាវពេលវេលាជាក់ស្តែងក្នុង PyMT4

ឯកសារនេះគ្របដណ្តប់៖

- ✅ **របៀបជាវឱ្យបានត្រឹមត្រូវ** ចំពោះស្ទ្រីមទិន្នន័យទីផ្សារ
- ✅ **របៀបបញ្ឈប់ការជាវ** ដោយមិនឱ្យមានការលេចធ្លាយធនធាន
- ✅ **លំនាំទូទៅ** ពីសាមញ្ញទៅកម្រិតខ្ពស់
- ✅ **ស្ថាបត្យកម្ម** និងយន្តការសុវត្ថិភាពដែលមានស្រាប់
- ✅ **ការដោះស្រាយបញ្ហា** និងការអនុវត្តល្អបំផុត

---

## មាតិកា {#ចាប់ផ្តើមរហ័ស-ការជាវសាមញ្ញ}

1. [ចាប់ផ្តើមរហ័ស - ការជាវសាមញ្ញ](#ចាប់ផ្តើមរហ័ស-ការជាវសាមញ្ញ)
2. [វិធីសាស្ត្រស្ទ្រីមដែលមាន](#វិធីសាស្ត្រស្ទ្រីមដែលមាន)
3. [លំនាំពេញលេញ (សាមញ្ញ → កម្រិតខ្ពស់)](#លំនាំពេញលេញ-សាមញ្ញ-កម្រិតខ្ពស់)
4. [បញ្ហា៖ ហេតុអ្វីស្ទ្រីមត្រូវការការគ្រប់គ្រង](#បញ្ហា-ហេតុអ្វីស្ទ្រីមត្រូវការការគ្រប់គ្រង)
5. [ដំណោះស្រាយ និងការអនុវត្តល្អបំផុត](#ដំណោះស្រាយ-និងការអនុវត្តល្អបំផុត)
6. [ឧទាហរណ៍កម្រិតខ្ពស់ជាមួយ Enum](#ឧទាហរណ៍កម្រិតខ្ពស់ជាមួយ-enum)
7. [ស្ទ្រីមដំណាលគ្នាច្រើន](#ស្ទ្រីមដំណាលគ្នាច្រើន)
8. [ស្ថាបត្យកម្ម និងសុវត្ថិភាព](#សម្គាល់ស្ថាបត្យកម្ម)
9. [ការដោះស្រាយបញ្ហា](#ការដោះស្រាយបញ្ហា-និងការលេចធ្លាយភារកិច្ចអសមកាល)

---

## ចាប់ផ្តើមរហ័ស - ការជាវសាមញ្ញ {#វិធីសាស្ត្រស្ទ្រីមដែលមាន}

### 1️⃣ លំនាំសាមញ្ញបំផុត (អស់ពេលដោយស្វ័យប្រវត្តិ)

**ប្រើ asyncio.wait_for** - បញ្ឈប់ដោយស្វ័យប្រវត្តិបន្ទាប់ពីអស់ពេល៖

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # រៀបចំការភ្ជាប់
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ ស្ទ្រីមរយៈពេល ១០ វិនាទី - បញ្ឈប់ដោយស្វ័យប្រវត្តិ!
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: តម្លៃទិញ={tick.bid:.5f}, តម្លៃលក់={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("ស្ទ្រីមបានបញ្ចប់")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(main())
```

**ពេលគួរប្រើ៖** ឧទាហរណ៍រហ័ស ការសាកល្បង និងវគ្គតាមដានខ្លី

---

### 2️⃣ លំនាំគ្រប់គ្រងដោយដៃ

**សម្រាប់ការគ្រប់គ្រងពេញលេញ** - អ្នកជាអ្នកសម្រេចថាពេលណាត្រូវបញ្ឈប់៖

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

    # ✅ បង្កើតព្រឹត្តិការណ៍បោះបង់
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"តម្លៃ៖ {tick.bid:.5f}")

    # ចាប់ផ្តើមតាមដាននៅផ្ទៃខាងក្រោយ
    monitor_task = asyncio.create_task(monitor_prices())

    # ... ធ្វើការងារផ្សេងទៀត ...

    # បញ្ឈប់នៅពេលត្រូវការ
    await asyncio.sleep(5)
    cancel_event.set()  # បញ្ជូនសញ្ញាឱ្យស្ទ្រីមបញ្ឈប់
    await asyncio.sleep(0.5)  # ផ្តល់ពេលឱ្យស្ទ្រីមសម្អាតធនធាន

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(main())
```

**ពេលគួរប្រើ៖** ការតាមដានរយៈពេលវែង សេវាផ្ទៃខាងក្រោយ និងកម្មវិធីផលិតកម្ម

---

## វិធីសាស្ត្រស្ទ្រីមដែលមាន {#លំនាំពេញលេញ-សាមញ្ញ-កម្រិតខ្ពស់}

### MT4Account (ស្ទ្រីមកម្រិតទាប)

វិធីសាស្ត្រស្ទ្រីមទាំងអស់ត្រឡប់ **async generator** ដែលផ្តល់វត្ថុទិន្នន័យ។

| វិធីសាស្ត្រ | ការពិពណ៌នា | ត្រឡប់ (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | ធីកតម្លៃពេលវេលាជាក់ស្តែងសម្រាប់និមិត្តសញ្ញា | `OnSymbolTickData` |
| `on_trade()` | ព្រឹត្តិការណ៍ជួញដូរ (order ត្រូវបានបើក ធ្វើបច្ចុប្បន្នភាព ដកចេញ) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | បញ្ជីផ្ទាល់នៃ ticket របស់ order បើក និង order រង់ចាំ | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | បច្ចុប្បន្នភាព P&L របស់ order បើក (+ រូបថតគណនី) | `OnOpenedOrdersProfitData` |

**ទាំងអស់គាំទ្រប៉ារ៉ាម៉ែត្រ `cancellation_event` សម្រាប់ការបញ្ឈប់ដោយរលូន។**

> MT4 មានវិធីសាស្ត្រស្ទ្រីមបួន។ មិនមាន `on_trade_transaction` /
> `on_position_profit` / ស្ទ្រីម DOM ទេ — ទាំងនោះមានតែក្នុង MT5 ប៉ុណ្ណោះ។

**ឯកសារ៖**
- [ទិដ្ឋភាពទូទៅនៃវិធីសាស្ត្រស្ទ្រីម](../MT4Account/MT4Account.Master.Overview.md)

**ឧទាហរណ៍៖**

- `examples/1_lowlevel/03_streaming_methods.py` - ឧទាហរណ៍ស្ទ្រីមកម្រិតទាប
- `examples/main.py streaming` - ដំណើរការដូចគ្នាតាមចំណុចចូលតែមួយ

---

## លំនាំពេញលេញ (សាមញ្ញ → កម្រិតខ្ពស់) {#បញ្ហា-ហេតុអ្វីស្ទ្រីមត្រូវការការគ្រប់គ្រង}

### លំនាំ ១៖ ឧទាហរណ៍រហ័ស (៥-១០ វិនាទី)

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
        # ✅ អស់ពេលដោយស្វ័យប្រវត្តិ - ស័ក្តិសមសម្រាប់ការសាកល្បង
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"ធីក #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(quick_stream_example())
# បញ្ឈប់បន្ទាប់ពី ៥ tick ឬ ១០ វិនាទីដោយស្វ័យប្រវត្តិ ✅
```

---

### លំនាំ ២៖ ស្ទ្រីមកំណត់តាមចំនួនព្រឹត្តិការណ៍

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
                print(f"បានដល់ចំនួនព្រឹត្តិការណ៍អតិបរមា ({max_events}) - កំពុងបញ្ឈប់")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # រង់ចាំការសម្អាតដោយរលូន
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(event_limited_streaming())
```

---

### លំនាំ ៣៖ បញ្ឈប់តាមលក្ខខណ្ឌ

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
        # ✅ បញ្ឈប់នៅពេលលក្ខខណ្ឌជាក់លាក់ត្រូវបានបំពេញ
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"តម្លៃ៖ {tick.bid:.5f}")

            # បញ្ឈប់ប្រសិនបើតម្លៃឆ្លងកាត់កម្រិត
            if tick.bid > 1.10000:
                print("បានដល់តម្លៃគោលដៅហើយ!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(condition_based_stop())
```

---

### លំនាំ ៤៖ សេវាផ្ទៃខាងក្រោយជាមួយការគ្រប់គ្រងដោយដៃ

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """ចាប់ផ្តើមតាមដាននៅផ្ទៃខាងក្រោយ"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """រង្វិលជុំតាមដានផ្ទៃក្នុង"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """ដំណើរការ tick នីមួយៗ"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # តក្កវិជ្ជារបស់អ្នកនៅទីនេះ...

    async def stop(self):
        """បញ្ឈប់ការតាមដានដោយរលូន"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # ផ្តល់ពេលសម្រាប់សម្អាត
            await self.task

# ការប្រើប្រាស់៖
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

    print("កំពុងតាមដាន... ចុច Ctrl+C ដើម្បីបញ្ឈប់")
    await asyncio.sleep(30)  # តាមដានរយៈពេល ៣០ វិនាទី

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(main())
```

---

## បញ្ហា៖ ហេតុអ្វីស្ទ្រីមត្រូវការការគ្រប់គ្រង {#ដំណោះស្រាយ-និងការអនុវត្តល្អបំផុត}

នៅពេលធ្វើការជាមួយស្ទ្រីម gRPC ក្នុង PyMT4 ការយល់ដឹងអំពីវដ្តជីវិតរបស់ស្ទ្រីមមានសារៈសំខាន់៖

**ការជាវស្ទ្រីម** (`on_symbol_tick`, `on_trade` ជាដើម) គឺជា **ភារកិច្ចអសមកាលសកម្មដែលមានការភ្ជាប់បណ្តាញ** ហើយបន្តដំណើរការរហូតដល់ត្រូវបានបញ្ឈប់យ៉ាងច្បាស់។

---

## ការពន្យល់បញ្ហា {#ឧទាហរណ៍កម្រិតខ្ពស់ជាមួយ-enum}

### អ្វីដែលកើតឡើងនៅពេលមិនសម្អាតឱ្យបានត្រឹមត្រូវ

```python
# ❌ អាក្រក់៖ ស្ទ្រីមបន្តដំណើរការជារៀងរហូត
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"ធីក៖ {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ បញ្ហា៖ ស្ទ្រីមនៅតែដំណើរការនៅផ្ទៃខាងក្រោយ!
                   # ❌ បញ្ហា៖ ការភ្ជាប់ gRPC មិនបានបិទ!

    # ❌ ស្ទ្រីមបន្តប្រើប្រាស់ធនធាន
    # ❌ ការភ្ជាប់បណ្តាញនៅតែបើក
    # ❌ អង្គចងចាំកើនឡើងបន្តិចម្ដងៗ
```

**លទ្ធផល៖**

- ភារកិច្ចអសមកាលផ្ទៃខាងក្រោយបន្តប្រើប្រាស់ធនធាន
- ស្ថានីយ MT4 បន្តផ្ញើបច្ចុប្បន្នភាព
- **ការលេចធ្លាយភារកិច្ចអសមកាល** - ភារកិច្ចកកកុញក្នុង event loop
- ការភ្ជាប់បណ្តាញនៅតែបើក
- ស្ទ្រីមដែលត្រូវបានបោះបង់ច្រើន = **ការលេចធ្លាយធនធានធ្ងន់ធ្ងរ**

---

## ដំណោះស្រាយ និងការអនុវត្តល្អបំផុត {#ស្ទ្រីមដំណាលគ្នាច្រើន}

## ដំណោះស្រាយ ១៖ ប្រើ cancellation_event ជានិច្ច ✅ {#សម្គាល់ស្ថាបត្យកម្ម}

### លំនាំ ១៖ បង្កើត cancellation_event ឱ្យបានឆាប់

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ សំខាន់៖ បង្កើតព្រឹត្តិការណ៍បោះបង់
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ បញ្ជូនទៅស្ទ្រីម
        ):
            tick = tick_data.symbol_tick
            print(f"តម្លៃ៖ {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ ត្រឹមត្រូវ៖ បញ្ជូនសញ្ញាឱ្យបញ្ឈប់
                break

    finally:
        # ✅ សំខាន់៖ ផ្តល់ពេលឱ្យស្ទ្រីមសម្អាតធនធាន
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(proper_cancellation())
```

### លំនាំ ២៖ អស់ពេលជាមួយ asyncio.wait_for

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
                print(f"តម្លៃ៖ {tick_data.symbol_tick.bid:.5f}")

        # ✅ បញ្ឈប់ដោយស្វ័យប្រវត្តិបន្ទាប់ពី ៣០ វិនាទី
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("ស្ទ្រីមបានដល់ពេលអស់")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(timeout_pattern())
```

---

## ដំណោះស្រាយ ២៖ សម្អាតក្នុងប្លុក finally ជានិច្ច ✅ {#ការដោះស្រាយបញ្ហា-និងការលេចធ្លាយភារកិច្ចអសមកាល}

**សំខាន់៖** បិទ channel ជានិច្ច ហើយរង់ចាំការសម្អាតស្ទ្រីម

### ✅ ត្រឹមត្រូវ - ការសម្អាតត្រឹមត្រូវ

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
            # ដំណើរការទិន្នន័យ...
            pass

    finally:
        # ✅ សំខាន់៖ លំដាប់សម្អាតត្រឹមត្រូវ
        # ជំហានទី ១៖ បញ្ជូនសញ្ញាឱ្យស្ទ្រីមទាំងអស់បញ្ឈប់
        cancel_event.set()

        # ជំហានទី ២៖ រង់ចាំការសម្អាតដោយរលូន (០.៥-១.០ វិនាទី)
        await asyncio.sleep(0.5)

        # ជំហានទី ៣៖ បិទ channel gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(proper_cleanup())
```

---

## កំហុសស្ទ្រីមទូទៅ

### ❌ កំហុស ១៖ គ្មានព្រឹត្តិការណ៍បោះបង់

```python
# ❌ ខុស៖ គ្មានវិធីបញ្ឈប់ស្ទ្រីមដោយរលូន
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # ប្រសិនបើអ្នកចង់បញ្ឈប់ - អ្នកមិនអាចបញ្ឈប់ដោយរលូនបានទេ!
```

**ការកែ៖**
```python
# ✅ ត្រឹមត្រូវ៖ អាចបញ្ឈប់ដោយរលូនបានគ្រប់ពេល
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # ឥឡូវអាចហៅ cancel_event.set() ដើម្បីបញ្ឈប់
```

---

### ❌ កំហុស ២៖ ចេញពីរង្វិលជុំដោយមិនសម្អាត

```python
# ❌ ខុស៖ break មិនសម្អាតធនធាន
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ ស្ទ្រីមនៅតែដំណើរការ!

    # ❌ គ្មានការសម្អាត - ធនធានលេចធ្លាយ!
```

**ការកែ៖**
```python
# ✅ ត្រឹមត្រូវ៖ សម្អាតត្រឹមត្រូវក្នុង finally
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
        await asyncio.sleep(0.5)  # ✅ ពេលសម្រាប់សម្អាត
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")
```

---

### ❌ កំហុស ៣៖ មិនបិទ channel

```python
# ❌ ខុស៖ channel មិនដែលត្រូវបានបិទ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # ដំណើរការ...
        pass

    # ❌ ភ្លេចបិទ channel - ការភ្ជាប់លេចធ្លាយ!
```

**ការកែ៖**
```python
# ✅ ត្រឹមត្រូវ៖ បិទក្នុង finally ជានិច្ច
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # ដំណើរការ...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ សំខាន់៖ បិទជានិច្ច
```

---

## ឧទាហរណ៍កម្រិតខ្ពស់ជាមួយ Enum

### ឧទាហរណ៍ ១៖ តាមដានព្រឹត្តិការណ៍ជួញដូរ

`on_trade` ផ្តល់ `OnTradeData` ដែលមាន `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) និង
ទិន្នន័យ `event_data` (`OnTadeEventData`) ដែលមានបញ្ជីបួន៖ `new_orders`,
`updated_orders`, `removed_orders` និង `new_history_orders`។ order នីមួយៗមាន
វាល `type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …)។

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """តាមដានព្រឹត្តិការណ៍ជួញដូរ និងដាក់ស្លាកប្រតិបត្តិការ order ដោយប្រើ enum របស់ protobuf។"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ តម្លៃ enum ប្រភេទប្រតិបត្តិការ (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("កំពុងតាមដានព្រឹត្តិការណ៍ជួញដូរ...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "ទិញ" if o.type == BUY else ("លក់" if o.type == SELL else str(o.type))
                print(f"[ថ្មី] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[បានធ្វើបច្ចុប្បន្នភាព] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} ចំណេញ={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[បានដកចេញ] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(monitor_trade_events())
```

---

### ឧទាហរណ៍ ២៖ តម្រៀប order បើកតាមចំណេញ

`on_opened_orders_profit` ផ្តល់ `OnOpenedOrdersProfitData`។ order ដែលបានធ្វើបច្ចុប្បន្នភាព
ស្ថិតក្នុង `opened_orders_with_profit_updated` ហើយធាតុនីមួយៗបង្ហាញ `ticket`, `symbol`,
`order_profit`, `lots`, `type` ជាដើម។

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """តាមដាន P&L របស់ order បើក និងតម្រៀបតាមចំណេញ។"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("កំពុងតាមដានបញ្ជាទិញបើក (តម្រៀបតាមចំណេញ)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ ប្រមូល order ដែលបានធ្វើបច្ចុប្បន្នភាពទាំងអស់
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ តម្រៀបតាមចំណេញ (ចុះ - អ្នកឈ្នះមុន)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[បច្ចុប្បន្នភាព] ចំនួនបញ្ជាទិញបើកសរុប៖ {len(orders_sorted)}")
            print(f"{'និមិត្តសញ្ញា':<10} {'សំបុត្រ':<10} {'ចំណេញ':<12} {'ស្ថានភាព':<10}")
            print("-" * 60)

            # ✅ បង្ហាញអ្នកឈ្នះកំពូល ៥ និងអ្នកចាញ់កំពូល ៥
            for o in orders_sorted[:5]:  # អ្នកឈ្នះកំពូល ៥
                status = "✅ ចំណេញ" if o.order_profit > 0 else "❌ ខាត"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... បានលុបបញ្ជាទិញកណ្តាល ...")

            for o in orders_sorted[-5:]:  # អ្នកចាញ់កំពូល ៥
                status = "✅ ចំណេញ" if o.order_profit > 0 else "❌ ខាត"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ គណនាស្ថិតិ
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"ចំណេញ/ខាតសរុប៖ {total_profit:+.2f} | អ្នកឈ្នះ៖ {winners} | អ្នកចាញ់៖ {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(sort_orders_by_profit())
```

---

### ឧទាហរណ៍ ៣៖ ត្រង order រង់ចាំតាមប្រភេទប្រតិបត្តិការ

order របស់ MT4 មាន **ប្រភេទ** ប្រតិបត្តិការ (`SUB_ORDER_OPERATION_TYPE`) មិនមែន
*ស្ថានភាព* order បែប MT5 ទេ។ ប្រើតម្លៃ `SUB_OP_*LIMIT` / `SUB_OP_*STOP` ដើម្បីជ្រើស
order រង់ចាំ ហើយអាន `updated_orders` (នីមួយៗមាន `previous` / `current`) សម្រាប់ការផ្លាស់ប្តូរ SL/TP។

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """តាមដានព្រឹត្តិការណ៍ជួញដូរ និងជ្រើស order រង់ចាំ (limit/stop)។"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ តម្លៃ enum ប្រភេទប្រតិបត្តិការរង់ចាំ
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "ទិញ LIMIT",
        OP.SUB_OP_SELLLIMIT: "លក់ LIMIT",
        OP.SUB_OP_BUYSTOP:   "ទិញ STOP",
        OP.SUB_OP_SELLSTOP:  "លក់ STOP",
    }

    try:
        print("កំពុងតាមដានបញ្ជាទិញរង់ចាំ...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ order ថ្មី - រក្សាទុកតែ order រង់ចាំ
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[រង់ចាំថ្មី] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ order ដែលបានធ្វើបច្ចុប្បន្នភាព - រាយការណ៍ការផ្លាស់ប្តូរ SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[បានកែប្រែ] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ order ដែលបានដកចេញ (បានបំពេញ ឬបានបោះបង់)
            for order in event.removed_orders:
                print(f"[បានដកចេញ] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(filter_pending_orders())
```

---

### ឧទាហរណ៍ ៤៖ ប្រមូលផ្តុំធីកច្រើននិមិត្តសញ្ញាជាមួយការតម្រៀប

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    ប្រមូលផ្តុំ tick ពីនិមិត្តសញ្ញាច្រើន ហើយតម្រៀបតាម spread។
    បង្ហាញការដំណើរការទិន្នន័យកម្រិតខ្ពស់ជាមួយនិមិត្តសញ្ញាច្រើន។
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ តាមដាន tick ចុងក្រោយសម្រាប់និមិត្តសញ្ញានីមួយៗ
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"កំពុងតាមដាន {len(symbols)} និមិត្តសញ្ញា តម្រៀបតាមគម្លាត...")
        print("-" * 80)

        update_interval = 5  # បោះពុម្ពលទ្ធផលដែលបានតម្រៀបរៀងរាល់ ៥ tick
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ ធ្វើបច្ចុប្បន្នភាព tick ចុងក្រោយសម្រាប់និមិត្តសញ្ញា
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ រៀងរាល់ N tick បង្ហាញសេចក្តីសង្ខេបដែលបានតម្រៀប
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] សេចក្តីសង្ខេបធីក (តម្រៀបតាមគម្លាត)៖")
                print("-" * 80)
                print(f"{'លំដាប់':<6} {'និមិត្តសញ្ញា':<10} {'តម្លៃទិញ':<12} {'តម្លៃលក់':<12} {'គម្លាត':<10} {'ធីក':<8}")
                print("-" * 80)

                # ✅ គណនា spread ហើយតម្រៀប
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # តម្រៀបតាម spread (ឡើង - តូចបំផុតមុន)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ បង្ហាញលទ្ធផលដែលបានតម្រៀប
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # សម្រាប់គូ ៤ ខ្ទង់
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"ចំនួនធីកដែលបានទទួលសរុប៖ {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## ស្ទ្រីមដំណាលគ្នាច្រើន

### ឧទាហរណ៍៖ ដំណើរការស្ទ្រីមច្រើនក្នុងពេលតែមួយ

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    ដំណើរការវិធីសាស្ត្រស្ទ្រីមច្រើនក្នុងពេលដំណាលគ្នា។
    បង្ហាញការគ្រប់គ្រងស្ទ្រីមច្រើនឱ្យបានត្រឹមត្រូវ។
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ ព្រឹត្តិការណ៍បោះបង់តែមួយសម្រាប់ស្ទ្រីមទាំងអស់
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """តាមដានទិន្នន័យ tick"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[ធីក] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[កំហុសធីក] {e}")

    async def stream_trades():
        """តាមដានព្រឹត្តិការណ៍ជួញដូរ"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[ជួញដូរ] បានទទួលព្រឹត្តិការណ៍៖ {trade_data.type}")
        except Exception as e:
            print(f"[កំហុសជួញដូរ] {e}")

    async def stream_profits():
        """តាមដានចំណេញរបស់ order បើក"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[ចំណេញ] បានធ្វើបច្ចុប្បន្នភាព {total_orders} បញ្ជាទិញ")
        except Exception as e:
            print(f"[កំហុសចំណេញ] {e}")

    async def auto_stop(duration: float):
        """បញ្ឈប់ដោយស្វ័យប្រវត្តិបន្ទាប់ពីរយៈពេល"""
        await asyncio.sleep(duration)
        print(f"\n[បញ្ឈប់] បញ្ឈប់ដោយស្វ័យប្រវត្តិបន្ទាប់ពី {duration} វិនាទី...")
        cancel_event.set()

    try:
        print("កំពុងចាប់ផ្តើមស្ទ្រីមដំណាលគ្នាច្រើន...")
        print("-" * 60)

        # ✅ ដំណើរការស្ទ្រីមទាំងអស់ក្នុងពេលដំណាលគ្នា
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # បញ្ឈប់ទាំងអស់បន្ទាប់ពី ៣០ វិនាទី
        )

    finally:
        # ✅ ធានាថាព្រឹត្តិការណ៍បោះបង់ត្រូវបានកំណត់
        cancel_event.set()

        # ✅ រង់ចាំឱ្យស្ទ្រីមទាំងអស់សម្អាត
        await asyncio.sleep(0.5)

        # ✅ បិទ channel
        try:
            await account.channel.close()
            print("[រួចរាល់] ស្ទ្រីមទាំងអស់បានបញ្ឈប់ដោយរលូន")
        except Exception as e:
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## សម្គាល់ស្ថាបត្យកម្ម

### របៀបដែលស្ទ្រីម Python ដំណើរការក្នុង MT4Account

**🔑 ការយល់ដឹងសំខាន់៖**

**វិធីសាស្ត្រស្ទ្រីមទាំងអស់** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) ប្រើ **យន្តការលាក់ដូចគ្នា** នៅផ្ទៃក្នុង៖ `execute_stream_with_reconnect`។

នេះជាមូលហេតុដែល៖
- ឥរិយាបថរង្វិលជុំ while អនុវត្តចំពោះប្រតិបត្តិការស្ទ្រីម **ទាំងអស់**
- យន្តការ `cancellation_event` ត្រូវការសម្រាប់វិធីសាស្ត្រស្ទ្រីម **ទាំងអស់**
- ច្បាប់សម្អាតធនធាន **ដូចគ្នាបេះបិទ** សម្រាប់ប្រតិបត្តិការស្ទ្រីមទាំងអស់

**អ្នកប្រើមិនឃើញផ្នែកនេះដោយផ្ទាល់ទេ** - នៅពេលអ្នកហៅ `account.on_symbol_tick()` វាហៅ `execute_stream_with_reconnect` នៅផ្ទៃក្នុង ដែលមានរង្វិលជុំភ្ជាប់ឡើងវិញគ្មានទីបញ្ចប់។

**លំហូរទិន្នន័យ៖**

```
កូដអ្នកប្រើ (រង្វិលជុំ async for)
    ↓
Async generator (ផ្តល់ទិន្នន័យ)
    ↓
execute_stream_with_reconnect (ភារកិច្ចអសមកាលផ្ទៃខាងក្រោយ)
    ↓
gRPC ClientStream
    ↓
បណ្តាញ (ទៅស្ថានីយ MT4)
```

**ការបញ្ជូនសញ្ញាបោះបង់៖**
```
កូដអ្នកប្រើ → cancellation_event → async generator → ការហៅ gRPC → បណ្តាញ
```

**នៅពេលអ្នកកំណត់ cancellation_event៖**

1. អ្នកប្រើហៅ `cancel_event.set()` ក្នុងកូដរបស់ខ្លួន
2. រង្វិលជុំ while ពិនិត្យលក្ខខណ្ឌនៅជុំបន្ទាប់៖
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # បន្ទាប់ពី .set() → លក្ខខណ្ឌទាំងពីរជា False → រង្វិលជុំបញ្ឈប់
   ```
3. ជុំបច្ចុប្បន្នបញ្ចប់ (async for ផ្តល់ទិន្នន័យចុងក្រោយ)
4. ប្លុក `finally` ដំណើរការ → `stream.cancel()` បិទស្ទ្រីម gRPC ✅
5. រង្វិលជុំចេញ (មិនបង្កើតស្ទ្រីមថ្មី)
6. ការភ្ជាប់បណ្តាញបិទ
7. ធនធានត្រូវបានដោះលែង ✅

**ចំណុចសំខាន់៖** រង្វិលជុំ while ពិនិត្យ `cancellation_event.is_set()` **នៅគ្រប់ជុំ**។ ការហៅ `.set()` ធ្វើឱ្យរង្វិលជុំចេញបន្ទាប់ពីស្ទ្រីមបច្ចុប្បន្នបញ្ចប់។

### យន្តការសម្អាតរបស់ MT4Account

⚠️ **សំខាន់៖** យន្តការនេះជា **ផ្នែកផ្ទៃក្នុងនៃវិធីសាស្ត្រស្ទ្រីមទាំងអស់**។ នៅពេលអ្នកហៅវិធីសាស្ត្រស្ទ្រីមណាមួយ (`on_symbol_tick`, `on_trade` ជាដើម) អ្នកកំពុងប្រើ `execute_stream_with_reconnect` នៅពីក្រោយឆាក។

វិធីសាស្ត្រ `execute_stream_with_reconnect` មានតក្កវិជ្ជាភ្ជាប់ឡើងវិញដែលមានស្រាប់ ជាមួយការសម្អាតស្ទ្រីមដោយស្វ័យប្រវត្តិ៖

```python
# ក្នុង MT4Account (រចនាសម្ព័ន្ធពិត)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ សំខាន់៖ រង្វិលជុំភ្ជាប់ឡើងវិញគ្មានទីបញ្ចប់
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # ផ្តល់ទិន្នន័យទៅអ្នកប្រើ
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # កំហុសបណ្តាញ → ព្យាយាមភ្ជាប់ឡើងវិញ
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ បិទស្ទ្រីម gRPC បច្ចុប្បន្នជានិច្ច

        # តក្កវិជ្ជាភ្ជាប់ឡើងវិញ
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ រង្វិលជុំបន្ត → បង្កើតស្ទ្រីមថ្មី
        else:
            break  # ចេញតែនៅទីនេះ
```

**អត្ថន័យ៖**

✅ **អ្វីដែលវាធ្វើ៖**
- បិទស្ទ្រីម gRPC បច្ចុប្បន្នដោយស្វ័យប្រវត្តិ (ក្នុងប្លុក `finally`)
- ដោះស្រាយកំហុសបណ្តាញដោយភ្ជាប់ឡើងវិញដោយស្វ័យប្រវត្តិ
- សម្អាតធនធានសម្រាប់ស្ទ្រីមនីមួយៗ

⚠️ **អ្វីដែលវាមិនធ្វើ៖**
- **បញ្ឈប់រង្វិលជុំភ្ជាប់ឡើងវិញ** ដោយគ្មាន `cancellation_event`
- **រារាំងស្ទ្រីមថ្មី** មិនឱ្យត្រូវបានបង្កើត

**ការយល់ដឹងសំខាន់៖**

```python
# ❌ ដោយគ្មាន cancellation_event៖
async for tick in account.on_symbol_tick(["EURUSD"]):  # គ្មាន cancellation_event!
    if count >= 10:
        break  # អ្នកប្រើចេញពីរង្វិលជុំ → ស្ទ្រីមបច្ចុប្បន្នបិទ ✅
                # ប៉ុន្តែរង្វិលជុំ while បន្ត → បង្កើតស្ទ្រីមថ្មី ❌
                # → លេចធ្លាយ៖ ស្ទ្រីមគ្មានម្ចាស់នៅតែដំណើរការ

# ✅ ជាមួយ cancellation_event៖
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # បញ្ឈប់រង្វិលជុំ while ✅
        break               # ស្ទ្រីមបច្ចុប្បន្នបិទ ✅
                            # → ស្អាត៖ មិនបង្កើតស្ទ្រីមថ្មី
```

**សេចក្តីសន្និដ្ឋាន៖**
- ✅ `stream.cancel()` សម្អាតស្ទ្រីម **បច្ចុប្បន្ន**
- ❌ **មានតែ** `cancellation_event.set()` ទេដែលបញ្ឈប់ **រង្វិលជុំ while ភ្ជាប់ឡើងវិញ**
- 🔑 **របៀបដំណើរការ**៖ `while cancellation_event is None or not cancellation_event.is_set()` ពិនិត្យនៅគ្រប់ជុំ
- 🔴 **ដោយគ្មាន cancellation_event** → លក្ខខណ្ឌ while តែងតែជា True → រង្វិលជុំដំណើរការជារៀងរហូត → **លេចធ្លាយ**
- 🔴 **មាន cancellation_event ប៉ុន្តែមិនហៅ .set()** → លក្ខខណ្ឌ while នៅតែជា True → រង្វិលជុំដំណើរការជារៀងរហូត → **លេចធ្លាយ**
- ✅ **ជាមួយ cancellation_event.set()** → លក្ខខណ្ឌ while ក្លាយជា False → រង្វិលជុំបញ្ឈប់ → **ស្អាត**
- ✅ **អ្នកត្រូវតែបិទ channel** ដើម្បីដោះលែងការភ្ជាប់ gRPC

---

## អនុសាសន៍

### ✅ គួរធ្វើ៖

1. **ប្រើ `cancellation_event` ជានិច្ច** ជាមួយវិធីសាស្ត្រស្ទ្រីម
2. **ហៅ `cancel_event.set()` ជានិច្ច** មុនពេលចេញ
3. **ប្រើប្លុក `try/finally` ជានិច្ច** សម្រាប់ការសម្អាត
4. **រង់ចាំ ០.៥-១.០ វិនាទីជានិច្ច** បន្ទាប់ពីកំណត់ cancellation_event
5. **បិទ channel ជានិច្ច** ក្នុងប្លុក finally៖ `await account.channel.close()`
6. **ប្រើ `asyncio.wait_for()`** សម្រាប់ការអស់ពេលដោយស្វ័យប្រវត្តិ
7. **ប្រើ `asyncio.gather()`** ដើម្បីដំណើរការស្ទ្រីមច្រើនក្នុងពេលដំណាលគ្នា

### ❌ មិនគួរធ្វើ៖

1. **កុំចាប់ផ្តើមស្ទ្រីមដោយគ្មាន cancellation_event**
2. **កុំចេញពីរង្វិលជុំដោយមិនកំណត់ cancellation_event**
3. **កុំភ្លេចប្លុក finally** ដែលមានកូដសម្អាត
4. **កុំរំលងរយៈពេលរង់ចាំ** បន្ទាប់ពីការបោះបង់
5. **កុំទុក channel បើក** បន្ទាប់ពីស្ទ្រីម
6. **កុំមិនអើពើ exception** ពីស្ទ្រីម

---

## ការដោះស្រាយបញ្ហា និងការលេចធ្លាយភារកិច្ចអសមកាល

### ពិនិត្យការលេចធ្លាយភារកិច្ច

```python
import asyncio

async def check_task_leaks():
    # មុនពេលស្ទ្រីម
    before = len(asyncio.all_tasks())
    print(f"ភារកិច្ចមុន៖ {before}")

    # កូដស្ទ្រីមរបស់អ្នកនៅទីនេះ...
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
            print(f"⚠️  ការព្រមានពេលផ្តាច់៖ {e}")

    # បន្ទាប់ពីស្ទ្រីម (រង់ចាំបន្តិចសម្រាប់ការសម្អាត)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"ភារកិច្ចក្រោយ៖ {after}")
    print(f"ភារកិច្ចដែលលេចធ្លាយ៖ {after - before}")
    # គួរតែជា ០-១ ប្រសិនបើបានសម្អាតត្រឹមត្រូវ

asyncio.run(check_task_leaks())
```

### បំបាត់កំហុសភារកិច្ចដែលកំពុងរង់ចាំ

```python
import asyncio

async def debug_pending_tasks():
    # ទទួលភារកិច្ចទាំងអស់
    tasks = asyncio.all_tasks()

    print(f"ភារកិច្ចរង់ចាំសរុប៖ {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"ភារកិច្ច {i}៖ {task.get_name()}")
        print(f"  កូរ៉ូទីន៖ {task.get_coro()}")
        print(f"  បានបញ្ចប់៖ {task.done()}")
        if not task.done():
            print(f"  ⚠️  នៅតែដំណើរការ!")
        print()
```

### លំនាំលេចធ្លាយទូទៅ

1. **មិនប្រើ cancellation_event៖**
   ```python
   # ❌ លេចធ្លាយ៖ ស្ទ្រីមមិនដែលបញ្ឈប់
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # ភ្លេចប៉ារ៉ាម៉ែត្រ cancellation_event
       pass
   ```

2. **មិនកំណត់ cancellation_event៖**
   ```python
   # ❌ លេចធ្លាយ៖ ស្ទ្រីមបន្តដំណើរការបន្ទាប់ពី break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # ភ្លេច cancel_event.set()
   ```

3. **មិនបិទ channel៖**
   ```python
   # ❌ លេចធ្លាយ៖ ការភ្ជាប់នៅតែបើក
   cancel_event.set()
   await asyncio.sleep(0.5)
   # ភ្លេច await account.channel.close()
   ```

---

## សូមមើលផងដែរ

* **[ទិដ្ឋភាពទូទៅនៃវិធីសាស្ត្រស្ទ្រីម](../MT4Account/MT4Account.Master.Overview.md)** - ឯកសារពេញលេញនៃវិធីសាស្ត្រស្ទ្រីម
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - ឯកសារយោងស្ទ្រីមធីក
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - ឯកសារយោងព្រឹត្តិការណ៍ជួញដូរ
* **[ឯកសារ Python asyncio](https://docs.python.org/3/library/asyncio.html)** - មគ្គុទេសក៍ asyncio ផ្លូវការ
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - មគ្គុទេសក៍ gRPC Python ផ្លូវការ

---

**ចងចាំ៖** ស្ទ្រីមជាឧបករណ៍មានឥទ្ធិពលសម្រាប់ទិន្នន័យទីផ្សារពេលវេលាជាក់ស្តែង ប៉ុន្តែវាត្រូវការការគ្រប់គ្រងវដ្តជីវិតឱ្យបានត្រឹមត្រូវ។ ស្ទាត់ជំនាញ cancellation_event សម្អាតក្នុងប្លុក finally ជានិច្ច ហើយកូដស្ទ្រីមរបស់អ្នកនឹងរឹងមាំ និងគ្មានការលេចធ្លាយ។ សូមស្ទ្រីមដោយរីករាយ! 🚀
