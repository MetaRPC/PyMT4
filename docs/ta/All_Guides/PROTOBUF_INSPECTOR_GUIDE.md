# Protobuf Inspector - ஊடாடும் type ஆய்வி

> **MT4 gRPC API-இலிருந்து MT4 protobuf type-கள், field-கள், enum-கள், தரவு அமைப்புகளை ஆராயும் ஊடாடும் உருவாக்குநர் பயன்பாடு**

---

## 🏛️ இந்தக் கருவி என்ன செய்கிறது

Protobuf Inspector என்பது MT4 gRPC API-இன் அமைப்பை ஆராய உதவும் ஒரு **ஊடாடும் command-line கருவி**:

- Type-கள், field-கள், enum-களுக்கான ஊடாடும் தேடல்
- Protobuf message அமைப்புகளை ஆய்வு செய்தல்
- Field அளவிலான கண்டுபிடிப்பு - ஒரு குறிப்பிட்ட field எந்த type-களில் உள்ளது என்பதைக் கண்டறிதல்
- Field type கண்டுபிடிப்பு - தரவு type-ஆல் field-களைக் கண்டறிதல் (double, string, enum, போன்றவை)
- Enum மதிப்பு ஆய்வு - சாத்தியமான அனைத்து enum மதிப்புகளையும் பார்த்தல்
- Enum பயன்பாட்டுக் கண்காணிப்பு - ஒரு குறிப்பிட்ட enum எங்கே பயன்படுத்தப்படுகிறது என்பதைக் கண்டறிதல்
- வடிகட்டிகளுடன் type உலாவல்
- JSON export - ஆவணத்திற்காக type அமைப்புகளை export செய்தல்
- புள்ளிவிவரங்கள் - field type-கள், enum எண்ணிக்கைகள், விரிவான அளவீடுகள்

இது **offline** — உருவாக்கப்பட்ட `MetaRpcMT4` protobuf descriptor-களைப் படிக்கிறது, எனவே MT4 இணைப்பு தேவையில்லை.

---

## 🏁 தொடங்குதல்

### Inspector-ஐ இயக்குதல்

```bash
cd examples
python main.py inspect
```

ஒரு ஊடாடும் prompt தெரியும்:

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

## 🧰 கிடைக்கும் கட்டளைகள்

| கட்டளை | விளக்கம் | எடுத்துக்காட்டு |
|---------|-------------|---------|
| `list` or `ls` | கிடைக்கும் அனைத்து protobuf type-களையும் காட்டு | `list` |
| `list --request` | Request type-களை மட்டும் காட்டு | `list --request` |
| `list --reply` | Reply type-களை மட்டும் காட்டு | `list --reply` |
| `<TypeName>` | ஒரு குறிப்பிட்ட type அமைப்பை ஆய்வு செய் | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | உரையைக் கொண்ட type-களைத் தேடு | `search Order` |
| `field <name>` | ஒரு குறிப்பிட்ட field உள்ள அனைத்து type-களையும் கண்டுபிடி | `field ticket` |
| `findtype <type>` | ஒரு குறிப்பிட்ட type-இன் அனைத்து field-களையும் கண்டுபிடி | `findtype double` |
| `enum <name>` | அனைத்து enum மதிப்புகளையும் காட்டு | `enum OrderSendOperationType` |
| `whereenum <name>` | ஒரு enum எங்கே பயன்படுத்தப்படுகிறது என்பதைக் கண்டுபிடி | `whereenum OpenedOrderType` |
| `export <TypeName>` | ஒரு type அமைப்பை JSON-க்கு export செய் | `export OrderSendData` |
| `stats` | விரிவான புள்ளிவிவரங்களைக் காட்டு | `stats` |
| `help` or `?` | உதவி செய்தியைக் காட்டு | `help` |
| `exit` / `quit` / `q` | Inspector-இலிருந்து வெளியேறு | `exit` |

---

## நடைமுறை எடுத்துக்காட்டுகள்

