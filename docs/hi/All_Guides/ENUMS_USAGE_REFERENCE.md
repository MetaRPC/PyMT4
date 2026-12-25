# ENUM उपयोग संदर्भ - MT4Account (Python)

> सभी MT4Account लो-लेवल मेथड के लिए ENUM उपस्थिति की खोज तालिका।
> नीचे दिया हर मेथड, enum नाम और मानों की संख्या सीधे
> `MetaRpcMT4` protobuf परिभाषाओं से ली गई है।

---

## ✅ सारांश आँकड़े

| मेथड समूह | ENUM वाले | कुल | प्रतिशत |
|--------------|------------|-------|------------|
| **खाता जानकारी** | 1 | 1 | 100% |
| **ऑर्डर और इतिहास** | 2 | 3 | 67% |
| **सिंबल और कोट** | 2 | 6 | 33% |
| **ट्रेडिंग ऑपरेशन** | 2 | 4 | 50% |
| **स्ट्रीमिंग मेथड** | 2 | 4 | 50% |
| **कुल** | **9** | **18** | **50%** |

> MT4 में एक ही ऑर्डर सूची होती है (MT5 की तरह पोज़िशन/डील का विभाजन नहीं होता) और
> Depth-of-Market, `order_check` या `order_calc_*` मेथड नहीं होते — वे केवल MT5 में हैं।

---

## 👤 1. खाता जानकारी (1 मेथड)

### 1/1 मेथड ENUM इस्तेमाल करते हैं (100%)

| मेथड | ENUM संख्या | विवरण | इनपुट ENUM | आउटपुट ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[इन: 0, आउट: 2]**<br>कुल: 2 ENUM | एक कॉल में सभी खाता डेटा प्राप्त करें (अनुशंसित) | - | `EnumAccountTradeMode` (3 मान) - खाता प्रकार: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 मान) - मार्जिन गणना मोड |

---

## 📋 2. ऑर्डर और इतिहास (3 मेथड)

### 2/3 मेथड ENUM इस्तेमाल करते हैं (67%)

| मेथड | ENUM संख्या | विवरण | इनपुट ENUM | आउटपुट ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[इन: 1, आउट: 1]**<br>कुल: 2 ENUM | वर्तमान में खुले सभी ऑर्डर प्राप्त करें (मार्केट + पेंडिंग) | `EnumOpenedOrderSortType` (4 मान) - सॉर्ट मोड | `OpenedOrderType` (8 मान) - ऑर्डर ऑपरेशन: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | केवल टिकट नंबर प्राप्त करें (हल्का) | - | - |
| **orders_history** | **[इन: 1, आउट: 1]**<br>कुल: 2 ENUM | पेजिनेशन के साथ ऐतिहासिक (बंद) ऑर्डर प्राप्त करें | `EnumOrderHistorySortType` (6 मान) - सॉर्ट मोड | `OpenedOrderType` (8 मान) - ऑर्डर ऑपरेशन प्रकार |

---

## 📊 3. सिंबल और कोट (6 मेथड)

### 2/6 मेथड ENUM इस्तेमाल करते हैं (33%)

| मेथड | ENUM संख्या | विवरण | इनपुट ENUM | आउटपुट ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | खाते पर उपलब्ध सभी सिंबल सूचीबद्ध करें | - | - |
| **quote** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | एक सिंबल का कोट प्राप्त करें (Bid/Ask) | - | - |
| **quote_many** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | एक साथ कई सिंबल के कोट प्राप्त करें | - | - |
| **quote_history** | **[इन: 1, आउट: 0]**<br>कुल: 1 ENUM (9 मान) | किसी सिंबल का OHLC बार इतिहास प्राप्त करें | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 मान) - टाइमफ़्रेम: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[इन: 0, आउट: 3]**<br>कुल: 3 ENUM | कई सिंबल के विस्तृत पैरामीटर प्राप्त करें | - | **SymbolParamsManyInfo में 3 ENUM:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 मान) - मार्जिन गणना मोड<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 मान) - ट्रेड अनुमति<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 मान) - निष्पादन मोड |
| **tick_value_with_size** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | tick value / tick size / contract size प्राप्त करें | - | - |

---

## 💰 4. ट्रेडिंग ऑपरेशन (4 मेथड)

