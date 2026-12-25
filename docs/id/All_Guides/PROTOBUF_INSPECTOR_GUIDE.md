# Protobuf Inspector - Penjelajah Tipe Interaktif

> **Utilitas pengembang interaktif untuk menjelajahi tipe, field, enum, dan struktur data protobuf MT4 dari API gRPC MT4**

---

## 🏛️ Apa yang Dilakukan Alat Ini

Protobuf Inspector adalah **alat baris perintah interaktif** yang membantu Anda menjelajahi struktur API gRPC MT4:

- Pencarian interaktif untuk tipe, field, dan enum
- Inspeksi struktur pesan protobuf
- Penemuan tingkat field - temukan tipe mana yang berisi field tertentu
- Penemuan tipe field - temukan field berdasarkan tipe datanya (double, string, enum, dll.)
- Penjelajahan nilai enum - lihat semua nilai enum yang mungkin
- Pelacakan penggunaan enum - temukan di mana enum tertentu digunakan
- Penjelajahan tipe dengan filter
- Ekspor JSON - ekspor struktur tipe untuk dokumentasi
- Statistik - tipe field, jumlah enum, metrik komprehensif

Alat ini **offline** — ia membaca deskriptor protobuf `MetaRpcMT4` yang dihasilkan, jadi koneksi MT4 tidak diperlukan.

---

## 🏁 Memulai

### Menjalankan Inspector

```bash
cd examples
python main.py inspect
```

Anda akan melihat prompt interaktif:

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 Perintah yang Tersedia

| Perintah | Deskripsi | Contoh |
|---------|-------------|---------|
| `list` atau `ls` | Tampilkan semua tipe protobuf yang tersedia | `list` |
| `list --request` | Tampilkan hanya tipe Request | `list --request` |
| `list --reply` | Tampilkan hanya tipe Reply | `list --reply` |
| `<TypeName>` | Inspeksi struktur tipe tertentu | `OpenedOrderInfo` |
| `search <text>` atau `find <text>` | Cari tipe yang berisi teks | `search Order` |
| `field <name>` | Temukan semua tipe dengan field tertentu | `field ticket` |
| `findtype <type>` | Temukan semua field dengan tipe tertentu | `findtype double` |
| `enum <name>` | Tampilkan semua nilai enum | `enum OrderSendOperationType` |
| `whereenum <name>` | Temukan di mana enum digunakan | `whereenum OpenedOrderType` |
| `export <TypeName>` | Ekspor struktur tipe ke JSON | `export OrderSendData` |
| `stats` | Tampilkan statistik terperinci | `stats` |
| `help` atau `?` | Tampilkan pesan bantuan | `help` |
| `exit` / `quit` / `q` | Keluar dari inspector | `exit` |

---

## Contoh Praktis

### Contoh 1: Inspeksi field suatu tipe

**Perintah:**
```
> OpenedOrderInfo
```

**Keluaran:**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### Contoh 2: Temukan tipe mana yang memiliki field "ticket"

**Perintah:**
```
> field ticket
```

**Keluaran:**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### Contoh 3: Lihat nilai enum operasi order

MT4 memiliki enum operasi order yang berbeda untuk konteks yang berbeda. Yang digunakan untuk
**mengirim** order:

**Perintah:**
```
> enum OrderSendOperationType
```

**Keluaran:**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

Yang dilaporkan kembali pada order **terbuka / riwayat**:

**Perintah:**
```
> enum OpenedOrderType
```

