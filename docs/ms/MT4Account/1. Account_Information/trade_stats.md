# Statistik Dagangan

> Statistik dagangan yang diagregatkan — faktor keuntungan, menang/kalah, drawdown, jangkaan dan pecahan mengikut pasaran, dalam satu panggilan.

**Maklumat API:**

* **Low-level API:** `MT4Account.trade_stats(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 Perkara penting sahaja

* **Apa ini.** Ringkasan prestasi dagangan anda: nisbah utama, drawdown, dan pecahan mengikut pasaran.
* **Mengapa anda memerlukannya.** Nombor yang diperlukan oleh papan pemuka atau semakan mingguan — tanpa mengiranya sendiri daripada sejarah mentah.
* **Bila digunakan.** Pelaporan, semakan prestasi berkala, skrin "bagaimana prestasi saya?"

---

## 🎯 Tujuan

* Faktor keuntungan, jangkaan, nisbah Sharpe, GHPR, skor Z
* Kiraan dan peratusan menang/kalah
* Drawdown baki & ekuiti (mutlak dan relatif)
* Pecahan mengikut pasaran (dagangan, lot, keuntungan, kadar kemenangan)
* Jumlah akaun: deposit, pengeluaran, pertumbuhan %

---

## Tandatangan kaedah

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // mula ISO-8601; kosong = sejarah penuh
  string from_utc = 2;   // mula ISO-8601 dalam UTC
}
```

**Mesej payload (peringkat atas):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // keuntungan terbuka/hari/minggu/bulan/jumlah
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // peratus
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // peratus
  repeated MarketTradeCountData markets = 6; // pecahan mengikut simbol
  ProfitabilityData profitability = 7;       // kiraan & peratusan menang/kalah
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
  ExpectancyData expectancy = 24;            // pips & dolar
  double ghpr = 25;                          // pulangan tempoh pegangan geometri
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `from_time` | datetime, pilihan | Permulaan tetingkap; disirikan kepada rentetan ISO-8601. Tinggalkan untuk sejarah penuh. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `StatsData`

