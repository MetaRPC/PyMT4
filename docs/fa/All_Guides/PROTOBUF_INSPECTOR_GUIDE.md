# بازرس Protobuf — کاوشگر تعاملی نوع‌ها

> **ابزار تعاملی توسعه‌دهنده برای کاوش نوع‌ها، فیلدها، enumها و ساختارهای داده protobuf مربوط به MT4 از API مبتنی بر gRPC**

---

## 🏛️ این ابزار چه کاری انجام می‌دهد

بازرس Protobuf یک **ابزار تعاملی خط فرمان** است که به شما کمک می‌کند ساختار API مبتنی بر gRPC مربوط به MT4 را کاوش کنید:

- جست‌وجوی تعاملی نوع‌ها، فیلدها و enumها
- بررسی ساختار پیام‌های protobuf
- کشف در سطح فیلد — یافتن نوع‌هایی که یک فیلد مشخص را دارند
- کشف نوع فیلد — یافتن فیلدها بر اساس نوع داده (double، string، enum و غیره)
- کاوش مقادیر enum — دیدن همه مقادیر ممکن یک enum
- پیگیری کاربرد enum — یافتن محل استفاده یک enum مشخص
- مرور نوع‌ها با فیلتر
- خروجی JSON — خروجی گرفتن از ساختار نوع‌ها برای مستندسازی
- آمار — نوع فیلدها، شمارش enumها، شاخص‌های جامع

این ابزار **آفلاین** است — توصیفگرهای protobuf تولیدشده `MetaRpcMT4` را می‌خواند، بنابراین نیازی به اتصال MT4 نیست.

---

## 🏁 شروع کار

### اجرای بازرس

```bash
cd examples
python main.py inspect
```

یک اعلان تعاملی خواهید دید:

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

## 🧰 فرمان‌های موجود

| فرمان | توضیح | مثال |
|---------|-------------|---------|
| `list` یا `ls` | نمایش همه نوع‌های protobuf موجود | `list` |
| `list --request` | نمایش فقط نوع‌های Request | `list --request` |
| `list --reply` | نمایش فقط نوع‌های Reply | `list --reply` |
| `<TypeName>` | بررسی ساختار یک نوع مشخص | `OpenedOrderInfo` |
| `search <text>` یا `find <text>` | جست‌وجوی نوع‌هایی که متن را دارند | `search Order` |
| `field <name>` | یافتن همه نوع‌هایی که یک فیلد مشخص دارند | `field ticket` |
| `findtype <type>` | یافتن همه فیلدهای یک نوع مشخص | `findtype double` |
| `enum <name>` | نمایش همه مقادیر enum | `enum OrderSendOperationType` |
| `whereenum <name>` | یافتن محل استفاده یک enum | `whereenum OpenedOrderType` |
| `export <TypeName>` | خروجی گرفتن از ساختار یک نوع به JSON | `export OrderSendData` |
| `stats` | نمایش آمار تفصیلی | `stats` |
| `help` یا `?` | نمایش پیام راهنما | `help` |
| `exit` / `quit` / `q` | خروج از بازرس | `exit` |

---

## مثال‌های کاربردی

### مثال ۱: بررسی فیلدهای یک نوع

**فرمان:**
```
> OpenedOrderInfo
```

**خروجی:**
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

### مثال ۲: یافتن نوع‌هایی که فیلد "ticket" را دارند

**فرمان:**
```
> field ticket
```

**خروجی:**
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

### مثال ۳: دیدن مقادیر enum عملیات سفارش

MT4 برای زمینه‌های مختلف، enumهای متمایز عملیات سفارش دارد. آنکه برای
**ارسال** سفارش استفاده می‌شود:

**فرمان:**
```
> enum OrderSendOperationType
```

**خروجی:**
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

آنکه روی سفارش‌های **باز / تاریخچه** گزارش می‌شود:

**فرمان:**
```
> enum OpenedOrderType
```

**خروجی:**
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

