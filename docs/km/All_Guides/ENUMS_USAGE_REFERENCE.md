# ឯកសារយោងការប្រើ ENUM — MT4Account (Python)

> តារាងស្វែងរកវត្តមាន ENUM សម្រាប់ method កម្រិតទាបទាំងអស់របស់ MT4Account។
> method ឈ្មោះ enum និងចំនួនតម្លៃខាងក្រោម យកដោយផ្ទាល់ពី
> និយមន័យ protobuf របស់ `MetaRpcMT4`។

---

## ✅ ស្ថិតិសង្ខេប

| ក្រុម method | មាន ENUM | សរុប | ភាគរយ |
|--------------|------------|-------|------------|
| **ព័ត៌មានគណនី** | 1 | 1 | 100% |
| **Order និងប្រវត្តិ** | 2 | 3 | 67% |
| **Symbol និងតម្លៃ** | 2 | 6 | 33% |
| **ប្រតិបត្តិការជួញដូរ** | 2 | 4 | 50% |
| **Method ស្ទ្រីម** | 2 | 4 | 50% |
| **សរុប** | **9** | **18** | **50%** |

> MT4 មានបញ្ជី order តែមួយ (មិនបំបែក positions/deals ដូច MT5) ហើយ
> មិនមាន Depth-of-Market, `order_check` ឬ method `order_calc_*` — ទាំងនោះមានតែក្នុង MT5។

---

## 👤 1. ព័ត៌មានគណនី (1 method)

### 1/1 method ប្រើ ENUM (100%)

| ឈ្មោះ method | ចំនួន ENUM | ការពិពណ៌នា | ENUM ចូល | ENUM ចេញ |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[ចូល៖ 0, ចេញ៖ 2]**<br>សរុប៖ 2 ENUM | ទទួលទិន្នន័យគណនីទាំងអស់ក្នុងការហៅម្តង (ណែនាំ) | - | `EnumAccountTradeMode` (3 តម្លៃ) - ប្រភេទគណនី៖ DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 តម្លៃ) - របៀបគណនា margin |

---

## 📋 2. Order និងប្រវត្តិ (3 method)

### 2/3 method ប្រើ ENUM (67%)

| ឈ្មោះ method | ចំនួន ENUM | ការពិពណ៌នា | ENUM ចូល | ENUM ចេញ |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[ចូល៖ 1, ចេញ៖ 1]**<br>សរុប៖ 2 ENUM | ទទួល order ដែលកំពុងបើកទាំងអស់ (market + pending) | `EnumOpenedOrderSortType` (4 តម្លៃ) - របៀបតម្រៀប | `OpenedOrderType` (8 តម្លៃ) - ប្រតិបត្តិការ order៖ BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | ទទួលតែលេខ ticket (ស្រាល) | - | - |
| **orders_history** | **[ចូល៖ 1, ចេញ៖ 1]**<br>សរុប៖ 2 ENUM | ទទួល order ប្រវត្តិ (បានបិទ) ជាមួយ pagination | `EnumOrderHistorySortType` (6 តម្លៃ) - របៀបតម្រៀប | `OpenedOrderType` (8 តម្លៃ) - ប្រភេទប្រតិបត្តិការ order |

---

## 📊 3. Symbol និងតម្លៃ (6 method)

### 2/6 method ប្រើ ENUM (33%)

| ឈ្មោះ method | ចំនួន ENUM | ការពិពណ៌នា | ENUM ចូល | ENUM ចេញ |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | រាយ symbol ទាំងអស់ដែលមាននៅលើគណនី | - | - |
| **quote** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | ទទួលតម្លៃ symbol មួយ (Bid/Ask) | - | - |
| **quote_many** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | ទទួលតម្លៃ symbol ច្រើនក្នុងពេលតែមួយ | - | - |
| **quote_history** | **[ចូល៖ 1, ចេញ៖ 0]**<br>សរុប៖ 1 ENUM (9 តម្លៃ) | ទទួលប្រវត្តិ bar OHLC សម្រាប់ symbol មួយ | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 តម្លៃ) - Timeframe៖ QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[ចូល៖ 0, ចេញ៖ 3]**<br>សរុប៖ 3 ENUM | ទទួលប៉ារ៉ាម៉ែត្រលម្អិតសម្រាប់ symbol ច្រើន | - | **3 ENUM ក្នុង SymbolParamsManyInfo៖**<br>`SP_ENUM_TRADE_CALC_MODE` (3 តម្លៃ) - របៀបគណនា margin<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 តម្លៃ) - សិទ្ធិជួញដូរ<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 តម្លៃ) - របៀបប្រតិបត្តិ |
| **tick_value_with_size** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | ទទួល tick value / tick size / contract size | - | - |

---

## 💰 4. ប្រតិបត្តិការជួញដូរ (4 method)

### 2/4 method ប្រើ ENUM (50%)

