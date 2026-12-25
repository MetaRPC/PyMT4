# Strim Tick Simbol

> Strim async langsung bagi kemas kini tick (bid/ask) untuk satu atau lebih simbol.

**Maklumat API:**

* **Low-level API:** `MT4Account.on_symbol_tick(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 Perkara penting sahaja

* **Apa ini.** Penjana async yang menghasilkan tick setiap kali harga simbol yang dilanggan berubah.
* **Mengapa anda memerlukannya.** Untuk bertindak balas terhadap harga secara masa nyata, tanpa meninjau [quote](../3. Symbols_Quotes/quote.md) berulang kali.
* **Bila digunakan.** Strategi langsung, papan pemuka, pemantau spread/harga. Sentiasa gerakkan ia dengan `cancellation_event`.

---

## 🎯 Tujuan

* Bid/ask langsung setiap simbol
* Langgan beberapa simbol dalam satu strim
* Henti bersih melalui peristiwa pembatalan

---

## Tandatangan kaedah

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Mesej payload:**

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

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbols` | `list[str]` | Simbol untuk dilanggan. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk menghentikan strim. |

---

## ⬆️ Output — penjana async bagi `OnSymbolTickData`

Setiap item mempunyai `symbol_tick` (`OnSymbolMqlTickInfo`):

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `symbol` | `str` | Simbol |
| `bid` / `ask` | `float` | Bid / ask semasa |
| `last` | `float` | Harga terakhir (jika diberikan) |
| `volume` | `int` | Volum tick |
| `time` / `time_utc` | `datetime` | Masa tick (pelayan / UTC) |

---

## 🧩 Nota & Petua

* **Gunakan dengan `async for`.** Setiap lelaran ialah satu tick untuk salah satu simbol yang dilanggan — semak `tick.symbol` untuk membezakannya.
* **Sentiasa hantar `cancellation_event`** dan `.set()` ia untuk berhenti dengan bersih, jika tidak strim (dan gelung sambung semulanya) terus berjalan — lihat [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Sambung semula automatik.** Putus gRPC sementara dicuba semula di sebalik tabir; `async for` anda terus menghasilkan merentas sambungan semula.
* **Tiada tick pada pasaran tertutup.** Pada hujung minggu/cuti, strim kekal terbuka tetapi tidak menghasilkan apa-apa — gunakan tamat masa supaya anda tidak tersekat selama-lamanya.
* **Untuk harga sekali jalan** gunakan [quote](../3. Symbols_Quotes/quote.md); untuk beberapa sekaligus [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 Contoh Penggunaan

### 1) Strim N tick kemudian berhenti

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

### 2) Kekalkan harga terkini setiap simbol

Kekalkan dict gambaran langsung yang boleh anda baca dari tempat lain.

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
    await stop.wait()          # berjalan sehingga pemanggil memberi isyarat berhenti
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) Amaran pada paras harga

Hentikan strim sebaik sahaja sasaran dicapai.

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

## ⚠️ Perangkap

* **Tiada pembatalan = kebocoran.** Tanpa `cancellation_event` yang anda tetapkan, strim dan gelung sambung semulanya berjalan selama-lamanya.
* **Tersekat pada pasaran yang senyap.** Sesi tertutup tidak menghasilkan tick — bungkus penggunaan dalam `asyncio.wait_for`/`asyncio.timeout`.
* **Kerja setiap tick mesti pantas.** Pemprosesan berat di dalam gelung menyekat strim — alihkan kepada queue/task.
* **Bezakan simbol.** Dengan berbilang simbol, sentiasa bercabang mengikut `tick.symbol`.

---

## 🧪 Cadangan Ujian

* **Pasaran dibuka.** Melanggan simbol yang cair menghasilkan tick dalam masa sesaat; `ask >= bid`.
* **Henti bersih.** Selepas `cancellation_event.set()`, `async for` keluar dengan segera tanpa meninggalkan task.
* **Laluan tamat masa.** Pada pasaran tertutup, `wait_for(..., timeout=5)` memulangkan/membangkitkan, tanpa tergantung.

---

## 📚 Lihat juga

* [Sebut Harga](../3. Symbols_Quotes/quote.md)
* [Strim Peristiwa Dagangan](on_trade.md)
* [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Kaedah Strim — Gambaran](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
