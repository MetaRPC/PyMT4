# Ticket Order Terbuka

> Hanya nomor ticket order yang saat ini terbuka — cara termurah untuk polling "apa yang terbuka sekarang".

**Informasi API:**

* **API low-level:** `MT4Account.opened_orders_tickets(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 Intinya saja

* **Apa ini.** Daftar datar nomor ticket yang terbuka — tanpa harga, tanpa profit, hanya id.
* **Mengapa Anda membutuhkannya.** Payload minimal untuk pemeriksaan frekuensi tinggi "apakah ada yang terbuka / apakah berubah?".
* **Kapan digunakan.** Loop polling. Saat Anda membutuhkan detail sebenarnya, panggil [opened_orders](opened_orders.md).

---

## 🎯 Tujuan

* Payload minimal — hanya id ticket
* Murah dipanggil dalam loop ketat
* Pasangkan dengan [opened_orders](opened_orders.md) untuk mengambil detail hanya saat sesuatu berubah

---

## Tanda Tangan Metode

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Pesan payload:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // ticket order terbuka (market + pending)
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Atur untuk membatalkan permintaan. |

---

## ⬆️ Keluaran — `OpenedOrdersTicketsData`

| Bidang | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `tickets` | `list[int]` | Nomor ticket semua order terbuka (market + pending) |

---

## 🧩 Catatan & Tips

* **Satu daftar datar.** Berbeda dari streaming [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (yang memisahkan posisi dari pending), ini mengembalikan satu daftar `tickets` yang mencakup keduanya.
* **Operasi himpunan membantu.** Ubah ke `set` untuk membandingkan dengan polling sebelumnya dan melihat apa yang terbuka atau tertutup.
* **Ambil detail hanya saat berubah.** Polling ini; ketika himpunan berubah, panggil [opened_orders](opened_orders.md) sekali untuk mendapatkan detail baru — jauh lebih murah daripada menarik detail lengkap setiap tick.

---

## 🔗 Contoh Penggunaan

### 1) Apakah ada yang terbuka?

Pemeriksaan keaktifan/eksposur satu baris.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) Deteksi terbuka / tertutup di antara polling

Bandingkan dua cuplikan agar hanya merespons saat himpunan order terbuka berubah.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("terbuka:", sorted(opened))
        if closed:
            print("tertutup:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) Polling murah, ambil detail saat berubah

Hanya tarik detail order lengkap ketika himpunan ticket benar-benar berubah.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # satu panggilan detail, hanya saat dibutuhkan
        print(f"{len(details.order_infos)} order terbuka sekarang")
        return now, details
    return now, None
```

---

## ⚠️ Jebakan

* **Hanya id.** Tidak ada harga, SL/TP, atau profit di sini — jangan membuat keputusan risiko hanya dari panggilan ini.
* **Market + pending tercampur.** Daftar tidak memberi tahu ticket mana yang terisi vs masih menunggu; gunakan [opened_orders](opened_orders.md) untuk itu.
* **Kosong saat tidak ada posisi terbuka.** Tidak ada order terbuka → daftar `tickets` kosong.

---

## 🧪 Saran Pengujian

* **Akun tanpa posisi terbuka.** `tickets` kosong.
* **Setelah membuka order.** Ticket baru muncul di `tickets` dan cocok dengan ticket yang dikembalikan oleh [order_send](../4. Trading_Operations/order_send.md).
* **Logika selisih.** Buka lalu tutup sebuah order di dua polling dan pastikan pendeteksi perubahan melaporkannya sekali sebagai terbuka, sekali sebagai tertutup.

---

## 📚 Lihat juga

* [Order Terbuka](opened_orders.md)
* [Riwayat Order](orders_history.md)
* [Ticket Order Terbuka (stream)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **Kembali ke:** [Order & Riwayat — Gambaran Umum](Orders_History.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
