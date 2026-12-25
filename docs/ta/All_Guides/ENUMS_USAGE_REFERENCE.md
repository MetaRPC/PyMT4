# ENUM-கள் பயன்பாட்டுக் குறிப்பு - MT4Account (Python)

> அனைத்து MT4Account கீழ்நிலை method-களுக்கும் ENUM இருப்பைக் காட்டும் தேடல் அட்டவணை.
> கீழே உள்ள ஒவ்வொரு method, enum பெயர் மற்றும் மதிப்பு எண்ணிக்கையும் நேரடியாக
> `MetaRpcMT4` protobuf வரையறைகளிலிருந்து எடுக்கப்பட்டவை.

---

## ✅ சுருக்கப் புள்ளிவிவரங்கள்

| Method குழு | ENUM-களுடன் | மொத்தம் | சதவீதம் |
|--------------|------------|-------|------------|
| **கணக்குத் தகவல்** | 1 | 1 | 100% |
| **Order-கள் மற்றும் வரலாறு** | 2 | 3 | 67% |
| **Symbol-கள் மற்றும் Quote-கள்** | 2 | 6 | 33% |
| **வர்த்தகச் செயல்பாடுகள்** | 2 | 4 | 50% |
| **Streaming Method-கள்** | 2 | 4 | 50% |
| **மொத்தம்** | **9** | **18** | **50%** |

> MT4-இல் ஒரே order பட்டியல் உள்ளது (MT5-ஐப் போல positions/deals பிரிவு இல்லை) மற்றும்
> Depth-of-Market, `order_check` அல்லது `order_calc_*` method-கள் இல்லை — அவை MT5-க்கு மட்டும்.

---

## 👤 1. கணக்குத் தகவல் (1 method)

### 1/1 method-கள் ENUM-களைப் பயன்படுத்துகின்றன (100%)

| Method | ENUM-கள் எண்ணிக்கை | விளக்கம் | உள்ளீட்டு ENUM-கள் | வெளியீட்டு ENUM-கள் |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[உள்ளீடு: 0, வெளியீடு: 2]**<br>மொத்தம்: 2 ENUM-கள் | ஒரே அழைப்பில் அனைத்துக் கணக்குத் தரவையும் பெறுங்கள் (பரிந்துரைக்கப்படுகிறது) | - | `EnumAccountTradeMode` (3 மதிப்புகள்) - கணக்கு வகை: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 மதிப்புகள்) - Margin கணக்கீட்டு முறை |

---

## 📋 2. Order-கள் மற்றும் வரலாறு (3 methods)

### 2/3 method-கள் ENUM-களைப் பயன்படுத்துகின்றன (67%)

| Method | ENUM-கள் எண்ணிக்கை | விளக்கம் | உள்ளீட்டு ENUM-கள் | வெளியீட்டு ENUM-கள் |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[உள்ளீடு: 1, வெளியீடு: 1]**<br>மொத்தம்: 2 ENUM-கள் | தற்போது திறந்துள்ள அனைத்து order-களையும் பெறுங்கள் (market + pending) | `EnumOpenedOrderSortType` (4 மதிப்புகள்) - வரிசைப்படுத்தும் முறை | `OpenedOrderType` (8 மதிப்புகள்) - Order செயல்பாடு: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | ticket எண்களை மட்டும் பெறுங்கள் (இலகுவானது) | - | - |
| **orders_history** | **[உள்ளீடு: 1, வெளியீடு: 1]**<br>மொத்தம்: 2 ENUM-கள் | பக்கமாக்கத்துடன் வரலாற்று (மூடப்பட்ட) order-களைப் பெறுங்கள் | `EnumOrderHistorySortType` (6 மதிப்புகள்) - வரிசைப்படுத்தும் முறை | `OpenedOrderType` (8 மதிப்புகள்) - Order செயல்பாட்டு வகை |

---

## 📊 3. Symbol-கள் மற்றும் Quote-கள் (6 methods)

### 2/6 method-கள் ENUM-களைப் பயன்படுத்துகின்றன (33%)

| Method | ENUM-கள் எண்ணிக்கை | விளக்கம் | உள்ளீட்டு ENUM-கள் | வெளியீட்டு ENUM-கள் |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | கணக்கில் கிடைக்கும் அனைத்து symbol-களையும் பட்டியலிடுங்கள் | - | - |
| **quote** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | ஒரு symbol-இன் quote-ஐப் பெறுங்கள் (Bid/Ask) | - | - |
| **quote_many** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | பல symbol-களுக்கான quote-களை ஒரே நேரத்தில் பெறுங்கள் | - | - |
| **quote_history** | **[உள்ளீடு: 1, வெளியீடு: 0]**<br>மொத்தம்: 1 ENUM (9 மதிப்புகள்) | ஒரு symbol-இன் OHLC bar வரலாற்றைப் பெறுங்கள் | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 மதிப்புகள்) - Timeframe: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[உள்ளீடு: 0, வெளியீடு: 3]**<br>மொத்தம்: 3 ENUM-கள் | பல symbol-களுக்கான விரிவான அளவுருக்களைப் பெறுங்கள் | - | **SymbolParamsManyInfo-இல் 3 ENUM-கள்:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 மதிப்புகள்) - Margin கணக்கீட்டு முறை<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 மதிப்புகள்) - வர்த்தக அனுமதி<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 மதிப்புகள்) - செயல்படுத்தும் முறை |
| **tick_value_with_size** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | tick value / tick size / contract size பெறுங்கள் | - | - |