**Keluaran:**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**Catatan:** Ada juga `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) yang digunakan di dalam event streaming.
Lihat [Referensi Penggunaan ENUM](ENUMS_USAGE_REFERENCE.md).

---

### Contoh 4: Temukan semua tipe yang terkait dengan "Order"

**Perintah:**
```
> search Order
```

**Keluaran:**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### Contoh 5: Tampilkan semua tipe yang tersedia

**Perintah:**
```
> list
```

**Keluaran (dikelompokkan menurut kategori):**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### Contoh 6: Temukan di mana enum digunakan

**Perintah:**
```
> whereenum OpenedOrderType
```

**Keluaran:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### Contoh 7: Ekspor tipe ke JSON

**Perintah:**
```
> export OrderSendData
```

**Keluaran:**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### Contoh 8: Tampilkan statistik

**Perintah:**
```
> stats
```

**Keluaran:**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ Cakupan

Saat Anda menjalankan inspector, cakupannya meliputi:

- **Tipe pesan:** 193 (semua tipe pesan gRPC MetaRpcMT4)
- **Enum:** 18 (99 nilai enum secara total)
- **Field:** 816 di semua tipe
- **Tipe field:** 108 tipe protobuf yang berbeda

---

## Enum yang Sering Digunakan

| Nama Enum | Deskripsi | Nilai |
|-----------|-------------|--------|
| `OrderSendOperationType` | Operasi untuk `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | Operasi pada order terbuka / riwayat (`OO_OP_*`, termasuk BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | Operasi di dalam event streaming (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Tutup market vs hapus pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | Mode pengurutan untuk `opened_orders` | 4 |
| `EnumOrderHistorySortType` | Mode pengurutan untuk `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | Timeframe untuk `quote_history` | 9 |
| `EnumAccountTradeMode` | Jenis akun: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Mode perhitungan margin | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Izin trading simbol (dari `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Grup event streaming (OrderProfit / OrderUpdate) | 2 |

Lihat [Referensi Penggunaan ENUM](ENUMS_USAGE_REFERENCE.md) untuk metode mana yang menggunakan enum mana.

---

## Fitur

| Fitur | Deskripsi |
|---------|-------------|
| **Pencarian tidak peka huruf besar/kecil** | `search Order` = `search order` |
| **Pencocokan field parsial** | `field profit` menemukan `profit` dan `take_profit` |
| **Kategorisasi tipe** | Menampilkan tag `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **Pemfilteran kategori** | `list --request`, `list --reply` |
| **Pencarian tipe field** | `findtype double` menemukan semua field double |
| **Pelacakan penggunaan enum** | `whereenum <name>` menampilkan di mana enum digunakan |
| **Ekspor JSON** | `export <TypeName>` mengeluarkan JSON terstruktur |
| **Statistik terperinci** | `stats` menampilkan metrik komprehensif |
| **Nomor field protobuf** | Menampilkan field `#N` untuk setiap field |
| **Pesan kesalahan cerdas** | Menyarankan alternatif ketika tipe tidak ditemukan |

---

## Detail Implementasi

Protobuf Inspector menggunakan refleksi Python untuk:

1. Mendaftarkan semua tipe protobuf saat startup
2. Membangun indeks di memori (nama field → tipe, tipe field → field, enum → penggunaan)
3. Menyediakan pencarian dan lookup instan
4. Mengekspor ke JSON dengan metadata lengkap

**File sumber:** `examples/0_common/16_protobuf_inspector.py`

**Modul yang dipindai:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (event streaming)
- `mt4_term_api_connection_pb2` (manajemen koneksi)

---

## Catatan Teknis

- **Koneksi MT4 tidak diperlukan** — sepenuhnya offline; ia memeriksa definisi tipe.
- **Pencarian instan** — indeks di memori untuk lookup cepat.
- **Hanya untuk pengembangan** — tidak dimaksudkan untuk penggunaan produksi.
- **Refleksi Python** — menggunakan API `DESCRIPTOR` protobuf untuk introspeksi.
- **Ekspor JSON** — kompatibel dengan alat dokumentasi eksternal.

---

## Kapan Menggunakan Alat Ini

**Gunakan inspector ketika:**

- Mempelajari struktur API gRPC MT4
- Men-debug kesalahan "field not found"
- Menjelajahi tipe protobuf yang tersedia
- Mencari nilai enum
- Menemukan tipe request/response yang benar untuk panggilan API
- Memahami struktur pesan sebelum menulis kode

**Jangan gunakan untuk:**

- Memeriksa data runtime (gunakan debugger)
- Kode produksi (ini adalah alat pengembangan)
- Menguji konektivitas API (gunakan koneksi demo)

---

## Alur Mulai Cepat

```bash
# 1. Mulai inspector
cd examples
python main.py inspect

# 2. Jelajahi apa yang tersedia
> list

# 3. Cari apa yang Anda butuhkan
> search Order

# 4. Inspeksi suatu tipe
> OpenedOrderInfo

# 5. Periksa nilai enum
> enum OrderSendOperationType

# 6. Temukan tipe mana yang memiliki suatu field
> field ticket

# 7. Temukan field berdasarkan tipe
> findtype double

# 8. Periksa penggunaan enum
> whereenum OpenedOrderType

# 9. Dapatkan statistik terperinci
> stats

# 10. Ekspor ke JSON
> export OrderSendData
```

---

## Pemecahan Masalah

**T: Tipe tidak ditemukan**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**J:** Itu adalah nama bergaya MT5; nama itu tidak ada di MT4. Gunakan `search` dengan nama
parsial (misalnya `search Order`) untuk menemukan tipe MT4 yang tepat.

---

**T: Apa perbedaan antara tipe `*Request`, `*Reply`, `*Data`, `*Info`?**

- `*Request` — input untuk metode API (apa yang Anda kirim)
- `*Reply` — amplop respons lengkap (membungkus `data` atau `error`)
- `*Data` — payload di dalam reply (misalnya `OrderSendData`, `AccountSummaryData`)
- `*Info` — rekaman terstruktur di dalam payload (misalnya `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**T: Field mana yang bertipe double vs int32?**

```
> findtype double    # harga, volume, profit
> findtype int32     # ticket, magic number, indeks
> findtype string    # simbol, komentar
```

---

## Ringkasan

Protobuf Inspector adalah titik awal yang praktis saat bekerja dengan API gRPC MT4. Gunakan untuk:

1. **Menemukan** tipe yang tersedia dan strukturnya
2. **Mempelajari** nama dan tipe field pesan
3. **Men-debug** masalah nama field dan tipe
4. **Memverifikasi** nilai dan penggunaan enum
5. **Mengekspor** dokumentasi JSON untuk tim Anda

**Ingat:** ketik `help` kapan saja untuk referensi perintah.

---

## Langkah Berikutnya

- Jalankan `python main.py inspect` dan jelajahi.
- Periksa [Referensi API MT4Account](../MT4Account/MT4Account.Master.Overview.md) untuk dokumentasi API.
- Lihat [Referensi Penggunaan ENUM](ENUMS_USAGE_REFERENCE.md) untuk pemetaan enum ke metode.
- Lihat [Panduan Sandbox Kode Pengguna](USERCODE_SANDBOX_GUIDE.md) untuk contoh kode.