### 2/4 मेथड ENUM इस्तेमाल करते हैं (50%)

| मेथड | ENUM संख्या | विवरण | इनपुट ENUM | आउटपुट ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[इन: 1, आउट: 0]**<br>कुल: 1 ENUM (6 मान) | मार्केट या पेंडिंग ऑर्डर भेजें | `OrderSendOperationType` (6 मान) - ऑपरेशन: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | मौजूदा ऑर्डर का SL/TP/भाव संशोधित करें | - | - |
| **order_close_delete** | **[इन: 0, आउट: 1]**<br>कुल: 1 ENUM (2 मान) | मार्केट ऑर्डर बंद करें या पेंडिंग ऑर्डर हटाएँ | - | `OrderCloseDeleteMode` (2 मान): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | विपरीत ऑर्डर से ऑर्डर बंद करें | - | - |

---

## 📡 5. स्ट्रीमिंग मेथड (4 मेथड)

### 2/4 मेथड ENUM इस्तेमाल करते हैं (50%)

| मेथड | ENUM संख्या | विवरण | इनपुट ENUM | आउटपुट ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | टिक डेटा स्ट्रीम करें (Bid/Ask अपडेट) | - | - |
| **on_trade** | **[इन: 0, आउट: 2]**<br>कुल: 2 ENUM | ट्रेड इवेंट स्ट्रीम करें (नए/अपडेटेड ऑर्डर) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 मान) - इवेंट समूह: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 मान) - इवेंट पेलोड में ऑर्डर ऑपरेशन |
| **on_opened_orders_tickets** | **[इन: 0, आउट: 0]**<br>कुल: 0 ENUM | टिकट-सूची परिवर्तन स्ट्रीम करें | - | - |
| **on_opened_orders_profit** | **[इन: 0, आउट: 2]**<br>कुल: 2 ENUM | खुले ऑर्डर के P&L अपडेट स्ट्रीम करें | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 मान) - इवेंट समूह<br>`SUB_ORDER_OPERATION_TYPE` (6 मान) - पेलोड में ऑर्डर ऑपरेशन |

---

## 🗂 सभी ENUM प्रकार एक नज़र में

| ENUM | मान | मॉड्यूल | उपयोग |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (आउट) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (आउट) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (इन) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (इन) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (आउट) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (आउट) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (आउट) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (आउट) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (इन) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (आउट) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (इन) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (आउट) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (आउट) |

---

## महत्वपूर्ण नोट्स

### Python में ENUM एक्सेस

Python, `mt4_term_api_*` protobuf मॉड्यूल के ज़रिए ENUM तक पहुँचता है:

**सही:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM मान का उपयोग
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**गलत:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### विशेष मामले

**1. ऑर्डर ऑपरेशन enum तीन रूपों में आते हैं।**
`OrderSendOperationType` (`OC_OP_*`, ऑर्डर *भेजने* के लिए), `OpenedOrderType`
(`OO_OP_*`, खुले/इतिहास ऑर्डर पर वापस रिपोर्ट होने वाला प्रकार) और
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, स्ट्रीमिंग इवेंट के अंदर) एक ही छह
ऑपरेशन बताते हैं, लेकिन ये अलग-अलग enum प्रकार हैं — इनके मान नाम मिलाएँ नहीं।
`OpenedOrderType` में दो अतिरिक्त गैर-ट्रेडेबल प्रविष्टियाँ हैं, `OO_OP_BALANCE` और
`OO_OP_CREDIT`, जो बैलेंस/क्रेडिट इतिहास रिकॉर्ड के लिए उपयोग होती हैं।

**2. लौटाए गए कोड ENUM नहीं हैं।**
ट्रेड-ऑपरेशन के रिटर्न/त्रुटि कोड सादे पूर्णांक हैं, टाइप्ड enum नहीं। देखें
[रिटर्न कोड संदर्भ](RETURN_CODES_REFERENCE.md)।

---

## यह भी देखें

- [MT4Account — API संदर्भ](../MT4Account/MT4Account.Master.Overview.md)
- [रिटर्न कोड संदर्भ](RETURN_CODES_REFERENCE.md)
- [शुरुआत करें](GETTING_STARTED.md)
