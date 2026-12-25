# Kurva Ekuitas

> Deret waktu titik saldo/ekuitas dengan drawdown berjalan — kurva ekuitas Anda, siap digambar atau diekspor.

**Informasi API:**

* **API tingkat rendah:** `MT4Account.equity_history(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 Intinya saja

* **Apa itu.** Daftar titik secara kronologis, masing-masing dengan saldo, ekuitas, drawdown berjalan, dan arus kas pada saat itu.
* **Mengapa Anda membutuhkannya.** Untuk menggambar kurva ekuitas, mengukur drawdown maksimum, atau mengekspor kinerja ke spreadsheet.
* **Kapan digunakan.** Pelaporan, pembuatan grafik, analisis drawdown.

---

## 🎯 Tujuan

* Saldo & ekuitas sepanjang waktu (kurvanya)
* Drawdown saldo/ekuitas berjalan (uang dan %)
* P/L terealisasi / belum terealisasi dan arus kas per titik
* Mengisi grafik, ekspor CSV, dan laporan risiko

---

## Tanda Tangan Metode

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // awal ISO-8601; kosong = riwayat penuh
  string from_utc = 2;          // awal ISO-8601 dalam UTC
  bool exclude_same_bars = 3;   // gabungkan titik berurutan yang sama
}
```

**Pesan payload:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // persen
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // persen
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // setoran/penarikan pada titik ini
}
```

---

## 🔽 Input

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `from_time` | datetime, opsional | Awal jendela; diserialisasi menjadi string ISO-8601. Hilangkan untuk riwayat penuh. |
| `exclude_same_bars` | bool, opsional | Gabungkan titik berurutan yang sama untuk memperkecil payload. |
| `deadline` | datetime, opsional | Batas waktu UTC absolut untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, opsional | Setel untuk membatalkan request. |

---

## ⬆️ Output — `EquityHistoryData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | Titik kurva ekuitas, berurutan menurut waktu |

Setiap `EquityPointData`:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Cap waktu titik (server / UTC) |
| `balance` | `float` | Saldo pada titik ini |
| `equity` | `float` | Ekuitas pada titik ini |
| `balance_drawdown_raw` / `_relative` | `float` | Drawdown saldo (uang / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Drawdown ekuitas (uang / %) |
| `realized_pl` | `float` | P/L terealisasi hingga titik ini |
| `unrealized_pl` | `float` | P/L mengambang pada titik ini |
| `cash_flow` | `float` | Setoran/penarikan yang diterapkan pada titik ini |

---

## 🧩 Catatan & Tips

* **Drawdown sudah dihitung sebelumnya.** Anda tidak perlu menurunkan puncak berjalan sendiri — `equity_drawdown_relative` sudah merupakan % di bawah high-water mark pada setiap titik.
* **`cash_flow` memisahkan setoran dari trading.** Lonjakan `balance` dengan `cash_flow` yang cocok adalah setoran/penarikan, bukan trade — kecualikan saat mengukur kinerja trading.
* **Payload ini bisa besar.** Akun yang sudah lama berjalan memiliki banyak titik; kirim `from_time` untuk membatasi jendela dan/atau `exclude_same_bars=True` untuk membuang rentang datar.
* **Cap waktu adalah Timestamp protobuf** — konversi dengan `.ToDatetime()`.
* **Berpasangan dengan [trade_stats](trade_stats.md).** Gunakan `trade_stats` untuk rasio utama dan `equity_history` untuk kurva, atau [trade_stats_equity_history](trade_stats_equity_history.md) untuk mengambil keduanya sekaligus.

---

## 🔗 Contoh Penggunaan

### 1) Ekspor kurva ke CSV

Tulis kurva ekuitas agar Anda dapat menggambarnya di spreadsheet atau notebook.

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"menulis {len(data.points)} titik -> {path}")
```

### 2) Drawdown maksimum dari kurva

Temukan drawdown ekuitas terdalam dan kapan itu terjadi.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("tidak ada riwayat ekuitas")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"Drawdown ekuitas maks: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) pada {when:%Y-%m-%d %H:%M} UTC")
```

### 3) Hasil hanya dari trading (buang setoran)

Pisahkan kinerja trading dari setoran/penarikan menggunakan `cash_flow`.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"saldo {start:,.2f} -> {end:,.2f} | setoran/penarikan {net_cash:+,.2f} "
          f"| P/L trading {trading:+,.2f}")
    return trading
```

---

## ⚠️ Jebakan

* **Payload besar.** Riwayat penuh bisa besar — batasi dengan `from_time` dan/atau `exclude_same_bars=True`; cetak jumlahnya, bukan setiap titik.
* **Setoran memiringkan delta saldo mentah.** Gunakan `cash_flow` untuk mengisolasi P/L trading dari pendanaan akun.
* **Riwayat kosong.** Akun baru mengembalikan daftar `points` kosong — jaga sebelum mengindeks `points[0]` / `points[-1]`.

---

## 🧪 Saran Pengujian

* **Jalur sukses (demo dengan riwayat).** `points` tidak kosong dan berurutan menurut waktu; `equity_drawdown_relative >= 0` untuk setiap titik.
* **`exclude_same_bars`.** Panggilan yang digabung mengembalikan tidak lebih banyak titik daripada panggilan penuh.
* **Pembatasan jendela.** `from_time` yang baru-baru ini mengembalikan lebih sedikit titik daripada riwayat penuh.

---

## 📚 Lihat juga

* [Ringkasan Akun](account_summary.md)
* [Statistik Trade](trade_stats.md)
* [Ekstrem P/L Belum Terealisasi](trade_unrealized_pl.md)
* [Statistik + Ekuitas + Trade](trade_stats_equity_history.md)

* **Kembali ke:** [Informasi Akun — Gambaran Umum](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
