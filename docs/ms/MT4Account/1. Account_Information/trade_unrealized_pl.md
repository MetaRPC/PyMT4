# Ekstrem P/L Tidak Terealisasi

> Bagi setiap pesanan terbuka, **P/L terapung terbaik dan terburuk** yang dicapainya (bersama cap masa) — data anjakan MFE / MAE klasik.

**Maklumat API:**

* **Low-level API:** `MT4Account.trade_unrealized_pl(...)` (ditakrifkan dalam `package/MetaRpcMT4/mt4_account.py`)
* **Perkhidmatan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 Perkara penting sahaja

* **Apa ini.** Bagi setiap pesanan terbuka, P/L terapung maksimum yang menguntungkan (`max_unrealized_pl`) dan maksimum yang merugikan (`min_unrealized_pl`) yang dicapai sejak ia dibuka, setiap satu dengan cap masa.
* **Mengapa anda memerlukannya.** Analisis MFE/MAE — sejauh mana dagangan berjalan memihak kepada anda sebelum anda keluar, dan sedalam mana ia menjunam sebelum pulih, kerana ini membantu menala stop.
* **Bila digunakan.** Menala peletakan stop-loss / take-profit dan logik trailing daripada tingkah laku sebenar.

---

## 🎯 Tujuan

* Lihat keuntungan puncak yang dicapai oleh setiap pesanan terbuka (MFE)
* Lihat drawdown paling dalam yang dilalui oleh setiap pesanan terbuka (MAE)
* Cap masa kedua-dua ekstrem (pelayan dan UTC)
* Pandu keputusan SL/TP dan trailing yang berasaskan data

---

## Tandatangan kaedah

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Mesej permintaan:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // mula ISO-8601; kosong = sejarah penuh
  string from_utc = 2;   // mula ISO-8601 dalam UTC
}
```

**Mesej payload:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // bila keuntungan puncak dicapai
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — P/L terapung terbaik
  Timestamp min_unrealized_time = 6;      // bila kerugian paling dalam dicapai
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — P/L terapung terburuk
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

## ⬆️ Output — `TradeUnrealizedPLData`

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | Satu entri bagi setiap pesanan dengan data anjakan |

Setiap `TradeUnrealizedExtremaData`:

| Medan | Jenis Python | Penerangan |
|-------|-------------|-------------|
| `ticket` | `int` | Tiket pesanan |
| `symbol` | `str` | Simbol |
| `max_unrealized_pl` | `float` | **MFE** — P/L terapung tertinggi yang dicapai |
| `max_unrealized_time` / `_utc` | `datetime` | Bila MFE berlaku (pelayan / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — P/L terapung terendah yang dicapai |
| `min_unrealized_time` / `_utc` | `datetime` | Bila MAE berlaku (pelayan / UTC) |

---

## 🧩 Nota & Petua

* **MFE berbanding MAE.** `max_unrealized_pl` ialah sejauh mana dagangan menjadi baik (Maximum Favorable Excursion); `min_unrealized_pl` ialah sejauh mana ia menjadi buruk (Maximum Adverse Excursion). Kedua-duanya ialah nilai *terapung* yang dilihat semasa pesanan terbuka, bukan hasil terealisasi.
* **Gunakan untuk mensaiz stop.** Jika pemenang lazimnya menjunam kepada −15 pips (MAE) sebelum berjalan, stop −10 pip terlalu ketat. Jika MFE jauh melebihi keluar sebenar anda, TP anda meninggalkan wang di atas meja.
* **Tanda penting.** `max_unrealized_pl` biasanya ≥ 0 dan `min_unrealized_pl` biasanya ≤ 0, tetapi dagangan yang tidak pernah dalam keuntungan boleh mempunyai MFE negatif — jangan anggap ia positif.
* **Cap masa ialah Timestamp protobuf** — tukar dengan `.ToDatetime()`.
* **`from_time` menskop set**; tinggalkan untuk semua yang tersedia.

---

## 🔗 Contoh Penggunaan

### 1) Jadual MFE / MAE

Tunjukkan, bagi setiap pesanan, sejauh mana ia berjalan memihak kepada anda dan sedalam mana ia menjunam.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Tiket':>10} {'Simbol':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) Adakah stop saya terlalu ketat?

Cari pemenang yang mula-mula jatuh ke bawah air — MAE mereka memberitahu jarak stop yang sebenarnya mereka perlukan.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # paling dalam dahulu
    print(f"{len(deep)} pesanan menjunam di bawah {threshold:.2f} sebelum sekarang:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} pada {when:%Y-%m-%d %H:%M}")
```

### 3) Pengesan pengembalian keuntungan

Serlahkan pesanan yang mencapai puncak yang kukuh — calon apabila trailing stop atau TP yang lebih awal akan mengunci lebih banyak.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: memuncak pada {e.max_unrealized_pl:.2f} "
                  f"(terburuk {e.min_unrealized_pl:.2f}) — semak keluar/trailing")
```

---

## ⚠️ Perangkap

* **Pesanan terbuka sahaja.** Ekstrem ini menerangkan perjalanan setakat ini bagi pesanan yang sedang terbuka; untuk hasil dagangan tertutup, gunakan [orders_history](../2. Orders_History/orders_history.md) atau [trade_stats](trade_stats.md).
* **Terapung, bukan terealisasi.** MFE yang tinggi tidak bermaksud anda menangkapnya — itulah tepatnya tujuan semakan pengembalian.
* **Kosong apabila rata.** Tanpa pesanan terbuka, `extrema` kosong — kendalikan kes sifar.

---

## 🧪 Cadangan Ujian

* **Dengan pesanan terbuka.** `extrema` tidak kosong; bagi setiap entri `max_unrealized_pl >= min_unrealized_pl`.
* **Akaun rata.** Memulangkan senarai `extrema` yang kosong tanpa ralat.
* **Kewarasan cap masa.** `min_unrealized_time` / `max_unrealized_time` ditukar kepada datetime yang jatuh selepas masa buka pesanan.

---

## 📚 Lihat juga

* [Ringkasan Akaun](account_summary.md)
* [Statistik Dagangan](trade_stats.md)
* [Lengkung Ekuiti](equity_history.md)
* [Statistik + Ekuiti + Dagangan](trade_stats_equity_history.md)

* **Kembali ke:** [Maklumat Akaun — Gambaran](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