**Skalar** utama:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `profit_factor` | `float` | Keuntungan kasar ÷ kerugian kasar (> 1 ialah menguntungkan) |
| `expectancy` | `ExpectancyData` | Hasil dijangka bagi setiap dagangan (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | Pulangan yang diselaraskan risiko |
| `ghpr` | `float` | Pulangan tempoh pegangan geometri |
| `standard_deviation` | `float` | Sisihan piawai hasil dagangan |
| `pips` / `lots` / `comissions` | `float` | Jumlah pips, lot yang didagangkan, komisen |
| `trades` | `int` | Jumlah bilangan dagangan |
| `growth_percent` | `float` | Pertumbuhan akaun, % |
| `deposits` / `withdrawals` | `float` | Jumlah dalam mata wang deposit |
| `max_balance_drawdown_raw` | `float` | Drawdown baki terburuk (wang) |
| `max_balance_drawdown_relative` | `float` | Drawdown baki terburuk (%) |
| `max_equity_drawdown_raw` | `float` | Drawdown ekuiti terburuk (wang) |
| `max_equity_drawdown_relative` | `float` | Drawdown ekuiti terburuk (%) |
| `average_trade_length` | `str` | Purata masa pegangan |

**Submesej** bersarang:

| Medan | Mesej | Medan utama |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 Nota & Petua

* **`summary` ialah blok "hari ini / minggu ini / bulan ini"** — sesuai untuk paparan P/L yang padat, berasingan daripada nisbah sepanjang masa, kerana ia menjejak tempoh semasa.
* **Drawdown datang dalam dua jenis:** baki berbanding ekuiti, setiap satu sebagai wang mentah dan % relatif. Drawdown ekuiti biasanya yang penting untuk risiko.
* **`markets` ialah atribusi anda mengikut simbol** — lelarinya untuk melihat instrumen mana yang benar-benar menjana atau kehilangan wang.
* **Perhatikan ejaan proto.** Nama medan membawa ejaan pelayan: `comissions`, `tiket`, `won_persent` — gunakan seperti sedia ada.
* **`from_time` memangkas tetingkap.** Tinggalkan untuk sejarah akaun penuh; hantar untuk menskop statistik kepada suatu tempoh (contohnya bulan ini) — ia dihantar sebagai rentetan ISO-8601.
* **Berpasangan dengan [equity_history](equity_history.md).** Gunakan `trade_stats` untuk nombor dan `equity_history` untuk lengkung, atau [trade_stats_equity_history](trade_stats_equity_history.md) untuk mendapatkan kedua-duanya dalam satu pusingan pergi-balik.

---

## 🔗 Contoh Penggunaan

### 1) Laporan prestasi mingguan

Tukar statistik kepada baris laporan yang boleh dibaca — jenis yang anda log atau siarkan kepada saluran.

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── Prestasi ──────────────────────────────")
    print(f" Dagangan      : {s.trades}  (menang {win_rate:.1f}%)")
    print(f" Faktor untung : {s.profit_factor:.2f}")
    print(f" Jangkaan      : {s.expectancy.dollar:+.2f} / dagangan")
    print(f" Pertumbuhan   : {s.growth_percent:+.2f}%")
    print(f" DD maks (eq)  : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" Minggu ini    : {s.summary.week_profit:+,.2f}")
```

### 2) Pasaran mana yang menjana wang?

Susun pecahan mengikut pasaran supaya anda boleh memotong yang rugi dan membesarkan saiz yang untung.

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'Simbol':<10}{'Dagangan':>7}{'Menang%':>7}{'Untung':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"Terburuk: {worst.market_name} ({worst.profit:,.2f}) — semak atau nyahdayakan")
```

### 3) Semakan status dari awal bulan

Skop statistik kepada bulan semasa dan tandakan faktor keuntungan yang lemah.

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"MTD: trades={s.trades} PF={s.profit_factor:.2f} "
          f"result={s.summary.month_profit:+,.2f} -> {'OK' if ok else 'LEMAH'}")
    return ok
```

---

## ⚠️ Perangkap

* **Sejarah kosong.** Akaun yang benar-benar baharu tanpa dagangan tertutup memulangkan statistik sifar — kawal pembahagian (contohnya jangan percayai `profit_factor` apabila `trades == 0`).
* **Berpotensi berat.** Senarai `markets` membesar dengan bilangan simbol yang didagangkan; adalah wajar untuk meringkaskan dan bukannya mencetak semuanya.
* **Keanehan ejaan.** `comissions`, `tiket`, `won_persent` ialah nama medan sebenar — akses atribut yang kelihatan seperti salah eja adalah betul.
* **Kesedaran skop.** Nombor mencerminkan tetingkap `from_time` (atau semua sejarah jika ditinggalkan) — jangan bandingkan panggilan berskop sebulan dengan panggilan sepanjang masa.

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (demo dengan sejarah).** `trades > 0`, `profit_factor` terhingga, `len(markets) >= 1`.
* **Akaun baharu.** Tanpa dagangan tertutup, tegaskan bahawa panggilan masih berjaya dan laporan anda mengendalikan sifar tanpa membahagi dengan sifar.
* **Tetingkap.** `from_time` hari ini berbanding setahun lalu memulangkan kiraan `trades` yang berbeza; tegaskan kiraan berskop ≤ kiraan penuh.

---

## 📚 Lihat juga

* [Ringkasan Akaun](account_summary.md)
* [Ekstrem P/L Tidak Terealisasi](trade_unrealized_pl.md)
* [Lengkung Ekuiti](equity_history.md)
* [Statistik + Ekuiti + Dagangan](trade_stats_equity_history.md)

* **Kembali ke:** [Maklumat Akaun — Gambaran](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
