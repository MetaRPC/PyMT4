# MT4 untuk Pemula: Langkah Pertama Anda dalam Trading

Selamat datang! Panduan ini dirancang untuk pemula yang belum pernah bekerja dengan MetaTrader 4 atau trading. Kami akan memandu Anda melalui semua yang perlu diketahui untuk memulai.

---

## Apa itu MetaTrader 4 (MT4)?

**MetaTrader 4** adalah platform trading yang andal dan digunakan oleh jutaan trader di seluruh dunia. Platform ini memungkinkan Anda untuk:

- Trading forex, saham, komoditas, dan cryptocurrency
- Menganalisis pasar dengan grafik dan indikator
- Menjalankan strategi trading otomatis
- Memantau posisi Anda secara real-time

Anggap MT4 sebagai platform trading utama Anda untuk mengakses pasar keuangan. PyMT4 memungkinkan Anda mengendalikan platform ini secara programatik menggunakan Python.

---

## Akun Demo vs Live: Mulai dengan Aman

### Mengapa mulai dengan akun demo?

**Akun demo** adalah akun latihan tanpa risiko dengan uang virtual. Kami **sangat menyarankan** memulai dengan demo karena beberapa alasan:

- ✅ **Risiko nol** - berlatih dengan dana virtual (biasanya $10,000 - $100,000)
- ✅ **Kondisi pasar nyata** - harga langsung dan perilaku pasar
- ✅ **Pelajari platform** - pahami cara kerja MT4 sebelum mempertaruhkan uang sungguhan
- ✅ **Uji kode Anda** - sempurna untuk mengembangkan dan menguji aplikasi PyMT4 Anda

### Akun Live

**Akun live** menggunakan uang sungguhan Anda. Beralih ke trading live hanya ketika Anda:

- Memahami cara kerja MT4
- Telah menguji strategi Anda secara menyeluruh di demo
- Menyadari risiko yang terlibat

---

## Mulai Cepat: Membuat Akun Demo

Cara tercepat untuk memulai adalah membuat akun demo langsung melalui aplikasi terminal MT4.

### Langkah 1️⃣: Unduh dan Instal Terminal MT4

