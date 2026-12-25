# 🗺️ Peta Projek PyMT4

> Keseluruhan projek sebagai satu pepohon beranotasi, dengan pautan. **Pautan menghala ke *gambaran* seksyen, dan bukan ke halaman kaedah individu** — buka gambaran untuk menelusuri kaedahnya.

---

## 🧱 Tiga lapisan

PyMT4 dibina dalam tiga lapisan yang terpisah. Kod anda boleh masuk pada mana-mana tahap.

| Lapisan | Sumber | Apa yang dilakukannya | Gambaran |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Kemudahan di atas Service: SL/TP berasaskan pip, saiz berasaskan risiko, penormalan harga/volum, trailing/breakeven, tutup/batal kelompok, watcher. | [Gambaran MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Facade bertaip: tandatangan mesra (timeframe rentetan, topeng, isihan), data Python yang dibuka (tiada proto mentah). Inilah yang digunakan oleh kebanyakan kod. | [Gambaran MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC low-level: permintaan/balasan proto, sambung/sesi, sambung semula automatik, penstriman. Segala yang lain dibina di atasnya. | [Gambaran MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
Kod anda  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  gateway MetaRPC → terminal MT4
```

---

## 🌳 Pepohon repositori

- **`PyMT4/`** — akar repo (lapisan SDK + projek demo yang boleh dijalankan)
  - **`app/`** — lapisan mid-level / high-level
    - `MT4Service.py` — sumber **Lapisan 2** → [Gambaran MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — sumber **Lapisan 3** → [Gambaran MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (pengecualian domain), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — lapisan gRPC low-level (disertakan dalam repo)
    - `mt4_account.py` — sumber **Lapisan 1** → [Gambaran MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stub gRPC / protobuf yang dijana (kontrak mentah)
  - **`Strategy/`** — pustaka strategi (diimport oleh contoh orchestrator)
    - **`orchestrator/`** — lima orchestrator → [Gambaran Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — preset strategi & risiko
  - **`examples/`** — demo yang boleh dijalankan (menu bernombor), dilancarkan daripada `main.py`
    - `main.py` — menu interaktif / pelancar CLI → [Panduan Permulaan](GETTING_STARTED.md)
    - **`0_common/`** — pembantu dikongsi (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (kelayakan MT4 anda) · pemeriksa protobuf (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [Gambaran MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [Gambaran MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [Gambaran MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Gambaran Strategies](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [Panduan Sandbox Kod Pengguna](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — tapak dokumentasi ini (lihat peta di bawah)
  - `mkdocs.yml` — konfigurasi tapak dokumentasi · `.github/workflows/` — CI

---

## 📚 Pepohon dokumentasi

- **`docs/`**
  - [Laman Utama](../index.md) — halaman pendaratan
  - **`All_Guides/`** — panduan (Panduan Permulaan, Projek Pertama Anda, Glosari, Sync vs Async, Pengurusan Stream gRPC, ENUM, Kod Pulangan, …); layari dalam navigasi kiri atau di [tapak dokumentasi](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — dokumentasi gRPC low-level → [gambaran](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(halaman setiap kaedah di dalam)*
  - **`MT4Service/`** — dokumentasi facade bertaip → [gambaran](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(halaman setiap kumpulan di dalam)*
  - **`MT4Sugar/`** — dokumentasi API kemudahan → [gambaran](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(halaman setiap kumpulan di dalam)*
  - **`Strategies/`** — orchestrator → [gambaran](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(halaman setiap strategi di dalam)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — aset & tema

> Folder `MT4Account/`, `MT4Service/`, `MT4Sugar/` dan `Strategies/` menyimpan halaman terperinci. Mengikut reka bentuk, peta ini hanya memautkan **gambaran** mereka — setiap gambaran ialah indeks ke halaman masing-masing.

---

## 🎯 Lapisan yang mana patut anda gunakan?

- **Kebanyakan aplikasi dagangan → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** SL/TP berasaskan pip, saiz risiko dan penormalan automatik melindungi anda daripada penolakan off-quote dan volum tidak sah.
- **Pelaksanaan tersuai → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** Panggilan bertaip apabila anda mengurus saiz/penormalan sendiri.
- **Kawalan peringkat protokol → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** Struktur proto mentah dan strim.
