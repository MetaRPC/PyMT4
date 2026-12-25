# Riwayat Order

> Order yang sudah ditutup (historis) dalam rentang waktu, dengan paging dan mode pengurutan — log trade Anda.

**Informasi API:**

* **API low-level:** `MT4Account.orders_history(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 Intinya saja

* **Apa ini.** Daftar order yang sudah ditutup dalam jendela waktu, masing-masing dengan harga & waktu buka/tutup serta profit terealisasi.
* **Mengapa Anda membutuhkannya.** Pelaporan, analisis P/L, statistik win-rate, validasi strategi.
* **Kapan digunakan.** Setelah sesi, atau kapan pun Anda mengaudit apa yang benar-benar terjadi.

---

## 🎯 Tujuan

* Order yang sudah ditutup dalam rentang tanggal
* Harga buka/tutup, waktu buka/tutup, profit terealisasi per order
* Paginasi untuk riwayat besar (`total_count`, `next_page_token`)
* Pilih urutan pengurutan

---

## Tanda Tangan Metode

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request (bidang utama):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // awal jendela
  Timestamp input_to = 3;          // akhir jendela
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Pesan payload:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // ejaan proto (satu huruf s)
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | Urutan pengurutan; default `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, opsional | Awal jendela (UTC). |
| `to_time` | datetime, opsional | Akhir jendela (UTC). |
| `page_number` | int, opsional | Indeks halaman berbasis nol. |
| `items_per_page` | int, opsional | Ukuran halaman. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Atur untuk membatalkan permintaan. |

---

## ⬆️ Keluaran — `OrdersHistoryData`

| Bidang | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | Order yang sudah ditutup untuk halaman ini |
| `total_count` | `int` | Total order yang cocok dengan kueri (lintas halaman) |
| `next_page_token` | `str` | Token/kursor untuk halaman berikutnya (jika paging berdasarkan token) |

Setiap `HistoryOrderInfo` (menambahkan bidang penutupan ke bentuk order terbuka):

| Bidang | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket order |
| `symbol` | `str` | Simbol |
| `order_type` | `OpenedOrderType` (`int`) | Operasi (`OO_OP_*`) |
| `lots` | `float` | Volume |
| `open_price` / `close_price` | `float` | Harga masuk / keluar |
| `stop_loss` / `take_profit` | `float` | Harga SL / TP (0 jika belum diatur) |
| `profit` | `float` | Profit terealisasi (tidak termasuk swap/komisi) |
| `swap` / `commision` | `float` | Biaya (perhatikan ejaan proto `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Waktu masuk / keluar |
| `magic_number` | `int` | Id Expert/magic |
| `comment` | `str` | Komentar order |

---

## 🧱 Enum terkait (dari proto)

### `EnumOrderHistorySortType` — masukan `sort_mode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | Menurut waktu buka, menaik |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | Menurut waktu buka, menurun |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | Menurut waktu tutup, menaik |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | Menurut waktu tutup, menurun (default) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | Menurut id ticket, menaik |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | Menurut id ticket, menurun |

> `order_type` menggunakan enum `OpenedOrderType` (`OO_OP_*`) yang sama dengan [opened_orders](opened_orders.md).

---

## 🧩 Catatan & Tips

* **Batasi jendela.** Kirim `from_time` dan `to_time`; jika dihilangkan, yang dikembalikan adalah halaman default dari seluruh riwayat.
* **`total_count` menggerakkan paging.** Ini jumlah kecocokan penuh — ulangi halaman selama `page_number * items_per_page < total_count`.
* **Hasil neto per trade** adalah `profit + swap + commision` (biaya biasanya negatif).
* **Baris saldo/kredit.** Seperti pada order terbuka, `OO_OP_BALANCE`/`OO_OP_CREDIT` dapat muncul — lewati untuk statistik trade.
* **Lebih baik [trade_stats](../1. Account_Information/trade_stats.md) untuk rasio.** Metode itu menghitung profit factor, win rate, dan drawdown untuk Anda; gunakan `orders_history` saat Anda membutuhkan baris mentah.

---

## 🔗 Contoh Penggunaan

### 1) 30 hari terakhir — tabel trade yang sudah ditutup

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} order ditutup dalam {days} hari")
    for o in hist.orders_info[:20]:
        side = "BELI" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "JUAL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  neto={net:+.2f}")
```

### 2) P/L terealisasi dan win rate untuk suatu jendela

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} trade | terealisasi {realized:+.2f} | win rate {wr:.1f}%")
    return realized
```

### 3) Telusuri riwayat yang panjang per halaman

Gunakan `total_count` + `items_per_page` untuk menelusuri setiap halaman.

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"terkumpul {len(out)} / {res.total_count} order")
    return out
```

---

## ⚠️ Jebakan

* **Biaya terpisah.** `profit` tidak mencakup `swap`/`commision` — tambahkan keduanya untuk neto yang sebenarnya.
* **Jendela diperlukan untuk hasil yang bermakna.** Tanpa `from_time`/`to_time` Anda mendapat halaman default, bukan "semuanya".
* **Batas halaman.** Berhenti saat Anda sudah mengumpulkan `total_count` (atau sebuah halaman kembali kosong) agar tidak terjadi loop tak terbatas.
* **Ejaan proto:** `commision` (satu huruf s).

---

## 🧪 Saran Pengujian

* **Jendela yang diketahui.** Pada akun demo yang punya riwayat, `len(orders_info) <= total_count` dan timestamp berada di dalam `[from_time, to_time]`.
* **Bolak-balik.** Buka lalu tutup sebuah order, lalu kueri jendela yang mencakup sekarang — ticket muncul dengan `close_time` dan `profit` terealisasi.
* **Paging.** Dengan `items_per_page` lebih kecil dari `total_count`, halaman yang digabung sama dengan himpunan penuh tanpa duplikat.

---

## 📚 Lihat juga

* [Order Terbuka](opened_orders.md)
* [Ticket Order Terbuka](opened_orders_tickets.md)
* [Statistik Trade](../1. Account_Information/trade_stats.md)

* **Kembali ke:** [Order & Riwayat — Gambaran Umum](Orders_History.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
