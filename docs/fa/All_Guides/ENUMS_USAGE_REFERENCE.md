# مرجع استفاده از ENUMها - MT4Account (Python)

> جدول جست‌وجوی حضور ENUM برای همهٔ متدهای سطح پایین MT4Account.
> هر متد، نام enum و تعداد مقادیر زیر مستقیماً از
> تعاریف protobuf مربوط به `MetaRpcMT4` گرفته شده است.

---

## ✅ آمار خلاصه

| گروه متد | دارای ENUM | مجموع | درصد |
|--------------|------------|-------|------------|
| **اطلاعات حساب** | 1 | 1 | 100% |
| **سفارش‌ها و تاریخچه** | 2 | 3 | 67% |
| **نمادها و قیمت‌ها** | 2 | 6 | 33% |
| **عملیات معاملاتی** | 2 | 4 | 50% |
| **متدهای جریانی** | 2 | 4 | 50% |
| **مجموع** | **9** | **18** | **50%** |

> MT4 یک فهرست سفارش واحد دارد (تقسیم موقعیت‌ها/معاملات مانند MT5 وجود ندارد) و
> متدهای عمق بازار، `order_check` یا `order_calc_*` ندارد — آن‌ها فقط مخصوص MT5 هستند.

---

## 👤 1. اطلاعات حساب (1 متد)

### 1/1 متد از ENUM استفاده می‌کند (100%)

| متد | تعداد ENUM | توضیح | ENUMهای ورودی | ENUMهای خروجی |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[ورودی: 0، خروجی: 2]**<br>مجموع: 2 ENUM | دریافت همهٔ داده‌های حساب در یک فراخوانی (توصیه‌شده) | - | `EnumAccountTradeMode` (3 مقدار) - نوع حساب: DEMO، CONTEST، REAL<br>`EnumAccountMarginMode` (3 مقدار) - حالت محاسبهٔ مارجین |

---

## 📋 2. سفارش‌ها و تاریخچه (3 متد)

### 2/3 متد از ENUM استفاده می‌کنند (67%)

| متد | تعداد ENUM | توضیح | ENUMهای ورودی | ENUMهای خروجی |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[ورودی: 1، خروجی: 1]**<br>مجموع: 2 ENUM | دریافت همهٔ سفارش‌های باز فعلی (بازار + معلق) | `EnumOpenedOrderSortType` (4 مقدار) - حالت مرتب‌سازی | `OpenedOrderType` (8 مقدار) - عملیات سفارش: BUY، SELL، BUYLIMIT، SELLLIMIT، BUYSTOP، SELLSTOP، BALANCE، CREDIT |
| **opened_orders_tickets** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | دریافت فقط شمارهٔ تیکت‌ها (سبک) | - | - |
| **orders_history** | **[ورودی: 1، خروجی: 1]**<br>مجموع: 2 ENUM | دریافت سفارش‌های تاریخی (بسته‌شده) با صفحه‌بندی | `EnumOrderHistorySortType` (6 مقدار) - حالت مرتب‌سازی | `OpenedOrderType` (8 مقدار) - نوع عملیات سفارش |

---

## 📊 3. نمادها و قیمت‌ها (6 متد)

### 2/6 متد از ENUM استفاده می‌کنند (33%)

| متد | تعداد ENUM | توضیح | ENUMهای ورودی | ENUMهای خروجی |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | فهرست همهٔ نمادهای موجود در حساب | - | - |
| **quote** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | دریافت قیمت یک نماد (Bid/Ask) | - | - |
| **quote_many** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | دریافت قیمت چند نماد به‌یک‌باره | - | - |
| **quote_history** | **[ورودی: 1، خروجی: 0]**<br>مجموع: 1 ENUM (9 مقدار) | دریافت تاریخچهٔ میله‌های OHLC برای یک نماد | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 مقدار) - بازهٔ زمانی: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[ورودی: 0، خروجی: 3]**<br>مجموع: 3 ENUM | دریافت پارامترهای تفصیلی چند نماد | - | **3 ENUM در SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 مقدار) - حالت محاسبهٔ مارجین<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 مقدار) - مجوز معامله<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 مقدار) - حالت اجرا |
| **tick_value_with_size** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | دریافت ارزش تیک / اندازهٔ تیک / اندازهٔ قرارداد | - | - |

---

## 💰 4. عملیات معاملاتی (4 متد)

