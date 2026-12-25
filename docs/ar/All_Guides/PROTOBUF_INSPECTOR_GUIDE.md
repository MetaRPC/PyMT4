# مستكشف Protobuf - مستكشف الأنواع التفاعلي

> **أداة مطوّر تفاعلية لاستكشاف أنواع protobuf وحقولها وقيم enum وهياكل البيانات من واجهة gRPC لـ MT4**

---

## 🏛️ ماذا تفعل هذه الأداة

مستكشف Protobuf هو **أداة سطر أوامر تفاعلية** تساعدك على استكشاف بنية واجهة gRPC لـ MT4:

- بحث تفاعلي عن الأنواع والحقول وقيم enum
- فحص هياكل رسائل protobuf
- اكتشاف على مستوى الحقل - اعثر على الأنواع التي تحتوي حقلًا معيّنًا
- اكتشاف نوع الحقل - اعثر على الحقول حسب نوع بياناتها (double وstring وenum وغيرها)
- استكشاف قيم enum - اعرض جميع قيم enum الممكنة
- تتبّع استخدام enum - اعثر على مواضع استخدام enum معيّن
- تصفّح الأنواع مع عوامل التصفية
- تصدير JSON - صدّر هياكل الأنواع للتوثيق
- إحصاءات - أنواع الحقول وعدد قيم enum ومقاييس شاملة

تعمل **دون اتصال** — تقرأ واصفات protobuf المولَّدة من `MetaRpcMT4`، لذلك لا يلزم اتصال MT4.

---

## 🏁 البدء

### تشغيل المستكشف

```bash
cd examples
python main.py inspect
```

سترى موجّهًا تفاعليًا:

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

## 🧰 الأوامر المتاحة

| الأمر | الوصف | المثال |
|---------|-------------|---------|
| `list` أو `ls` | عرض جميع أنواع protobuf المتاحة | `list` |
| `list --request` | عرض أنواع Request فقط | `list --request` |
| `list --reply` | عرض أنواع Reply فقط | `list --reply` |
| `<TypeName>` | فحص بنية نوع معيّن | `OpenedOrderInfo` |
| `search <text>` أو `find <text>` | البحث عن أنواع تحتوي نصًا | `search Order` |
| `field <name>` | العثور على جميع الأنواع التي لها حقل معيّن | `field ticket` |
| `findtype <type>` | العثور على جميع الحقول من نوع معيّن | `findtype double` |
| `enum <name>` | عرض جميع قيم enum | `enum OrderSendOperationType` |
| `whereenum <name>` | العثور على مواضع استخدام enum | `whereenum OpenedOrderType` |
| `export <TypeName>` | تصدير بنية نوع إلى JSON | `export OrderSendData` |
| `stats` | عرض إحصاءات مفصّلة | `stats` |
| `help` أو `?` | عرض رسالة المساعدة | `help` |
| `exit` / `quit` / `q` | الخروج من المستكشف | `exit` |

---

## أمثلة عملية

### المثال 1: فحص حقول نوع

**الأمر:**
```
> OpenedOrderInfo
```

**المخرجات:**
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

### المثال 2: العثور على الأنواع التي لها الحقل "ticket"

**الأمر:**
```
> field ticket
```

**المخرجات:**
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

### المثال 3: عرض قيم enum لعمليات الأوامر

لدى MT4 قيم enum مميّزة لعمليات الأوامر حسب السياق. القيمة المستخدمة
**لإرسال** أمر:

**الأمر:**
```
> enum OrderSendOperationType
```

**المخرجات:**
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

والقيمة التي تُعاد على الأوامر **المفتوحة / في السجل**:

**الأمر:**
```
> enum OpenedOrderType
```

**المخرجات:**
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

