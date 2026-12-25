# מדריך שימוש ב־ENUM — MT4Account (Python)

> טבלת חיפוש לנוכחות ENUM בכל המתודות ברמה הנמוכה של MT4Account.
> כל מתודה, שם enum ומספר הערכים להלן נלקחו ישירות
> מהגדרות ה־protobuf של `MetaRpcMT4`.

---

## ✅ סיכום סטטיסטי

| קבוצת מתודות | עם ENUM | סה״כ | אחוז |
|--------------|------------|-------|------------|
| **מידע על החשבון** | 1 | 1 | 100% |
| **פקודות והיסטוריה** | 2 | 3 | 67% |
| **סימבולים וציטוטים** | 2 | 6 | 33% |
| **פעולות מסחר** | 2 | 4 | 50% |
| **שיטות סטרימינג** | 2 | 4 | 50% |
| **סה״כ** | **9** | **18** | **50%** |

> ל־MT4 יש רשימת פקודות אחת (אין פיצול לפוזיציות/עסקאות כמו ב־MT5) ואין
> עומק שוק, `order_check` או מתודות `order_calc_*` — אלה קיימות רק ב־MT5.

---

## 👤 1. מידע על החשבון (מתודה אחת)

### 1/1 מתודות משתמשות ב־ENUM (100%)

| מתודה | מספר ENUM | תיאור | ENUM בכניסה | ENUM ביציאה |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[כניסה: 0, יציאה: 2]**<br>סה״כ: 2 ENUM | קבלת כל נתוני החשבון בקריאה אחת (מומלץ) | - | `EnumAccountTradeMode` (3 ערכים) - סוג חשבון: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 ערכים) - מצב חישוב מרג'ין |

---

## 📋 2. פקודות והיסטוריה (3 מתודות)

### 2/3 מתודות משתמשות ב־ENUM (67%)

| מתודה | מספר ENUM | תיאור | ENUM בכניסה | ENUM ביציאה |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[כניסה: 1, יציאה: 1]**<br>סה״כ: 2 ENUM | קבלת כל הפקודות הפתוחות כרגע (שוק + ממתינות) | `EnumOpenedOrderSortType` (4 ערכים) - מצב מיון | `OpenedOrderType` (8 ערכים) - פעולת פקודה: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | קבלת מספרי ticket בלבד (קריאה קלה) | - | - |
| **orders_history** | **[כניסה: 1, יציאה: 1]**<br>סה״כ: 2 ENUM | קבלת פקודות היסטוריות (סגורות) עם עימוד | `EnumOrderHistorySortType` (6 ערכים) - מצב מיון | `OpenedOrderType` (8 ערכים) - סוג פעולת פקודה |

---

## 📊 3. סימבולים וציטוטים (6 מתודות)

### 2/6 מתודות משתמשות ב־ENUM (33%)

| מתודה | מספר ENUM | תיאור | ENUM בכניסה | ENUM ביציאה |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | רשימת כל הסימבולים הזמינים בחשבון | - | - |
| **quote** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | קבלת ציטוט של סימבול יחיד (Bid/Ask) | - | - |
| **quote_many** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | קבלת ציטוטים לכמה סימבולים בבת אחת | - | - |
| **quote_history** | **[כניסה: 1, יציאה: 0]**<br>סה״כ: 1 ENUM (9 ערכים) | קבלת היסטוריית נרות OHLC לסימבול | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 ערכים) - מסגרת זמן: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[כניסה: 0, יציאה: 3]**<br>סה״כ: 3 ENUM | קבלת פרמטרים מפורטים לכמה סימבולים | - | **3 ENUM ב־SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 ערכים) - מצב חישוב מרג'ין<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 ערכים) - הרשאת מסחר<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 ערכים) - מצב ביצוע |
| **tick_value_with_size** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | קבלת ערך טיק / גודל טיק / גודל חוזה | - | - |

---

## 💰 4. פעולות מסחר (4 מתודות)