### 2/4 متد از ENUM استفاده می‌کنند (50%)

| متد | تعداد ENUM | توضیح | ENUMهای ورودی | ENUMهای خروجی |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[ورودی: 1، خروجی: 0]**<br>مجموع: 1 ENUM (6 مقدار) | ارسال سفارش بازار یا معلق | `OrderSendOperationType` (6 مقدار) - عملیات: OC_OP_BUY، OC_OP_SELL، OC_OP_BUYLIMIT، OC_OP_SELLLIMIT، OC_OP_BUYSTOP، OC_OP_SELLSTOP | - |
| **order_modify** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | تغییر SL/TP/قیمت یک سفارش موجود | - | - |
| **order_close_delete** | **[ورودی: 0، خروجی: 1]**<br>مجموع: 1 ENUM (2 مقدار) | بستن سفارش بازار یا حذف سفارش معلق | - | `OrderCloseDeleteMode` (2 مقدار): OCD_MARKET_ORDER، OCD_PENDING_ORDER |
| **order_close_by** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | بستن یک سفارش با سفارش مقابل | - | - |

---

## 📡 5. متدهای جریانی (4 متد)

### 2/4 متد از ENUM استفاده می‌کنند (50%)

| متد | تعداد ENUM | توضیح | ENUMهای ورودی | ENUMهای خروجی |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | جریان دادهٔ تیک (به‌روزرسانی Bid/Ask) | - | - |
| **on_trade** | **[ورودی: 0، خروجی: 2]**<br>مجموع: 2 ENUM | جریان رویدادهای معامله (سفارش‌های جدید/به‌روزشده) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 مقدار) - گروه رویداد: OrderProfit، OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 مقدار) - عملیات سفارش در بار رویداد |
| **on_opened_orders_tickets** | **[ورودی: 0، خروجی: 0]**<br>مجموع: 0 ENUM | جریان تغییرات فهرست تیکت‌ها | - | - |
| **on_opened_orders_profit** | **[ورودی: 0، خروجی: 2]**<br>مجموع: 2 ENUM | جریان به‌روزرسانی سود و زیان سفارش‌های باز | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 مقدار) - گروه رویداد<br>`SUB_ORDER_OPERATION_TYPE` (6 مقدار) - عملیات سفارش در بار داده |

---

## 🗂 همهٔ انواع ENUM در یک نگاه

| ENUM | مقادیر | ماژول | استفاده‌شده توسط |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (خروجی) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (خروجی) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (ورودی) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (ورودی) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders، orders_history (خروجی) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (خروجی) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (خروجی) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (خروجی) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (ورودی) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (خروجی) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (ورودی) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade، on_opened_orders_profit (خروجی) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade، on_opened_orders_profit (خروجی) |

---

## نکات مهم

### دسترسی به ENUM در Python

Python از طریق ماژول‌های protobuf با پیشوند `mt4_term_api_*` به ENUMها دسترسی دارد:

**درست:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# استفاده از یک مقدار ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**نادرست:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### موارد خاص

**1. enumهای عملیات سفارش سه گونه دارند.**
`OrderSendOperationType` (`OC_OP_*`، برای *ارسال* سفارش)، `OpenedOrderType`
(`OO_OP_*`، نوعی که روی سفارش‌های باز/تاریخی گزارش می‌شود) و
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`، داخل رویدادهای جریانی) همان شش عملیات را
توصیف می‌کنند اما انواع enum متمایزی هستند — نام مقادیرشان را با هم مخلوط نکنید.
`OpenedOrderType` دو ورودی غیرقابل‌معاملهٔ اضافه دارد، `OO_OP_BALANCE` و
`OO_OP_CREDIT`، که برای رکوردهای تاریخچهٔ موجودی/اعتبار به‌کار می‌روند.

**2. کدهای بازگشتی ENUM نیستند.**
کدهای بازگشت/خطای عملیات معاملاتی عدد صحیح ساده هستند، نه enumهای نوع‌دار. به
[مرجع کدهای بازگشتی](RETURN_CODES_REFERENCE.md) مراجعه کنید.

---

## همچنین ببینید

- [MT4Account — مرجع API](../MT4Account/MT4Account.Master.Overview.md)
- [مرجع کدهای بازگشتی](RETURN_CODES_REFERENCE.md)
- [راهنمای شروع](GETTING_STARTED.md)