| ឈ្មោះ method | ចំនួន ENUM | ការពិពណ៌នា | ENUM ចូល | ENUM ចេញ |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[ចូល៖ 1, ចេញ៖ 0]**<br>សរុប៖ 1 ENUM (6 តម្លៃ) | ផ្ញើ market order ឬ pending order | `OrderSendOperationType` (6 តម្លៃ) - ប្រតិបត្តិការ៖ OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | កែ SL/TP/តម្លៃរបស់ order ដែលមានស្រាប់ | - | - |
| **order_close_delete** | **[ចូល៖ 0, ចេញ៖ 1]**<br>សរុប៖ 1 ENUM (2 តម្លៃ) | បិទ market order ឬលុប pending order | - | `OrderCloseDeleteMode` (2 តម្លៃ)៖ OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | បិទ order ដោយ order ផ្ទុយ | - | - |

---

## 📡 5. Method ស្ទ្រីម (4 method)

### 2/4 method ប្រើ ENUM (50%)

| ឈ្មោះ method | ចំនួន ENUM | ការពិពណ៌នា | ENUM ចូល | ENUM ចេញ |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | ស្ទ្រីមទិន្នន័យ tick (ការធ្វើបច្ចុប្បន្នភាព Bid/Ask) | - | - |
| **on_trade** | **[ចូល៖ 0, ចេញ៖ 2]**<br>សរុប៖ 2 ENUM | ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ (order ថ្មី/បានធ្វើបច្ចុប្បន្នភាព) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 តម្លៃ) - ក្រុមព្រឹត្តិការណ៍៖ OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 តម្លៃ) - ប្រតិបត្តិការ order ក្នុង payload ព្រឹត្តិការណ៍ |
| **on_opened_orders_tickets** | **[ចូល៖ 0, ចេញ៖ 0]**<br>សរុប៖ 0 ENUM | ស្ទ្រីមការផ្លាស់ប្តូរបញ្ជី ticket | - | - |
| **on_opened_orders_profit** | **[ចូល៖ 0, ចេញ៖ 2]**<br>សរុប៖ 2 ENUM | ស្ទ្រីមការធ្វើបច្ចុប្បន្នភាព P&L របស់ order បើក | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 តម្លៃ) - ក្រុមព្រឹត្តិការណ៍<br>`SUB_ORDER_OPERATION_TYPE` (6 តម្លៃ) - ប្រតិបត្តិការ order ក្នុង payload |

---

## 🗂 ប្រភេទ ENUM ទាំងអស់ក្នុងទិដ្ឋភាពមួយ

| ENUM | តម្លៃ | ម៉ូឌុល | ប្រើដោយ |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (ចេញ) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (ចេញ) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (ចូល) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (ចូល) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (ចេញ) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (ចេញ) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (ចេញ) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (ចេញ) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (ចូល) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (ចេញ) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (ចូល) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (ចេញ) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (ចេញ) |

---

## កំណត់សម្គាល់សំខាន់

### ការចូលប្រើ ENUM ក្នុង Python

Python ចូលប្រើ ENUM តាមម៉ូឌុល protobuf `mt4_term_api_*`៖

**ត្រឹមត្រូវ៖**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ប្រើតម្លៃ ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**មិនត្រឹមត្រូវ៖**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### ករណីពិសេស

**1. Enum ប្រតិបត្តិការ order មានបីទម្រង់។**
`OrderSendOperationType` (`OC_OP_*`, ប្រើដើម្បី *ផ្ញើ* order), `OpenedOrderType`
(`OO_OP_*`, ប្រភេទដែលរាយការណ៍ត្រឡប់លើ order បើក/ប្រវត្តិ) និង
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, ប្រើក្នុងព្រឹត្តិការណ៍ស្ទ្រីម) ពិពណ៌នា
ប្រតិបត្តិការប្រាំមួយដូចគ្នា ប៉ុន្តែជាប្រភេទ enum ផ្សេងគ្នា — កុំលាយឈ្មោះតម្លៃរបស់ពួកវា។
`OpenedOrderType` មានធាតុបន្ថែមពីរដែលមិនអាចជួញដូរបាន គឺ `OO_OP_BALANCE` និង
`OO_OP_CREDIT` ប្រើសម្រាប់កំណត់ត្រាប្រវត្តិ balance/credit។

**2. លេខកូដដែលត្រឡប់មក មិនមែនជា ENUM ទេ។**
លេខកូដត្រឡប់/កំហុសនៃប្រតិបត្តិការជួញដូរ គឺជាចំនួនគត់ធម្មតា មិនមែន enum មានប្រភេទទេ។ មើល
[ឯកសារយោង Return Code](RETURN_CODES_REFERENCE.md)។

---

## មើលផងដែរ

- [MT4Account — ឯកសារយោង API](../MT4Account/MT4Account.Master.Overview.md)
- [ឯកសារយោង Return Code](RETURN_CODES_REFERENCE.md)
- [ការចាប់ផ្តើម](GETTING_STARTED.md)
