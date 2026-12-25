# Stream Tiket Order Terbuka

> Stream berkala berisi daftar tiket terbuka secara langsung — posisi dan order pending.

**Informasi API:**

* **API low-level:** `MT4Account.on_opened_orders_tickets(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 Intinya saja

* **Apa ini.** Detak jantung ringan: setiap `pull_interval_milliseconds` metode ini menghasilkan daftar tiket posisi terbuka dan order pending saat ini.
* **Mengapa Anda membutuhkannya.** Pemantauan murah "apa yang terbuka sekarang?" tanpa menarik detail order lengkap.
* **Kapan digunakan.** Deteksi perubahan dan keaktifan. Untuk detail lengkap, ambil [opened_orders](../2. Orders_History/opened_orders.md) saat sesuatu berubah.

---

## 🎯 Tujuan

* Daftar tiket posisi dan pending yang terpisah
* Interval sampling di sisi server
* Payload minimal untuk loop pemantauan

---

## Tanda Tangan Metode

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Pesan payload:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | Seberapa sering server mengambil sampel daftar tiket. Default 500. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk menghentikan stream. |

---

## ⬆️ Output — generator async dari `OnOpenedOrdersTicketsData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | Tiket posisi terbuka (order market) |
| `pending_order_tickets` | `list[int]` | Tiket order pending |
| `server_time` / `server_time_utc` | `datetime` | Waktu sampel (server / UTC) |

---

## 🧩 Catatan & Tips

* **Posisi dan pending dipisah di sini** — berbeda dari [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) sekali panggil, yang mengembalikan satu daftar datar.
* **Sesuaikan `pull_interval_milliseconds`.** 500 ms responsif; naikkan (mis. 2000) untuk mengurangi lalu lintas pada strategi yang lambat.
* **Ambil detail saat berubah.** Saat himpunan tiket berubah, panggil [opened_orders](../2. Orders_History/opened_orders.md) sekali — jangan stream detail lengkap.
* **Selalu berikan `cancellation_event`** dan panggil `.set()` untuk berhenti — lihat [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Detak jantung ini bekerja bahkan di pasar tertutup** (mengambil sampel status saat ini, bukan tick).

---

## 🔗 Contoh Penggunaan

### 1) Detak jantung tiket terbuka

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"posisi={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) Deteksi posisi yang dibuka / ditutup

Bandingkan sampel berurutan dan bertindak hanya saat ada perubahan.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("dibuka:", now - prev, "ditutup:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) Bereaksi saat order pending muncul

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ Kesalahan umum

* **Hanya id.** Tidak ada harga/profit di sini — ambil [opened_orders](../2. Orders_History/opened_orders.md) untuk detail.
* **Tanpa pembatalan = kebocoran.** Hentikan dengan `cancellation_event` yang Anda `.set()`.
* **Trade-off interval.** `pull_interval_milliseconds` yang terlalu kecil terlalu ramai; yang terlalu besar tertinggal — sesuaikan dengan kebutuhan Anda.

---

## 🧪 Saran Pengujian

* **Order yang sudah ada.** Dengan order terbuka, `position_tickets` cocok dengan [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) sekali panggil.
* **Deteksi perubahan.** Buka lalu tutup sebuah order dan pastikan selisihnya melaporkan sekali saat dibuka, sekali saat ditutup.
* **Penghentian bersih.** `cancellation_event.set()` mengakhiri loop tanpa membocorkan task.

---

## 📚 Lihat juga

* [Tiket Order Terbuka](../2. Orders_History/opened_orders_tickets.md)
* [Stream Profit Order Terbuka](on_opened_orders_profit.md)
* [Manajemen Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Metode Streaming — Gambaran Umum](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
