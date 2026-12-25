# Panduan Permulaan dengan PyMT4

> **Persediaan Pantas & Gambaran** - Mula mengautomasikan dagangan anda dengan PyMT4 (Python untuk MetaTrader 4) dalam beberapa minit.

---

## 🎯 Apakah PyMT4?

**PyMT4** ialah pustaka klien Python yang sedia untuk pengeluaran dan selamat jenis untuk berinteraksi dengan terminal **MetaTrader 4** melalui **gRPC** berprestasi tinggi. Ia menghapuskan wrapper DLL C++ yang kompleks dan menyediakan dagangan berprogram yang langsung serta boleh dipercayai.

### 🌟 Kelebihan Utama
-  **Daya Pemprosesan Tinggi**: Penstriman gRPC asli untuk tick harga sub-milisaat dan pelaksanaan dagangan.
-  **Seni Bina Tiga Lapisan**: gRPC low-level (`MT4Account`), kaedah wrapper bertaip (`MT4Service`), dan kemudahan high-level (`MT4Sugar`).
-  **Sambungan Berdaya Tahan**: Sambung semula automatik, exponential backoff, dan pemulihan saluran yang telus.
-  **Sedia untuk Pengeluaran**: Disahkan sepenuhnya merentas akaun institusi, sistem dana lindung nilai, dan bot runcit automatik.

---

## 📦 Pemasangan

Pasang PyMT4 melalui pengurus pakej Python standard anda:

```bash
pip install MetaRpcMT4
```

---

## 🔑 Kunci API & Pengesahan

Menyambung ke titik akhir pengeluaran MetaRPC (`mt4.mrpc.pro:443`) memerlukan kunci API:

1. **Daftar**: Cipta akaun secara percuma di [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. **Jana Kunci API**: Dalam papan pemuka Portal MetaRPC anda di [https://mrpc.pro/my](https://mrpc.pro/my), pergi ke **API Keys** untuk menjana dan menyalin token API peribadi anda.
3. **Konfigurasikan Sambungan**: Hantar kunci API / token anda bersama alamat pelayan (`mt4.mrpc.pro:443`) dalam tetapan sambungan anda.

---

## 🆔 ID Akaun Automatik & Pengesahan

Titik akhir MetaRPC memerlukan pengesahan dan pengurusan sesi:
1. **`APIKey`**: Token pengesahan peribadi anda daripada [https://mrpc.pro/my](https://mrpc.pro/my) (diperoleh dengan mendaftar di [https://mrpc.pro/signup](https://mrpc.pro/signup)). Dihantar dalam pengepala `APIKey`.
2. **`id`**: GUID sesi terminal yang dipulangkan oleh `Connect` / `ConnectEx` (`terminalInstanceGuid`).

> 💡 **Automasi Lancar**: Anda tidak perlu memanggil `GetId` atau memberikan pengepala `id` semasa bersambung. Pelayan menjana GUID sesi secara automatik apabila sambungan dibuat dan memulangkannya kepada pemanggil. SDK secara automatik menangkap ID sesi ini dan melampirkannya bersama `APIKey` anda pada semua permintaan dan langganan penstriman seterusnya.

## 🔌 Contoh Sambungan Minimum

Beginilah mudahnya untuk memulakan `MT4Account`, bersambung ke terminal MetaTrader anda, dan mendapatkan baki akaun anda:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"Baki: {summary.account_balance}, Ekuiti: {summary.account_equity}")
```

---

## 🗺️ Peta Jalan Dokumentasi

Untuk memanfaatkan PyMT4 sepenuhnya, ikuti susunan bacaan yang dicadangkan ini:

1.  **[Projek Pertama Anda](Your_First_Project.md)** - Bina dan jalankan projek yang berfungsi dalam 10 minit.
2.  **[Peta Projek](PROJECT_MAP.md)** - Fahami 3 lapisan seni bina dan aliran interaksi.
3.  **[Glosari](GLOSSARY.md)** - Istilah penting MetaTrader 4 dan dagangan algoritma.
4.  **[MT4 untuk Pemula](MT4_For_Beginners.md)** - Panduan persediaan terminal dan akaun demo langkah demi langkah.
5.  **[Pengurusan Stream gRPC](GRPC_STREAM_MANAGEMENT.md)** - Langgan tick, peristiwa dagangan, dan kemas kini tiket pesanan / keuntungan.
6.  **[Kod Pulangan](RETURN_CODES_REFERENCE.md)** - Rujukan lengkap kod pulangan broker dan gateway.
