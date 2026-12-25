# ENUM ব্যবহারের রেফারেন্স - MT4Account (Python)

> সব MT4Account লো-লেভেল মেথডের জন্য ENUM উপস্থিতির লুকআপ টেবিল।
> নিচের প্রতিটি মেথড, enum নাম ও মানের সংখ্যা সরাসরি
> `MetaRpcMT4` protobuf সংজ্ঞা থেকে নেওয়া।

---

## ✅ সারাংশ পরিসংখ্যান

| মেথড গ্রুপ | ENUM সহ | মোট | শতাংশ |
|--------------|------------|-------|------------|
| **অ্যাকাউন্ট তথ্য** | 1 | 1 | 100% |
| **অর্ডার ও ইতিহাস** | 2 | 3 | 67% |
| **সিম্বল ও কোট** | 2 | 6 | 33% |
| **ট্রেডিং অপারেশন** | 2 | 4 | 50% |
| **স্ট্রিমিং মেথড** | 2 | 4 | 50% |
| **মোট** | **9** | **18** | **50%** |

> MT4-এ একটিমাত্র অর্ডার তালিকা আছে (MT5-এর মতো positions/deals বিভাজন নেই) এবং
> Depth-of-Market, `order_check` বা `order_calc_*` মেথড নেই — সেগুলো শুধু MT5-এর।

---

## 👤 1. অ্যাকাউন্ট তথ্য (1 মেথড)

### 1/1 মেথড ENUM ব্যবহার করে (100%)

| মেথড | ENUM সংখ্যা | বিবরণ | ইনপুট ENUM | আউটপুট ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[ইনপুট: 0, আউটপুট: 2]**<br>মোট: 2 ENUM | এক কলে সব অ্যাকাউন্ট ডেটা নিন (প্রস্তাবিত) | - | `EnumAccountTradeMode` (3 মান) - অ্যাকাউন্টের ধরন: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 মান) - মার্জিন হিসাবের মোড |

---

## 📋 2. অর্ডার ও ইতিহাস (3 মেথড)

### 2/3 মেথড ENUM ব্যবহার করে (67%)

| মেথড | ENUM সংখ্যা | বিবরণ | ইনপুট ENUM | আউটপুট ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[ইনপুট: 1, আউটপুট: 1]**<br>মোট: 2 ENUM | বর্তমানে খোলা সব অর্ডার নিন (মার্কেট + পেন্ডিং) | `EnumOpenedOrderSortType` (4 মান) - সাজানোর মোড | `OpenedOrderType` (8 মান) - অর্ডার অপারেশন: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | শুধু টিকেট নম্বর নিন (হালকা) | - | - |
| **orders_history** | **[ইনপুট: 1, আউটপুট: 1]**<br>মোট: 2 ENUM | পেজিনেশনসহ ঐতিহাসিক (বন্ধ) অর্ডার নিন | `EnumOrderHistorySortType` (6 মান) - সাজানোর মোড | `OpenedOrderType` (8 মান) - অর্ডার অপারেশনের ধরন |

---

## 📊 3. সিম্বল ও কোট (6 মেথড)

### 2/6 মেথড ENUM ব্যবহার করে (33%)

| মেথড | ENUM সংখ্যা | বিবরণ | ইনপুট ENUM | আউটপুট ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | অ্যাকাউন্টে উপলব্ধ সব সিম্বল তালিকাভুক্ত করুন | - | - |
| **quote** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | একটি সিম্বলের কোট নিন (Bid/Ask) | - | - |
| **quote_many** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | একসঙ্গে কয়েকটি সিম্বলের কোট নিন | - | - |
| **quote_history** | **[ইনপুট: 1, আউটপুট: 0]**<br>মোট: 1 ENUM (9 মান) | একটি সিম্বলের OHLC বার ইতিহাস নিন | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 মান) - টাইমফ্রেম: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[ইনপুট: 0, আউটপুট: 3]**<br>মোট: 3 ENUM | একাধিক সিম্বলের বিস্তারিত প্যারামিটার নিন | - | **SymbolParamsManyInfo-এ 3 ENUM:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 মান) - মার্জিন হিসাবের মোড<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 মান) - ট্রেড অনুমতি<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 মান) - এক্সিকিউশন মোড |
| **tick_value_with_size** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | tick value / tick size / contract size নিন | - | - |

---

