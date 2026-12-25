# Stream Tick Simbol

> Stream async langsung berisi pembaruan tick (bid/ask) untuk satu atau lebih simbol.

**Informasi API:**

* **API low-level:** `MT4Account.on_symbol_tick(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 Intinya saja

* **Apa ini.** Generator async yang menghasilkan tick setiap kali harga simbol yang dilanggan berubah.
* **Mengapa Anda membutuhkannya.** Agar bereaksi terhadap harga secara real-time tanpa polling [quote](../3. Symbols_Quotes/quote.md).
* **Kapan digunakan.** Strategi live, dasbor, pemantau spread/harga. Selalu kendalikan dengan `cancellation_event`.

---

## 🎯 Tujuan

* Bid/ask langsung per simbol
* Berlangganan beberapa simbol dalam satu stream
* Penghentian bersih melalui peristiwa pembatalan

---

## Tanda Tangan Metode

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Pesan payload:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbols` | `list[str]` | Simbol yang akan dilanggan. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk menghentikan stream. |

---

## ⬆️ Output — generator async dari `OnSymbolTickData`

Setiap item memiliki `symbol_tick` (`OnSymbolMqlTickInfo`):

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `symbol` | `str` | Simbol |
| `bid` / `ask` | `float` | Bid / ask saat ini |
| `last` | `float` | Harga terakhir (jika disediakan) |
| `volume` | `int` | Volume tick |
| `time` / `time_utc` | `datetime` | Waktu tick (server / UTC) |

---

## 🧩 Catatan & Tips

* **Konsumsi dengan `async for`.** Setiap iterasi adalah satu tick untuk salah satu simbol yang dilanggan — periksa `tick.symbol` untuk membedakannya.
* **Selalu berikan `cancellation_event`** dan panggil `.set()` untuk berhenti dengan bersih; jika tidak, stream (dan loop reconnect-nya) terus berjalan — lihat [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Reconnect otomatis.** Putusnya gRPC yang bersifat sementara dicoba ulang di balik layar; `async for` Anda tetap menghasilkan item selama reconnect.
* **Tidak ada tick saat pasar tutup.** Pada akhir pekan/hari libur stream tetap terbuka tetapi tidak menghasilkan apa pun — gunakan timeout agar Anda tidak terblokir selamanya.
* **Untuk harga sekali baca** gunakan [quote](../3. Symbols_Quotes/quote.md); untuk beberapa sekaligus [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 Contoh Penggunaan

### 1) Stream N tick lalu berhenti

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) Simpan harga terbaru per simbol

Pertahankan dict snapshot langsung yang dapat Anda baca dari tempat lain.

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # jalankan sampai pemanggil memberi sinyal berhenti
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) Peringatan pada level harga

Hentikan stream segera setelah target tercapai.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} mencapai {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ Kesalahan umum

* **Tanpa pembatalan = kebocoran.** Tanpa `cancellation_event` yang Anda setel, stream dan loop reconnect-nya berjalan selamanya.
* **Terblokir di pasar yang sepi.** Sesi tertutup tidak menghasilkan tick — bungkus konsumsi dengan `asyncio.wait_for`/`asyncio.timeout`.
* **Pekerjaan per tick harus cepat.** Pemrosesan berat di dalam loop menumpuk stream — alihkan ke queue/task.
* **Bedakan simbol.** Dengan beberapa simbol, selalu cabangkan berdasarkan `tick.symbol`.

---

## 🧪 Saran Pengujian

* **Pasar buka.** Berlangganan simbol yang likuid menghasilkan tick dalam satu detik; `ask >= bid`.
* **Penghentian bersih.** Setelah `cancellation_event.set()`, `async for` keluar segera tanpa membocorkan task.
* **Jalur timeout.** Di pasar tertutup, `wait_for(..., timeout=5)` mengembalikan nilai/melempar exception alih-alih menggantung.

---

## 📚 Lihat juga

* [Kuotasi](../3. Symbols_Quotes/quote.md)
* [Stream Peristiwa Trading](on_trade.md)
* [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Metode Streaming — Gambaran Umum](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
