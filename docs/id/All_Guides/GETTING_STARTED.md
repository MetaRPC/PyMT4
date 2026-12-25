# Memulai dengan PyMT4

> **Pengaturan Cepat & Gambaran Umum** - Mulai otomatisasi trading Anda dengan PyMT4 (Python untuk MetaTrader 4) dalam hitungan menit.

---

## 🎯 Apa itu PyMT4?

**PyMT4** adalah pustaka klien Python kelas industri yang aman tipe untuk berinteraksi dengan terminal **MetaTrader 4** melalui **gRPC** berkinerja tinggi. Pustaka ini menghilangkan pembungkus DLL C++ yang rumit dan menyediakan trading programatik yang langsung serta andal.

### 🌟 Keunggulan Utama
-  **Throughput Tinggi**: Streaming gRPC native untuk tick harga sub-milidetik dan eksekusi trade.
-  **Arsitektur Tiga Lapisan**: gRPC low-level (`MT4Account`), metode pembungkus bertipe (`MT4Service`), dan kemudahan high-level (`MT4Sugar`).
-  **Koneksi Tangguh**: Koneksi ulang otomatis, backoff eksponensial, dan pemulihan kanal yang transparan.
-  **Siap Produksi**: Terverifikasi penuh pada akun institusional, sistem hedge fund, dan bot ritel otomatis.

---

## 📦 Instalasi

Instal PyMT4 melalui pengelola paket Python standar Anda:

```bash
pip install MetaRpcMT4
```

---

## 🔑 Kunci API & Autentikasi

Menghubungkan ke endpoint produksi MetaRPC (`mt4.mrpc.pro:443`) memerlukan kunci API:

1. **Daftar**: Buat akun secara gratis di [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. **Buat Kunci API**: Di dashboard Portal MetaRPC Anda di [https://mrpc.pro/my](https://mrpc.pro/my), buka **API Keys** untuk membuat dan menyalin token API pribadi Anda.
3. **Konfigurasi Koneksi**: Sertakan kunci API / token Anda bersama alamat server (`mt4.mrpc.pro:443`) dalam pengaturan koneksi.

---

## 🆔 ID Akun Otomatis & Autentikasi

Endpoint MetaRPC memerlukan autentikasi dan manajemen sesi:
1. **`APIKey`**: Token autentikasi pribadi Anda dari [https://mrpc.pro/my](https://mrpc.pro/my) (diperoleh dengan mendaftar di [https://mrpc.pro/signup](https://mrpc.pro/signup)). Dikirim di header `APIKey`.
2. **`id`**: GUID sesi terminal yang dikembalikan oleh `Connect` / `ConnectEx` (`terminalInstanceGuid`).

> 💡 **Otomatisasi Tanpa Hambatan**: Anda tidak perlu memanggil `GetId` atau menyediakan header `id` saat terhubung. Server secara otomatis membuat GUID sesi saat koneksi dan mengembalikannya kepada pemanggil. SDK secara otomatis menangkap Session ID ini dan melampirkannya bersama `APIKey` Anda ke semua permintaan dan langganan streaming berikutnya.

## 🔌 Contoh Koneksi Minimal

Berikut betapa mudahnya menginisialisasi `MT4Account`, terhubung ke terminal MetaTrader Anda, dan mengambil saldo akun:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"Saldo: {summary.account_balance}, Ekuitas: {summary.account_equity}")
```

---

## 🗺️ Peta Jalan Dokumentasi

Untuk memanfaatkan PyMT4 secara maksimal, ikuti urutan bacaan yang disarankan ini:

1.  **[Proyek Pertama Anda](Your_First_Project.md)** - Bangun dan jalankan proyek yang berfungsi dalam 10 menit.
2.  **[Peta Proyek](PROJECT_MAP.md)** - Pahami 3 lapisan arsitektur dan alur interaksi.
3.  **[Glosarium](GLOSSARY.md)** - Istilah penting MetaTrader 4 dan trading algoritmik.
4.  **[MT4 untuk Pemula](MT4_For_Beginners.md)** - Panduan langkah demi langkah pengaturan terminal dan akun demo.
5.  **[Streaming gRPC](GRPC_STREAM_MANAGEMENT.md)** - Berlangganan tick, peristiwa trade, serta pembaruan tiket order / profit.
6.  **[Kode Hasil](RETURN_CODES_REFERENCE.md)** - Referensi lengkap kode hasil broker dan gateway.
