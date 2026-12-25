# Sejarah Sebut Harga (OHLC)

> Sejarah bar OHLC untuk satu simbol dan rangka masa merentas julat masa — lilin untuk carta, penunjuk dan ujian belakang.

**Maklumat API:**

* **Low-level API:** `MT4Account.quote_history(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **gRPC service:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 Perkara penting sahaja

* **Apa ini.** Senarai bar OHLC untuk satu simbol pada rangka masa yang dipilih, antara `from_time` dan `to_time`.
* **Mengapa anda memerlukannya.** Pencartaan, penunjuk (SMA/ATR/…), dan ujian belakang.
* **Bila digunakan.** Sebarang analisis yang memerlukan lilin, bukan satu harga langsung.

---

## 🎯 Tujuan

* Bar OHLC untuk rangka masa (M1 … MN1)
* Dihadkan oleh julat masa dari/hingga
* Volum tick dan spread setiap bar
* Suapkan penunjuk, carta dan ujian belakang

---

## Tandatangan Kaedah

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

**Mesej permintaan:**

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

**Mesej payload:**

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

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `symbol` | `str` | Nama simbol. |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | Rangka masa bar (`QH_PERIOD_*`). |
| `from_time` | datetime | Permulaan julat (UTC). |
| `to_time` | datetime | Penghujung julat (UTC). |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `QuoteHistoryData`

`historical_quotes` — senarai bar `HistoryQuote`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Masa buka bar (pelayan / UTC) |
| `open` / `high` / `low` / `close` | `float` | Harga OHLC |
| `tick_volume` | `int` | Bilangan tick dalam bar |
| `real_volume` | `int` | Volum sebenar (0 jika broker tidak menyediakannya) |
| `spread` | `int` | Spread pada bar, dalam point |
| `symbol` | `str` | Simbol |
| `index` | `int` | Indeks bar dalam siri |

---

## 🧱 Enum berkaitan (daripada proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — input `timeframe`

| Pemalar | Maksud |
|----------|---------|
| `QH_PERIOD_M1` | 1 minit |
| `QH_PERIOD_M5` | 5 minit |
| `QH_PERIOD_M15` | 15 minit |
| `QH_PERIOD_M30` | 30 minit |
| `QH_PERIOD_H1` | 1 jam |
| `QH_PERIOD_H4` | 4 jam |
| `QH_PERIOD_D1` | 1 hari |
| `QH_PERIOD_W1` | 1 minggu |
| `QH_PERIOD_MN1` | 1 bulan |

> Akses melalui `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1`. (Perhatian: ini ialah
> enum `market_info` yang dijangka oleh kaedah — bukan `QHB_PERIOD_*` yang namanya serupa daripada
> modul `quote_history` yang berdiri sendiri.)

---

## 🧩 Nota & Petua

* **Gunakan enum yang betul.** Kaedah ini menjangka `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`). Menghantar nilai daripada modul lain tidak akan sepadan.
* **`from_time` / `to_time` diperlukan** dan ialah datetime (UTC) — julat itu mengehadkan bilangan bar yang anda terima.
* **`tick_volume` vs `real_volume`.** Pada FX kebanyakan broker melaporkan volum tick; `real_volume` selalunya 0.
* **Bar disusun mengikut masa** oleh `time`; `index` ialah kedudukannya dalam siri.
* **Untuk satu harga langsung** gunakan [quote](quote.md); untuk strim langsung gunakan [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🔗 Contoh Penggunaan

### 1) Ambil N bar sejam yang terakhir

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

### 2) Purata bergerak ringkas bagi harga tutup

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

### 3) Purata julat harian (14 hari terakhir)

Bacaan turun naik gaya ATR yang pantas daripada bar harian.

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

## ⚠️ Perangkap

* **Enum rangka masa salah.** Gunakan `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — bukan `QHB_PERIOD_*` daripada modul lain.
* **Julat terlalu lebar.** Rangka masa yang ketat merentas julat yang panjang memulangkan banyak bar — hadkan tetingkap kepada yang anda perlukan.
* **Bar terakhir separa.** Bar paling terkini mungkin masih terbentuk; anggap ia sementara.
* **Hasil kosong.** Hujung minggu/cuti atau julat di luar sesi boleh menghasilkan sedikit atau tiada bar — kawal sebelum mengindeks.

---

## 🧪 Cadangan Ujian

* **Kes berjaya.** H1 merentas 48 jam terakhir memulangkan bilangan bar yang munasabah dengan `high >= low` dan `low <= close <= high`.
* **Susunan.** Bar menaik mengikut `time`; masa bar terakhir hampir dengan sekarang.
* **Penskalaan rangka masa.** D1 merentas 14 hari memulangkan ~10–14 bar (hari dagangan), jauh lebih sedikit daripada H1.

---

## 📚 Lihat juga

* [Sebut Harga](quote.md)
* [Banyak Sebut Harga](quote_many.md)
* [Strim Tick Simbol](../5. Streaming_Methods/on_symbol_tick.md)

* **Kembali ke:** [Simbol & Sebut Harga — Gambaran](Symbols_Quotes.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
