# Sebut Harga

> Sebut harga terkini untuk satu simbol — bid, ask, high/low hari dan cap masa.

**Maklumat API:**

* **Low-level API:** `MT4Account.quote(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 Perkara penting sahaja

* **Apa ini.** Bacaan harga sekali untuk satu simbol: `bid`/`ask` semasa, `high`/`low` sesi, dan masa sebut harga.
* **Mengapa anda memerlukannya.** Untuk membaca pasaran sebelum meletakkan atau mengurus pesanan.
* **Bila digunakan.** Bacaan tunggal. Untuk suapan berterusan, gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🎯 Tujuan

* Bid / ask semasa untuk satu simbol
* High / low sesi
* Cap masa sebut harga (pelayan / UTC)
* Kira spread dan semak kebolehdagangan

---

## Tandatangan Kaedah

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Mesej payload:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // high sesi
  double low = 6;       // low sesi
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol, cth. `"EURUSD"`. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `QuoteData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `symbol` | `str` | Simbol |
| `bid` | `float` | Bid semasa (anda menjual pada bid) |
| `ask` | `float` | Ask semasa (anda membeli pada ask) |
| `high` / `low` | `float` | High / low sesi |
| `date_time` / `date_time_utc` | `datetime` | Masa sebut harga (pelayan / UTC) |

---

## 🧩 Nota & Petua

* **Spread = `ask − bid`.** Dalam terma harga; bahagi dengan saiz pip simbol untuk menyatakannya dalam pip.
* **Beli pada ask, jual pada bid.** Belian pasaran diisi berhampiran `ask`, jualan pasaran berhampiran `bid` — spread ialah kos kemasukan serta-merta.
* **Medan masa ialah `date_time`** (bukan `time`). Ia Timestamp protobuf — tukar dengan `.ToDatetime()`.
* **Satu simbol setiap panggilan.** Untuk beberapa simbol gunakan [quote_many](quote_many.md); untuk strim langsung gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** Jika broker tidak memulangkan harga, simbol mungkin perlu dipilih dahulu — lihat [symbol_select](symbol_select.md).

---

## 🔗 Contoh Penggunaan

### 1) Bid / ask / spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f}")
    return q
```

### 2) Berdagang hanya apabila spread ketat

Pengawal yang anda panggil sebelum masuk — langkau kemasukan apabila spread luar biasa lebar (berita, waktu tidak cair).

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — langkau kemasukan")
        return False
    return True

# penggunaan: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) Di manakah harga dalam julat hari ini?

Letakkan mid semasa di dalam high/low sesi (0% = low, 100% = high).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} dalam [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% daripada julat")
    return pct
```

---

## ⚠️ Perangkap

* **Petikan, bukan strim.** Sebut harga ialah harga pada masa panggilan; jangan tinjau dalam gelung ketat — gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) untuk kemas kini langsung.
* **Spread dalam unit harga.** Tukar kepada pip dengan saiz pip simbol (lihat [symbol_params_many](symbol_params_many.md)) sebelum membandingkan merentas simbol.
* **Simbol yang tidak dipilih.** Sesetengah broker memulangkan ralat/harga kosong sehingga simbol ada dalam Market Watch.

---

## 🧪 Cadangan Ujian

* **Kes berjaya.** `ask >= bid`, kedua-duanya positif; `low <= bid <= high` (secara kasar) semasa sesi.
* **Simbol tidak dikenali.** Nama palsu membangkitkan `ApiExceptionMT4`, bukan sifar senyap.
* **Semakan spread.** `spread_ok()` memulangkan False untuk `max_spread` yang kecil dan True untuk yang longgar.

---

## 📚 Lihat juga

* [Banyak Sebut Harga](quote_many.md)
* [Sejarah Sebut Harga (OHLC)](quote_history.md)
* [Strim Tick Simbol](../5. Streaming_Methods/on_symbol_tick.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
