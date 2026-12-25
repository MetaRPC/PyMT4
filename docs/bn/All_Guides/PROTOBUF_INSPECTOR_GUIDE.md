# Protobuf Inspector - ইন্টারঅ্যাকটিভ টাইপ এক্সপ্লোরার

> **MT4 gRPC API থেকে MT4 protobuf টাইপ, ফিল্ড, enum ও ডেটা স্ট্রাকচার অন্বেষণের ইন্টারঅ্যাকটিভ ডেভেলপার ইউটিলিটি**

---

## 🏛️ এই টুল কী করে

Protobuf Inspector একটি **ইন্টারঅ্যাকটিভ কমান্ড-লাইন টুল**, যা MT4 gRPC API-এর কাঠামো অন্বেষণে সাহায্য করে:

- টাইপ, ফিল্ড ও enum-এর ইন্টারঅ্যাকটিভ অনুসন্ধান
- protobuf মেসেজ কাঠামো পরিদর্শন
- ফিল্ড-স্তরের আবিষ্কার - কোন টাইপে নির্দিষ্ট ফিল্ড আছে তা খুঁজে বের করা
- ফিল্ড টাইপ আবিষ্কার - ডেটা টাইপ অনুযায়ী ফিল্ড খোঁজা (double, string, enum ইত্যাদি)
- enum মান অন্বেষণ - সম্ভাব্য সব enum মান দেখা
- enum ব্যবহার ট্র্যাকিং - নির্দিষ্ট enum কোথায় ব্যবহৃত হয় তা খোঁজা
- ফিল্টারসহ টাইপ ব্রাউজিং
- JSON এক্সপোর্ট - ডকুমেন্টেশনের জন্য টাইপ কাঠামো এক্সপোর্ট করা
- পরিসংখ্যান - ফিল্ড টাইপ, enum সংখ্যা, বিস্তৃত মেট্রিক

এটি **অফলাইন** — তৈরি করা `MetaRpcMT4` protobuf ডেসক্রিপ্টর পড়ে, তাই MT4 সংযোগ লাগে না।

---

## 🏁 শুরু করা

### Inspector চালানো

```bash
cd examples
python main.py inspect
```

আপনি একটি ইন্টারঅ্যাকটিভ প্রম্পট দেখবেন:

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

## 🧰 উপলব্ধ কমান্ড

| কমান্ড | বিবরণ | উদাহরণ |
|---------|-------------|---------|
| `list` or `ls` | উপলব্ধ সব protobuf টাইপ দেখান | `list` |
| `list --request` | শুধু Request টাইপ দেখান | `list --request` |
| `list --reply` | শুধু Reply টাইপ দেখান | `list --reply` |
| `<TypeName>` | নির্দিষ্ট টাইপের কাঠামো পরিদর্শন করুন | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | টেক্সট থাকা টাইপ খুঁজুন | `search Order` |
| `field <name>` | নির্দিষ্ট ফিল্ডসহ সব টাইপ খুঁজুন | `field ticket` |
| `findtype <type>` | নির্দিষ্ট টাইপের সব ফিল্ড খুঁজুন | `findtype double` |
| `enum <name>` | সব enum মান দেখান | `enum OrderSendOperationType` |
| `whereenum <name>` | একটি enum কোথায় ব্যবহৃত হয় তা খুঁজুন | `whereenum OpenedOrderType` |
| `export <TypeName>` | টাইপ কাঠামো JSON-এ এক্সপোর্ট করুন | `export OrderSendData` |
| `stats` | বিস্তারিত পরিসংখ্যান দেখান | `stats` |
| `help` or `?` | সাহায্য বার্তা দেখান | `help` |
| `exit` / `quit` / `q` | Inspector থেকে বের হোন | `exit` |

---

## ব্যবহারিক উদাহরণ

### উদাহরণ ১: একটি টাইপের ফিল্ড পরিদর্শন

**কমান্ড:**
```
> OpenedOrderInfo
```

**আউটপুট:**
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

### উদাহরণ ২: কোন টাইপে "ticket" ফিল্ড আছে তা খোঁজা

**কমান্ড:**
```
> field ticket
```

**আউটপুট:**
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

### উদাহরণ ৩: অর্ডার অপারেশন enum মান দেখা

MT4-এ বিভিন্ন প্রসঙ্গের জন্য আলাদা অর্ডার-অপারেশন enum আছে। অর্ডার
**পাঠাতে** যেটি ব্যবহৃত হয়:

**কমান্ড:**
```
> enum OrderSendOperationType
```

**আউটপুট:**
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

**খোলা / হিস্টরি** অর্ডারে যেটি ফেরত আসে:

**কমান্ড:**
```
> enum OpenedOrderType
```

**আউটপুট:**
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

**নোট:** স্ট্রিমিং ইভেন্টের ভিতরে `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`)ও ব্যবহৃত হয়।
[ENUMS ব্যবহার রেফারেন্স](ENUMS_USAGE_REFERENCE.md) দেখুন।

