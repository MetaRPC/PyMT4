# Panduan Sandbox Kode Pengguna

## Apa ini?

Ini adalah **sandbox Anda** untuk menulis kode trading MT4 kustom di Python. Pengaturan koneksi sudah selesai - Anda hanya perlu menambahkan logika trading!

## 🏁 Mulai Cepat

1. **Sudah terhubung ke main.py**
   - Buka `examples/main.py`
   - Entri **17** ("Your sandbox") siap digunakan

2. **Buka `examples/5_usercode/17_usercode.py`**
   - Tulis kode Anda atau hapus komentar pada contoh di dalam `run_user_code(account, service, sugar)`

3. **Jalankan:**
   ```bash
   cd examples
   python main.py usercode
   ```

Selesai! Kode Anda berjalan dengan koneksi MT4 langsung yang sudah terhubung.

## Cara menggunakan

Sandbox menyerahkan tiga objek siap pakai di dalam `run_user_code(account, service, sugar)`:

- `account` - klien gRPC low-level (`MT4Account`)
- `service` - pembungkus bertipe (`MT4Service`)
- `sugar` - helper high-level (`MT4Sugar`)

### Opsi 1: Hapus komentar pada contoh

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

Cukup hapus `#` untuk mengaktifkan.

### Opsi 2: Tulis kode Anda sendiri

```python
# =================================================================
# KODE ANDA DI SINI
# =================================================================

# Strategi trading Anda di sini...

# =================================================================
```

## Perintah yang tersedia

```bash
# Dari direktori examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## Yang sudah dikonfigurasi

+ **Koneksi** - terminal MT4 terhubung melalui gRPC
+ **Konfigurasi** - dimuat dari `examples/0_common/settings.json`
+ **account** - klien gRPC low-level (`MT4Account`)
+ **service** - pembungkus bertipe (`MT4Service`)
+ **sugar** - API Sugar high-level (`MT4Sugar`)
+ **async/await** - semua metode bersifat asinkron

## 🧩 Bisakah saya mencampur tingkat API?

**Ya!** Ketiga objek berbicara ke koneksi yang sama:

```python
# Low-level (gRPC protobuf langsung)
summary = await account.account_summary()
balance_pb = summary.account_balance

# Mid-level (MT4Service) - objek protobuf yang sama, melalui pembungkus
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# High-level (MT4Sugar) - helper praktis
q = await sugar.last_quote("EURUSD")
```

- `account` - untuk kontrol penuh (gRPC protobuf)
- `service` - pembungkus bertipe di atas MT4Account
- `sugar` - untuk one-liner paling sederhana

## Referensi cepat

### Ambil informasi akun

```python
# Status akun berasal dari account_summary() (objek protobuf)
summary = await service.account_summary()
print(f"Saldo: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Ekuitas:  {summary.account_equity:.2f}")
print(f"Margin bebas: {summary.account_margin_free:.2f}")
```

### Ambil harga saat ini

```python
# API Sugar
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# API Service
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Buka order market

```python
# API Sugar (lots hanya boleh sebagai keyword)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order dibuka: #{ticket}")
except Exception as e:
    print(f"Order gagal: {e}")

# Dengan SL/TP dalam pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Ukuran lot berdasarkan risiko (2% dengan SL 50 pip)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Tempatkan order pending

```python
# Buy Limit dengan harga absolut dan SL/TP dalam pip
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop dengan harga absolut
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit dengan harga SL/TP absolut
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### Daftar order terbuka

```python
# API Sugar - mengembalikan daftar dict
orders = await sugar.find_orders(symbol="EURUSD")
print(f"Order terbuka: {len(orders)}")
for o in orders:
    print(o)

# API Service - protobuf low-level
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, profit: {o.profit:.2f}")
```

### Tutup order

```python
# Tutup order tertentu (market) atau hapus order pending
await sugar.close(ticket)

# Tutup semua order untuk satu simbol
await sugar.close_all(symbol="EURUSD")

# Tutup semua order (semua simbol)
await sugar.close_all()

# Batalkan hanya order pending
await sugar.cancel_pendings(symbol="EURUSD")
```

### Ubah order

