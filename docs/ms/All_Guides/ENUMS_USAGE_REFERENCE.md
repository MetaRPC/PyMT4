# Rujukan Penggunaan ENUM - MT4Account (Python)

> Jadual carian kehadiran ENUM untuk semua kaedah low-level MT4Account.
> Setiap kaedah, nama enum dan bilangan nilai di bawah diambil terus daripada
> definisi protobuf `MetaRpcMT4`.

---

## ✅ Statistik Ringkasan

| Kumpulan Kaedah | Dengan ENUM | Jumlah | Peratusan |
|--------------|------------|-------|------------|
| **Maklumat Akaun** | 1 | 1 | 100% |
| **Pesanan & Sejarah** | 2 | 3 | 67% |
| **Simbol & Sebut Harga** | 2 | 6 | 33% |
| **Operasi Dagangan** | 2 | 4 | 50% |
| **Kaedah Streaming** | 2 | 4 | 50% |
| **JUMLAH** | **9** | **18** | **50%** |

> MT4 mempunyai satu senarai pesanan (tiada pecahan positions/deals seperti dalam MT5) dan
> tiada Depth-of-Market, `order_check` atau kaedah `order_calc_*` — itu hanya untuk MT5.

---

## 👤 1. Maklumat Akaun (1 kaedah)

### 1/1 kaedah menggunakan ENUM (100%)

| Kaedah | Bilangan ENUM | Penerangan | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[In: 0, Out: 2]**<br>Jumlah: 2 ENUM | Dapatkan semua data akaun dalam satu panggilan (DISYORKAN) | - | `EnumAccountTradeMode` (3 nilai) - Jenis akaun: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 nilai) - Mod pengiraan margin |

---

## 📋 2. Pesanan & Sejarah (3 kaedah)

### 2/3 kaedah menggunakan ENUM (67%)

| Kaedah | Bilangan ENUM | Penerangan | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[In: 1, Out: 1]**<br>Jumlah: 2 ENUM | Dapatkan semua pesanan yang sedang terbuka (pasaran + pending) | `EnumOpenedOrderSortType` (4 nilai) - Mod isihan | `OpenedOrderType` (8 nilai) - Operasi pesanan: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Dapatkan nombor tiket sahaja (ringan) | - | - |
| **orders_history** | **[In: 1, Out: 1]**<br>Jumlah: 2 ENUM | Dapatkan pesanan sejarah (ditutup) dengan pagination | `EnumOrderHistorySortType` (6 nilai) - Mod isihan | `OpenedOrderType` (8 nilai) - Jenis operasi pesanan |

---

## 📊 3. Simbol & Sebut Harga (6 kaedah)

### 2/6 kaedah menggunakan ENUM (33%)

| Kaedah | Bilangan ENUM | Penerangan | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Senaraikan semua simbol yang tersedia pada akaun | - | - |
| **quote** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Dapatkan sebut harga satu simbol (Bid/Ask) | - | - |
| **quote_many** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Dapatkan sebut harga untuk beberapa simbol sekaligus | - | - |
| **quote_history** | **[In: 1, Out: 0]**<br>Jumlah: 1 ENUM (9 nilai) | Dapatkan sejarah bar OHLC untuk satu simbol | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 nilai) - Timeframe: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[In: 0, Out: 3]**<br>Jumlah: 3 ENUM | Dapatkan parameter terperinci untuk berbilang simbol | - | **3 ENUM dalam SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 nilai) - Mod pengiraan margin<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 nilai) - Kebenaran dagangan<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 nilai) - Mod pelaksanaan |
| **tick_value_with_size** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Dapatkan nilai tick / saiz tick / saiz kontrak | - | - |

---

## 💰 4. Operasi Dagangan (4 kaedah)

### 2/4 kaedah menggunakan ENUM (50%)

| Kaedah | Bilangan ENUM | Penerangan | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[In: 1, Out: 0]**<br>Jumlah: 1 ENUM (6 nilai) | Hantar pesanan pasaran atau pending | `OrderSendOperationType` (6 nilai) - Operasi: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Ubah SL/TP/harga pesanan sedia ada | - | - |
| **order_close_delete** | **[In: 0, Out: 1]**<br>Jumlah: 1 ENUM (2 nilai) | Tutup pesanan pasaran atau padam yang pending | - | `OrderCloseDeleteMode` (2 nilai): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Tutup pesanan dengan pesanan bertentangan | - | - |

---

## 📡 5. Kaedah Streaming (4 kaedah)

### 2/4 kaedah menggunakan ENUM (50%)

| Kaedah | Bilangan ENUM | Penerangan | ENUM Input | ENUM Output |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Strim data tick (kemas kini Bid/Ask) | - | - |
| **on_trade** | **[In: 0, Out: 2]**<br>Jumlah: 2 ENUM | Strim peristiwa dagangan (pesanan baharu/dikemas kini) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 nilai) - Kumpulan peristiwa: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 nilai) - Operasi pesanan dalam payload peristiwa |
| **on_opened_orders_tickets** | **[In: 0, Out: 0]**<br>Jumlah: 0 ENUM | Strim perubahan senarai tiket | - | - |
| **on_opened_orders_profit** | **[In: 0, Out: 2]**<br>Jumlah: 2 ENUM | Strim kemas kini P&L pesanan terbuka | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 nilai) - Kumpulan peristiwa<br>`SUB_ORDER_OPERATION_TYPE` (6 nilai) - Operasi pesanan dalam payload |

---

## 🗂 Semua jenis ENUM sepintas lalu

| ENUM | Nilai | Modul | Digunakan oleh |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (in) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (in) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (out) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (out) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (in) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (out) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (in) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |

---

## Nota Penting

### Akses ENUM Python

Python mengakses ENUM melalui modul protobuf `mt4_term_api_*`:

**Betul:**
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

### Kes Khas

**1. Enum operasi pesanan datang dalam tiga bentuk.**
`OrderSendOperationType` (`OC_OP_*`, digunakan untuk *menghantar* pesanan), `OpenedOrderType`
(`OO_OP_*`, jenis yang dilaporkan semula pada pesanan terbuka/sejarah) dan
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, digunakan dalam peristiwa streaming) menerangkan
enam operasi yang sama tetapi merupakan jenis enum yang berbeza — jangan campurkan nama nilainya.
`OpenedOrderType` mempunyai dua entri tambahan yang tidak boleh didagangkan, `OO_OP_BALANCE` dan
`OO_OP_CREDIT`, yang digunakan untuk rekod sejarah baki/kredit.

**2. Kod yang dipulangkan bukan ENUM.**
Kod pulangan/ralat operasi dagangan ialah integer biasa, bukan enum bertaip. Lihat
[Rujukan Kod Pulangan](RETURN_CODES_REFERENCE.md).

---

## Lihat juga

- [MT4Account — Rujukan API](../MT4Account/MT4Account.Master.Overview.md)
- [Rujukan Kod Pulangan](RETURN_CODES_REFERENCE.md)
- [Panduan Permulaan](GETTING_STARTED.md)
