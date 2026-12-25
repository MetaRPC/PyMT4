# Glosarium PyMT4

> Istilah dan konsep khusus proyek. Glosarium ini mencakup arsitektur PyMT4, komponen, dan terminologi otomatisasi trading yang digunakan di seluruh basis kode.

---

## 🏗️ Istilah Arsitektur

### Arsitektur Tiga Lapisan

Pola desain inti PyMT4 dengan tiga tingkat abstraksi:

- **Lapisan 1 (MT4Account):** Komunikasi gRPC tingkat rendah dengan terminal MT4
- **Lapisan 2 (MT4Service):** Pembungkus bertipe di atas MT4Account dengan helper trading yang praktis
- **Lapisan 3 (MT4Sugar):** API tingkat tinggi satu baris dengan pola siap pakai

---

### MT4Account

**🔹 Lapisan 1 - API Tingkat Rendah**

Lapisan dasar yang menyediakan akses langsung ke terminal MT4 melalui protokol gRPC.

**Karakteristik utama:**

- Panggilan gRPC mentah ke terminal MT4
- Ketahanan koneksi bawaan dengan penyambungan ulang otomatis (`execute_with_reconnect`)
- Bekerja dengan objek Request/Response protobuf
- Kontrol penuh, kompleksitas maksimum
- **18 metode API inti** (akun, order, riwayat, simbol/kuotasi, trading, streaming) plus helper koneksi & stream
- Mengembalikan objek Data protobuf
- Manajemen sesi melalui GUID sesi terminal (`terminalInstanceGuid`)

**Kapan digunakan:** Pengguna tingkat lanjut yang membutuhkan kontrol granular, integrasi kustom, atau membangun pembungkus kustom.

**Lokasi:** `package/MetaRpcMT4/mt4_account.py` (~1200 baris)

