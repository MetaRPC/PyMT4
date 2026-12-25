# Tiket Pesanan Terbuka

> Hanya nombor tiket pesanan yang sedang terbuka — cara paling murah untuk meninjau "apa yang terbuka sekarang".

**Maklumat API:**

* **API low-level:** `MT4Account.opened_orders_tickets(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 Perkara penting sahaja

* **Apa ini.** Senarai rata nombor tiket terbuka — tiada harga, tiada keuntungan, hanya id.
* **Mengapa anda memerlukannya.** Payload minimum untuk semakan frekuensi tinggi "ada apa-apa yang terbuka / adakah ia berubah?".
* **Bila digunakan.** Gelung polling. Apabila anda memerlukan butiran sebenar, panggil [opened_orders](opened_orders.md).

---

## 🎯 Tujuan

* Payload minimum — id tiket sahaja
* Murah untuk dipanggil dalam gelung ketat
* Pasangkan dengan [opened_orders](opened_orders.md) untuk mendapatkan butiran hanya apabila sesuatu berubah

---

## Tandatangan Kaedah

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Mesej payload:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // tiket pesanan terbuka (pasaran + pending)
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OpenedOrdersTicketsData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `tickets` | `list[int]` | Nombor tiket semua pesanan terbuka (pasaran + pending) |

---

## 🧩 Nota & Petua

* **Satu senarai rata.** Tidak seperti strim [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (yang memisahkan kedudukan daripada pending), ini memulangkan satu senarai `tickets` yang merangkumi kedua-duanya.
* **Matematik set membantu anda.** Tukar kepada `set` untuk membandingkan dengan tinjauan sebelumnya dan mengesan apa yang dibuka atau ditutup.
* **Dapatkan butiran hanya apabila berubah.** Tinjau ini; apabila set berubah, panggil [opened_orders](opened_orders.md) sekali untuk mendapatkan butiran baharu — jauh lebih murah daripada menarik butiran penuh pada setiap tick.

---

## 🔗 Contoh Penggunaan

### 1) Ada apa-apa yang terbuka?

Semakan liveness/pendedahan satu baris.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) Kesan yang dibuka / ditutup antara tinjauan

Bandingkan dua petikan untuk bertindak hanya apabila set pesanan terbuka berubah.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("dibuka:", sorted(opened))
        if closed:
            print("ditutup:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) Tinjau dengan murah, dapatkan butiran apabila berubah

Tarik butiran pesanan penuh hanya apabila set tiket benar-benar berubah.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # satu panggilan terperinci, hanya apabila diperlukan
        print(f"{len(details.order_infos)} pesanan terbuka sekarang")
        return now, details
    return now, None
```

---

## ⚠️ Perangkap

* **Id sahaja.** Tiada harga, SL/TP atau keuntungan di sini — jangan cuba membuat keputusan risiko daripada panggilan ini sahaja.
* **Pasaran + pending bercampur.** Senarai tidak memberitahu tiket mana yang telah diisi berbanding yang menunggu; gunakan [opened_orders](opened_orders.md) untuk itu.
* **Kosong apabila rata.** Tiada pesanan terbuka → senarai `tickets` kosong.

---

## 🧪 Cadangan Ujian

* **Akaun rata.** `tickets` kosong.
* **Selepas membuka pesanan.** Tiket baharu muncul dalam `tickets` dan sepadan dengan tiket yang dipulangkan oleh [order_send](../4. Trading_Operations/order_send.md).
* **Logik perbezaan.** Buka kemudian tutup pesanan merentas dua tinjauan dan pastikan pengesan perubahan melaporkannya sekali sebagai dibuka, sekali sebagai ditutup.

---

## 📚 Lihat juga

* [Pesanan Terbuka](opened_orders.md)
* [Sejarah Pesanan](orders_history.md)
* [Tiket Pesanan Terbuka (strim)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **Kembali ke:** [Pesanan & Sejarah — Gambaran Keseluruhan](Orders_History.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
