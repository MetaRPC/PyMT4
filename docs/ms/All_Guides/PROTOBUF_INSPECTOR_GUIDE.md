# Protobuf Inspector - Penjelajah Jenis Interaktif

> **Utiliti pembangun interaktif untuk meneroka jenis, medan, enum dan struktur data protobuf MT4 daripada API gRPC MT4**

---

## 🏛️ Apa yang dilakukan oleh alat ini

Protobuf Inspector ialah **alat baris perintah interaktif** yang membantu anda meneroka struktur API gRPC MT4:

- Carian interaktif untuk jenis, medan dan enum
- Pemeriksaan struktur mesej protobuf
- Penemuan peringkat medan - cari jenis yang mengandungi medan tertentu
- Penemuan jenis medan - cari medan mengikut jenis data (double, string, enum, dll.)
- Penerokaan nilai enum - lihat semua nilai enum yang mungkin
- Penjejakan penggunaan enum - cari di mana enum tertentu digunakan
- Pelayaran jenis dengan penapis
- Eksport JSON - eksport struktur jenis untuk dokumentasi
- Statistik - jenis medan, bilangan enum, metrik menyeluruh

Ia **luar talian** — ia membaca deskriptor protobuf `MetaRpcMT4` yang dijana, jadi tiada sambungan MT4 diperlukan. Anda boleh meneroka jenis tanpa bersambung kepada terminal, kerana alat ini hanya memeriksa takrifan.

---

## 🏁 Bermula

### Menjalankan Inspector

```bash
cd examples
python main.py inspect
```

Anda akan melihat gesaan interaktif:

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

## 🧰 Perintah yang tersedia

| Perintah | Penerangan | Contoh |
|---------|-------------|---------|
| `list` atau `ls` | Tunjukkan semua jenis protobuf yang tersedia | `list` |
| `list --request` | Tunjukkan jenis Request sahaja | `list --request` |
| `list --reply` | Tunjukkan jenis Reply sahaja | `list --reply` |
| `<TypeName>` | Periksa struktur jenis tertentu | `OpenedOrderInfo` |
| `search <text>` atau `find <text>` | Cari jenis yang mengandungi teks | `search Order` |
| `field <name>` | Cari semua jenis dengan medan tertentu | `field ticket` |
| `findtype <type>` | Cari semua medan bagi jenis tertentu | `findtype double` |
| `enum <name>` | Tunjukkan semua nilai enum | `enum OrderSendOperationType` |
| `whereenum <name>` | Cari di mana enum digunakan | `whereenum OpenedOrderType` |
| `export <TypeName>` | Eksport struktur jenis ke JSON | `export OrderSendData` |
| `stats` | Tunjukkan statistik terperinci | `stats` |
| `help` atau `?` | Tunjukkan mesej bantuan | `help` |
| `exit` / `quit` / `q` | Keluar daripada inspector | `exit` |

---

## Contoh praktikal

### Contoh 1: Periksa medan sesuatu jenis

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

### Contoh 2: Cari jenis yang mempunyai medan "ticket"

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

### Contoh 3: Lihat nilai enum operasi pesanan

MT4 mempunyai enum operasi pesanan yang berbeza untuk konteks yang berbeza. Yang digunakan untuk
**menghantar** pesanan:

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

Yang dilaporkan semula pada pesanan **terbuka / sejarah**:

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

