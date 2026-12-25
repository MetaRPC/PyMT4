# מדריך שגיאות / קודי החזרה של MT4 - Python

## 🛡️ כיצד MT4 מדווח על שגיאות

בניגוד ל־MT5 (שמחזיר `returned_code` מספרי / `TRADE_RETCODE_*` בכל תוצאת
מסחר), **MT4 מדווח על כשלים כחריגות Python**. קריאת מסחר:

- **מצליחה** — ומחזירה את הנתונים שלה (למשל `order_send` מחזיר ticket), או
- **נכשלת** — ומעלה חריגה הנושאת שגיאה מובנית.

> ב־PyMT4 **אין** שדה `returned_code` ו**אין** קבועי `TRADE_RETCODE_*`.
> קודי השגיאה הקלאסיים של MQL4 נמצאים ב־enum `MqlErrorCode` (ראו להלן).

### דוגמה מהירה

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ הפקודה נפתחה: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error הוא אובייקט Error מובנה של protobuf
    print(f"✗ המסחר נכשל: {e.error.mql_error_description} "
          f"(קוד {e.error.mql_error_int_code})")
```

**נקודה מרכזית:** אין חריגה = העסקה עברה; חריגה מסבירה *מדוע* היא
לא עברה.

---

## מאיפה מגיעים הקודים?

קודי השגיאה הם **קודי השגיאה התקניים של MQL4**, המוגדרים ב־enum של protobuf
`MqlErrorCode` בתוך `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. הם מוחזרים על ידי
שרת המסחר ומשקפים את הקודים ש־`GetLastError()` מחזיר בתוך EA של MQL4.

---

## כיצד השגיאות מופיעות ב־API

### רמה נמוכה — `MT4Account`

`MT4Account` מעלה שני סוגי חריגות (מוגדרים ב־`MetaRpcMT4.mt4_account`):

| חריגה | מתי |
|-----------|------|
| `ConnectExceptionMT4` | מתודה נקראה לפני `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | השרת החזיר שגיאה עבור הבקשה |

`ApiExceptionMT4.error` הוא הודעת protobuf מסוג `Error` עם השדות הבאים:

| שדה | טיפוס | משמעות |
|-------|------|---------|
| `type` | `ErrorType` | קטגוריה ברמה גבוהה: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | קוד שגיאה של השער (למשל `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | הודעת שגיאה קריאה מהשער |
| `mql_error_code` | `MqlErrorCode` | שגיאת MQL4 סמלית (למשל `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | שגיאת MQL4 מספרית (למשל `134`) |
| `mql_error_description` | `string` | תיאור שגיאת ה־MQL4 |
| `stack_trace` | `string` | מעקב מחסנית בצד השרת (לאבחון) |
| `command_type_name` | `string` | איזה RPC הפיק את השגיאה |

### רמה גבוהה — `MT4Service` / `MT4Sugar`

שכבת Sugar מתרגמת שגיאות מהשרת לחריגות תחום מתוך
`app/Helper/errors.py`:

| חריגה | מועלית עבור (לפי הקשר) |
|-----------|-------------------------|
| `OrderRejected` | כשלי `order_send` / `place_order` |
| `ModifyRejected` | כשלי `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | בעיות התחברות מחדש / סשן / לחיצת יד |
| `RateLimitExceeded` | מנגנון הגבלת הקצב בצד הלקוח הופעל |
| `MT4Error` | מחלקת בסיס / כל דבר אחר |

לכל `MT4Error` יש מאפיינים אופציונליים `.code` ו־`.details`, וההודעה שלו עוטפת
את שגיאת הרמה הנמוכה המקורית.

---

## קודי שגיאה של MQL4 (`MqlErrorCode`)

### שרת המסחר וקודים נפוצים

| קוד | קבוע | משמעות |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | אין שגיאה (הצלחה) |
| **1** | `ERR_NO_RESULT` | אין שגיאה, אך התוצאה אינה ידועה |
| **2** | `ERR_COMMON_ERROR` | שגיאה כללית |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | פרמטרי מסחר לא חוקיים |
| **4** | `ERR_SERVER_BUSY` | שרת המסחר עסוק |
| **5** | `ERR_OLD_VERSION` | גרסת טרמינל ישנה |
| **6** | `ERR_NO_CONNECTION` | אין חיבור לשרת המסחר |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | אין מספיק הרשאות |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | בקשות תכופות מדי |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | פעולת מסחר תקולה |
| **64** | `ERR_ACCOUNT_DISABLED` | החשבון מושבת |
| **65** | `ERR_INVALID_ACCOUNT` | חשבון לא חוקי |
| **128** | `ERR_TRADE_TIMEOUT` | timeout במסחר |
| **129** | `ERR_INVALID_PRICE` | מחיר לא חוקי |
| **130** | `ERR_INVALID_STOPS` | סטופים לא חוקיים (SL/TP קרובים מדי למחיר) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | נפח מסחר לא חוקי |
| **132** | `ERR_MARKET_CLOSED` | השוק סגור |
| **133** | `ERR_TRADE_DISABLED` | המסחר מושבת |
| **134** | `ERR_NOT_ENOUGH_MONEY` | אין מספיק כסף |
| **135** | `ERR_PRICE_CHANGED` | המחיר השתנה |
| **136** | `ERR_OFF_QUOTES` | אין ציטוטים (אין מחירים) |
| **137** | `ERR_BROKER_BUSY` | הברוקר עסוק |
| **138** | `ERR_REQUOTE` | ציטוט מחדש |
| **139** | `ERR_ORDER_LOCKED` | הפקודה נעולה |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | מותרות רק פוזיציות לונג |
| **141** | `ERR_TOO_MANY_REQUESTS` | יותר מדי בקשות |
| **145** | `ERR_TRADE_MODIFY_DENIED` | השינוי נדחה (הפקודה קרובה מדי לשוק) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | הקשר המסחר עסוק |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | הגדרת תפוגה נדחתה על ידי הברוקר |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | יותר מדי פקודות פתוחות / פקודות ממתינות |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | גידור אסור |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | אסור לפי כלל FIFO |

> קודים **4000 ומעלה** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) הם שגיאות *זמן ריצה*
> של MQL4 ולעיתים רחוקות מופיעים במסחר דרך API. ל־enum המלא יש 112 ערכים — בדקו
> את `MqlErrorCode` ב־`mrpc_mt4_error_pb2` לרשימה המלאה.

