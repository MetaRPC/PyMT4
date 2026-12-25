# 🗺️ Peta Proyek PyMT4

> Seluruh proyek sebagai satu pohon beranotasi, lengkap dengan tautan. **Tautan mengarah ke *gambaran* bagian, tidak pernah ke halaman metode individual** — buka sebuah gambaran untuk menelusuri metodenya.

---

## 🧱 Tiga lapisan

PyMT4 dibangun dalam tiga lapisan yang terpisah. Kode Anda dapat masuk di tingkat mana pun.

| Lapisan | Sumber | Apa yang dilakukannya | Gambaran |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Kemudahan di atas Service: SL/TP berbasis pip, penentuan ukuran berbasis risiko, normalisasi harga/volume, trailing/breakeven, tutup/batal massal, watcher. | [Gambaran MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Pembungkus bertipe: tanda tangan yang ramah (timeframe string, mask, sort), data Python yang sudah dibongkar (tanpa proto mentah). Yang digunakan sebagian besar kode. | [Gambaran MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC low-level: request/reply proto, connect/sesi, koneksi ulang otomatis, streaming. Semua yang lain dibangun di atasnya. | [Gambaran MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Kode Anda  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  gateway MetaRPC → terminal MT4
```

---

## 🌳 Pohon repositori

- **`PyMT4/`** — akar repositori (lapisan SDK + proyek demo yang dapat dijalankan)
  - **`app/`** — lapisan mid/high-level
    - `MT4Service.py` — sumber **Lapisan 2** → [Gambaran MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — sumber **Lapisan 3** → [Gambaran MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (exception domain), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — lapisan gRPC low-level (vendored)
    - `mt4_account.py` — sumber **Lapisan 1** → [Gambaran MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stub gRPC / protobuf yang dihasilkan (kontrak mentah)
  - **`Strategy/`** — pustaka strategi (diimpor oleh contoh orkestrator)
    - **`orchestrator/`** — lima orkestrator → [Gambaran Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — preset strategi & risiko
  - **`examples/`** — demo yang dapat dijalankan (menu bernomor), diluncurkan dari `main.py`
    - `main.py` — menu interaktif / runner CLI → [Memulai](GETTING_STARTED.md)
    - **`0_common/`** — helper bersama (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (kredensial MT4 Anda) · pemeriksa protobuf (18) → [Pemeriksa Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [Gambaran MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [Gambaran MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [Gambaran MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Gambaran Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [Sandbox UserCode](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — situs dokumentasi ini (lihat peta di bawah)
  - `mkdocs.yml` — konfigurasi situs dokumentasi · `.github/workflows/` — CI

---

## 📚 Pohon dokumentasi

- **`docs/`**
  - [Beranda](../index.md) — halaman landing
  - **`All_Guides/`** — panduan (Memulai, Proyek Pertama Anda, Glosarium, Sinkron vs Asinkron, Streaming gRPC, ENUM, Kode Hasil, …); jelajahi di navigasi kiri atau di [situs dokumentasi](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — dokumentasi gRPC low-level → [gambaran](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(halaman per metode di dalamnya)*
  - **`MT4Service/`** — dokumentasi pembungkus bertipe → [gambaran](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(halaman per grup di dalamnya)*
  - **`MT4Sugar/`** — dokumentasi API kemudahan → [gambaran](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(halaman per grup di dalamnya)*
  - **`Strategies/`** — orkestrator → [gambaran](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(halaman per strategi di dalamnya)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — aset & tema

> Folder `MT4Account/`, `MT4Service/`, `MT4Sugar/` dan `Strategies/` menyimpan halaman detail. Secara desain, peta ini hanya menautkan **gambaran** mereka — setiap gambaran adalah indeks ke halamannya sendiri.

---

## 🎯 Lapisan mana yang sebaiknya Anda gunakan?

- **Sebagian besar aplikasi trading → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** SL/TP berbasis pip, penentuan ukuran risiko, dan normalisasi otomatis melindungi Anda dari penolakan off-quote dan volume tidak valid.
- **Eksekusi kustom → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** Panggilan bertipe saat Anda mengelola penentuan ukuran/normalisasi sendiri.
- **Kontrol tingkat protokol → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** Struktur proto mentah dan stream.