**Nota:** Terdapat juga `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) yang digunakan di dalam peristiwa
penstriman. Lihat [Rujukan Penggunaan ENUMS](ENUMS_USAGE_REFERENCE.md).

---

### Contoh 4: Cari semua jenis yang berkaitan dengan "Order"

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

### Contoh 5: Tunjukkan semua jenis yang tersedia

**Perintah:**
```
> list
```

**Keluaran (dikumpulkan mengikut kategori):**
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

### Contoh 6: Cari di mana enum digunakan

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

### Contoh 7: Eksport jenis ke JSON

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

### Contoh 8: Tunjukkan statistik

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

## ℹ️ Liputan

Apabila anda menjalankan inspector, ia merangkumi:

- **Jenis mesej:** 193 (semua jenis mesej gRPC MetaRpcMT4)
- **Enum:** 18 (99 nilai enum kesemuanya)
- **Medan:** 816 merentas semua jenis
- **Jenis medan:** 108 jenis protobuf yang berbeza

---

## Enum yang kerap digunakan

| Nama Enum | Penerangan | Nilai |
|-----------|-------------|--------|
| `OrderSendOperationType` | Operasi untuk `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | Operasi pada pesanan terbuka / sejarah (`OO_OP_*`, termasuk BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | Operasi di dalam peristiwa penstriman (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Tutup pasaran berbanding padam pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | Mod isihan untuk `opened_orders` | 4 |
| `EnumOrderHistorySortType` | Mod isihan untuk `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | Rangka masa untuk `quote_history` | 9 |
| `EnumAccountTradeMode` | Jenis akaun: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Mod pengiraan margin | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Kebenaran dagangan simbol (daripada `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Kumpulan peristiwa penstriman (OrderProfit / OrderUpdate) | 2 |

Lihat [Rujukan Penggunaan ENUMS](ENUMS_USAGE_REFERENCE.md) untuk mengetahui kaedah mana yang menggunakan enum yang mana.

---

## Ciri

| Ciri | Penerangan |
|---------|-------------|
| **Carian tidak peka huruf besar/kecil** | `search Order` = `search order` |
| **Padanan medan separa** | `field profit` mencari `profit` dan `take_profit` |
| **Pengkategorian jenis** | Menunjukkan tag `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **Penapisan kategori** | `list --request`, `list --reply` |
| **Carian jenis medan** | `findtype double` mencari semua medan double |
| **Penjejakan penggunaan enum** | `whereenum <name>` menunjukkan di mana enum digunakan |
| **Eksport JSON** | `export <TypeName>` mengeluarkan JSON berstruktur |
| **Statistik terperinci** | `stats` menunjukkan metrik menyeluruh |
| **Nombor medan protobuf** | Menunjukkan medan `#N` untuk setiap medan |
| **Mesej ralat pintar** | Mencadangkan alternatif apabila jenis tidak dijumpai |

---

## Butiran pelaksanaan

Protobuf Inspector menggunakan pantulan Python untuk:

1. Mendaftarkan semua jenis protobuf semasa permulaan
2. Membina indeks dalam memori (nama medan → jenis, jenis medan → medan, enum → penggunaan)
3. Menyediakan carian dan carian segera
4. Mengeksport ke JSON dengan metadata lengkap

**Fail sumber:** `examples/0_common/16_protobuf_inspector.py`

**Modul yang diimbas:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (peristiwa penstriman)
- `mt4_term_api_connection_pb2` (pengurusan sambungan)

---

## Nota teknikal

- **Tiada sambungan MT4 diperlukan** — sepenuhnya luar talian; ia memeriksa takrifan jenis.
- **Carian segera** — indeks dalam memori untuk carian pantas.
- **Untuk pembangunan sahaja** — tidak dimaksudkan untuk penggunaan pengeluaran.
- **Pantulan Python** — menggunakan API `DESCRIPTOR` protobuf untuk introspeksi.
- **Eksport JSON** — serasi dengan alat dokumentasi luaran.

---

## Bila menggunakan alat ini

**Gunakan inspector apabila:**

- Mempelajari struktur API gRPC MT4
- Menyahpepijat ralat "medan tidak dijumpai"
- Meneroka jenis protobuf yang tersedia
- Mencari nilai enum
- Mencari jenis request/response yang betul untuk panggilan API
- Memahami struktur mesej sebelum menulis kod

**Jangan gunakan untuk:**

- Memeriksa data masa jalan (gunakan debugger)
- Kod pengeluaran (ini ialah alat pembangunan)
- Menguji kesambungan API (gunakan sambungan demo)

---

## Aliran kerja Mula Pantas

```bash
# 1. Mulakan inspector
cd examples
python main.py inspect

# 2. Layari apa yang tersedia
> list

# 3. Cari apa yang anda perlukan
> search Order

# 4. Periksa satu jenis
> OpenedOrderInfo

# 5. Semak nilai enum
> enum OrderSendOperationType

# 6. Cari jenis yang memegang satu medan
> field ticket

# 7. Cari medan mengikut jenis
> findtype double

# 8. Semak penggunaan enum
> whereenum OpenedOrderType

# 9. Dapatkan statistik terperinci
> stats

# 10. Eksport ke JSON
> export OrderSendData
```

---

## Penyelesaian masalah

**S: Jenis tidak dijumpai**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**J:** Itu ialah nama gaya MT5; ia tidak wujud dalam MT4. Gunakan `search` dengan nama
separa (cth. `search Order`) untuk mencari jenis MT4 yang betul.

---

**S: Apakah perbezaan antara jenis `*Request`, `*Reply`, `*Data`, `*Info`?**

- `*Request` — input untuk kaedah API (apa yang anda hantar)
- `*Reply` — sampul respons penuh (membungkus `data` atau `error`)
- `*Data` — muatan di dalam reply (cth. `OrderSendData`, `AccountSummaryData`)
- `*Info` — rekod berstruktur di dalam muatan (cth. `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**S: Medan manakah yang double berbanding int32?**

```
> findtype double    # harga, volum, keuntungan
> findtype int32     # ticket, nombor magic, indeks
> findtype string    # simbol, komen
```

---

## Ringkasan

Protobuf Inspector ialah perhentian pertama yang berguna apabila bekerja dengan API gRPC MT4. Gunakan untuk:

1. **Temui** jenis yang tersedia dan strukturnya
2. **Pelajari** nama dan jenis medan mesej
3. **Nyahpepijat** isu nama dan jenis medan
4. **Sahkan** nilai dan penggunaan enum
5. **Eksport** dokumentasi JSON untuk pasukan anda

**Ingat:** taip `help` pada bila-bila masa untuk rujukan perintah.

---

## Langkah seterusnya

- Jalankan `python main.py inspect` dan teroka.
- Semak [Rujukan API MT4Account](../MT4Account/MT4Account.Master.Overview.md) untuk dokumentasi API.
- Lihat [Rujukan Penggunaan ENUMS](ENUMS_USAGE_REFERENCE.md) untuk pemetaan enum kepada kaedah.
- Lihat [Panduan Sandbox Kod Pengguna](USERCODE_SANDBOX_GUIDE.md) untuk contoh pengekodan.