---

## בדיקת שגיאות

### רמה נמוכה (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ פקודה #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("אין מספיק כסף — הקטינו את הנפח או הוסיפו מרג'ין")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("השוק סגור — נסו בשעות המסחר")
    else:
        print(f"המסחר נכשל: {e.error.mql_error_description} (קוד {code})")
```

### רמה גבוהה (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ פקודה #{ticket} נפתחה")
except OrderRejected as e:
    print(f"הפקודה נדחתה: {e}")      # ההודעה עוטפת את שגיאת השרת
    print(f"פרטים: {e.details}")     # מטען (סימבול, לוטים, …)
except MT4Error as e:
    print(f"שגיאת SDK: {e}")
```

---

## ניסיון חוזר בשגיאות זמניות

חלק מהקודים הם **זמניים** ובטוח לנסות שוב (רצוי עם השהיה קצרה):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1 שנ׳, 2 שנ׳, …
                continue
            raise
    raise RuntimeError(f"נכשל אחרי {max_retries} ניסיונות")
```

שגיאות **קבועות** (אין לנסות שוב): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). תקנו את הבקשה או את התנאים.

---

## שיטות עבודה מומלצות

### ✅ מומלץ

1. **עטפו קריאות מסחר ב־`try/except`** — כך MT4 מדווח על כשלים.
2. **בדקו את `e.error.mql_error_int_code`** כדי להסתעף לפי הסיבה המדויקת.
3. **השתמשו ב־enum `MqlErrorCode`** במקום במספרי קסם (`ERR_NOT_ENOUGH_MONEY`, ולא `134`).
4. **נסו שוב רק קודים זמניים** עם השהיה קצרה.

### ❌ לא מומלץ

1. **אל תבדקו שוב ושוב את `returned_code`** — ל־MT4 אין שדה כזה; ticket שמוחזר כבר משמעו הצלחה.
2. **אל תנסו שוב שגיאות קבועות** (אין מספיק כסף, סטופים לא חוקיים, השוק סגור).
3. **אל תבלעו חריגות בשקט** — רשמו ביומן את `e.error.mql_error_description`.

---

## טבלת עיון מהירה

| קטגוריה | קודים | פעולה |
|----------|-------|--------|
| **הצלחה** | 0 (`ERR_NO_ERROR`) + ticket שמוחזר | המשך |
| **זמני** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | ניסיון חוזר עם השהיה |
| **בקשה לא חוקית** | 3, 129, 130, 131 | תיקון פרמטרים |
| **הגבלות** | 132, 133, 140, 149, 150 | בדיקת תנאי המסחר |
| **מגבלות** | 134, 148 | הקטנת נפח / סגירת פקודות |
| **חשבון / הרשאות** | 7, 64, 65 | בדיקת החשבון וההרשאות |

---

## ראו גם

- [מדריך שימוש ב־ENUM](ENUMS_USAGE_REFERENCE.md) - כל ה־enum של protobuf
- [מדריך API של MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API ברמה נמוכה
- [מדריך ארגז החול לקוד משתמש](USERCODE_SANDBOX_GUIDE.md) - דפוסי טיפול בשגיאות בפועל
