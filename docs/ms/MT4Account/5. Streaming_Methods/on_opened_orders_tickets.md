# Strim Tiket Pesanan Terbuka

> Strim berkala bagi senarai tiket terbuka langsung — kedudukan dan pesanan pending.

**Maklumat API:**

* **Low-level API:** `MT4Account.on_opened_orders_tickets(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 Perkara penting sahaja

* **Apa ini.** Heartbeat yang ringan: setiap `pull_interval_milliseconds` ia menghasilkan senarai semasa tiket kedudukan terbuka dan pesanan pending.
* **Mengapa anda memerlukannya.** Pemantauan murah "apa yang terbuka sekarang?" tanpa menarik butiran pesanan penuh.
* **Bila digunakan.** Pengesanan perubahan dan hayat. Untuk butiran penuh, ambil [opened_orders](../2. Orders_History/opened_orders.md) apabila sesuatu berubah.

---

## 🎯 Tujuan

* Senarai tiket kedudukan dan pending yang berasingan
* Selang pensampelan di sisi pelayan
* Payload minimum untuk gelung pemantauan

---

## Tandatangan kaedah

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Mesej payload:**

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

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | Kekerapan pelayan mensampel senarai tiket. Lalai 500. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk menghentikan strim. |

---

## ⬆️ Output — penjana async bagi `OnOpenedOrdersTicketsData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | Tiket kedudukan terbuka (pesanan pasaran) |
| `pending_order_tickets` | `list[int]` | Tiket pesanan pending |
| `server_time` / `server_time_utc` | `datetime` | Masa sampel (pelayan / UTC) |

---

## 🧩 Nota & Petua

* **Kedudukan dan pending dipecahkan di sini** — berbeza daripada [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) sekali jalan, yang memulangkan satu senarai rata.
* **Laraskan `pull_interval_milliseconds`.** 500 ms responsif; naikkan (cth. 2000) untuk mengurangkan kekerapan bagi strategi yang perlahan.
* **Ambil butiran apabila berubah.** Apabila set tiket berubah, panggil [opened_orders](../2. Orders_History/opened_orders.md) sekali — jangan strim butiran penuh.
* **Sentiasa hantar `cancellation_event`** dan `.set()` ia untuk berhenti — lihat [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **Heartbeat ini berfungsi walaupun pada pasaran tertutup** (ia mensampel keadaan semasa, bukan tick).

---

## 🔗 Contoh Penggunaan

### 1) Heartbeat tiket terbuka

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"positions={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) Kesan kedudukan yang dibuka / ditutup

Bandingkan sampel berturut-turut dan bertindak hanya apabila berubah.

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

### 3) Bertindak apabila pesanan pending muncul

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

## ⚠️ Perangkap

* **Id sahaja.** Tiada harga/keuntungan di sini — ambil [opened_orders](../2. Orders_History/opened_orders.md) untuk butiran.
* **Tiada pembatalan = kebocoran.** Hentikan dengan `cancellation_event` yang anda `.set()`.
* **Pertukaran selang.** `pull_interval_milliseconds` yang terlalu kecil terlalu kerap; yang terlalu besar lambat — laraskan mengikut keperluan anda.

---

## 🧪 Cadangan Ujian

* **Pesanan sedia ada.** Dengan pesanan terbuka, `position_tickets` sepadan dengan [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) sekali jalan.
* **Pengesanan perubahan.** Buka kemudian tutup pesanan dan tegaskan bahawa perbezaan melaporkannya sekali dibuka, sekali ditutup.
* **Henti bersih.** `cancellation_event.set()` menamatkan gelung tanpa meninggalkan task.

---

## 📚 Lihat juga

* [Tiket Pesanan Terbuka](../2. Orders_History/opened_orders_tickets.md)
* [Strim Keuntungan Pesanan Terbuka](on_opened_orders_profit.md)
* [Pengurusan Stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **Kembali ke:** [Kaedah Strim — Gambaran](Streaming_Methods.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
