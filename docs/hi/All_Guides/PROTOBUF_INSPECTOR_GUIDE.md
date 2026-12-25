# Protobuf Inspector - इंटरैक्टिव टाइप एक्सप्लोरर

> **MT4 gRPC API से MT4 protobuf प्रकार, फ़ील्ड, enum और डेटा संरचनाएँ खोजने के लिए इंटरैक्टिव डेवलपर उपयोगिता**

---

## 🏛️ यह टूल क्या करता है

Protobuf Inspector एक **इंटरैक्टिव कमांड-लाइन टूल** है जो MT4 gRPC API की संरचना खोजने में मदद करता है:

- प्रकार, फ़ील्ड और enum के लिए इंटरैक्टिव खोज
- protobuf संदेश संरचनाओं का निरीक्षण
- फ़ील्ड-स्तर खोज - पता करें कि कौन से प्रकार में कोई विशिष्ट फ़ील्ड है
- फ़ील्ड प्रकार खोज - डेटा प्रकार के अनुसार फ़ील्ड खोजें (double, string, enum, आदि)
- enum मान अन्वेषण - सभी संभावित enum मान देखें
- enum उपयोग ट्रैकिंग - पता करें कि कोई विशिष्ट enum कहाँ उपयोग होता है
- फ़िल्टर के साथ प्रकार ब्राउज़िंग
- JSON निर्यात - दस्तावेज़ीकरण के लिए प्रकार संरचनाएँ निर्यात करें
- आँकड़े - फ़ील्ड प्रकार, enum गणना, व्यापक मेट्रिक्स

यह **ऑफ़लाइन** है — यह जनरेट किए गए `MetaRpcMT4` protobuf डिस्क्रिप्टर पढ़ता है, इसलिए MT4 कनेक्शन की आवश्यकता नहीं है।

---

## 🏁 शुरुआत करें

### Inspector चलाना

```bash
cd examples
python main.py inspect
```

आपको एक इंटरैक्टिव प्रॉम्प्ट दिखेगा:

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

## 🧰 उपलब्ध कमांड

| कमांड | विवरण | उदाहरण |
|---------|-------------|---------|
| `list` या `ls` | सभी उपलब्ध protobuf प्रकार दिखाएँ | `list` |
| `list --request` | केवल Request प्रकार दिखाएँ | `list --request` |
| `list --reply` | केवल Reply प्रकार दिखाएँ | `list --reply` |
| `<TypeName>` | किसी विशिष्ट प्रकार की संरचना निरीक्षण करें | `OpenedOrderInfo` |
| `search <text>` या `find <text>` | पाठ वाले प्रकार खोजें | `search Order` |
| `field <name>` | किसी विशिष्ट फ़ील्ड वाले सभी प्रकार खोजें | `field ticket` |
| `findtype <type>` | किसी विशिष्ट प्रकार के सभी फ़ील्ड खोजें | `findtype double` |
| `enum <name>` | सभी enum मान दिखाएँ | `enum OrderSendOperationType` |
| `whereenum <name>` | पता करें कि कोई enum कहाँ उपयोग होता है | `whereenum OpenedOrderType` |
| `export <TypeName>` | प्रकार संरचना को JSON में निर्यात करें | `export OrderSendData` |
| `stats` | विस्तृत आँकड़े दिखाएँ | `stats` |
| `help` या `?` | सहायता संदेश दिखाएँ | `help` |
| `exit` / `quit` / `q` | inspector से बाहर निकलें | `exit` |

---

## व्यावहारिक उदाहरण

### उदाहरण 1: किसी प्रकार के फ़ील्ड निरीक्षण करें

**कमांड:**
```
> OpenedOrderInfo
```

**आउटपुट:**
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

### उदाहरण 2: पता करें कि किन प्रकारों में "ticket" फ़ील्ड है

**कमांड:**
```
> field ticket
```

**आउटपुट:**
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

### उदाहरण 3: ऑर्डर ऑपरेशन enum मान देखें

MT4 में अलग-अलग संदर्भों के लिए अलग ऑर्डर-ऑपरेशन enum हैं। ऑर्डर
**भेजने** के लिए उपयोग होने वाला:

**कमांड:**
```
> enum OrderSendOperationType
```

**आउटपुट:**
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

**खुले / इतिहास** ऑर्डर पर वापस रिपोर्ट होने वाला:

**कमांड:**
```
> enum OpenedOrderType
```

**आउटपुट:**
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

