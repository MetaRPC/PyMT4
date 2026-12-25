# ຄູ່ມືການຈັດການສະຕຣີມ gRPC ແລະ ການສະໝັກຮັບຂໍ້ມູນ

> **ຄູ່ມືຄົບຊຸດ** ສຳລັບການເຮັດວຽກກັບການສະໝັກຮັບຂໍ້ມູນແບບເວລາຈິງໃນ PyMT4

ເອກະສານນີ້ຄອບຄຸມ:

- ✅ **ວິທີສະໝັກຮັບຢ່າງຖືກຕ້ອງ** ກັບສະຕຣີມຂໍ້ມູນຕະຫຼາດ
- ✅ **ວິທີຢຸດການສະໝັກຮັບ** ໂດຍບໍ່ໃຫ້ຊັບພະຍາກອນຮົ່ວ
- ✅ **ຮູບແບບທົ່ວໄປ** ຈາກງ່າຍໄປຫາຂັ້ນສູງ
- ✅ **ສະຖາປັດຕະຍະກຳ** ແລະກົນໄກຄວາມປອດໄພທີ່ມີມາໃນຕົວ
- ✅ **ການແກ້ໄຂບັນຫາ** ແລະແນວປະຕິບັດທີ່ດີທີ່ສຸດ

---

## ສາລະບານ {#ເລີ່ມຕົ້ນໄວ-ການສະໝັກແບບງ່າຍ}