### 2/4 מתודות משתמשות ב־ENUM (50%)

| מתודה | מספר ENUM | תיאור | ENUM בכניסה | ENUM ביציאה |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[כניסה: 1, יציאה: 0]**<br>סה״כ: 1 ENUM (6 ערכים) | שליחת פקודת שוק או פקודה ממתינה | `OrderSendOperationType` (6 ערכים) - פעולה: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | שינוי SL/TP/מחיר של פקודה קיימת | - | - |
| **order_close_delete** | **[כניסה: 0, יציאה: 1]**<br>סה״כ: 1 ENUM (2 ערכים) | סגירת פקודת שוק או מחיקת פקודה ממתינה | - | `OrderCloseDeleteMode` (2 ערכים): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | סגירת פקודה באמצעות פקודה נגדית | - | - |

---

## 📡 5. שיטות סטרימינג (4 מתודות)

### 2/4 מתודות משתמשות ב־ENUM (50%)

| מתודה | מספר ENUM | תיאור | ENUM בכניסה | ENUM ביציאה |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | הזרמת נתוני טיק (עדכוני Bid/Ask) | - | - |
| **on_trade** | **[כניסה: 0, יציאה: 2]**<br>סה״כ: 2 ENUM | הזרמת אירועי מסחר (פקודות חדשות/מעודכנות) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 ערכים) - קבוצת אירועים: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 ערכים) - פעולת הפקודה במטען האירוע |
| **on_opened_orders_tickets** | **[כניסה: 0, יציאה: 0]**<br>סה״כ: 0 ENUM | הזרמת שינויים ברשימת ה־ticket | - | - |
| **on_opened_orders_profit** | **[כניסה: 0, יציאה: 2]**<br>סה״כ: 2 ENUM | הזרמת עדכוני רווח והפסד של פקודות פתוחות | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 ערכים) - קבוצת אירועים<br>`SUB_ORDER_OPERATION_TYPE` (6 ערכים) - פעולת הפקודה במטען |

---

## 🗂 כל סוגי ה־ENUM במבט אחד

| ENUM | ערכים | מודול | בשימוש על ידי |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (יציאה) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (יציאה) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (כניסה) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (כניסה) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (יציאה) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (יציאה) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (יציאה) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (יציאה) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (כניסה) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (יציאה) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (כניסה) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (יציאה) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (יציאה) |

---

## הערות חשובות

### גישה ל־ENUM ב־Python

Python ניגש ל־ENUM דרך מודולי ה־protobuf מסוג `mt4_term_api_*`:

**נכון:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# שימוש בערך ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**שגוי:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### מקרים מיוחדים

**1. מנויי פעולת הפקודה מגיעים בשלוש גרסאות.**
`OrderSendOperationType` (`OC_OP_*`, משמש ל*שליחת* פקודה), `OpenedOrderType`
(`OO_OP_*`, הסוג שמוחזר בפקודות פתוחות/היסטוריות) ו־
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`, משמש בתוך אירועי הזרמה) מתארים את
אותן שש פעולות, אך אלה סוגי enum נפרדים — אין לערבב בין שמות הערכים שלהם.
ל־`OpenedOrderType` יש שני ערכים נוספים שאינם ניתנים למסחר, `OO_OP_BALANCE` ו־
`OO_OP_CREDIT`, המשמשים לרשומות היסטוריה של יתרה/אשראי.

**2. קודי החזרה אינם ENUM.**
קודי החזרה/שגיאה של פעולות מסחר הם מספרים שלמים רגילים, ולא enum עם טיפוס. ראו את
[מדריך קודי החזרה](RETURN_CODES_REFERENCE.md).

---

## ראו גם

- [MT4Account — מדריך API](../MT4Account/MT4Account.Master.Overview.md)
- [מדריך קודי החזרה](RETURN_CODES_REFERENCE.md)
- [צעדים ראשונים](GETTING_STARTED.md)
