# Protobuf Inspector - Interactive na Type Explorer

> **Interactive na developer utility para tuklasin ang mga MT4 protobuf type, field, enum, at data structure mula sa MT4 gRPC API**

---

## 🏛️ Ano ang ginagawa ng tool na ito

Ang Protobuf Inspector ay isang **interactive na command-line tool** na tumutulong sa iyong tuklasin ang istruktura ng MT4 gRPC API:

- Interactive na paghahanap ng mga type, field, at enum
- Pagsusuri ng mga protobuf message structure
- Field-level discovery - hanapin kung aling mga type ang may partikular na field
- Field type discovery - hanapin ang mga field ayon sa data type (double, string, enum, atbp.)
- Paggalugad ng enum value - tingnan ang lahat ng posibleng enum value
- Pagsubaybay sa paggamit ng enum - hanapin kung saan ginagamit ang isang partikular na enum
- Pag-browse ng type gamit ang mga filter
- JSON export - i-export ang mga type structure para sa dokumentasyon
- Statistics - mga field type, bilang ng enum, at komprehensibong metrics

**Offline** ito — binabasa nito ang mga generated na `MetaRpcMT4` protobuf descriptor, kaya hindi kailangan ng MT4 connection.

---

## 🏁 Pagsisimula

### Pagpapatakbo ng Inspector

```bash
cd examples
python main.py inspect
```

Makikita mo ang interactive prompt:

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

## 🧰 Mga available na command

| Command | Paglalarawan | Halimbawa |
|---------|-------------|---------|
| `list` o `ls` | Ipakita ang lahat ng available na protobuf type | `list` |
| `list --request` | Ipakita lang ang mga Request type | `list --request` |
| `list --reply` | Ipakita lang ang mga Reply type | `list --reply` |
| `<TypeName>` | Suriin ang istruktura ng isang partikular na type | `OpenedOrderInfo` |
| `search <text>` o `find <text>` | Maghanap ng mga type na naglalaman ng text | `search Order` |
| `field <name>` | Hanapin ang lahat ng type na may partikular na field | `field ticket` |
| `findtype <type>` | Hanapin ang lahat ng field ng isang partikular na type | `findtype double` |
| `enum <name>` | Ipakita ang lahat ng enum value | `enum OrderSendOperationType` |
| `whereenum <name>` | Hanapin kung saan ginagamit ang isang enum | `whereenum OpenedOrderType` |
| `export <TypeName>` | I-export ang type structure sa JSON | `export OrderSendData` |
| `stats` | Ipakita ang detalyadong statistics | `stats` |
| `help` o `?` | Ipakita ang help message | `help` |
| `exit` / `quit` / `q` | Lumabas sa inspector | `exit` |

---

## Mga praktikal na halimbawa

### Halimbawa 1: Suriin ang mga field ng isang type

**Utos:**
```
> OpenedOrderInfo
```

**Output:**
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

### Halimbawa 2: Hanapin kung aling mga type ang may field na "ticket"

**Utos:**
```
> field ticket
```

**Output:**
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

### Halimbawa 3: Tingnan ang mga enum value ng order operation

May magkakaibang order-operation enum ang MT4 para sa iba't ibang konteksto. Ito ang ginagamit para
**magpadala** ng order:

**Utos:**
```
> enum OrderSendOperationType
```

**Output:**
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

Ito naman ang ibinabalik sa mga **open / history** order:

**Utos:**
```
> enum OpenedOrderType
```

**Output:**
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

