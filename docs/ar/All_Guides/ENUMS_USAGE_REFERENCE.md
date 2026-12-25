# مرجع استخدام ENUM - MT4Account (Python)

> جدول بحث عن وجود ENUM لجميع طرق MT4Account منخفضة المستوى.
> كل طريقة واسم enum وعدد القيم أدناه مأخوذة مباشرة من
> تعريفات protobuf في `MetaRpcMT4`.

---

## ✅ إحصاءات موجزة

| مجموعة الطرق | مع ENUM | الإجمالي | النسبة |
|--------------|------------|-------|------------|
| **معلومات الحساب** | 1 | 1 | 100% |
| **الأوامر والسجل** | 2 | 3 | 67% |
| **الرموز والأسعار** | 2 | 6 | 33% |
| **عمليات التداول** | 2 | 4 | 50% |
| **طرق البث** | 2 | 4 | 50% |
| **الإجمالي** | **9** | **18** | **50%** |

> لدى MT4 قائمة أوامر واحدة (لا يوجد تقسيم للمراكز/الصفقات كما في MT5) ولا توجد
> طرق Depth-of-Market أو `order_check` أو `order_calc_*` — تلك خاصة بـ MT5 فقط.

---

## 👤 1. معلومات الحساب (طريقة واحدة)

### 1/1 من الطرق تستخدم ENUM (100%)

| الطريقة | عدد ENUM | الوصف | ENUM المدخلات | ENUM المخرجات |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[إدخال: 0، إخراج: 2]**<br>الإجمالي: 2 ENUM | جلب جميع بيانات الحساب في استدعاء واحد (موصى به) | - | `EnumAccountTradeMode` (3 قيم) - نوع الحساب: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 قيم) - وضع حساب الهامش |

---

## 📋 2. الأوامر والسجل (3 طرق)

### 2/3 من الطرق تستخدم ENUM (67%)

| الطريقة | عدد ENUM | الوصف | ENUM المدخلات | ENUM المخرجات |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[إدخال: 1، إخراج: 1]**<br>الإجمالي: 2 ENUM | جلب جميع الأوامر المفتوحة حاليًا (سوق + معلّقة) | `EnumOpenedOrderSortType` (4 قيم) - وضع الفرز | `OpenedOrderType` (8 قيم) - عملية الأمر: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | جلب أرقام التذاكر فقط (خفيف) | - | - |
| **orders_history** | **[إدخال: 1، إخراج: 1]**<br>الإجمالي: 2 ENUM | جلب الأوامر التاريخية (المغلقة) مع ترقيم الصفحات | `EnumOrderHistorySortType` (6 قيم) - وضع الفرز | `OpenedOrderType` (8 قيم) - نوع عملية الأمر |

---

## 📊 3. الرموز والأسعار (6 طرق)

### 2/6 من الطرق تستخدم ENUM (33%)

| الطريقة | عدد ENUM | الوصف | ENUM المدخلات | ENUM المخرجات |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | سرد جميع الرموز المتاحة على الحساب | - | - |
| **quote** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | جلب سعر رمز واحد (Bid/Ask) | - | - |
| **quote_many** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | جلب أسعار عدة رموز دفعة واحدة | - | - |
| **quote_history** | **[إدخال: 1، إخراج: 0]**<br>الإجمالي: 1 ENUM (9 قيم) | جلب سجل أعمدة OHLC لرمز | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 قيم) - الإطار الزمني: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[إدخال: 0، إخراج: 3]**<br>الإجمالي: 3 ENUM | جلب المعاملات التفصيلية لعدة رموز | - | **3 ENUM في SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 قيم) - وضع حساب الهامش<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 قيم) - إذن التداول<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 قيم) - وضع التنفيذ |
| **tick_value_with_size** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | جلب قيمة التيك / حجم التيك / حجم العقد | - | - |

---

## 💰 4. عمليات التداول (4 طرق)

### 2/4 من الطرق تستخدم ENUM (50%)

| الطريقة | عدد ENUM | الوصف | ENUM المدخلات | ENUM المخرجات |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[إدخال: 1، إخراج: 0]**<br>الإجمالي: 1 ENUM (6 قيم) | إرسال أمر سوق أو أمر معلّق | `OrderSendOperationType` (6 قيم) - العملية: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | تعديل SL/TP/سعر أمر قائم | - | - |
| **order_close_delete** | **[إدخال: 0، إخراج: 1]**<br>الإجمالي: 1 ENUM (2 قيم) | إغلاق أمر سوق أو حذف أمر معلّق | - | `OrderCloseDeleteMode` (2 قيم): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | إغلاق أمر بأمر معاكس | - | - |

---

## 📡 5. طرق البث (4 طرق)

### 2/4 من الطرق تستخدم ENUM (50%)

| الطريقة | عدد ENUM | الوصف | ENUM المدخلات | ENUM المخرجات |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | بث بيانات التيك (تحديثات Bid/Ask) | - | - |
| **on_trade** | **[إدخال: 0، إخراج: 2]**<br>الإجمالي: 2 ENUM | بث أحداث التداول (أوامر جديدة/محدَّثة) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 قيم) - مجموعة الحدث: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 قيم) - عملية الأمر في حمولة الحدث |
| **on_opened_orders_tickets** | **[إدخال: 0، إخراج: 0]**<br>الإجمالي: 0 ENUM | بث تغيّرات قائمة التذاكر | - | - |
| **on_opened_orders_profit** | **[إدخال: 0، إخراج: 2]**<br>الإجمالي: 2 ENUM | بث تحديثات الربح والخسارة للأوامر المفتوحة | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 قيم) - مجموعة الحدث<br>`SUB_ORDER_OPERATION_TYPE` (6 قيم) - عملية الأمر في الحمولة |

---

## 🗂 جميع أنواع ENUM في لمحة

| ENUM | القيم | الوحدة | تستخدمها |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (إخراج) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (إخراج) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (إدخال) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (إدخال) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (إخراج) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (إخراج) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (إخراج) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (إخراج) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (إدخال) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (إخراج) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (إدخال) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (إخراج) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (إخراج) |

---

## ملاحظات مهمة

### الوصول إلى ENUM في Python

يصل Python إلى ENUM عبر وحدات protobuf من النوع `mt4_term_api_*`:

**صحيح:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# استخدام قيمة ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**غير صحيح:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### حالات خاصة

**1. تأتي enum عمليات الأوامر بثلاث صيغ.**
`OrderSendOperationType` (`OC_OP_*`، تُستخدم لـ*إرسال* أمر)، و`OpenedOrderType`
(`OO_OP_*`، النوع المُعاد على الأوامر المفتوحة/التاريخية) و
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`، تُستخدم داخل أحداث البث) تصف
العمليات الست نفسها لكنها أنواع enum متمايزة — لا تخلط أسماء قيمها.
لدى `OpenedOrderType` إدخالان إضافيان غير قابلين للتداول، `OO_OP_BALANCE` و
`OO_OP_CREDIT`، يُستخدمان لسجلات تاريخ الرصيد/الائتمان.

**2. الرموز المُرجَعة ليست ENUM.**
رموز الإرجاع/الخطأ لعمليات التداول أعداد صحيحة عادية وليست enum مكتوبة الأنواع. انظر
[مرجع رموز الإرجاع](RETURN_CODES_REFERENCE.md).

---

## انظر أيضًا

- [MT4Account — مرجع API](../MT4Account/MT4Account.Master.Overview.md)
- [مرجع رموز الإرجاع](RETURN_CODES_REFERENCE.md)
- [دليل البداية](GETTING_STARTED.md)
