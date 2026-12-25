# Tutup dengan Order Lawan

> Tutup sebuah order dengan order berlawanan pada simbol yang sama — netralkan hedge dalam satu operasi.

**Informasi API:**

* **API low-level:** `MT4Account.order_close_by(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 Intinya saja

* **Apa itu.** Menutup satu order memakai order berlawanan arah pada simbol yang sama, sehingga keduanya saling menetralkan.
* **Mengapa perlu.** Untuk menutup hedge (order buy dan sell pada simbol yang sama) dalam satu operasi, tanpa menutup setiap sisi secara terpisah.
* **Kapan digunakan.** Saat Anda memegang order berlawanan pada satu simbol dan ingin menetralkannya.

---

## 🎯 Tujuan

* Close-by antara dua ticket yang berlawanan
* Menetralkan hedge dalam satu panggilan
* Mendapatkan harga penutupan / profit yang dihasilkan

---

## Tanda Tangan Metode

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Pesan payload:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `ticket_to_close` | `int` | Ticket yang akan ditutup. |
| `opposite_ticket_closing_by` | `int` | Ticket berlawanan arah yang dipakai untuk menutupnya. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Keluaran — `OrderCloseByData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `close_price` | `float` | Harga saat close-by diselesaikan |
| `profit` | `float` | Profit terealisasi dari operasi ini |
| `close_time` / `close_time_utc` | `datetime` | Waktu penutupan (server / UTC) |

---

## 🧩 Catatan & Tips

* **Kedua sisi harus berlawanan dan pada simbol yang sama.** BUY dan SELL pada instrumen yang sama; close-by menetralkannya.
* **Urutan ticket penting.** `ticket_to_close` adalah ticket yang ditutup; `opposite_ticket_closing_by` adalah order lawan.
* **Dukungan broker bervariasi.** Tidak semua broker mengizinkan close-by (dan hedging harus diizinkan); konfigurasi yang tidak didukung melempar `ApiExceptionMT4`.
* **Alternatif:** tutup setiap sisi secara terpisah dengan [order_close_delete](order_close_delete.md) jika close-by tidak tersedia.
* **Pasar harus terbuka** — sesi tertutup melempar `ERR_MARKET_CLOSED` (132).

---

## 🔗 Contoh Penggunaan

### 1) Tutup satu order dengan order lain

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"ditutup #{ticket} dengan #{opposite}: profit={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) Netralkan hedge pada suatu simbol

Temukan buy dan sell pada simbol yang sama, lalu tutup keduanya dengan saling mengimbangi.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} dinetralkan: profit={res.profit:+.2f}")
        return res
    print(f"tidak ada pasangan berlawanan pada {symbol}")
```

---

## ⚠️ Kesalahan umum

* **Harus pasangan yang benar-benar berlawanan.** Simbol sama, arah berlawanan — jika tidak, panggilan ditolak.
* **Hedging mungkin dinonaktifkan.** Broker yang melarang hedging (atau close-by) melempar `ApiExceptionMT4`; gunakan [order_close_delete](order_close_delete.md) sebagai cadangan.
* **Pasar tertutup.** Melempar `ERR_MARKET_CLOSED` (132) pada sesi tertutup.
* **Exception, bukan kode.** Bungkus dengan `try/except`.

---

## 🧪 Saran Pengujian

* **Alur normal (pasar terbuka, hedging diizinkan).** Buka BUY dan SELL 0.01 pada satu simbol, lalu `order_close_by` → keduanya keluar dari [opened_orders](../2. Orders_History/opened_orders.md).
* **Tidak didukung.** Pada broker tanpa hedging, pastikan panggilan melempar dan tidak diam-diam tidak melakukan apa pun.
* **Field hasil.** `close_price` dan `close_time` terisi jika berhasil.

---

## 📚 Lihat juga

* [Kirim Order](order_send.md)
* [Tutup / Hapus Order](order_close_delete.md)
* [Ubah Order](order_modify.md)

* **Kembali ke:** [Operasi Trading — Gambaran Umum](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
