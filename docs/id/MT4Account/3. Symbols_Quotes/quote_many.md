# Banyak Kuotasi

> Kuotasi terbaru untuk beberapa simbol dalam satu panggilan.

**Informasi API:**

* **API low-level:** `MT4Account.quote_many(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 Intinya saja

* **Apa ini.** Pembacaan harga batch — satu panggilan mengembalikan `QuoteData` untuk setiap simbol yang diminta.
* **Mengapa Anda membutuhkannya.** Satu panggilan untuk keranjang, menggantikan N panggilan [quote](quote.md) terpisah.
* **Kapan digunakan.** Dasbor, strategi multi-simbol, pemindaian korelasi/spread.

---

## 🎯 Tujuan

* Kuotasi untuk daftar simbol sekaligus
* Lebih sedikit panggilan daripada mengulang [quote](quote.md)
* Field per simbol yang sama seperti kuotasi tunggal

---

## Tanda Tangan Metode

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Pesan payload:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // satu QuoteData per simbol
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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbols` | `list[str]` | Nama simbol, misalnya `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `QuoteManyData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | Satu kuotasi per simbol yang diminta |

Setiap `QuoteData` memiliki `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — lihat [quote](quote.md) untuk detail field.

---

## 🧩 Catatan & Tips

* **Lebih baik daripada loop.** Untuk beberapa simbol, satu `quote_many` lebih unggul daripada N panggilan `quote` — lebih sedikit panggilan dan snapshot yang konsisten.
* **Cocokkan menurut `symbol`, bukan posisi.** Indeks hasil menurut `q.symbol` tanpa mengasumsikan urutan respons sama dengan urutan request Anda.
* **Bentuk sama seperti kuotasi tunggal** — spread adalah `ask − bid`, waktu adalah Timestamp protobuf.
* **Keranjang besar.** Meminta banyak simbol tidak masalah, tetapi batasi daftar pada yang benar-benar Anda gunakan.

---

## 🔗 Contoh Penggunaan

### 1) Kuotasi keranjang ke dalam dict

Indeks menurut simbol agar pencarian tidak bergantung pada urutan.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) Peringkat simbol menurut spread

Temukan instrumen mana yang paling murah/paling mahal untuk dimasuki saat ini.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f}")
    return rows
```

### 3) Segarkan snapshot daftar pantau

Tarik seluruh daftar pantau sekaligus untuk tick dasbor.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ Jebakan

* **Jangan mengasumsikan urutan.** Petakan hasil menurut `q.symbol`; daftar respons mungkin tidak mencerminkan urutan request, dan simbol yang tidak dikenal mungkin dihilangkan.
* **Snapshot, bukan stream.** Untuk pembaruan berkelanjutan gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) dengan daftar simbol.
* **Spread berbeda per simbol.** Bandingkan dalam pip (melalui [symbol_params_many](symbol_params_many.md)) saat memberi peringkat antar instrumen dengan ukuran pip yang berbeda.

---

## 🧪 Saran Pengujian

* **Cakupan.** Meminta 3 simbol valid mengembalikan hingga 3 kuotasi; setiap `symbol` adalah salah satu yang diminta.
* **Tidak bergantung urutan.** Bangun dict dan pastikan pencarian menurut nama berhasil terlepas dari urutan respons.
* **Kesetaraan dengan kuotasi tunggal.** Entri `quote_many` sebuah simbol cocok dengan panggilan [quote](quote.md) terpisah yang diambil pada saat yang sama (dalam batas derau tick).

---

## 📚 Lihat juga

* [Kuotasi](quote.md)
* [Riwayat Kuotasi (OHLC)](quote_history.md)
* [Tick Simbol (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
