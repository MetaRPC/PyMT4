# Tutup Dengan Pesanan Bertentangan

> Tutup pesanan dengan pesanan bertentangan pada simbol yang sama — netkan hedge dalam satu operasi.

**Maklumat API:**

* **Low-level API:** `MT4Account.order_close_by(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 Perkara penting sahaja

* **Apa ini.** Menutup satu pesanan menggunakan pesanan arah bertentangan pada simbol yang sama, dan menetralkan kedua-duanya antara satu sama lain.
* **Mengapa anda memerlukannya.** Untuk merungkai hedge (satu beli dan satu jual pada simbol yang sama) dalam satu operasi.
* **Bila digunakan.** Apabila anda memegang pesanan bertentangan pada satu simbol dan mahu menetralkannya.

---

## 🎯 Tujuan

* Close-by antara dua ticket bertentangan
* Netkan hedge dalam satu panggilan
* Dapatkan harga tutup / keuntungan yang terhasil

---

## Tandatangan Kaedah

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej request:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Mesej payload:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `ticket_to_close` | `int` | Ticket yang akan ditutup. |
| `opposite_ticket_closing_by` | `int` | Ticket arah bertentangan yang digunakan untuk menutupnya. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OrderCloseByData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `close_price` | `float` | Harga apabila close-by diselesaikan |
| `profit` | `float` | Keuntungan terealisasi daripada operasi |
| `close_time` / `close_time_utc` | `datetime` | Masa tutup (pelayan / UTC) |

---

## 🧩 Nota & Petua

* **Kedua-dua kaki mesti bertentangan dan simbol yang sama.** Satu BUY dan satu SELL pada instrumen yang sama; close-by menetralkannya.
* **Susunan ticket penting.** `ticket_to_close` ialah yang ditutup; `opposite_ticket_closing_by` ialah pesanan balas.
* **Sokongan broker berbeza-beza.** Tidak semua broker membenarkan close-by (dan hedging mesti dibenarkan); persediaan yang tidak disokong membangkitkan `ApiExceptionMT4`.
* **Alternatif:** tutup setiap kaki secara berasingan dengan [order_close_delete](order_close_delete.md) jika close-by tidak tersedia.
* **Pasaran mesti dibuka** — sesi tertutup membangkitkan `ERR_MARKET_CLOSED` (132).

---

## 🔗 Contoh Penggunaan

### 1) Tutup satu pesanan dengan pesanan lain

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"ditutup #{ticket} oleh #{opposite}: profit={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) Netkan hedge pada satu simbol

Cari beli dan jual pada simbol yang sama dan tutup kedua-duanya antara satu sama lain.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"dinetralkan {symbol}: profit={res.profit:+.2f}")
        return res
    print(f"tiada pasangan bertentangan pada {symbol}")
```

---

## ⚠️ Perangkap

* **Mesti pasangan bertentangan yang sebenar.** Simbol yang sama, arah bertentangan — jika tidak, panggilan ditolak.
* **Hedging mungkin dinyahdayakan.** Broker yang melarang hedging (atau close-by) membangkitkan `ApiExceptionMT4`; kembali kepada [order_close_delete](order_close_delete.md).
* **Pasaran tertutup.** Membangkitkan `ERR_MARKET_CLOSED` (132) pada sesi tertutup.
* **Exception, bukan kod.** Bungkus dalam `try/except`.

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (pasaran dibuka, hedging dibenarkan).** Buka BUY dan SELL 0.01 pada satu simbol, kemudian `order_close_by` → kedua-duanya keluar daripada [opened_orders](../2. Orders_History/opened_orders.md).
* **Tidak disokong.** Pada broker tanpa hedging, tegaskan bahawa panggilan membangkitkan exception.
* **Medan hasil.** `close_price` dan `close_time` diisi apabila berjaya.

---

## 📚 Lihat juga

* [Hantar Pesanan](order_send.md)
* [Tutup / Padam Pesanan](order_close_delete.md)
* [Ubah Suai Pesanan](order_modify.md)

* **Kembali ke:** [Operasi Dagangan — Gambaran](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
