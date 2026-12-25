# Banyak Sebut Harga

> Sebut harga terkini untuk beberapa simbol dalam satu perjalanan pergi-balik.

**Maklumat API:**

* **Low-level API:** `MT4Account.quote_many(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 Perkara penting sahaja

* **Apa ini.** Bacaan harga kelompok — satu panggilan memulangkan `QuoteData` untuk setiap simbol yang diminta.
* **Mengapa anda memerlukannya.** Satu perjalanan pergi-balik untuk bakul, berbanding N panggilan [quote](quote.md) berasingan.
* **Bila digunakan.** Papan pemuka, strategi berbilang simbol, imbasan korelasi/spread.

---

## 🎯 Tujuan

* Sebut harga untuk senarai simbol sekali gus
* Kurang perjalanan pergi-balik berbanding menggelung [quote](quote.md)
* Medan setiap simbol yang sama seperti sebut harga tunggal

---

## Tandatangan Kaedah

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Mesej payload:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // satu QuoteData bagi setiap simbol
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbols` | `list[str]` | Nama simbol, cth. `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `QuoteManyData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | Satu sebut harga bagi setiap simbol yang diminta |

Setiap `QuoteData` mempunyai `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — lihat [quote](quote.md) untuk butiran medan.

---

## 🧩 Nota & Petua

* **Utamakan ini berbanding gelung.** Untuk beberapa simbol, satu `quote_many` lebih baik daripada N panggilan `quote` — kurang perjalanan pergi-balik dan petikan yang konsisten.
* **Padankan mengikut `symbol`, bukan kedudukan.** Indeks hasil mengikut `q.symbol` dan jangan anggap susunan respons sepadan dengan susunan permintaan anda.
* **Bentuk yang sama seperti sebut harga tunggal** — spread ialah `ask − bid`, masa ialah Timestamp protobuf.
* **Bakul besar.** Meminta banyak simbol tidak mengapa, tetapi kekalkan senarai kepada yang anda benar-benar gunakan.

---

## 🔗 Contoh Penggunaan

### 1) Sebut harga bakul ke dalam dict

Indeks mengikut simbol supaya carian tidak bergantung pada susunan.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) Kedudukan simbol mengikut spread

Cari instrumen yang paling murah/paling mahal untuk dimasuki sekarang.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) Muat semula petikan senarai pantau

Tarik keseluruhan senarai pantau sekali gus untuk tick papan pemuka.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ Perangkap

* **Jangan anggap susunan.** Petakan hasil mengikut `q.symbol`; senarai respons mungkin tidak mencerminkan susunan permintaan, dan simbol yang tidak dikenali mungkin ditinggalkan.
* **Petikan, bukan strim.** Untuk kemas kini berterusan gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) dengan senarai simbol.
* **Spread berbeza mengikut simbol.** Bandingkan dalam pip (melalui [symbol_params_many](symbol_params_many.md)) apabila menyusun merentas instrumen dengan saiz pip yang berbeza.

---

## 🧪 Cadangan Ujian

* **Liputan.** Meminta 3 simbol yang sah memulangkan sehingga 3 sebut harga; setiap `symbol` ialah salah satu yang diminta.
* **Tidak bergantung pada susunan.** Bina dict dan tegaskan carian mengikut nama berjaya tanpa mengira susunan respons.
* **Kesetaraan dengan sebut harga tunggal.** Entri `quote_many` sesuatu simbol sepadan dengan panggilan [quote](quote.md) berasingan yang diambil pada saat yang sama (dalam hingar tick).

---

## 📚 Lihat juga

* [Sebut Harga](quote.md)
* [Sejarah Sebut Harga (OHLC)](quote_history.md)
* [Strim Tick Simbol](../5. Streaming_Methods/on_symbol_tick.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
