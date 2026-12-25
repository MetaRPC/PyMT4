# Glosari PyMT4

> Istilah dan konsep khusus projek. Glosari ini merangkumi seni bina PyMT4, komponen, dan istilah automasi dagangan yang digunakan di seluruh kod sumber.

---

## 🏗️ Istilah Seni Bina

### Seni Bina Tiga Lapisan

Corak reka bentuk teras PyMT4 dengan tiga tahap abstraksi:

- **Tier 1 (MT4Account):** Komunikasi gRPC low-level dengan terminal MT4
- **Tier 2 (MT4Service):** Fasad berjenis di atas MT4Account dengan pembantu dagangan yang mudah
- **Tier 3 (MT4Sugar):** API high-level satu baris dengan corak sedia ada

---

### MT4Account

**🔹 Tier 1 - API Low-Level**

Lapisan asas yang menyediakan akses langsung kepada terminal MT4 melalui protokol gRPC.

**Ciri utama:**

- Panggilan gRPC mentah kepada terminal MT4
- Ketahanan sambungan terbina dalam dengan penyambungan semula automatik (`execute_with_reconnect`)
- Bekerja dengan objek protobuf Request/Response
- Kawalan penuh, kerumitan maksimum
- **18 kaedah API teras** (akaun, pesanan, sejarah, simbol/sebut harga, dagangan, penstriman) serta pembantu sambungan & strim
- Memulangkan objek Data protobuf
- Pengurusan sesi melalui GUID sesi terminal (`terminalInstanceGuid`)

**Bila digunakan:** Pengguna lanjutan yang memerlukan kawalan terperinci, integrasi tersuai, membina wrapper tersuai.

**Lokasi:** `package/MetaRpcMT4/mt4_account.py` (~1200 baris)

