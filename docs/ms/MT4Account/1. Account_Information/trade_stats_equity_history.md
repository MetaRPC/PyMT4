# Statistik + Ekuiti + Dagangan

> Statistik, lengkung ekuiti **dan** senarai dagangan — semua yang diperlukan oleh laporan prestasi, dalam satu pusingan pergi-balik.

**Maklumat API:**

* **Low-level API:** `MT4Account.trade_stats_equity_history(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 Perkara penting sahaja

* **Apa ini.** Payload gabungan: `StatsData` yang sama seperti [trade_stats](trade_stats.md), `charts` ekuiti (titik yang sama seperti [equity_history](equity_history.md)), serta senarai dagangan tertutup dan terbuka.
* **Mengapa anda memerlukannya.** Bina laporan penuh (nombor + lengkung + dagangan) tanpa tiga panggilan berasingan.
* **Bila digunakan.** Skrin laporan/eksport apabila anda mahu semuanya konsisten dan dalam satu pengambilan.

---

## 🎯 Tujuan

* Statistik utama (`stats`)
* Titik lengkung ekuiti (`charts`)
* Dagangan tertutup (`trades`) dan dagangan yang sedang terbuka (`open_trades`)
* Satu pusingan pergi-balik untuk laporan lengkap

---

## Tandatangan kaedah

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // mula ISO-8601; kosong = sejarah penuh
  string from_utc = 2;          // mula ISO-8601 dalam UTC
  bool exclude_same_bars = 3;   // gabungkan titik ekuiti sama yang berturutan
}
```

**Mesej payload:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // lihat trade_stats
  repeated EquityPointData charts = 2;         // lihat equity_history
  repeated TradeHistoryItemData trades = 3;    // dagangan tertutup
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `from_time` | datetime, pilihan | Permulaan tetingkap; disirikan kepada rentetan ISO-8601. Tinggalkan untuk sejarah penuh. |
| `exclude_same_bars` | bool, pilihan | Gabungkan titik ekuiti sama yang berturutan untuk mengecilkan `charts`. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `StatsWithChartsData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `stats` | `StatsData` | Statistik utama — lihat [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | Titik lengkung ekuiti — lihat [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | Dagangan tertutup |
| `open_trades` | `list[TradeHistoryItemData]` | Dagangan yang sedang terbuka |

Setiap `TradeHistoryItemData`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `ticket` | `int` | Tiket dagangan |
| `symbol` | `str` | Simbol |
| `is_buy` | `bool` | True = beli, False = jual |
| `lots` | `float` | Volum |
| `open_price` / `close_price` | `float` | Harga masuk / keluar |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Masa masuk / keluar |
| `profit` | `float` | Keuntungan dagangan (tidak termasuk komisen/swap) |
| `commission` / `swap` | `float` | Kos |
| `comment` | `str` | Komen pesanan |

---

## 🧩 Nota & Petua

* **Satu panggilan, tiga paparan.** `stats` ialah ringkasan, `charts` ialah lengkung, `trades`/`open_trades` ialah baris mentah — semuanya kekal konsisten kerana ini satu gambaran pada satu ketika.
* **Hasil bersih bagi setiap dagangan** ialah `profit + commission + swap` (komisen dan swap biasanya negatif). Jangan lupa kos apabila menjumlahkan.
* **`is_buy` ialah sisi** — tiada enum jenis pesanan yang berasingan di sini; `True` = long, `False` = short.
* **Boleh menjadi besar.** `charts` dan `trades` membesar dengan usia akaun — skop dengan `from_time` dan `exclude_same_bars=True` untuk lengkung.
* **Utamakan ini berbanding tiga panggilan** apabila anda memerlukan ketiga-tiganya bersama; gunakan kaedah individu apabila anda hanya memerlukan satu.

---

## 🔗 Contoh Penggunaan

### 1) Laporan penuh dalam satu pusingan pergi-balik

Tarik semuanya dan cetak pengepala laporan yang padat.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── Laporan ───────────────────────────────────")
    print(f" Faktor untung : {s.profit_factor:.2f}")
    print(f" Dagangan      : {s.trades}  (terbuka kini: {len(r.open_trades)})")
    print(f" Pertumbuhan   : {s.growth_percent:+.2f}%")
    print(f" Titik ekuiti  : {len(r.charts)}")
    print(f" Dagangan tutup: {len(r.trades)}")
```

### 2) Jadual dagangan tertutup terkini

Tunjukkan beberapa dagangan tertutup terakhir dengan sisi, saiz dan hasil bersih.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Tiket':>10} {'Sym':<8} {'Sisi':<5} {'Lot':>6} {'Bersih':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) Pendedahan terbuka sekarang

Ringkaskan dagangan terbuka semasa (kiraan, lot, P/L terapung) terus daripada `open_trades`.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"dagangan terbuka: {len(r.open_trades)} | lot: {lots:.2f} | terapung: {floating:+.2f}")
```

---

## ⚠️ Perangkap

* **Panggilan paling berat dalam kumpulan.** Ia memulangkan statistik + lengkung + setiap dagangan — skopkannya (`from_time`, `exclude_same_bars`) dan ringkaskan dan bukannya mengeluarkan semua baris.
* **Kos adalah berasingan.** `profit` tidak termasuk `commission` dan `swap`; tambahkannya untuk bersih sebenar.
* **Akaun kosong.** `trades`, `open_trades` dan `charts` semuanya boleh kosong — kawal sebelum mengindeks.

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (demo dengan sejarah).** `stats.trades` sama dengan `len(r.trades)` untuk tetingkap yang sama; `charts` tidak kosong.
* **Terbuka berbanding tertutup.** `len(open_trades)` sepadan dengan apa yang dilaporkan oleh [opened_orders](../2. Orders_History/opened_orders.md).
* **Konsistensi.** `stats` di sini sama dengan panggilan [trade_stats](trade_stats.md) yang berasingan pada `from_time` yang sama.

---

## 📚 Lihat juga

* [Ringkasan Akaun](account_summary.md)
* [Statistik Dagangan](trade_stats.md)
* [Ekstrem P/L Tidak Terealisasi](trade_unrealized_pl.md)
* [Lengkung Ekuiti](equity_history.md)

* **Kembali ke:** [Maklumat Akaun — Gambaran](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