---

### উদাহরণ ৪: "Order" সম্পর্কিত সব টাইপ খোঁজা

**কমান্ড:**
```
> search Order
```

**আউটপুট:**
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

### উদাহরণ ৫: উপলব্ধ সব টাইপ দেখানো

**কমান্ড:**
```
> list
```

**আউটপুট (বিভাগ অনুযায়ী গ্রুপ করা):**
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

### উদাহরণ ৬: একটি enum কোথায় ব্যবহৃত হয় তা খোঁজা

**কমান্ড:**
```
> whereenum OpenedOrderType
```

**আউটপুট:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### উদাহরণ ৭: একটি টাইপ JSON-এ এক্সপোর্ট করা

**কমান্ড:**
```
> export OrderSendData
```

**আউটপুট:**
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

### উদাহরণ ৮: পরিসংখ্যান দেখানো

**কমান্ড:**
```
> stats
```

**আউটপুট:**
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

## ℹ️ কভারেজ

Inspector চালালে এটি কভার করে:

- **মেসেজ টাইপ:** ১৯৩ (সব MetaRpcMT4 gRPC মেসেজ টাইপ)
- **Enum:** ১৮ (মোট ৯৯টি enum মান)
- **ফিল্ড:** সব টাইপ মিলিয়ে ৮১৬
- **ফিল্ড টাইপ:** ১০৮টি স্বতন্ত্র protobuf টাইপ

---

## প্রায়ই ব্যবহৃত Enum

| Enum নাম | বিবরণ | মান |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send`-এর অপারেশন (`OC_OP_*`) | 6 |
| `OpenedOrderType` | খোলা / হিস্টরি অর্ডারে অপারেশন (`OO_OP_*`, BALANCE/CREDIT সহ) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | স্ট্রিমিং ইভেন্টের ভিতরের অপারেশন (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | মার্কেট বন্ধ বনাম পেন্ডিং মুছে ফেলা (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders`-এর সাজানোর মোড | 4 |
| `EnumOrderHistorySortType` | `orders_history`-এর সাজানোর মোড | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history`-এর টাইমফ্রেম | 9 |
| `EnumAccountTradeMode` | অ্যাকাউন্টের ধরন: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | মার্জিন হিসাবের মোড | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | সিম্বল ট্রেড অনুমতি (`symbol_params_many` থেকে) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | স্ট্রিমিং ইভেন্ট গ্রুপ (OrderProfit / OrderUpdate) | 2 |

কোন method কোন enum ব্যবহার করে তার জন্য [ENUMS ব্যবহার রেফারেন্স](ENUMS_USAGE_REFERENCE.md) দেখুন।

---

## বৈশিষ্ট্য

| বৈশিষ্ট্য | বিবরণ |
|---------|-------------|
| **কেস-ইনসেনসিটিভ অনুসন্ধান** | `search Order` = `search order` |
| **আংশিক ফিল্ড মিল** | `field profit` `profit` ও `take_profit` খুঁজে পায় |
| **টাইপ শ্রেণিবিন্যাস** | `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` ট্যাগ দেখায় |
| **বিভাগ ফিল্টার** | `list --request`, `list --reply` |
| **ফিল্ড টাইপ অনুসন্ধান** | `findtype double` সব double ফিল্ড খুঁজে পায় |
| **enum ব্যবহার ট্র্যাকিং** | `whereenum <name>` একটি enum কোথায় ব্যবহৃত হয় তা দেখায় |
| **JSON এক্সপোর্ট** | `export <TypeName>` কাঠামোবদ্ধ JSON আউটপুট দেয় |
| **বিস্তারিত পরিসংখ্যান** | `stats` বিস্তৃত মেট্রিক দেখায় |
| **Protobuf ফিল্ড নম্বর** | প্রতিটি ফিল্ডের জন্য ফিল্ড `#N` দেখায় |
| **স্মার্ট ত্রুটি বার্তা** | টাইপ না পেলে বিকল্প প্রস্তাব করে |

---

## বাস্তবায়নের বিবরণ

Protobuf Inspector Python reflection ব্যবহার করে:

1. স্টার্টআপে সব protobuf টাইপ নিবন্ধন করা
2. ইন-মেমরি ইনডেক্স তৈরি করা (ফিল্ড নাম → টাইপ, ফিল্ড টাইপ → ফিল্ড, enum → ব্যবহার)
3. তাৎক্ষণিক অনুসন্ধান ও লুকআপ দেওয়া
4. সম্পূর্ণ মেটাডেটাসহ JSON-এ এক্সপোর্ট করা

**সোর্স ফাইল:** `examples/0_common/16_protobuf_inspector.py`

**স্ক্যান করা মডিউল:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (স্ট্রিমিং ইভেন্ট)
- `mt4_term_api_connection_pb2` (সংযোগ ব্যবস্থাপনা)

---

## প্রযুক্তিগত নোট