**ملاحظة:** يوجد أيضًا `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) المستخدم داخل أحداث
البث. انظر [مرجع استخدام ENUMS](ENUMS_USAGE_REFERENCE.md).

---

### المثال 4: العثور على جميع الأنواع المرتبطة بـ "Order"

**الأمر:**
```
> search Order
```

**المخرجات:**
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

### المثال 5: عرض جميع الأنواع المتاحة

**الأمر:**
```
> list
```

**المخرجات (مجمّعة حسب الفئة):**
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

### المثال 6: العثور على مواضع استخدام enum

**الأمر:**
```
> whereenum OpenedOrderType
```

**المخرجات:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### المثال 7: تصدير نوع إلى JSON

**الأمر:**
```
> export OrderSendData
```

**المخرجات:**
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

### المثال 8: عرض الإحصاءات

**الأمر:**
```
> stats
```

**المخرجات:**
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

## ℹ️ التغطية

عند تشغيل المستكشف، يغطي:

- **أنواع الرسائل:** 193 (جميع أنواع رسائل gRPC في MetaRpcMT4)
- **قيم enum:** 18 (99 قيمة enum إجمالًا)
- **الحقول:** 816 عبر جميع الأنواع
- **أنواع الحقول:** 108 أنواع protobuf مميّزة

---

## قيم enum الأكثر استخدامًا

| اسم enum | الوصف | القيم |
|-----------|-------------|--------|
| `OrderSendOperationType` | العملية لـ `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | العملية على الأوامر المفتوحة / في السجل (`OO_OP_*`، بما فيها BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | العملية داخل أحداث البث (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | إغلاق أمر سوق مقابل حذف أمر معلّق (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | وضع الفرز لـ `opened_orders` | 4 |
| `EnumOrderHistorySortType` | وضع الفرز لـ `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | الإطار الزمني لـ `quote_history` | 9 |
| `EnumAccountTradeMode` | نوع الحساب: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | وضع حساب الهامش | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | إذن تداول الرمز (من `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | مجموعة أحداث البث (OrderProfit / OrderUpdate) | 2 |

انظر [مرجع استخدام ENUMS](ENUMS_USAGE_REFERENCE.md) لمعرفة أي طريقة تستخدم أي enum.

---

## الميزات

| الميزة | الوصف |
|---------|-------------|
| **بحث غير حسّاس لحالة الأحرف** | `search Order` = `search order` |
| **مطابقة جزئية للحقول** | `field profit` يجد `profit` و`take_profit` |
| **تصنيف الأنواع** | يعرض وسوم `[Request]` و`[Reply]` و`[Data]` و`[Info]` و`[Other]` |
| **تصفية حسب الفئة** | `list --request`، `list --reply` |
| **بحث حسب نوع الحقل** | `findtype double` يجد جميع حقول double |
| **تتبّع استخدام enum** | `whereenum <name>` يعرض مواضع استخدام enum |
| **تصدير JSON** | `export <TypeName>` يُخرج JSON منظّمًا |
| **إحصاءات مفصّلة** | `stats` يعرض مقاييس شاملة |
| **أرقام حقول protobuf** | يعرض الحقل `#N` لكل حقل |
| **رسائل خطأ ذكية** | يقترح بدائل عندما لا يُعثر على نوع |

---

## تفاصيل التنفيذ

يستخدم مستكشف Protobuf الانعكاس في Python من أجل:

1. تسجيل جميع أنواع protobuf عند بدء التشغيل
2. بناء فهارس في الذاكرة (اسم الحقل ← الأنواع، نوع الحقل ← الحقول، enum ← الاستخدام)
3. توفير بحث واستعلام فوريين
4. التصدير إلى JSON مع بيانات وصفية كاملة

**ملف المصدر:** `examples/0_common/16_protobuf_inspector.py`

**الوحدات الممسوحة:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (أحداث البث)
- `mt4_term_api_connection_pb2` (إدارة الاتصال)

---

## ملاحظات تقنية

- **لا يلزم اتصال MT4** — يعمل دون اتصال بالكامل؛ يفحص تعريفات الأنواع.
- **بحث فوري** — فهارس في الذاكرة لاستعلام سريع.
- **للتطوير فقط** — غير مخصّص للاستخدام في الإنتاج.
- **انعكاس Python** — يستخدم واجهة `DESCRIPTOR` في protobuf للاستبطان.
- **تصدير JSON** — متوافق مع أدوات التوثيق الخارجية.

---

## متى تستخدم هذه الأداة

**استخدم المستكشف عند:**

- تعلّم بنية واجهة gRPC لـ MT4
- تصحيح أخطاء "الحقل غير موجود"
- استكشاف أنواع protobuf المتاحة
- البحث عن قيم enum
- العثور على أنواع الطلب/الاستجابة الصحيحة لاستدعاء API
- فهم هياكل الرسائل قبل كتابة الشيفرة

**لا تستخدمه من أجل:**

- فحص بيانات وقت التشغيل (استخدم مصحّح أخطاء بدلًا من ذلك)
- شيفرة الإنتاج (هذه أداة تطوير)
- اختبار اتصال API (استخدم اتصالًا تجريبيًا بدلًا من ذلك)

---

## سير عمل البدء السريع

```bash
# 1. ابدأ المستكشف
cd examples
python main.py inspect

# 2. تصفّح ما هو متاح
> list

# 3. ابحث عمّا تحتاجه
> search Order

# 4. افحص نوعًا
> OpenedOrderInfo

# 5. تحقّق من قيم enum
> enum OrderSendOperationType

# 6. اعثر على الأنواع التي تحمل حقلًا
> field ticket

# 7. اعثر على الحقول حسب النوع
> findtype double

# 8. تحقّق من استخدام enum
> whereenum OpenedOrderType

# 9. احصل على إحصاءات مفصّلة
> stats

# 10. صدّر إلى JSON
> export OrderSendData
```

---

## استكشاف الأخطاء

**س: النوع غير موجود**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ج:** هذا اسم بأسلوب MT5؛ وهو غير موجود في MT4. استخدم `search` مع اسم
جزئي (مثل `search Order`) للعثور على نوع MT4 الصحيح.

---

**س: ما الفرق بين أنواع `*Request` و`*Reply` و`*Data` و`*Info`؟**

- `*Request` — المدخل لطريقة API (ما ترسله)
- `*Reply` — غلاف الاستجابة الكامل (يلفّ `data` أو `error`)
- `*Data` — الحمولة داخل الرد (مثل `OrderSendData` و`AccountSummaryData`)
- `*Info` — سجل منظّم داخل الحمولة (مثل `OpenedOrderInfo` و`HistoryOrderInfo`)

---

**س: أي الحقول من نوع double وأيها من نوع int32؟**

```
> findtype double    # الأسعار والأحجام والأرباح
> findtype int32     # التذاكر وأرقام magic والفهارس
> findtype string    # الرموز والتعليقات
```

---

## الملخص

مستكشف Protobuf محطة أولى مفيدة عند العمل مع واجهة gRPC لـ MT4. استخدمه من أجل:

1. **اكتشاف** الأنواع المتاحة وبنيتها
2. **تعلّم** أسماء حقول الرسائل وأنواعها
3. **تصحيح** مشكلات أسماء الحقول وأنواعها
4. **التحقق** من قيم enum واستخدامها
5. **تصدير** توثيق JSON لفريقك

**تذكّر:** اكتب `help` في أي وقت لمرجع الأوامر.

---

## الخطوات التالية

- شغّل `python main.py inspect` واستكشف.
- راجع [مرجع API لـ MT4Account](../MT4Account/MT4Account.Master.Overview.md) لتوثيق API.
- انظر [مرجع استخدام ENUMS](ENUMS_USAGE_REFERENCE.md) لربط enum بالطرق.
- انظر [دليل الصندوق المعزول لشيفرة المستخدم](USERCODE_SANDBOX_GUIDE.md) لأمثلة البرمجة.