**Dokumentasi:** [Rujukan API MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 Tier 2 - Fasad Berjenis**

Lapisan tengah yang menyediakan tandatangan kaedah yang dipermudah tanpa boilerplate proto.

**Ciri utama:**

- Membalut **kesemua 18 operasi MT4Account** secara satu-ke-satu (nama yang sama: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- Menambah **pembantu dagangan** yang mudah: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` untuk nilai lalai pesanan yang dikongsi
- Mendedahkan lapisan high-level melalui sifat `service.sugar`
- Tujuan utama: lapisan perisian tengah seni bina yang menjadi asas MT4Sugar

**Bila digunakan:** Membina strategi tersuai yang memerlukan lebih kawalan daripada Sugar tetapi kurang boilerplate daripada MT4Account.

**Lokasi:** `app/MT4Service.py` (~985 baris)

**Dokumentasi:** [Gambaran MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 Tier 3 - API Kemudahan**

API high-level untuk operasi dagangan yang lazim.

**Ciri utama:**

- Sokongan pengurus konteks async (`async with MT4Sugar(service) as sugar`)
- Pembantu yang mengutamakan pip (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- Kemasukan pesanan bersepadu (`place_order`) dengan nilai lalai pintar (`set_defaults` / `with_defaults`)
- Operasi satu baris dan pemerhati latar belakang
- Petunjuk jenis di merata tempat
- **~60 kaedah high-level**
- **Titik mula terbaik** untuk kebanyakan kes penggunaan

**Ciri penting:**

- `buy_market(symbol, lots=...)` - satu baris untuk membuka pesanan pasaran
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - saiz lot automatik mengikut risiko
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - buka dengan SL/TP dalam pip
- `set_trailing_stop(ticket, distance_pips=...)` - trailing bergaya sisi pelayan
- `close_all(symbol=...)` - tutup pukal / keluar kecemasan

**Bila digunakan:** Pembangunan pantas, prototaip, strategi ringkas, skrip cepat.

**Lokasi:** `app/MT4Sugar.py` (~2230 baris)

**Dokumentasi:** [Rujukan MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Konsep Khusus Python

### Corak Async/Await
Model pengaturcaraan tak segerak terbina dalam Python.

**Semua kaedah dalam PyMT4 ialah async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Cipta dan sambung
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # Mesti menggunakan 'await' untuk semua operasi async
    summary = await account.account_summary()
    print(f"Baki: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# Jalankan fungsi async
asyncio.run(main())
```

**Mengapa async?**

- I/O tidak menyekat untuk panggilan gRPC
- Prestasi lebih baik untuk pelbagai operasi
- Boleh mengendalikan data penstriman dengan cekap
- Corak Python standard untuk operasi rangkaian

**Dokumentasi:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
Bekas data berstruktur Python.

**Lapisan Strategi menggunakan pratetap `@dataclass`** untuk konfigurasi yang kemas dan berjenis:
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

> Data akaun (`account_summary`) kembali sebagai **objek protobuf**, bukan dataclass.
> Akses medan berjenisnya secara langsung:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**Faedah dataclasses:**

- Petunjuk jenis untuk autolengkap IDE
- Akses atribut yang kemas (tiada kunci dict)
- `__repr__` dan `__eq__` automatik

---

### Penjana Async
Cara Python untuk menstrim data secara tak segerak.

**Kaedah penstriman low-level memulangkan penjana async:**
```python
# Penstriman memulangkan penjana async
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # Boleh berhenti pada bila-bila masa
    if some_condition:
        break

# Pembersihan automatik apabila gelung keluar
```

**Peraturan kritikal:**

- Gunakan `async for` untuk menggunakan data
- Penjana berhenti secara automatik apabila anda break
- Tiada pembersihan manual diperlukan

**Contoh dengan tamat masa:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("Tamat masa pemprosesan")
```

---

### Membaca Keadaan Akaun
MT4Sugar **tidak** mendedahkan baki/ekuiti sebagai sifat. Keadaan akaun datang daripada
`account_summary()` (melalui Service atau Account), yang memulangkan objek protobuf:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

Untuk harga langsung, gunakan pembantu sebut harga Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread dalam pip
```

---

### Pengurus Konteks
Corak Python untuk pembersihan sumber secara automatik.

**MT4Sugar menyokong `async with`:**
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

# Gunakan sugar dengan pengurus konteks
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# Pembersihan saluran secara manual masih disyorkan
await account.channel.close()
```

**Mengapa pengurus konteks?**

- Struktur kod yang lebih kemas
- Corak Python standard
- Penggunaan sumber yang berskop

**Penting: Pembersihan saluran secara manual**

`account.channel` ialah sambungan gRPC kepada terminal MT4. Panggil `await account.channel.close()` untuk:

- Menutup sambungan gRPC yang berterusan
- Melepaskan sumber rangkaian
- Mencegah kebocoran sambungan

**Corak yang disyorkan dengan pembersihan yang betul:**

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

    # Kerja di sini
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # Sentiasa bersihkan
```

---

## 📦 Konsep Teknikal

### Penormalan
Pelarasan parameter dagangan kepada keperluan broker.

**Apa yang dinormalkan:**

- **Volum (lot):** Dibundarkan kepada langkah volum broker (cth., 0.01)
- **Harga:** Dibundarkan kepada digit/saiz tick simbol (cth., 5 perpuluhan untuk EURUSD)

**Dalam PyMT4:** MT4Sugar mendedahkan pembantu yang jelas, kerana anda tidak perlu meneka:

```python
# Bundarkan saiz lot kepada langkah volum broker
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# Bundarkan harga kepada digit simbol
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# Saiz point / pip untuk simbol
point = await sugar.point("EURUSD")       # cth. 0.00001 (broker 5 digit)
pip   = await sugar.pip_size("EURUSD")    # cth. 0.0001
```

> `buy_market` / `buy_limit` / … menormalkan lot dan harga secara dalaman, jadi
> penormalan manual hanya diperlukan untuk pengiraan anda sendiri.

---

### Pengiraan Lot Berasaskan Risiko
Kira saiz posisi berdasarkan risiko akaun dan bukan saiz lot tetap.

**Kaedah (MT4Sugar):**

```python
# Saiz lot untuk % risiko tertentu dan jarak SL dalam pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Buka menggunakan lot berasaskan risiko
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# Risiko kewangan untuk lot tertentu + jarak SL
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**Kes penggunaan:** Pengurusan risiko yang konsisten merentas semua dagangan.

---

### Point berbanding Pip
**Point:** Pergerakan harga terkecil untuk sesuatu simbol (1 tick).

**Pip:** Unit forex tradisional (0.0001 untuk kebanyakan pasangan).

**Hubungan:**

- **Broker 5 digit:** 1 pip = 10 point (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **Broker 3 digit:** 1 pip = 10 point (USDJPY: 110.000 → 110.010 = 1 pip)

**Dalam PyMT4:** MT4Sugar **mengutamakan pip** — tukar dengan pembantu dan bukan kiraan tangan:

```python
# saiz pip / saiz point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# Tukar pip <-> delta harga mutlak
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Kemasukan Pesanan Berasaskan Pip
Buka pesanan dengan SL/TP yang dinyatakan dalam pip (biasa bagi pedagang forex).

**Kaedah (MT4Sugar):**

```python
# Pesanan pasaran dengan SL/TP dalam pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Pesanan pending: harga mutlak + SL/TP dalam pip
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> Anda juga boleh menghantar `sl_price=` / `tp_price=` mutlak dan bukan varian pip.

---

### Trailing Stop (Stop Mengekor)
Stop Loss dinamik yang mengikuti harga ke arah keuntungan.

**Dalam PyMT4:** MT4Sugar menjalankan pekerja trailing latar belakang untuk anda:

```python
# Mulakan trailing: kekalkan SL ~20 pip di belakang harga, kemas kini dalam langkah 5 pip
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# Hentikan trailing untuk tiket itu
await sugar.unset_trailing_stop(ticket)
```

**Kes penggunaan:** Mengunci keuntungan pada pasaran yang sedang trending.

---

### Breakeven (Titik Pulang Modal)
Memindahkan Stop Loss ke (atau melepasi) harga masuk untuk menghapuskan risiko.

**Kaedah (MT4Sugar):**
```python
# Kira harga breakeven daripada harga masuk (pembantu segerak — tiada await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# Pindahkan SL secara automatik ke breakeven apabila pesanan cukup jauh dalam keuntungan
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# Atau pindahkan SL ke harga mutlak secara manual
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging (Lindung Nilai)
Membuka pesanan bertentangan untuk mengunci tahap untung/rugi semasa.

**Pelaksanaan:**
```python
# Pesanan utama
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... harga bergerak menentang anda ...

# Lindung nilai
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**AMARAN:** Tidak semua broker/peraturan membenarkan hedging. Broker AS biasanya tidak menyokongnya.

---

### Pesanan Pending
Pesanan yang dilaksanakan secara automatik apabila harga mencapai tahap yang ditentukan.

**Jenis:**

- **BUY LIMIT:** Beli pada harga DI BAWAH semasa (jangka pullback, kemudian naik)
- **SELL LIMIT:** Jual pada harga DI ATAS semasa (jangka rally, kemudian turun)
- **BUY STOP:** Beli pada harga DI ATAS semasa (breakout naik)
- **SELL STOP:** Jual pada harga DI BAWAH semasa (breakout turun)

**Kaedah (MT4Sugar):**
```python
# Buy limit tanpa SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit dengan SL/TP dalam pip
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop dengan SL/TP mutlak
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# Batalkan pesanan pending (boleh ditapis mengikut simbol/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 Istilah gRPC dan Protokol

### gRPC
Rangka kerja RPC (Remote Procedure Call) berprestasi tinggi yang menggunakan HTTP/2.

**Dalam PyMT4:**

- Lapisan MT4Account menghantar permintaan gRPC kepada gerbang MetaRPC
- Corak Request/Response untuk semua operasi
- Async/await untuk panggilan yang tidak menyekat

**Persediaan sambungan:**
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
Protocol Buffers - format pensirian data Google yang neutral bahasa.

**Dalam PyMT4:**

- Semua kaedah MT4Account menggunakan mesej protobuf Request/Response
- Dijana ke dalam modul `MetaRpcMT4.mt4_term_api_*_pb2`
- Pensirian binari yang cekap, struktur mesej yang selamat jenis

**Contoh:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Nilai ENUM berada pada modul pb2 yang dijana
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account memulangkan objek Data protobuf. MT4Service dan MT4Sugar membuka bahagian
> yang biasanya anda perlukan kepada jenis Python biasa (float, int, dict, tiket int).

---

### Kod Pulangan & Ralat
Cara kegagalan dagangan muncul dalam PyMT4.

- **MT4Account** membangkitkan `ApiExceptionMT4` apabila pelayan memulangkan ralat, dan
  `ConnectExceptionMT4` jika anda memanggil kaedah sebelum bersambung.
- **MT4Sugar** membangkitkan subkelas `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) dengan butiran berstruktur.
- Pembantu pesanan memulangkan **nombor tiket** (`int`) apabila berjaya.

**Contoh:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Dagangan berjaya! Tiket: {ticket}")
except OrderRejected as e:
    print(f"Pesanan ditolak: {e}")
except ApiExceptionMT4 as e:
    print(f"Ralat pelayan: {e}")
```

**Dokumentasi:** [Rujukan Kod Pulangan](RETURN_CODES_REFERENCE.md)

---

### 📡 Corak Penstriman
Strim data masa nyata.

**Low-level (penjana async pada MT4Account):**
```python
# Strim data tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # pembersihan automatik

# Strim peristiwa dagangan
async for ev in account.on_trade():
    print(f"Jenis: {ev.type}")

# Strim kemas kini P&L pesanan terbuka
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**High-level (pemerhati callback pada MT4Sugar):**
```python
# Daftar callback; memulangkan id pemerhatian
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... kemudian ...
await sugar.unwatch(watch_id)
```

**Dengan tamat masa (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # maksimum 60 saat
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**Dokumentasi:** [Pengurusan Strim gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ Istilah Dagangan

### Istilah Dagangan Asas

Konsep dagangan teras yang mesti difahami oleh setiap pedagang sebelum bekerja dengan MT4.

| Istilah | Penerangan | Contoh / Butiran |
|------|-------------|-------------------|
| **Bid** | Harga apabila broker **membeli** daripada anda (anda **menjual** pada Bid) | EURUSD Bid: 1.10000 |
| **Ask** | Harga apabila broker **menjual** kepada anda (anda **membeli** pada Ask) | EURUSD Ask: 1.10002 |
| **Spread** | Perbezaan antara Ask dan Bid (komisen broker) | Ask 1.10002 − Bid 1.10000 = spread 2 pip |
| **Long / Buy** | Membuka pesanan BUY (untung apabila harga naik) | Beli EURUSD pada 1.10000, tutup pada 1.10050 = +50 pip |
| **Short / Sell** | Membuka pesanan SELL (untung apabila harga turun) | Jual EURUSD pada 1.10000, tutup pada 1.09950 = +50 pip |
| **Order** | Dagangan pada akaun — pasaran atau pending (MT4 mempunyai satu senarai pesanan) | BUY 0.1 lot EURUSD pada 1.10000 |
| **Market Order** | Pesanan yang dilaksanakan serta-merta pada harga semasa | BUY EURUSD pada harga Ask semasa |
| **Pending Order** | Pesanan yang dicetuskan secara automatik apabila harga mencapai sesuatu tahap | BUY LIMIT pada 1.09950 |
| **Lot / Volume** | Saiz posisi (1 lot = 100,000 unit mata wang asas) | 0.01 lot = 1,000 unit (micro lot) |
| **Stop Loss (SL)** | Tahap harga untuk keluar automatik yang mengehadkan kerugian | SL pada 1.09950 mengehadkan kerugian kepada 50 pip |
| **Take Profit (TP)** | Tahap harga untuk keluar automatik yang mengambil keuntungan | TP pada 1.10050 mengunci keuntungan 50 pip |
| **Pip** | Unit standard pergerakan harga (0.0001 untuk kebanyakan forex) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | Pergerakan harga terkecil (1 tick) | Untuk broker 5 digit: 1 pip = 10 point |
| **Leverage** | Modal yang dipinjam daripada broker (cth., 1:100) | Dengan 1:100, kawal $100,000 dengan margin $1,000 |
| **Margin** | Dana yang dikunci sebagai cagaran untuk pesanan terbuka | 1 lot EURUSD pada 1:100 ≈ margin $1,000 |
| **Free Margin** | Dana tersedia untuk membuka pesanan baharu | Equity − Margin |
| **Balance** | Dana akaun tanpa mengambil kira pesanan terbuka | Deposit awal + P/L dagangan yang ditutup |
| **Equity** | Nilai akaun semasa (Balance ± P/L terapung) | Balance $10,000 + Floating $500 = Equity $10,500 |
| **Floating P/L** | Untung/rugi belum direalisasi bagi pesanan terbuka | Pesanan kini +$50 (belum ditutup) |
| **Margin Level** | Nisbah Equity kepada Margin (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Amaran apabila Margin Level jatuh di bawah ambang | Broker memberi amaran pada Margin Level 100% |
| **Stop Out** | Penutupan paksa apabila Margin Level sangat rendah | Broker menutup pesanan pada Margin Level ~50% |
| **Drawdown** | Penurunan daripada puncak baki/ekuiti | Puncak $11,000 → $10,000 = drawdown $1,000 |
| **Slippage** | Perbezaan antara harga yang dijangka dan harga yang dilaksanakan | Diminta 1.10000, diisi 1.10003 = slippage 3 pts |

**Kritikal untuk penggunaan API:**

```python
# Harga
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# Keadaan akaun
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# Pesanan terbuka
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# Tutup pesanan
await sugar.close(buy_ticket)

# Ubah suai SL/TP (harga mutlak)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Jumlah Risiko
Jumlah akaun yang anda sanggup risikokan jika Stop Loss terkena.

**Digunakan dalam:**

```python
# Saiz lot untuk risiko 2% dengan SL 50 pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# Buka dengan lot berasaskan risiko
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Dagangan Grid
Strategi yang meletakkan beberapa pesanan pending pada selang yang sama di sekitar harga semasa.

**Cara ia berfungsi:**

1. Letakkan pesanan Buy Limit di bawah harga semasa (cth., setiap 20 pip)
2. Letakkan pesanan Sell Limit di atas harga semasa (cth., setiap 20 pip)
3. Apabila harga berayun, pesanan dicetuskan dan ditutup pada TP
4. Berfungsi paling baik dalam pasaran yang bergerak dalam julat

**Pelaksanaan:**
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

> Projek ini menyertakan orchestrator `grid_dca` yang sedia ada — lihat dokumentasi Strategies.

**AMARAN:** Volatiliti tinggi boleh mencetuskan banyak pesanan, meningkatkan pendedahan.

---

### Scalping (Dagangan Pantas)
Strategi pantas dengan keuntungan kecil (5–25 pip) dan stop yang ketat (10–20 pip).

**Pelaksanaan:**
```python
# Scalp dengan SL 10 pip, TP 15 pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### Dagangan Berita (OCO Straddle)
Meletakkan pesanan stop pada kedua-dua sisi harga sebelum peristiwa berita utama.

**Pelaksanaan:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pip

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... selepas satu sisi dicetuskan, buang pesanan pending yang tinggal ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> Projek ini menyertakan orchestrator `oco_straddle` yang sedia ada — lihat dokumentasi Strategies.

**AMARAN:** Slippage semasa berita boleh mencetuskan kedua-dua pesanan.

---

### Had Volum
Sekatan broker terhadap saiz pesanan (min / max / step).

**Dalam PyMT4:** `normalize_lot` menyesuaikan sebarang nilai ke dalam julat dan langkah yang dibenarkan broker:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

Nilai mentah min/max/step datang daripada `symbol_params_many` pada tahap MT4Account jika anda
memerlukannya secara jelas.

---

## 🔑 Istilah Konfigurasi

### Fail Tetapan
Contoh membaca tetapan sambungan daripada `examples/0_common/settings.json`:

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

`examples/0_common/demo_helpers.py` memuatkan fail ini dan juga mematuhi dua pembolehubah
persekitaran yang mengatasi fail apabila ditetapkan:

```bash
MRPC_API_KEY=mrpc_live_...        # mengatasi api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # mengatasi grpc_server
```

**Muat dalam Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **Jangan sekali-kali commit kelayakan sebenar.** `settings.json` yang di-commit disertakan dengan
> pemegang tempat; `.terminal_id` diabaikan oleh git.

---

## Istilah Merentas Komponen

### Operasi Kelompok
Melaksanakan sesuatu tindakan merentas beberapa pesanan sekaligus.

**Kaedah (MT4Sugar):**
```python
# Tutup semua pesanan terbuka (boleh ditapis)
await sugar.close_all()                    # semuanya
await sugar.close_all(symbol="EURUSD")     # mengikut simbol
await sugar.close_all(only_profit=True)    # hanya yang untung

# Batalkan pesanan pending
await sugar.cancel_pendings(symbol="EURUSD")
```

**Kes penggunaan:** Keluar kecemasan, pembersihan akhir sesi, tetapan semula strategi.

---

### 📝 Pertanyaan Sejarah
Mendapatkan semula pesanan lalu untuk analisis.

**Low-level (MT4Account):**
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

**High-level (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**Kes penggunaan:** Analisis prestasi, log dagangan, pengesahan strategi.

---

### Projek Pendidikan

Contoh dan pembantu PyMT4 ialah bahan pendidikan dan demonstrasi API, BUKAN sistem dagangan pengeluaran.

**Implikasi:**

- Kaji kod dan corak ✅
- Ubah suai mengikut keperluan anda ✅
- Uji pada akaun demo ✅
- Gunakan sebagai templat untuk strategi anda ✅
- Jangan gunakan seadanya dengan wang sebenar ❌
- Jangan jangka pengurusan risiko gred pengeluaran ❌

**Ingat:** Ini ialah contoh pendidikan, bukan sistem pengeluaran yang telah diuji dalam keadaan sebenar.

---

## Corak Khusus Python

### Pengendalian Pengecualian
Mekanisme pengendalian ralat Python untuk ralat API.

**Pengecualian sambungan / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"Sambungan gagal: {e}")
except ApiExceptionMT4 as e:
    print(f"Ralat API: {e}")
```

**Ralat operasi dagangan (lapisan Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Pesanan dibuka: tiket {ticket}")
except OrderRejected as e:
    print(f"Pesanan ditolak: {e}")
except MT4Error as e:
    print(f"Ralat SDK: {e}")
```

---

### Petunjuk Jenis
Penaipan statik pilihan Python untuk sokongan IDE yang lebih baik.

**Semua kod PyMT4 menggunakan petunjuk jenis:**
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
    """Buka pesanan pasaran BUY. Memulangkan nombor tiket."""
    ...
```

**Faedah:**

- Autolengkap IDE
- Semakan jenis statik (mypy)
- Menangkap ralat sebelum masa jalan

---

### 🧱 Enum
Pemalar bernama untuk nilai protobuf.

**Enum PyMT4 berada pada modul `mt4_term_api_*_pb2` yang dijana:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Operasi pesanan (digunakan oleh order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# Mod isihan sejarah
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Pada tahap Sugar anda jarang menyentuh enum secara langsung — anda menghantar `"buy"` / `"sell"`,
> jarak pip dan harga, dan SDK memetakannya kepada nilai enum yang betul.

**Dokumentasi:** [Rujukan Penggunaan Enums](ENUMS_USAGE_REFERENCE.md)

---

## Lihat Juga

- **[Rujukan API MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - Rujukan API low-level
- **[Gambaran MT4Service](../MT4Service/MT4Service.Overview.md)** - API fasad berjenis
- **[Rujukan MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API Sugar high-level
- **[Pengurusan Strim gRPC](GRPC_STREAM_MANAGEMENT.md)** - Panduan langganan penstriman
- **[Rujukan Kod Pulangan](RETURN_CODES_REFERENCE.md)** - Rujukan kod pulangan
- **[Panduan User Code Sandbox](USERCODE_SANDBOX_GUIDE.md)** - Cara menulis kod tersuai
- **[Projek Pertama Anda](Your_First_Project.md)** - Panduan persediaan dan mula pantas
- **[Rujukan Penggunaan Enums](ENUMS_USAGE_REFERENCE.md)** - Semua enum yang tersedia
- **[Panduan Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - Terokai jenis protobuf

---

"Berdagang dengan selamat, tulis kod dengan kemas, dan semoga fungsi async anda sentiasa await dengan anggun."
