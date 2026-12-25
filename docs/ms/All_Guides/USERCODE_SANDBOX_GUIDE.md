# Panduan Sandbox Kod Pengguna

## Apakah ini?

Ini ialah **sandbox anda** untuk menulis kod dagangan MT4 tersuai dalam Python. Anda hanya perlu menambah logik dagangan, kerana persediaan sambungan sudah selesai!

## 🏁 Mula Pantas

1. **Sudah disambungkan ke main.py**
   - Buka `examples/main.py`
   - Entri **17** ("Sandbox anda") sedia digunakan

2. **Buka `examples/5_usercode/17_usercode.py`**
   - Tulis kod anda atau nyahkomen contoh di dalam `run_user_code(account, service, sugar)`

3. **Jalankan:**
   ```bash
   cd examples
   python main.py usercode
   ```

Itu sahaja! Kod anda berjalan dengan sambungan MT4 langsung yang sudah diwujudkan.

## Cara menggunakan

Sandbox menyerahkan tiga objek sedia kepada anda di dalam `run_user_code(account, service, sugar)`:

- `account` - klien gRPC low-level (`MT4Account`)
- `service` - fasad bertaip (`MT4Service`)
- `sugar` - pembantu high-level (`MT4Sugar`)

### Pilihan 1: Nyahkomen satu contoh

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

Cuma buang `#` untuk mengaktifkannya.

### Pilihan 2: Tulis kod anda sendiri

```python
# =================================================================
# KOD ANDA DI SINI
# =================================================================

# Strategi dagangan anda di sini...

# =================================================================
```

## Perintah yang tersedia

```bash
# Daripada direktori examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## Apa yang sudah dikonfigurasi

+ **Sambungan** - terminal MT4 disambungkan melalui gRPC
+ **Konfigurasi** - dimuatkan daripada `examples/0_common/settings.json`
+ **account** - klien gRPC low-level (`MT4Account`)
+ **service** - fasad bertaip (`MT4Service`)
+ **sugar** - API Sugar high-level (`MT4Sugar`)
+ **async/await** - semua kaedah adalah tak segerak

## 🧩 Bolehkah saya mencampur aras API?

**Ya!** Ketiga-tiga objek menggunakan sambungan yang sama:

```python
# Low-level (protobuf gRPC langsung)
summary = await account.account_summary()
balance_pb = summary.account_balance

# Mid-level (MT4Service) - objek protobuf yang sama, melalui fasad
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# High-level (MT4Sugar) - pembantu kemudahan
q = await sugar.last_quote("EURUSD")
```

- `account` - untuk kawalan penuh (protobuf gRPC)
- `service` - fasad bertaip di atas MT4Account
- `sugar` - untuk satu baris yang paling ringkas

## Rujukan pantas

### Dapatkan maklumat akaun

```python
# Keadaan akaun datang daripada account_summary() (objek protobuf)
summary = await service.account_summary()
print(f"Baki: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Ekuiti:  {summary.account_equity:.2f}")
print(f"Margin bebas: {summary.account_margin_free:.2f}")
```

### Dapatkan harga semasa

```python
# API Sugar
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# API Service
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Buka pesanan pasaran

```python
# API Sugar (lots hanya kata kunci)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Pesanan dibuka: #{ticket}")
except Exception as e:
    print(f"Pesanan gagal: {e}")

# Dengan SL/TP dalam pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Saiz lot berdasarkan risiko (2% dengan SL 50-pip)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Letakkan pesanan pending

```python
# Buy Limit dengan harga mutlak dan SL/TP dalam pips
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop dengan harga mutlak
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit dengan harga SL/TP mutlak
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### Senaraikan pesanan terbuka

```python
# API Sugar - memulangkan senarai dict
orders = await sugar.find_orders(symbol="EURUSD")
print(f"Pesanan terbuka: {len(orders)}")
for o in orders:
    print(o)

# API Service - protobuf low-level
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, keuntungan: {o.profit:.2f}")
```

### Tutup pesanan

```python
# Tutup pesanan tertentu (pasaran) atau padam pesanan pending
await sugar.close(ticket)

# Tutup semua pesanan untuk satu simbol
await sugar.close_all(symbol="EURUSD")

# Tutup semua pesanan (semua simbol)
await sugar.close_all()

# Batalkan pesanan pending sahaja
await sugar.cancel_pendings(symbol="EURUSD")
```

### Ubah suai pesanan

