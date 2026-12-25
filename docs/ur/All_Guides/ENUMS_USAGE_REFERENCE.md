# ENUM استعمال کا حوالہ - MT4Account (Python)

> تمام MT4Account لو لیول طریقوں کے لیے ENUM موجودگی کی تلاش کی جدول۔
> نیچے ہر طریقہ، enum نام اور اقدار کی تعداد براہِ راست
> `MetaRpcMT4` protobuf تعریفات سے لی گئی ہے۔

---

## ✅ خلاصہ اعداد و شمار

| طریقہ گروپ | ENUM کے ساتھ | کل | فیصد |
|--------------|------------|-------|------------|
| **اکاؤنٹ کی معلومات** | 1 | 1 | 100% |
| **آرڈرز اور تاریخ** | 2 | 3 | 67% |
| **سمبلز اور کوٹس** | 2 | 6 | 33% |
| **ٹریڈنگ آپریشنز** | 2 | 4 | 50% |
| **اسٹریمنگ طریقے** | 2 | 4 | 50% |
| **کل** | **9** | **18** | **50%** |

> MT4 میں ایک ہی آرڈر فہرست ہے (MT5 کی طرح پوزیشنز/ڈیلز کی تقسیم نہیں) اور
> Depth-of-Market، `order_check` یا `order_calc_*` طریقے نہیں — وہ صرف MT5 کے ہیں۔

---

## 👤 1. اکاؤنٹ کی معلومات (1 طریقہ)

### 1/1 طریقے ENUM استعمال کرتے ہیں (100%)

| طریقہ | ENUM تعداد | تفصیل | ان پٹ ENUM | آؤٹ پٹ ENUM |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[ان: 0، آؤٹ: 2]**<br>کل: 2 ENUM | ایک کال میں تمام اکاؤنٹ ڈیٹا حاصل کریں (تجویز کردہ) | - | `EnumAccountTradeMode` (3 اقدار) - اکاؤنٹ کی قسم: DEMO، CONTEST، REAL<br>`EnumAccountMarginMode` (3 اقدار) - مارجن حساب کا موڈ |

---

## 📋 2. آرڈرز اور تاریخ (3 طریقے)

### 2/3 طریقے ENUM استعمال کرتے ہیں (67%)

| طریقہ | ENUM تعداد | تفصیل | ان پٹ ENUM | آؤٹ پٹ ENUM |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[ان: 1، آؤٹ: 1]**<br>کل: 2 ENUM | تمام موجودہ کھلے آرڈرز حاصل کریں (مارکیٹ + پینڈنگ) | `EnumOpenedOrderSortType` (4 اقدار) - ترتیب کا موڈ | `OpenedOrderType` (8 اقدار) - آرڈر آپریشن: BUY، SELL، BUYLIMIT، SELLLIMIT، BUYSTOP، SELLSTOP، BALANCE، CREDIT |
| **opened_orders_tickets** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | صرف ٹکٹ نمبر حاصل کریں (ہلکا پھلکا) | - | - |
| **orders_history** | **[ان: 1، آؤٹ: 1]**<br>کل: 2 ENUM | صفحہ بندی کے ساتھ تاریخی (بند) آرڈرز حاصل کریں | `EnumOrderHistorySortType` (6 اقدار) - ترتیب کا موڈ | `OpenedOrderType` (8 اقدار) - آرڈر آپریشن کی قسم |

---

## 📊 3. سمبلز اور کوٹس (6 طریقے)

### 2/6 طریقے ENUM استعمال کرتے ہیں (33%)

| طریقہ | ENUM تعداد | تفصیل | ان پٹ ENUM | آؤٹ پٹ ENUM |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | اکاؤنٹ پر دستیاب تمام سمبلز کی فہرست | - | - |
| **quote** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | ایک سمبل کا کوٹ حاصل کریں (Bid/Ask) | - | - |
| **quote_many** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | ایک ساتھ کئی سمبلز کے کوٹس حاصل کریں | - | - |
| **quote_history** | **[ان: 1، آؤٹ: 0]**<br>کل: 1 ENUM (9 اقدار) | کسی سمبل کی OHLC بار تاریخ حاصل کریں | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 اقدار) - ٹائم فریم: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[ان: 0، آؤٹ: 3]**<br>کل: 3 ENUM | متعدد سمبلز کے تفصیلی پیرامیٹرز حاصل کریں | - | **SymbolParamsManyInfo میں 3 ENUM:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 اقدار) - مارجن حساب کا موڈ<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 اقدار) - ٹریڈ کی اجازت<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 اقدار) - ایگزیکیوشن موڈ |
| **tick_value_with_size** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | ٹک ویلیو / ٹک سائز / کنٹریکٹ سائز حاصل کریں | - | - |

---

## 💰 4. ٹریڈنگ آپریشنز (4 طریقے)

