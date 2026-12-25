# Stream Status Koneksi

> Stream async langsung berisi perubahan status koneksi terminal.

**Informasi API:**

* **API low-level:** `MT4Account.on_connect_state(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 Intinya saja

* **Apa ini.** Generator async yang menghasilkan status koneksi terminal — flag terhubung/aktif, server dan akun, beserta stempel waktu.
* **Mengapa Anda membutuhkannya.** Untuk bereaksi terhadap perubahan konektivitas (putus, pulih) demi pemantauan status koneksi dan pemulihan otomatis.
* **Kapan digunakan.** Mengawasi bot yang berjalan lama. Kendalikan dengan `cancellation_event`.

---

## 🎯 Tujuan

* Flag terhubung / aktif untuk sesi terminal
* Konteks server dan akun
* Stempel waktu peristiwa dan pesan kesalahan jika ada

---

## Tanda Tangan Metode

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // hilangkan untuk sesi saat ini
}
```

**Pesan payload:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // mis. "Connected"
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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `terminal_ids` | list[str], opsional | Batasi ke id terminal tertentu; hilangkan untuk sesi saat ini. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk menghentikan stream. |

---

## ⬆️ Output — generator async dari `ConnectStateData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `state` | `str` | Label status (mis. `"Connected"`) |
| `is_connected` | `bool` | Sesi terhubung ke server |
| `is_alive` | `bool` | Terminal aktif |
| `api_is_alive` | `bool` | Lapisan API aktif |
| `server` | `str` | Nama server |
| `account` | `int` | Login akun |
| `error_message` | `str` | Teks kesalahan, jika ada |
| `timestamp` | `datetime` | Waktu peristiwa |
| `id` | `str` | Id terminal/sesi |

---

## 🧩 Catatan & Tips

* **`state` adalah string**, bukan enum — bandingkan dengan label seperti `"Connected"`, atau andalkan boolean `is_connected` / `is_alive`.
* **Tiga flag keaktifan.** `is_connected` (ke broker), `is_alive` (terminal), `api_is_alive` (gateway) — sesi normal memiliki ketiga flag bernilai true.
* **Periksa `error_message`** saat sebuah flag berubah menjadi false — field itu membawa alasannya.
* **Bekerja terlepas dari jam pasar** — yang dilaporkan adalah status koneksi sesi, bukan harga.
* **Selalu berikan `cancellation_event`** dan panggil `.set()` untuk berhenti — lihat [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 Contoh Penggunaan

### 1) Pantau status koneksi

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} terhubung={ev.is_connected} aktif={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) Tunggu sampai terhubung

Blokir sampai sesi melaporkan status normal (dengan timeout).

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

### 3) Peringatan saat terputus

Jalankan callback saat konektivitas putus.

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

## ⚠️ Kesalahan umum

* **`state` adalah teks bebas.** Utamakan flag boolean daripada pencocokan string jika memungkinkan.
* **Tanpa pembatalan = kebocoran.** Hentikan dengan `cancellation_event` yang Anda `.set()`.
* **Peristiwa jarang.** Status dilaporkan saat perubahan/detak jantung — jangan harapkan stream yang terus-menerus; gunakan timeout saat menunggu.

---

## 🧪 Saran Pengujian

* **Sesi normal.** Segera setelah terhubung, sebuah peristiwa memiliki `state == "Connected"` dengan ketiga flag keaktifan bernilai true.
* **`wait_connected`.** Mengembalikan True pada sesi demo yang aktif dalam batas timeout.
* **Penghentian bersih.** `cancellation_event.set()` mengakhiri loop tanpa membocorkan task.

---

## 📚 Lihat juga

* [Stream Peristiwa Trading](on_trade.md)
* [Stream Profit Order Terbuka](on_opened_orders_profit.md)
* [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Metode Streaming — Gambaran Umum](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
