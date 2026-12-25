# Protobuf Inspector - ເຄື່ອງມືສຳຫຼວດປະເພດແບບໂຕ້ຕອບ

> **ເຄື່ອງມືພັດທະນາແບບໂຕ້ຕອບ ສຳລັບສຳຫຼວດປະເພດ protobuf, ຟີລດ, enum ແລະ ໂຄງສ້າງຂໍ້ມູນ MT4 ຈາກ MT4 gRPC API**

---

## 🏛️ ເຄື່ອງມືນີ້ເຮັດຫຍັງ

Protobuf Inspector ແມ່ນ **ເຄື່ອງມືບັນທັດຄຳສັ່ງແບບໂຕ້ຕອບ** ທີ່ຊ່ວຍທ່ານສຳຫຼວດໂຄງສ້າງຂອງ MT4 gRPC API:

- ຄົ້ນຫາແບບໂຕ້ຕອບສຳລັບປະເພດ, ຟີລດ ແລະ enum
- ກວດໂຄງສ້າງຂໍ້ຄວາມ protobuf
- ຄົ້ນພົບລະດັບຟີລດ - ຊອກຫາວ່າປະເພດໃດມີຟີລດສະເພາະ
- ຄົ້ນພົບປະເພດຟີລດ - ຊອກຫາຟີລດຕາມປະເພດຂໍ້ມູນ (double, string, enum, ແລະອື່ນໆ)
- ສຳຫຼວດຄ່າ enum - ເບິ່ງຄ່າ enum ທີ່ເປັນໄປໄດ້ທັງໝົດ
- ຕິດຕາມການໃຊ້ enum - ຊອກຫາບ່ອນທີ່ enum ສະເພາະຖືກໃຊ້
- ເບິ່ງປະເພດດ້ວຍຕົວກອງ
- ສົ່ງອອກ JSON - ສົ່ງອອກໂຄງສ້າງປະເພດສຳລັບເອກະສານ
- ສະຖິຕິ - ປະເພດຟີລດ, ຈຳນວນ enum, ຕົວຊີ້ວັດຄົບຖ້ວນ

ມັນເປັນ **offline** — ມັນອ່ານ protobuf descriptor ທີ່ສ້າງຂອງ `MetaRpcMT4`, ດັ່ງນັ້ນບໍ່ຕ້ອງການການເຊື່ອມຕໍ່ MT4.

---

## 🏁 ເລີ່ມຕົ້ນ

### ການຮັນ Inspector

```bash
cd examples
python main.py inspect
```

ທ່ານຈະເຫັນ prompt ແບບໂຕ້ຕອບ:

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

## 🧰 ຄຳສັ່ງທີ່ມີ

| ຄຳສັ່ງ | ຄຳອະທິບາຍ | ຕົວຢ່າງ |
|---------|-------------|---------|
| `list` or `ls` | ສະແດງປະເພດ protobuf ທີ່ມີທັງໝົດ | `list` |
| `list --request` | ສະແດງສະເພາະປະເພດ Request | `list --request` |
| `list --reply` | ສະແດງສະເພາະປະເພດ Reply | `list --reply` |
| `<TypeName>` | ກວດໂຄງສ້າງຂອງປະເພດສະເພາະ | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | ຄົ້ນຫາປະເພດທີ່ມີຂໍ້ຄວາມ | `search Order` |
| `field <name>` | ຊອກຫາປະເພດທັງໝົດທີ່ມີຟີລດສະເພາະ | `field ticket` |
| `findtype <type>` | ຊອກຫາຟີລດທັງໝົດຂອງປະເພດສະເພາະ | `findtype double` |
| `enum <name>` | ສະແດງຄ່າ enum ທັງໝົດ | `enum OrderSendOperationType` |
| `whereenum <name>` | ຊອກຫາບ່ອນທີ່ enum ຖືກໃຊ້ | `whereenum OpenedOrderType` |
| `export <TypeName>` | ສົ່ງອອກໂຄງສ້າງປະເພດເປັນ JSON | `export OrderSendData` |
| `stats` | ສະແດງສະຖິຕິລະອຽດ | `stats` |
| `help` or `?` | ສະແດງຂໍ້ຄວາມຊ່ວຍເຫຼືອ | `help` |
| `exit` / `quit` / `q` | ອອກຈາກ inspector | `exit` |

---

## ຕົວຢ່າງການໃຊ້ງານ

### ຕົວຢ່າງ 1: ກວດຟີລດຂອງປະເພດ

