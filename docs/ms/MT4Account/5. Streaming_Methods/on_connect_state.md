# Strim Keadaan Sambungan

> Strim async langsung bagi perubahan keadaan sambungan terminal.

**Maklumat API:**

* **Low-level API:** `MT4Account.on_connect_state(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 Perkara penting sahaja

* **Apa ini.** Penjana async yang menghasilkan keadaan sambungan terminal — bendera bersambung/hidup, pelayan dan akaun, bersama cap masa.
* **Mengapa anda memerlukannya.** Untuk bertindak balas terhadap perubahan kesambungan (putus, pulih) bagi pemantauan kesihatan dan pemulihan automatik.
* **Bila digunakan.** Menyelia bot yang berjalan lama. Gerakkan ia dengan `cancellation_event`.

---

## 🎯 Tujuan

* Bendera bersambung / hidup untuk sesi terminal
* Konteks pelayan dan akaun
* Cap masa peristiwa dan sebarang mesej ralat

---

## Tandatangan kaedah

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // tinggalkan untuk sesi semasa
}
```

**Mesej payload:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // cth. "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `terminal_ids` | list[str], pilihan | Hadkan kepada id terminal tertentu; tinggalkan untuk sesi semasa. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk menghentikan strim. |

---

## ⬆️ Output — penjana async bagi `ConnectStateData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `state` | `str` | Label keadaan (cth. `"Connected"`) |
| `is_connected` | `bool` | Sesi bersambung kepada pelayan |
| `is_alive` | `bool` | Terminal masih hidup |
| `api_is_alive` | `bool` | Lapisan API masih hidup |
| `server` | `str` | Nama pelayan |
| `account` | `int` | Log masuk akaun |
| `error_message` | `str` | Teks ralat, jika ada |
| `timestamp` | `datetime` | Masa peristiwa |
| `id` | `str` | Id terminal/sesi |

---

## 🧩 Nota & Petua

* **`state` ialah rentetan**, bukan enum — bandingkan dengan label seperti `"Connected"`, atau bergantung pada boolean `is_connected` / `is_alive`.
* **Tiga bendera hayat.** `is_connected` (kepada broker), `is_alive` (terminal), `api_is_alive` (get laluan) — sesi yang sihat mempunyai ketiga-tiganya true.
* **Semak `error_message`** apabila sesuatu bendera bertukar kepada false — ia membawa sebabnya.
* **Berfungsi tanpa mengira waktu pasaran** — ia melaporkan kesihatan sesi, bukan harga.
* **Sentiasa hantar `cancellation_event`** dan `.set()` ia untuk berhenti — lihat [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Contoh Penggunaan

### 1) Pantau keadaan sambungan

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} bersambung={ev.is_connected} hidup={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) Tunggu sehingga bersambung

Sekat sehingga sesi melaporkan keadaan yang sihat (dengan tamat masa).

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) Amaran apabila terputus

Jalankan callback sebaik sahaja kesambungan terputus.

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ Perangkap

* **`state` ialah teks bebas.** Utamakan bendera boolean berbanding padanan rentetan jika boleh.
* **Tiada pembatalan = kebocoran.** Hentikan dengan `cancellation_event` yang anda `.set()`.
* **Peristiwa jarang.** Keadaan dilaporkan apabila berubah/heartbeat — jangan jangka strim yang tetap; gunakan tamat masa semasa menunggu.

---

## 🧪 Cadangan Ujian

* **Sesi sihat.** Tidak lama selepas bersambung, sesuatu peristiwa mempunyai `state == "Connected"` dengan ketiga-tiga bendera hayat true.
* **`wait_connected`.** Memulangkan True pada sesi demo langsung dalam tempoh tamat masa.
* **Henti bersih.** `cancellation_event.set()` menamatkan gelung tanpa meninggalkan task.

---

## 📚 Lihat juga

* [Strim Peristiwa Dagangan](on_trade.md)
* [Strim Keuntungan Pesanan Terbuka](on_opened_orders_profit.md)
* [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Kaedah Strim — Gambaran](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
