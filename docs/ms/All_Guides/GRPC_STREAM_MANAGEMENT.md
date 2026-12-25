# Panduan Pengurusan Penstriman dan Langganan gRPC

> **Panduan lengkap** untuk bekerja dengan langganan masa nyata dalam PyMT4

Dokumen ini merangkumi:

- ✅ **Cara melanggan dengan betul** kepada strim data pasaran
- ✅ **Cara menghentikan langganan** tanpa kebocoran sumber
- ✅ **Corak biasa** daripada yang mudah kepada yang lanjutan
- ✅ **Seni bina** dan mekanisme keselamatan terbina dalam
- ✅ **Penyelesaian masalah** dan amalan terbaik

---

## Isi Kandungan {#mula-pantas-langganan-mudah}

1. [Mula Pantas - Langganan Mudah](#mula-pantas-langganan-mudah)
2. [Kaedah Penstriman yang Tersedia](#kaedah-penstriman-yang-tersedia)
3. [Corak Lengkap (Mudah → Lanjutan)](#corak-lengkap-mudah-lanjutan)
4. [Masalah: Mengapa Strim Perlu Diurus](#masalah-mengapa-strim-perlu-diurus)
5. [Penyelesaian dan Amalan Terbaik](#penyelesaian-dan-amalan-terbaik)
6. [Contoh Lanjutan dengan Enum](#contoh-lanjutan-dengan-enum)
7. [Berbilang Strim Serentak](#berbilang-strim-serentak)
8. [Seni Bina dan Keselamatan](#nota-seni-bina)
9. [Penyelesaian Masalah](#penyelesaian-masalah-dan-kebocoran-tugas-async)

---

## Mula Pantas - Langganan Mudah {#kaedah-penstriman-yang-tersedia}

### 1️⃣ Corak Paling Mudah (Auto-timeout)

**Gunakan asyncio.wait_for** - berhenti secara automatik selepas masa tamat:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Sediakan sambungan
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ Strim selama 10 saat - berhenti secara automatik!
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
        print("Strim selesai")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(main())
```

**Bila digunakan:** Contoh pantas, ujian, sesi pemantauan yang singkat

---

### 2️⃣ Corak Kawalan Manual

**Untuk kawalan penuh** - anda yang menentukan bila hendak berhenti:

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

    # ✅ Cipta peristiwa pembatalan
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Harga: {tick.bid:.5f}")

    # Mulakan pemantauan di latar belakang
    monitor_task = asyncio.create_task(monitor_prices())

    # ... lakukan kerja lain ...

    # Henti apabila diperlukan
    await asyncio.sleep(5)
    cancel_event.set()  # Isyarat kepada strim supaya berhenti
    await asyncio.sleep(0.5)  # Beri masa kepada strim untuk pembersihan

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(main())
```

**Bila digunakan:** Pemantauan jangka panjang, perkhidmatan latar belakang, aplikasi pengeluaran

---

## Kaedah Penstriman yang Tersedia {#corak-lengkap-mudah-lanjutan}

### MT4Account (Strim Low-level)

Semua kaedah penstriman memulangkan **penjana async** yang menghasilkan objek data.

| Kaedah | Penerangan | Pulangan (penjana async) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | Tick harga masa nyata untuk simbol | `OnSymbolTickData` |
| `on_trade()` | Peristiwa dagangan (pesanan dibuka, dikemas kini, dikeluarkan) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | Senarai langsung tiket pesanan terbuka dan pending | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | Kemas kini P&L pesanan terbuka (+ petikan akaun) | `OnOpenedOrdersProfitData` |

**Semua menyokong parameter `cancellation_event` untuk penghentian yang teratur.**

> MT4 mempunyai empat kaedah penstriman. Tiada `on_trade_transaction` /
> `on_position_profit` / penstriman DOM — itu hanya untuk MT5.

**Dokumentasi:**
- [Gambaran Kaedah Penstriman](../MT4Account/MT4Account.Master.Overview.md)

**Contoh:**

- `examples/1_lowlevel/03_streaming_methods.py` - Contoh penstriman low-level
- `examples/main.py streaming` - menjalankan perkara yang sama melalui satu titik masuk

---

## Corak Lengkap (Mudah → Lanjutan) {#masalah-mengapa-strim-perlu-diurus}

### Corak 1: Contoh Pantas (5-10 saat)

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
        # ✅ Auto-timeout - sesuai untuk ujian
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
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(quick_stream_example())
# Berhenti selepas 5 tick atau 10 saat secara automatik ✅
```

---

### Corak 2: Penstriman Terhad kepada Peristiwa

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
                print(f"Had peristiwa maksimum ({max_events}) dicapai - berhenti")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # Tunggu pembersihan yang teratur
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(event_limited_streaming())
```

---

### Corak 3: Henti Berdasarkan Syarat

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
        # ✅ Berhenti apabila syarat tertentu dipenuhi
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Harga: {tick.bid:.5f}")

            # Berhenti jika harga merentasi ambang
            if tick.bid > 1.10000:
                print("Harga sasaran dicapai!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(condition_based_stop())
```

---

### Corak 4: Perkhidmatan Latar Belakang dengan Kawalan Manual

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """Mulakan pemantauan di latar belakang"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """Gelung pemantauan dalaman"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """Proses setiap tick"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # Logik anda di sini...

    async def stop(self):
        """Hentikan pemantauan secara teratur"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # Beri masa untuk pembersihan
            await self.task

# Penggunaan:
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

    print("Sedang memantau... Tekan Ctrl+C untuk berhenti")
    await asyncio.sleep(30)  # Pantau selama 30 saat

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(main())
```

---

## Masalah: Mengapa Strim Perlu Diurus {#penyelesaian-dan-amalan-terbaik}

Apabila bekerja dengan penstriman gRPC dalam PyMT4, memahami kitaran hayat strim ialah perkara kritikal:

**Langganan strim** (`on_symbol_tick`, `on_trade`, dan lain-lain) ialah **tugas async aktif dengan sambungan rangkaian** yang terus berjalan sehingga dihentikan secara jelas.

---

## Penjelasan Masalah {#contoh-lanjutan-dengan-enum}

### Apa yang Berlaku Tanpa Pembersihan yang Betul

```python
# ❌ BURUK: Strim terus berjalan selama-lamanya
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ MASALAH: Strim masih berjalan di latar belakang!
                   # ❌ MASALAH: Sambungan gRPC tidak ditutup!

    # ❌ Strim terus menggunakan sumber
    # ❌ Sambungan rangkaian kekal terbuka
    # ❌ Memori terkumpul secara beransur-ansur
```

**Hasil:**

- Tugas async latar belakang terus menggunakan sumber
- Terminal MT4 terus menghantar kemas kini
- **Kebocoran tugas async** - tugas terkumpul dalam gelung peristiwa
- Sambungan rangkaian kekal terbuka
- Berbilang strim yang ditinggalkan = **kebocoran sumber yang serius**

---

## Penyelesaian dan Amalan Terbaik {#berbilang-strim-serentak}

## Penyelesaian 1: Sentiasa Gunakan cancellation_event ✅ {#nota-seni-bina}

### Corak 1: Cipta cancellation_event lebih awal

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ KRITIKAL: Cipta peristiwa pembatalan
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ Hantar kepada strim
        ):
            tick = tick_data.symbol_tick
            print(f"Harga: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ BETUL: Isyarat untuk berhenti
                break

    finally:
        # ✅ KRITIKAL: Beri masa kepada strim untuk pembersihan
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(proper_cancellation())
```

### Corak 2: Tamat masa dengan asyncio.wait_for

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
                print(f"Harga: {tick_data.symbol_tick.bid:.5f}")

        # ✅ Berhenti secara automatik selepas 30 saat
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("Strim mencapai tamat masa")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(timeout_pattern())
```

---

## Penyelesaian 2: Sentiasa Bersihkan dalam Blok finally ✅ {#penyelesaian-masalah-dan-kebocoran-tugas-async}

**KRITIKAL:** Sentiasa tutup saluran dan tunggu pembersihan strim

### ✅ BETUL - Pembersihan yang Betul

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
            # Proses data...
            pass

    finally:
        # ✅ KRITIKAL: Urutan pembersihan yang betul
        # Langkah 1: Isyarat kepada semua strim supaya berhenti
        cancel_event.set()

        # Langkah 2: Tunggu pembersihan yang teratur (0.5-1.0 saat)
        await asyncio.sleep(0.5)

        # Langkah 3: Tutup saluran gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(proper_cleanup())
```

---

## Kesilapan Penstriman yang Biasa

### ❌ Kesilapan 1: Tiada Peristiwa Pembatalan

```python
# ❌ SALAH: Tiada cara untuk menghentikan strim secara teratur
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # Jika anda mahu berhenti - ANDA TIDAK BOLEH berhenti secara teratur!
```

**Pembetulan:**
```python
# ✅ BETUL: Boleh berhenti secara teratur pada bila-bila masa
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # Kini boleh memanggil cancel_event.set() untuk berhenti
```

---

### ❌ Kesilapan 2: Break Tanpa Pembersihan

```python
# ❌ SALAH: Break tidak membersihkan sumber
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Strim masih berjalan!

    # ❌ Tiada pembersihan - sumber bocor!
```

**Pembetulan:**
```python
# ✅ BETUL: Pembersihan yang betul dalam finally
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
        await asyncio.sleep(0.5)  # ✅ Masa pembersihan
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")
```

---

### ❌ Kesilapan 3: Saluran Tidak Ditutup

```python
# ❌ SALAH: Saluran tidak pernah ditutup
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # Proses...
        pass

    # ❌ Terlupa menutup saluran - kebocoran sambungan!
```

**Pembetulan:**
```python
# ✅ BETUL: Sentiasa tutup dalam finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # Proses...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ KRITIKAL: Sentiasa tutup
```

---

## Contoh Lanjutan dengan Enum

### Contoh 1: Pantau Peristiwa Dagangan

`on_trade` menghasilkan `OnTradeData` dengan `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) dan
muatan `event_data` (`OnTadeEventData`) yang memegang empat senarai: `new_orders`,
`updated_orders`, `removed_orders` dan `new_history_orders`. Setiap pesanan membawa
medan `type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """Pantau peristiwa dagangan dan labelkan operasi pesanan menggunakan enum protobuf."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Nilai enum jenis operasi (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("Memantau peristiwa dagangan...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[BAHARU] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[DIKEMAS KINI] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[DIKELUARKAN] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(monitor_trade_events())
```

---

### Contoh 2: Isih Pesanan Terbuka mengikut Keuntungan

`on_opened_orders_profit` menghasilkan `OnOpenedOrdersProfitData`; pesanan yang dikemas kini berada
dalam `opened_orders_with_profit_updated`, dan setiap item mendedahkan `ticket`, `symbol`,
`order_profit`, `lots`, `type`, dan lain-lain.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """Pantau P&L pesanan terbuka dan isih mengikut keuntungan."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("Memantau pesanan terbuka (diisih mengikut keuntungan)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ Kumpul semua pesanan yang dikemas kini
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ Isih mengikut keuntungan (menurun - yang untung dahulu)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[KEMAS KINI] Jumlah pesanan terbuka: {len(orders_sorted)}")
            print(f"{'Simbol':<10} {'Tiket':<10} {'Keuntungan':<12} {'Status':<10}")
            print("-" * 60)

            # ✅ Tunjukkan 5 teratas yang untung dan 5 teratas yang rugi
            for o in orders_sorted[:5]:  # 5 teratas yang untung
                status = "✅ UNTUNG" if o.order_profit > 0 else "❌ RUGI"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... pesanan di tengah ditinggalkan ...")

            for o in orders_sorted[-5:]:  # 5 teratas yang rugi
                status = "✅ UNTUNG" if o.order_profit > 0 else "❌ RUGI"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ Kira statistik
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"Jumlah P&L: {total_profit:+.2f} | Untung: {winners} | Rugi: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### Contoh 3: Tapis Pesanan Pending mengikut Jenis Operasi

Pesanan MT4 membawa **jenis** operasi (`SUB_ORDER_OPERATION_TYPE`), dan bukan *state* pesanan
gaya MT5. Gunakan nilai `SUB_OP_*LIMIT` / `SUB_OP_*STOP` untuk memilih pesanan
pending, dan baca `updated_orders` (setiap satu mempunyai `previous` / `current`) untuk perubahan SL/TP.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """Pantau peristiwa dagangan dan pilih pesanan pending (limit/stop)."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Nilai enum jenis operasi pending
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("Memantau pesanan pending...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ Pesanan baharu - kekalkan yang pending sahaja
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[PENDING BAHARU] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ Pesanan dikemas kini - laporkan perubahan SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[DIUBAH] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ Pesanan dikeluarkan (diisi atau dibatalkan)
            for order in event.removed_orders:
                print(f"[DIKELUARKAN] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(filter_pending_orders())
```

---

### Contoh 4: Pengagregatan Tick Berbilang Simbol dengan Pengisihan

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    Agregat tick daripada berbilang simbol dan isih mengikut spread.
    Menunjukkan pemprosesan data lanjutan dengan berbilang simbol.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Jejak tick terkini untuk setiap simbol
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"Memantau {len(symbols)} simbol, mengisih mengikut spread...")
        print("-" * 80)

        update_interval = 5  # Cetak hasil yang diisih setiap 5 tick
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ Kemas kini tick terkini untuk simbol
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ Setiap N tick, tunjukkan ringkasan yang diisih
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Ringkasan Tick (diisih mengikut spread):")
                print("-" * 80)
                print(f"{'Kedudukan':<6} {'Simbol':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'Tick':<8}")
                print("-" * 80)

                # ✅ Kira spread dan isih
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # Isih mengikut spread (menaik - yang paling ketat dahulu)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ Paparkan hasil yang diisih
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # Untuk pasangan 4 digit
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"Jumlah tick diterima: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## Berbilang Strim Serentak

### Contoh: Jalankan Berbilang Strim Serentak

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    Jalankan berbilang kaedah penstriman secara serentak.
    Menunjukkan pengurusan yang betul bagi berbilang strim.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ Satu peristiwa pembatalan untuk SEMUA strim
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """Pantau data tick"""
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
        """Pantau peristiwa dagangan"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] Peristiwa diterima: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] {e}")

    async def stream_profits():
        """Pantau keuntungan pesanan terbuka"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders} pesanan dikemas kini")
        except Exception as e:
            print(f"[PROFIT ERROR] {e}")

    async def auto_stop(duration: float):
        """Berhenti automatik selepas tempoh"""
        await asyncio.sleep(duration)
        print(f"\n[STOP] Berhenti automatik selepas {duration} saat...")
        cancel_event.set()

    try:
        print("Memulakan berbilang strim serentak...")
        print("-" * 60)

        # ✅ Jalankan semua strim secara serentak
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # Hentikan semua selepas 30 saat
        )

    finally:
        # ✅ Pastikan peristiwa pembatalan ditetapkan
        cancel_event.set()

        # ✅ Tunggu semua strim dibersihkan
        await asyncio.sleep(0.5)

        # ✅ Tutup saluran
        try:
            await account.channel.close()
            print("[DONE] Semua strim dihentikan secara teratur")
        except Exception as e:
            print(f"⚠️  Amaran putus sambungan: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## Nota Seni Bina

### Cara Penstriman Python Berfungsi dalam MT4Account

**🔑 Pemahaman Kritikal:**

**SEMUA kaedah penstriman** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) secara dalaman menggunakan **mekanisme tersembunyi yang sama**: `execute_stream_with_reconnect`.

Ini kerana:
- Tingkah laku gelung while terpakai kepada **SEMUA** operasi penstriman
- Mekanisme `cancellation_event` diperlukan untuk **SEMUA** kaedah penstriman
- Peraturan pembersihan sumber **ialah sama** untuk semua operasi penstriman

**Pengguna tidak melihat ini secara langsung** - apabila anda memanggil `account.on_symbol_tick()`, secara dalaman ia memanggil `execute_stream_with_reconnect` yang mengandungi gelung sambung semula tanpa henti.

**Aliran data:**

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

**Penyebaran pembatalan:**
```
User code → cancellation_event → async generator → gRPC call → Network
```

**Apabila anda menetapkan cancellation_event:**

1. Pengguna memanggil `cancel_event.set()` dalam kod mereka
2. Gelung while menyemak syarat pada lelaran seterusnya:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # Selepas .set() → kedua-dua syarat False → gelung BERHENTI
   ```
3. Lelaran semasa selesai (async for menghasilkan data terakhir)
4. Blok `finally` dilaksanakan → `stream.cancel()` menutup strim gRPC ✅
5. Gelung berhenti (tiada strim baharu dicipta)
6. Sambungan rangkaian ditutup
7. Sumber dibebaskan ✅

**Intipati utama:** Gelung while menyemak `cancellation_event.is_set()` **pada setiap lelaran**. Memanggil `.set()` menyebabkan gelung keluar selepas strim semasa selesai.

### Mekanisme Pembersihan MT4Account

⚠️ **Penting:** Mekanisme ini **ialah dalaman kepada SEMUA kaedah penstriman**. Apabila anda memanggil mana-mana kaedah penstriman (`on_symbol_tick`, `on_trade`, dan lain-lain), anda sebenarnya menggunakan `execute_stream_with_reconnect` di sebalik tabir.

Kaedah `execute_stream_with_reconnect` mempunyai logik sambung semula terbina dalam dengan pembersihan strim automatik:

```python
# Dalam MT4Account (struktur sebenar)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ KRITIKAL: Gelung sambung semula tanpa henti
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # Hasilkan data kepada pengguna
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # Ralat rangkaian → cuba sambung semula
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ SENTIASA menutup strim gRPC semasa

        # Logik sambung semula
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ Gelung diteruskan → mencipta strim BAHARU
        else:
            break  # Keluar hanya di sini
```

**Maksudnya:**

✅ **Apa yang DILAKUKANNYA:**
- Menutup strim gRPC semasa secara automatik (dalam blok `finally`)
- Mengendalikan ralat rangkaian dengan sambung semula automatik
- Membersihkan sumber untuk setiap strim individu

⚠️ **Apa yang TIDAK dilakukannya:**
- **Menghentikan gelung sambung semula** tanpa `cancellation_event`
- **Menghalang strim baharu** daripada dicipta

**Pemahaman kritikal:**

```python
# ❌ TANPA cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # Tiada cancellation_event!
    if count >= 10:
        break  # Pengguna break → strim semasa ditutup ✅
                # TETAPI gelung while diteruskan → mencipta strim BAHARU ❌
                # → BOCOR: strim yatim terus berjalan

# ✅ DENGAN cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # Menghentikan gelung while ✅
        break               # Strim semasa ditutup ✅
                            # → BERSIH: tiada strim baharu dicipta
```

**Kesimpulan:**
- ✅ `stream.cancel()` membersihkan strim **semasa**
- ❌ **Hanya** `cancellation_event.set()` yang menghentikan **gelung while sambung semula**
- 🔑 **Cara ia berfungsi**: `while cancellation_event is None or not cancellation_event.is_set()` menyemak pada setiap lelaran
- 🔴 **Tanpa cancellation_event** → syarat while sentiasa True → gelung berjalan selama-lamanya → **BOCOR**
- 🔴 **Dengan cancellation_event tetapi tanpa .set()** → syarat while kekal True → gelung berjalan selama-lamanya → **BOCOR**
- ✅ **Dengan cancellation_event.set()** → syarat while menjadi False → gelung berhenti → **BERSIH**
- ✅ **Anda MESTI menutup saluran** untuk membebaskan sambungan gRPC

---

## Cadangan

### ✅ LAKUKAN:

1. **Sentiasa gunakan `cancellation_event`** dengan kaedah penstriman
2. **Sentiasa panggil `cancel_event.set()`** sebelum keluar
3. **Sentiasa gunakan blok `try/finally`** untuk pembersihan
4. **Sentiasa tunggu 0.5-1.0 saat** selepas menetapkan cancellation_event
5. **Sentiasa tutup saluran** dalam blok finally: `await account.channel.close()`
6. **Gunakan `asyncio.wait_for()`** untuk tamat masa automatik
7. **Gunakan `asyncio.gather()`** untuk menjalankan berbilang strim secara serentak

### ❌ JANGAN:

1. **Jangan sekali-kali mulakan penstriman tanpa cancellation_event**
2. **Jangan sekali-kali break daripada gelung tanpa menetapkan cancellation_event**
3. **Jangan sekali-kali terlupa blok finally** dengan kod pembersihan
4. **Jangan sekali-kali langkau tempoh menunggu** selepas pembatalan
5. **Jangan sekali-kali biarkan saluran terbuka** selepas penstriman
6. **Jangan sekali-kali abaikan pengecualian** daripada strim

---

## Penyelesaian Masalah dan Kebocoran Tugas Async

### Menyemak Kebocoran Tugas

```python
import asyncio

async def check_task_leaks():
    # Sebelum penstriman
    before = len(asyncio.all_tasks())
    print(f"Tugas sebelum: {before}")

    # Kod penstriman anda di sini...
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
            print(f"⚠️  Amaran putus sambungan: {e}")

    # Selepas penstriman (tunggu sebentar untuk pembersihan)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"Tugas selepas: {after}")
    print(f"Tugas yang bocor: {after - before}")
    # Sepatutnya 0-1 jika dibersihkan dengan betul

asyncio.run(check_task_leaks())
```

### Menyahpepijat Tugas Tertunda

```python
import asyncio

async def debug_pending_tasks():
    # Dapatkan semua tugas
    tasks = asyncio.all_tasks()

    print(f"Jumlah tugas tertunda: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"Tugas {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  Selesai: {task.done()}")
        if not task.done():
            print(f"  ⚠️  MASIH BERJALAN!")
        print()
```

### Corak Kebocoran yang Biasa

1. **Tidak menggunakan cancellation_event:**
   ```python
   # ❌ Bocor: strim tidak pernah berhenti
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # Terlupa parameter cancellation_event
       pass
   ```

2. **Tidak menetapkan cancellation_event:**
   ```python
   # ❌ Bocor: strim terus berjalan selepas break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # Terlupa cancel_event.set()
   ```

3. **Tidak menutup saluran:**
   ```python
   # ❌ Bocor: sambungan kekal terbuka
   cancel_event.set()
   await asyncio.sleep(0.5)
   # Terlupa await account.channel.close()
   ```

---

## Lihat juga

* **[Gambaran Kaedah Penstriman](../MT4Account/MT4Account.Master.Overview.md)** - Dokumentasi lengkap kaedah penstriman
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Rujukan penstriman tick
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - Rujukan peristiwa dagangan
* **[Dokumentasi Python asyncio](https://docs.python.org/3/library/asyncio.html)** - Panduan rasmi asyncio
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - Panduan rasmi gRPC Python

---

**Ingat:** Strim ialah alat yang berkuasa untuk data pasaran masa nyata, tetapi ia memerlukan pengurusan kitaran hayat yang betul. Kuasai cancellation_event, sentiasa bersihkan dalam blok finally, dan kod penstriman anda akan kukuh serta bebas kebocoran. Selamat menstrim! 🚀