**ຄຳສັ່ງ:**
```
> OpenedOrderInfo
```

**ຜົນອອກ:**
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

### ຕົວຢ່າງ 2: ຊອກຫາວ່າປະເພດໃດມີຟີລດ "ticket"

**ຄຳສັ່ງ:**
```
> field ticket
```

**ຜົນອອກ:**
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

### ຕົວຢ່າງ 3: ເບິ່ງຄ່າ enum ຂອງການດຳເນີນ order

MT4 ມີ enum ການດຳເນີນ order ທີ່ແຕກຕ່າງກັນສຳລັບບໍລິບົດຕ່າງກັນ. ອັນທີ່ໃຊ້ເພື່ອ
**ສົ່ງ** order:

**ຄຳສັ່ງ:**
```
> enum OrderSendOperationType
```

**ຜົນອອກ:**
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

ອັນທີ່ຖືກລາຍງານກັບມາໃນ order **ທີ່ເປີດ / ປະຫວັດ**:

**ຄຳສັ່ງ:**
```
> enum OpenedOrderType
```

**ຜົນອອກ:**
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

**ໝາຍເຫດ:** ຍັງມີ `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) ທີ່ໃຊ້ພາຍໃນເຫດການ streaming.
ເບິ່ງ [ເອກະສານອ້າງອີງການໃຊ້ ENUM](ENUMS_USAGE_REFERENCE.md).

---

### ຕົວຢ່າງ 4: ຊອກຫາປະເພດທັງໝົດທີ່ກ່ຽວກັບ "Order"

**ຄຳສັ່ງ:**
```
> search Order
```

**ຜົນອອກ:**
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

### ຕົວຢ່າງ 5: ສະແດງປະເພດທີ່ມີທັງໝົດ

**ຄຳສັ່ງ:**
```
> list
```

**ຜົນອອກ (ຈັດກຸ່ມຕາມໝວດ):**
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

### ຕົວຢ່າງ 6: ຊອກຫາບ່ອນທີ່ enum ຖືກໃຊ້

**ຄຳສັ່ງ:**
```
> whereenum OpenedOrderType
```

**ຜົນອອກ:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### ຕົວຢ່າງ 7: ສົ່ງອອກປະເພດເປັນ JSON

**ຄຳສັ່ງ:**
```
> export OrderSendData
```

**ຜົນອອກ:**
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

### ຕົວຢ່າງ 8: ສະແດງສະຖິຕິ

**ຄຳສັ່ງ:**
```
> stats
```

**ຜົນອອກ:**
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

## ℹ️ ຂອບເຂດ

ເມື່ອທ່ານຮັນ inspector, ມັນຄອບຄຸມ:

- **ປະເພດຂໍ້ຄວາມ:** 193 (ທຸກປະເພດຂໍ້ຄວາມ gRPC ຂອງ MetaRpcMT4)
- **Enum:** 18 (99 ຄ່າ enum ທັງໝົດ)
- **ຟີລດ:** 816 ທົ່ວທຸກປະເພດ
- **ປະເພດຟີລດ:** 108 ປະເພດ protobuf ທີ່ແຕກຕ່າງກັນ

---

## Enum ທີ່ໃຊ້ເລື້ອຍ

| ຊື່ Enum | ຄຳອະທິບາຍ | ຄ່າ |
|-----------|-------------|--------|
| `OrderSendOperationType` | ການດຳເນີນສຳລັບ `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | ການດຳເນີນໃນ order ທີ່ເປີດ / ປະຫວັດ (`OO_OP_*`, ລວມ BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | ການດຳເນີນພາຍໃນເຫດການ streaming (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | ປິດ market ທຽບກັບລຶບ pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | ໂໝດຈັດລຽງສຳລັບ `opened_orders` | 4 |
| `EnumOrderHistorySortType` | ໂໝດຈັດລຽງສຳລັບ `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | timeframe ສຳລັບ `quote_history` | 9 |
| `EnumAccountTradeMode` | ປະເພດບັນຊີ: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | ໂໝດຄຳນວນມາຈິນ | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | ສິດເທຣດຂອງ symbol (ຈາກ `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ກຸ່ມເຫດການ streaming (OrderProfit / OrderUpdate) | 2 |

ເບິ່ງ [ເອກະສານອ້າງອີງການໃຊ້ ENUM](ENUMS_USAGE_REFERENCE.md) ສຳລັບວ່າ method ໃດໃຊ້ enum ໃດ.

---

## ຄຸນສົມບັດ

| ຄຸນສົມບັດ | ຄຳອະທິບາຍ |
|---------|-------------|
| **ຄົ້ນຫາບໍ່ສົນໃຈຕົວພິມໃຫຍ່ນ້ອຍ** | `search Order` = `search order` |
| **ຈັບຄູ່ຟີລດບາງສ່ວນ** | `field profit` ພົບ `profit` ແລະ `take_profit` |
| **ຈັດປະເພດປະເພດ** | ສະແດງປ້າຍ `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **ກອງຕາມໝວດ** | `list --request`, `list --reply` |
| **ຄົ້ນຫາຕາມປະເພດຟີລດ** | `findtype double` ພົບຟີລດ double ທັງໝົດ |
| **ຕິດຕາມການໃຊ້ enum** | `whereenum <name>` ສະແດງບ່ອນທີ່ enum ຖືກໃຊ້ |
| **ສົ່ງອອກ JSON** | `export <TypeName>` ສົ່ງອອກ JSON ທີ່ມີໂຄງສ້າງ |
| **ສະຖິຕິລະອຽດ** | `stats` ສະແດງຕົວຊີ້ວັດຄົບຖ້ວນ |
| **ເລກຟີລດ Protobuf** | ສະແດງ `#N` ຂອງແຕ່ລະຟີລດ |
| **ຂໍ້ຄວາມຂໍ້ຜິດພາດອັດສະລິຍະ** | ແນະນຳທາງເລືອກເມື່ອບໍ່ພົບປະເພດ |

---

## ລາຍລະອຽດການຈັດຕັ້ງ

Protobuf Inspector ໃຊ້ Python reflection ເພື່ອ:

1. ລົງທະບຽນປະເພດ protobuf ທັງໝົດເມື່ອເລີ່ມ
2. ສ້າງດັດຊະນີໃນໜ່ວຍຄວາມຈຳ (ຊື່ຟີລດ → ປະເພດ, ປະເພດຟີລດ → ຟີລດ, enum → ການໃຊ້)
3. ໃຫ້ການຄົ້ນຫາ ແລະ ຄົ້ນຫາທັນທີ
4. ສົ່ງອອກເປັນ JSON ພ້ອມ metadata ຄົບຖ້ວນ

**ໄຟລ໌ແຫຼ່ງ:** `examples/0_common/16_protobuf_inspector.py`

**ໂມດູນທີ່ຖືກສະແກນ:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (ເຫດການ streaming)
- `mt4_term_api_connection_pb2` (ການຈັດການການເຊື່ອມຕໍ່)

---

## ໝາຍເຫດທາງເທັກນິກ

- **ບໍ່ຕ້ອງການການເຊື່ອມຕໍ່ MT4** — offline ລ້ວນໆ; ມັນກວດນິຍາມປະເພດ.
- **ຄົ້ນຫາທັນທີ** — ດັດຊະນີໃນໜ່ວຍຄວາມຈຳສຳລັບການຄົ້ນຫາໄວ.
- **ສຳລັບການພັດທະນາເທົ່ານັ້ນ** — ບໍ່ໄດ້ມີໄວ້ສຳລັບການໃຊ້ງານຈິງ.
- **Python reflection** — ໃຊ້ API `DESCRIPTOR` ຂອງ protobuf ສຳລັບການກວດພາຍໃນ.
- **ສົ່ງອອກ JSON** — ເຂົ້າກັນໄດ້ກັບເຄື່ອງມືເອກະສານພາຍນອກ.

---

## ເມື່ອໃດຄວນໃຊ້ເຄື່ອງມືນີ້

**ໃຊ້ inspector ເມື່ອ:**

- ຮຽນຮູ້ໂຄງສ້າງ MT4 gRPC API
- ແກ້ໄຂຂໍ້ຜິດພາດ "ບໍ່ພົບຟີລດ"
- ສຳຫຼວດປະເພດ protobuf ທີ່ມີ
- ຄົ້ນຫາຄ່າ enum
- ຊອກຫາປະເພດ request/response ທີ່ຖືກຕ້ອງສຳລັບການເອີ້ນ API
- ເຂົ້າໃຈໂຄງສ້າງຂໍ້ຄວາມກ່ອນຂຽນໂຄ້ດ

**ຢ່າໃຊ້ສຳລັບ:**

- ກວດຂໍ້ມູນ runtime (ໃຊ້ debugger ແທນ)
- ໂຄ້ດການຜະລິດ (ນີ້ແມ່ນເຄື່ອງມືພັດທະນາ)
- ທົດສອບການເຊື່ອມຕໍ່ API (ໃຊ້ການເຊື່ອມຕໍ່ບັນຊີສາທິດແທນ)

---

## ຂັ້ນຕອນເລີ່ມໄວ

```bash
# 1. ເລີ່ມ inspector
cd examples
python main.py inspect

# 2. ເບິ່ງສິ່ງທີ່ມີ
> list

# 3. ຄົ້ນຫາສິ່ງທີ່ທ່ານຕ້ອງການ
> search Order

# 4. ກວດປະເພດ
> OpenedOrderInfo

# 5. ກວດຄ່າ enum
> enum OrderSendOperationType

# 6. ຊອກຫາວ່າປະເພດໃດມີຟີລດ
> field ticket

# 7. ຊອກຫາຟີລດຕາມປະເພດ
> findtype double

# 8. ກວດການໃຊ້ enum
> whereenum OpenedOrderType

# 9. ດຶງສະຖິຕິລະອຽດ
> stats

# 10. ສົ່ງອອກເປັນ JSON
> export OrderSendData
```

---

## ການແກ້ໄຂບັນຫາ

**ຖາມ: ບໍ່ພົບປະເພດ**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ຕອບ:** ນັ້ນແມ່ນຊື່ແບບ MT5; ມັນບໍ່ມີໃນ MT4. ໃຊ້ `search` ດ້ວຍຊື່ບາງສ່ວນ
(ເຊັ່ນ `search Order`) ເພື່ອຊອກຫາປະເພດ MT4 ທີ່ຖືກຕ້ອງ.

---

**ຖາມ: ຄວາມແຕກຕ່າງລະຫວ່າງປະເພດ `*Request`, `*Reply`, `*Data`, `*Info` ແມ່ນຫຍັງ?**

- `*Request` — ຂໍ້ມູນເຂົ້າສຳລັບ method API (ສິ່ງທີ່ທ່ານສົ່ງ)
- `*Reply` — ຊອງຕອບກັບຄົບຊຸດ (ຫໍ່ `data` ຫຼື `error`)
- `*Data` — payload ພາຍໃນ reply (ເຊັ່ນ `OrderSendData`, `AccountSummaryData`)
- `*Info` — ບັນທຶກໂຄງສ້າງພາຍໃນ payload (ເຊັ່ນ `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**ຖາມ: ຟີລດໃດເປັນ double ທຽບກັບ int32?**

```
> findtype double    # ລາຄາ, ປະລິມານ, ກຳໄລ
> findtype int32     # ticket, magic number, ດັດຊະນີ
> findtype string    # symbol, ຄຳເຫັນ
```

---

## ສະຫຼຸບ

Protobuf Inspector ແມ່ນຈຸດເລີ່ມທີ່ສະດວກເມື່ອເຮັດວຽກກັບ MT4 gRPC API. ໃຊ້ມັນເພື່ອ:

1. **ຄົ້ນພົບ** ປະເພດທີ່ມີ ແລະ ໂຄງສ້າງຂອງພວກມັນ
2. **ຮຽນຮູ້** ຊື່ ແລະ ປະເພດຂອງຟີລດຂໍ້ຄວາມ
3. **ແກ້ໄຂ** ບັນຫາຊື່ຟີລດ ແລະ ປະເພດ
4. **ຢືນຢັນ** ຄ່າ enum ແລະ ການໃຊ້
5. **ສົ່ງອອກ** ເອກະສານ JSON ສຳລັບທີມຂອງທ່ານ

**ຈື່ໄວ້:** ພິມ `help` ໄດ້ທຸກເວລາສຳລັບເອກະສານອ້າງອີງຄຳສັ່ງ.

---

## ຂັ້ນຕອນຕໍ່ໄປ

- ຮັນ `python main.py inspect` ແລະ ສຳຫຼວດ.
- ເບິ່ງ [ເອກະສານອ້າງອີງ MT4Account API](../MT4Account/MT4Account.Master.Overview.md) ສຳລັບເອກະສານ API.
- ເບິ່ງ [ເອກະສານອ້າງອີງການໃຊ້ ENUM](ENUMS_USAGE_REFERENCE.md) ສຳລັບການຈັບຄູ່ enum ກັບ method.
- ເບິ່ງ [ຄູ່ມືແຊນບັອກໂຄ້ດຜູ້ໃຊ້](USERCODE_SANDBOX_GUIDE.md) ສຳລັບຕົວຢ່າງການຂຽນໂຄ້ດ.