**Tala:** Mayroon ding `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) na ginagamit sa loob ng streaming
events. Tingnan ang [Sanggunian sa Paggamit ng ENUMS](ENUMS_USAGE_REFERENCE.md).

---

### Halimbawa 4: Hanapin ang lahat ng type na may kaugnayan sa "Order"

**Utos:**
```
> search Order
```

**Output:**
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

### Halimbawa 5: Ipakita ang lahat ng available na type

**Utos:**
```
> list
```

**Output (naka-grupo ayon sa kategorya):**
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

### Halimbawa 6: Hanapin kung saan ginagamit ang isang enum

**Utos:**
```
> whereenum OpenedOrderType
```

**Output:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### Halimbawa 7: I-export ang isang type sa JSON

**Utos:**
```
> export OrderSendData
```

**Output:**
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

### Halimbawa 8: Ipakita ang statistics

**Utos:**
```
> stats
```

**Output:**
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

## ℹ️ Saklaw

Kapag pinatakbo mo ang inspector, sakop nito ang:

- **Mga message type:** 193 (lahat ng MetaRpcMT4 gRPC message type)
- **Mga enum:** 18 (99 enum value sa kabuuan)
- **Mga field:** 816 sa lahat ng type
- **Mga field type:** 108 natatanging protobuf type

---

## Mga madalas gamiting enum

| Pangalan ng Enum | Paglalarawan | Mga Value |
|-----------|-------------|--------|
| `OrderSendOperationType` | Operation para sa `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | Operation sa open / history orders (`OO_OP_*`, kasama ang BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | Operation sa loob ng streaming events (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Isara ang market vs burahin ang pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | Sort mode para sa `opened_orders` | 4 |
| `EnumOrderHistorySortType` | Sort mode para sa `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | Timeframe para sa `quote_history` | 9 |
| `EnumAccountTradeMode` | Uri ng account: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Mode ng pagkalkula ng margin | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Pahintulot sa trade ng symbol (mula sa `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Grupo ng streaming event (OrderProfit / OrderUpdate) | 2 |

Tingnan ang [Sanggunian sa Paggamit ng ENUMS](ENUMS_USAGE_REFERENCE.md) para malaman kung aling method ang gumagamit ng aling enum.

---

## Mga feature

| Feature | Paglalarawan |
|---------|-------------|
| **Case-insensitive na paghahanap** | `search Order` = `search order` |
| **Partial field matching** | hinahanap ng `field profit` ang `profit` at `take_profit` |
| **Pagkategorya ng type** | Ipinapakita ang mga tag na `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **Pag-filter ayon sa kategorya** | `list --request`, `list --reply` |
| **Paghahanap ayon sa field type** | hinahanap ng `findtype double` ang lahat ng double field |
| **Pagsubaybay sa paggamit ng enum** | ipinapakita ng `whereenum <name>` kung saan ginagamit ang isang enum |
| **JSON export** | naglalabas ang `export <TypeName>` ng structured JSON |
| **Detalyadong statistics** | nagpapakita ang `stats` ng komprehensibong metrics |
| **Mga protobuf field number** | Ipinapakita ang field `#N` para sa bawat field |
| **Matalinong error message** | Nagmumungkahi ng mga alternatibo kapag hindi nahanap ang isang type |

---

## Mga detalye ng implementation

Gumagamit ang Protobuf Inspector ng Python reflection para:

1. Irehistro ang lahat ng protobuf type sa startup
2. Bumuo ng in-memory indexes (pangalan ng field → mga type, field type → mga field, enum → paggamit)
3. Magbigay ng instant na paghahanap at lookup
4. Mag-export sa JSON nang may kumpletong metadata

**Source file:** `examples/0_common/16_protobuf_inspector.py`

**Mga module na sini-scan:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (streaming events)
- `mt4_term_api_connection_pb2` (pamamahala ng connection)

---

## Mga teknikal na tala

- **Hindi kailangan ng MT4 connection** — ganap na offline; sinusuri nito ang mga type definition.
- **Instant na paghahanap** — in-memory indexes para sa mabilis na lookup.
- **Para sa development lamang** — hindi nilayon para sa production.
- **Python reflection** — ginagamit ang protobuf `DESCRIPTOR` API para sa introspection.
- **JSON export** — compatible sa mga external documentation tool.

---

## Kailan gagamitin ang tool na ito

**Gamitin ang inspector kapag:**

- Pinag-aaralan ang istruktura ng MT4 gRPC API
- Nagde-debug ng mga error na "field not found"
- Ginagalugad ang mga available na protobuf type
- Hinahanap ang mga enum value
- Hinahanap ang tamang request/response type para sa isang API call
- Inuunawa ang mga message structure bago magsulat ng code

**Huwag gamitin para sa:**

- Pagsusuri ng runtime data (gumamit ng debugger)
- Production code (development tool ito)
- Pag-test ng API connectivity (gumamit ng demo connection)

---

## Workflow ng mabilisang simula

```bash
# 1. Simulan ang inspector
cd examples
python main.py inspect

# 2. I-browse kung ano ang available
> list

# 3. Hanapin ang kailangan mo
> search Order

# 4. Suriin ang isang type
> OpenedOrderInfo

# 5. Tingnan ang mga enum value
> enum OrderSendOperationType

# 6. Hanapin kung aling mga type ang may isang field
> field ticket

# 7. Hanapin ang mga field ayon sa type
> findtype double

# 8. Tingnan ang paggamit ng enum
> whereenum OpenedOrderType

# 9. Kunin ang detalyadong stats
> stats

# 10. I-export sa JSON
> export OrderSendData
```

---

## Pag-troubleshoot

**T: Hindi nahanap ang type**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**S:** Pangalang MT5-style iyon; wala ito sa MT4. Gamitin ang `search` na may partial
na pangalan (hal. `search Order`) para mahanap ang tamang MT4 type.

---

**T: Ano ang pagkakaiba ng mga type na `*Request`, `*Reply`, `*Data`, `*Info`?**

- `*Request` — input para sa isang API method (ang ipinapadala mo)
- `*Reply` — ang buong response envelope (binabalot ang `data` o `error`)
- `*Data` — ang payload sa loob ng reply (hal. `OrderSendData`, `AccountSummaryData`)
- `*Info` — isang structured record sa loob ng payload (hal. `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**T: Aling mga field ang double at alin ang int32?**

```
> findtype double    # mga presyo, volume, kita
> findtype int32     # mga ticket, magic number, index
> findtype string    # mga symbol, comment
```

---

## Buod

Ang Protobuf Inspector ay isang madaling unang hinto kapag nagtatrabaho sa MT4 gRPC API. Gamitin ito para:

1. **Tuklasin** ang mga available na type at ang kanilang istruktura
2. **Matutunan** ang mga pangalan at type ng message field
3. **I-debug** ang mga isyu sa pangalan at type ng field
4. **I-verify** ang mga enum value at paggamit
5. **I-export** ang JSON documentation para sa team mo

**Tandaan:** i-type ang `help` anumang oras para sa command reference.

---

## Mga susunod na hakbang

- Patakbuhin ang `python main.py inspect` at mag-explore.
- Tingnan ang [Sanggunian ng MT4Account API](../MT4Account/MT4Account.Master.Overview.md) para sa dokumentasyon ng API.
- Tingnan ang [Sanggunian sa Paggamit ng ENUMS](ENUMS_USAGE_REFERENCE.md) para sa mapping ng enum sa method.
- Tingnan ang [Gabay sa User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) para sa mga coding example.
