# Protobuf Inspector - အပြန်အလှန် Type ရှာဖွေရေးကိရိယာ

> **MT4 gRPC API မှ MT4 protobuf type၊ field၊ enum နှင့် data structure များကို ရှာဖွေရန် အပြန်အလှန် developer ကိရိယာ**

---

## 🏛️ ဤကိရိယာ လုပ်ဆောင်ပုံ

Protobuf Inspector သည် MT4 gRPC API ၏ ဖွဲ့စည်းပုံကို ရှာဖွေရန် ကူညီသော **အပြန်အလှန် command-line ကိရိယာ** ဖြစ်သည်:

- type၊ field နှင့် enum များကို အပြန်အလှန် ရှာဖွေခြင်း
- protobuf message ဖွဲ့စည်းပုံများကို စစ်ဆေးခြင်း
- Field အဆင့် ရှာဖွေခြင်း - သတ်မှတ်ထားသော field ပါသော type များကို ရှာခြင်း
- Field type ရှာဖွေခြင်း - data type (double၊ string၊ enum စသည်) အလိုက် field များကို ရှာခြင်း
- Enum တန်ဖိုးများ ကြည့်ရှုခြင်း - ဖြစ်နိုင်သော enum တန်ဖိုးအားလုံးကို ကြည့်ခြင်း
- Enum အသုံးပြုမှု ခြေရာခံခြင်း - သတ်မှတ်ထားသော enum ကို မည်သည့်နေရာတွင် သုံးသည်ကို ရှာခြင်း
- Filter များဖြင့် type ကြည့်ရှုခြင်း
- JSON export - စာရွက်စာတမ်းအတွက် type ဖွဲ့စည်းပုံများကို export လုပ်ခြင်း
- စာရင်းအင်း - field type၊ enum အရေအတွက်၊ ပြည့်စုံသော metric များ

၎င်းသည် **offline** ဖြစ်သည် — ထုတ်လုပ်ပြီးသား `MetaRpcMT4` protobuf descriptor များကို ဖတ်သောကြောင့် MT4 ချိတ်ဆက်မှု မလိုပါ။

---

## 🏁 စတင်အသုံးပြုခြင်း

### Inspector ကို Run လုပ်ခြင်း

```bash
cd examples
python main.py inspect
```

အပြန်အလှန် prompt တစ်ခု မြင်ရမည်:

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

## 🧰 ရရှိနိုင်သော အမိန့်များ

| အမိန့် | ဖော်ပြချက် | ဥပမာ |
|---------|-------------|---------|
| `list` or `ls` | ရရှိနိုင်သော protobuf type အားလုံး ပြပါ | `list` |
| `list --request` | Request type များကိုသာ ပြပါ | `list --request` |
| `list --reply` | Reply type များကိုသာ ပြပါ | `list --reply` |
| `<TypeName>` | သတ်မှတ်ထားသော type ဖွဲ့စည်းပုံကို စစ်ဆေးပါ | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | စာသားပါသော type များကို ရှာပါ | `search Order` |
| `field <name>` | သတ်မှတ်ထားသော field ပါသော type အားလုံးကို ရှာပါ | `field ticket` |
| `findtype <type>` | သတ်မှတ်ထားသော type ၏ field အားလုံးကို ရှာပါ | `findtype double` |
| `enum <name>` | enum တန်ဖိုးအားလုံး ပြပါ | `enum OrderSendOperationType` |
| `whereenum <name>` | enum ကို မည်သည့်နေရာတွင် သုံးသည်ကို ရှာပါ | `whereenum OpenedOrderType` |
| `export <TypeName>` | type ဖွဲ့စည်းပုံကို JSON သို့ export လုပ်ပါ | `export OrderSendData` |
| `stats` | အသေးစိတ် စာရင်းအင်း ပြပါ | `stats` |
| `help` or `?` | အကူအညီစာ ပြပါ | `help` |
| `exit` / `quit` / `q` | Inspector မှ ထွက်ပါ | `exit` |

---

## လက်တွေ့ဥပမာများ

### ဥပမာ ၁: Type တစ်ခု၏ field များကို စစ်ဆေးခြင်း

**အမိန့်:**
```
> OpenedOrderInfo
```

**ထွက်ရှိချက်:**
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

### ဥပမာ ၂: "ticket" field ပါသော type များကို ရှာခြင်း