**توجه:** همچنین `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) داخل رویدادهای جریانی
استفاده می‌شود. به [مرجع کاربرد ENUMها](ENUMS_USAGE_REFERENCE.md) مراجعه کنید.

---

### مثال ۴: یافتن همه نوع‌های مرتبط با "Order"

**فرمان:**
```
> search Order
```

**خروجی:**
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

### مثال ۵: نمایش همه نوع‌های موجود

**فرمان:**
```
> list
```

**خروجی (گروه‌بندی‌شده بر اساس دسته):**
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

### مثال ۶: یافتن محل استفاده یک enum

**فرمان:**
```
> whereenum OpenedOrderType
```

**خروجی:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### مثال ۷: خروجی گرفتن از یک نوع به JSON

**فرمان:**
```
> export OrderSendData
```

**خروجی:**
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

### مثال ۸: نمایش آمار

**فرمان:**
```
> stats
```

**خروجی:**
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

## ℹ️ پوشش

وقتی بازرس را اجرا می‌کنید، این موارد را پوشش می‌دهد:

- **نوع‌های پیام:** ۱۹۳ (همه نوع‌های پیام gRPC مربوط به MetaRpcMT4)
- **Enumها:** ۱۸ (در مجموع ۹۹ مقدار enum)
- **فیلدها:** ۸۱۶ در همه نوع‌ها
- **نوع فیلدها:** ۱۰۸ نوع متمایز protobuf

---

## enumهای پرکاربرد

| نام Enum | توضیح | مقادیر |
|-----------|-------------|--------|
| `OrderSendOperationType` | عملیات برای `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | عملیات روی سفارش‌های باز / تاریخچه (`OO_OP_*`، شامل BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | عملیات داخل رویدادهای جریانی (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | بستن سفارش بازار در برابر حذف سفارش معلق (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | حالت مرتب‌سازی برای `opened_orders` | 4 |
| `EnumOrderHistorySortType` | حالت مرتب‌سازی برای `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | بازه زمانی برای `quote_history` | 9 |
| `EnumAccountTradeMode` | نوع حساب: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | حالت محاسبه مارجین | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | مجوز معامله نماد (از `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | گروه رویداد جریانی (OrderProfit / OrderUpdate) | 2 |

برای اینکه کدام متد از کدام enum استفاده می‌کند، به [مرجع کاربرد ENUMها](ENUMS_USAGE_REFERENCE.md) مراجعه کنید.

---

## قابلیت‌ها

| قابلیت | توضیح |
|---------|-------------|
| **جست‌وجوی بدون حساسیت به حروف** | `search Order` = `search order` |
| **تطبیق جزئی فیلد** | `field profit` فیلدهای `profit` و `take_profit` را پیدا می‌کند |
| **دسته‌بندی نوع** | برچسب‌های `[Request]`، `[Reply]`، `[Data]`، `[Info]`، `[Other]` را نشان می‌دهد |
| **فیلتر دسته** | `list --request`، `list --reply` |
| **جست‌وجوی نوع فیلد** | `findtype double` همه فیلدهای double را پیدا می‌کند |
| **پیگیری کاربرد enum** | `whereenum <name>` محل استفاده یک enum را نشان می‌دهد |
| **خروجی JSON** | `export <TypeName>` خروجی JSON ساخت‌یافته می‌دهد |
| **آمار تفصیلی** | `stats` شاخص‌های جامع را نشان می‌دهد |
| **شماره فیلدهای Protobuf** | برای هر فیلد، شماره `#N` را نشان می‌دهد |
| **پیام‌های خطای هوشمند** | وقتی نوعی پیدا نشود، جایگزین پیشنهاد می‌دهد |

---

## جزئیات پیاده‌سازی

بازرس Protobuf از بازتاب Python استفاده می‌کند تا:

1. همه نوع‌های protobuf را هنگام راه‌اندازی ثبت کند
2. نمایه‌های درون‌حافظه بسازد (نام فیلد → نوع‌ها، نوع فیلد → فیلدها، enum → کاربرد)
3. جست‌وجو و مراجعه فوری فراهم کند
4. با فراداده کامل به JSON خروجی بگیرد

**فایل منبع:** `examples/0_common/16_protobuf_inspector.py`

**ماژول‌های پویش‌شده:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (رویدادهای جریانی)
- `mt4_term_api_connection_pb2` (مدیریت اتصال)

---

## نکته‌های فنی

- **نیازی به اتصال MT4 نیست** — کاملاً آفلاین است؛ تعریف نوع‌ها را بررسی می‌کند.
- **جست‌وجوی فوری** — نمایه‌های درون‌حافظه برای مراجعه سریع.
- **فقط برای توسعه** — برای استفاده تولیدی در نظر گرفته نشده است.
- **بازتاب Python** — از API مربوط به `DESCRIPTOR` در protobuf برای درون‌نگری استفاده می‌کند.
- **خروجی JSON** — با ابزارهای مستندسازی خارجی سازگار است.

---

## چه زمانی از این ابزار استفاده کنیم

**وقتی از بازرس استفاده کنید که:**

- ساختار API مبتنی بر gRPC مربوط به MT4 را یاد می‌گیرید
- خطاهای «فیلد پیدا نشد» را اشکال‌زدایی می‌کنید
- نوع‌های protobuf موجود را کاوش می‌کنید
- مقادیر enum را جست‌وجو می‌کنید
- نوع‌های درست request/response را برای یک فراخوانی API پیدا می‌کنید
- پیش از نوشتن کد، ساختار پیام‌ها را درک می‌کنید

**برای این موارد استفاده نکنید:**

- بررسی داده‌های زمان اجرا (به‌جای آن از اشکال‌زدا استفاده کنید)
- کد تولیدی (این یک ابزار توسعه است)
- آزمایش اتصال API (به‌جای آن از اتصال دمو استفاده کنید)

---

## گردش کار شروع سریع

```bash
# ۱. بازرس را شروع کنید
cd examples
python main.py inspect

# ۲. آنچه موجود است را مرور کنید
> list

# ۳. آنچه نیاز دارید را جست‌وجو کنید
> search Order

# ۴. یک نوع را بررسی کنید
> OpenedOrderInfo

# ۵. مقادیر enum را بررسی کنید
> enum OrderSendOperationType

# ۶. نوع‌هایی که یک فیلد را دارند پیدا کنید
> field ticket

# ۷. فیلدها را بر اساس نوع پیدا کنید
> findtype double

# ۸. کاربرد enum را بررسی کنید
> whereenum OpenedOrderType

# ۹. آمار تفصیلی بگیرید
> stats

# ۱۰. به JSON خروجی بگیرید
> export OrderSendData
```

---

## عیب‌یابی

**پرسش: نوع پیدا نشد**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**پاسخ:** این یک نام به سبک MT5 است؛ در MT4 وجود ندارد. از `search` با نام
جزئی استفاده کنید (مثلاً `search Order`) تا نوع درست MT4 را پیدا کنید.

---

**پرسش: تفاوت نوع‌های `*Request`، `*Reply`، `*Data` و `*Info` چیست؟**

- `*Request` — ورودی یک متد API (آنچه می‌فرستید)
- `*Reply` — پاکت کامل پاسخ (که `data` یا `error` را می‌پیچد)
- `*Data` — محموله داخل یک reply (مثلاً `OrderSendData`، `AccountSummaryData`)
- `*Info` — یک رکورد ساخت‌یافته داخل محموله (مثلاً `OpenedOrderInfo`، `HistoryOrderInfo`)

---

**پرسش: کدام فیلدها double هستند و کدام int32؟**

```
> findtype double    # قیمت‌ها، حجم‌ها، سودها
> findtype int32     # تیکت‌ها، اعداد جادویی، نمایه‌ها
> findtype string    # نمادها، توضیحات
```

---

## جمع‌بندی

بازرس Protobuf هنگام کار با API مبتنی بر gRPC مربوط به MT4، ایستگاه اول مفیدی است. از آن برای این کارها استفاده کنید:

1. **کشف** نوع‌های موجود و ساختار آن‌ها
2. **یادگیری** نام و نوع فیلدهای پیام
3. **اشکال‌زدایی** مسائل نام فیلد و نوع
4. **راستی‌آزمایی** مقادیر enum و کاربرد آن‌ها
5. **خروجی گرفتن** از مستندات JSON برای تیم خود

**به یاد داشته باشید:** در هر زمان `help` را تایپ کنید تا مرجع فرمان‌ها را ببینید.

---

## گام‌های بعدی

- فرمان `python main.py inspect` را اجرا کنید و کاوش کنید.
- برای مستندات API، [مرجع API مربوط به MT4Account](../MT4Account/MT4Account.Master.Overview.md) را ببینید.
- برای نگاشت enum به متد، [مرجع کاربرد ENUMها](ENUMS_USAGE_REFERENCE.md) را ببینید.
- برای نمونه‌های کدنویسی، [راهنمای سندباکس کد کاربر](USERCODE_SANDBOX_GUIDE.md) را ببینید.