1. Kunjungi situs resmi MetaTrader 4: [https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. Unduh versi untuk sistem operasi Anda (Windows/Mac/Linux)

3. Instal aplikasinya

---

### Langkah 2️⃣: Jalankan MT4 dan Temukan Panel Navigator

Saat Anda membuka aplikasi MetaTrader 4, biasanya akan muncul jendela popup yang menawarkan untuk:

- Mendaftar ke komunitas MQL

- Membuka akun baru atau masuk ke akun yang sudah ada

Jika popup ini tidak muncul secara otomatis, Anda perlu menemukan panel **Navigator**.

![Lokasi Panel Navigator](../Guide_Images/1.%20NAV.png)


**Menemukan Panel Navigator:**

Panel **Navigator** biasanya terletak di **sisi kiri** layar, di bawah panel **Market Watch**.

**Di dalam panel Navigator** Anda akan melihat beberapa bagian:
- Accounts
- Subscriptions
- Indicators
- Expert Advisors
- Dan lainnya

---

### Langkah 3️⃣: Membuka Akun Demo Baru

1. Di panel **Navigator**, temukan bagian **Accounts**
2. **Klik kanan** pada "Accounts"
3. Pilih **"Open an account"** dari menu konteks

Ini akan membuka panel pencarian server broker.

---

### Langkah 4️⃣: Pilih Server Demo MetaQuotes

Di jendela pencarian broker, Anda akan melihat daftar server MT4 yang tersedia.

**Untuk akun demo pertama Anda, kami akan menggunakan opsi paling sederhana:**

- Cari **"MetaQuotes-Demo"** atau **"MetaQuotes Ltd"** dalam daftar
- Ini adalah server demo standar yang disediakan oleh pengembang MetaTrader
- Jika Anda tidak langsung melihatnya, gunakan kolom pencarian di bagian atas untuk menemukannya

**Pilih server MetaQuotes** dan klik **Next**.

![Pemilihan Server MetaQuotes](../Guide_Images/2.%20META.png)

---

### Langkah 5️⃣: Pemilihan Jenis Akun

Di layar berikutnya, Anda akan memiliki opsi:

- **Open a new demo account** (opsi teratas)
- Masuk ke akun yang sudah ada (demo atau live)

**Pilih "Open a new demo account"** dan klik **Next**.

![Buka Akun Demo Baru](../Guide_Images/3.%20OPEN.png)


---

### Langkah 6️⃣: Isi Informasi Pribadi Anda

Sekarang Anda akan melihat formulir yang meminta detail Anda:

- **Name**: Nama depan Anda
- **Last Name**: Nama belakang Anda
- **Email**: Alamat email Anda
- **Phone**: Opsional (dapat dilewati untuk demo)
- **Account Type**: Pilih pengaturan akun yang Anda inginkan
- **Deposit**: Jumlah virtual (misalnya, $10,000)
- **Leverage**: 1:100 adalah titik awal yang baik
- **Currency**: USD, EUR, dll.

**Centang kotak** untuk menyetujui syarat dan ketentuan, lalu klik **Next**.

![Formulir Informasi Pribadi](../Guide_Images/4.%20creator.png)

---

### Langkah 7️⃣: Simpan Kredensial Akun Anda

MT4 sekarang akan membuat akun demo Anda dan menampilkan kredensial Anda:

**Kredensial penting yang ditampilkan:**

- **Login**: Nomor akun Anda (misalnya, 591129415)
- **Password**: Kata sandi master Anda untuk trading
- **Investor Password**: Kata sandi hanya-baca (untuk pemantauan)
- **Server**: Nama server (misalnya, "MetaQuotes-Demo")

**⚠️ SANGAT PENTING**: **Simpan kredensial ini segera!** Anda akan membutuhkannya untuk:
- Masuk kembali ke MT4
- Mengonfigurasi PyMT4 di `examples/0_common/settings.json`

Klik **Finish** untuk menyelesaikan pembuatan akun.

![Kredensial Akun](../Guide_Images/5.%20OKK.png)

---

### Langkah 8️⃣: Konfigurasi PyMT4 dengan Kredensial Anda

Setelah Anda memiliki akun demo MT4, Anda perlu mengonfigurasi PyMT4 agar terhubung ke akun tersebut.

1. Buka proyek PyMT4 Anda
2. Navigasikan ke **`examples/0_common/settings.json`**
3. Isi kredensial yang baru saja Anda simpan:


```json
{
  "user": 591129415,
  "password": "YourPasswordHere",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

**Catatan penting:**

- **user**: Ganti dengan nomor login Anda
- **password**: Ganti dengan kata sandi Anda
- **mt_cluster**: Gunakan nama server yang tepat dari MT4 (misalnya, "MetaQuotes-Demo")
- **grpc_server**: Alamat gateway MetaRPC — biarkan seperti adanya untuk demo
- **api_key**: `"TRIAL"` berfungsi langsung (1 terminal per IP); gunakan kunci Anda dari [mrpc.pro/my](https://mrpc.pro/my) untuk menghapus batas tersebut

---

### Langkah 9️⃣: Verifikasi Koneksi MT4

Kembali ke terminal MT4:

1. MT4 seharusnya secara otomatis memasukkan Anda ke akun demo baru
2. Periksa **sudut kanan bawah** jendela terminal - Anda seharusnya melihat:
   - **Indikator koneksi hijau** (artinya terhubung ke server)
   - **Saldo akun Anda** (misalnya, $10,000)

**Anda sekarang siap untuk menguji!**

---

### Langkah 🔟: Mulai Menguji PyMT4

Setelah akun demo MT4 Anda dibuat dan `settings.json` dikonfigurasi, Anda dapat mulai menjalankan contoh:

```bash
# Navigasikan ke folder examples
cd examples

# Jalankan contoh pertama Anda
python main.py 1

# Atau jalankan secara interaktif
python main.py
```

Saat operasi trading terjadi, saldo akun demo Anda akan bertambah atau berkurang sesuai. **Bereksperimenlah dengan bebas** - ini uang virtual, jadi tidak ada risiko!

Semua trade yang dieksekusi oleh PyMT4 akan muncul di terminal MT4 Anda secara real-time.

---

## 🧩 Memahami Jenis Kata Sandi MT4

MT4 menggunakan **dua jenis kata sandi** untuk keamanan dan fleksibilitas:

### Kata Sandi Master (Kata Sandi Utama)

- **Akses penuh** ke akun trading Anda
- Dapat membuka/menutup trade, menyetor/menarik dana, mengubah pengaturan
- **Ini adalah kata sandi yang Anda buat** saat pendaftaran akun
- Gunakan kata sandi ini untuk:
  - Trading (termasuk aplikasi PyMT4)
  - Mengubah pengaturan akun
  - Menarik dana (akun live)

### Kata Sandi Investor (Kata Sandi Hanya-Baca)

- **Akses hanya-lihat** ke akun Anda
- Dapat melihat trade, saldo, riwayat - **tetapi tidak dapat trading**
- Berguna untuk:
  - Membagikan kinerja trading Anda kepada orang lain (investor, teman)
  - Memantau akun Anda tanpa risiko
  - Alat audit dan analitik

**Cara mendapatkan kata sandi investor Anda:**

1. Di MT4, buka **Tools → Options**
2. Pilih tab **Server**
3. Klik **Change** di samping "Investor Password"
4. Tetapkan kata sandi investor baru

---

## Memilih Broker (Opsional)

Meskipun Anda dapat menggunakan server demo MetaQuotes untuk latihan, Anda mungkin ingin memilih broker tertentu untuk:

- Trading live nanti
- Kondisi demo yang lebih baik (spread, instrumen)
- Dukungan regional tertentu

### Broker MT4 Populer:

**Catatan**: Ini bukan nasihat keuangan. Selalu lakukan riset sendiri sebelum memilih broker.

- **IC Markets** - Populer untuk forex dan spread rendah
- **Pepperstone** - Teregulasi dengan baik, ramah pemula
- **OANDA** - Reputasi kuat, menerima klien AS
- **XM** - Pembukaan akun mudah, banyak jenis akun
- **RoboForex** - Baik untuk trading otomatis
- **FxPro** - Kondisi trading demo yang sangat baik

### Yang perlu diperhatikan:

- ✅ **Regulasi** - Periksa apakah diregulasi oleh FCA, ASIC, CySEC, dll.

- ✅ **Dukungan MT4** - Pastikan mereka menawarkan MetaTrader 4 (bukan hanya MT5).

- ✅ **Akun Demo** - Demo gratis tanpa kedaluwarsa (meskipun akun demo biasanya bertahan 30 hari, lalu menjadi tidak aktif).

- ✅ **Spread yang Baik** - Spread lebih rendah = biaya trading lebih rendah.

- ✅ **Dukungan Pelanggan** - Dukungan yang responsif dalam bahasa Anda.

---


---

## Apa Selanjutnya?

Setelah Anda memiliki akun demo dan memahami dasarnya, Anda siap untuk:

### 1. Menyiapkan PyMT4

Ikuti panduan memulai utama kami untuk menghubungkan PyMT4 ke akun MT4 Anda:

👉 **[Memulai dengan PyMT4](GETTING_STARTED.md)**

### 2. Memahami Arsitektur API

PyMT4 dibangun dalam **tiga tingkat**, dari low-level hingga high-level. Anda dapat memilih dari mana memulai sesuai kebutuhan:

#### Tingkat 1: MT4Account (Fondasi gRPC Low-Level)
👉 **[Gambaran Utama MT4Account](../MT4Account/MT4Account.Master.Overview.md)**

- **Panggilan gRPC langsung** ke terminal MT4
- **Fondasi dari segalanya** - semua tingkat lain menggunakan ini secara internal
- Kontrol dan fleksibilitas maksimum
- Paling cocok untuk: Pengguna tingkat lanjut yang membutuhkan kontrol terperinci

#### Tingkat 2: MT4Service (Pembungkus Praktis)
👉 **[Gambaran Umum MT4Service](../MT4Service/MT4Service.Overview.md)**

- **Metode pembungkus** di atas panggilan gRPC MT4Account
- Penanganan error dan penguraian respons yang disederhanakan
- Lebih mudah digunakan daripada gRPC mentah
- Paling cocok untuk: Sebagian besar skenario trading umum

#### Tingkat 3: MT4Sugar (Helper High-Level)
👉 **[Gambaran API MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **Syntactic sugar** dan metode kemudahan
- Operasi yang dapat dirantai, default yang cerdas
- Paling intuitif dan ramah pemula
- Paling cocok untuk: Prototipe cepat dan strategi sederhana

---

## Pengingat Penting

### 🛡️ Keamanan

- **Jangan pernah membagikan kata sandi master Anda** kepada siapa pun
- Gunakan kata sandi investor untuk alat pemantauan/analitik
- Jaga kredensial Anda tetap aman (gunakan pengelola kata sandi)

### 📊 Manajemen Risiko

- Akun demo **tanpa risiko**, tetapi bentuk kebiasaan yang baik:
  - Selalu gunakan Stop Loss
  - Jangan mempertaruhkan lebih dari 1-2% per trade
  - Pahami perhitungan ukuran posisi

### 🧪 Pengujian

- Uji semua kode PyMT4 Anda **di demo terlebih dahulu**
- Verifikasi strategi selama berminggu-minggu/berbulan-bulan, bukan berhari-hari
- Paper trading (demo) tidak menjamin hasil live

### 📚 Edukasi

- Trading memiliki kurva belajar yang curam
- Fokus pada belajar, bukan mencari untung
- Pertimbangkan kursus, buku, dan komunitas

---

## Perintah Python yang Berguna

### Instalasi

```bash
# Instal paket PyMT4 beserta semua dependensinya
pip install MetaRpcMT4
```

### Menjalankan Contoh

```bash
# Navigasikan ke folder examples terlebih dahulu
cd examples

# Opsi 1: Jalankan contoh tertentu berdasarkan nomor
python main.py 1

# Opsi 2: Menu interaktif
python main.py

# Opsi 3: Jalankan file contoh secara langsung
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### Memeriksa Environment

```bash
# Verifikasi versi Python (memerlukan 3.8+)
python --version
```

---

**Siap mulai menulis kode?** Buka [Memulai](GETTING_STARTED.md) untuk menghubungkan PyMT4 ke akun MT4 Anda!

**Semoga sukses dalam perjalanan trading Anda! 🚀**