**အမိန့်:**
```
> field ticket
```

**ထွက်ရှိချက်:**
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

### ဥပမာ ၃: Order လုပ်ဆောင်မှု enum တန်ဖိုးများ ကြည့်ခြင်း

MT4 တွင် အခြေအနေအလိုက် ကွဲပြားသော order-operation enum များ ရှိသည်။ Order ကို **ပို့ရန်** သုံးသော enum:

**အမိန့်:**
```
> enum OrderSendOperationType
```

**ထွက်ရှိချက်:**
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

**ဖွင့်ထားသော / မှတ်တမ်း** order များတွင် ပြန်ပေးသော enum:

**အမိန့်:**
```
> enum OpenedOrderType
```

**ထွက်ရှိချက်:**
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

**မှတ်ချက်:** streaming event များအတွင်း သုံးသော `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) လည်း ရှိသည်။ [ENUMS အသုံးပြုမှု ကိုးကားချက်](ENUMS_USAGE_REFERENCE.md) ကို ကြည့်ပါ။

---

### ဥပမာ ၄: "Order" နှင့် ဆက်စပ်သော type အားလုံး ရှာခြင်း

**အမိန့်:**
```
> search Order
```

**ထွက်ရှိချက်:**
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

### ဥပမာ ၅: ရရှိနိုင်သော type အားလုံး ပြခြင်း

**အမိန့်:**
```
> list
```

**ထွက်ရှိချက် (အမျိုးအစားအလိုက် အုပ်စုဖွဲ့ထားသည်):**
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

### ဥပမာ ၆: Enum ကို မည်သည့်နေရာတွင် သုံးသည်ကို ရှာခြင်း

**အမိန့်:**
```
> whereenum OpenedOrderType
```

**ထွက်ရှိချက်:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### ဥပမာ ၇: Type တစ်ခုကို JSON သို့ export လုပ်ခြင်း

**အမိန့်:**
```
> export OrderSendData
```

**ထွက်ရှိချက်:**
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

### ဥပမာ ၈: စာရင်းအင်း ပြခြင်း

**အမိန့်:**
```
> stats
```

**ထွက်ရှိချက်:**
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

## ℹ️ လွှမ်းခြုံမှု

Inspector ကို run လုပ်သောအခါ အောက်ပါတို့ကို လွှမ်းခြုံသည်:

- **Message type များ:** 193 (MetaRpcMT4 gRPC message type အားလုံး)
- **Enum များ:** 18 (enum တန်ဖိုး စုစုပေါင်း 99)
- **Field များ:** type အားလုံးတွင် 816
- **Field type များ:** ကွဲပြားသော protobuf type 108 ခု

---

## မကြာခဏသုံးသော Enum များ

| Enum အမည် | ဖော်ပြချက် | တန်ဖိုးများ |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` အတွက် လုပ်ဆောင်မှု (`OC_OP_*`) | 6 |
| `OpenedOrderType` | ဖွင့်ထားသော / မှတ်တမ်း order များပေါ်ရှိ လုပ်ဆောင်မှု (`OO_OP_*`၊ BALANCE/CREDIT အပါအဝင်) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | streaming event အတွင်း လုပ်ဆောင်မှု (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | Market ပိတ်ခြင်းနှင့် pending ဖျက်ခြင်း (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` အတွက် စီစဉ်ပုံ | 4 |
| `EnumOrderHistorySortType` | `orders_history` အတွက် စီစဉ်ပုံ | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` အတွက် timeframe | 9 |
| `EnumAccountTradeMode` | အကောင့်အမျိုးအစား: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | Margin တွက်ချက်ပုံ | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | Symbol trading ခွင့်ပြုချက် (`symbol_params_many` မှ) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | Streaming event အုပ်စု (OrderProfit / OrderUpdate) | 2 |

မည်သည့် method က မည်သည့် enum ကို သုံးသည်ကို [ENUMS အသုံးပြုမှု ကိုးကားချက်](ENUMS_USAGE_REFERENCE.md) တွင် ကြည့်ပါ။

---

## လုပ်ဆောင်ချက်များ

| လုပ်ဆောင်ချက် | ဖော်ပြချက် |
|---------|-------------|
| **စာလုံးအကြီးအသေး မခွဲသော ရှာဖွေမှု** | `search Order` = `search order` |
| **Field တစ်စိတ်တစ်ပိုင်း ကိုက်ညီမှု** | `field profit` သည် `profit` နှင့် `take_profit` ကို ရှာသည် |
| **Type အမျိုးအစားခွဲခြင်း** | `[Request]`၊ `[Reply]`၊ `[Data]`၊ `[Info]`၊ `[Other]` tag များကို ပြသည် |
| **အမျိုးအစားအလိုက် စစ်ထုတ်ခြင်း** | `list --request`၊ `list --reply` |
| **Field type ရှာဖွေမှု** | `findtype double` သည် double field အားလုံးကို ရှာသည် |
| **Enum အသုံးပြုမှု ခြေရာခံခြင်း** | `whereenum <name>` သည် enum ကို မည်သည့်နေရာတွင် သုံးသည်ကို ပြသည် |
| **JSON export** | `export <TypeName>` သည် ဖွဲ့စည်းထားသော JSON ကို ထုတ်ပေးသည် |
| **အသေးစိတ် စာရင်းအင်း** | `stats` သည် ပြည့်စုံသော metric များကို ပြသည် |
| **Protobuf field နံပါတ်များ** | field တစ်ခုချင်းစီအတွက် `#N` ကို ပြသည် |
| **ဉာဏ်ရှိသော အမှားစာများ** | type မတွေ့သောအခါ အခြားရွေးချယ်စရာများကို အကြံပြုသည် |

---

## အကောင်အထည်ဖော်မှု အသေးစိတ်

Protobuf Inspector သည် အောက်ပါတို့အတွက် Python reflection ကို သုံးသည်:

1. စတင်ချိန်တွင် protobuf type အားလုံးကို မှတ်ပုံတင်ခြင်း
2. Memory အတွင်း index များ တည်ဆောက်ခြင်း (field အမည် → type၊ field type → field၊ enum → အသုံးပြုမှု)
3. ချက်ချင်း ရှာဖွေမှုနှင့် ရှာကြည့်မှု ပေးခြင်း
4. Metadata အပြည့်အစုံဖြင့် JSON သို့ export လုပ်ခြင်း

**မူရင်းဖိုင်:** `examples/0_common/16_protobuf_inspector.py`

**စကင်န်လုပ်သော module များ:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (streaming event များ)
- `mt4_term_api_connection_pb2` (ချိတ်ဆက်မှု စီမံခန့်ခွဲမှု)

---

## နည်းပညာဆိုင်ရာ မှတ်ချက်များ

- **MT4 ချိတ်ဆက်မှု မလိုပါ** — အပြည့်အဝ offline ဖြစ်ပြီး type အဓိပ္ပာယ်ဖွင့်ဆိုချက်များကိုသာ စစ်ဆေးသည်။
- **ချက်ချင်း ရှာဖွေမှု** — မြန်မြန်ရှာရန် memory အတွင်း index များ သုံးသည်။
- **ဖွံ့ဖြိုးရေးအတွက်သာ** — production အသုံးပြုရန် မရည်ရွယ်ပါ။
- **Python reflection** — introspection အတွက် protobuf `DESCRIPTOR` API ကို သုံးသည်။
- **JSON export** — ပြင်ပ စာရွက်စာတမ်းကိရိယာများနှင့် ကိုက်ညီသည်။

---

## ဤကိရိယာကို မည်သည့်အခါ သုံးမည်နည်း

**Inspector ကို သုံးသင့်သောအခါ:**

- MT4 gRPC API ဖွဲ့စည်းပုံကို လေ့လာနေချိန်
- "field not found" အမှားများကို debug လုပ်နေချိန်
- ရရှိနိုင်သော protobuf type များကို ရှာဖွေနေချိန်
- enum တန်ဖိုးများ ရှာကြည့်နေချိန်
- API ခေါ်ဆိုမှုအတွက် မှန်ကန်သော request/response type များ ရှာနေချိန်
- ကုဒ်မရေးမီ message ဖွဲ့စည်းပုံများကို နားလည်ရန်

**မသုံးသင့်သောအခါ:**

- Runtime data စစ်ဆေးခြင်း (အစား debugger သုံးပါ)
- Production ကုဒ် (ဤသည်မှာ ဖွံ့ဖြိုးရေးကိရိယာ ဖြစ်သည်)
- API ချိတ်ဆက်နိုင်မှု စမ်းသပ်ခြင်း (အစား demo ချိတ်ဆက်မှု သုံးပါ)

---

## အမြန်စတင် လုပ်ငန်းစဉ်

```bash
# ၁။ Inspector ကို စတင်ပါ
cd examples
python main.py inspect

# ၂။ ရရှိနိုင်သည်များကို ကြည့်ပါ
> list

# ၃။ လိုအပ်သည်ကို ရှာပါ
> search Order

# ၄။ Type တစ်ခုကို စစ်ဆေးပါ
> OpenedOrderInfo

# ၅။ Enum တန်ဖိုးများ စစ်ပါ
> enum OrderSendOperationType

# ၆။ Field တစ်ခု ပါသော type များကို ရှာပါ
> field ticket

# ၇။ Type အလိုက် field များ ရှာပါ
> findtype double

# ၈။ Enum အသုံးပြုမှု စစ်ပါ
> whereenum OpenedOrderType

# ၉။ အသေးစိတ် စာရင်းအင်း ရယူပါ
> stats

# ၁၀။ JSON သို့ export လုပ်ပါ
> export OrderSendData
```

---

## ပြဿနာဖြေရှင်းခြင်း

**မေး: Type မတွေ့ပါ**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ဖြေ:** ၎င်းသည် MT5 ပုံစံ အမည်ဖြစ်ပြီး MT4 တွင် မရှိပါ။ မှန်ကန်သော MT4 type ကို ရှာရန် တစ်စိတ်တစ်ပိုင်း အမည်ဖြင့် `search` ကို သုံးပါ (ဥပမာ `search Order`)။

---

**မေး: `*Request`၊ `*Reply`၊ `*Data`၊ `*Info` type များ ကွာခြားချက်က ဘာလဲ။**

- `*Request` — API method အတွက် ထည့်သွင်းချက် (သင်ပို့သောအရာ)
- `*Reply` — တုံ့ပြန်မှု အပြည့်အစုံ အထုပ် (`data` သို့မဟုတ် `error` ကို ပတ်ထားသည်)
- `*Data` — reply အတွင်းရှိ payload (ဥပမာ `OrderSendData`၊ `AccountSummaryData`)
- `*Info` — payload အတွင်းရှိ ဖွဲ့စည်းထားသော မှတ်တမ်း (ဥပမာ `OpenedOrderInfo`၊ `HistoryOrderInfo`)

---

**မေး: မည်သည့် field များသည် double ဖြစ်ပြီး မည်သည့် field များသည် int32 ဖြစ်သနည်း။**

```
> findtype double    # ဈေးနှုန်း၊ volume၊ အမြတ်
> findtype int32     # ticket၊ magic number၊ အညွှန်း
> findtype string    # symbol၊ comment
```

---

## အကျဉ်းချုပ်

Protobuf Inspector သည် MT4 gRPC API နှင့် အလုပ်လုပ်သောအခါ ပထမဆုံး ကြည့်သင့်သော အသုံးဝင်သည့် ကိရိယာ ဖြစ်သည်။ အောက်ပါတို့အတွက် သုံးပါ:

1. ရရှိနိုင်သော type များနှင့် ၎င်းတို့၏ ဖွဲ့စည်းပုံကို **ရှာဖွေပါ**
2. Message field အမည်များနှင့် type များကို **လေ့လာပါ**
3. Field အမည်နှင့် type ပြဿနာများကို **debug လုပ်ပါ**
4. Enum တန်ဖိုးများနှင့် အသုံးပြုမှုကို **အတည်ပြုပါ**
5. သင့်အဖွဲ့အတွက် JSON စာရွက်စာတမ်းကို **export လုပ်ပါ**

**မှတ်ထားပါ:** command ကိုးကားချက်အတွက် အချိန်မရွေး `help` ကို ရိုက်ပါ။

---

## နောက်တစ်ဆင့်များ

- `python main.py inspect` ကို run လုပ်ပြီး ရှာဖွေပါ။
- API စာရွက်စာတမ်းအတွက် [MT4Account API ကိုးကားချက်](../MT4Account/MT4Account.Master.Overview.md) ကို ကြည့်ပါ။
- enum နှင့် method ချိတ်ဆက်မှုအတွက် [ENUMS အသုံးပြုမှု ကိုးကားချက်](ENUMS_USAGE_REFERENCE.md) ကို ကြည့်ပါ။
- ကုဒ်ဥပမာများအတွက် [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) ကို ကြည့်ပါ။