- **MT4 সংযোগ লাগে না** — সম্পূর্ণ অফলাইন; এটি টাইপ সংজ্ঞা পরিদর্শন করে।
- **তাৎক্ষণিক অনুসন্ধান** — দ্রুত লুকআপের জন্য ইন-মেমরি ইনডেক্স।
- **শুধু ডেভেলপমেন্ট** — প্রোডাকশন ব্যবহারের জন্য নয়।
- **Python reflection** — ইন্ট্রোস্পেকশনের জন্য protobuf `DESCRIPTOR` API ব্যবহার করে।
- **JSON এক্সপোর্ট** — বাইরের ডকুমেন্টেশন টুলের সঙ্গে সামঞ্জস্যপূর্ণ।

---

## এই টুল কখন ব্যবহার করবেন

**Inspector ব্যবহার করুন যখন:**

- MT4 gRPC API কাঠামো শিখছেন
- "field not found" ত্রুটি ডিবাগ করছেন
- উপলব্ধ protobuf টাইপ অন্বেষণ করছেন
- enum মান খুঁজছেন
- কোনো API কলের সঠিক request/response টাইপ খুঁজছেন
- কোড লেখার আগে মেসেজ কাঠামো বুঝছেন

**এগুলোর জন্য ব্যবহার করবেন না:**

- রানটাইম ডেটা পরিদর্শন (এর বদলে debugger ব্যবহার করুন)
- প্রোডাকশন কোড (এটি একটি ডেভেলপমেন্ট টুল)
- API সংযোগ পরীক্ষা (এর বদলে ডেমো সংযোগ ব্যবহার করুন)

---

## দ্রুত শুরুর ওয়ার্কফ্লো

```bash
# ১. Inspector চালু করুন
cd examples
python main.py inspect

# ২. যা উপলব্ধ তা ব্রাউজ করুন
> list

# ৩. যা দরকার তা খুঁজুন
> search Order

# ৪. একটি টাইপ পরিদর্শন করুন
> OpenedOrderInfo

# ৫. enum মান দেখুন
> enum OrderSendOperationType

# ৬. কোন টাইপে একটি ফিল্ড আছে তা খুঁজুন
> field ticket

# ৭. টাইপ অনুযায়ী ফিল্ড খুঁজুন
> findtype double

# ৮. enum ব্যবহার দেখুন
> whereenum OpenedOrderType

# ৯. বিস্তারিত পরিসংখ্যান নিন
> stats

# ১০. JSON-এ এক্সপোর্ট করুন
> export OrderSendData
```

---

## সমস্যা সমাধান

**প্রশ্ন: টাইপ পাওয়া যায়নি**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**উত্তর:** এটি MT5-ধাঁচের নাম; MT4-এ এটি নেই। সঠিক MT4 টাইপ খুঁজতে আংশিক
নামসহ `search` ব্যবহার করুন (যেমন `search Order`)।

---

**প্রশ্ন: `*Request`, `*Reply`, `*Data`, `*Info` টাইপের মধ্যে পার্থক্য কী?**

- `*Request` — একটি API method-এর ইনপুট (আপনি যা পাঠান)
- `*Reply` — পূর্ণ রেসপন্স এনভেলপ (`data` বা `error` মোড়ে)
- `*Data` — reply-এর ভিতরের পেলোড (যেমন `OrderSendData`, `AccountSummaryData`)
- `*Info` — পেলোডের ভিতরের কাঠামোবদ্ধ রেকর্ড (যেমন `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**প্রশ্ন: কোন ফিল্ড double, কোনগুলো int32?**

```
> findtype double    # দাম, ভলিউম, লাভ
> findtype int32     # টিকেট, magic নম্বর, ইনডেক্স
> findtype string    # সিম্বল, কমেন্ট
```

---

## সারাংশ

MT4 gRPC API নিয়ে কাজ করার সময় Protobuf Inspector একটি সুবিধাজনক প্রথম ধাপ। এটি ব্যবহার করুন:

1. উপলব্ধ টাইপ ও তাদের কাঠামো **আবিষ্কার** করতে
2. মেসেজ ফিল্ডের নাম ও টাইপ **শিখতে**
3. ফিল্ড-নাম ও টাইপ সমস্যা **ডিবাগ** করতে
4. enum মান ও ব্যবহার **যাচাই** করতে
5. আপনার দলের জন্য JSON ডকুমেন্টেশন **এক্সপোর্ট** করতে

**মনে রাখবেন:** কমান্ড রেফারেন্সের জন্য যেকোনো সময় `help` টাইপ করুন।

---

## পরবর্তী ধাপ

- `python main.py inspect` চালান এবং অন্বেষণ করুন।
- API ডকুমেন্টেশনের জন্য [MT4Account API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md) দেখুন।
- enum-থেকে-method ম্যাপিংয়ের জন্য [ENUMS ব্যবহার রেফারেন্স](ENUMS_USAGE_REFERENCE.md) দেখুন।
- কোডিং উদাহরণের জন্য [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) দেখুন।
