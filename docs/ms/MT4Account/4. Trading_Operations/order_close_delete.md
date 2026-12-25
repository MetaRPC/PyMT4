# Tutup / Padam Pesanan

> Tutup pesanan pasaran (sepenuhnya atau sebahagian) atau padam pesanan pending — satu panggilan untuk kedua-duanya.

**Maklumat API:**

* **Low-level API:** `MT4Account.order_close_delete(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 Perkara penting sahaja

* **Apa ini.** Menutup pesanan pasaran yang telah diisi (keseluruhan atau sebahagian) atau membuang pesanan pending yang menunggu — pelayan memilih tindakan yang betul mengikut jenis pesanan.
* **Mengapa anda memerlukannya.** Untuk keluar daripada posisi, mengambil keuntungan sebahagian, atau membatalkan pending.
* **Bila digunakan.** Mengambil keuntungan/kerugian, scaling out, atau pembersihan. `close` / `close_all` / `cancel_pendings` MT4Sugar membungkus kaedah ini.

---

## 🎯 Tujuan

* Tutup pesanan pasaran sepenuhnya
* Tutup sebahagian pesanan pasaran (hantar `lots`)
* Padam pesanan pending
* Ketahui tindakan yang berlaku melalui `mode`

---

## Tandatangan Kaedah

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

**Mesej request:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // volume tutup sebahagian; tinggalkan untuk penuh
  double closing_price = 3;   // harga tutup pasaran (pilihan)
  int32 slippage = 4;
}
```

**Mesej payload:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // tindakan yang berlaku
  string history_order_comment = 2;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket untuk ditutup atau dipadam. |
| `lots` | float, pilihan | Lots untuk ditutup (sebahagian); tinggalkan untuk menutup sepenuhnya. |
| `closing_price` | float, pilihan | Harga penutupan untuk pesanan pasaran. |
| `slippage` | int, pilihan | Slippage maksimum dalam points. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OrderCloseDeleteData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | Sama ada pesanan pasaran ditutup atau pending dipadam |
| `history_order_comment` | `str` | Komen sejarah/tutup yang terhasil |

---

## 🧱 Enum berkaitan (daripada proto)

### `OrderCloseDeleteMode` — medan `mode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Pesanan pasaran telah ditutup |
| `OCD_PENDING_ORDER` | 1 | Pesanan pending telah dipadam |

> Akses melalui `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 Nota & Petua

* **Satu panggilan, kedua-dua tindakan.** Anda tidak memilih tutup-vs-padam — pelayan melakukannya berdasarkan jenis pesanan dan melaporkannya dalam `mode`.
* **Tutup sebahagian.** Hantar `lots` yang lebih kecil daripada volume pesanan; bakinya kekal terbuka sebagai ticket berasingan.
* **Padam pending mengabaikan `lots`.** Untuk pesanan pending, keseluruhan pesanan dibuang.
* **Pasaran mesti dibuka** untuk menutup pesanan pasaran — hujung minggu/pasaran tertutup membangkitkan `ERR_MARKET_CLOSED` (132).
* **Keluar pukal.** Untuk menutup banyak pesanan secara pukal, gunakan `close_all` / `cancel_pendings` MT4Sugar.

---

## 🔗 Contoh Penggunaan

### 1) Tutup pesanan sepenuhnya

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "pasaran ditutup" if res.mode == 0 else "pending dipadam"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) Tutup sebahagian (scale out)

Tutup separuh posisi, dan biarkan bakinya terus berjalan.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: ditutup {half} lot, baki dibiarkan terbuka")
```

### 3) Tutup semua pada satu simbol

Tarik pesanan terbuka, kemudian tutup setiap ticket yang sepadan.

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

## ⚠️ Perangkap

* **Pasaran tertutup.** Menutup pesanan pasaran apabila sesi tertutup membangkitkan `ERR_MARKET_CLOSED` (132) — pending biasanya masih boleh dipadam.
* **Had tutup sebahagian.** `lots` mesti mematuhi volume step simbol dan mestilah ≤ volume pesanan.
* **Exception, bukan kod.** Kegagalan membangkitkan `ApiExceptionMT4`; bungkus dalam `try/except`.
* **Sudah ditutup.** Menutup ticket yang sudah tiada membangkitkan exception — tampungnya dalam gelung pembersihan.

---

## 🧪 Cadangan Ujian

* **Pergi-balik (pasaran dibuka).** [order_send](order_send.md) kemudian `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket keluar daripada [opened_orders](../2. Orders_History/opened_orders.md).
* **Padam pending.** Letakkan pesanan pending dan padamkannya → `mode == OCD_PENDING_ORDER`.
* **Sebahagian.** Tutup sebahagian posisi 0.02 dan tegaskan baki 0.01 kekal terbuka.

---

## 📚 Lihat juga

* [Hantar Pesanan](order_send.md)
* [Ubah Suai Pesanan](order_modify.md)
* [Tutup Dengan Pesanan Bertentangan](order_close_by.md)

* **Kembali ke:** [Operasi Dagangan — Gambaran](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
