# Protobuf Inspector - ឧបករណ៍រុករកប្រភេទអន្តរកម្ម

> **ឧបករណ៍អភិវឌ្ឍន៍អន្តរកម្មសម្រាប់រុករកប្រភេទ protobuf, field, enum និងរចនាសម្ព័ន្ធទិន្នន័យរបស់ MT4 ពី MT4 gRPC API**

---

## 🏛️ អ្វីដែលឧបករណ៍នេះធ្វើ

Protobuf Inspector គឺជា**ឧបករណ៍បន្ទាត់ពាក្យបញ្ជាអន្តរកម្ម** ដែលជួយអ្នករុករករចនាសម្ព័ន្ធរបស់ MT4 gRPC API៖

- ស្វែងរកអន្តរកម្មសម្រាប់ប្រភេទ, field និង enum
- ពិនិត្យរចនាសម្ព័ន្ធសារ protobuf
- ការរកឃើញតាម field - រកថាប្រភេទណាខ្លះមាន field ជាក់លាក់
- ការរកឃើញប្រភេទ field - រក field តាមប្រភេទទិន្នន័យ (double, string, enum ។ល។)
- ការរុករកតម្លៃ enum - មើលតម្លៃ enum ដែលអាចមានទាំងអស់
- ការតាមដានការប្រើ enum - រកថា enum ជាក់លាក់ត្រូវបានប្រើនៅឯណា
- ការរុករកប្រភេទជាមួយតម្រង
- ការនាំចេញ JSON - នាំចេញរចនាសម្ព័ន្ធប្រភេទសម្រាប់ឯកសារ
- ស្ថិតិ - ប្រភេទ field, ចំនួន enum, រង្វាស់ពេញលេញ

វា**ដំណើរការក្រៅបណ្តាញ** — វាអាន descriptor protobuf ដែលបានបង្កើតរបស់ `MetaRpcMT4` ដូច្នេះមិនត្រូវការការភ្ជាប់ MT4 ទេ។

---

## 🏁 ការចាប់ផ្តើម

### ការដំណើរការ Inspector

```bash
cd examples
python main.py inspect
```

អ្នកនឹងឃើញ prompt អន្តរកម្ម៖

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

## 🧰 ពាក្យបញ្ជាដែលមាន

| ពាក្យបញ្ជា | ការពិពណ៌នា | ឧទាហរណ៍ |
|---------|-------------|---------|
| `list` or `ls` | បង្ហាញប្រភេទ protobuf ដែលមានទាំងអស់ | `list` |
| `list --request` | បង្ហាញតែប្រភេទ Request | `list --request` |
| `list --reply` | បង្ហាញតែប្រភេទ Reply | `list --reply` |
| `<TypeName>` | ពិនិត្យរចនាសម្ព័ន្ធប្រភេទជាក់លាក់ | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | ស្វែងរកប្រភេទដែលមានអត្ថបទ | `search Order` |
| `field <name>` | រកប្រភេទទាំងអស់ដែលមាន field ជាក់លាក់ | `field ticket` |
| `findtype <type>` | រក field ទាំងអស់នៃប្រភេទជាក់លាក់ | `findtype double` |
| `enum <name>` | បង្ហាញតម្លៃ enum ទាំងអស់ | `enum OrderSendOperationType` |
| `whereenum <name>` | រកថា enum ត្រូវបានប្រើនៅឯណា | `whereenum OpenedOrderType` |
| `export <TypeName>` | នាំចេញរចនាសម្ព័ន្ធប្រភេទទៅ JSON | `export OrderSendData` |
| `stats` | បង្ហាញស្ថិតិលម្អិត | `stats` |
| `help` or `?` | បង្ហាញសារជំនួយ | `help` |
| `exit` / `quit` / `q` | ចាកចេញពី inspector | `exit` |

---

## ឧទាហរណ៍ជាក់ស្តែង

### ឧទាហរណ៍ទី ១៖ ពិនិត្យ field របស់ប្រភេទ

**ពាក្យបញ្ជា៖**
```
> OpenedOrderInfo
```

**លទ្ធផល៖**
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

