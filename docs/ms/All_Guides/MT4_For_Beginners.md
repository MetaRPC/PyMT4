# MT4 untuk Pemula: Langkah Pertama Anda dalam Dagangan

Selamat datang! Panduan ini direka untuk pemula sepenuhnya yang belum pernah bekerja dengan MetaTrader 4 atau dagangan. Kami akan membimbing anda melalui semua yang perlu anda ketahui untuk bermula.

---

## Apakah MetaTrader 4 (MT4)?

**MetaTrader 4** ialah platform dagangan yang berkuasa dan digunakan oleh berjuta-juta pedagang di seluruh dunia. Ia membolehkan anda:

- Berdagang forex, saham, komoditi, dan mata wang kripto
- Menganalisis pasaran dengan carta dan penunjuk
- Melaksanakan strategi dagangan automatik
- Memantau posisi anda secara masa nyata

Anggap MT4 sebagai bilik kawalan anda untuk mengakses pasaran kewangan. PyMT4 membolehkan anda mengawal bilik kawalan ini secara berprogram menggunakan Python.

---

## Akaun Demo vs Langsung: Mula dengan Selamat

### Mengapa bermula dengan akaun demo?

**Akaun demo** ialah akaun latihan tanpa risiko dengan wang maya. Kami **amat mengesyorkan** bermula dengan demo kerana beberapa sebab:

- ✅ **Sifar risiko** - berlatih dengan dana maya (biasanya $10,000 - $100,000)
- ✅ **Keadaan pasaran sebenar** - harga langsung dan tingkah laku pasaran
- ✅ **Pelajari platform** - fahami cara MT4 berfungsi sebelum mempertaruhkan wang sebenar
- ✅ **Uji kod anda** - sesuai untuk membangunkan dan menguji aplikasi PyMT4 anda

### Akaun Langsung

**Akaun langsung** menggunakan wang sebenar anda. Beralih kepada dagangan langsung hanya apabila anda:

- Memahami cara MT4 berfungsi
- Telah menguji strategi anda secara menyeluruh pada demo
- Menyedari risiko yang terlibat

---

## Mula Pantas: Mencipta Akaun Demo

Cara terpantas untuk bermula ialah mencipta akaun demo secara langsung melalui aplikasi terminal MT4.

### Langkah 1️⃣: Muat Turun dan Pasang Terminal MT4