1. [ເລີ່ມຕົ້ນໄວ - ການສະໝັກແບບງ່າຍ](#ເລີ່ມຕົ້ນໄວ-ການສະໝັກແບບງ່າຍ)
2. [ວິທີການສະຕຣີມທີ່ມີໃຫ້ໃຊ້](#ວິທີການສະຕຣີມທີ່ມີໃຫ້ໃຊ້)
3. [ຮູບແບບຄົບຖ້ວນ (ງ່າຍ → ຂັ້ນສູງ)](#ຮູບແບບຄົບຖ້ວນ-ງ່າຍ-ຂັ້ນສູງ)
4. [ບັນຫາ: ເປັນຫຍັງສະຕຣີມຈຶ່ງຕ້ອງການການຈັດການ](#ບັນຫາ-ເປັນຫຍັງສະຕຣີມຈຶ່ງຕ້ອງການການຈັດການ)
5. [ວິທີແກ້ໄຂ ແລະ ແນວປະຕິບັດທີ່ດີທີ່ສຸດ](#ວິທີແກ້ໄຂ-ແລະ-ແນວປະຕິບັດທີ່ດີທີ່ສຸດ)
6. [ຕົວຢ່າງຂັ້ນສູງດ້ວຍ Enum](#ຕົວຢ່າງຂັ້ນສູງດ້ວຍ-enum)
7. [ສະຕຣີມພ້ອມກັນຫຼາຍສາຍ](#ສະຕຣີມພ້ອມກັນຫຼາຍສາຍ)
8. [ສະຖາປັດຕະຍະກຳ ແລະ ຄວາມປອດໄພ](#ໝາຍເຫດດ້ານສະຖາປັດຕະຍະກຳ)
9. [ການແກ້ໄຂບັນຫາ](#ການແກ້ໄຂບັນຫາ-ແລະ-ການຮົ່ວຂອງ-async-task)

---

## ເລີ່ມຕົ້ນໄວ - ການສະໝັກແບບງ່າຍ {#ວິທີການສະຕຣີມທີ່ມີໃຫ້ໃຊ້}

### 1️⃣ ຮູບແບບງ່າຍທີ່ສຸດ (ໝົດເວລາອັດຕະໂນມັດ)

**ໃຊ້ asyncio.wait_for** - ຢຸດອັດຕະໂນມັດເມື່ອໝົດເວລາ:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ຕັ້ງຄ່າການເຊື່ອມຕໍ່
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ ສະຕຣີມ 10 ວິນາທີ - ຢຸດອັດຕະໂນມັດ!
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
        print("ສະຕຣີມສິ້ນສຸດແລ້ວ")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(main())
```

**ເມື່ອໃດຄວນໃຊ້:** ຕົວຢ່າງໄວ, ການທົດສອບ, ການຕິດຕາມໄລຍະສັ້ນ

---

### 2️⃣ ຮູບແບບຄວບຄຸມດ້ວຍມື

**ສຳລັບການຄວບຄຸມເຕັມທີ່** - ທ່ານເປັນຜູ້ຕັດສິນໃຈວ່າຈະຢຸດເມື່ອໃດ:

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

    # ✅ ສ້າງເຫດການຍົກເລີກ
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"ລາຄາ: {tick.bid:.5f}")

    # ເລີ່ມຕິດຕາມໃນພື້ນຫຼັງ
    monitor_task = asyncio.create_task(monitor_prices())

    # ... ເຮັດວຽກອື່ນ ...

    # ຢຸດເມື່ອຕ້ອງການ
    await asyncio.sleep(5)
    cancel_event.set()  # ສົ່ງສັນຍານໃຫ້ສະຕຣີມຢຸດ
    await asyncio.sleep(0.5)  # ໃຫ້ເວລາສະຕຣີມທຳຄວາມສະອາດ

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(main())
```

**ເມື່ອໃດຄວນໃຊ້:** ການຕິດຕາມໄລຍະຍາວ, ບໍລິການພື້ນຫຼັງ, ແອັບພລິເຄຊັນຜະລິດ

---

## ວິທີການສະຕຣີມທີ່ມີໃຫ້ໃຊ້ {#ຮູບແບບຄົບຖ້ວນ-ງ່າຍ-ຂັ້ນສູງ}

### MT4Account (ສະຕຣີມລະດັບຕ່ຳ)

ວິທີການສະຕຣີມທັງໝົດສົ່ງຄືນ **async generator** ທີ່ສົ່ງອອກວັດຖຸຂໍ້ມູນ.

| ວິທີການ | ຄຳອະທິບາຍ | ສົ່ງຄືນ (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | ຕິກລາຄາແບບເວລາຈິງຂອງສັນຍາລັກ | `OnSymbolTickData` |
| `on_trade()` | ເຫດການເທຣດ (order ເປີດ, ອັບເດດ, ຖືກລຶບ) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | ລາຍການສົດຂອງ ticket order ທີ່ເປີດ ແລະ ລໍຖ້າ | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | ການອັບເດດ P&L ຂອງ order ທີ່ເປີດ (+ ພາບລວມບັນຊີ) | `OnOpenedOrdersProfitData` |

**ທຸກວິທີຮອງຮັບພາຣາມິເຕີ `cancellation_event` ເພື່ອຢຸດຢ່າງນຸ່ມນວນ.**

> MT4 ມີວິທີການສະຕຣີມສີ່ແບບ. ບໍ່ມີ `on_trade_transaction` /
> `on_position_profit` / ສະຕຣີມ DOM — ສິ່ງເຫຼົ່ານັ້ນມີສະເພາະໃນ MT5.

**ເອກະສານ:**
- [ພາບລວມວິທີການສະຕຣີມ](../MT4Account/MT4Account.Master.Overview.md)

**ຕົວຢ່າງ:**

- `examples/1_lowlevel/03_streaming_methods.py` - ຕົວຢ່າງສະຕຣີມລະດັບຕ່ຳ
- `examples/main.py streaming` - ຮັນສິ່ງດຽວກັນຜ່ານຈຸດເຂົ້າດຽວ

---

## ຮູບແບບຄົບຖ້ວນ (ງ່າຍ → ຂັ້ນສູງ) {#ບັນຫາ-ເປັນຫຍັງສະຕຣີມຈຶ່ງຕ້ອງການການຈັດການ}

### ຮູບແບບ 1: ຕົວຢ່າງໄວ (5-10 ວິນາທີ)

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
        # ✅ ໝົດເວລາອັດຕະໂນມັດ - ເໝາະສຳລັບການທົດສອບ
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"ຕິກ #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(quick_stream_example())
# ຢຸດຫຼັງ 5 ຕິກ ຫຼື 10 ວິນາທີອັດຕະໂນມັດ ✅
```

---

### ຮູບແບບ 2: ສະຕຣີມຈຳກັດຕາມຈຳນວນເຫດການ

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
                print(f"ເຖິງຈຳນວນເຫດການສູງສຸດ ({max_events}) ແລ້ວ - ກຳລັງຢຸດ")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ລໍຖ້າການທຳຄວາມສະອາດຢ່າງນຸ່ມນວນ
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(event_limited_streaming())
```

---

### ຮູບແບບ 3: ຢຸດຕາມເງື່ອນໄຂ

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
        # ✅ ຢຸດເມື່ອເງື່ອນໄຂສະເພາະຖືກຕອບສະໜອງ
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"ລາຄາ: {tick.bid:.5f}")

            # ຢຸດຖ້າລາຄາຂ້າມເກນ
            if tick.bid > 1.10000:
                print("ເຖິງລາຄາເປົ້າໝາຍແລ້ວ!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(condition_based_stop())
```

---

### ຮູບແບບ 4: ບໍລິການພື້ນຫຼັງພ້ອມການຄວບຄຸມດ້ວຍມື

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """ເລີ່ມຕິດຕາມໃນພື້ນຫຼັງ"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """ວົງຈອນຕິດຕາມພາຍໃນ"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """ປະມວນຜົນແຕ່ລະຕິກ"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # ໃສ່ຕັກກະຂອງທ່ານທີ່ນີ້...

    async def stop(self):
        """ຢຸດການຕິດຕາມຢ່າງນຸ່ມນວນ"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # ໃຫ້ເວລາທຳຄວາມສະອາດ
            await self.task

# ວິທີໃຊ້:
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

    print("ກຳລັງຕິດຕາມ... ກົດ Ctrl+C ເພື່ອຢຸດ")
    await asyncio.sleep(30)  # ຕິດຕາມ 30 ວິນາທີ

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(main())
```

---

## ບັນຫາ: ເປັນຫຍັງສະຕຣີມຈຶ່ງຕ້ອງການການຈັດການ {#ວິທີແກ້ໄຂ-ແລະ-ແນວປະຕິບັດທີ່ດີທີ່ສຸດ}

ເມື່ອເຮັດວຽກກັບສະຕຣີມ gRPC ໃນ PyMT4, ການເຂົ້າໃຈວົງຈອນຊີວິດຂອງສະຕຣີມແມ່ນສຳຄັນຫຼາຍ:

**ການສະໝັກຮັບສະຕຣີມ** (`on_symbol_tick`, `on_trade`, ແລະອື່ນໆ) ແມ່ນ **async task ທີ່ກຳລັງເຮັດວຽກພ້ອມການເຊື່ອມຕໍ່ເຄືອຂ່າຍ** ທີ່ຈະແລ່ນຕໍ່ໄປຈົນກວ່າຈະຖືກຢຸດຢ່າງຊັດເຈນ.

---

## ຄຳອະທິບາຍບັນຫາ {#ຕົວຢ່າງຂັ້ນສູງດ້ວຍ-enum}

### ສິ່ງທີ່ເກີດຂຶ້ນເມື່ອບໍ່ທຳຄວາມສະອາດຢ່າງຖືກຕ້ອງ

```python
# ❌ ບໍ່ດີ: ສະຕຣີມແລ່ນຕໍ່ໄປຕະຫຼອດ
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"ຕິກ: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ ບັນຫາ: ສະຕຣີມຍັງແລ່ນຢູ່ໃນພື້ນຫຼັງ!
                   # ❌ ບັນຫາ: ການເຊື່ອມຕໍ່ gRPC ບໍ່ໄດ້ຖືກປິດ!

    # ❌ ສະຕຣີມຍັງສືບຕໍ່ໃຊ້ຊັບພະຍາກອນ
    # ❌ ການເຊື່ອມຕໍ່ເຄືອຂ່າຍຍັງເປີດຢູ່
    # ❌ ໜ່ວຍຄວາມຈຳສະສົມຂຶ້ນເທື່ອລະນ້ອຍ
```

**ຜົນໄດ້ຮັບ:**

- async task ໃນພື້ນຫຼັງຍັງສືບຕໍ່ໃຊ້ຊັບພະຍາກອນ
- terminal MT4 ຍັງສືບຕໍ່ສົ່ງການອັບເດດ
- **ການຮົ່ວຂອງ async task** - task ສະສົມໃນ event loop
- ການເຊື່ອມຕໍ່ເຄືອຂ່າຍຍັງເປີດຢູ່
- ສະຕຣີມທີ່ຖືກປະຖິ້ມຫຼາຍສາຍ = **ການຮົ່ວຂອງຊັບພະຍາກອນຢ່າງຮ້າຍແຮງ**

---

## ວິທີແກ້ໄຂ ແລະ ແນວປະຕິບັດທີ່ດີທີ່ສຸດ {#ສະຕຣີມພ້ອມກັນຫຼາຍສາຍ}

## ວິທີແກ້ໄຂ 1: ໃຊ້ cancellation_event ສະເໝີ ✅ {#ໝາຍເຫດດ້ານສະຖາປັດຕະຍະກຳ}

### ຮູບແບບ 1: ສ້າງ cancellation_event ແຕ່ຫົວທີ

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ ສຳຄັນ: ສ້າງເຫດການຍົກເລີກ
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ ສົ່ງໃຫ້ສະຕຣີມ
        ):
            tick = tick_data.symbol_tick
            print(f"ລາຄາ: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ ຖືກຕ້ອງ: ສົ່ງສັນຍານໃຫ້ຢຸດ
                break

    finally:
        # ✅ ສຳຄັນ: ໃຫ້ເວລາສະຕຣີມທຳຄວາມສະອາດ
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(proper_cancellation())
```

### ຮູບແບບ 2: ໝົດເວລາດ້ວຍ asyncio.wait_for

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
                print(f"ລາຄາ: {tick_data.symbol_tick.bid:.5f}")

        # ✅ ຢຸດອັດຕະໂນມັດຫຼັງ 30 ວິນາທີ
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("ສະຕຣີມເຖິງເວລາໝົດແລ້ວ")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(timeout_pattern())
```

---

## ວິທີແກ້ໄຂ 2: ທຳຄວາມສະອາດໃນບລັອກ finally ສະເໝີ ✅ {#ການແກ້ໄຂບັນຫາ-ແລະ-ການຮົ່ວຂອງ-async-task}

**ສຳຄັນ:** ປິດ channel ແລະລໍຖ້າການທຳຄວາມສະອາດຂອງສະຕຣີມສະເໝີ

### ✅ ຖືກຕ້ອງ - ການທຳຄວາມສະອາດທີ່ເໝາະສົມ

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
            # ປະມວນຜົນຂໍ້ມູນ...
            pass

    finally:
        # ✅ ສຳຄັນ: ລຳດັບການທຳຄວາມສະອາດທີ່ຖືກຕ້ອງ
        # ຂັ້ນຕອນ 1: ສົ່ງສັນຍານໃຫ້ສະຕຣີມທັງໝົດຢຸດ
        cancel_event.set()

        # ຂັ້ນຕອນ 2: ລໍຖ້າການທຳຄວາມສະອາດຢ່າງນຸ່ມນວນ (0.5-1.0 ວິນາທີ)
        await asyncio.sleep(0.5)

        # ຂັ້ນຕອນ 3: ປິດ channel gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(proper_cleanup())
```

---

## ຂໍ້ຜິດພາດທົ່ວໄປໃນການສະຕຣີມ

### ❌ ຂໍ້ຜິດພາດ 1: ບໍ່ມີເຫດການຍົກເລີກ

```python
# ❌ ຜິດ: ບໍ່ມີທາງຢຸດສະຕຣີມຢ່າງນຸ່ມນວນ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # ຖ້າຕ້ອງການຢຸດ - ທ່ານບໍ່ສາມາດຢຸດຢ່າງນຸ່ມນວນໄດ້!
```

**ວິທີແກ້:**
```python
# ✅ ຖືກຕ້ອງ: ສາມາດຢຸດຢ່າງນຸ່ມນວນໄດ້ທຸກເວລາ
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # ຕອນນີ້ສາມາດເອີ້ນ cancel_event.set() ເພື່ອຢຸດ
```

---

### ❌ ຂໍ້ຜິດພາດ 2: ອອກຈາກວົງຈອນໂດຍບໍ່ທຳຄວາມສະອາດ

```python
# ❌ ຜິດ: break ບໍ່ທຳຄວາມສະອາດຊັບພະຍາກອນ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ ສະຕຣີມຍັງແລ່ນຢູ່!

    # ❌ ບໍ່ມີການທຳຄວາມສະອາດ - ຊັບພະຍາກອນຮົ່ວ!
```

**ວິທີແກ້:**
```python
# ✅ ຖືກຕ້ອງ: ທຳຄວາມສະອາດຢ່າງເໝາະສົມໃນ finally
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
        await asyncio.sleep(0.5)  # ✅ ເວລາສຳລັບການທຳຄວາມສະອາດ
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")
```

---

### ❌ ຂໍ້ຜິດພາດ 3: ບໍ່ປິດ Channel

```python
# ❌ ຜິດ: Channel ບໍ່ເຄີຍຖືກປິດ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # ປະມວນຜົນ...
        pass

    # ❌ ລືມປິດ channel - ການເຊື່ອມຕໍ່ຮົ່ວ!
```

**ວິທີແກ້:**
```python
# ✅ ຖືກຕ້ອງ: ປິດໃນ finally ສະເໝີ
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # ປະມວນຜົນ...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ ສຳຄັນ: ປິດສະເໝີ
```

---

## ຕົວຢ່າງຂັ້ນສູງດ້ວຍ Enum

### ຕົວຢ່າງ 1: ຕິດຕາມເຫດການເທຣດ

`on_trade` ສົ່ງອອກ `OnTradeData` ພ້ອມ `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) ແລະ
payload `event_data` (`OnTadeEventData`) ທີ່ມີສີ່ລາຍການ: `new_orders`,
`updated_orders`, `removed_orders` ແລະ `new_history_orders`. ແຕ່ລະ order ມີຟິວ
`type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """ຕິດຕາມເຫດການເທຣດ ແລະຕິດປ້າຍການດຳເນີນການ order ດ້ວຍ protobuf enum."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ຄ່າ enum ປະເພດການດຳເນີນການ (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("ກຳລັງຕິດຕາມເຫດການເທຣດ...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "ຊື້" if o.type == BUY else ("ຂາຍ" if o.type == SELL else str(o.type))
                print(f"[ໃໝ່] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[ອັບເດດ] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} ກຳໄລ={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[ຖືກລຶບ] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(monitor_trade_events())
```

---

### ຕົວຢ່າງ 2: ຈັດລຽງ Order ທີ່ເປີດຕາມກຳໄລ

`on_opened_orders_profit` ສົ່ງອອກ `OnOpenedOrdersProfitData`; order ທີ່ອັບເດດຢູ່ໃນ
`opened_orders_with_profit_updated`, ແລະແຕ່ລະລາຍການເປີດເຜີຍ `ticket`, `symbol`,
`order_profit`, `lots`, `type`, ແລະອື່ນໆ.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """ຕິດຕາມ P&L ຂອງ order ທີ່ເປີດ ແລະຈັດລຽງຕາມກຳໄລ."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("ກຳລັງຕິດຕາມ order ທີ່ເປີດ (ຈັດລຽງຕາມກຳໄລ)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ ເກັບ order ທີ່ອັບເດດທັງໝົດ
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ ຈັດລຽງຕາມກຳໄລ (ຈາກຫຼາຍໄປໜ້ອຍ - ຜູ້ຊະນະກ່ອນ)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[ອັບເດດ] ຈຳນວນ order ທີ່ເປີດທັງໝົດ: {len(orders_sorted)}")
            print(f"{'ສັນຍາລັກ':<10} {'Ticket':<10} {'ກຳໄລ':<12} {'ສະຖານະ':<10}")
            print("-" * 60)

            # ✅ ສະແດງ 5 ອັນດັບທີ່ກຳໄລສູງສຸດ ແລະ 5 ອັນດັບທີ່ຂາດທຶນສູງສຸດ
            for o in orders_sorted[:5]:  # 5 ອັນດັບກຳໄລສູງສຸດ
                status = "✅ ກຳໄລ" if o.order_profit > 0 else "❌ ຂາດທຶນ"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... ຂ້າມ order ກາງ ...")

            for o in orders_sorted[-5:]:  # 5 ອັນດັບຂາດທຶນສູງສຸດ
                status = "✅ ກຳໄລ" if o.order_profit > 0 else "❌ ຂາດທຶນ"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ ຄຳນວນສະຖິຕິ
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"P&L ລວມ: {total_profit:+.2f} | ກຳໄລ: {winners} | ຂາດທຶນ: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### ຕົວຢ່າງ 3: ກັ່ນຕອງ Order ລໍຖ້າຕາມປະເພດການດຳເນີນການ

Order ຂອງ MT4 ມີ **ປະເພດ** ການດຳເນີນການ (`SUB_ORDER_OPERATION_TYPE`), ບໍ່ແມ່ນ
*ສະຖານະ* order ແບບ MT5. ໃຊ້ຄ່າ `SUB_OP_*LIMIT` / `SUB_OP_*STOP` ເພື່ອເລືອກ order
ລໍຖ້າ, ແລະອ່ານ `updated_orders` (ແຕ່ລະລາຍການມີ `previous` / `current`) ສຳລັບການປ່ຽນ SL/TP.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """ຕິດຕາມເຫດການເທຣດ ແລະເລືອກ order ລໍຖ້າ (limit/stop)."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ຄ່າ enum ປະເພດການດຳເນີນການຂອງ order ລໍຖ້າ
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "ຊື້ LIMIT",
        OP.SUB_OP_SELLLIMIT: "ຂາຍ LIMIT",
        OP.SUB_OP_BUYSTOP:   "ຊື້ STOP",
        OP.SUB_OP_SELLSTOP:  "ຂາຍ STOP",
    }

    try:
        print("ກຳລັງຕິດຕາມ order ລໍຖ້າ...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ Order ໃໝ່ - ເກັບສະເພາະລາຍການລໍຖ້າ
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[ລໍຖ້າໃໝ່] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ Order ທີ່ອັບເດດ - ລາຍງານການປ່ຽນ SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[ແກ້ໄຂ] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ Order ທີ່ຖືກລຶບ (ຖືກຈັບຄູ່ ຫຼື ຍົກເລີກ)
            for order in event.removed_orders:
                print(f"[ຖືກລຶບ] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(filter_pending_orders())
```

---

### ຕົວຢ່າງ 4: ລວມຕິກຫຼາຍສັນຍາລັກພ້ອມການຈັດລຽງ

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    ລວມຕິກຈາກຫຼາຍສັນຍາລັກ ແລະຈັດລຽງຕາມ spread.
    ສະແດງການປະມວນຜົນຂໍ້ມູນຂັ້ນສູງດ້ວຍຫຼາຍສັນຍາລັກ.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ຕິດຕາມຕິກຫຼ້າສຸດຂອງແຕ່ລະສັນຍາລັກ
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"ກຳລັງຕິດຕາມ {len(symbols)} ສັນຍາລັກ, ຈັດລຽງຕາມ spread...")
        print("-" * 80)

        update_interval = 5  # ພິມຜົນທີ່ຈັດລຽງທຸກ 5 ຕິກ
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ ອັບເດດຕິກຫຼ້າສຸດຂອງສັນຍາລັກ
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ ທຸກ N ຕິກ, ສະແດງສະຫຼຸບທີ່ຈັດລຽງແລ້ວ
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] ສະຫຼຸບຕິກ (ຈັດລຽງຕາມ spread):")
                print("-" * 80)
                print(f"{'ອັນດັບ':<6} {'ສັນຍາລັກ':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'ຕິກ':<8}")
                print("-" * 80)

                # ✅ ຄຳນວນ spread ແລະຈັດລຽງ
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # ຈັດລຽງຕາມ spread (ຈາກນ້ອຍໄປຫຼາຍ - ແຄບທີ່ສຸດກ່ອນ)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ ສະແດງຜົນທີ່ຈັດລຽງແລ້ວ
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # ສຳລັບຄູ່ 4 ຕົວເລກ
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"ຈຳນວນຕິກທີ່ໄດ້ຮັບທັງໝົດ: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## ສະຕຣີມພ້ອມກັນຫຼາຍສາຍ

### ຕົວຢ່າງ: ຮັນສະຕຣີມຫຼາຍສາຍພ້ອມກັນ

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    ຮັນວິທີການສະຕຣີມຫຼາຍແບບພ້ອມກັນ.
    ສະແດງການຈັດການສະຕຣີມຫຼາຍສາຍຢ່າງຖືກຕ້ອງ.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ ເຫດການຍົກເລີກດຽວສຳລັບສະຕຣີມທັງໝົດ
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """ຕິດຕາມຂໍ້ມູນຕິກ"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[ຕິກ] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[ຂໍ້ຜິດພາດຕິກ] {e}")

    async def stream_trades():
        """ຕິດຕາມເຫດການເທຣດ"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[ເທຣດ] ໄດ້ຮັບເຫດການ: {trade_data.type}")
        except Exception as e:
            print(f"[ຂໍ້ຜິດພາດເທຣດ] {e}")

    async def stream_profits():
        """ຕິດຕາມກຳໄລຂອງ order ທີ່ເປີດ"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[ກຳໄລ] ອັບເດດ {total_orders} order")
        except Exception as e:
            print(f"[ຂໍ້ຜິດພາດກຳໄລ] {e}")

    async def auto_stop(duration: float):
        """ຢຸດອັດຕະໂນມັດຫຼັງໄລຍະເວລາ"""
        await asyncio.sleep(duration)
        print(f"\n[ຢຸດ] ຢຸດອັດຕະໂນມັດຫຼັງ {duration} ວິນາທີ...")
        cancel_event.set()

    try:
        print("ກຳລັງເລີ່ມສະຕຣີມພ້ອມກັນຫຼາຍສາຍ...")
        print("-" * 60)

        # ✅ ຮັນສະຕຣີມທັງໝົດພ້ອມກັນ
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # ຢຸດທັງໝົດຫຼັງ 30 ວິນາທີ
        )

    finally:
        # ✅ ໃຫ້ແນ່ໃຈວ່າເຫດການຍົກເລີກຖືກຕັ້ງແລ້ວ
        cancel_event.set()

        # ✅ ລໍຖ້າສະຕຣີມທັງໝົດທຳຄວາມສະອາດ
        await asyncio.sleep(0.5)

        # ✅ ປິດ channel
        try:
            await account.channel.close()
            print("[ສຳເລັດ] ສະຕຣີມທັງໝົດຢຸດຢ່າງນຸ່ມນວນ")
        except Exception as e:
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## ໝາຍເຫດດ້ານສະຖາປັດຕະຍະກຳ

### ວິທີທີ່ສະຕຣີມ Python ເຮັດວຽກໃນ MT4Account

**🔑 ຄວາມເຂົ້າໃຈທີ່ສຳຄັນ:**

**ວິທີການສະຕຣີມທັງໝົດ** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) ໃຊ້ **ກົນໄກທີ່ຊ່ອນຢູ່ແບບດຽວກັນ** ພາຍໃນ: `execute_stream_with_reconnect`.

ນີ້ຄືເຫດຜົນທີ່:
- ພຶດຕິກຳຂອງວົງຈອນ while ໃຊ້ກັບ **ທຸກ** ການດຳເນີນການສະຕຣີມ
- ກົນໄກ `cancellation_event` ຈຳເປັນສຳລັບ **ທຸກ** ວິທີການສະຕຣີມ
- ກົດການທຳຄວາມສະອາດຊັບພະຍາກອນ **ຄືກັນ** ສຳລັບທຸກການດຳເນີນການສະຕຣີມ

**ຜູ້ໃຊ້ບໍ່ເຫັນສິ່ງນີ້ໂດຍກົງ** - ເມື່ອທ່ານເອີ້ນ `account.on_symbol_tick()`, ພາຍໃນຈະເອີ້ນ `execute_stream_with_reconnect` ທີ່ມີວົງຈອນເຊື່ອມຕໍ່ໃໝ່ແບບບໍ່ສິ້ນສຸດ.

**ການໄຫຼຂອງຂໍ້ມູນ:**

```
ໂຄດຜູ້ໃຊ້ (ວົງຈອນ async for)
    ↓
Async generator (ສົ່ງອອກຂໍ້ມູນ)
    ↓
execute_stream_with_reconnect (async task ພື້ນຫຼັງ)
    ↓
gRPC ClientStream
    ↓
ເຄືອຂ່າຍ (ໄປຫາ terminal MT4)
```

**ການສົ່ງຕໍ່ການຍົກເລີກ:**
```
ໂຄດຜູ້ໃຊ້ → cancellation_event → async generator → ການເອີ້ນ gRPC → ເຄືອຂ່າຍ
```

**ເມື່ອທ່ານຕັ້ງ cancellation_event:**

1. ຜູ້ໃຊ້ເອີ້ນ `cancel_event.set()` ໃນໂຄດຂອງຕົນ
2. ວົງຈອນ while ກວດເງື່ອນໄຂໃນຮອບຕໍ່ໄປ:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # ຫຼັງ .set() → ທັງສອງເງື່ອນໄຂເປັນ False → ວົງຈອນຢຸດ
   ```
3. ຮອບປັດຈຸບັນສິ້ນສຸດ (async for ສົ່ງອອກຂໍ້ມູນສຸດທ້າຍ)
4. ບລັອກ `finally` ຖືກປະຕິບັດ → `stream.cancel()` ປິດສະຕຣີມ gRPC ✅
5. ວົງຈອນອອກ (ບໍ່ສ້າງສະຕຣີມໃໝ່)
6. ການເຊື່ອມຕໍ່ເຄືອຂ່າຍປິດ
7. ຊັບພະຍາກອນຖືກປ່ອຍ ✅

**ຈຸດສຳຄັນ:** ວົງຈອນ while ກວດ `cancellation_event.is_set()` **ໃນແຕ່ລະຮອບ**. ການເອີ້ນ `.set()` ເຮັດໃຫ້ວົງຈອນອອກຫຼັງສະຕຣີມປັດຈຸບັນສິ້ນສຸດ.

### ກົນໄກການທຳຄວາມສະອາດຂອງ MT4Account

⚠️ **ສຳຄັນ:** ກົນໄກນີ້ແມ່ນ **ພາຍໃນຂອງວິທີການສະຕຣີມທັງໝົດ**. ເມື່ອທ່ານເອີ້ນວິທີການສະຕຣີມໃດກໍຕາມ (`on_symbol_tick`, `on_trade`, ແລະອື່ນໆ), ທ່ານກຳລັງໃຊ້ `execute_stream_with_reconnect` ຢູ່ເບື້ອງຫຼັງ.

ວິທີ `execute_stream_with_reconnect` ມີຕັກກະເຊື່ອມຕໍ່ໃໝ່ພ້ອມການທຳຄວາມສະອາດສະຕຣີມອັດຕະໂນມັດ:

```python
# ໃນ MT4Account (ໂຄງສ້າງຈິງ)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ ສຳຄັນ: ວົງຈອນເຊື່ອມຕໍ່ໃໝ່ແບບບໍ່ສິ້ນສຸດ
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # ສົ່ງຂໍ້ມູນໃຫ້ຜູ້ໃຊ້
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # ຂໍ້ຜິດພາດເຄືອຂ່າຍ → ລອງເຊື່ອມຕໍ່ໃໝ່
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ ປິດສະຕຣີມ gRPC ປັດຈຸບັນສະເໝີ

        # ຕັກກະການເຊື່ອມຕໍ່ໃໝ່
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ ວົງຈອນສືບຕໍ່ → ສ້າງສະຕຣີມໃໝ່
        else:
            break  # ອອກໄດ້ສະເພາະທີ່ນີ້
```

**ສິ່ງນີ້ໝາຍຄວາມວ່າ:**

✅ **ສິ່ງທີ່ມັນເຮັດ:**
- ປິດສະຕຣີມ gRPC ປັດຈຸບັນອັດຕະໂນມັດ (ໃນບລັອກ `finally`)
- ຈັດການຂໍ້ຜິດພາດເຄືອຂ່າຍດ້ວຍການເຊື່ອມຕໍ່ໃໝ່ອັດຕະໂນມັດ
- ທຳຄວາມສະອາດຊັບພະຍາກອນຂອງແຕ່ລະສະຕຣີມ

⚠️ **ສິ່ງທີ່ມັນບໍ່ເຮັດ:**
- **ຢຸດວົງຈອນເຊື່ອມຕໍ່ໃໝ່** ໂດຍບໍ່ມີ `cancellation_event`
- **ປ້ອງກັນບໍ່ໃຫ້ສ້າງສະຕຣີມໃໝ່**

**ຄວາມເຂົ້າໃຈທີ່ສຳຄັນ:**

```python
# ❌ ໂດຍບໍ່ມີ cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # ບໍ່ມີ cancellation_event!
    if count >= 10:
        break  # ຜູ້ໃຊ້ອອກຈາກວົງຈອນ → ສະຕຣີມປັດຈຸບັນປິດ ✅
                # ແຕ່ວົງຈອນ while ຍັງສືບຕໍ່ → ສ້າງສະຕຣີມໃໝ່ ❌
                # → ຮົ່ວ: ສະຕຣີມທີ່ບໍ່ມີເຈົ້າຂອງຍັງແລ່ນຢູ່

# ✅ ພ້ອມ cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # ຢຸດວົງຈອນ while ✅
        break               # ສະຕຣີມປັດຈຸບັນປິດ ✅
                            # → ສະອາດ: ບໍ່ສ້າງສະຕຣີມໃໝ່
```

**ສະຫຼຸບ:**
- ✅ `stream.cancel()` ທຳຄວາມສະອາດສະຕຣີມ **ປັດຈຸບັນ**
- ❌ **ມີພຽງ** `cancellation_event.set()` ເທົ່ານັ້ນທີ່ຢຸດ **ວົງຈອນ while ເຊື່ອມຕໍ່ໃໝ່**
- 🔑 **ວິທີທີ່ມັນເຮັດວຽກ**: `while cancellation_event is None or not cancellation_event.is_set()` ກວດໃນແຕ່ລະຮອບ
- 🔴 **ບໍ່ມີ cancellation_event** → ເງື່ອນໄຂ while ເປັນ True ສະເໝີ → ວົງຈອນແລ່ນຕະຫຼອດ → **ຮົ່ວ**
- 🔴 **ມີ cancellation_event ແຕ່ບໍ່ເອີ້ນ .set()** → ເງື່ອນໄຂ while ຍັງເປັນ True → ວົງຈອນແລ່ນຕະຫຼອດ → **ຮົ່ວ**
- ✅ **ເອີ້ນ cancellation_event.set()** → ເງື່ອນໄຂ while ກາຍເປັນ False → ວົງຈອນຢຸດ → **ສະອາດ**
- ✅ **ທ່ານຕ້ອງປິດ channel** ເພື່ອປ່ອຍການເຊື່ອມຕໍ່ gRPC

---

## ຄຳແນະນຳ

### ✅ ຄວນເຮັດ:

1. **ໃຊ້ `cancellation_event` ສະເໝີ** ກັບວິທີການສະຕຣີມ
2. **ເອີ້ນ `cancel_event.set()` ສະເໝີ** ກ່ອນອອກ
3. **ໃຊ້ບລັອກ `try/finally` ສະເໝີ** ສຳລັບການທຳຄວາມສະອາດ
4. **ລໍຖ້າ 0.5-1.0 ວິນາທີສະເໝີ** ຫຼັງຕັ້ງ cancellation_event
5. **ປິດ channel ສະເໝີ** ໃນບລັອກ finally: `await account.channel.close()`
6. **ໃຊ້ `asyncio.wait_for()`** ສຳລັບການໝົດເວລາອັດຕະໂນມັດ
7. **ໃຊ້ `asyncio.gather()`** ເພື່ອຮັນສະຕຣີມຫຼາຍສາຍພ້ອມກັນ

### ❌ ບໍ່ຄວນເຮັດ:

1. **ຢ່າເລີ່ມສະຕຣີມໂດຍບໍ່ມີ cancellation_event**
2. **ຢ່າອອກຈາກວົງຈອນໂດຍບໍ່ຕັ້ງ cancellation_event**
3. **ຢ່າລືມບລັອກ finally** ພ້ອມໂຄດທຳຄວາມສະອາດ
4. **ຢ່າຂ້າມໄລຍະລໍຖ້າ** ຫຼັງການຍົກເລີກ
5. **ຢ່າປ່ອຍ channel ເປີດໄວ້** ຫຼັງການສະຕຣີມ
6. **ຢ່າບໍ່ສົນໃຈ exception** ຈາກສະຕຣີມ

---

## ການແກ້ໄຂບັນຫາ ແລະ ການຮົ່ວຂອງ async task

### ກວດຫາການຮົ່ວຂອງ Task

```python
import asyncio

async def check_task_leaks():
    # ກ່ອນສະຕຣີມ
    before = len(asyncio.all_tasks())
    print(f"Task ກ່ອນ: {before}")

    # ໂຄດສະຕຣີມຂອງທ່ານຢູ່ທີ່ນີ້...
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
            print(f"⚠️  ຄຳເຕືອນຕອນຕັດການເຊື່ອມຕໍ່: {e}")

    # ຫຼັງສະຕຣີມ (ລໍຖ້າໜ້ອຍໜຶ່ງເພື່ອທຳຄວາມສະອາດ)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"Task ຫຼັງ: {after}")
    print(f"Task ທີ່ຮົ່ວ: {after - before}")
    # ຄວນເປັນ 0-1 ຖ້າທຳຄວາມສະອາດຢ່າງຖືກຕ້ອງ

asyncio.run(check_task_leaks())
```

### ການແກ້ໄຂບັນຫາ Task ທີ່ຄ້າງຢູ່

```python
import asyncio

async def debug_pending_tasks():
    # ດຶງ task ທັງໝົດ
    tasks = asyncio.all_tasks()

    print(f"ຈຳນວນ task ທີ່ຄ້າງຢູ່ທັງໝົດ: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"Task {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  ສຳເລັດ: {task.done()}")
        if not task.done():
            print(f"  ⚠️  ຍັງແລ່ນຢູ່!")
        print()
```

### ຮູບແບບການຮົ່ວທົ່ວໄປ

1. **ບໍ່ໃຊ້ cancellation_event:**
   ```python
   # ❌ ຮົ່ວ: ສະຕຣີມບໍ່ເຄີຍຢຸດ
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # ລືມພາຣາມິເຕີ cancellation_event
       pass
   ```

2. **ບໍ່ຕັ້ງ cancellation_event:**
   ```python
   # ❌ ຮົ່ວ: ສະຕຣີມຍັງແລ່ນຫຼັງ break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # ລືມ cancel_event.set()
   ```

3. **ບໍ່ປິດ channel:**
   ```python
   # ❌ ຮົ່ວ: ການເຊື່ອມຕໍ່ຍັງເປີດຢູ່
   cancel_event.set()
   await asyncio.sleep(0.5)
   # ລືມ await account.channel.close()
   ```

---

## ເບິ່ງເພີ່ມ

* **[ພາບລວມວິທີການສະຕຣີມ](../MT4Account/MT4Account.Master.Overview.md)** - ເອກະສານວິທີການສະຕຣີມຄົບຊຸດ
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - ເອກະສານອ້າງອີງສະຕຣີມຕິກ
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - ເອກະສານອ້າງອີງເຫດການເທຣດ
* **[ເອກະສານ Python asyncio](https://docs.python.org/3/library/asyncio.html)** - ຄູ່ມື asyncio ຢ່າງເປັນທາງການ
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - ຄູ່ມື gRPC Python ຢ່າງເປັນທາງການ

---

**ຈົ່ງຈື່ໄວ້:** ສະຕຣີມແມ່ນເຄື່ອງມືທີ່ມີພະລັງສຳລັບຂໍ້ມູນຕະຫຼາດແບບເວລາຈິງ, ແຕ່ຕ້ອງການການຈັດການວົງຈອນຊີວິດຢ່າງຖືກຕ້ອງ. ຄວບຄຸມ cancellation_event, ທຳຄວາມສະອາດໃນບລັອກ finally ສະເໝີ, ແລ້ວໂຄດສະຕຣີມຂອງທ່ານຈະແຂງແຮງ ແລະບໍ່ຮົ່ວ. ຂໍໃຫ້ສະຕຣີມຢ່າງມີຄວາມສຸກ! 🚀