## 💰 4. ট্রেডিং অপারেশন (4 মেথড)

### 2/4 মেথড ENUM ব্যবহার করে (50%)

| মেথড | ENUM সংখ্যা | বিবরণ | ইনপুট ENUM | আউটপুট ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[ইনপুট: 1, আউটপুট: 0]**<br>মোট: 1 ENUM (6 মান) | মার্কেট বা পেন্ডিং অর্ডার পাঠান | `OrderSendOperationType` (6 মান) - অপারেশন: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | বিদ্যমান অর্ডারের SL/TP/দাম পরিবর্তন করুন | - | - |
| **order_close_delete** | **[ইনপুট: 0, আউটপুট: 1]**<br>মোট: 1 ENUM (2 মান) | মার্কেট অর্ডার বন্ধ করুন বা পেন্ডিং অর্ডার মুছুন | - | `OrderCloseDeleteMode` (2 মান): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | বিপরীত অর্ডার দিয়ে একটি অর্ডার বন্ধ করুন | - | - |

---

## 📡 5. স্ট্রিমিং মেথড (4 মেথড)

### 2/4 মেথড ENUM ব্যবহার করে (50%)

| মেথড | ENUM সংখ্যা | বিবরণ | ইনপুট ENUM | আউটপুট ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | টিক ডেটা স্ট্রিম করুন (Bid/Ask আপডেট) | - | - |
| **on_trade** | **[ইনপুট: 0, আউটপুট: 2]**<br>মোট: 2 ENUM | ট্রেড ইভেন্ট স্ট্রিম করুন (নতুন/আপডেট অর্ডার) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 মান) - ইভেন্ট গ্রুপ: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 মান) - ইভেন্ট পেলোডে অর্ডার অপারেশন |
| **on_opened_orders_tickets** | **[ইনপুট: 0, আউটপুট: 0]**<br>মোট: 0 ENUM | টিকেট-তালিকার পরিবর্তন স্ট্রিম করুন | - | - |
| **on_opened_orders_profit** | **[ইনপুট: 0, আউটপুট: 2]**<br>মোট: 2 ENUM | খোলা অর্ডারের P&L আপডেট স্ট্রিম করুন | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 মান) - ইভেন্ট গ্রুপ<br>`SUB_ORDER_OPERATION_TYPE` (6 মান) - পেলোডে অর্ডার অপারেশন |

---

## 🗂 এক নজরে সব ENUM টাইপ

| ENUM | মান | মডিউল | ব্যবহার করে |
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

## গুরুত্বপূর্ণ নোট

### Python-এ ENUM অ্যাক্সেস

Python `mt4_term_api_*` protobuf মডিউলের মাধ্যমে ENUM অ্যাক্সেস করে:

**সঠিক:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# একটি ENUM মান ব্যবহার
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**ভুল:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### বিশেষ ক্ষেত্র

**1. অর্ডার অপারেশন enum তিন ধরনের।**
`OrderSendOperationType` (`OC_OP_*`, অর্ডার *পাঠাতে* ব্যবহৃত), `OpenedOrderType`
(`OO_OP_*`, খোলা/ইতিহাস অর্ডারে ফেরত আসা ধরন) এবং
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, স্ট্রিমিং ইভেন্টের ভিতরে ব্যবহৃত) একই ছয়টি
অপারেশন বর্ণনা করে, কিন্তু এগুলো আলাদা enum টাইপ — এদের মানের নাম মিশিয়ে ফেলবেন না।
`OpenedOrderType`-এ আরও দুটি অ-ট্রেডযোগ্য এন্ট্রি আছে, `OO_OP_BALANCE` এবং
`OO_OP_CREDIT`, যা ব্যালেন্স/ক্রেডিট ইতিহাস রেকর্ডের জন্য ব্যবহৃত হয়।

**2. ফেরত কোড ENUM নয়।**
ট্রেড-অপারেশনের রিটার্ন/ত্রুটি কোড সাধারণ পূর্ণসংখ্যা, টাইপযুক্ত enum নয়। দেখুন
[রিটার্ন কোড রেফারেন্স](RETURN_CODES_REFERENCE.md)।

---

## আরও দেখুন

- [MT4Account — API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md)
- [রিটার্ন কোড রেফারেন্স](RETURN_CODES_REFERENCE.md)
- [শুরু করার নির্দেশিকা](GETTING_STARTED.md)
