# Order Terbuka

> Setiap order yang saat ini terbuka (market **dan** pending) dengan detail lengkap, dalam urutan pengurutan yang Anda pilih.

**Informasi API:**

* **API low-level:** `MT4Account.opened_orders(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 Intinya saja

* **Apa ini.** Daftar lengkap order live di akun — posisi market dan order pending yang masih menunggu — masing-masing dengan harga, SL/TP, profit, magic, dan waktu.
* **Mengapa Anda membutuhkannya.** Untuk memeriksa, mengelola, atau menutup eksposur saat ini.
* **Kapan digunakan.** Setiap kali Anda membutuhkan detail order. Jika Anda hanya membutuhkan nomor ticket, gunakan [opened_orders_tickets](opened_orders_tickets.md) (lebih murah).

---

## 🎯 Tujuan

* Semua order market & pending yang terbuka dalam satu panggilan
* Detail lengkap per order (harga, SL/TP, profit, swap, magic)
* Pilih urutan pengurutan
* Filter di kode Anda menurut simbol / magic / sisi

---

## Tanda Tangan Metode

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Pesan payload:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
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
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | Urutan pengurutan; default `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Atur untuk membatalkan permintaan. |

---

## ⬆️ Keluaran — `OpenedOrdersData`

`order_infos` — daftar `OpenedOrderInfo`:

| Bidang | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket order |
| `symbol` | `str` | Simbol |
| `order_type` | `OpenedOrderType` (`int`) | Operasi (`OO_OP_*`) |
| `lots` | `float` | Volume |
| `open_price` | `float` | Harga buka / pending |
| `stop_loss` / `take_profit` | `float` | Harga SL / TP (0 jika belum diatur) |
| `profit` | `float` | Profit mengambang saat ini |
| `swap` / `commision` | `float` | Swap / komisi (perhatikan ejaan proto `commision`) |
| `magic_number` | `int` | Id Expert/magic |
| `comment` | `str` | Komentar order |
| `open_time` / `_utc` | `datetime` | Waktu buka (server / UTC) |
| `expiration_time` / `_utc` | `datetime` | Kedaluwarsa order pending |

---

## 🧱 Enum terkait (dari proto)

### `EnumOpenedOrderSortType` — masukan `sort_mode`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | Menurut waktu buka, menaik |
| `SORT_BY_OPEN_TIME_DESC` | 1 | Menurut waktu buka, menurun |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | Menurut id ticket, menaik |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | Menurut id ticket, menurun |

### `OpenedOrderType` — bidang `order_type`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | Beli market |
| `OO_OP_SELL` | 1 | Jual market |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | Catatan saldo (tidak dapat diperdagangkan) |
| `OO_OP_CREDIT` | 7 | Catatan kredit (tidak dapat diperdagangkan) |

> Di Python, akses nilai melalui `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 Catatan & Tips

* **Market dan pending dalam satu daftar.** `order_type` membedakannya: `OO_OP_BUY`/`OO_OP_SELL` adalah order market yang sudah terisi; varian `*LIMIT`/`*STOP` adalah order pending yang masih menunggu.
* **Sisi beli vs jual.** Sisi beli = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; nilai ganjil (1,3,5) adalah sisi jual.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** adalah catatan pembukuan, bukan order yang dapat diperdagangkan — lewati saat menjumlahkan eksposur.
* **`profit` bersifat mengambang** dan tidak mencakup `swap`/`commision`; tambahkan keduanya untuk biaya carry yang sebenarnya.
* **Ejaan proto:** bidang komisi adalah `commision` (satu huruf s) — gunakan apa adanya.
* **Alternatif ringan:** [opened_orders_tickets](opened_orders_tickets.md) hanya mengembalikan nomor ticket untuk polling cepat.

---

## 🔗 Contoh Penggunaan

### 1) Tabel order terbuka

Cetak cuplikan yang mudah dibaca dari semua yang saat ini terbuka.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BELI",   ah.OpenedOrderType.OO_OP_SELL: "JUAL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BELI LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "JUAL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BELI STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "JUAL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'Simbol':<8} {'Tipe':<10} {'Lot':>6} {'Harga':>10} {'Profit':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"total mengambang: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) Hanya order bot saya

Filter menurut `magic_number` untuk mengisolasi order yang dibuka oleh suatu strategi.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} order, neto {floating:+.2f}")
    return mine
```

### 3) Eksposur neto per simbol

Agregasikan lot bertanda per simbol untuk melihat eksposur arah yang sebenarnya (hanya order market).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "long" if lots > 0 else "short" if lots < 0 else "datar"
        print(f"{sym:<8} {lots:+.2f} lot ({side})")
    return dict(net)
```

---

## ⚠️ Jebakan

* **Order pending belum punya profit.** Order `*LIMIT`/`*STOP` belum terisi — `profit`-nya 0; jangan hitung sebagai eksposur.
* **Lewati baris saldo/kredit.** `OO_OP_BALANCE` / `OO_OP_CREDIT` muncul di sini tetapi bukan trade — kecualikan dari perhitungan lot/eksposur.
* **SL/TP bernilai 0 berarti "belum diatur"**, bukan harga nol.
* **Cuplikan.** Daftar mencerminkan saat panggilan dilakukan; gunakan [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) untuk merespons perubahan secara live.

---

## 🧪 Saran Pengujian

* **Akun tanpa posisi terbuka.** `order_infos` kosong; tabel mencetak total nol tanpa error.
* **Dengan order market terbuka.** Ticket baru muncul dengan `order_type == OO_OP_BUY`/`OO_OP_SELL` dan `open_price` yang masuk akal.
* **Filter magic.** Buka dua order dengan magic berbeda dan pastikan `my_orders()` hanya mengembalikan yang cocok.

---

## 📚 Lihat juga

* [Ticket Order Terbuka](opened_orders_tickets.md)
* [Riwayat Order](orders_history.md)
* [Kirim Order](../4. Trading_Operations/order_send.md)

* **Kembali ke:** [Order & Riwayat — Gambaran Umum](Orders_History.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
