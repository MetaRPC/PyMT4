# Statistik + Ekuitas + Trade

> Statistik, kurva ekuitas **dan** daftar trade — semua yang dibutuhkan laporan kinerja, dalam satu panggilan.

**Informasi API:**

* **API tingkat rendah:** `MT4Account.trade_stats_equity_history(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 Intinya saja

* **Apa itu.** Payload gabungan: `StatsData` yang sama seperti [trade_stats](trade_stats.md), `charts` ekuitas (titik yang sama seperti [equity_history](equity_history.md)), plus daftar trade tertutup dan terbuka.
* **Mengapa Anda membutuhkannya.** Bangun laporan lengkap (angka + kurva + trade) tanpa tiga panggilan terpisah.
* **Kapan digunakan.** Layar laporan/ekspor di mana Anda ingin semuanya konsisten dan dalam satu kali ambil.

---

## 🎯 Tujuan

* Statistik utama (`stats`)
* Titik kurva ekuitas (`charts`)
* Trade tertutup (`trades`) dan trade yang sedang terbuka (`open_trades`)
* Satu panggilan untuk laporan lengkap

---

## Tanda Tangan Metode

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // awal ISO-8601; kosong = riwayat penuh
  string from_utc = 2;          // awal ISO-8601 dalam UTC
  bool exclude_same_bars = 3;   // gabungkan titik ekuitas berurutan yang sama
}
```

**Pesan payload:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // lihat trade_stats
  repeated EquityPointData charts = 2;         // lihat equity_history
  repeated TradeHistoryItemData trades = 3;    // trade tertutup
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

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `from_time` | datetime, opsional | Awal jendela; diserialisasi menjadi string ISO-8601. Hilangkan untuk riwayat penuh. |
| `exclude_same_bars` | bool, opsional | Gabungkan titik ekuitas berurutan yang sama untuk memperkecil `charts`. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `StatsWithChartsData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `stats` | `StatsData` | Statistik utama — lihat [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | Titik kurva ekuitas — lihat [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | Trade tertutup |
| `open_trades` | `list[TradeHistoryItemData]` | Trade yang sedang terbuka |

Setiap `TradeHistoryItemData`:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `ticket` | `int` | Tiket trade |
| `symbol` | `str` | Simbol |
| `is_buy` | `bool` | True = buy, False = sell |
| `lots` | `float` | Volume |
| `open_price` / `close_price` | `float` | Harga masuk / keluar |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | Waktu masuk / keluar |
| `profit` | `float` | Profit trade (tidak termasuk komisi/swap) |
| `commission` / `swap` | `float` | Biaya |
| `comment` | `str` | Komentar order |

---

## 🧩 Catatan & Tips

* **Satu panggilan, tiga tampilan.** `stats` adalah ringkasan, `charts` adalah kurva, `trades`/`open_trades` adalah baris mentah — semuanya tetap konsisten karena merupakan satu cuplikan.
* **Hasil bersih per trade** adalah `profit + commission + swap` (komisi dan swap biasanya negatif). Jangan lupakan biaya saat menjumlahkan.
* **`is_buy` adalah sisinya** — tidak ada enum tipe order terpisah di sini; `True` = long, `False` = short.
* **Bisa besar.** `charts` dan `trades` tumbuh seiring usia akun — batasi dengan `from_time` dan `exclude_same_bars=True` untuk kurva.
* **Lebih baik ini daripada tiga panggilan** saat Anda membutuhkan ketiganya bersama; gunakan metode individual saat Anda hanya membutuhkan satu.

---

## 🔗 Contoh Penggunaan

### 1) Laporan lengkap dalam satu panggilan

Tarik semuanya dan cetak header laporan yang ringkas.

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── Laporan ──────────────────────────────────")
    print(f" Profit factor : {s.profit_factor:.2f}")
    print(f" Trade         : {s.trades}  (terbuka sekarang: {len(r.open_trades)})")
    print(f" Pertumbuhan   : {s.growth_percent:+.2f}%")
    print(f" Titik ekuitas : {len(r.charts)}")
    print(f" Trade tertutup: {len(r.trades)}")
```

### 2) Tabel trade tertutup terbaru

Tampilkan beberapa trade tertutup terakhir dengan sisi, ukuran, dan hasil bersih.

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Tiket':>10} {'Sim':<8} {'Sisi':<5} {'Lot':>6} {'Bersih':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) Eksposur terbuka saat ini

Ringkas trade terbuka saat ini (jumlah, lot, P/L mengambang) langsung dari `open_trades`.

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"trade terbuka: {len(r.open_trades)} | lot: {lots:.2f} | mengambang: {floating:+.2f}")
```

---

## ⚠️ Jebakan

* **Panggilan terberat di grup ini.** Mengembalikan statistik + kurva + setiap trade — batasi (`from_time`, `exclude_same_bars`) dan rangkum, jangan cetak semua baris.
* **Biaya terpisah.** `profit` tidak termasuk `commission` dan `swap`; tambahkan keduanya untuk hasil bersih yang sebenarnya.
* **Akun kosong.** `trades`, `open_trades`, dan `charts` semuanya bisa kosong — jaga sebelum mengindeks.

---

## 🧪 Saran Pengujian

* **Jalur sukses (demo dengan riwayat).** `stats.trades` sama dengan `len(r.trades)` untuk jendela yang sama; `charts` tidak kosong.
* **Terbuka vs tertutup.** `len(open_trades)` cocok dengan yang dilaporkan [opened_orders](../2. Orders_History/opened_orders.md).
* **Konsistensi.** `stats` di sini sama dengan panggilan [trade_stats](trade_stats.md) terpisah pada `from_time` yang sama.

---

## 📚 Lihat juga

* [Ringkasan Akun](account_summary.md)
* [Statistik Trade](trade_stats.md)
* [Ekstrem P/L Belum Terealisasi](trade_unrealized_pl.md)
* [Kurva Ekuitas](equity_history.md)

* **Kembali ke:** [Informasi Akun — Gambaran Umum](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
