# Kuotasi

> Kuotasi terbaru untuk satu simbol — bid, ask, high/low hari ini, dan stempel waktu.

**Informasi API:**

* **API low-level:** `MT4Account.quote(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 Intinya saja

* **Apa ini.** Pembacaan harga sekali jalan untuk satu simbol: `bid`/`ask` saat ini, `high`/`low` sesi, dan waktu kuotasi.
* **Mengapa Anda membutuhkannya.** Untuk membaca pasar sebelum menempatkan atau mengelola order.
* **Kapan digunakan.** Pembacaan tunggal. Untuk umpan berkelanjutan, gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🎯 Tujuan

* Bid / ask saat ini untuk sebuah simbol
* High / low sesi
* Stempel waktu kuotasi (server / UTC)
* Hitung spread dan periksa kelayakan trading

---

## Tanda Tangan Metode

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Pesan payload:**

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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol, misalnya `"EURUSD"`. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `QuoteData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `symbol` | `str` | Simbol |
| `bid` | `float` | Bid saat ini (Anda menjual di bid) |
| `ask` | `float` | Ask saat ini (Anda membeli di ask) |
| `high` / `low` | `float` | High / low sesi |
| `date_time` / `date_time_utc` | `datetime` | Waktu kuotasi (server / UTC) |

---

## 🧩 Catatan & Tips

* **Spread = `ask − bid`.** Dalam satuan harga; bagi dengan ukuran pip simbol untuk menyatakannya dalam pip.
* **Beli di ask, jual di bid.** Buy market terisi di sekitar `ask`, sell market di sekitar `bid` — spread adalah biaya masuk langsung.
* **Field waktu adalah `date_time`** (bukan `time`). Ini adalah Timestamp protobuf — konversi dengan `.ToDatetime()`.
* **Satu simbol per panggilan.** Untuk beberapa simbol gunakan [quote_many](quote_many.md); untuk stream langsung gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** Jika broker tidak mengembalikan harga, simbol mungkin perlu dipilih terlebih dahulu — lihat [symbol_select](symbol_select.md).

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

### 2) Trading hanya saat spread ketat

Penjaga yang Anda panggil sebelum masuk — lewati entri saat spread terlalu lebar (berita, jam sepi).

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — lewati entri")
        return False
    return True

# penggunaan: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) Di mana harga dalam rentang hari ini?

Tempatkan mid saat ini di dalam high/low sesi (0% = low, 100% = high).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: mid={mid:.5f} dalam [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% dari rentang")
    return pct
```

---

## ⚠️ Jebakan

* **Snapshot, bukan stream.** Kuotasi adalah harga pada saat panggilan; jangan melakukan polling dalam loop ketat — gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) untuk pembaruan langsung.
* **Spread dalam satuan harga.** Konversi ke pip dengan ukuran pip simbol (lihat [symbol_params_many](symbol_params_many.md)) sebelum membandingkan antar simbol.
* **Simbol yang belum dipilih.** Beberapa broker mengembalikan error/harga kosong sampai simbol ada di Market Watch.

---

## 🧪 Saran Pengujian

* **Jalur sukses.** `ask >= bid`, keduanya positif; `low <= bid <= high` (kira-kira) selama sesi.
* **Simbol tidak dikenal.** Nama palsu memunculkan `ApiExceptionMT4`, bukan nol diam-diam.
* **Gerbang spread.** `spread_ok()` mengembalikan False untuk `max_spread` yang sangat kecil dan True untuk yang longgar.

---

## 📚 Lihat juga

* [Banyak Kuotasi](quote_many.md)
* [Riwayat Kuotasi (OHLC)](quote_history.md)
* [Tick Simbol (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
