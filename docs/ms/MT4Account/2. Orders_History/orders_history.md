# Sejarah Pesanan

> Pesanan tertutup (sejarah) dalam julat masa, dengan paging dan mod isihan — log dagangan anda.

**Maklumat API:**

* **API low-level:** `MT4Account.orders_history(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 Perkara penting sahaja

* **Apa ini.** Senarai pesanan tertutup dalam tetingkap masa, setiap satu dengan harga dan masa buka/tutup serta keuntungan direalisasi.
* **Mengapa anda memerlukannya.** Pelaporan, analisis P/L, statistik kadar kemenangan, pengesahan strategi.
* **Bila digunakan.** Selepas sesi, atau bila-bila masa anda mengaudit apa yang sebenarnya berlaku.

---

## 🎯 Tujuan

* Pesanan tertutup dalam julat tarikh
* Harga buka/tutup, masa buka/tutup, keuntungan direalisasi setiap pesanan
* Penomboran halaman untuk sejarah yang besar (`total_count`, `next_page_token`)
* Pilih susunan isihan

---

## Tandatangan Kaedah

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

**Mesej permintaan (medan utama):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // permulaan tetingkap
  Timestamp input_to = 3;          // akhir tetingkap
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Mesej payload:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // ejaan proto (satu s)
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

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | Susunan isihan; lalai `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, pilihan | Permulaan tetingkap (UTC). |
| `to_time` | datetime, pilihan | Akhir tetingkap (UTC). |
| `page_number` | int, pilihan | Indeks halaman berasaskan sifar. |
| `items_per_page` | int, pilihan | Saiz halaman. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OrdersHistoryData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | Pesanan tertutup untuk halaman ini |
| `total_count` | `int` | Jumlah pesanan yang sepadan dengan pertanyaan (merentas halaman) |
| `next_page_token` | `str` | Token/kursor untuk halaman seterusnya (jika paging mengikut token) |

Setiap `HistoryOrderInfo` (menambah medan tutup kepada bentuk pesanan terbuka):

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `ticket` | `int` | Tiket pesanan |
| `symbol` | `str` | Simbol |
| `order_type` | `OpenedOrderType` (`int`) | Operasi (`OO_OP_*`) |
| `lots` | `float` | Volum |
| `open_price` / `close_price` | `float` | Harga masuk / keluar |
| `stop_loss` / `take_profit` | `float` | Harga SL / TP (0 jika tidak ditetapkan) |
| `profit` | `float` | Keuntungan direalisasi (tidak termasuk swap/komisen) |
| `swap` / `commision` | `float` | Kos (perhatikan ejaan proto `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Masa masuk / keluar |
| `magic_number` | `int` | Id Expert/magic |
| `comment` | `str` | Komen pesanan |

---

## 🧱 Enum berkaitan (daripada proto)

### `EnumOrderHistorySortType` — input `sort_mode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | Mengikut masa buka, menaik |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | Mengikut masa buka, menurun |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | Mengikut masa tutup, menaik |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | Mengikut masa tutup, menurun (lalai) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | Mengikut id tiket, menaik |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | Mengikut id tiket, menurun |

> `order_type` menggunakan enum `OpenedOrderType` (`OO_OP_*`) yang sama seperti [opened_orders](opened_orders.md).

---

## 🧩 Nota & Petua

* **Hadkan tetingkap.** Hantar kedua-dua `from_time` dan `to_time`; jika ditinggalkan, halaman lalai bagi semua sejarah dipulangkan.
* **`total_count` memacu paging.** Ia ialah jumlah padanan penuh — gelung halaman selagi `page_number * items_per_page < total_count`.
* **Hasil bersih setiap dagangan** ialah `profit + swap + commision` (kos biasanya negatif).
* **Baris baki/kredit.** Seperti pesanan terbuka, `OO_OP_BALANCE`/`OO_OP_CREDIT` boleh muncul — langkau untuk statistik dagangan.
* **Utamakan [trade_stats](../1. Account_Information/trade_stats.md) untuk nisbah.** Ia mengira profit factor, kadar kemenangan, drawdown untuk anda; gunakan `orders_history` apabila anda memerlukan baris mentah.

---

## 🔗 Contoh Penggunaan

### 1) 30 hari terakhir — jadual dagangan tertutup

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} pesanan tertutup dalam {days}h")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  bersih={net:+.2f}")
```

### 2) P/L direalisasi dan kadar kemenangan untuk satu tetingkap

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} dagangan | direalisasi {realized:+.2f} | kadar kemenangan {wr:.1f}%")
    return realized
```

### 3) Halaman demi halaman melalui sejarah yang panjang

Gunakan `total_count` + `items_per_page` untuk merentasi setiap halaman.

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
    print(f"dikumpul {len(out)} / {res.total_count} pesanan")
    return out
```

---

## ⚠️ Perangkap

* **Kos adalah berasingan.** `profit` tidak termasuk `swap`/`commision` — tambahkannya untuk bersih yang sebenar.
* **Tetingkap diperlukan untuk hasil yang bermakna.** Tanpa `from_time`/`to_time` anda mendapat halaman lalai, bukan "semuanya".
* **Had halaman.** Berhenti apabila anda telah mengumpul `total_count` (atau halaman kembali kosong) untuk mengelakkan gelung tak terhingga.
* **Ejaan proto:** `commision` (satu s).

---

## 🧪 Cadangan Ujian

* **Tetingkap diketahui.** Pada akaun demo dengan sejarah, `len(orders_info) <= total_count` dan cap masa jatuh dalam `[from_time, to_time]`.
* **Pusingan lengkap.** Buka kemudian tutup pesanan, kemudian tanya tetingkap yang merangkumi sekarang — tiket muncul dengan `close_time` dan `profit` direalisasi.
* **Paging.** Dengan `items_per_page` lebih kecil daripada `total_count`, halaman yang digabung sama dengan set penuh tanpa pendua.

---

## 📚 Lihat juga

* [Pesanan Terbuka](opened_orders.md)
* [Tiket Pesanan Terbuka](opened_orders_tickets.md)
* [Statistik Dagangan](../1. Account_Information/trade_stats.md)

* **Kembali ke:** [Pesanan & Sejarah — Gambaran Keseluruhan](Orders_History.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
