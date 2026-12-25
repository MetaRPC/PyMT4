# Pesanan Terbuka

> Setiap pesanan yang sedang terbuka (pasaran **dan** pending) dengan butiran penuh, mengikut susunan isihan yang anda pilih.

**Maklumat API:**

* **API low-level:** `MT4Account.opened_orders(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 Perkara penting sahaja

* **Apa ini.** Senarai penuh pesanan langsung pada akaun — kedudukan pasaran dan pesanan pending yang menunggu — setiap satu dengan harga, SL/TP, keuntungan, magic dan masa.
* **Mengapa anda memerlukannya.** Untuk memeriksa, mengurus, atau menutup pendedahan semasa.
* **Bila digunakan.** Apabila anda memerlukan butiran pesanan. Jika anda hanya memerlukan nombor tiket, gunakan [opened_orders_tickets](opened_orders_tickets.md) (lebih murah).

---

## 🎯 Tujuan

* Semua pesanan pasaran dan pending yang terbuka dalam satu panggilan
* Butiran penuh setiap pesanan (harga, SL/TP, keuntungan, swap, magic)
* Pilih susunan isihan
* Tapis dalam kod anda mengikut simbol / magic / sisi

---

## Tandatangan Kaedah

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Mesej payload:**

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

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | Susunan isihan; lalai `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OpenedOrdersData`

`order_infos` — senarai `OpenedOrderInfo`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `ticket` | `int` | Tiket pesanan |
| `symbol` | `str` | Simbol |
| `order_type` | `OpenedOrderType` (`int`) | Operasi (`OO_OP_*`) |
| `lots` | `float` | Volum |
| `open_price` | `float` | Harga buka / pending |
| `stop_loss` / `take_profit` | `float` | Harga SL / TP (0 jika tidak ditetapkan) |
| `profit` | `float` | Keuntungan terapung semasa |
| `swap` / `commision` | `float` | Swap / komisen (perhatikan ejaan proto `commision`) |
| `magic_number` | `int` | Id Expert/magic |
| `comment` | `str` | Komen pesanan |
| `open_time` / `_utc` | `datetime` | Masa buka (pelayan / UTC) |
| `expiration_time` / `_utc` | `datetime` | Tamat tempoh pesanan pending |

---

## 🧱 Enum berkaitan (daripada proto)

### `EnumOpenedOrderSortType` — input `sort_mode`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | Mengikut masa buka, menaik |
| `SORT_BY_OPEN_TIME_DESC` | 1 | Mengikut masa buka, menurun |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | Mengikut id tiket, menaik |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | Mengikut id tiket, menurun |

### `OpenedOrderType` — medan `order_type`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | Beli pasaran |
| `OO_OP_SELL` | 1 | Jual pasaran |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | Rekod baki (tidak boleh didagangkan) |
| `OO_OP_CREDIT` | 7 | Rekod kredit (tidak boleh didagangkan) |

> Dalam Python, akses nilai melalui `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 Nota & Petua

* **Pasaran dan pending dalam satu senarai.** `order_type` membezakannya: `OO_OP_BUY`/`OO_OP_SELL` ialah pesanan pasaran yang telah diisi; varian `*LIMIT`/`*STOP` ialah pesanan pending yang menunggu.
* **Sisi beli berbanding sisi jual.** Sisi beli = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; nilai ganjil (1,3,5) ialah sisi jual.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** ialah rekod perakaunan, bukan pesanan yang boleh didagangkan — langkau apabila menjumlahkan pendedahan.
* **`profit` ialah terapung** dan tidak termasuk `swap`/`commision`; tambahkannya untuk kos pegangan yang sebenar.
* **Ejaan proto:** medan komisen ialah `commision` (satu s) — gunakannya seperti sedia ada.
* **Alternatif ringan:** [opened_orders_tickets](opened_orders_tickets.md) memulangkan hanya nombor tiket untuk polling pantas.

---

## 🔗 Contoh Penggunaan

### 1) Jadual pesanan terbuka

Cetak petikan yang mudah dibaca bagi semua yang sedang terbuka.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Tiket':>10} {'Simbol':<8} {'Jenis':<10} {'Lot':>6} {'Harga':>10} {'Untung':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"jumlah terapung: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) Hanya pesanan bot saya

Tapis mengikut `magic_number` untuk mengasingkan pesanan yang dibuka oleh strategi tertentu.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} pesanan, bersih {floating:+.2f}")
    return mine
```

### 3) Pendedahan bersih setiap simbol

Jumlahkan lot bertanda setiap simbol untuk melihat pendedahan arah sebenar anda (pesanan pasaran sahaja).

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
        side = "panjang" if lots > 0 else "pendek" if lots < 0 else "rata"
        print(f"{sym:<8} {lots:+.2f} lot ({side})")
    return dict(net)
```

---

## ⚠️ Perangkap

* **Pesanan pending belum mempunyai keuntungan.** Pesanan `*LIMIT`/`*STOP` belum diisi — `profit`nya ialah 0; jangan kira sebagai pendedahan.
* **Langkau baris baki/kredit.** `OO_OP_BALANCE` / `OO_OP_CREDIT` muncul di sini tetapi bukan dagangan — kecualikan daripada pengiraan lot/pendedahan.
* **SL/TP 0 bermaksud "tidak ditetapkan"**, bukan harga sifar.
* **Petikan.** Senarai mencerminkan saat panggilan; gunakan [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) untuk bertindak balas terhadap perubahan secara langsung.

---

## 🧪 Cadangan Ujian

* **Akaun rata.** `order_infos` kosong; jadual mencetak jumlah sifar tanpa ralat.
* **Dengan pesanan pasaran terbuka.** Tiket baharu muncul dengan `order_type == OO_OP_BUY`/`OO_OP_SELL` dan `open_price` yang munasabah.
* **Penapis magic.** Buka dua pesanan dengan magic berbeza dan pastikan `my_orders()` memulangkan hanya yang sepadan.

---

## 📚 Lihat juga

* [Tiket Pesanan Terbuka](opened_orders_tickets.md)
* [Sejarah Pesanan](orders_history.md)
* [Hantar Pesanan](../4. Trading_Operations/order_send.md)

* **Kembali ke:** [Pesanan & Sejarah — Gambaran Keseluruhan](Orders_History.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
