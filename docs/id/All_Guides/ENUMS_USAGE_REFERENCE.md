# Referensi Penggunaan ENUM - MT4Account (Python)

> Tabel pencarian keberadaan ENUM untuk semua metode low-level MT4Account.
> Setiap metode, nama enum, dan jumlah nilai di bawah diambil langsung dari
> definisi protobuf `MetaRpcMT4`.

---

## ✅ Statistik Ringkas

| Grup Metode | Dengan ENUM | Total | Persentase |
|--------------|------------|-------|------------|
| **Informasi Akun** | 1 | 1 | 100% |
| **Order & Riwayat** | 2 | 3 | 67% |
| **Simbol & Kuotasi** | 2 | 6 | 33% |
| **Operasi Trading** | 2 | 4 | 50% |
| **Metode Streaming** | 2 | 4 | 50% |
| **TOTAL** | **9** | **18** | **50%** |

> MT4 memiliki satu daftar order (tidak ada pemisahan posisi/deal seperti di MT5) dan
> tidak ada Depth-of-Market, `order_check`, atau metode `order_calc_*` — itu hanya ada di MT5.

---

## 👤 1. Informasi Akun (1 metode)

### 1/1 metode menggunakan ENUM (100%)

| Metode | Jumlah ENUM | Deskripsi | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[Masuk: 0, Keluar: 2]**<br>Total: 2 ENUM | Ambil semua data akun dalam satu panggilan (DIREKOMENDASIKAN) | - | `EnumAccountTradeMode` (3 nilai) - Tipe akun: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 nilai) - Mode perhitungan margin |

---

## 📋 2. Order & Riwayat (3 metode)

### 2/3 metode menggunakan ENUM (67%)

| Metode | Jumlah ENUM | Deskripsi | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[Masuk: 1, Keluar: 1]**<br>Total: 2 ENUM | Ambil semua order yang sedang terbuka (market + pending) | `EnumOpenedOrderSortType` (4 nilai) - Mode pengurutan | `OpenedOrderType` (8 nilai) - Operasi order: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Ambil hanya nomor ticket (ringan) | - | - |
| **orders_history** | **[Masuk: 1, Keluar: 1]**<br>Total: 2 ENUM | Ambil order historis (tertutup) dengan paginasi | `EnumOrderHistorySortType` (6 nilai) - Mode pengurutan | `OpenedOrderType` (8 nilai) - Tipe operasi order |

---

## 📊 3. Simbol & Kuotasi (6 metode)

### 2/6 metode menggunakan ENUM (33%)

| Metode | Jumlah ENUM | Deskripsi | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Daftar semua simbol yang tersedia di akun | - | - |
| **quote** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Ambil kuotasi satu simbol (Bid/Ask) | - | - |
| **quote_many** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Ambil kuotasi untuk beberapa simbol sekaligus | - | - |
| **quote_history** | **[Masuk: 1, Keluar: 0]**<br>Total: 1 ENUM (9 nilai) | Ambil riwayat bar OHLC untuk suatu simbol | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 nilai) - Timeframe: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[Masuk: 0, Keluar: 3]**<br>Total: 3 ENUM | Ambil parameter terperinci untuk beberapa simbol | - | **3 ENUM di SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 nilai) - Mode perhitungan margin<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 nilai) - Izin trading<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 nilai) - Mode eksekusi |
| **tick_value_with_size** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Ambil nilai tick / ukuran tick / ukuran kontrak | - | - |

---

## 💰 4. Operasi Trading (4 metode)

### 2/4 metode menggunakan ENUM (50%)

| Metode | Jumlah ENUM | Deskripsi | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[Masuk: 1, Keluar: 0]**<br>Total: 1 ENUM (6 nilai) | Kirim order market atau pending | `OrderSendOperationType` (6 nilai) - Operasi: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Ubah SL/TP/harga order yang sudah ada | - | - |
| **order_close_delete** | **[Masuk: 0, Keluar: 1]**<br>Total: 1 ENUM (2 nilai) | Tutup order market atau hapus order pending | - | `OrderCloseDeleteMode` (2 nilai): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Tutup suatu order dengan order yang berlawanan | - | - |

---

## 📡 5. Metode Streaming (4 metode)

### 2/4 metode menggunakan ENUM (50%)

| Metode | Jumlah ENUM | Deskripsi | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Stream data tick (pembaruan Bid/Ask) | - | - |
| **on_trade** | **[Masuk: 0, Keluar: 2]**<br>Total: 2 ENUM | Stream peristiwa trading (order baru/diperbarui) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 nilai) - Grup peristiwa: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 nilai) - Operasi order dalam payload peristiwa |
| **on_opened_orders_tickets** | **[Masuk: 0, Keluar: 0]**<br>Total: 0 ENUM | Stream perubahan daftar ticket | - | - |
| **on_opened_orders_profit** | **[Masuk: 0, Keluar: 2]**<br>Total: 2 ENUM | Stream pembaruan P&L order terbuka | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 nilai) - Grup peristiwa<br>`SUB_ORDER_OPERATION_TYPE` (6 nilai) - Operasi order dalam payload |

---

## 🗂 Semua tipe ENUM secara sekilas

| ENUM | Nilai | Modul | Digunakan oleh |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (keluar) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (keluar) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (masuk) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (masuk) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (keluar) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (keluar) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (keluar) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (keluar) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (masuk) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (keluar) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (masuk) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (keluar) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (keluar) |

---

## Catatan Penting

### Akses ENUM di Python

Python mengakses ENUM melalui modul protobuf `mt4_term_api_*`:

**Benar:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# Menggunakan nilai ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**Salah:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### Kasus Khusus

**1. Enum operasi order hadir dalam tiga varian.**
`OrderSendOperationType` (`OC_OP_*`, digunakan untuk *mengirim* order), `OpenedOrderType`
(`OO_OP_*`, tipe yang dilaporkan kembali pada order terbuka/riwayat) dan
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, digunakan di dalam peristiwa streaming) menjelaskan
enam operasi yang sama tetapi merupakan tipe enum yang berbeda — jangan campur nama nilainya.
`OpenedOrderType` memiliki dua entri tambahan yang tidak dapat diperdagangkan, `OO_OP_BALANCE` dan
`OO_OP_CREDIT`, yang digunakan untuk catatan riwayat saldo/kredit.

**2. Kode yang dikembalikan bukan ENUM.**
Kode hasil/error operasi trading adalah bilangan bulat biasa, bukan enum bertipe. Lihat
[Referensi Kode Hasil](RETURN_CODES_REFERENCE.md).

---

## Lihat Juga

- [MT4Account — Referensi API](../MT4Account/MT4Account.Master.Overview.md)
- [Referensi Kode Hasil](RETURN_CODES_REFERENCE.md)
- [Panduan Awal](GETTING_STARTED.md)
