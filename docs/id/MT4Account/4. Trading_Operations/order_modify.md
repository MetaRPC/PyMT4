# Ubah Order

> Ubah SL, TP, harga pending, atau kedaluwarsa order yang sudah ada.

**Informasi API:**

* **API low-level:** `MT4Account.order_modify(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 Intinya saja

* **Apa itu.** Memperbarui SL/TP (dan, untuk order pending, harga masuk / kedaluwarsa) pada order yang sudah ada.
* **Mengapa perlu.** Untuk mengelola order live tanpa menutupnya — trailing stop, breakeven, penetapan ulang harga pending.
* **Kapan digunakan.** Setiap kali Anda menyesuaikan perlindungan atau harga pending. `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` milik MT4Sugar membungkus metode ini.

---

## 🎯 Tujuan

* Mengubah SL / TP pada order live
* Menetapkan ulang harga order pending
* Memperbarui kedaluwarsa order pending

---

## Tanda Tangan Metode

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // harga order pending
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Pesan payload:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket yang akan diubah. |
| `new_price` | float, opsional | Harga baru order pending (diabaikan untuk order market yang sudah terisi). |
| `new_stop_loss` | float, opsional | Harga SL baru. |
| `new_take_profit` | float, opsional | Harga TP baru. |
| `new_expiration` | datetime, opsional | Kedaluwarsa baru (order pending). |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Keluaran — `OrderModifyData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True jika perubahan diterapkan |

> Jika gagal, panggilan melempar `ApiExceptionMT4` — misalnya `ERR_INVALID_STOPS` (130) saat SL/TP terlalu dekat, atau `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) saat tidak ada yang berubah atau order terlalu dekat dengan pasar.

---

## 🧩 Catatan & Tips

* **Harga, bukan pip.** `new_stop_loss` / `new_take_profit` adalah harga absolut — konversikan dari pip sendiri (atau gunakan `modify_sl_tp_by_pips` milik MT4Sugar).
* **Kirim hanya yang berubah.** Berikan hanya field yang ingin Anda perbarui; biarkan sisanya `None`.
* **Patuhi level stop.** SL/TP baru harus berjarak setidaknya `TradeStopsLevel` poin dari harga ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **Pending vs market.** `new_price`/`new_expiration` hanya berlaku untuk order pending; untuk order market yang sudah terisi, ubah SL/TP.
* **Panggilan tanpa perubahan adalah kesalahan pada sebagian broker.** Mengirim nilai yang tidak berubah dapat melempar exception, bukan berhasil diam-diam — panggil hanya saat sesuatu benar-benar berubah.

---

## 🔗 Contoh Penggunaan

### 1) Tetapkan SL dan TP pada sebuah order

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("diubah" if res.order_was_modified else "tidak ada perubahan")
    return res.order_was_modified
```

### 2) Trailing stop (hanya memindahkan SL)

Naikkan stop pada posisi long saat harga bergerak maju — satu langkah trailing.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # untuk BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) Tetapkan ulang harga order pending

Pindahkan BUY LIMIT yang masih menunggu ke level baru.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ Kesalahan umum

* **Harga absolut.** SL/TP/harga adalah harga, bukan jarak — hitung sebelum memanggil.
* **Stop terlalu dekat.** Melanggar `TradeStopsLevel` melempar `ERR_INVALID_STOPS` (130).
* **Panggilan tanpa perubahan.** Mengirim ulang nilai yang sama dapat melempar (`ERR_TRADE_MODIFY_DENIED` 145 / tidak ada hasil) — lindungi kode Anda dari kondisi ini.
* **Exception, bukan kode.** Kegagalan melempar `ApiExceptionMT4`; bungkus dengan `try/except`.

---

## 🧪 Saran Pengujian

* **Alur normal (pasar terbuka).** Mengubah SL/TP order terbuka mengembalikan `order_was_modified == True` dan nilai baru tampil di [opened_orders](../2. Orders_History/opened_orders.md).
* **SL terlalu dekat.** Stop di dalam `TradeStopsLevel` melempar `ERR_INVALID_STOPS` (130).
* **Tanpa perubahan.** Menerapkan ulang SL/TP yang sama mengembalikan False atau melempar — pastikan kode Anda menoleransi keduanya.

---

## 📚 Lihat juga

* [Kirim Order](order_send.md)
* [Tutup / Hapus Order](order_close_delete.md)
* [Order Terbuka](../2. Orders_History/opened_orders.md)

* **Kembali ke:** [Operasi Trading — Gambaran Umum](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
