# Ekstrem P/L Belum Terealisasi

> Untuk setiap order terbuka, **P/L mengambang terbaik dan terburuk** yang pernah dicapainya (beserta cap waktu) — data ekskursi MFE / MAE klasik.

**Informasi API:**

* **API tingkat rendah:** `MT4Account.trade_unrealized_pl(...)` (didefinisikan di `package/MetaRpcMT4/mt4_account.py`)
* **Layanan gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 Intinya saja

* **Apa itu.** Per order terbuka, P/L mengambang maksimum yang menguntungkan (`max_unrealized_pl`) dan maksimum yang merugikan (`min_unrealized_pl`) yang dicapai sejak dibuka, masing-masing dengan cap waktu.
* **Mengapa Anda membutuhkannya.** Analisis MFE/MAE — seberapa jauh trade berjalan menguntungkan sebelum Anda keluar, dan seberapa dalam mereka turun sebelum pulih.
* **Kapan digunakan.** Menyetel penempatan stop-loss / take-profit dan logika trailing dari perilaku nyata.

---

## 🎯 Tujuan

* Melihat puncak profit yang dicapai setiap order terbuka (MFE)
* Melihat drawdown terdalam yang dilalui setiap order terbuka (MAE)
* Cap waktu kedua ekstrem (server dan UTC)
* Mendorong keputusan SL/TP dan trailing yang berbasis data

---

## Tanda Tangan Metode

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Pesan request:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // awal ISO-8601; kosong = riwayat penuh
  string from_utc = 2;   // awal ISO-8601 dalam UTC
}
```

**Pesan payload:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // kapan puncak profit tercapai
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — P/L mengambang terbaik
  Timestamp min_unrealized_time = 6;      // kapan kerugian terdalam tercapai
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — P/L mengambang terburuk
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

## ⬆️ Output — `TradeUnrealizedPLData`

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | Satu entri per order dengan data ekskursi |

Setiap `TradeUnrealizedExtremaData`:

| Field | Tipe Python | Deskripsi |
|-------|-------------|-------------|
| `ticket` | `int` | Tiket order |
| `symbol` | `str` | Simbol |
| `max_unrealized_pl` | `float` | **MFE** — P/L mengambang tertinggi yang dicapai |
| `max_unrealized_time` / `_utc` | `datetime` | Kapan MFE terjadi (server / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — P/L mengambang terendah yang dicapai |
| `min_unrealized_time` / `_utc` | `datetime` | Kapan MAE terjadi (server / UTC) |

---

## 🧩 Catatan & Tips

* **MFE vs MAE.** `max_unrealized_pl` adalah seberapa baik trade itu (Maximum Favorable Excursion); `min_unrealized_pl` adalah seberapa buruk trade itu (Maximum Adverse Excursion). Keduanya adalah nilai *mengambang* yang terlihat saat order terbuka, bukan hasil terealisasi.
* **Gunakan untuk menentukan ukuran stop.** Jika pemenang rutin turun ke −15 pip (MAE) sebelum berjalan, stop −10 pip terlalu ketat. Jika MFE jauh melebihi keluar aktual Anda, TP Anda meninggalkan uang di meja.
* **Tanda penting.** `max_unrealized_pl` biasanya ≥ 0 dan `min_unrealized_pl` biasanya ≤ 0, tetapi trade yang tidak pernah profit dapat memiliki MFE negatif — jangan asumsikan positif.
* **Cap waktu adalah Timestamp protobuf** — konversi dengan `.ToDatetime()`.
* **`from_time` membatasi himpunan**; hilangkan untuk semua yang tersedia.

---

## 🔗 Contoh Penggunaan

### 1) Tabel MFE / MAE

Tampilkan, per order, seberapa jauh berjalan menguntungkan dan seberapa dalam turun.

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Tiket':>10} {'Simbol':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) Apakah stop saya terlalu ketat?

Temukan pemenang yang sempat merugi — MAE mereka memberi tahu jarak stop yang sebenarnya dibutuhkan.

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # terdalam dulu
    print(f"{len(deep)} order turun di bawah {threshold:.2f} sebelum sekarang:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} pada {when:%Y-%m-%d %H:%M}")
```

### 3) Pendeteksi pengembalian profit

Soroti order yang mencapai puncak yang solid — kandidat di mana trailing stop atau TP lebih awal akan mengunci lebih banyak.

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: puncak pada {e.max_unrealized_pl:.2f} "
                  f"(terburuk {e.min_unrealized_pl:.2f}) — tinjau keluar/trailing")
```

---

## ⚠️ Jebakan

* **Hanya order terbuka.** Ekstrem ini menggambarkan perjalanan order yang sedang terbuka sejauh ini; untuk hasil trade tertutup gunakan [orders_history](../2. Orders_History/orders_history.md) atau [trade_stats](trade_stats.md).
* **Mengambang, bukan terealisasi.** MFE tinggi tidak berarti Anda menangkapnya — itulah inti pemeriksaan pengembalian profit.
* **Kosong saat flat.** Tanpa order terbuka, `extrema` kosong — tangani kasus nol.

---

## 🧪 Saran Pengujian

* **Dengan order terbuka.** `extrema` tidak kosong; untuk setiap entri `max_unrealized_pl >= min_unrealized_pl`.
* **Akun flat.** Mengembalikan daftar `extrema` kosong tanpa error.
* **Kewajaran cap waktu.** `min_unrealized_time` / `max_unrealized_time` dikonversi menjadi datetime yang jatuh setelah waktu buka order.

---

## 📚 Lihat juga

* [Ringkasan Akun](account_summary.md)
* [Statistik Trade](trade_stats.md)
* [Kurva Ekuitas](equity_history.md)
* [Statistik + Ekuitas + Trade](trade_stats_equity_history.md)

* **Kembali ke:** [Informasi Akun — Gambaran Umum](Account_Information.Overview.md) · [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
