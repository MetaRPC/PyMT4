# Tutup / Hapus Order

> Tutup order market (seluruhnya atau sebagian) atau hapus order pending — satu panggilan untuk keduanya.

**Informasi API:**

* **API low-level:** `MT4Account.order_close_delete(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 Intinya saja

* **Apa itu.** Menutup order market yang sudah terisi (seluruhnya atau sebagian) atau menghapus order pending yang masih menunggu — server memilih tindakan yang tepat berdasarkan jenis order.
* **Mengapa perlu.** Untuk keluar dari posisi, mengambil profit sebagian, atau membatalkan pending.
* **Kapan digunakan.** Mengambil profit/kerugian, mengurangi posisi secara bertahap, atau pembersihan. `close` / `close_all` / `cancel_pendings` milik MT4Sugar membungkus metode ini.

---

## 🎯 Tujuan

* Menutup order market secara penuh
* Menutup sebagian order market (kirim `lots`)
* Menghapus order pending
* Mengetahui tindakan yang terjadi melalui `mode`

---

## Tanda Tangan Metode

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // volume penutupan sebagian; hilangkan untuk penutupan penuh
  double closing_price = 3;   // harga penutupan market (opsional)
  int32 slippage = 4;
}
```

**Pesan payload:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // tindakan yang terjadi
  string history_order_comment = 2;
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket yang akan ditutup atau dihapus. |
| `lots` | float, opsional | Lot yang ditutup (sebagian); hilangkan untuk menutup seluruhnya. |
| `closing_price` | float, opsional | Harga penutupan untuk order market. |
| `slippage` | int, opsional | Slippage maksimum dalam poin. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Keluaran — `OrderCloseDeleteData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | Apakah order market ditutup atau pending dihapus |
| `history_order_comment` | `str` | Komentar riwayat/penutupan yang dihasilkan |

---

## 🧱 Enum terkait (dari proto)

### `OrderCloseDeleteMode` — field `mode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Order market ditutup |
| `OCD_PENDING_ORDER` | 1 | Order pending dihapus |

> Akses melalui `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 Catatan & Tips

* **Satu panggilan, kedua tindakan.** Anda tidak memilih tutup-atau-hapus — server melakukannya berdasarkan jenis order dan melaporkannya di `mode`.
* **Penutupan sebagian.** Kirim `lots` yang lebih kecil dari volume order; sisanya tetap terbuka sebagai ticket terpisah.
* **Penghapusan pending mengabaikan `lots`.** Untuk order pending, seluruh order dihapus.
* **Pasar harus terbuka** untuk menutup order market — pasar akhir pekan/tertutup melempar `ERR_MARKET_CLOSED` (132).
* **Keluar massal.** Untuk menutup banyak order, gunakan `close_all` / `cancel_pendings` milik MT4Sugar daripada mengulang metode ini secara manual.

---

## 🔗 Contoh Penggunaan

### 1) Tutup order secara penuh

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "market ditutup" if res.mode == 0 else "pending dihapus"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) Penutupan sebagian (kurangi posisi)

Tutup setengah posisi, biarkan sisanya tetap berjalan.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: ditutup {half} lot, sisanya dibiarkan terbuka")
```

### 3) Tutup semua order pada suatu simbol

Ambil order terbuka, lalu tutup setiap ticket yang cocok.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"ditutup #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} gagal: {e}")
```

---

## ⚠️ Kesalahan umum

* **Pasar tertutup.** Menutup order market saat sesi tertutup melempar `ERR_MARKET_CLOSED` (132) — pending biasanya masih dapat dihapus.
* **Batas penutupan sebagian.** `lots` harus mematuhi langkah volume simbol dan ≤ volume order.
* **Exception, bukan kode.** Kegagalan melempar `ApiExceptionMT4`; bungkus dengan `try/except`.
* **Sudah ditutup.** Menutup ticket yang sudah tidak ada akan melempar — toleransi kondisi ini di loop pembersihan.

---

## 🧪 Saran Pengujian

* **Alur buka-tutup (pasar terbuka).** [order_send](order_send.md) lalu `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket keluar dari [opened_orders](../2. Orders_History/opened_orders.md).
* **Hapus pending.** Tempatkan order pending lalu hapus → `mode == OCD_PENDING_ORDER`.
* **Sebagian.** Tutup sebagian posisi 0.02 dan pastikan sisa 0.01 tetap terbuka.

---

## 📚 Lihat juga

* [Kirim Order](order_send.md)
* [Ubah Order](order_modify.md)
* [Tutup dengan Order Lawan](order_close_by.md)

* **Kembali ke:** [Operasi Trading — Gambaran Umum](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
