# Riwayat Kuotasi (OHLC)

> Riwayat bar OHLC untuk sebuah simbol dan timeframe dalam rentang waktu — candle untuk grafik, indikator, dan backtest.

**Informasi API:**

* **API low-level:** `MT4Account.quote_history(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 Intinya saja

* **Apa ini.** Daftar bar OHLC untuk satu simbol pada timeframe yang dipilih, antara `from_time` dan `to_time`.
* **Mengapa Anda membutuhkannya.** Pembuatan grafik, indikator (SMA/ATR/…), dan backtest.
* **Kapan digunakan.** Analisis apa pun yang membutuhkan candle, bukan satu harga langsung.

---

## 🎯 Tujuan

* Bar OHLC untuk sebuah timeframe (M1 … MN1)
* Dibatasi oleh rentang waktu awal/akhir
* Volume tick dan spread per bar
* Umpan indikator, grafik, dan backtest

---

## Tanda Tangan Metode

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // perhatikan camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Pesan payload:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | Timeframe bar (`QH_PERIOD_*`). |
| `from_time` | datetime | Awal rentang (UTC). |
| `to_time` | datetime | Akhir rentang (UTC). |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `QuoteHistoryData`

`historical_quotes` — daftar bar `HistoryQuote`:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Waktu buka bar (server / UTC) |
| `open` / `high` / `low` / `close` | `float` | Harga OHLC |
| `tick_volume` | `int` | Jumlah tick dalam bar |
| `real_volume` | `int` | Volume riil (0 jika broker tidak menyediakannya) |
| `spread` | `int` | Spread pada bar, dalam point |
| `symbol` | `str` | Simbol |
| `index` | `int` | Indeks bar dalam deret |

---

## 🧱 Enum terkait (dari proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — input `timeframe`

| Konstanta | Arti |
|----------|---------|
| `QH_PERIOD_M1` | 1 menit |
| `QH_PERIOD_M5` | 5 menit |
| `QH_PERIOD_M15` | 15 menit |
| `QH_PERIOD_M30` | 30 menit |
| `QH_PERIOD_H1` | 1 jam |
| `QH_PERIOD_H4` | 4 jam |
| `QH_PERIOD_D1` | 1 hari |
| `QH_PERIOD_W1` | 1 minggu |
| `QH_PERIOD_MN1` | 1 bulan |

> Akses melalui `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (Catatan: ini adalah
> enum `market_info` yang diharapkan metode ini — bukan `QHB_PERIOD_*` yang namanya mirip dari
> modul `quote_history` yang berdiri sendiri.)

---

## 🧩 Catatan & Tips

* **Gunakan enum yang tepat.** Metode ini mengharapkan `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`). Meneruskan nilai dari modul lain tidak akan cocok.
* **`from_time` / `to_time` wajib** dan berupa datetime (UTC) — rentang membatasi jumlah bar yang Anda terima.
* **`tick_volume` vs `real_volume`.** Pada FX sebagian besar broker melaporkan volume tick; `real_volume` sering 0.
* **Bar diurutkan berdasarkan waktu** menurut `time`; `index` adalah posisinya dalam deret.
* **Untuk satu harga langsung** gunakan [quote](quote.md); untuk stream langsung gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 Contoh Penggunaan

### 1) Ambil N bar per jam terakhir

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"{len(bars)} bar H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) Rata-rata bergerak sederhana dari close

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) Rentang harian rata-rata (14 hari terakhir)

Pembacaan volatilitas cepat bergaya ATR dari bar harian.

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ Jebakan

* **Enum timeframe salah.** Gunakan `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — bukan `QHB_PERIOD_*` dari modul lain.
* **Rentang terlalu lebar.** Timeframe ketat pada rentang panjang mengembalikan banyak bar — batasi jendela sesuai kebutuhan Anda.
* **Bar terakhir parsial.** Bar terbaru mungkin masih terbentuk; anggap sebagai sementara.
* **Hasil kosong.** Akhir pekan/hari libur atau rentang di luar sesi dapat menghasilkan sedikit atau tanpa bar — periksa sebelum mengindeks.

---

## 🧪 Saran Pengujian

* **Jalur sukses.** H1 selama 48 jam terakhir mengembalikan jumlah bar yang masuk akal dengan `high >= low` dan `low <= close <= high`.
* **Urutan.** Bar menaik menurut `time`; waktu bar terakhir mendekati sekarang.
* **Skala timeframe.** D1 selama 14 hari mengembalikan ~10–14 bar (hari trading), jauh lebih sedikit daripada H1.

---

## 📚 Lihat juga

* [Kuotasi](quote.md)
* [Banyak Kuotasi](quote_many.md)
* [Tick Simbol (stream)](../5. Streaming_Methods/on_symbol_tick.md)

* **Kembali ke:** [Simbol & Kuotasi — Gambaran Umum](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