**नोट:** स्ट्रीमिंग इवेंट के अंदर उपयोग होने वाला `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) भी है।
[ENUMS उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md) देखें।

---

### उदाहरण 4: "Order" से संबंधित सभी प्रकार खोजें

**कमांड:**
```
> search Order
```

**आउटपुट:**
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

### उदाहरण 5: सभी उपलब्ध प्रकार दिखाएँ

**कमांड:**
```
> list
```

**आउटपुट (श्रेणी के अनुसार समूहित):**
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

### उदाहरण 6: पता करें कि कोई enum कहाँ उपयोग होता है

**कमांड:**
```
> whereenum OpenedOrderType
```

**आउटपुट:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### उदाहरण 7: किसी प्रकार को JSON में निर्यात करें

**कमांड:**
```
> export OrderSendData
```

**आउटपुट:**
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

### उदाहरण 8: आँकड़े दिखाएँ

**कमांड:**
```
> stats
```

**आउटपुट:**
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

## ℹ️ कवरेज

जब आप inspector चलाते हैं, तो यह कवर करता है:

- **संदेश प्रकार:** 193 (सभी MetaRpcMT4 gRPC संदेश प्रकार)
- **Enums:** 18 (कुल 99 enum मान)
- **फ़ील्ड:** सभी प्रकारों में 816
- **फ़ील्ड प्रकार:** 108 अलग protobuf प्रकार

---

## अक्सर उपयोग होने वाले Enums

| Enum नाम | विवरण | मान |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send` के लिए ऑपरेशन (`OC_OP_*`) | 6 |
| `OpenedOrderType` | खुले / इतिहास ऑर्डर पर ऑपरेशन (`OO_OP_*`, BALANCE/CREDIT सहित) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | स्ट्रीमिंग इवेंट के अंदर ऑपरेशन (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | मार्केट बंद करना बनाम पेंडिंग हटाना (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` के लिए सॉर्ट मोड | 4 |
| `EnumOrderHistorySortType` | `orders_history` के लिए सॉर्ट मोड | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history` के लिए टाइमफ़्रेम | 9 |
| `EnumAccountTradeMode` | खाता प्रकार: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | मार्जिन गणना मोड | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | सिंबल ट्रेड अनुमति (`symbol_params_many` से) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | स्ट्रीमिंग इवेंट समूह (OrderProfit / OrderUpdate) | 2 |

कौन सा मेथड कौन सा enum उपयोग करता है, इसके लिए [ENUMS उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md) देखें।

---

## विशेषताएँ

| विशेषता | विवरण |
|---------|-------------|
| **केस-असंवेदनशील खोज** | `search Order` = `search order` |
| **आंशिक फ़ील्ड मिलान** | `field profit`, `profit` और `take_profit` खोजता है |
| **प्रकार वर्गीकरण** | `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` टैग दिखाता है |
| **श्रेणी फ़िल्टरिंग** | `list --request`, `list --reply` |
| **फ़ील्ड प्रकार खोज** | `findtype double` सभी double फ़ील्ड खोजता है |
| **enum उपयोग ट्रैकिंग** | `whereenum <name>` दिखाता है कि कोई enum कहाँ उपयोग होता है |
| **JSON निर्यात** | `export <TypeName>` संरचित JSON आउटपुट करता है |
| **विस्तृत आँकड़े** | `stats` व्यापक मेट्रिक्स दिखाता है |
| **Protobuf फ़ील्ड नंबर** | प्रत्येक फ़ील्ड के लिए फ़ील्ड `#N` दिखाता है |
| **स्मार्ट त्रुटि संदेश** | जब कोई प्रकार नहीं मिलता तो विकल्प सुझाता है |

---

## कार्यान्वयन विवरण

Protobuf Inspector Python रिफ़्लेक्शन का उपयोग करता है ताकि:

1. स्टार्टअप पर सभी protobuf प्रकार पंजीकृत करे
2. इन-मेमोरी इंडेक्स बनाए (फ़ील्ड नाम → प्रकार, फ़ील्ड प्रकार → फ़ील्ड, enum → उपयोग)
3. तत्काल खोज और लुकअप प्रदान करे
4. पूर्ण मेटाडेटा के साथ JSON में निर्यात करे

**स्रोत फ़ाइल:** `examples/0_common/16_protobuf_inspector.py`

**स्कैन किए गए मॉड्यूल:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (स्ट्रीमिंग इवेंट)
- `mt4_term_api_connection_pb2` (कनेक्शन प्रबंधन)

---

## तकनीकी नोट्स

- **MT4 कनेक्शन आवश्यक नहीं** — पूरी तरह ऑफ़लाइन; यह प्रकार परिभाषाओं का निरीक्षण करता है।
- **तत्काल खोज** — तेज़ लुकअप के लिए इन-मेमोरी इंडेक्स।
- **केवल विकास के लिए** — प्रोडक्शन उपयोग के लिए नहीं।
- **Python रिफ़्लेक्शन** — इंट्रोस्पेक्शन के लिए protobuf `DESCRIPTOR` API उपयोग करता है।
- **JSON निर्यात** — बाहरी दस्तावेज़ीकरण टूल के साथ संगत।

---

## इस टूल का उपयोग कब करें

**Inspector का उपयोग तब करें जब:**

- MT4 gRPC API संरचना सीख रहे हों
- "फ़ील्ड नहीं मिला" त्रुटियाँ डीबग कर रहे हों
- उपलब्ध protobuf प्रकार खोज रहे हों
- enum मान देख रहे हों
- किसी API कॉल के लिए सही request/response प्रकार खोज रहे हों
- कोड लिखने से पहले संदेश संरचनाएँ समझ रहे हों

**इनके लिए उपयोग न करें:**

- रनटाइम डेटा का निरीक्षण (इसके बजाय डीबगर उपयोग करें)
- प्रोडक्शन कोड (यह एक विकास टूल है)
- API कनेक्टिविटी परीक्षण (इसके बजाय डेमो कनेक्शन उपयोग करें)

---

## त्वरित शुरुआत वर्कफ़्लो

```bash
# 1. inspector शुरू करें
cd examples
python main.py inspect

# 2. उपलब्ध चीज़ें ब्राउज़ करें
> list

# 3. जो चाहिए उसे खोजें
> search Order

# 4. किसी प्रकार का निरीक्षण करें
> OpenedOrderInfo

# 5. enum मान जाँचें
> enum OrderSendOperationType

# 6. पता करें कि कौन से प्रकार में कोई फ़ील्ड है
> field ticket

# 7. प्रकार के अनुसार फ़ील्ड खोजें
> findtype double

# 8. enum उपयोग जाँचें
> whereenum OpenedOrderType

# 9. विस्तृत आँकड़े प्राप्त करें
> stats

# 10. JSON में निर्यात करें
> export OrderSendData
```

---

## समस्या निवारण

**प्र: प्रकार नहीं मिला**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**उ:** यह MT5-शैली का नाम है; यह MT4 में मौजूद नहीं है। सही MT4 प्रकार खोजने के लिए आंशिक
नाम के साथ `search` उपयोग करें (उदा. `search Order`)।

---

**प्र: `*Request`, `*Reply`, `*Data`, `*Info` प्रकारों में क्या अंतर है?**

- `*Request` — किसी API मेथड का इनपुट (जो आप भेजते हैं)
- `*Reply` — पूरा रिस्पॉन्स एनवेलप (`data` या `error` लपेटता है)
- `*Data` — reply के अंदर पेलोड (उदा. `OrderSendData`, `AccountSummaryData`)
- `*Info` — पेलोड के अंदर संरचित रिकॉर्ड (उदा. `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**प्र: कौन से फ़ील्ड double हैं और कौन से int32?**

```
> findtype double    # भाव, वॉल्यूम, लाभ
> findtype int32     # टिकट, मैजिक नंबर, इंडेक्स
> findtype string    # सिंबल, कमेंट
```

---

## सारांश

MT4 gRPC API के साथ काम करते समय Protobuf Inspector एक उपयोगी पहला पड़ाव है। इसका उपयोग करें:

1. उपलब्ध प्रकार और उनकी संरचना **खोजने** के लिए
2. संदेश फ़ील्ड नाम और प्रकार **सीखने** के लिए
3. फ़ील्ड-नाम और प्रकार की समस्याओं को **डीबग** करने के लिए
4. enum मान और उपयोग **सत्यापित** करने के लिए
5. अपनी टीम के लिए JSON दस्तावेज़ **निर्यात** करने के लिए

**याद रखें:** कमांड संदर्भ के लिए कभी भी `help` टाइप करें।

---

## अगले कदम

- `python main.py inspect` चलाएँ और खोजें।
- API दस्तावेज़ के लिए [MT4Account API संदर्भ](../MT4Account/MT4Account.Master.Overview.md) देखें।
- enum-से-मेथड मैपिंग के लिए [ENUMS उपयोग संदर्भ](ENUMS_USAGE_REFERENCE.md) देखें।
- कोडिंग उदाहरणों के लिए [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) देखें।
