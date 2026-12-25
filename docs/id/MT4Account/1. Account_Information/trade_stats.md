# Statistik Trade

> Statistik trade teragregasi — profit factor, menang/kalah, drawdown, ekspektansi, dan rincian per pasar, dalam satu panggilan.

**Informasi API:**

* **API tingkat rendah:** `MT4Account.trade_stats(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 Intinya saja

* **Apa itu.** Ringkasan kinerja trading Anda: rasio utama, drawdown, dan rincian per pasar.
* **Mengapa Anda membutuhkannya.** Angka yang dibutuhkan dasbor atau tinjauan mingguan — tanpa menghitungnya sendiri dari riwayat mentah.
* **Kapan digunakan.** Pelaporan, pemeriksaan kinerja berkala, layar "bagaimana kinerja saya?".

---

## 🎯 Tujuan

* Profit factor, ekspektansi, rasio Sharpe, GHPR, Z-score
* Jumlah dan persentase menang/kalah
* Drawdown saldo & ekuitas (absolut dan relatif)
* Rincian per pasar (trade, lot, profit, tingkat kemenangan)
* Total akun: setoran, penarikan, pertumbuhan %

---

## Tanda Tangan Metode

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // awal ISO-8601; kosong = riwayat penuh
  string from_utc = 2;   // awal ISO-8601 dalam UTC
}
```

**Pesan payload (tingkat atas):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // profit terbuka/hari/minggu/bulan/total
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // persen
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // persen
  repeated MarketTradeCountData markets = 6; // rincian per simbol
  ProfitabilityData profitability = 7;       // jumlah & persentase menang/kalah
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pip & dolar
  double ghpr = 25;                          // geometric holding period return
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `from_time` | datetime, opsional | Awal jendela; diserialisasi menjadi string ISO-8601. Hilangkan untuk riwayat penuh. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `StatsData`

**Skalar** utama:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `profit_factor` | `float` | Profit kotor ÷ rugi kotor (> 1 berarti menguntungkan) |
| `expectancy` | `ExpectancyData` | Hasil yang diharapkan per trade (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | Imbal hasil yang disesuaikan risiko |
| `ghpr` | `float` | Geometric holding-period return |
| `standard_deviation` | `float` | Simpangan baku hasil trade |
| `pips` / `lots` / `comissions` | `float` | Total pip, lot yang diperdagangkan, komisi |
| `trades` | `int` | Jumlah total trade |
| `growth_percent` | `float` | Pertumbuhan akun, % |
| `deposits` / `withdrawals` | `float` | Total dalam mata uang deposit |
| `max_balance_drawdown_raw` | `float` | Drawdown saldo terburuk (uang) |
| `max_balance_drawdown_relative` | `float` | Drawdown saldo terburuk (%) |
| `max_equity_drawdown_raw` | `float` | Drawdown ekuitas terburuk (uang) |
| `max_equity_drawdown_relative` | `float` | Drawdown ekuitas terburuk (%) |
| `average_trade_length` | `str` | Rata-rata waktu penahanan |

**Subpesan** bersarang:

| Field | Pesan | Field kunci |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 Catatan & Tips

* **`summary` adalah blok "hari ini/minggu ini/bulan ini"** — cocok untuk widget P/L yang ringkas, terpisah dari rasio sepanjang waktu.
* **Drawdown hadir dalam dua jenis:** saldo vs ekuitas, masing-masing sebagai uang mentah dan % relatif. Drawdown ekuitas biasanya yang penting untuk risiko.
* **`markets` adalah atribusi per simbol Anda** — iterasi untuk melihat instrumen mana yang benar-benar menghasilkan atau merugi.
* **Perhatikan ejaan proto.** Nama field membawa ejaan server: `comissions`, `tiket`, `won_persent` — gunakan apa adanya.
* **`from_time` memangkas jendela.** Hilangkan untuk riwayat akun penuh; kirim untuk membatasi statistik ke suatu periode (mis. bulan ini) — dikirim sebagai string ISO-8601.
* **Berpasangan dengan [equity_history](equity_history.md).** Gunakan `trade_stats` untuk angka dan `equity_history` untuk kurva, atau [trade_stats_equity_history](trade_stats_equity_history.md) untuk mendapatkan keduanya dalam satu panggilan.

---

## 🔗 Contoh Penggunaan

### 1) Laporan kinerja mingguan

Ubah statistik menjadi baris laporan yang mudah dibaca — jenis yang Anda catat atau kirim ke saluran.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── Kinerja ──────────────────────────────────")
    print(f" Trade         : {s.trades}  (menang {win_rate:.1f}%)")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Ekspektansi   : {s.expectancy.dollar:+.2f} / trade")
    print(f" Pertumbuhan   : {s.growth_percent:+.2f}%")
    print(f" DD maks (eq)  : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" Minggu ini    : {s.summary.week_profit:+,.2f}")
```

### 2) Pasar mana yang menghasilkan uang?

Peringkatkan rincian per pasar agar Anda dapat memotong yang rugi dan memperbesar yang untung.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'Simbol':<10}{'Trade':>7}{'Menang%':>7}{'Profit':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"Terburuk: {worst.market_name} ({worst.profit:,.2f}) — tinjau atau nonaktifkan")
```

### 3) Pemeriksaan status bulan berjalan

Batasi statistik ke bulan berjalan dan tandai profit factor yang lemah.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"MTD: trade={s.trades} PF={s.profit_factor:.2f} "
          f"hasil={s.summary.month_profit:+,.2f} -> {'OK' if ok else 'LEMAH'}")
    return ok
```

---

## ⚠️ Jebakan

* **Riwayat kosong.** Akun yang benar-benar baru tanpa trade tertutup mengembalikan statistik bernilai nol — jaga pembagian (mis. jangan percaya `profit_factor` saat `trades == 0`).
* **Berpotensi berat.** Daftar `markets` tumbuh seiring jumlah simbol yang diperdagangkan; lebih baik merangkum daripada mencetak semuanya.
* **Keanehan ejaan.** `comissions`, `tiket`, `won_persent` adalah nama field yang sebenarnya — akses atribut yang tampak seperti salah ketik justru benar.
* **Kesadaran cakupan.** Angka mencerminkan jendela `from_time` (atau seluruh riwayat jika dihilangkan) — jangan bandingkan panggilan yang dibatasi sebulan dengan yang sepanjang waktu.

---

## 🧪 Saran Pengujian

* **Jalur sukses (demo dengan riwayat).** `trades > 0`, `profit_factor` berhingga, `len(markets) >= 1`.
* **Akun baru.** Tanpa trade tertutup, pastikan panggilan tetap berhasil dan laporan Anda menangani nol tanpa membagi dengan nol.
* **Pembatasan jendela.** `from_time` hari ini vs setahun lalu mengembalikan jumlah `trades` yang berbeda; pastikan jumlah yang dibatasi ≤ jumlah penuh.

---

## 📚 Lihat juga

* [Ringkasan Akun](account_summary.md)
* [Ekstrem P/L Belum Terealisasi](trade_unrealized_pl.md)
* [Kurva Ekuitas](equity_history.md)
* [Statistik + Ekuitas + Trade](trade_stats_equity_history.md)

* **Kembali ke:** [Informasi Akun — Gambaran Umum](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