```python
# Ubah SL/TP berdasarkan harga absolut
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# Ubah SL/TP berdasarkan pip relatif terhadap entri
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Hitung ukuran lot

```python
# Ukuran lot berdasarkan risiko
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"Lot untuk risiko 2% dengan SL 20 pip: {lots:.2f}")

# Lalu gunakan
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ Penanganan kesalahan

PyMT4 menampilkan kegagalan sebagai **pengecualian Python** (tidak ada
`returned_code` bergaya MT5 yang perlu di-poll). Helper order mengembalikan **nomor ticket** jika berhasil.

- `MT4Account` melempar `ApiExceptionMT4` pada kesalahan server, `ConnectExceptionMT4`
  jika Anda memanggil metode sebelum terhubung.
- `MT4Sugar` melempar subclass `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### Pola yang disarankan

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Order dibuka: #{ticket}")
except OrderRejected as e:
    print(f"[X] Order ditolak: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] Kesalahan: {e}")
```

## 📝 Dokumentasi

- [Referensi API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API low-level (18 metode inti)
- [Gambaran MT4Service](../MT4Service/MT4Service.Overview.md) - pembungkus bertipe + helper trading
- [Referensi MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - API Sugar high-level (~60 metode)
- [Referensi Penggunaan ENUM](ENUMS_USAGE_REFERENCE.md) - semua ENUM di satu tempat
- [Referensi Kode Hasil](RETURN_CODES_REFERENCE.md) - kode kesalahan / hasil

## 🔑 Konfigurasi

### settings.json

Edit `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### Override lingkungan

`examples/0_common/demo_helpers.py` memungkinkan dua variabel lingkungan menimpa
file jika diatur (berguna untuk CI atau beralih server tanpa mengedit JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## Tips

1. **Mulai dari yang sederhana** - hapus komentar pada satu contoh setiap kali
2. **Gunakan API Sugar** - `buy_market(..., sl_pips=, tp_pips=)` dan `calc_lot_by_risk()` lebih mudah daripada panggilan low-level
3. **Tangani pengecualian** - bungkus panggilan trading dalam `try/except`
4. **Uji di demo** - pastikan Anda berada di akun demo terlebih dahulu
5. **Baca dokumentasi** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) menjelaskan kode kesalahan
6. **Gunakan async/await** - semua metode bersifat asinkron
7. **Type hint** - andalkan pelengkapan otomatis IDE
8. **Periksa contoh** - folder `examples/` memiliki kumpulan contoh yang berfungsi lengkap

## Kesalahan umum

[X] **Lupa menggunakan await**
```python
q = sugar.last_quote("EURUSD")  # JANGAN lupa await!
```

[+] **Selalu gunakan await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **Mengirim lots secara posisional**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots hanya boleh sebagai keyword!
```

[+] **Kirim lots sebagai keyword**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **Tidak menangani pengecualian**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # tanpa try/except!
```

[+] **Selalu tangani pengecualian**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order dibuka: #{ticket}")
except Exception as e:
    print(f"Kesalahan: {e}")
```

## Mendapatkan bantuan

- **Tipe protobuf**: periksa folder `package/MetaRpcMT4/` untuk semua definisi protobuf
- **Kode kesalahan**: lihat [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **Contoh**: periksa folder `examples/` untuk kode yang berfungsi
- **Dokumentasi API**: lihat bagian Referensi API

## Contoh: Fungsi sandbox lengkap

Ini mencerminkan `run_user_code(account, service, sugar)` yang sebenarnya di
`examples/5_usercode/17_usercode.py` — koneksi sudah disiapkan untuk Anda, jadi Anda
hanya menambahkan logika:

```python
async def run_user_code(account, service, sugar):
    """Sandbox Anda. `account`, `service`, `sugar` sudah terhubung dan siap."""

    # Status akun
    try:
        summary = await service.account_summary()
        print(f"Saldo: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"Kesalahan saldo: {e}")
        return

    # Ukuran lot berdasarkan risiko (1% dengan SL 50 pip)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Kesalahan ukuran lot: {e}")
        return

    # Buka order market dengan SL/TP dalam pip
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Order dibuka: #{ticket} dengan {lots:.2f} lot")
    except Exception as e:
        print(f"Kesalahan order: {e}")
        return

    print("Eksekusi strategi selesai!")
```

**Selamat trading!**