1. Lawati laman web rasmi MetaTrader 4: [https://www.metatrader4.com/en/download](https://www.metatrader4.com/en/download)

2. Muat turun versi untuk sistem pengendalian anda (Windows/Mac/Linux)

3. Pasang aplikasi

---

### Langkah 2️⃣: Lancarkan MT4 dan Cari Panel Navigator

Apabila anda membuka aplikasi MetaTrader 4, anda biasanya akan melihat tetingkap timbul yang menawarkan untuk:

- Mendaftar untuk komuniti MQL

- Membuka akaun baharu atau log masuk ke akaun sedia ada

Jika tetingkap timbul ini tidak muncul secara automatik, anda perlu mencari panel **Navigator**.

![Lokasi Panel Navigator](../Guide_Images/1.%20NAV.png)


**Mencari Panel Navigator:**

Panel **Navigator** biasanya terletak di **sebelah kiri** skrin, di bawah panel **Market Watch**.

**Di dalam panel Navigator** anda akan melihat beberapa seksyen:
- Accounts
- Subscriptions
- Indicators
- Expert Advisors
- Dan lain-lain

---

### Langkah 3️⃣: Membuka Akaun Demo Baharu

1. Dalam panel **Navigator**, cari seksyen **Accounts**
2. **Klik kanan** pada "Accounts"
3. Pilih **"Open an account"** daripada menu konteks

Ini akan membuka panel carian pelayan broker.

---

### Langkah 4️⃣: Pilih Pelayan Demo MetaQuotes

Dalam tetingkap carian broker, anda akan melihat senarai pelayan MT4 yang tersedia.

**Untuk akaun demo pertama anda, kami akan menggunakan pilihan paling ringkas:**

- Cari **"MetaQuotes-Demo"** atau **"MetaQuotes Ltd"** dalam senarai
- Ini ialah pelayan demo standard yang disediakan oleh pembangun MetaTrader
- Jika anda tidak melihatnya serta-merta, gunakan medan carian di bahagian atas untuk mencarinya

**Pilih pelayan MetaQuotes** dan klik **Next**.

![Pemilihan Pelayan MetaQuotes](../Guide_Images/2.%20META.png)

---

### Langkah 5️⃣: Pemilihan Jenis Akaun

Pada skrin seterusnya, anda akan mempunyai pilihan:

- **Open a new demo account** (pilihan di atas)
- Log masuk ke akaun sedia ada (demo atau langsung)

**Pilih "Open a new demo account"** dan klik **Next**.

![Buka Akaun Demo Baharu](../Guide_Images/3.%20OPEN.png)


---

### Langkah 6️⃣: Isi Maklumat Peribadi Anda

Sekarang anda akan melihat borang yang meminta butiran anda:

- **Name**: Nama pertama anda
- **Last Name**: Nama keluarga anda
- **Email**: Alamat e-mel anda
- **Phone**: Pilihan (boleh dilangkau untuk demo)
- **Account Type**: Pilih tetapan akaun pilihan anda
- **Deposit**: Jumlah maya (contohnya, $10,000)
- **Leverage**: 1:100 ialah titik permulaan yang baik
- **Currency**: USD, EUR, dan lain-lain

**Tandakan kotak** untuk bersetuju dengan terma dan syarat, kemudian klik **Next**.

![Borang Maklumat Peribadi](../Guide_Images/4.%20creator.png)

---

### Langkah 7️⃣: Simpan Kelayakan Akaun Anda

MT4 kini akan mencipta akaun demo anda dan memaparkan kelayakan anda:

**Kelayakan penting yang dipaparkan:**

- **Login**: Nombor akaun anda (contohnya, 591129415)
- **Password**: Kata laluan induk anda untuk dagangan
- **Investor Password**: Kata laluan baca sahaja (untuk pemantauan)
- **Server**: Nama pelayan (contohnya, "MetaQuotes-Demo")

**⚠️ SANGAT PENTING**: **Simpan kelayakan ini serta-merta!** Anda memerlukannya untuk:
- Log masuk semula ke MT4
- Mengkonfigurasi PyMT4 dalam `examples/0_common/settings.json`

Klik **Finish** untuk melengkapkan penciptaan akaun.

![Kelayakan Akaun](../Guide_Images/5.%20OKK.png)

---

### Langkah 8️⃣: Konfigurasikan PyMT4 dengan Kelayakan Anda

Setelah anda mempunyai akaun demo MT4, anda perlu mengkonfigurasi PyMT4 untuk bersambung kepadanya.

1. Buka projek PyMT4 anda
2. Navigasi ke **`examples/0_common/settings.json`**
3. Isi kelayakan yang baru anda simpan:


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

**Nota penting:**

- **user**: Gantikan dengan nombor log masuk anda
- **password**: Gantikan dengan kata laluan anda
- **mt_cluster**: Gunakan nama pelayan yang tepat daripada MT4 (contohnya, "MetaQuotes-Demo")
- **grpc_server**: Alamat gateway MetaRPC — biarkan seperti sedia ada untuk demo
- **api_key**: `"TRIAL"` berfungsi serta-merta (1 terminal setiap IP); gunakan kunci anda daripada [mrpc.pro/my](https://mrpc.pro/my) untuk mengangkat had

---

### Langkah 9️⃣: Sahkan Sambungan MT4

Kembali ke terminal MT4:

1. MT4 sepatutnya log masuk anda secara automatik ke akaun demo baharu anda
2. Semak **sudut kanan bawah** tetingkap terminal - anda sepatutnya melihat:
   - **Penunjuk sambungan hijau** (bermaksud bersambung ke pelayan)
   - **Baki akaun anda** (contohnya, $10,000)

**Anda kini bersedia untuk menguji!**

---

### Langkah 🔟: Mula Menguji PyMT4

Dengan akaun demo MT4 anda dicipta dan `settings.json` dikonfigurasi, anda boleh mula menjalankan contoh:

```bash
# Navigasi ke folder examples
cd examples

# Jalankan contoh pertama anda
python main.py 1

# Atau jalankan secara interaktif
python main.py
```

Apabila operasi dagangan berlaku, baki akaun demo anda akan meningkat atau menurun sewajarnya. **Bereksperimen dengan bebas** - ini wang maya, jadi tiada risiko!

Semua dagangan yang dilaksanakan oleh PyMT4 akan muncul dalam terminal MT4 anda secara masa nyata.

---

## 🧩 Memahami Jenis Kata Laluan MT4

MT4 menggunakan **dua jenis kata laluan** untuk keselamatan dan fleksibiliti:

### Kata Laluan Induk (Kata Laluan Utama)

- **Akses penuh** kepada akaun dagangan anda
- Boleh membuka/menutup dagangan, mendeposit/mengeluarkan dana, menukar tetapan
- **Ini ialah kata laluan yang anda cipta** semasa pendaftaran akaun
- Gunakan kata laluan ini untuk:
  - Dagangan (termasuk aplikasi PyMT4)
  - Menukar tetapan akaun
  - Mengeluarkan dana (akaun langsung)

### Kata Laluan Pelabur (Kata Laluan Baca Sahaja)

- **Akses lihat sahaja** kepada akaun anda
- Boleh melihat dagangan, baki, sejarah - **tetapi tidak boleh berdagang**
- Berguna untuk:
  - Berkongsi prestasi dagangan anda dengan orang lain (pelabur, rakan)
  - Memantau akaun anda tanpa risiko
  - Alat audit dan analitik

**Cara mendapatkan kata laluan pelabur anda:**

1. Dalam MT4, pergi ke **Tools → Options**
2. Pilih tab **Server**
3. Klik **Change** di sebelah "Investor Password"
4. Tetapkan kata laluan pelabur baharu

---

## Memilih Broker (Pilihan)

Walaupun anda boleh menggunakan pelayan demo MetaQuotes untuk latihan, anda mungkin mahu memilih broker tertentu untuk:

- Dagangan langsung kemudian
- Keadaan demo yang lebih baik (spread, instrumen)
- Sokongan serantau tertentu

### Broker MT4 Popular:

**Nota**: Ini bukan nasihat kewangan. Sentiasa buat penyelidikan sendiri sebelum memilih broker.

- **IC Markets** - Popular untuk forex dan spread rendah
- **Pepperstone** - Dikawal selia dengan baik, mesra pemula
- **OANDA** - Reputasi kukuh, menerima pelanggan AS
- **XM** - Pembukaan akaun mudah, banyak jenis akaun
- **RoboForex** - Baik untuk dagangan automatik
- **FxPro** - Keadaan dagangan demo yang cemerlang

### Apa yang perlu dicari:

- ✅ **Peraturan** - Semak sama ada dikawal selia oleh FCA, ASIC, CySEC, dan lain-lain

- ✅ **Sokongan MT4** - Pastikan mereka menawarkan MetaTrader 4 (bukan MT5 sahaja).

- ✅ **Akaun Demo** - Demo percuma tanpa tamat tempoh (walaupun akaun demo biasanya bertahan 30 hari, kemudian menjadi tidak aktif).

- ✅ **Spread Baik** - Spread lebih rendah = kos dagangan lebih rendah.

- ✅ **Sokongan Pelanggan** - Sokongan responsif dalam bahasa anda.

---


---

## Apa Seterusnya?

Setelah anda mempunyai akaun demo dan memahami asasnya, anda bersedia untuk:

### 1. Menyediakan PyMT4

Ikuti panduan permulaan utama kami untuk menyambungkan PyMT4 ke akaun MT4 anda:

👉 **[Panduan Permulaan dengan PyMT4](GETTING_STARTED.md)**

### 2. Memahami Seni Bina API

PyMT4 dibina dalam **tiga tahap**, daripada low-level kepada high-level. Anda boleh memilih tempat untuk bermula bergantung pada keperluan anda:

#### Tahap 1: MT4Account (Asas gRPC Low-Level)
👉 **[Gambaran MT4Account](../MT4Account/MT4Account.Master.Overview.md)**

- **Panggilan gRPC langsung** ke terminal MT4
- **Asas segala-galanya** - semua tahap lain menggunakan ini secara dalaman
- Kawalan dan fleksibiliti maksimum
- Paling sesuai untuk: Pengguna lanjutan yang memerlukan kawalan terperinci

#### Tahap 2: MT4Service (Wrapper Mudah)
👉 **[Gambaran MT4Service](../MT4Service/MT4Service.Overview.md)**

- **Kaedah wrapper** di atas panggilan gRPC MT4Account
- Pengendalian ralat dan penghuraian respons yang dipermudahkan
- Lebih mudah digunakan berbanding gRPC mentah
- Paling sesuai untuk: Kebanyakan senario dagangan biasa

#### Tahap 3: MT4Sugar (Pembantu High-Level)
👉 **[Gambaran API MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**

- **Syntactic sugar** dan kaedah kemudahan
- Operasi boleh dirantai, nilai lalai pintar
- Paling intuitif dan mesra pemula
- Paling sesuai untuk: Prototaip pantas dan strategi ringkas

---

## Peringatan Penting

### 🛡️ Keselamatan

- **Jangan sesekali berkongsi kata laluan induk anda** dengan sesiapa
- Gunakan kata laluan pelabur untuk alat pemantauan/analitik
- Simpan kelayakan anda dengan selamat (gunakan pengurus kata laluan)

### 📊 Pengurusan Risiko

- Akaun demo **tanpa risiko**, tetapi bentuk tabiat yang baik:
  - Sentiasa gunakan Stop Loss
  - Jangan risikokan lebih daripada 1-2% setiap dagangan
  - Fahami pengiraan saiz posisi

### 🧪 Pengujian

- Uji semua kod PyMT4 anda **pada demo dahulu**
- Sahkan strategi selama minggu/bulan, bukan hari
- Dagangan kertas (demo) tidak menjamin hasil langsung

### 📚 Pendidikan

- Dagangan memerlukan masa untuk dipelajari
- Fokus pada pembelajaran, bukan pendapatan
- Pertimbangkan kursus, buku, dan komuniti

---

## Perintah Python Berguna

### Pemasangan

```bash
# Pasang pakej PyMT4 dengan semua kebergantungan
pip install MetaRpcMT4
```

### Menjalankan Contoh

```bash
# Navigasi ke folder examples dahulu
cd examples

# Pilihan 1: Jalankan contoh tertentu mengikut nombor
python main.py 1

# Pilihan 2: Menu interaktif
python main.py

# Pilihan 3: Jalankan fail contoh secara langsung
python 1_lowlevel/01_general_operations.py
python 3_sugar/06_sugar_basics.py
```

### Menyemak Persekitaran

```bash
# Sahkan versi Python (memerlukan 3.8+)
python --version
```

---

**Bersedia untuk mula mengekod?** Pergi ke [Panduan Permulaan](GETTING_STARTED.md) untuk menyambungkan PyMT4 ke akaun MT4 anda!

**Semoga berjaya dalam perjalanan dagangan anda! 🚀**