**Dokumentasi:** [Referensi API MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 Lapisan 2 - Pembungkus Bertipe**

Lapisan tengah yang menyediakan tanda tangan metode yang disederhanakan tanpa boilerplate proto.

**Karakteristik utama:**

- Membungkus **seluruh 18 operasi MT4Account** secara satu-ke-satu (nama yang sama: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- Menambahkan **helper trading** yang praktis: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` untuk default order bersama
- Mengekspos lapisan tingkat tinggi melalui properti `service.sugar`
- Tujuan utama: lapisan middleware arsitektural tempat MT4Sugar dibangun

**Kapan digunakan:** Membangun strategi kustom yang membutuhkan kontrol lebih dari Sugar tetapi lebih sedikit boilerplate daripada MT4Account.

**Lokasi:** `app/MT4Service.py` (~985 baris)

**Dokumentasi:** [Gambaran MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 Lapisan 3 - API Kemudahan**

API tingkat tinggi untuk operasi trading yang umum.

**Karakteristik utama:**

- Dukungan context manager async (`async with MT4Sugar(service) as sugar`)
- Helper yang mengutamakan pip (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- Entri order terpadu (`place_order`) dengan default cerdas (`set_defaults` / `with_defaults`)
- Operasi satu baris dan watcher di latar belakang
- Type hint di mana-mana
- **~60 metode tingkat tinggi**
- **Titik awal terbaik** untuk sebagian besar kasus penggunaan

**Fitur utama:**

- `buy_market(symbol, lots=...)` - satu baris untuk membuka order market
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - penentuan ukuran lot otomatis berdasarkan risiko
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - buka dengan SL/TP dalam pip
- `set_trailing_stop(ticket, distance_pips=...)` - trailing bergaya sisi server
- `close_all(symbol=...)` - penutupan massal / keluar darurat

**Kapan digunakan:** Pengembangan cepat, pembuatan prototipe, strategi sederhana, skrip singkat.

**Lokasi:** `app/MT4Sugar.py` (~2230 baris)

**Dokumentasi:** [Referensi MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Konsep Khusus Python

### Pola Async/Await
Model pemrograman asinkron bawaan Python.

**Semua metode di PyMT4 bersifat async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Buat dan hubungkan
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # Harus menggunakan 'await' untuk semua operasi async
    summary = await account.account_summary()
    print(f"Saldo: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# Jalankan fungsi async
asyncio.run(main())
```

**Mengapa async?**

- I/O non-blocking untuk panggilan gRPC
- Performa lebih baik untuk beberapa operasi
- Dapat menangani data streaming secara efisien
- Pola Python standar untuk operasi jaringan

**Dokumentasi:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
Kontainer data terstruktur milik Python.

**Lapisan Strategy menggunakan preset `@dataclass`** untuk konfigurasi yang bersih dan bertipe:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> Data akun (`account_summary`) dikembalikan sebagai **objek protobuf**, bukan dataclass.
> Akses field bertipenya secara langsung:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Manfaat dataclass:**

- Type hint untuk pelengkapan otomatis di IDE
- Akses atribut yang bersih (tanpa kunci dict)
- `__repr__` dan `__eq__` otomatis

---

### Generator Async
Cara Python untuk mengalirkan data secara asinkron.

**Metode streaming tingkat rendah mengembalikan generator async:**
```python
# Streaming mengembalikan generator async
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # Dapat dihentikan kapan saja
    if some_condition:
        break

# Pembersihan otomatis saat loop keluar
```

**Aturan penting:**

- Gunakan `async for` untuk mengonsumsi data
- Generator berhenti otomatis saat Anda melakukan break
- Tidak perlu pembersihan manual

**Contoh dengan timeout:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("Waktu pemrosesan habis")
```

---

### Membaca Status Akun
MT4Sugar **tidak** mengekspos saldo/ekuitas sebagai properti. Status akun berasal dari
`account_summary()` (melalui Service atau Account), yang mengembalikan objek protobuf:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

Untuk harga langsung, gunakan helper kuotasi Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread dalam pip
```

---

### Context Manager
Pola Python untuk pembersihan sumber daya secara otomatis.

**MT4Sugar mendukung `async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# Gunakan sugar dengan context manager
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# Pembersihan channel secara manual tetap disarankan
await account.channel.close()
```

**Mengapa context manager?**

- Struktur kode yang lebih bersih
- Pola Python standar
- Penggunaan sumber daya yang terbatas pada cakupan

**Penting: Pembersihan channel secara manual**

`account.channel` adalah koneksi gRPC ke terminal MT4. Panggil `await account.channel.close()` untuk:

- Menutup koneksi gRPC yang persisten
- Melepaskan sumber daya jaringan
- Mencegah kebocoran koneksi

**Pola yang disarankan dengan pembersihan yang benar:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # Bekerja di sini
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # Selalu bersihkan
```

---

## 📦 Konsep Teknis

### Normalisasi
Penyesuaian parameter trading agar sesuai dengan persyaratan broker.

**Yang dinormalisasi:**

- **Volume (lot):** Dibulatkan ke langkah volume broker (misalnya 0.01)
- **Harga:** Dibulatkan ke digit/ukuran tick simbol (misalnya 5 desimal untuk EURUSD)

**Di PyMT4:** MT4Sugar menyediakan helper eksplisit sehingga Anda tidak perlu menebak:

```python
# Bulatkan ukuran lot ke langkah volume broker
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# Bulatkan harga ke digit simbol
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# Ukuran point / pip untuk simbol
point = await sugar.point("EURUSD")       # mis. 0.00001 (broker 5 digit)
pip   = await sugar.pip_size("EURUSD")    # mis. 0.0001
```

> `buy_market` / `buy_limit` / … menormalisasi lot dan harga secara internal, sehingga
> normalisasi manual hanya diperlukan untuk perhitungan Anda sendiri.

---

### Perhitungan Lot Berbasis Risiko
Menghitung ukuran posisi berdasarkan risiko akun, bukan ukuran lot tetap.

**Metode (MT4Sugar):**

```python
# Ukuran lot untuk % risiko tertentu dan jarak SL dalam pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Buka menggunakan lot berbasis risiko
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# Risiko moneter untuk lot + jarak SL tertentu
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**Kasus penggunaan:** Manajemen risiko yang konsisten di semua trade.

---

### Point vs Pip
**Point:** Pergerakan harga terkecil untuk suatu simbol (1 tick).

**Pip:** Satuan forex tradisional (0.0001 untuk sebagian besar pasangan).

**Hubungan:**

- **Broker 5 digit:** 1 pip = 10 point (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **Broker 3 digit:** 1 pip = 10 point (USDJPY: 110.000 → 110.010 = 1 pip)

**Di PyMT4:** MT4Sugar **mengutamakan pip** — konversikan dengan helper, bukan hitungan manual:

```python
# ukuran pip / ukuran point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# Konversi pip <-> delta harga absolut
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pip -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pip
```

---

### Entri Order Berbasis Pip
Membuka order dengan SL/TP yang dinyatakan dalam pip (akrab bagi trader forex).

**Metode (MT4Sugar):**

```python
# Order market dengan SL/TP dalam pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Order pending: harga absolut + SL/TP dalam pip
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> Anda juga dapat meneruskan `sl_price=` / `tp_price=` absolut sebagai pengganti varian pip.

---

### Trailing Stop
Stop Loss dinamis yang mengikuti harga ke arah profit.

**Di PyMT4:** MT4Sugar menjalankan worker trailing di latar belakang untuk Anda:

```python
# Mulai trailing: jaga SL ~20 pip di belakang harga, perbarui dalam langkah 5 pip
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# Hentikan trailing pada tiket tersebut
await sugar.unset_trailing_stop(ticket)
```

**Kasus penggunaan:** Mengunci profit di pasar yang sedang tren.

---

### Breakeven
Memindahkan Stop Loss ke (atau melewati) harga entri untuk menghilangkan risiko.

**Metode (MT4Sugar):**
```python
# Hitung harga breakeven dari harga entri (helper sinkron — tanpa await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# Pindahkan SL ke breakeven secara otomatis setelah order cukup jauh dalam profit
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# Atau pindahkan SL ke harga absolut secara manual
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
Membuka order berlawanan untuk mengunci tingkat profit/rugi saat ini.

**Implementasi:**
```python
# Order utama
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... harga bergerak melawan Anda ...

# Hedge
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**PERINGATAN:** Tidak semua broker/regulasi mengizinkan hedging. Broker AS biasanya tidak mendukungnya.

---

### Order Pending
Order yang dieksekusi secara otomatis ketika harga mencapai tingkat yang ditentukan.

**Jenis:**

- **BUY LIMIT:** Beli pada harga DI BAWAH harga saat ini (mengharapkan pullback, lalu naik)
- **SELL LIMIT:** Jual pada harga DI ATAS harga saat ini (mengharapkan rally, lalu turun)
- **BUY STOP:** Beli pada harga DI ATAS harga saat ini (breakout ke atas)
- **SELL STOP:** Jual pada harga DI BAWAH harga saat ini (breakout ke bawah)

**Metode (MT4Sugar):**
```python
# Buy limit tanpa SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit dengan SL/TP dalam pip
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop dengan SL/TP absolut
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# Batalkan order pending (opsional difilter menurut simbol/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 Istilah gRPC dan Protokol

### gRPC
Kerangka kerja RPC (Remote Procedure Call) berkinerja tinggi yang menggunakan HTTP/2.

**Di PyMT4:**

- Lapisan MT4Account mengirim permintaan gRPC ke gateway MetaRPC
- Pola Request/Response untuk semua operasi
- Async/await untuk panggilan non-blocking

**Penyiapan koneksi:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**Dokumentasi:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - format serialisasi data netral bahasa dari Google.

**Di PyMT4:**

- Semua metode MT4Account menggunakan pesan Request/Response protobuf
- Dihasilkan ke dalam modul `MetaRpcMT4.mt4_term_api_*_pb2`
- Serialisasi biner yang efisien, struktur pesan yang type-safe

**Contoh:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Nilai ENUM berada pada modul pb2 yang dihasilkan
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account mengembalikan objek Data protobuf. MT4Service dan MT4Sugar membuka bagian
> yang biasanya Anda perlukan menjadi tipe Python biasa (float, int, dict, tiket int).

---

### Kode Hasil & Error
Cara kegagalan trade muncul di PyMT4.

- **MT4Account** melempar `ApiExceptionMT4` ketika server mengembalikan error, dan
  `ConnectExceptionMT4` jika Anda memanggil metode sebelum terhubung.
- **MT4Sugar** melempar subclass `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) dengan detail terstruktur.
- Helper order mengembalikan **nomor tiket** (`int`) jika berhasil.

**Contoh:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Trade berhasil! Tiket: {ticket}")
except OrderRejected as e:
    print(f"Order ditolak: {e}")
except ApiExceptionMT4 as e:
    print(f"Error server: {e}")
```

**Dokumentasi:** [Referensi Kode Hasil](RETURN_CODES_REFERENCE.md)

---

### 📡 Pola Streaming
Aliran data waktu nyata.

**Tingkat rendah (generator async pada MT4Account):**
```python
# Alirkan data tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # pembersihan otomatis

# Alirkan peristiwa trade
async for ev in account.on_trade():
    print(f"Tipe: {ev.type}")

# Alirkan pembaruan P&L order terbuka
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**Tingkat tinggi (watcher callback pada MT4Sugar):**
```python
# Daftarkan callback; mengembalikan id watch
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... kemudian ...
await sugar.unwatch(watch_id)
```

**Dengan timeout (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # maksimum 60 detik
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**Dokumentasi:** [Manajemen Stream gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ Istilah Trading

### Istilah Trading Dasar

Konsep trading inti yang harus dipahami setiap trader sebelum bekerja dengan MT4.

| Istilah | Deskripsi | Contoh / Detail |
|------|-------------|-------------------|
| **Bid** | Harga saat broker **membeli** dari Anda (Anda **menjual** di Bid) | EURUSD Bid: 1.10000 |
| **Ask** | Harga saat broker **menjual** kepada Anda (Anda **membeli** di Ask) | EURUSD Ask: 1.10002 |
| **Spread** | Selisih antara Ask dan Bid (komisi broker) | Ask 1.10002 − Bid 1.10000 = spread 2 pip |
| **Long / Buy** | Membuka order BUY (profit ketika harga naik) | Beli EURUSD di 1.10000, tutup di 1.10050 = +50 pip |
| **Short / Sell** | Membuka order SELL (profit ketika harga turun) | Jual EURUSD di 1.10000, tutup di 1.09950 = +50 pip |
| **Order** | Trade pada akun — market atau pending (MT4 memiliki satu daftar order) | BUY 0.1 lot EURUSD di 1.10000 |
| **Order Market** | Order yang dieksekusi segera pada harga saat ini | BUY EURUSD pada harga Ask saat ini |
| **Order Pending** | Order yang terpicu otomatis ketika harga mencapai suatu tingkat | BUY LIMIT di 1.09950 |
| **Lot / Volume** | Ukuran posisi (1 lot = 100.000 unit mata uang dasar) | 0.01 lot = 1.000 unit (micro lot) |
| **Stop Loss (SL)** | Tingkat harga untuk keluar otomatis yang membatasi kerugian | SL di 1.09950 membatasi kerugian hingga 50 pip |
| **Take Profit (TP)** | Tingkat harga untuk keluar otomatis yang mengambil profit | TP di 1.10050 mengunci profit 50 pip |
| **Pip** | Satuan standar pergerakan harga (0.0001 untuk sebagian besar forex) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | Pergerakan harga terkecil (1 tick) | Untuk broker 5 digit: 1 pip = 10 point |
| **Leverage** | Modal pinjaman dari broker (misalnya 1:100) | Dengan 1:100, kendalikan $100.000 dengan margin $1.000 |
| **Margin** | Dana yang dikunci sebagai jaminan untuk order terbuka | 1 lot EURUSD pada 1:100 ≈ margin $1.000 |
| **Free Margin** | Dana tersedia untuk membuka order baru (margin bebas) | Ekuitas − Margin |
| **Saldo** | Dana akun tanpa memperhitungkan order terbuka | Deposit awal + P/L trade yang ditutup |
| **Ekuitas** | Nilai akun saat ini (Saldo ± P/L mengambang) | Saldo $10.000 + Mengambang $500 = Ekuitas $10.500 |
| **P/L Mengambang** | Profit/rugi yang belum terealisasi dari order terbuka | Order saat ini +$50 (belum ditutup) |
| **Level Margin** | Rasio Ekuitas terhadap Margin (%) | Ekuitas $10.500 / Margin $1.000 = 1050% |
| **Margin Call** | Peringatan ketika Level Margin turun di bawah ambang | Broker memperingatkan pada Level Margin 100% |
| **Stop Out** | Penutupan paksa ketika Level Margin sangat rendah | Broker menutup order pada Level Margin ~50% |
| **Drawdown** | Penurunan dari puncak saldo/ekuitas | Puncak $11.000 → $10.000 = drawdown $1.000 |
| **Slippage** | Selisih antara harga yang diharapkan dan harga eksekusi | Diminta 1.10000, terisi 1.10003 = slippage 3 pts |

**Penting untuk penggunaan API:**

```python
# Harga
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# Status akun
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# Order terbuka
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# Tutup order
await sugar.close(buy_ticket)

# Ubah SL/TP (harga absolut)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Jumlah Risiko
Jumlah pada akun yang bersedia Anda risikokan jika Stop Loss tercapai.

**Digunakan di:**

```python
# Ukuran lot untuk risiko 2% dengan SL 50 pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Buka dengan lot berbasis risiko
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Grid Trading
Strategi yang menempatkan beberapa order pending pada interval yang sama di sekitar harga saat ini.

**Cara kerjanya:**

1. Tempatkan order Buy Limit di bawah harga saat ini (misalnya setiap 20 pip)
2. Tempatkan order Sell Limit di atas harga saat ini (misalnya setiap 20 pip)
3. Saat harga berosilasi, order terpicu dan ditutup di TP
4. Bekerja paling baik di pasar yang bergerak dalam rentang

**Implementasi:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit di bawah Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit di atas Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> Proyek ini menyertakan orkestrator `grid_dca` siap pakai — lihat dokumentasi Strategies.

**PERINGATAN:** Volatilitas tinggi dapat memicu banyak order, sehingga meningkatkan eksposur.

---

### Scalping
Strategi cepat dengan profit kecil (5–25 pip) dan stop ketat (10–20 pip).

**Implementasi:**
```python
# Scalp dengan SL 10 pip, TP 15 pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### Trading Berita (OCO Straddle)
Menempatkan order stop di kedua sisi harga sebelum peristiwa berita besar.

**Implementasi:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pip

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... setelah salah satu sisi terpicu, hapus order pending yang tersisa ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> Proyek ini menyertakan orkestrator `oco_straddle` siap pakai — lihat dokumentasi Strategies.

**PERINGATAN:** Slippage saat berita dapat memicu kedua order.

---

### Batas Volume
Pembatasan broker pada ukuran order (min / max / langkah).

**Di PyMT4:** `normalize_lot` menyesuaikan nilai apa pun ke rentang dan langkah yang diizinkan broker:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (langkah 0.01)
```

Nilai min/max/langkah mentah berasal dari `symbol_params_many` di tingkat MT4Account jika Anda
membutuhkannya secara eksplisit.

---

## 🔑 Istilah Konfigurasi

### File Pengaturan
Contoh membaca pengaturan koneksi dari `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` memuat file ini dan juga mengikuti dua variabel
lingkungan yang menimpa file ketika diatur:

```bash
MRPC_API_KEY=mrpc_live_...        # menimpa api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # menimpa grpc_server
```

**Muat di Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **Jangan pernah commit kredensial sungguhan.** `settings.json` yang di-commit disertakan dengan
> placeholder; `.terminal_id` diabaikan oleh git.

---

## Istilah Lintas Komponen

### Operasi Batch
Menjalankan suatu tindakan pada beberapa order sekaligus.

**Metode (MT4Sugar):**
```python
# Tutup semua order terbuka (opsional difilter)
await sugar.close_all()                    # semuanya
await sugar.close_all(symbol="EURUSD")     # menurut simbol
await sugar.close_all(only_profit=True)    # hanya yang profit

# Batalkan order pending
await sugar.cancel_pendings(symbol="EURUSD")
```

**Kasus penggunaan:** Keluar darurat, pembersihan akhir sesi, reset strategi.

---

### 📝 Kueri Riwayat
Mengambil order masa lalu untuk analisis.

**Tingkat rendah (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**Tingkat tinggi (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**Kasus penggunaan:** Analisis kinerja, log trade, validasi strategi.

---

### Proyek Edukasi

Contoh dan helper PyMT4 adalah materi edukasi dan demonstrasi API, BUKAN sistem trading produksi.

**Implikasi:**

- Pelajari kode dan polanya ✅
- Ubah sesuai kebutuhan Anda ✅
- Uji di akun demo ✅
- Gunakan sebagai templat untuk strategi Anda ✅
- Jangan gunakan apa adanya dengan uang sungguhan ❌
- Jangan mengharapkan manajemen risiko tingkat produksi ❌

**Ingat:** Ini adalah contoh edukasi, bukan sistem produksi yang telah teruji di lapangan.

---

## Pola Khusus Python

### Penanganan Exception
Mekanisme penanganan error Python untuk error API.

**Exception koneksi / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"Koneksi gagal: {e}")
except ApiExceptionMT4 as e:
    print(f"Error API: {e}")
```

**Error operasi trading (lapisan Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order dibuka: tiket {ticket}")
except OrderRejected as e:
    print(f"Order ditolak: {e}")
except MT4Error as e:
    print(f"Error SDK: {e}")
```

---

### Type Hint
Pengetikan statis opsional Python untuk dukungan IDE yang lebih baik.

**Semua kode PyMT4 menggunakan type hint:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """Buka order market BUY. Mengembalikan nomor tiket."""
    ...
```

**Manfaat:**

- Pelengkapan otomatis di IDE
- Pemeriksaan tipe statis (mypy)
- Menangkap error sebelum runtime

---

### 🧱 Enum
Konstanta bernama untuk nilai protobuf.

**Enum PyMT4 berada pada modul `mt4_term_api_*_pb2` yang dihasilkan:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Operasi order (digunakan oleh order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# Mode pengurutan riwayat
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Di tingkat Sugar Anda jarang menyentuh enum secara langsung — Anda meneruskan `"buy"` / `"sell"`,
> jarak pip, dan harga, lalu SDK memetakannya ke nilai enum yang tepat.

**Dokumentasi:** [Referensi Penggunaan Enum](ENUMS_USAGE_REFERENCE.md)

---

## Lihat Juga

- **[Referensi API MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - Referensi API tingkat rendah
- **[Gambaran MT4Service](../MT4Service/MT4Service.Overview.md)** - API pembungkus bertipe
- **[Referensi MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API Sugar tingkat tinggi
- **[Manajemen Stream gRPC](GRPC_STREAM_MANAGEMENT.md)** - Panduan langganan streaming
- **[Referensi Kode Hasil](RETURN_CODES_REFERENCE.md)** - Referensi kode hasil
- **[Panduan Sandbox Kode Pengguna](USERCODE_SANDBOX_GUIDE.md)** - Cara menulis kode kustom
- **[Proyek Pertama Anda](Your_First_Project.md)** - Panduan penyiapan dan mulai cepat
- **[Referensi Penggunaan Enum](ENUMS_USAGE_REFERENCE.md)** - Semua enum yang tersedia
- **[Panduan Inspektur Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)** - Jelajahi tipe protobuf

---

"Trading dengan aman, tulis kode dengan rapi, dan semoga fungsi async Anda selalu di-await dengan anggun."