### 2/4 طریقے ENUM استعمال کرتے ہیں (50%)

| طریقہ | ENUM تعداد | تفصیل | ان پٹ ENUM | آؤٹ پٹ ENUM |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[ان: 1، آؤٹ: 0]**<br>کل: 1 ENUM (6 اقدار) | مارکیٹ یا پینڈنگ آرڈر بھیجیں | `OrderSendOperationType` (6 اقدار) - آپریشن: OC_OP_BUY، OC_OP_SELL، OC_OP_BUYLIMIT، OC_OP_SELLLIMIT، OC_OP_BUYSTOP، OC_OP_SELLSTOP | - |
| **order_modify** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | موجودہ آرڈر کے SL/TP/قیمت میں ترمیم کریں | - | - |
| **order_close_delete** | **[ان: 0، آؤٹ: 1]**<br>کل: 1 ENUM (2 اقدار) | مارکیٹ آرڈر بند کریں یا پینڈنگ آرڈر حذف کریں | - | `OrderCloseDeleteMode` (2 اقدار): OCD_MARKET_ORDER، OCD_PENDING_ORDER |
| **order_close_by** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | مخالف آرڈر کے ذریعے آرڈر بند کریں | - | - |

---

## 📡 5. اسٹریمنگ طریقے (4 طریقے)

### 2/4 طریقے ENUM استعمال کرتے ہیں (50%)

| طریقہ | ENUM تعداد | تفصیل | ان پٹ ENUM | آؤٹ پٹ ENUM |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | ٹک ڈیٹا اسٹریم کریں (Bid/Ask اپ ڈیٹس) | - | - |
| **on_trade** | **[ان: 0، آؤٹ: 2]**<br>کل: 2 ENUM | ٹریڈ ایونٹس اسٹریم کریں (نئے/اپ ڈیٹ شدہ آرڈرز) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 اقدار) - ایونٹ گروپ: OrderProfit، OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 اقدار) - ایونٹ پے لوڈ میں آرڈر آپریشن |
| **on_opened_orders_tickets** | **[ان: 0، آؤٹ: 0]**<br>کل: 0 ENUM | ٹکٹ فہرست کی تبدیلیاں اسٹریم کریں | - | - |
| **on_opened_orders_profit** | **[ان: 0، آؤٹ: 2]**<br>کل: 2 ENUM | کھلے آرڈر کے P&L اپ ڈیٹس اسٹریم کریں | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 اقدار) - ایونٹ گروپ<br>`SUB_ORDER_OPERATION_TYPE` (6 اقدار) - پے لوڈ میں آرڈر آپریشن |

---

## 🗂 تمام ENUM اقسام ایک نظر میں

| ENUM | اقدار | ماڈیول | استعمال کنندہ |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (آؤٹ) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (آؤٹ) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (ان) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (ان) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders، orders_history (آؤٹ) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (آؤٹ) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (آؤٹ) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (آؤٹ) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (ان) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (آؤٹ) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (ان) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade، on_opened_orders_profit (آؤٹ) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade، on_opened_orders_profit (آؤٹ) |

---

## اہم نوٹس

### Python میں ENUM تک رسائی

Python، `mt4_term_api_*` protobuf ماڈیولز کے ذریعے ENUM تک رسائی کرتا ہے:

**درست:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM قدر استعمال کرنا
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**غلط:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### خصوصی صورتیں

**1. آرڈر آپریشن enum تین اقسام میں آتے ہیں۔**
`OrderSendOperationType` (`OC_OP_*`، آرڈر *بھیجنے* کے لیے)، `OpenedOrderType`
(`OO_OP_*`، کھلے/تاریخی آرڈرز پر واپس رپورٹ ہونے والی قسم) اور
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`، اسٹریمنگ ایونٹس کے اندر) ایک ہی چھ
آپریشنز بیان کرتے ہیں لیکن الگ enum اقسام ہیں — ان کے قدر ناموں کو ملا کر استعمال نہ کریں۔
`OpenedOrderType` میں دو اضافی غیر قابلِ تجارت اندراجات ہیں، `OO_OP_BALANCE` اور
`OO_OP_CREDIT`، جو بیلنس/کریڈٹ تاریخ کے ریکارڈز کے لیے استعمال ہوتے ہیں۔

**2. واپسی کے کوڈز ENUM نہیں ہیں۔**
ٹریڈ آپریشن کے واپسی/غلطی کوڈز سادہ عدد ہیں، ٹائپ شدہ enum نہیں۔ دیکھیں
[واپسی کے کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md)۔

---

## یہ بھی دیکھیں

- [MT4Account — API حوالہ](../MT4Account/MT4Account.Master.Overview.md)
- [واپسی کے کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md)
- [ابتدائی رہنمائی](GETTING_STARTED.md)
