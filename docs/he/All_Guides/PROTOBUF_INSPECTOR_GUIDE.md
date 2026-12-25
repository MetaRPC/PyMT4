# Protobuf Inspector - סייר טיפוסים אינטראקטיבי

> **כלי פיתוח אינטראקטיבי לחקירת טיפוסי protobuf, שדות, enum ומבני נתונים של MT4 מתוך ה־API של gRPC של MT4**

---

## 🏛️ מה הכלי עושה

Protobuf Inspector הוא **כלי שורת פקודה אינטראקטיבי** שעוזר לכם לחקור את מבנה ה־API של gRPC של MT4:

- חיפוש אינטראקטיבי של טיפוסים, שדות ו־enum
- בדיקת מבני הודעות protobuf
- גילוי ברמת השדה - מציאת הטיפוסים שמכילים שדה מסוים
- גילוי לפי סוג שדה - מציאת שדות לפי סוג הנתונים שלהם (double, string, enum וכו')
- חקירת ערכי enum - הצגת כל ערכי ה־enum האפשריים
- מעקב אחר שימוש ב־enum - מציאת המקומות שבהם נעשה שימוש ב־enum מסוים
- עיון בטיפוסים עם מסננים
- ייצוא JSON - ייצוא מבני טיפוסים לתיעוד
- סטטיסטיקה - סוגי שדות, ספירות enum, מדדים מקיפים

הוא עובד **בלי חיבור לרשת** — הוא קורא את תיאורי ה־protobuf שנוצרו עבור `MetaRpcMT4`, ולכן אין צורך בחיבור ל־MT4.

---

## 🏁 צעדים ראשונים

### הרצת ה־Inspector

```bash
cd examples
python main.py inspect
```

תראו הנחיה אינטראקטיבית:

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

## 🧰 פקודות זמינות

| פקודה | תיאור | דוגמה |
|---------|-------------|---------|
| `list` או `ls` | הצגת כל טיפוסי ה־protobuf הזמינים | `list` |
| `list --request` | הצגת טיפוסי Request בלבד | `list --request` |
| `list --reply` | הצגת טיפוסי Reply בלבד | `list --reply` |
| `<TypeName>` | בדיקת מבנה של טיפוס מסוים | `OpenedOrderInfo` |
| `search <text>` או `find <text>` | חיפוש טיפוסים שמכילים טקסט | `search Order` |
| `field <name>` | מציאת כל הטיפוסים עם שדה מסוים | `field ticket` |
| `findtype <type>` | מציאת כל השדות מסוג מסוים | `findtype double` |
| `enum <name>` | הצגת כל ערכי ה־enum | `enum OrderSendOperationType` |
| `whereenum <name>` | מציאת המקומות שבהם נעשה שימוש ב־enum | `whereenum OpenedOrderType` |
| `export <TypeName>` | ייצוא מבנה טיפוס ל־JSON | `export OrderSendData` |
| `stats` | הצגת סטטיסטיקה מפורטת | `stats` |
| `help` או `?` | הצגת הודעת עזרה | `help` |
| `exit` / `quit` / `q` | יציאה מה־inspector | `exit` |

---

## דוגמאות מעשיות

### דוגמה 1: בדיקת שדות של טיפוס

**פקודה:**
```
> OpenedOrderInfo
```

**פלט:**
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

### דוגמה 2: מציאת הטיפוסים שיש להם את השדה "ticket"

**פקודה:**
```
> field ticket
```

**פלט:**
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

### דוגמה 3: הצגת ערכי enum של פעולת פקודה

ל־MT4 יש enum נפרדים של פעולות פקודה להקשרים שונים. זה שמשמש
ל**שליחת** פקודה:

**פקודה:**
```
> enum OrderSendOperationType
```

**פלט:**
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

זה שמוחזר בפקודות **פתוחות / היסטוריה**:

**פקודה:**
```
> enum OpenedOrderType
```

**פלט:**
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

**הערה:** יש גם `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) שמשמש בתוך אירועי
סטרימינג. ראו [עיון בשימוש ב־ENUMS](ENUMS_USAGE_REFERENCE.md).

---

### דוגמה 4: מציאת כל הטיפוסים הקשורים ל־"Order"

**פקודה:**
```
> search Order
```

**פלט:**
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

### דוגמה 5: הצגת כל הטיפוסים הזמינים

**פקודה:**
```
> list
```

**פלט (מקובץ לפי קטגוריה):**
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

### דוגמה 6: מציאת המקומות שבהם נעשה שימוש ב־enum

**פקודה:**
```
> whereenum OpenedOrderType
```

**פלט:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### דוגמה 7: ייצוא טיפוס ל־JSON

**פקודה:**
```
> export OrderSendData
```

**פלט:**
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

### דוגמה 8: הצגת סטטיסטיקה

**פקודה:**
```
> stats
```

**פלט:**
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

## ℹ️ כיסוי

כשמריצים את ה־inspector, הוא מכסה:

- **טיפוסי הודעות:** 193 (כל טיפוסי הודעות gRPC של MetaRpcMT4)
- **Enum:** 18 (99 ערכי enum בסך הכול)
- **שדות:** 816 בכל הטיפוסים
- **סוגי שדות:** 108 טיפוסי protobuf נפרדים

---

## enum בשימוש תכוף

| שם Enum | תיאור | ערכים |
|-----------|-------------|--------|
| `OrderSendOperationType` | פעולה עבור `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | פעולה בפקודות פתוחות / היסטוריה (`OO_OP_*`, כולל BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | פעולה בתוך אירועי סטרימינג (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | סגירת שוק מול מחיקת ממתינה (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | מצב מיון עבור `opened_orders` | 4 |
| `EnumOrderHistorySortType` | מצב מיון עבור `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | מסגרת זמן עבור `quote_history` | 9 |
| `EnumAccountTradeMode` | סוג חשבון: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | מצב חישוב מרווח | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | הרשאת מסחר של סימבול (מ־`symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | קבוצת אירועי סטרימינג (OrderProfit / OrderUpdate) | 2 |

ראו [עיון בשימוש ב־ENUMS](ENUMS_USAGE_REFERENCE.md) כדי לדעת איזו מתודה משתמשת באיזה enum.

---

## תכונות

| תכונה | תיאור |
|---------|-------------|
| **חיפוש שאינו תלוי ברישיות** | `search Order` = `search order` |
| **התאמת שדה חלקית** | `field profit` מוצא את `profit` ואת `take_profit` |
| **סיווג טיפוסים** | מציג תגיות `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **סינון לפי קטגוריה** | `list --request`, `list --reply` |
| **חיפוש לפי סוג שדה** | `findtype double` מוצא את כל שדות ה־double |
| **מעקב אחר שימוש ב־enum** | `whereenum <name>` מציג היכן נעשה שימוש ב־enum |
| **ייצוא JSON** | `export <TypeName>` מוציא JSON מובנה |
| **סטטיסטיקה מפורטת** | `stats` מציג מדדים מקיפים |
| **מספרי שדות protobuf** | מציג `#N` לכל שדה |
| **הודעות שגיאה חכמות** | מציע חלופות כשטיפוס לא נמצא |

---

## פרטי מימוש

Protobuf Inspector משתמש ב־reflection של Python כדי:

1. לרשום את כל טיפוסי ה־protobuf בעת ההפעלה
2. לבנות אינדקסים בזיכרון (שם שדה → טיפוסים, סוג שדה → שדות, enum → שימוש)
3. לספק חיפוש ושליפה מיידיים
4. לייצא ל־JSON עם מטא־נתונים מלאים

**קובץ מקור:** `examples/0_common/16_protobuf_inspector.py`

**מודולים שנסרקים:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (אירועי סטרימינג)
- `mt4_term_api_connection_pb2` (ניהול חיבור)

---

## הערות טכניות

- **אין צורך בחיבור MT4** — לא מקוון לחלוטין; הוא בודק הגדרות טיפוסים.
- **חיפוש מיידי** — אינדקסים בזיכרון לשליפה מהירה.
- **לפיתוח בלבד** — לא מיועד לשימוש בייצור.
- **reflection של Python** — משתמש ב־API של `DESCRIPTOR` של protobuf לבדיקה פנימית.
- **ייצוא JSON** — תואם לכלי תיעוד חיצוניים.

---

## מתי להשתמש בכלי

**השתמשו ב־inspector כאשר:**

- לומדים את מבנה ה־API של gRPC של MT4
- מנפים שגיאות "שדה לא נמצא"
- חוקרים טיפוסי protobuf זמינים
- מחפשים ערכי enum
- מוצאים את טיפוסי הבקשה/התגובה הנכונים לקריאת API
- מבינים מבני הודעות לפני כתיבת קוד

**אל תשתמשו עבור:**

- בדיקת נתוני זמן ריצה (השתמשו במנפה באגים במקום זאת)
- קוד ייצור (זה כלי פיתוח)
- בדיקת קישוריות API (השתמשו בחיבור דמו במקום זאת)

---

## תהליך התחלה מהירה

```bash
# 1. הפעילו את ה־inspector
cd examples
python main.py inspect

# 2. עברו על מה שזמין
> list

# 3. חפשו את מה שאתם צריכים
> search Order

# 4. בדקו טיפוס
> OpenedOrderInfo

# 5. בדקו ערכי enum
> enum OrderSendOperationType

# 6. מצאו אילו טיפוסים מחזיקים שדה
> field ticket

# 7. מצאו שדות לפי סוג
> findtype double

# 8. בדקו שימוש ב־enum
> whereenum OpenedOrderType

# 9. קבלו סטטיסטיקה מפורטת
> stats

# 10. ייצאו ל־JSON
> export OrderSendData
```

---

## פתרון בעיות

**ש: הטיפוס לא נמצא**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ת:** זה שם בסגנון MT5; הוא לא קיים ב־MT4. השתמשו ב־`search` עם שם
חלקי (למשל `search Order`) כדי למצוא את טיפוס ה־MT4 הנכון.

---

**ש: מה ההבדל בין הטיפוסים `*Request`, `*Reply`, `*Data`, `*Info`?**

- `*Request` — קלט למתודת API (מה שאתם שולחים)
- `*Reply` — מעטפת התגובה המלאה (עוטפת `data` או `error`)
- `*Data` — המטען בתוך תגובה (למשל `OrderSendData`, `AccountSummaryData`)
- `*Info` — רשומה מובנית בתוך מטען (למשל `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**ש: אילו שדות הם double ואילו int32?**

```
> findtype double    # מחירים, נפחים, רווחים
> findtype int32     # tickets, מספרי magic, אינדקסים
> findtype string    # סימבולים, הערות
```

---

## סיכום

Protobuf Inspector הוא תחנה ראשונה שימושית בעבודה עם ה־API של gRPC של MT4. השתמשו בו כדי:

1. **לגלות** טיפוסים זמינים ואת המבנה שלהם
2. **ללמוד** שמות וסוגי שדות של הודעות
3. **לנפות** בעיות של שמות שדות וסוגים
4. **לאמת** ערכי enum ושימוש
5. **לייצא** תיעוד JSON לצוות שלכם

**זכרו:** הקלידו `help` בכל עת לעיון בפקודות.

---

## הצעדים הבאים

- הריצו `python main.py inspect` וחקרו.
- בדקו את [עיון ב־API של MT4Account](../MT4Account/MT4Account.Master.Overview.md) לתיעוד ה־API.
- ראו [עיון בשימוש ב־ENUMS](ENUMS_USAGE_REFERENCE.md) למיפוי enum למתודות.
- ראו [מדריך ארגז החול לקוד משתמש](USERCODE_SANDBOX_GUIDE.md) לדוגמאות קוד.
