# Panduan Manajemen Streaming dan Langganan gRPC

> **Panduan lengkap** untuk bekerja dengan langganan real-time di PyMT4

Dokumen ini mencakup:

- ✅ **Cara berlangganan dengan benar** ke stream data pasar
- ✅ **Cara menghentikan langganan** tanpa kebocoran sumber daya
- ✅ **Pola umum** dari sederhana hingga lanjutan
- ✅ **Arsitektur** dan mekanisme keamanan bawaan
- ✅ **Pemecahan masalah** dan praktik terbaik

---

## Daftar Isi {#mulai-cepat-langganan-sederhana}

1. [Mulai Cepat - Langganan Sederhana](#mulai-cepat-langganan-sederhana)
2. [Metode Streaming yang Tersedia](#metode-streaming-yang-tersedia)
3. [Pola Lengkap (Sederhana → Lanjutan)](#pola-lengkap-sederhana-lanjutan)
4. [Masalah: Mengapa Stream Perlu Dikelola](#masalah-mengapa-stream-perlu-dikelola)
5. [Solusi dan Praktik Terbaik](#solusi-dan-praktik-terbaik)
6. [Contoh Lanjutan dengan Enum](#contoh-lanjutan-dengan-enum)
7. [Beberapa Stream Bersamaan](#beberapa-stream-bersamaan)
8. [Arsitektur dan Keamanan](#catatan-arsitektur)
9. [Pemecahan Masalah](#pemecahan-masalah-dan-kebocoran-tugas-async)

---

## Mulai Cepat - Langganan Sederhana {#metode-streaming-yang-tersedia}

### 1️⃣ Pola Paling Sederhana (Batas waktu otomatis)

**Gunakan asyncio.wait_for** - berhenti otomatis setelah waktu habis:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Siapkan koneksi
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ Stream selama 10 detik - berhenti otomatis!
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
        print("Stream selesai")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(main())
```

**Kapan digunakan:** Contoh cepat, pengujian, sesi pemantauan singkat

---

### 2️⃣ Pola Kontrol Manual

**Untuk kontrol penuh** - Anda yang memutuskan kapan berhenti:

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

    # ✅ Buat event pembatalan
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Harga: {tick.bid:.5f}")

    # Mulai pemantauan di latar belakang
    monitor_task = asyncio.create_task(monitor_prices())

    # ... lakukan pekerjaan lain ...

    # Hentikan saat diperlukan
    await asyncio.sleep(5)
    cancel_event.set()  # Beri sinyal agar stream berhenti
    await asyncio.sleep(0.5)  # Beri waktu stream untuk pembersihan

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(main())
```

**Kapan digunakan:** Pemantauan jangka panjang, layanan latar belakang, aplikasi produksi

---

## Metode Streaming yang Tersedia {#pola-lengkap-sederhana-lanjutan}

### MT4Account (Stream Low-level)

Semua metode streaming mengembalikan **generator async** yang menghasilkan objek data.

| Metode | Deskripsi | Mengembalikan (generator async) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | Tick harga real-time untuk simbol | `OnSymbolTickData` |
| `on_trade()` | Event trade (order dibuka, diperbarui, dihapus) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | Daftar langsung tiket order terbuka & pending | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | Pembaruan P&L order terbuka (+ snapshot akun) | `OnOpenedOrdersProfitData` |

**Semuanya mendukung parameter `cancellation_event` untuk penghentian yang rapi.**

> MT4 memiliki empat metode streaming. Tidak ada `on_trade_transaction` /
> `on_position_profit` / streaming DOM — itu hanya ada di MT5.

**Dokumentasi:**
- [Gambaran Metode Streaming](../MT4Account/MT4Account.Master.Overview.md)

**Contoh:**

- `examples/1_lowlevel/03_streaming_methods.py` - Contoh streaming low-level
- `examples/main.py streaming` - menjalankan hal yang sama melalui satu titik masuk

---

## Pola Lengkap (Sederhana → Lanjutan) {#masalah-mengapa-stream-perlu-dikelola}

### Pola 1: Contoh Cepat (5-10 detik)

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
        # ✅ Batas waktu otomatis - sempurna untuk pengujian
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
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(quick_stream_example())
# Berhenti setelah 5 tick atau 10 detik secara otomatis ✅
```

---

### Pola 2: Streaming Terbatas Jumlah Event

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
                print(f"Batas event ({max_events}) tercapai - menghentikan")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # Tunggu pembersihan yang rapi
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(event_limited_streaming())
```

---

### Pola 3: Berhenti Berdasarkan Kondisi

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
        # ✅ Berhenti saat kondisi tertentu terpenuhi
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"Harga: {tick.bid:.5f}")

            # Berhenti jika harga melewati ambang
            if tick.bid > 1.10000:
                print("Harga target tercapai!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(condition_based_stop())
```

---

### Pola 4: Layanan Latar Belakang dengan Kontrol Manual

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """Mulai pemantauan di latar belakang"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """Loop pemantauan internal"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """Proses setiap tick"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # Logika Anda di sini...

    async def stop(self):
        """Hentikan pemantauan dengan rapi"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # Beri waktu untuk pembersihan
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

    print("Memantau... Tekan Ctrl+C untuk berhenti")
    await asyncio.sleep(30)  # Pantau selama 30 detik

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(main())
```

---

## Masalah: Mengapa Stream Perlu Dikelola {#solusi-dan-praktik-terbaik}

Saat bekerja dengan streaming gRPC di PyMT4, memahami siklus hidup stream sangat penting:

**Langganan stream** (`on_symbol_tick`, `on_trade`, dll.) adalah **tugas async aktif dengan koneksi jaringan** yang terus berjalan sampai dihentikan secara eksplisit.

---

## Penjelasan Masalah {#contoh-lanjutan-dengan-enum}

### Apa yang Terjadi Tanpa Pembersihan yang Tepat

```python
# ❌ BURUK: Stream terus berjalan selamanya
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"Tick: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ MASALAH: Stream masih berjalan di latar belakang!
                   # ❌ MASALAH: Koneksi gRPC tidak ditutup!

    # ❌ Stream terus mengonsumsi sumber daya
    # ❌ Koneksi jaringan tetap terbuka
    # ❌ Memori secara bertahap menumpuk
```

**Hasil:**

- Tugas async latar belakang terus mengonsumsi sumber daya
- Terminal MT4 terus mengirim pembaruan
- **Kebocoran tugas async** - tugas menumpuk di event loop
- Koneksi jaringan tetap terbuka
- Beberapa stream yang ditinggalkan = **kebocoran sumber daya yang serius**

---

## Solusi dan Praktik Terbaik {#beberapa-stream-bersamaan}

## Solusi 1: Selalu Gunakan cancellation_event ✅ {#catatan-arsitektur}

### Pola 1: Buat cancellation_event lebih awal

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ KRITIS: Buat event pembatalan
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ Teruskan ke stream
        ):
            tick = tick_data.symbol_tick
            print(f"Harga: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ BENAR: Beri sinyal untuk berhenti
                break

    finally:
        # ✅ KRITIS: Beri waktu stream untuk pembersihan
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(proper_cancellation())
```

### Pola 2: Batas waktu dengan asyncio.wait_for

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

        # ✅ Berhenti otomatis setelah 30 detik
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("Stream mencapai batas waktu")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(timeout_pattern())
```

---

## Solusi 2: Selalu Bersihkan di Blok finally ✅ {#pemecahan-masalah-dan-kebocoran-tugas-async}

**KRITIS:** Selalu tutup channel dan tunggu pembersihan stream

### ✅ BENAR - Pembersihan yang Tepat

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
        # ✅ KRITIS: Urutan pembersihan yang tepat
        # Langkah 1: Beri sinyal agar semua stream berhenti
        cancel_event.set()

        # Langkah 2: Tunggu pembersihan yang rapi (0.5-1.0 detik)
        await asyncio.sleep(0.5)

        # Langkah 3: Tutup channel gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(proper_cleanup())
```

---

## Kesalahan Streaming yang Umum

### ❌ Kesalahan 1: Tidak Ada Event Pembatalan

```python
# ❌ SALAH: Tidak ada cara menghentikan stream dengan rapi
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # Jika Anda ingin berhenti - ANDA TIDAK BISA berhenti dengan rapi!
```

**Perbaikan:**
```python
# ✅ BENAR: Dapat berhenti dengan rapi kapan saja
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # Sekarang dapat memanggil cancel_event.set() untuk berhenti
```

---

### ❌ Kesalahan 2: Break Tanpa Pembersihan

```python
# ❌ SALAH: Break tidak membersihkan sumber daya
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ Stream masih berjalan!

    # ❌ Tidak ada pembersihan - sumber daya bocor!
```

**Perbaikan:**
```python
# ✅ BENAR: Pembersihan yang tepat di finally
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
        await asyncio.sleep(0.5)  # ✅ Waktu pembersihan
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")
```

---

### ❌ Kesalahan 3: Channel Tidak Ditutup

```python
# ❌ SALAH: Channel tidak pernah ditutup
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

    # ❌ Lupa menutup channel - kebocoran koneksi!
```

**Perbaikan:**
```python
# ✅ BENAR: Selalu tutup di finally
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
        await account.channel.close()  # ✅ KRITIS: Selalu tutup
```

---

## Contoh Lanjutan dengan Enum

### Contoh 1: Pantau Event Trade

`on_trade` menghasilkan `OnTradeData` dengan `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) dan
payload `event_data` (`OnTadeEventData`) yang berisi empat daftar: `new_orders`,
`updated_orders`, `removed_orders` dan `new_history_orders`. Setiap order membawa
field `type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …).

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """Pantau event trade dan beri label operasi order menggunakan enum protobuf."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Nilai enum jenis operasi (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("Memantau event trade...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[BARU] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[DIPERBARUI] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} profit={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[DIHAPUS] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(monitor_trade_events())
```

---

### Contoh 2: Urutkan Order Terbuka berdasarkan Profit

`on_opened_orders_profit` menghasilkan `OnOpenedOrdersProfitData`; order yang diperbarui berada
di `opened_orders_with_profit_updated`, dan setiap item menampilkan `ticket`, `symbol`,
`order_profit`, `lots`, `type`, dll.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """Pantau P&L order terbuka dan urutkan berdasarkan profit."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("Memantau order terbuka (diurutkan berdasarkan profit)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ Kumpulkan semua order yang diperbarui
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ Urutkan berdasarkan profit (menurun - pemenang lebih dulu)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[PEMBARUAN] Total order terbuka: {len(orders_sorted)}")
            print(f"{'Simbol':<10} {'Tiket':<10} {'Profit':<12} {'Status':<10}")
            print("-" * 60)

            # ✅ Tampilkan 5 pemenang teratas dan 5 yang merugi teratas
            for o in orders_sorted[:5]:  # 5 pemenang teratas
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ RUGI"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... order di tengah dihilangkan ...")

            for o in orders_sorted[-5:]:  # 5 yang merugi teratas
                status = "✅ PROFIT" if o.order_profit > 0 else "❌ RUGI"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ Hitung statistik
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"Total P&L: {total_profit:+.2f} | Pemenang: {winners} | Merugi: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### Contoh 3: Filter Order Pending berdasarkan Jenis Operasi

Order MT4 membawa **jenis** operasi (`SUB_ORDER_OPERATION_TYPE`), bukan *state*
order bergaya MT5. Gunakan nilai `SUB_OP_*LIMIT` / `SUB_OP_*STOP` untuk memilih
order pending, dan baca `updated_orders` (masing-masing memiliki `previous` / `current`) untuk perubahan SL/TP.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """Pantau event trade dan pilih order pending (limit/stop)."""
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
        print("Memantau order pending...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ Order baru - simpan hanya yang pending
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[PENDING BARU] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ Order yang diperbarui - laporkan perubahan SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[DIMODIFIKASI] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ Order yang dihapus (terisi atau dibatalkan)
            for order in event.removed_orders:
                print(f"[DIHAPUS] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(filter_pending_orders())
```

---

### Contoh 4: Agregasi Tick Multi-Simbol dengan Pengurutan

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    Agregasikan tick dari beberapa simbol dan urutkan berdasarkan spread.
    Menunjukkan pemrosesan data lanjutan dengan beberapa simbol.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ Lacak tick terbaru untuk setiap simbol
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"Memantau {len(symbols)} simbol, mengurutkan berdasarkan spread...")
        print("-" * 80)

        update_interval = 5  # Cetak hasil terurut setiap 5 tick
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ Perbarui tick terbaru untuk simbol
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ Setiap N tick, tampilkan ringkasan terurut
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] Ringkasan Tick (diurutkan berdasarkan spread):")
                print("-" * 80)
                print(f"{'Peringkat':<6} {'Simbol':<10} {'Bid':<12} {'Ask':<12} {'Spread':<10} {'Tick':<8}")
                print("-" * 80)

                # ✅ Hitung spread dan urutkan
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # Urutkan berdasarkan spread (menaik - yang paling ketat lebih dulu)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ Tampilkan hasil terurut
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # Untuk pasangan 4 digit
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"Total tick diterima: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## Beberapa Stream Bersamaan

### Contoh: Jalankan Beberapa Stream Secara Bersamaan

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    Jalankan beberapa metode streaming secara bersamaan.
    Menunjukkan pengelolaan yang tepat untuk beberapa stream.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ Satu event pembatalan untuk SEMUA stream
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
            print(f"[KESALAHAN TICK] {e}")

    async def stream_trades():
        """Pantau event trade"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] Event diterima: {trade_data.type}")
        except Exception as e:
            print(f"[KESALAHAN TRADE] {e}")

    async def stream_profits():
        """Pantau profit order terbuka"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] {total_orders} order diperbarui")
        except Exception as e:
            print(f"[KESALAHAN PROFIT] {e}")

    async def auto_stop(duration: float):
        """Berhenti otomatis setelah durasi"""
        await asyncio.sleep(duration)
        print(f"\n[BERHENTI] Berhenti otomatis setelah {duration} detik...")
        cancel_event.set()

    try:
        print("Memulai beberapa stream bersamaan...")
        print("-" * 60)

        # ✅ Jalankan semua stream secara bersamaan
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # Hentikan semua setelah 30 detik
        )

    finally:
        # ✅ Pastikan event pembatalan sudah di-set
        cancel_event.set()

        # ✅ Tunggu semua stream selesai dibersihkan
        await asyncio.sleep(0.5)

        # ✅ Tutup channel
        try:
            await account.channel.close()
            print("[SELESAI] Semua stream dihentikan dengan rapi")
        except Exception as e:
            print(f"⚠️  Peringatan pemutusan: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## Catatan Arsitektur

### Cara Kerja Streaming Python di MT4Account

**🔑 Pemahaman Kritis:**

**SEMUA metode streaming** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) secara internal menggunakan **mekanisme tersembunyi yang sama**: `execute_stream_with_reconnect`.

Inilah sebabnya:
- Perilaku loop while berlaku untuk **SEMUA** operasi streaming
- Mekanisme `cancellation_event` diperlukan untuk **SEMUA** metode streaming
- Aturan pembersihan sumber daya **identik** untuk semua operasi streaming

**Pengguna tidak melihat ini secara langsung** - saat Anda memanggil `account.on_symbol_tick()`, secara internal ia memanggil `execute_stream_with_reconnect` yang berisi loop penyambungan ulang tanpa henti.

**Alur data:**

```
Kode pengguna (loop async for)
    ↓
Generator async (menghasilkan data)
    ↓
execute_stream_with_reconnect (tugas async latar belakang)
    ↓
gRPC ClientStream
    ↓
Jaringan (ke terminal MT4)
```

**Propagasi pembatalan:**
```
Kode pengguna → cancellation_event → generator async → panggilan gRPC → Jaringan
```

**Saat Anda men-set cancellation_event:**

1. Pengguna memanggil `cancel_event.set()` di kodenya
2. Loop while memeriksa kondisi pada iterasi berikutnya:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # Setelah .set() → kedua kondisi False → loop BERHENTI
   ```
3. Iterasi saat ini selesai (async for menghasilkan data terakhir)
4. Blok `finally` dijalankan → `stream.cancel()` menutup stream gRPC ✅
5. Loop berhenti (tidak ada stream baru yang dibuat)
6. Koneksi jaringan ditutup
7. Sumber daya dibebaskan ✅

**Wawasan utama:** Loop while memeriksa `cancellation_event.is_set()` **pada setiap iterasi**. Memanggil `.set()` membuat loop keluar setelah stream saat ini selesai.

### Mekanisme Pembersihan MT4Account

⚠️ **Penting:** Mekanisme ini **internal untuk SEMUA metode streaming**. Saat Anda memanggil metode streaming apa pun (`on_symbol_tick`, `on_trade`, dll.), Anda sebenarnya menggunakan `execute_stream_with_reconnect` di balik layar.

Metode `execute_stream_with_reconnect` memiliki logika penyambungan ulang bawaan dengan pembersihan stream otomatis:

```python
# Di MT4Account (struktur nyata)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ KRITIS: Loop penyambungan ulang tanpa henti
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # Hasilkan data ke pengguna
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # Kesalahan jaringan → coba sambungkan ulang
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ SELALU menutup stream gRPC saat ini

        # Logika penyambungan ulang
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ Loop berlanjut → membuat stream BARU
        else:
            break  # Keluar hanya di sini
```

**Artinya:**

✅ **Yang DILAKUKAN:**
- Menutup stream gRPC saat ini secara otomatis (di blok `finally`)
- Menangani kesalahan jaringan dengan penyambungan ulang otomatis
- Membersihkan sumber daya untuk setiap stream secara individual

⚠️ **Yang TIDAK DILAKUKAN:**
- **Menghentikan loop penyambungan ulang** tanpa `cancellation_event`
- **Mencegah stream baru** dibuat

**Pemahaman kritis:**

```python
# ❌ TANPA cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # Tidak ada cancellation_event!
    if count >= 10:
        break  # Pengguna break → stream saat ini ditutup ✅
                # TETAPI loop while berlanjut → membuat stream BARU ❌
                # → BOCOR: stream yatim terus berjalan

# ✅ DENGAN cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # Menghentikan loop while ✅
        break               # Stream saat ini ditutup ✅
                            # → BERSIH: tidak ada stream baru yang dibuat
```

**Intinya:**
- ✅ `stream.cancel()` membersihkan stream **saat ini**
- ❌ **Hanya** `cancellation_event.set()` yang menghentikan **loop while penyambungan ulang**
- 🔑 **Cara kerjanya**: `while cancellation_event is None or not cancellation_event.is_set()` memeriksa pada setiap iterasi
- 🔴 **Tanpa cancellation_event** → kondisi while selalu True → loop berjalan selamanya → **BOCOR**
- 🔴 **Dengan cancellation_event tetapi tanpa .set()** → kondisi while tetap True → loop berjalan selamanya → **BOCOR**
- ✅ **Dengan cancellation_event.set()** → kondisi while menjadi False → loop berhenti → **BERSIH**
- ✅ **Anda HARUS menutup channel** untuk membebaskan koneksi gRPC

---

## Rekomendasi

### ✅ LAKUKAN:

1. **Selalu gunakan `cancellation_event`** dengan metode streaming
2. **Selalu panggil `cancel_event.set()`** sebelum keluar
3. **Selalu gunakan blok `try/finally`** untuk pembersihan
4. **Selalu tunggu 0.5-1.0 detik** setelah men-set cancellation_event
5. **Selalu tutup channel** di blok finally: `await account.channel.close()`
6. **Gunakan `asyncio.wait_for()`** untuk batas waktu otomatis
7. **Gunakan `asyncio.gather()`** untuk menjalankan beberapa stream secara bersamaan

### ❌ JANGAN:

1. **Jangan pernah memulai streaming tanpa cancellation_event**
2. **Jangan pernah break dari loop tanpa men-set cancellation_event**
3. **Jangan pernah lupa blok finally** dengan kode pembersihan
4. **Jangan pernah melewatkan masa tunggu** setelah pembatalan
5. **Jangan pernah membiarkan channel terbuka** setelah streaming
6. **Jangan pernah mengabaikan exception** dari stream

---

## Pemecahan Masalah dan Kebocoran Tugas Async

### Memeriksa Kebocoran Tugas

```python
import asyncio

async def check_task_leaks():
    # Sebelum streaming
    before = len(asyncio.all_tasks())
    print(f"Tugas sebelum: {before}")

    # Kode streaming Anda di sini...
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
            print(f"⚠️  Peringatan pemutusan: {e}")

    # Setelah streaming (tunggu sebentar untuk pembersihan)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"Tugas sesudah: {after}")
    print(f"Tugas yang bocor: {after - before}")
    # Seharusnya 0-1 jika dibersihkan dengan benar

asyncio.run(check_task_leaks())
```

### Men-debug Tugas yang Tertunda

```python
import asyncio

async def debug_pending_tasks():
    # Ambil semua tugas
    tasks = asyncio.all_tasks()

    print(f"Total tugas tertunda: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"Tugas {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  Selesai: {task.done()}")
        if not task.done():
            print(f"  ⚠️  MASIH BERJALAN!")
        print()
```

### Pola Kebocoran yang Umum

1. **Tidak menggunakan cancellation_event:**
   ```python
   # ❌ Bocor: stream tidak pernah berhenti
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # Lupa parameter cancellation_event
       pass
   ```

2. **Tidak men-set cancellation_event:**
   ```python
   # ❌ Bocor: stream terus berjalan setelah break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # Lupa cancel_event.set()
   ```

3. **Tidak menutup channel:**
   ```python
   # ❌ Bocor: koneksi tetap terbuka
   cancel_event.set()
   await asyncio.sleep(0.5)
   # Lupa await account.channel.close()
   ```

---

## Lihat Juga

* **[Gambaran Metode Streaming](../MT4Account/MT4Account.Master.Overview.md)** - Dokumentasi lengkap metode streaming
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - Referensi streaming tick
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - Referensi event trade
* **[Dokumentasi asyncio Python](https://docs.python.org/3/library/asyncio.html)** - Panduan resmi asyncio
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - Panduan resmi gRPC Python

---

**Ingat:** Stream adalah alat yang kuat untuk data pasar real-time, tetapi memerlukan pengelolaan siklus hidup yang tepat. Kuasai cancellation_event, selalu bersihkan di blok finally, dan kode streaming Anda akan tangguh serta bebas kebocoran. Selamat streaming! 🚀