### ឧទាហរណ៍ទី ២៖ រកថាប្រភេទណាខ្លះមាន field "ticket"

**ពាក្យបញ្ជា៖**
```
> field ticket
```

**លទ្ធផល៖**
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

### ឧទាហរណ៍ទី ៣៖ មើលតម្លៃ enum ប្រតិបត្តិការ order

MT4 មាន enum ប្រតិបត្តិការ order ផ្សេងៗសម្រាប់បរិបទផ្សេងៗ។ អ្វីដែលប្រើដើម្បី
**ផ្ញើ** order៖

**ពាក្យបញ្ជា៖**
```
> enum OrderSendOperationType
```

**លទ្ធផល៖**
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

អ្វីដែលត្រូវបានរាយការណ៍ត្រឡប់លើ order **បើក / ប្រវត្តិ**៖

**ពាក្យបញ្ជា៖**
```
> enum OpenedOrderType
```

**លទ្ធផល៖**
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

**ចំណាំ៖** ក៏មាន `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) ដែលប្រើក្នុងព្រឹត្តិការណ៍ streaming
ផងដែរ។ មើល [ឯកសារយោងការប្រើ ENUM](ENUMS_USAGE_REFERENCE.md)។

---

### ឧទាហរណ៍ទី ៤៖ រកប្រភេទទាំងអស់ដែលទាក់ទងនឹង "Order"

**ពាក្យបញ្ជា៖**
```
> search Order
```

**លទ្ធផល៖**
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

### ឧទាហរណ៍ទី ៥៖ បង្ហាញប្រភេទដែលមានទាំងអស់

**ពាក្យបញ្ជា៖**
```
> list
```

**លទ្ធផល (ដាក់ជាក្រុមតាមប្រភេទ)៖**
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

### ឧទាហរណ៍ទី ៦៖ រកថា enum ត្រូវបានប្រើនៅឯណា

**ពាក្យបញ្ជា៖**
```
> whereenum OpenedOrderType
```

**លទ្ធផល៖**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### ឧទាហរណ៍ទី ៧៖ នាំចេញប្រភេទទៅ JSON

**ពាក្យបញ្ជា៖**
```
> export OrderSendData
```

**លទ្ធផល៖**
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

### ឧទាហរណ៍ទី ៨៖ បង្ហាញស្ថិតិ

**ពាក្យបញ្ជា៖**
```
> stats
```

**លទ្ធផល៖**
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

## ℹ️ វិសាលភាព

នៅពេលអ្នកដំណើរការ inspector វាគ្របដណ្តប់៖

- **ប្រភេទសារ៖** ១៩៣ (ប្រភេទសារ gRPC របស់ MetaRpcMT4 ទាំងអស់)
- **Enum៖** ១៨ (តម្លៃ enum សរុប ៩៩)
- **Field៖** ៨១៦ នៅគ្រប់ប្រភេទ
- **ប្រភេទ field៖** ១០៨ ប្រភេទ protobuf ផ្សេងៗ

---

## Enum ដែលប្រើញឹកញាប់

| ឈ្មោះ Enum | ការពិពណ៌នា | តម្លៃ |
|-----------|-------------|--------|
| `OrderSendOperationType` | ប្រតិបត្តិការសម្រាប់ `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | ប្រតិបត្តិការលើ order បើក / ប្រវត្តិ (`OO_OP_*`, រួម BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | ប្រតិបត្តិការក្នុងព្រឹត្តិការណ៍ streaming (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | បិទ market ឬលុប pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | របៀបតម្រៀបសម្រាប់ `opened_orders` | 4 |
| `EnumOrderHistorySortType` | របៀបតម្រៀបសម្រាប់ `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | កាលវិភាគសម្រាប់ `quote_history` | 9 |
| `EnumAccountTradeMode` | ប្រភេទគណនី៖ DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | របៀបគណនាម៉ាជីន | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | សិទ្ធិជួញដូរ symbol (ពី `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ក្រុមព្រឹត្តិការណ៍ streaming (OrderProfit / OrderUpdate) | 2 |

មើល [ឯកសារយោងការប្រើ ENUM](ENUMS_USAGE_REFERENCE.md) សម្រាប់ថា method ណាប្រើ enum ណា។

---

## មុខងារ

| មុខងារ | ការពិពណ៌នា |
|---------|-------------|
| **ស្វែងរកមិនប្រកាន់អក្សរធំតូច** | `search Order` = `search order` |
| **ការផ្គូផ្គង field ផ្នែកខ្លះ** | `field profit` រក `profit` និង `take_profit` |
| **ការចាត់ថ្នាក់ប្រភេទ** | បង្ហាញស្លាក `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **ការតម្រងតាមប្រភេទ** | `list --request`, `list --reply` |
| **ការស្វែងរកតាមប្រភេទ field** | `findtype double` រក field double ទាំងអស់ |
| **ការតាមដានការប្រើ enum** | `whereenum <name>` បង្ហាញថា enum ត្រូវបានប្រើនៅឯណា |
| **ការនាំចេញ JSON** | `export <TypeName>` បញ្ចេញ JSON មានរចនាសម្ព័ន្ធ |
| **ស្ថិតិលម្អិត** | `stats` បង្ហាញរង្វាស់ពេញលេញ |
| **លេខ field protobuf** | បង្ហាញ field `#N` សម្រាប់ field នីមួយៗ |
| **សារកំហុសឆ្លាត** | ណែនាំជម្រើសផ្សេងនៅពេលរកប្រភេទមិនឃើញ |

---

## ព័ត៌មានលម្អិតនៃការអនុវត្ត

Protobuf Inspector ប្រើ Python reflection ដើម្បី៖

1. ចុះឈ្មោះប្រភេទ protobuf ទាំងអស់នៅពេលចាប់ផ្តើម
2. បង្កើតសន្ទស្សន៍ក្នុងអង្គចងចាំ (ឈ្មោះ field → ប្រភេទ, ប្រភេទ field → field, enum → ការប្រើ)
3. ផ្តល់ការស្វែងរក និងការស្វែងរកភ្លាមៗ
4. នាំចេញទៅ JSON ជាមួយ metadata ពេញលេញ

**ឯកសារប្រភព៖** `examples/0_common/16_protobuf_inspector.py`

**ម៉ូឌុលដែលបានស្កេន៖**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (ព្រឹត្តិការណ៍ streaming)
- `mt4_term_api_connection_pb2` (ការគ្រប់គ្រងការភ្ជាប់)

---

## កំណត់ចំណាំបច្ចេកទេស

- **មិនត្រូវការការភ្ជាប់ MT4** — ក្រៅបណ្តាញទាំងស្រុង; វាពិនិត្យនិយមន័យប្រភេទ។
- **ស្វែងរកភ្លាមៗ** — សន្ទស្សន៍ក្នុងអង្គចងចាំសម្រាប់ការស្វែងរកលឿន។
- **សម្រាប់ការអភិវឌ្ឍតែប៉ុណ្ណោះ** — មិនមានបំណងប្រើក្នុងផលិតកម្ម។
- **Python reflection** — ប្រើ API `DESCRIPTOR` របស់ protobuf សម្រាប់ការពិនិត្យខាងក្នុង។
- **ការនាំចេញ JSON** — ត្រូវគ្នាជាមួយឧបករណ៍ឯកសារខាងក្រៅ។

---

## ពេលណាត្រូវប្រើឧបករណ៍នេះ

**ប្រើ inspector នៅពេល៖**

- រៀនរចនាសម្ព័ន្ធ MT4 gRPC API
- ដោះស្រាយកំហុស "រក field មិនឃើញ"
- រុករកប្រភេទ protobuf ដែលមាន
- ស្វែងរកតម្លៃ enum
- រកប្រភេទ request/response ត្រឹមត្រូវសម្រាប់ការហៅ API
- យល់រចនាសម្ព័ន្ធសារមុនពេលសរសេរកូដ

**កុំប្រើសម្រាប់៖**

- ពិនិត្យទិន្នន័យពេលដំណើរការ (ប្រើ debugger ជំនួស)
- កូដផលិតកម្ម (នេះជាឧបករណ៍អភិវឌ្ឍន៍)
- សាកល្បងការភ្ជាប់ API (ប្រើការភ្ជាប់ demo ជំនួស)

---

## លំហូរការងារចាប់ផ្តើមរហ័ស

```bash
# ១. ចាប់ផ្តើម inspector
cd examples
python main.py inspect

# ២. រុករកអ្វីដែលមាន
> list

# ៣. ស្វែងរកអ្វីដែលអ្នកត្រូវការ
> search Order

# ៤. ពិនិត្យប្រភេទ
> OpenedOrderInfo

# ៥. ពិនិត្យតម្លៃ enum
> enum OrderSendOperationType

# ៦. រកថាប្រភេទណាខ្លះមាន field
> field ticket

# ៧. រក field តាមប្រភេទ
> findtype double

# ៨. ពិនិត្យការប្រើ enum
> whereenum OpenedOrderType

# ៩. ទទួលស្ថិតិលម្អិត
> stats

# ១០. នាំចេញទៅ JSON
> export OrderSendData
```

---

## ដោះស្រាយបញ្ហា

**សំណួរ៖ រកប្រភេទមិនឃើញ**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ចម្លើយ៖** នោះជាឈ្មោះបែប MT5; វាមិនមានក្នុង MT4 ទេ។ ប្រើ `search` ជាមួយឈ្មោះ
ផ្នែកខ្លះ (ឧ. `search Order`) ដើម្បីរកប្រភេទ MT4 ត្រឹមត្រូវ។

---

**សំណួរ៖ តើប្រភេទ `*Request`, `*Reply`, `*Data`, `*Info` ខុសគ្នាយ៉ាងណា?**

- `*Request` — ធាតុចូលសម្រាប់ method API (អ្វីដែលអ្នកផ្ញើ)
- `*Reply` — ស្រោមឆ្លើយតបពេញលេញ (រុំ `data` ឬ `error`)
- `*Data` — បន្ទុកក្នុង reply (ឧ. `OrderSendData`, `AccountSummaryData`)
- `*Info` — កំណត់ត្រាមានរចនាសម្ព័ន្ធក្នុងបន្ទុក (ឧ. `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**សំណួរ៖ field ណាជា double ធៀបនឹង int32?**

```
> findtype double    # តម្លៃ, បរិមាណ, ចំណេញ
> findtype int32     # ticket, លេខ magic, សន្ទស្សន៍
> findtype string    # symbol, មតិ
```

---

## សង្ខេប

Protobuf Inspector គឺជាចំណុចចាប់ផ្តើមងាយស្រួលនៅពេលធ្វើការជាមួយ MT4 gRPC API។ ប្រើវាដើម្បី៖

1. **រកឃើញ** ប្រភេទដែលមាន និងរចនាសម្ព័ន្ធរបស់ពួកវា
2. **រៀន** ឈ្មោះ និងប្រភេទ field របស់សារ
3. **ដោះស្រាយ** បញ្ហាឈ្មោះ field និងប្រភេទ
4. **ផ្ទៀងផ្ទាត់** តម្លៃ enum និងការប្រើ
5. **នាំចេញ** ឯកសារ JSON សម្រាប់ក្រុមរបស់អ្នក

**ចងចាំ៖** វាយ `help` គ្រប់ពេលសម្រាប់ឯកសារយោងពាក្យបញ្ជា។

---

## ជំហានបន្ទាប់

- ដំណើរការ `python main.py inspect` ហើយរុករក។
- ពិនិត្យ [ឯកសារយោង API របស់ MT4Account](../MT4Account/MT4Account.Master.Overview.md) សម្រាប់ឯកសារ API។
- មើល [ឯកសារយោងការប្រើ ENUM](ENUMS_USAGE_REFERENCE.md) សម្រាប់ការផ្គូផ្គង enum ទៅ method។
- មើល [មគ្គុទ្ទេសក៍ប្រអប់សាកល្បងកូដអ្នកប្រើ](USERCODE_SANDBOX_GUIDE.md) សម្រាប់ឧទាហរណ៍កូដ។