```python
# Ubah suai SL/TP mengikut harga mutlak
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# Ubah suai SL/TP mengikut pips berbanding kemasukan
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Kira saiz lot

```python
# Saiz lot berdasarkan risiko
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"Lot untuk risiko 2% dengan SL 20-pip: {lots:.2f}")

# Kemudian gunakannya
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ Pengendalian ralat

PyMT4 memaparkan kegagalan sebagai **pengecualian Python** (tiada
`returned_code` gaya MT5 untuk ditinjau). Pembantu pesanan memulangkan **nombor ticket** apabila berjaya.

- `MT4Account` membangkitkan `ApiExceptionMT4` pada ralat pelayan, `ConnectExceptionMT4`
  jika anda memanggil kaedah sebelum bersambung.
- `MT4Sugar` membangkitkan subkelas `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### Corak yang disyorkan

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Pesanan dibuka: #{ticket}")
except OrderRejected as e:
    print(f"[X] Pesanan ditolak: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] Ralat: {e}")
```

## 📝 Dokumentasi

- [Rujukan API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API low-level (18 kaedah teras)
- [Gambaran MT4Service](../MT4Service/MT4Service.Overview.md) - fasad bertaip + pembantu dagangan
- [Rujukan MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - API Sugar high-level (~60 kaedah)
- [Rujukan Penggunaan ENUMS](ENUMS_USAGE_REFERENCE.md) - semua ENUM di satu tempat
- [Rujukan Kod Pulangan](RETURN_CODES_REFERENCE.md) - kod ralat / kod pulangan

## 🔑 Konfigurasi

### settings.json

Sunting `examples/0_common/settings.json`:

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

### Ganti nilai persekitaran

`examples/0_common/demo_helpers.py` membenarkan dua pemboleh ubah persekitaran menggantikan
fail apabila ditetapkan (berguna untuk CI atau menukar pelayan tanpa menyunting JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## Petua

1. **Mulakan dengan mudah** - nyahkomen satu contoh pada satu masa
2. **Gunakan API Sugar** - `buy_market(..., sl_pips=, tp_pips=)` dan `calc_lot_by_risk()` lebih mudah daripada panggilan low-level
3. **Kendalikan pengecualian** - bungkus panggilan dagangan dalam `try/except`
4. **Uji pada demo** - pastikan anda berada pada akaun demo dahulu
5. **Baca dokumentasi** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) menerangkan kod ralat
6. **Gunakan async/await** - semua kaedah adalah tak segerak
7. **Petunjuk jenis** - bergantung pada autolengkap IDE
8. **Semak contoh** - folder `examples/` mempunyai set lengkap contoh yang berfungsi

## Kesilapan biasa

[X] **Terlupa menggunakan await**
```python
q = sugar.last_quote("EURUSD")  # JANGAN lupa await!
```

[+] **Sentiasa gunakan await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **Menghantar lots secara kedudukan**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots hanya kata kunci!
```

[+] **Hantar lots sebagai kata kunci**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **Tidak mengendalikan pengecualian**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # tiada try/except!
```

[+] **Sentiasa kendalikan pengecualian**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Pesanan dibuka: #{ticket}")
except Exception as e:
    print(f"Ralat: {e}")
```

## Mendapatkan bantuan

- **Jenis protobuf**: semak folder `package/MetaRpcMT4/` untuk semua takrifan protobuf
- **Kod ralat**: lihat [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **Contoh**: semak folder `examples/` untuk kod yang berfungsi
- **Dokumentasi API**: lihat bahagian Rujukan API

## Contoh: Fungsi sandbox lengkap

Ini mencerminkan `run_user_code(account, service, sugar)` yang sebenar dalam
`examples/5_usercode/17_usercode.py` — sambungan sudah dibuat untuk anda, jadi anda
hanya perlu menambah logik:

```python
async def run_user_code(account, service, sugar):
    """Sandbox anda. `account`, `service`, `sugar` sudah bersambung dan sedia."""

    # Keadaan akaun
    try:
        summary = await service.account_summary()
        print(f"Baki: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"Ralat baki: {e}")
        return

    # Saiz lot berdasarkan risiko (1% dengan SL 50-pip)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Ralat saiz lot: {e}")
        return

    # Buka pesanan pasaran dengan SL/TP dalam pips
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Pesanan dibuka: #{ticket} dengan {lots:.2f} lot")
    except Exception as e:
        print(f"Ralat pesanan: {e}")
        return

    print("Pelaksanaan strategi selesai!")
```

**Selamat berdagang!**
