# Protobuf Inspector - انٹرایکٹو ٹائپ ایکسپلورر

> **MT4 gRPC API سے MT4 protobuf اقسام، فیلڈز، enums اور ڈیٹا ساختوں کی کھوج کے لیے انٹرایکٹو ڈویلپر یوٹیلیٹی**

---

## 🏛️ یہ ٹول کیا کرتا ہے

Protobuf Inspector ایک **انٹرایکٹو کمانڈ لائن ٹول** ہے جو MT4 gRPC API کی ساخت سمجھنے میں مدد کرتا ہے:

- اقسام، فیلڈز اور enums کی انٹرایکٹو تلاش
- protobuf پیغام کی ساختوں کا معائنہ
- فیلڈ سطح کی دریافت - معلوم کریں کہ کون سی اقسام میں مخصوص فیلڈ موجود ہے
- فیلڈ قسم کی دریافت - ڈیٹا قسم کے مطابق فیلڈز تلاش کریں (double، string، enum وغیرہ)
- enum قدروں کی کھوج - تمام ممکنہ enum قدریں دیکھیں
- enum استعمال کی ٹریکنگ - معلوم کریں کہ مخصوص enum کہاں استعمال ہوتا ہے
- فلٹرز کے ساتھ اقسام کا جائزہ
- JSON برآمد - دستاویزات کے لیے اقسام کی ساختیں برآمد کریں
- شماریات - فیلڈ اقسام، enum تعداد، جامع میٹرکس

یہ **آف لائن** ہے — یہ تیار شدہ `MetaRpcMT4` protobuf ڈسکرپٹرز پڑھتا ہے، اس لیے MT4 کنکشن درکار نہیں۔

---

## 🏁 آغاز

### Inspector چلانا

```bash
cd examples
python main.py inspect
```

آپ کو ایک انٹرایکٹو پرامپٹ نظر آئے گا:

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

## 🧰 دستیاب کمانڈز

| کمانڈ | تفصیل | مثال |
|---------|-------------|---------|
| `list` or `ls` | تمام دستیاب protobuf اقسام دکھائیں | `list` |
| `list --request` | صرف Request اقسام دکھائیں | `list --request` |
| `list --reply` | صرف Reply اقسام دکھائیں | `list --reply` |
| `<TypeName>` | مخصوص قسم کی ساخت کا معائنہ کریں | `OpenedOrderInfo` |
| `search <text>` or `find <text>` | متن پر مشتمل اقسام تلاش کریں | `search Order` |
| `field <name>` | مخصوص فیلڈ والی تمام اقسام تلاش کریں | `field ticket` |
| `findtype <type>` | مخصوص قسم کی تمام فیلڈز تلاش کریں | `findtype double` |
| `enum <name>` | تمام enum قدریں دکھائیں | `enum OrderSendOperationType` |
| `whereenum <name>` | معلوم کریں کہ enum کہاں استعمال ہوتا ہے | `whereenum OpenedOrderType` |
| `export <TypeName>` | قسم کی ساخت JSON میں برآمد کریں | `export OrderSendData` |
| `stats` | تفصیلی شماریات دکھائیں | `stats` |
| `help` or `?` | مدد کا پیغام دکھائیں | `help` |
| `exit` / `quit` / `q` | Inspector سے باہر نکلیں | `exit` |

---

## عملی مثالیں

### مثال 1: کسی قسم کی فیلڈز کا معائنہ

**کمانڈ:**
```
> OpenedOrderInfo
```

**آؤٹ پٹ:**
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

### مثال 2: معلوم کریں کہ کن اقسام میں "ticket" فیلڈ ہے

**کمانڈ:**
```
> field ticket
```

**آؤٹ پٹ:**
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

### مثال 3: آرڈر آپریشن enum کی قدریں دیکھیں

MT4 مختلف سیاق و سباق کے لیے الگ الگ آرڈر آپریشن enums رکھتا ہے۔ آرڈر
**بھیجنے** کے لیے استعمال ہونے والا:

**کمانڈ:**
```
> enum OrderSendOperationType
```

**آؤٹ پٹ:**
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

**کھلے / تاریخ** آرڈرز پر واپس رپورٹ ہونے والا:

**کمانڈ:**
```
> enum OpenedOrderType
```

**آؤٹ پٹ:**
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