### எடுத்துக்காட்டு 1: ஒரு type-இன் field-களை ஆய்வு செய்தல்

**கட்டளை:**
```
> OpenedOrderInfo
```

**வெளியீடு:**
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

### எடுத்துக்காட்டு 2: "ticket" field உள்ள type-களைக் கண்டறிதல்

**கட்டளை:**
```
> field ticket
```

**வெளியீடு:**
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

### எடுத்துக்காட்டு 3: Order செயல்பாட்டு enum மதிப்புகளைப் பார்த்தல்

MT4 வெவ்வேறு சூழல்களுக்கு தனித்தனி order-செயல்பாட்டு enum-களைக் கொண்டுள்ளது. ஒரு order-ஐ
**அனுப்ப** பயன்படுத்தப்படுவது:

**கட்டளை:**
```
> enum OrderSendOperationType
```

**வெளியீடு:**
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

**திறந்த / வரலாற்று** order-களில் திருப்பி அறிவிக்கப்படுவது:

**கட்டளை:**
```
> enum OpenedOrderType
```

**வெளியீடு:**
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

**குறிப்பு:** Streaming நிகழ்வுகளுக்குள் பயன்படுத்தப்படும் `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) ஒன்றும் உள்ளது.
[ENUMS பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md) பார்க்கவும்.

---

### எடுத்துக்காட்டு 4: "Order" தொடர்பான அனைத்து type-களையும் கண்டறிதல்

**கட்டளை:**
```
> search Order
```

**வெளியீடு:**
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

### எடுத்துக்காட்டு 5: கிடைக்கும் அனைத்து type-களையும் காட்டுதல்

**கட்டளை:**
```
> list
```

**வெளியீடு (வகை வாரியாகக் குழுவாக்கப்பட்டது):**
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

### எடுத்துக்காட்டு 6: ஒரு enum எங்கே பயன்படுத்தப்படுகிறது என்பதைக் கண்டறிதல்

**கட்டளை:**
```
> whereenum OpenedOrderType
```

**வெளியீடு:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### எடுத்துக்காட்டு 7: ஒரு type-ஐ JSON-க்கு export செய்தல்

**கட்டளை:**
```
> export OrderSendData
```

**வெளியீடு:**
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

### எடுத்துக்காட்டு 8: புள்ளிவிவரங்களைக் காட்டுதல்

**கட்டளை:**
```
> stats
```

**வெளியீடு:**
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

## ℹ️ உள்ளடக்கம்

Inspector-ஐ இயக்கும்போது, இது உள்ளடக்குவது:

- **Message type-கள்:** 193 (அனைத்து MetaRpcMT4 gRPC message type-கள்)
- **Enum-கள்:** 18 (மொத்தம் 99 enum மதிப்புகள்)
- **Field-கள்:** அனைத்து type-களிலும் 816
- **Field type-கள்:** 108 தனித்தனி protobuf type-கள்

---

## அடிக்கடி பயன்படும் enum-கள்

| Enum பெயர் | விளக்கம் | மதிப்புகள் |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send`-க்கான செயல்பாடு (`OC_OP_*`) | 6 |
| `OpenedOrderType` | திறந்த / வரலாற்று order-களில் செயல்பாடு (`OO_OP_*`, BALANCE/CREDIT உட்பட) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | Streaming நிகழ்வுகளுக்குள் செயல்பாடு (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Market-ஐ மூடுதல் vs pending-ஐ நீக்குதல் (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders`-க்கான வரிசை முறை | 4 |
| `EnumOrderHistorySortType` | `orders_history`-க்கான வரிசை முறை | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history`-க்கான timeframe | 9 |
| `EnumAccountTradeMode` | கணக்கு வகை: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Margin கணக்கீட்டு முறை | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Symbol வர்த்தக அனுமதி (`symbol_params_many`-இலிருந்து) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Streaming நிகழ்வுக் குழு (OrderProfit / OrderUpdate) | 2 |

எந்த method எந்த enum-ஐப் பயன்படுத்துகிறது என்பதற்கு [ENUMS பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md) பார்க்கவும்.

---

## அம்சங்கள்

| அம்சம் | விளக்கம் |
|---------|-------------|
| **எழுத்து வடிவைப் பொருட்படுத்தாத தேடல்** | `search Order` = `search order` |
| **பகுதி field பொருத்தம்** | `field profit` `profit` மற்றும் `take_profit`-ஐக் கண்டறியும் |
| **Type வகைப்பாடு** | `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` குறிச்சொற்களைக் காட்டும் |
| **வகை வடிகட்டல்** | `list --request`, `list --reply` |
| **Field type தேடல்** | `findtype double` அனைத்து double field-களையும் கண்டறியும் |
| **Enum பயன்பாட்டுக் கண்காணிப்பு** | `whereenum <name>` ஒரு enum எங்கே பயன்படுத்தப்படுகிறது என்பதைக் காட்டும் |
| **JSON export** | `export <TypeName>` கட்டமைக்கப்பட்ட JSON-ஐ வெளியிடும் |
| **விரிவான புள்ளிவிவரங்கள்** | `stats` விரிவான அளவீடுகளைக் காட்டும் |
| **Protobuf field எண்கள்** | ஒவ்வொரு field-க்கும் field `#N`-ஐக் காட்டும் |
| **புத்திசாலி பிழைச் செய்திகள்** | ஒரு type கிடைக்காதபோது மாற்றுகளைப் பரிந்துரைக்கும் |

---

## செயலாக்க விவரங்கள்

Protobuf Inspector Python reflection-ஐப் பயன்படுத்துவது:

1. தொடக்கத்தில் அனைத்து protobuf type-களையும் பதிவு செய்தல்
2. நினைவகக் குறியீடுகளை உருவாக்குதல் (field பெயர் → type-கள், field type → field-கள், enum → பயன்பாடு)
3. உடனடித் தேடலும் தேடிப்பார்த்தலும் வழங்குதல்
4. முழுமையான metadata உடன் JSON-க்கு export செய்தல்

**மூலக் கோப்பு:** `examples/0_common/16_protobuf_inspector.py`

**ஸ்கேன் செய்யப்பட்ட module-கள்:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (streaming நிகழ்வுகள்)
- `mt4_term_api_connection_pb2` (இணைப்பு மேலாண்மை)

---

## தொழில்நுட்பக் குறிப்புகள்

- **MT4 இணைப்பு தேவையில்லை** — முற்றிலும் offline; type வரையறைகளை ஆய்வு செய்கிறது.
- **உடனடித் தேடல்** — விரைவான தேடிப்பார்த்தலுக்கு நினைவகக் குறியீடுகள்.
- **உருவாக்கத்திற்கு மட்டும்** — production பயன்பாட்டிற்கு உரியதல்ல.
- **Python reflection** — introspection-க்கு protobuf `DESCRIPTOR` API-ஐப் பயன்படுத்துகிறது.
- **JSON export** — வெளிப்புற ஆவணக் கருவிகளுடன் இணக்கமானது.

---

## இந்தக் கருவியை எப்போது பயன்படுத்துவது

**Inspector-ஐப் பயன்படுத்த வேண்டிய நேரம்:**

- MT4 gRPC API அமைப்பைக் கற்றுக்கொள்ளும்போது
- "field not found" பிழைகளை debug செய்யும்போது
- கிடைக்கும் protobuf type-களை ஆராயும்போது
- Enum மதிப்புகளைத் தேடிப்பார்க்கும்போது
- ஒரு API அழைப்புக்கான சரியான request/response type-களைக் கண்டறியும்போது
- Code எழுதும் முன் message அமைப்புகளைப் புரிந்துகொள்ளும்போது

**இவற்றுக்குப் பயன்படுத்த வேண்டாம்:**

- Runtime தரவை ஆய்வு செய்தல் (அதற்கு debugger-ஐப் பயன்படுத்துங்கள்)
- Production code (இது ஒரு உருவாக்கக் கருவி)
- API இணைப்பைச் சோதித்தல் (அதற்கு demo இணைப்பைப் பயன்படுத்துங்கள்)

---

## விரைவு தொடக்கப் பணிப்பாய்வு

```bash
# 1. Inspector-ஐத் தொடங்குங்கள்
cd examples
python main.py inspect

# 2. கிடைப்பவற்றை உலாவுங்கள்
> list

# 3. உங்களுக்குத் தேவையானதைத் தேடுங்கள்
> search Order

# 4. ஒரு type-ஐ ஆய்வு செய்யுங்கள்
> OpenedOrderInfo

# 5. Enum மதிப்புகளைச் சரிபாருங்கள்
> enum OrderSendOperationType

# 6. ஒரு field உள்ள type-களைக் கண்டறியுங்கள்
> field ticket

# 7. Type-ஆல் field-களைக் கண்டறியுங்கள்
> findtype double

# 8. Enum பயன்பாட்டைச் சரிபாருங்கள்
> whereenum OpenedOrderType

# 9. விரிவான புள்ளிவிவரங்களைப் பெறுங்கள்
> stats

# 10. JSON-க்கு export செய்யுங்கள்
> export OrderSendData
```

---

## சிக்கல் தீர்வு

**கே: Type கிடைக்கவில்லை**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ப:** அது MT5 பாணி பெயர்; MT4-இல் இல்லை. சரியான MT4 type-ஐக் கண்டறிய பகுதிப்
பெயருடன் `search`-ஐப் பயன்படுத்துங்கள் (எ.கா. `search Order`).

---

**கே: `*Request`, `*Reply`, `*Data`, `*Info` type-களுக்கு இடையே உள்ள வேறுபாடு என்ன?**

- `*Request` — ஒரு API method-க்கான உள்ளீடு (நீங்கள் அனுப்புவது)
- `*Reply` — முழு response உறை (`data` அல்லது `error`-ஐச் சுற்றும்)
- `*Data` — reply உள்ளே உள்ள payload (எ.கா. `OrderSendData`, `AccountSummaryData`)
- `*Info` — payload உள்ளே உள்ள கட்டமைக்கப்பட்ட பதிவு (எ.கா. `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**கே: எந்த field-கள் double, எவை int32?**

```
> findtype double    # விலைகள், அளவுகள், லாபங்கள்
> findtype int32     # ticket-கள், magic எண்கள், குறியீடுகள்
> findtype string    # symbol-கள், comment-கள்
```

---

## சுருக்கம்

MT4 gRPC API-உடன் பணிபுரியும்போது Protobuf Inspector ஒரு வசதியான முதல் நிறுத்தம். இதை இவற்றுக்குப் பயன்படுத்துங்கள்:

1. கிடைக்கும் type-களையும் அவற்றின் அமைப்பையும் **கண்டறிய**
2. Message field பெயர்களையும் type-களையும் **கற்றுக்கொள்ள**
3. Field பெயர் மற்றும் type சிக்கல்களை **debug** செய்ய
4. Enum மதிப்புகளையும் பயன்பாட்டையும் **சரிபார்க்க**
5. உங்கள் குழுவுக்கான JSON ஆவணத்தை **export** செய்ய

**நினைவில் கொள்ளுங்கள்:** கட்டளைக் குறிப்புக்கு எப்போது வேண்டுமானாலும் `help` எனத் தட்டச்சு செய்யுங்கள்.

---

## அடுத்த படிகள்

- `python main.py inspect`-ஐ இயக்கி ஆராயுங்கள்.
- API ஆவணத்திற்கு [MT4Account API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md) பார்க்கவும்.
- Enum-to-method மேப்பிங்கிற்கு [ENUMS பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md) பார்க்கவும்.
- Coding எடுத்துக்காட்டுகளுக்கு [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) பார்க்கவும்.