---

## 💰 4. வர்த்தகச் செயல்பாடுகள் (4 methods)

### 2/4 method-கள் ENUM-களைப் பயன்படுத்துகின்றன (50%)

| Method | ENUM-கள் எண்ணிக்கை | விளக்கம் | உள்ளீட்டு ENUM-கள் | வெளியீட்டு ENUM-கள் |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[உள்ளீடு: 1, வெளியீடு: 0]**<br>மொத்தம்: 1 ENUM (6 மதிப்புகள்) | market அல்லது pending order அனுப்புங்கள் | `OrderSendOperationType` (6 மதிப்புகள்) - செயல்பாடு: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | ஏற்கனவே உள்ள order-இன் SL/TP/விலையை மாற்றுங்கள் | - | - |
| **order_close_delete** | **[உள்ளீடு: 0, வெளியீடு: 1]**<br>மொத்தம்: 1 ENUM (2 மதிப்புகள்) | market order-ஐ மூடுங்கள் அல்லது pending order-ஐ நீக்குங்கள் | - | `OrderCloseDeleteMode` (2 மதிப்புகள்): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | எதிர் order மூலம் ஒரு order-ஐ மூடுங்கள் | - | - |

---

## 📡 5. Streaming Method-கள் (4 methods)

### 2/4 method-கள் ENUM-களைப் பயன்படுத்துகின்றன (50%)

| Method | ENUM-கள் எண்ணிக்கை | விளக்கம் | உள்ளீட்டு ENUM-கள் | வெளியீட்டு ENUM-கள் |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | tick தரவை stream செய்யுங்கள் (Bid/Ask புதுப்பிப்புகள்) | - | - |
| **on_trade** | **[உள்ளீடு: 0, வெளியீடு: 2]**<br>மொத்தம்: 2 ENUM-கள் | வர்த்தக நிகழ்வுகளை stream செய்யுங்கள் (புதிய/புதுப்பிக்கப்பட்ட order-கள்) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 மதிப்புகள்) - நிகழ்வுக் குழு: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 மதிப்புகள்) - நிகழ்வு payload-இல் உள்ள order செயல்பாடு |
| **on_opened_orders_tickets** | **[உள்ளீடு: 0, வெளியீடு: 0]**<br>மொத்தம்: 0 ENUM-கள் | ticket பட்டியல் மாற்றங்களை stream செய்யுங்கள் | - | - |
| **on_opened_orders_profit** | **[உள்ளீடு: 0, வெளியீடு: 2]**<br>மொத்தம்: 2 ENUM-கள் | திறந்த order P&L புதுப்பிப்புகளை stream செய்யுங்கள் | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 மதிப்புகள்) - நிகழ்வுக் குழு<br>`SUB_ORDER_OPERATION_TYPE` (6 மதிப்புகள்) - payload-இல் உள்ள order செயல்பாடு |

---

## 🗂 அனைத்து ENUM வகைகளும் ஒரே பார்வையில்

| ENUM | மதிப்புகள் | தொகுதி | பயன்படுத்துவது |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (in) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (in) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (out) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (out) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (in) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (out) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (in) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |

---

## முக்கியக் குறிப்புகள்

### Python-இல் ENUM அணுகல்

Python, ENUM-களை `mt4_term_api_*` protobuf தொகுதிகள் வழியாக அணுகும்:

**சரியானது:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ஒரு ENUM மதிப்பைப் பயன்படுத்துதல்
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**தவறானது:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### சிறப்பு நிலைகள்

**1. Order செயல்பாட்டு enum-கள் மூன்று வடிவங்களில் வருகின்றன.**
`OrderSendOperationType` (`OC_OP_*`, ஒரு order-ஐ *அனுப்ப* பயன்படும்), `OpenedOrderType`
(`OO_OP_*`, திறந்த/வரலாற்று order-களில் திருப்பி அளிக்கப்படும் வகை) மற்றும்
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, streaming நிகழ்வுகளுக்குள் பயன்படும்) ஆகியவை
அதே ஆறு செயல்பாடுகளை விவரிக்கின்றன, ஆனால் அவை தனித்தனி enum வகைகள் — அவற்றின் மதிப்புப் பெயர்களைக் கலக்காதீர்கள்.
`OpenedOrderType`-இல் வர்த்தகம் செய்ய முடியாத இரண்டு கூடுதல் பதிவுகள் உள்ளன: `OO_OP_BALANCE` மற்றும்
`OO_OP_CREDIT`; இவை balance/credit வரலாற்றுப் பதிவுகளுக்குப் பயன்படும்.

**2. திருப்பி அளிக்கப்படும் குறியீடுகள் ENUM-கள் அல்ல.**
வர்த்தகச் செயல்பாட்டு return/error குறியீடுகள் சாதாரண முழு எண்கள்; type செய்யப்பட்ட enum-கள் அல்ல.
[Return Code-கள் குறிப்பு](RETURN_CODES_REFERENCE.md) பார்க்கவும்.

---

## மேலும் பார்க்க

- [MT4Account — API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md)
- [Return Code-கள் குறிப்பு](RETURN_CODES_REFERENCE.md)
- [தொடக்க வழிகாட்டி](GETTING_STARTED.md)
