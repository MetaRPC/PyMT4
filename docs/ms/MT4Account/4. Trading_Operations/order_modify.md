# Ubah Suai Pesanan

> Ubah SL, TP, harga pending atau tamat tempoh pesanan sedia ada.

**Maklumat API:**

* **Low-level API:** `MT4Account.order_modify(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 Perkara penting sahaja

* **Apa ini.** Mengemas kini SL/TP (dan, untuk pesanan pending, harga kemasukan / tamat tempoh) pesanan yang sudah wujud.
* **Mengapa anda memerlukannya.** Untuk mengurus pesanan langsung tanpa menutupnya — trailing stop, breakeven, penetapan semula harga pending.
* **Bila digunakan.** Setiap kali anda melaraskan perlindungan atau harga pending. `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` MT4Sugar membungkus kaedah ini.

---

## 🎯 Tujuan

* Ubah SL / TP pada pesanan langsung
* Tetapkan semula harga pesanan pending
* Kemas kini tamat tempoh pesanan pending

---

## Tandatangan Kaedah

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

**Mesej request:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // harga pesanan pending
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Mesej payload:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket untuk diubah suai. |
| `new_price` | float, pilihan | Harga baharu pesanan pending (diabaikan untuk pesanan pasaran yang telah diisi). |
| `new_stop_loss` | float, pilihan | Harga SL baharu. |
| `new_take_profit` | float, pilihan | Harga TP baharu. |
| `new_expiration` | datetime, pilihan | Tamat tempoh baharu (pesanan pending). |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `OrderModifyData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True jika perubahan telah digunakan |

> Jika gagal, panggilan membangkitkan `ApiExceptionMT4` — contohnya `ERR_INVALID_STOPS` (130) apabila SL/TP terlalu dekat, atau `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) apabila tiada yang berubah atau pesanan terlalu dekat dengan pasaran.

---

## 🧩 Nota & Petua

* **Harga, bukan pips.** `new_stop_loss` / `new_take_profit` ialah harga mutlak — tukar daripada pips sendiri (atau gunakan `modify_sl_tp_by_pips` MT4Sugar).
* **Hantar hanya yang berubah.** Berikan hanya medan yang anda mahu kemas kini; biarkan yang lain sebagai `None`.
* **Patuhi stops level.** SL/TP baharu mesti sekurang-kurangnya `TradeStopsLevel` points daripada harga ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **Pending vs pasaran.** `new_price`/`new_expiration` hanya bermakna untuk pesanan pending; untuk pesanan pasaran yang telah diisi, ubah suai SL/TP.
* **No-op ialah ralat pada sesetengah broker.** Menghantar nilai yang tidak berubah boleh membangkitkan exception. Panggil hanya apabila sesuatu benar-benar berubah.

---

## 🔗 Contoh Penggunaan

### 1) Tetapkan SL dan TP pada pesanan

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("diubah suai" if res.order_was_modified else "tiada perubahan")
    return res.order_was_modified
```

### 2) Jejak stop (alih SL sahaja)

Naikkan stop pada long apabila harga mara — satu langkah trailing.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # untuk BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) Tetapkan semula harga pesanan pending

Alih BUY LIMIT yang menunggu ke paras baharu.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ Perangkap

* **Harga mutlak.** SL/TP/harga ialah harga, bukan jarak — kira ia sebelum memanggil.
* **Stop terlalu dekat.** Melanggar `TradeStopsLevel` membangkitkan `ERR_INVALID_STOPS` (130).
* **Panggilan tanpa perubahan.** Menghantar semula nilai yang sama mungkin membangkitkan exception (`ERR_TRADE_MODIFY_DENIED` 145 / tiada hasil) — lindungi daripadanya.
* **Exception, bukan kod.** Kegagalan membangkitkan `ApiExceptionMT4`; bungkus dalam `try/except`.

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (pasaran dibuka).** Mengubah suai SL/TP pesanan terbuka memulangkan `order_was_modified == True` dan nilai baharu muncul dalam [opened_orders](../2. Orders_History/opened_orders.md).
* **SL terlalu dekat.** Stop di dalam `TradeStopsLevel` membangkitkan `ERR_INVALID_STOPS` (130).
* **No-op.** Menggunakan semula SL/TP yang sama sama ada memulangkan False atau membangkitkan exception — tegaskan bahawa kod anda menampung kedua-duanya.

---

## 📚 Lihat juga

* [Hantar Pesanan](order_send.md)
* [Tutup / Padam Pesanan](order_close_delete.md)
* [Pesanan Terbuka](../2. Orders_History/opened_orders.md)

* **Kembali ke:** [Operasi Dagangan — Gambaran](Trading_Operations.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
