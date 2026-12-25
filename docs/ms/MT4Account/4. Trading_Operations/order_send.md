# Hantar Pesanan

> Hantar pesanan pasaran atau pending — titik masuk low-level untuk membuka dagangan.

**Maklumat API:**

* **Low-level API:** `MT4Account.order_send(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 Perkara penting sahaja

* **Apa ini.** Membuka pesanan pasaran atau meletakkan pesanan pending, dengan SL/TP, komen dan magic pilihan.
* **Mengapa anda memerlukannya.** Kawalan penuh ke atas setiap medan pesanan pada tahap paling rendah.
* **Bila digunakan.** Apabila anda memerlukan kawalan mentah. Untuk SL/TP berasaskan pips, normalisasi dan penentuan saiz risiko, utamakan MT4Sugar (`buy_market`, `buy_limit`, …) yang membungkus kaedah ini.

---

## 🎯 Tujuan

* Buka pesanan pasaran (BUY / SELL)
* Letakkan pesanan pending (LIMIT / STOP)
* Lampirkan SL / TP, komen dan nombor magic
* Tetapkan slippage dan tamat tempoh pesanan pending

---

## Tandatangan Kaedah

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

**Mesej request:**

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

**Mesej payload:**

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

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol. |
| `operation_type` | `OrderSendOperationType` | Beli/jual, pasaran atau pending (lihat enum). |
| `volume` | `float` | Lots. |
| `price` | float, pilihan | Harga kemasukan — **diperlukan untuk pesanan pending**; untuk pesanan pasaran ia boleh ditinggalkan. |
| `slippage` | int, pilihan | Slippage maksimum dalam points (pesanan pasaran). |
| `stoploss` | float, pilihan | Harga stop-loss (0 / tinggalkan jika tiada). |
| `takeprofit` | float, pilihan | Harga take-profit (0 / tinggalkan jika tiada). |
| `comment` | str, pilihan | Komen pesanan. |
| `magic_number` | int, pilihan | Id expert/magic untuk menanda pesanan. |
| `expiration` | datetime, pilihan | Tamat tempoh untuk pesanan pending. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OrderSendData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket pesanan baharu |
| `volume` | `float` | Volume yang diisi/diletakkan |
| `price` | `float` | Harga isi (pasaran) atau harga pending |
| `open_time` / `open_time_utc` | `datetime` | Masa buka/peletakan (pelayan / UTC) |

> Jika gagal, panggilan membangkitkan `ApiExceptionMT4` — periksa `e.error.mql_error_int_code` / `e.error.mql_error_description` (lihat [Rujukan Kod Pulangan](../../All_Guides/RETURN_CODES_REFERENCE.md)).

---

## 🧱 Enum berkaitan (daripada proto)

### `OrderSendOperationType` — input `operation_type`

| Pemalar | Nilai | Maksud |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | Beli pasaran |
| `OC_OP_SELL` | 1 | Jual pasaran |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending, di bawah harga) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending, di atas harga) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending, di atas harga) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending, di bawah harga) |

> Akses melalui `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 Nota & Petua

* **Pasaran vs pending.** `OC_OP_BUY`/`OC_OP_SELL` diisi serta-merta (harga pilihan); varian `*LIMIT`/`*STOP` ialah pending dan **memerlukan** `price`.
* **Harga SL/TP mutlak.** `stoploss`/`takeprofit` ialah harga, bukan jarak pips. Patuhi `TradeStopsLevel` simbol ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) atau anda akan mendapat `ERR_INVALID_STOPS` (130).
* **Normalkan dahulu.** Bundarkan `volume` kepada `VolumeStep` dan harga kepada `Digits`; MT4Sugar melakukan ini secara automatik.
* **Tanda dengan `magic_number`.** Ini cara anda kemudian mengenal pasti pesanan "saya" dalam [opened_orders](../2. Orders_History/opened_orders.md).
* **Memulangkan ticket** apabila berjaya — tiada `returned_code` berangka (itu MT5); ralat ialah exception.

---

## 🔗 Contoh Penggunaan

> ⚠️ Ini meletakkan **pesanan sebenar pada akaun (demo) yang bersambung**. Gunakan 0.01 lots dan bersihkan.

### 1) Buka BUY pasaran

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"dibuka #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL pasaran dengan SL/TP, komen dan magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 20 pips di atas untuk short
    tp = round(q.bid - 0.0030, 5)   # 30 pips di bawah
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo sell", magic_number=777,
    )
    print(f"dibuka #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) Letakkan BUY LIMIT di bawah pasaran

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 30 pips di bawah ask semasa
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"diletakkan BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) Penghantaran kukuh dengan pengendalian ralat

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
            print("wang tidak mencukupi")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP terlalu dekat dengan harga")
        else:
            print(f"ditolak: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ Perangkap

* **Pesanan pending memerlukan `price`.** Meninggalkannya untuk pesanan `*LIMIT`/`*STOP` akan gagal.
* **SL/TP ialah harga.** Dan mesti mematuhi `TradeStopsLevel` — stop yang terlalu dekat membangkitkan `ERR_INVALID_STOPS` (130).
* **Volume/harga yang tidak dinormalkan.** Nilai di luar step/digits broker ditolak (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **Penolakan ialah exception**, bukan kod pulangan — sentiasa bungkus panggilan dagangan dalam `try/except ApiExceptionMT4`.
* **Bersihkan demo.** Tutup apa yang anda buka dengan [order_close_delete](order_close_delete.md).

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (demo).** BUY pasaran 0.01 memulangkan `ticket` positif; ticket muncul dalam [opened_orders](../2. Orders_History/opened_orders.md).
* **Pergi-balik.** Buka kemudian [order_close_delete](order_close_delete.md) ticket tersebut; ia keluar daripada `opened_orders`.
* **Laluan gagal.** Hantar volume yang terlalu besar dan tegaskan `ApiExceptionMT4` dengan `mql_error_int_code` yang munasabah.

---

## 📚 Lihat juga

* [Ubah Suai Pesanan](order_modify.md)
* [Tutup / Padam Pesanan](order_close_delete.md)
* [Tutup Dengan Pesanan Bertentangan](order_close_by.md)
* [Pesanan Terbuka](../2. Orders_History/opened_orders.md)

* **Kembali ke:** [Operasi Dagangan — Gambaran](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
