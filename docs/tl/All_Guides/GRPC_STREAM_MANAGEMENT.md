# Gabay sa Pamamahala ng gRPC Streaming at Subscription

> **Kumpletong gabay** sa paggamit ng real-time na subscription sa PyMT4

Sinasaklaw ng dokumentong ito:

- ✅ **Paano mag-subscribe nang tama** sa mga stream ng market data
- ✅ **Paano ihinto ang mga subscription** nang walang resource leak
- ✅ **Mga karaniwang pattern** mula simple hanggang advanced
- ✅ **Arkitektura** at mga built-in na mekanismo ng kaligtasan
- ✅ **Troubleshooting** at best practice

---

## Talaan ng Nilalaman {#mabilisang-simula-simpleng-subscription}

1. [Mabilisang Simula - Simpleng Subscription](#mabilisang-simula-simpleng-subscription)
2. [Mga Available na Streaming Method](#mga-available-na-streaming-method)
3. [Kumpletong Pattern (Simple → Advanced)](#kumpletong-pattern-simple-advanced)
4. [Problema: Bakit Kailangang Pamahalaan ang mga Stream](#problema-bakit-kailangang-pamahalaan-ang-mga-stream)
5. [Mga Solusyon at Best Practice](#mga-solusyon-at-best-practice)
6. [Mga Advanced na Halimbawa gamit ang Enum](#mga-advanced-na-halimbawa-gamit-ang-enum)
7. [Maraming Concurrent na Stream](#maraming-concurrent-na-stream)
8. [Arkitektura at Kaligtasan](#mga-tala-sa-arkitektura)
9. [Troubleshooting](#troubleshooting-at-async-task-leak)

---

## Mabilisang Simula - Simpleng Subscription {#mga-available-na-streaming-method}

### 1️⃣ Pinakasimpleng Pattern (Auto-timeout)

**Gamitin ang asyncio.wait_for** - awtomatikong humihinto pagkatapos mag-expire ang oras:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # I-setup ang koneksyon
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ Mag-stream nang 10 segundo - awtomatikong hihinto!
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
        print("Tapos na ang stream")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(main())
```

**Kailan gagamitin:** Mabilisang halimbawa, testing, maiikling session ng monitoring

---

### 2️⃣ Pattern ng Manu-manong Kontrol

**Para sa buong kontrol** - ikaw ang magpapasya kung kailan hihinto:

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

    # ✅ Gumawa ng cancellation event
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Presyo: {tick.bid:.5f}")

    # Simulan ang monitoring sa background
    monitor_task = asyncio.create_task(monitor_prices())

    # ... gumawa ng ibang trabaho ...

    # Ihinto kapag kailangan
    await asyncio.sleep(5)
    cancel_event.set()  # Senyasan ang stream na huminto
    await asyncio.sleep(0.5)  # Bigyan ang stream ng oras para mag-cleanup

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(main())
```

**Kailan gagamitin:** Pangmatagalang monitoring, mga background service, production application

---

## Mga Available na Streaming Method {#kumpletong-pattern-simple-advanced}

### MT4Account (Low-level na Stream)

Lahat ng streaming method ay nagbabalik ng **async generator** na nag-yield ng mga data object.

| Method | Paglalarawan | Ibinabalik (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | Real-time na price tick para sa mga symbol | `OnSymbolTickData` |
| `on_trade()` | Mga trade event (binuksang order, na-update, tinanggal) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | Live na listahan ng ticket ng open at pending order | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | Mga update ng P&L ng open order (+ snapshot ng account) | `OnOpenedOrdersProfitData` |

**Lahat ay sumusuporta sa parameter na `cancellation_event` para sa maayos na paghinto.**

> May apat na streaming method ang MT4. Walang `on_trade_transaction` /
> `on_position_profit` / DOM streaming — ang mga iyon ay para sa MT5 lamang.

**Dokumentasyon:**
- [Pangkalahatang-ideya ng Streaming Methods](../MT4Account/MT4Account.Master.Overview.md)

**Mga halimbawa:**

- `examples/1_lowlevel/03_streaming_methods.py` - Mga halimbawa ng low-level streaming
- `examples/main.py streaming` - pinapatakbo ang pareho sa iisang entry point

---

## Kumpletong Pattern (Simple → Advanced) {#problema-bakit-kailangang-pamahalaan-ang-mga-stream}

### Pattern 1: Mabilisang Halimbawa (5-10 segundo)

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
        # ✅ Auto-timeout - perpekto para sa testing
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
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(quick_stream_example())
# Hihinto pagkatapos ng 5 tick o 10 segundo nang awtomatiko ✅
```

---

### Pattern 2: Streaming na Limitado sa Event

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
                print(f"Naabot na ang max na event ({max_events}) - hihinto")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # Maghintay ng maayos na cleanup
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(event_limited_streaming())
```

---

### Pattern 3: Paghinto Batay sa Kondisyon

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
        # ✅ Huminto kapag natugunan ang partikular na kondisyon
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Presyo: {tick.bid:.5f}")

            # Huminto kung tatawid ang presyo sa threshold
            if tick.bid > 1.10000:
                print("Naabot na ang target na presyo!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(condition_based_stop())
```

---

### Pattern 4: Background Service na may Manu-manong Kontrol

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """Simulan ang monitoring sa background"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """Panloob na loop ng monitoring"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """Iproseso ang bawat tick"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # Ang logic mo rito...

    async def stop(self):
        """Ihinto ang monitoring nang maayos"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # Magbigay ng oras para mag-cleanup
            await self.task

# Paggamit:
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

    print("Nagmo-monitor... Pindutin ang Ctrl+C para huminto")
    await asyncio.sleep(30)  # Mag-monitor nang 30 segundo

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(main())
```

---

## Problema: Bakit Kailangang Pamahalaan ang mga Stream {#mga-solusyon-at-best-practice}

Kapag nagtatrabaho sa gRPC streaming sa PyMT4, mahalagang maunawaan ang lifecycle ng stream:

Ang **mga subscription sa stream** (`on_symbol_tick`, `on_trade`, atbp.) ay **aktibong async task na may koneksyon sa network** na patuloy na tumatakbo hanggang sa tahasang ihinto.

---

## Paliwanag ng Problema {#mga-advanced-na-halimbawa-gamit-ang-enum}

### Ano ang Nangyayari Kapag Walang Wastong Cleanup

```python
# ❌ MALI: Patuloy na tumatakbo ang stream magpakailanman
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ PROBLEMA: Tumatakbo pa rin ang stream sa background!
                   # ❌ PROBLEMA: Hindi naisara ang koneksyon ng gRPC!

    # ❌ Patuloy na kumokonsumo ng resource ang stream
    # ❌ Nananatiling bukas ang koneksyon sa network
    # ❌ Unti-unting naiipon ang memory
```

**Resulta:**

- Patuloy na kumokonsumo ng resource ang background async task
- Patuloy na nagpapadala ng update ang MT4 terminal
- **Async task leak** - naiipon ang mga task sa event loop
- Nananatiling bukas ang koneksyon sa network
- Maraming inabandunang stream = **seryosong resource leak**

---

## Mga Solusyon at Best Practice {#maraming-concurrent-na-stream}

## Solusyon 1: Palaging Gamitin ang cancellation_event ✅ {#mga-tala-sa-arkitektura}

### Pattern 1: Gumawa ng cancellation_event nang maaga

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ KRITIKAL: Gumawa ng cancellation event
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ Ipasa sa stream
        ):
            tick = tick_data.symbol_tick
            print(f"Presyo: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ TAMA: Magbigay ng senyas na huminto
                break

    finally:
        # ✅ KRITIKAL: Bigyan ang stream ng oras para mag-cleanup
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(proper_cancellation())
```

### Pattern 2: Timeout gamit ang asyncio.wait_for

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
                print(f"Presyo: {tick_data.symbol_tick.bid:.5f}")

        # ✅ Awtomatikong hihinto pagkatapos ng 30 segundo
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("Naabot ng stream ang timeout")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(timeout_pattern())
```

---

## Solusyon 2: Palaging Mag-cleanup sa finally Block ✅ {#troubleshooting-at-async-task-leak}

**KRITIKAL:** Palaging isara ang channel at maghintay ng cleanup ng stream

### ✅ TAMA - Wastong Cleanup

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
            # Iproseso ang data...
            pass

    finally:
        # ✅ KRITIKAL: Wastong pagkakasunod-sunod ng cleanup
        # Hakbang 1: Senyasan ang lahat ng stream na huminto
        cancel_event.set()

        # Hakbang 2: Maghintay ng maayos na cleanup (0.5-1.0 segundo)
        await asyncio.sleep(0.5)

        # Hakbang 3: Isara ang gRPC channel
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(proper_cleanup())
```

---

## Mga Karaniwang Pagkakamali sa Streaming

### ❌ Pagkakamali 1: Walang Cancellation Event

```python
# ❌ MALI: Walang paraan para ihinto ang stream nang maayos
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # Kung gusto mong huminto - HINDI MO MAIHINTO nang maayos!
```

**Ayos:**
```python
# ✅ TAMA: Puwedeng ihinto nang maayos anumang oras
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # Ngayon ay puwede nang tawagin ang cancel_event.set() para huminto
```

---

### ❌ Pagkakamali 2: Break Nang Walang Cleanup

```python
# ❌ MALI: Hindi nililinis ng break ang mga resource
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Tumatakbo pa rin ang stream!

    # ❌ Walang cleanup - magli-leak ang mga resource!
```

**Ayos:**
```python
# ✅ TAMA: Wastong cleanup sa finally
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
        await asyncio.sleep(0.5)  # ✅ Oras para sa cleanup
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")
```

---

### ❌ Pagkakamali 3: Hindi Isinara ang Channel

```python
# ❌ MALI: Hindi kailanman isinara ang channel
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # Iproseso...
        pass

    # ❌ Nakalimutang isara ang channel - leak ng koneksyon!
```

**Ayos:**
```python
# ✅ TAMA: Palaging isara sa finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # Iproseso...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ KRITIKAL: Palaging isara
```

---

## Mga Advanced na Halimbawa gamit ang Enum

### Halimbawa 1: I-monitor ang mga Trade Event

Ang `on_trade` ay nag-yield ng `OnTradeData` na may `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) at
payload na `event_data` (`OnTadeEventData`) na may apat na listahan: `new_orders`,
`updated_orders`, `removed_orders` at `new_history_orders`. Bawat order ay may
field na `type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """I-monitor ang mga trade event at lagyan ng label ang operasyon ng order gamit ang protobuf enum."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Mga value ng enum para sa uri ng operasyon (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("Minomonitor ang mga trade event...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[BAGO] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[NA-UPDATE] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[TINANGGAL] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(monitor_trade_events())
```

---

### Halimbawa 2: I-sort ang mga bukas na order ayon sa kita

Ang `on_opened_orders_profit` ay nag-yield ng `OnOpenedOrdersProfitData`; ang mga na-update na order ay nasa
`opened_orders_with_profit_updated`, at bawat item ay naglalantad ng `ticket`, `symbol`,
`order_profit`, `lots`, `type`, atbp.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """I-monitor ang P&L ng open order at i-sort ayon sa profit."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("Minomonitor ang mga open order (naka-sort ayon sa profit)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ Kolektahin ang lahat ng na-update na order
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ I-sort ayon sa profit (pababa - mga panalo muna)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] Kabuuang open order: {len(orders_sorted)}")
            print(f"{'Symbol':<10} {'Ticket':<10} {'Profit':<12} {'Katayuan':<10}")
            print("-" * 60)

            # ✅ Ipakita ang top 5 na panalo at top 5 na talo
            for o in orders_sorted[:5]:  # Top 5 na panalo
                status = "✅ KITA" if o.order_profit > 0 else "❌ LUGI"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... tinanggal ang mga order sa gitna ...")

            for o in orders_sorted[-5:]:  # Top 5 na talo
                status = "✅ KITA" if o.order_profit > 0 else "❌ LUGI"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ Kalkulahin ang mga istatistika
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"Kabuuang P&L: {total_profit:+.2f} | Panalo: {winners} | Talo: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### Halimbawa 3: I-filter ang mga Pending Order ayon sa Uri ng Operasyon

Ang mga order sa MT4 ay may **uri** ng operasyon (`SUB_ORDER_OPERATION_TYPE`), hindi *state* ng order
na gaya sa MT5. Gamitin ang mga value na `SUB_OP_*LIMIT` / `SUB_OP_*STOP` para piliin ang mga pending
order, at basahin ang `updated_orders` (bawat isa ay may `previous` / `current`) para sa mga pagbabago sa SL/TP.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """I-monitor ang mga trade event at piliin ang mga pending (limit/stop) na order."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Mga value ng enum para sa uri ng pending na operasyon
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("Minomonitor ang mga pending order...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ Mga bagong order - panatilihin lamang ang mga pending
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[BAGONG PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ Mga na-update na order - iulat ang mga pagbabago sa SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[BINAGO] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ Mga tinanggal na order (napuno o kinansela)
            for order in event.removed_orders:
                print(f"[TINANGGAL] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(filter_pending_orders())
```

---

### Halimbawa 4: Pagsasama-sama ng Tick mula sa Maraming Symbol na may Sorting

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    Pagsama-samahin ang mga tick mula sa maraming symbol at i-sort ayon sa spread.
    Ipinapakita ang advanced na pagproseso ng data na may maraming symbol.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Subaybayan ang pinakabagong tick para sa bawat symbol
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"Minomonitor ang {len(symbols)} symbol, nagsa-sort ayon sa spread...")
        print("-" * 80)

        update_interval = 5  # I-print ang naka-sort na resulta tuwing 5 tick
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ I-update ang pinakabagong tick para sa symbol
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ Tuwing N tick, ipakita ang naka-sort na buod
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Buod ng Tick (naka-sort ayon sa spread):")
                print("-" * 80)
                print(f"{'Ranggo':<6} {'Symbol':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'Ticks':<8}")
                print("-" * 80)

                # ✅ Kalkulahin ang mga spread at i-sort
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # I-sort ayon sa spread (pataas - pinakamakipot muna)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ Ipakita ang naka-sort na resulta
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # Para sa 4-digit na pares
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"Kabuuang tick na natanggap: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## Maraming Concurrent na Stream

### Halimbawa: Patakbuhin ang Maraming Stream nang Sabay

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    Patakbuhin ang maraming streaming method nang sabay.
    Ipinapakita ang wastong pamamahala ng maraming stream.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ Iisang cancellation event para sa LAHAT ng stream
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """I-monitor ang tick data"""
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
        """I-monitor ang mga trade event"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] Natanggap ang event: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """I-monitor ang profit ng open order"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders} order ang na-update")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """Awtomatikong huminto pagkatapos ng duration"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] Awtomatikong hihinto pagkatapos ng {duration} segundo...")
        cancel_event.set()

    try:
        print("Sinisimulan ang maraming concurrent na stream...")
        print("-" * 60)

        # ✅ Patakbuhin ang lahat ng stream nang sabay
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # Ihinto ang lahat pagkatapos ng 30 segundo
        )

    finally:
        # ✅ Tiyaking naka-set ang cancellation event
        cancel_event.set()

        # ✅ Maghintay na mag-cleanup ang lahat ng stream
        await asyncio.sleep(0.5)

        # ✅ Isara ang channel
        try:
            await account.channel.close()
            print("[DONE] Maayos na nahinto ang lahat ng stream")
        except Exception as e:
            print(f"⚠️  Babala sa disconnect: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## Mga Tala sa Arkitektura

### Paano Gumagana ang Python Streaming sa MT4Account

**🔑 Kritikal na Pag-unawa:**

**LAHAT ng streaming method** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) ay panloob na gumagamit ng **iisang nakatagong mekanismo**: `execute_stream_with_reconnect`.

Ito ang dahilan kung bakit:
- Ang gawi ng while loop ay nalalapat sa **LAHAT** ng streaming operation
- Kailangan ang mekanismong `cancellation_event` para sa **LAHAT** ng streaming method
- **Pareho** ang mga patakaran sa resource cleanup para sa lahat ng streaming operation

**Hindi ito direktang nakikita ng mga user** - kapag tinawag mo ang `account.on_symbol_tick()`, panloob nitong tinatawag ang `execute_stream_with_reconnect` na naglalaman ng walang katapusang reconnection loop.

**Daloy ng data:**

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

**Pagpapalaganap ng cancellation:**
```
User code → cancellation_event → async generator → gRPC call → Network
```

**Kapag itinakda mo ang cancellation_event:**

1. Tinatawag ng user ang `cancel_event.set()` sa kanilang code
2. Sinusuri ng while loop ang kondisyon sa susunod na iteration:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # Pagkatapos ng .set() → False ang parehong kondisyon → HUMIHINTO ang loop
   ```
3. Natatapos ang kasalukuyang iteration (nag-yield ang async for ng huling data)
4. Tumatakbo ang `finally` block → isinasara ng `stream.cancel()` ang gRPC stream ✅
5. Humihinto ang loop (walang bagong stream na ginagawa)
6. Nagsasara ang koneksyon sa network
7. Napapalaya ang mga resource ✅

**Pangunahing insight:** Sinusuri ng while loop ang `cancellation_event.is_set()` **sa bawat iteration**. Ang pagtawag sa `.set()` ay nagpapalabas sa loop pagkatapos matapos ang kasalukuyang stream.

### Mekanismo ng Cleanup ng MT4Account

⚠️ **Mahalaga:** Ang mekanismong ito ay **panloob sa LAHAT ng streaming method**. Kapag tinawag mo ang anumang streaming method (`on_symbol_tick`, `on_trade`, atbp.), talagang ginagamit mo ang `execute_stream_with_reconnect` sa likod.

Ang method na `execute_stream_with_reconnect` ay may built-in na reconnection logic na may awtomatikong cleanup ng stream:

```python
# Sa MT4Account (tunay na istruktura)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ KRITIKAL: Walang katapusang reconnection loop
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # I-yield ang data sa user
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # Error sa network → subukang mag-reconnect
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ PALAGING isinasara ang kasalukuyang gRPC stream

        # Logic ng reconnection
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ Nagpapatuloy ang loop → gumagawa ng BAGONG stream
        else:
            break  # Dito lamang lalabas
```

**Ano ang ibig sabihin nito:**

✅ **Ano ang GINAGAWA nito:**
- Awtomatikong isinasara ang kasalukuyang gRPC stream (sa `finally` block)
- Hinahawakan ang mga error sa network na may awtomatikong reconnection
- Nililinis ang mga resource para sa bawat indibidwal na stream

⚠️ **Ano ang HINDI nito ginagawa:**
- **Ihinto ang reconnection loop** nang walang `cancellation_event`
- **Pigilan ang paggawa ng bagong stream**

**Kritikal na pag-unawa:**

```python
# ❌ WALANG cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # Walang cancellation_event!
    if count >= 10:
        break  # Nag-break ang user → nagsasara ang kasalukuyang stream ✅
                # PERO nagpapatuloy ang while loop → gumagawa ng BAGONG stream ❌
                # → LEAK: patuloy na tumatakbo ang orphaned stream

# ✅ MAY cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # Hinihinto ang while loop ✅
        break               # Nagsasara ang kasalukuyang stream ✅
                            # → MALINIS: walang bagong stream na ginagawa
```

**Buod:**
- ✅ Nililinis ng `stream.cancel()` ang **kasalukuyang** stream
- ❌ **Tanging** ang `cancellation_event.set()` ang humihinto sa **reconnection while loop**
- 🔑 **Paano ito gumagana**: sinusuri ng `while cancellation_event is None or not cancellation_event.is_set()` sa bawat iteration
- 🔴 **Walang cancellation_event** → laging True ang kondisyon ng while → tumatakbo ang loop magpakailanman → **LEAK**
- 🔴 **May cancellation_event pero walang .set()** → nananatiling True ang kondisyon ng while → tumatakbo ang loop magpakailanman → **LEAK**
- ✅ **May cancellation_event.set()** → nagiging False ang kondisyon ng while → humihinto ang loop → **MALINIS**
- ✅ **KAILANGAN mong isara ang channel** para mapalaya ang koneksyon ng gRPC

---

## Mga Rekomendasyon

### ✅ GAWIN:

1. **Palaging gamitin ang `cancellation_event`** sa mga streaming method
2. **Palaging tawagin ang `cancel_event.set()`** bago lumabas
3. **Palaging gumamit ng `try/finally` block** para sa cleanup
4. **Palaging maghintay ng 0.5-1.0 segundo** pagkatapos itakda ang cancellation_event
5. **Palaging isara ang channel** sa finally block: `await account.channel.close()`
6. **Gamitin ang `asyncio.wait_for()`** para sa awtomatikong timeout
7. **Gamitin ang `asyncio.gather()`** para patakbuhin ang maraming stream nang sabay

### ❌ HUWAG:

1. **Huwag kailanman magsimula ng streaming nang walang cancellation_event**
2. **Huwag kailanman mag-break mula sa loop nang hindi itinatakda ang cancellation_event**
3. **Huwag kailanman kalimutan ang finally block** na may cleanup code
4. **Huwag kailanman laktawan ang panahon ng paghihintay** pagkatapos ng cancellation
5. **Huwag kailanman iwanang bukas ang channel** pagkatapos ng streaming
6. **Huwag kailanman balewalain ang mga exception** mula sa mga stream

---

## Troubleshooting at Async Task Leak

### Pagsusuri ng Task Leak

```python
import asyncio

async def check_task_leaks():
    # Bago ang streaming
    before = len(asyncio.all_tasks())
    print(f"Mga task bago: {before}")

    # Ang streaming code mo rito...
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
            print(f"⚠️  Babala sa disconnect: {e}")

    # Pagkatapos ng streaming (maghintay sandali para sa cleanup)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"Mga task pagkatapos: {after}")
    print(f"Mga na-leak na task: {after - before}")
    # Dapat ay 0-1 kung wastong nalinis

asyncio.run(check_task_leaks())
```

### Pag-debug ng mga Pending Task

```python
import asyncio

async def debug_pending_tasks():
    # Kunin ang lahat ng task
    tasks = asyncio.all_tasks()

    print(f"Kabuuang pending task: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"Task {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  Tapos: {task.done()}")
        if not task.done():
            print(f"  ⚠️  TUMATAKBO PA RIN!")
        print()
```

### Mga Karaniwang Pattern ng Leak

1. **Hindi paggamit ng cancellation_event:**
   ```python
   # ❌ Leak: hindi kailanman humihinto ang stream
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # Nakalimutan ang parameter na cancellation_event
       pass
   ```

2. **Hindi pagtatakda ng cancellation_event:**
   ```python
   # ❌ Leak: patuloy na tumatakbo ang stream pagkatapos ng break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # Nakalimutan ang cancel_event.set()
   ```

3. **Hindi pagsasara ng channel:**
   ```python
   # ❌ Leak: nananatiling bukas ang koneksyon
   cancel_event.set()
   await asyncio.sleep(0.5)
   # Nakalimutan ang await account.channel.close()
   ```

---

## Tingnan din

* **[Pangkalahatang-ideya ng Streaming Methods](../MT4Account/MT4Account.Master.Overview.md)** - Kumpletong dokumentasyon ng streaming methods
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Sanggunian sa tick streaming
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - Sanggunian sa trade events
* **[Dokumentasyon ng Python asyncio](https://docs.python.org/3/library/asyncio.html)** - Opisyal na gabay sa asyncio
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - Opisyal na gabay sa gRPC Python

---

**Tandaan:** Ang mga stream ay makapangyarihang tool para sa real-time na market data, pero kailangan nila ng wastong pamamahala ng lifecycle. Unawain nang husto ang cancellation_event, palaging mag-cleanup sa finally block, at magiging matatag at walang leak ang streaming code mo. Maligayang streaming! 🚀
