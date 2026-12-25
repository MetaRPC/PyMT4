# Kirim Order

> Kirim order market atau pending — titik masuk low-level untuk membuka trade.

**Informasi API:**

* **API low-level:** `MT4Account.order_send(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 Intinya saja

* **Apa itu.** Membuka order market atau menempatkan order pending, dengan SL/TP, komentar, dan magic opsional.
* **Mengapa perlu.** Kontrol penuh atas setiap field order di tingkat paling rendah.
* **Kapan digunakan.** Saat Anda membutuhkan kontrol langsung. Untuk SL/TP berbasis pip, normalisasi, dan penentuan ukuran berdasarkan risiko, lebih baik memakai MT4Sugar (`buy_market`, `buy_limit`, …) yang membungkus metode ini.

---

## 🎯 Tujuan

* Membuka order market (BUY / SELL)
* Menempatkan order pending (LIMIT / STOP)
* Melampirkan SL / TP, komentar, dan magic number
* Menetapkan slippage dan kedaluwarsa order pending

---

## Tanda Tangan Metode

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**Pesan payload:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 Masukan

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol. |
| `operation_type` | `OrderSendOperationType` | Buy/sell, market atau pending (lihat enum). |
| `volume` | `float` | Lot. |
| `price` | float, opsional | Harga masuk — **wajib untuk order pending**; untuk order market dapat dihilangkan. |
| `slippage` | int, opsional | Slippage maksimum dalam poin (order market). |
| `stoploss` | float, opsional | Harga stop-loss (0 / hilangkan jika tidak ada). |
| `takeprofit` | float, opsional | Harga take-profit (0 / hilangkan jika tidak ada). |
| `comment` | str, opsional | Komentar order. |
| `magic_number` | int, opsional | ID expert/magic untuk menandai order. |
| `expiration` | datetime, opsional | Kedaluwarsa untuk order pending. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Keluaran — `OrderSendData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket order baru |
| `volume` | `float` | Volume yang terisi/ditempatkan |
| `price` | `float` | Harga fill (market) atau harga pending |
| `open_time` / `open_time_utc` | `datetime` | Waktu buka/penempatan (server / UTC) |

> Jika gagal, panggilan melempar `ApiExceptionMT4` — periksa `e.error.mql_error_int_code` / `e.error.mql_error_description` (lihat [Referensi Kode Hasil](../../All_Guides/RETURN_CODES_REFERENCE.md)).

---

## 🧱 Enum terkait (dari proto)

### `OrderSendOperationType` — masukan `operation_type`

| Konstanta | Nilai | Arti |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | Buy market |
| `OC_OP_SELL` | 1 | Sell market |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending, di bawah harga) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending, di atas harga) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending, di atas harga) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending, di bawah harga) |

> Akses melalui `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 Catatan & Tips

* **Market vs pending.** `OC_OP_BUY`/`OC_OP_SELL` terisi segera (harga opsional); varian `*LIMIT`/`*STOP` bersifat pending dan **wajib** menyertakan `price`.
* **Harga SL/TP absolut.** `stoploss`/`takeprofit` adalah harga, bukan jarak pip. Patuhi `TradeStopsLevel` simbol ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) atau Anda akan mendapat `ERR_INVALID_STOPS` (130).
* **Normalisasi dulu.** Bulatkan `volume` ke `VolumeStep` dan harga ke `Digits`; MT4Sugar melakukan ini secara otomatis.
* **Tandai dengan `magic_number`.** Dengan cara ini Anda kemudian mengenali order "milik saya" di [opened_orders](../2. Orders_History/opened_orders.md).
* **Mengembalikan ticket** jika berhasil — tidak ada `returned_code` numerik (itu milik MT5); kesalahan berupa exception.

---

## 🔗 Contoh Penggunaan

> ⚠️ Contoh ini menempatkan **order sungguhan pada akun (demo) yang terhubung**. Gunakan 0.01 lot lalu bersihkan.

### 1) Buka BUY market

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"dibuka #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL market dengan SL/TP, komentar, dan magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 20 pip di atas untuk posisi short
    tp = round(q.bid - 0.0030, 5)   # 30 pip di bawah
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="jual demo", magic_number=777,
    )
    print(f"dibuka #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) Tempatkan BUY LIMIT di bawah pasar

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 30 pip di bawah ask saat ini
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"ditempatkan BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) Pengiriman andal dengan penanganan kesalahan

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("dana tidak cukup")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP terlalu dekat dengan harga")
        else:
            print(f"ditolak: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ Kesalahan umum

* **Order pending membutuhkan `price`.** Menghilangkannya pada order `*LIMIT`/`*STOP` akan gagal.
* **SL/TP adalah harga.** Dan harus mematuhi `TradeStopsLevel` — stop yang terlalu dekat melempar `ERR_INVALID_STOPS` (130).
* **Volume/harga yang belum dinormalisasi.** Nilai yang tidak sesuai step/digits broker ditolak (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **Penolakan berupa exception**, bukan kode hasil — selalu bungkus panggilan trading dengan `try/except ApiExceptionMT4`.
* **Bersihkan demo.** Tutup apa yang Anda buka dengan [order_close_delete](order_close_delete.md).

---

## 🧪 Saran Pengujian

* **Alur normal (demo).** BUY market 0.01 mengembalikan `ticket` positif; ticket itu muncul di [opened_orders](../2. Orders_History/opened_orders.md).
* **Alur buka-tutup.** Buka lalu [order_close_delete](order_close_delete.md) ticket tersebut; ticket keluar dari `opened_orders`.
* **Alur gagal.** Kirim volume yang terlalu besar dan pastikan `ApiExceptionMT4` muncul dengan `mql_error_int_code` yang masuk akal.

---

## 📚 Lihat juga

* [Ubah Order](order_modify.md)
* [Tutup / Hapus Order](order_close_delete.md)
* [Tutup dengan Order Lawan](order_close_by.md)
* [Order Terbuka](../2. Orders_History/opened_orders.md)

* **Kembali ke:** [Operasi Trading — Gambaran Umum](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