**نوٹ:** اسٹریمنگ ایونٹس کے اندر `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) بھی استعمال ہوتا ہے۔
[ENUMS استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md) دیکھیں۔

---

### مثال 4: "Order" سے متعلق تمام اقسام تلاش کریں

**کمانڈ:**
```
> search Order
```

**آؤٹ پٹ:**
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

### مثال 5: تمام دستیاب اقسام دکھائیں

**کمانڈ:**
```
> list
```

**آؤٹ پٹ (زمرے کے مطابق گروپ شدہ):**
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

### مثال 6: معلوم کریں کہ enum کہاں استعمال ہوتا ہے

**کمانڈ:**
```
> whereenum OpenedOrderType
```

**آؤٹ پٹ:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### مثال 7: کسی قسم کو JSON میں برآمد کریں

**کمانڈ:**
```
> export OrderSendData
```

**آؤٹ پٹ:**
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

### مثال 8: شماریات دکھائیں

**کمانڈ:**
```
> stats
```

**آؤٹ پٹ:**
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

## ℹ️ کوریج

جب آپ Inspector چلاتے ہیں تو یہ احاطہ کرتا ہے:

- **پیغام کی اقسام:** 193 (تمام MetaRpcMT4 gRPC پیغام اقسام)
- **Enums:** 18 (کل 99 enum قدریں)
- **فیلڈز:** تمام اقسام میں 816
- **فیلڈ اقسام:** 108 الگ protobuf اقسام

---

## اکثر استعمال ہونے والے Enums

| Enum نام | تفصیل | قدریں |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` کے لیے آپریشن (`OC_OP_*`) | 6 |
| `OpenedOrderType` | کھلے / تاریخ آرڈرز پر آپریشن (`OO_OP_*`، بشمول BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | اسٹریمنگ ایونٹس کے اندر آپریشن (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | مارکیٹ بند کرنا بمقابلہ پینڈنگ حذف کرنا (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` کے لیے ترتیب کا موڈ | 4 |
| `EnumOrderHistorySortType` | `orders_history` کے لیے ترتیب کا موڈ | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` کے لیے ٹائم فریم | 9 |
| `EnumAccountTradeMode` | اکاؤنٹ کی قسم: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | مارجن حساب کا موڈ | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | symbol ٹریڈ اجازت (`symbol_params_many` سے) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | اسٹریمنگ ایونٹ گروپ (OrderProfit / OrderUpdate) | 2 |

کون سا طریقہ کون سا enum استعمال کرتا ہے، اس کے لیے [ENUMS استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md) دیکھیں۔

---

## خصوصیات

| خصوصیت | تفصیل |
|---------|-------------|
| **کیس سے بے نیاز تلاش** | `search Order` = `search order` |
| **جزوی فیلڈ مماثلت** | `field profit` `profit` اور `take_profit` دونوں تلاش کرتا ہے |
| **قسم کی درجہ بندی** | `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` ٹیگز دکھاتا ہے |
| **زمرہ فلٹرنگ** | `list --request`, `list --reply` |
| **فیلڈ قسم کی تلاش** | `findtype double` تمام double فیلڈز تلاش کرتا ہے |
| **enum استعمال کی ٹریکنگ** | `whereenum <name>` دکھاتا ہے کہ enum کہاں استعمال ہوتا ہے |
| **JSON برآمد** | `export <TypeName>` ساختی JSON نکالتا ہے |
| **تفصیلی شماریات** | `stats` جامع میٹرکس دکھاتا ہے |
| **Protobuf فیلڈ نمبرز** | ہر فیلڈ کے لیے فیلڈ `#N` دکھاتا ہے |
| **ذہین خرابی کے پیغامات** | جب قسم نہ ملے تو متبادل تجویز کرتا ہے |

---

## نفاذ کی تفصیلات

Protobuf Inspector Python reflection استعمال کرتا ہے تاکہ:

1. آغاز پر تمام protobuf اقسام رجسٹر کرے
2. میموری میں انڈیکسز بنائے (فیلڈ نام → اقسام، فیلڈ قسم → فیلڈز، enum → استعمال)
3. فوری تلاش اور تلاشِ حوالہ فراہم کرے
4. مکمل میٹا ڈیٹا کے ساتھ JSON میں برآمد کرے

**ماخذ فائل:** `examples/0_common/16_protobuf_inspector.py`

**اسکین کیے گئے ماڈیولز:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (اسٹریمنگ ایونٹس)
- `mt4_term_api_connection_pb2` (کنکشن کا انتظام)

---

## تکنیکی نوٹس

- **MT4 کنکشن درکار نہیں** — مکمل طور پر آف لائن؛ یہ قسم کی تعریفوں کا معائنہ کرتا ہے۔
- **فوری تلاش** — تیز تلاش کے لیے میموری میں انڈیکسز۔
- **صرف ڈویلپمنٹ کے لیے** — پروڈکشن استعمال کے لیے نہیں۔
- **Python reflection** — اندرونی معائنے کے لیے protobuf `DESCRIPTOR` API استعمال کرتا ہے۔
- **JSON برآمد** — بیرونی دستاویزات کے ٹولز کے ساتھ ہم آہنگ۔

---

## یہ ٹول کب استعمال کریں

**Inspector اس وقت استعمال کریں جب:**

- MT4 gRPC API کی ساخت سیکھ رہے ہوں
- "field not found" خرابیوں کی ڈیبگنگ کر رہے ہوں
- دستیاب protobuf اقسام کی کھوج کر رہے ہوں
- enum قدریں تلاش کر رہے ہوں
- کسی API کال کے لیے درست request/response اقسام تلاش کر رہے ہوں
- کوڈ لکھنے سے پہلے پیغام کی ساختیں سمجھ رہے ہوں

**ان کاموں کے لیے استعمال نہ کریں:**

- رن ٹائم ڈیٹا کا معائنہ (اس کے بجائے debugger استعمال کریں)
- پروڈکشن کوڈ (یہ ترقیاتی ٹول ہے)
- API کنیکٹیویٹی کی جانچ (اس کے بجائے ڈیمو کنکشن استعمال کریں)

---

## فوری آغاز کا ورک فلو

```bash
# 1. Inspector شروع کریں
cd examples
python main.py inspect

# 2. دستیاب مواد دیکھیں
> list

# 3. جو درکار ہو تلاش کریں
> search Order

# 4. کسی قسم کا معائنہ کریں
> OpenedOrderInfo

# 5. enum قدریں چیک کریں
> enum OrderSendOperationType

# 6. معلوم کریں کہ کون سی اقسام فیلڈ رکھتی ہیں
> field ticket

# 7. قسم کے مطابق فیلڈز تلاش کریں
> findtype double

# 8. enum کا استعمال چیک کریں
> whereenum OpenedOrderType

# 9. تفصیلی شماریات حاصل کریں
> stats

# 10. JSON میں برآمد کریں
> export OrderSendData
```

---

## خرابیوں کا ازالہ

**سوال: قسم نہیں ملی**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**جواب:** یہ MT5 طرز کا نام ہے؛ یہ MT4 میں موجود نہیں۔ درست MT4 قسم تلاش کرنے کے لیے
جزوی نام کے ساتھ `search` استعمال کریں (مثلاً `search Order`)۔

---

**سوال: `*Request`، `*Reply`، `*Data`، `*Info` اقسام میں کیا فرق ہے؟**

- `*Request` — کسی API طریقے کا ان پٹ (جو آپ بھیجتے ہیں)
- `*Reply` — مکمل جوابی لفافہ (`data` یا `error` کو لپیٹتا ہے)
- `*Data` — reply کے اندر پے لوڈ (مثلاً `OrderSendData`, `AccountSummaryData`)
- `*Info` — پے لوڈ کے اندر ساختی ریکارڈ (مثلاً `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**سوال: کون سی فیلڈز double ہیں اور کون سی int32؟**

```
> findtype double    # قیمتیں، حجم، منافع
> findtype int32     # ٹکٹ، میجک نمبرز، انڈیکسز
> findtype string    # symbols، تبصرے
```

---

## خلاصہ

MT4 gRPC API کے ساتھ کام کرتے وقت Protobuf Inspector پہلا مفید پڑاؤ ہے۔ اسے استعمال کریں تاکہ:

1. دستیاب اقسام اور ان کی ساخت **دریافت** کریں
2. پیغام کے فیلڈ نام اور اقسام **سیکھیں**
3. فیلڈ نام اور قسم کے مسائل **ڈیبگ** کریں
4. enum قدروں اور استعمال کی **تصدیق** کریں
5. اپنی ٹیم کے لیے JSON دستاویزات **برآمد** کریں

**یاد رکھیں:** کمانڈ حوالے کے لیے کسی بھی وقت `help` ٹائپ کریں۔

---

## اگلے اقدامات

- `python main.py inspect` چلائیں اور کھوج کریں۔
- API دستاویزات کے لیے [MT4Account API حوالہ](../MT4Account/MT4Account.Master.Overview.md) دیکھیں۔
- enum سے طریقے کی میپنگ کے لیے [ENUMS استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md) دیکھیں۔
- کوڈنگ مثالوں کے لیے [یوزر کوڈ سینڈ باکس رہنما](USERCODE_SANDBOX_GUIDE.md) دیکھیں۔
