# Lengkung Ekuiti

> Siri masa titik baki/ekuiti dengan drawdown berjalan — lengkung ekuiti anda, sedia untuk dicarta atau dieksport.

**Maklumat API:**

* **Low-level API:** `MT4Account.equity_history(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 Perkara penting sahaja

* **Apa ini.** Senarai titik mengikut kronologi, setiap satu dengan baki, ekuiti, drawdown berjalan dan aliran tunai pada ketika itu.
* **Mengapa anda memerlukannya.** Untuk memplot lengkung ekuiti, mengukur drawdown maksimum, atau mengeksport prestasi kepada hamparan.
* **Bila digunakan.** Pelaporan, pencartaan, analisis drawdown.

---

## 🎯 Tujuan

* Baki & ekuiti merentas masa (lengkung)
* Drawdown baki/ekuiti berjalan (wang dan %)
* P/L terealisasi / tidak terealisasi dan aliran tunai bagi setiap titik
* Suapkan carta, eksport CSV dan laporan risiko

---

## Tandatangan kaedah

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // mula ISO-8601; kosong = sejarah penuh
  string from_utc = 2;          // mula ISO-8601 dalam UTC
  bool exclude_same_bars = 3;   // gabungkan titik sama yang berturutan
}
```

**Mesej payload:**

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
  double balance_drawdown_relative = 6;   // peratus
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // peratus
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // deposit/pengeluaran pada titik ini
}
```

---

## 🔽 Input

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `from_time` | datetime, pilihan | Permulaan tetingkap; disirikan kepada rentetan ISO-8601. Tinggalkan untuk sejarah penuh. |
| `exclude_same_bars` | bool, pilihan | Gabungkan titik sama yang berturutan untuk mengecilkan payload. |
| `deadline` | datetime, pilihan | Tarikh akhir UTC mutlak untuk panggilan gRPC. |
| `cancellation_event` | asyncio.Event, pilihan | Tetapkan untuk membatalkan permintaan. |

---

## ⬆️ Output — `EquityHistoryData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | Titik lengkung ekuiti, mengikut susunan masa |

Setiap `EquityPointData`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | Cap masa titik (pelayan / UTC) |
| `balance` | `float` | Baki pada titik ini |
| `equity` | `float` | Ekuiti pada titik ini |
| `balance_drawdown_raw` / `_relative` | `float` | Drawdown baki (wang / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Drawdown ekuiti (wang / %) |
| `realized_pl` | `float` | P/L terealisasi sehingga titik ini |
| `unrealized_pl` | `float` | P/L terapung pada titik ini |
| `cash_flow` | `float` | Deposit/pengeluaran yang digunakan pada titik ini |

---

## 🧩 Nota & Petua

* **Drawdown telah dikira terlebih dahulu.** Anda tidak perlu menerbitkan puncak berjalan sendiri — `equity_drawdown_relative` sudah pun ialah % di bawah paras tertinggi pada setiap titik.
* **`cash_flow` memisahkan deposit daripada dagangan.** Lonjakan `balance` dengan `cash_flow` yang sepadan ialah deposit/pengeluaran, bukan dagangan — kecualikan apabila mengukur prestasi dagangan.
* **Payload ini boleh menjadi besar.** Akaun yang lama mempunyai banyak titik; hantar `from_time` untuk menskop tetingkap dan/atau `exclude_same_bars=True` untuk menggugurkan regangan rata.
* **Cap masa ialah Timestamp protobuf** — tukar dengan `.ToDatetime()`.
* **Berpasangan dengan [trade_stats](trade_stats.md).** Gunakan `trade_stats` untuk nisbah utama dan `equity_history` untuk lengkung, atau [trade_stats_equity_history](trade_stats_equity_history.md) untuk mendapatkan kedua-duanya sekaligus.

---

## 🔗 Contoh Penggunaan

### 1) Eksport lengkung kepada CSV

Keluarkan lengkung ekuiti supaya anda boleh mencartanya dalam hamparan atau buku nota, kerana data ini sedia untuk dieksport.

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

### 2) Drawdown maksimum daripada lengkung

Cari drawdown ekuiti yang paling dalam dan bila ia berlaku.

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("tiada sejarah ekuiti")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"Drawdown ekuiti maks: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) pada {when:%Y-%m-%d %H:%M} UTC")
```

### 3) Hasil dagangan sahaja (buang deposit)

Pisahkan prestasi dagangan daripada deposit/pengeluaran menggunakan `cash_flow`.

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"baki {start:,.2f} -> {end:,.2f} | deposit/pengeluaran {net_cash:+,.2f} "
          f"| P/L dagangan {trading:+,.2f}")
    return trading
```

---

## ⚠️ Perangkap

* **Payload besar.** Sejarah penuh boleh menjadi besar — skop dengan `from_time` dan/atau `exclude_same_bars=True`; cetak kiraan dan bukannya setiap titik.
* **Deposit memesongkan delta baki mentah.** Gunakan `cash_flow` untuk mengasingkan P/L dagangan daripada pembiayaan akaun.
* **Sejarah kosong.** Akaun baharu memulangkan senarai `points` yang kosong — kawal sebelum mengindeks `points[0]` / `points[-1]`.

---

## 🧪 Cadangan Ujian

* **Laluan berjaya (demo dengan sejarah).** `points` tidak kosong dan disusun mengikut masa; `equity_drawdown_relative >= 0` bagi setiap titik.
* **`exclude_same_bars`.** Panggilan yang digabungkan tidak memulangkan lebih banyak titik daripada panggilan penuh.
* **Tetingkap.** `from_time` yang terkini memulangkan lebih sedikit titik daripada sejarah penuh.

---

## 📚 Lihat juga

* [Ringkasan Akaun](account_summary.md)
* [Statistik Dagangan](trade_stats.md)
* [Ekstrem P/L Tidak Terealisasi](trade_unrealized_pl.md)
* [Statistik + Ekuiti + Dagangan](trade_stats_equity_history.md)

* **Kembali ke:** [Maklumat Akaun — Gambaran](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
