# מדריך ארגז החול לקוד משתמש

## מה זה?

זה **ארגז החול שלכם** לכתיבת קוד מסחר מותאם ל־MT4 ב־Python. הגדרת החיבור כבר בוצעה — עליכם רק להוסיף את לוגיקת המסחר!

## 🏁 התחלה מהירה

1. **כבר מחובר ב־main.py**
   - פתחו את `examples/main.py`
   - פריט **17** ("ארגז החול שלכם") מוכן לשימוש

2. **פתחו את `examples/5_usercode/17_usercode.py`**
   - כתבו את הקוד שלכם או הסירו את ההערות מהדוגמאות בתוך `run_user_code(account, service, sugar)`

3. **הריצו:**
   ```bash
   cd examples
   python main.py usercode
   ```

זהו! הקוד שלכם רץ עם חיבור MT4 חי שכבר נוצר.

## אופן השימוש

ארגז החול מעביר אליכם שלושה אובייקטים מוכנים בתוך `run_user_code(account, service, sugar)`:

- `account` - לקוח gRPC ברמה נמוכה (`MT4Account`)
- `service` - מעטפת עם טיפוסים (`MT4Service`)
- `sugar` - עזרים ברמה גבוהה (`MT4Sugar`)

### אפשרות 1: הסירו הערות מדוגמה

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

פשוט הסירו את `#` כדי להפעיל.

### אפשרות 2: כתבו קוד משלכם

```python
# =================================================================
# הקוד שלכם כאן
# =================================================================

# אסטרטגיית המסחר שלכם כאן...

# =================================================================
```

## פקודות זמינות

```bash
# מתוך תיקיית examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## מה כבר מוגדר

+ **חיבור** - טרמינל MT4 מחובר דרך gRPC
+ **הגדרות** - נטענו מ־`examples/0_common/settings.json`
+ **account** - לקוח gRPC ברמה נמוכה (`MT4Account`)
+ **service** - מעטפת עם טיפוסים (`MT4Service`)
+ **sugar** - Sugar API ברמה גבוהה (`MT4Sugar`)
+ **async/await** - כל המתודות אסינכרוניות

## 🧩 האם אפשר לערבב רמות API?

**כן!** שלושת האובייקטים מדברים עם אותו חיבור:

```python
# רמה נמוכה (gRPC protobuf ישיר)
summary = await account.account_summary()
balance_pb = summary.account_balance

# רמה בינונית (MT4Service) - אותו אובייקט protobuf, דרך המעטפת
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# רמה גבוהה (MT4Sugar) - עזרי נוחות
q = await sugar.last_quote("EURUSD")
```

- `account` - לשליטה מלאה (gRPC protobuf)
- `service` - המעטפת עם הטיפוסים מעל MT4Account
- `sugar` - לפעולות בשורה אחת הפשוטות ביותר

## עיון מהיר

### קבלת מידע על החשבון

```python
# מצב החשבון מגיע מ־account_summary() (אובייקט protobuf)
summary = await service.account_summary()
print(f"יתרה: {summary.account_balance:.2f} {summary.account_currency}")
print(f"שווי:  {summary.account_equity:.2f}")
print(f"מרג'ין פנוי: {summary.account_margin_free:.2f}")
```

### קבלת מחיר נוכחי

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### פתיחת פקודת שוק

```python
# Sugar API (lots הוא פרמטר מילת מפתח בלבד)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"הפקודה נפתחה: #{ticket}")
except Exception as e:
    print(f"הפקודה נכשלה: {e}")

# עם SL/TP בפיפים
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# גודל לוט לפי סיכון (2% עם SL של 50 פיפים)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### הצבת פקודה ממתינה

```python
# Buy Limit עם מחיר מוחלט ו־SL/TP בפיפים
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop עם מחיר מוחלט
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit עם מחירי SL/TP מוחלטים
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### רשימת פקודות פתוחות

```python
# Sugar API - מחזיר רשימת מילונים
orders = await sugar.find_orders(symbol="EURUSD")
print(f"פקודות פתוחות: {len(orders)}")
for o in orders:
    print(o)

# Service API - protobuf ברמה נמוכה
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} לוט, רווח: {o.profit:.2f}")
```

### סגירת פקודות

```python
# סגירת פקודה מסוימת (שוק) או מחיקת פקודה ממתינה
await sugar.close(ticket)

# סגירת כל הפקודות של סימבול
await sugar.close_all(symbol="EURUSD")

# סגירת כל הפקודות (כל הסימבולים)
await sugar.close_all()

# ביטול פקודות ממתינות בלבד
await sugar.cancel_pendings(symbol="EURUSD")
```

### שינוי פקודה

```python
# שינוי SL/TP לפי מחירים מוחלטים
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# שינוי SL/TP לפי פיפים ביחס לכניסה
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### חישוב גודל לוט

```python
# גודל לוט לפי סיכון
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"לוטים לסיכון של 2% עם SL של 20 פיפים: {lots:.2f}")

# ואז השתמשו בו
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ טיפול בשגיאות

PyMT4 מציגה כשלים כ**חריגות Python** (אין `returned_code` בסגנון MT5 לבדיקה חוזרת). עזרי הפקודות מחזירים את **מספר הטיקט** בהצלחה.

- `MT4Account` מעלה `ApiExceptionMT4` בשגיאות שרת, ו־`ConnectExceptionMT4`
  אם קוראים למתודה לפני החיבור.
- `MT4Sugar` מעלה תת־מחלקות של `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### תבנית מומלצת

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] הפקודה נפתחה: #{ticket}")
except OrderRejected as e:
    print(f"[X] הפקודה נדחתה: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] שגיאה: {e}")
```

## 📝 תיעוד

- [עיון ב־API של MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API ברמה נמוכה (18 מתודות ליבה)
- [סקירת MT4Service](../MT4Service/MT4Service.Overview.md) - מעטפת עם טיפוסים + עזרי מסחר
- [עיון ב־MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - Sugar API ברמה גבוהה (~60 מתודות)
- [עיון בשימוש ב־ENUMS](ENUMS_USAGE_REFERENCE.md) - כל ה־ENUM במקום אחד
- [עיון בקודי החזרה](RETURN_CODES_REFERENCE.md) - קודי שגיאה / החזרה

## 🔑 הגדרות

### settings.json

ערכו את `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### דריסת משתני סביבה

`examples/0_common/demo_helpers.py` מאפשר לשני משתני סביבה לדרוס את
הקובץ כשהם מוגדרים (שימושי ל־CI או להחלפת שרתים בלי לערוך JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## טיפים

1. **התחילו בפשטות** - הסירו הערות מדוגמה אחת בכל פעם
2. **השתמשו ב־Sugar API** - `buy_market(..., sl_pips=, tp_pips=)` ו־`calc_lot_by_risk()` קלים יותר מקריאות ברמה נמוכה
3. **טפלו בחריגות** - עטפו קריאות מסחר ב־`try/except`
4. **בדקו בחשבון דמו** - ודאו שאתם קודם בחשבון דמו
5. **קראו את התיעוד** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) מסביר קודי שגיאה
6. **השתמשו ב־async/await** - כל המתודות אסינכרוניות
7. **type hints** - הסתמכו על ההשלמה האוטומטית של ה־IDE
8. **בדקו את הדוגמאות** - בתיקייה `examples/` יש סט מלא של דוגמאות עובדות

## טעויות נפוצות

[X] **שכחתם להשתמש ב־await**
```python
q = sugar.last_quote("EURUSD")  # אל תשכחו await!
```

[+] **השתמשו תמיד ב־await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **העברת lots כפרמטר מיקומי**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots הוא פרמטר מילת מפתח בלבד!
```

[+] **העבירו את lots כמילת מפתח**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **אי־טיפול בחריגות**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # בלי try/except!
```

[+] **טפלו תמיד בחריגות**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"הפקודה נפתחה: #{ticket}")
except Exception as e:
    print(f"שגיאה: {e}")
```

## קבלת עזרה

- **טיפוסי Protobuf**: בדקו את התיקייה `package/MetaRpcMT4/` לכל הגדרות ה־protobuf
- **קודי שגיאה**: ראו [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **דוגמאות**: בדקו את התיקייה `examples/` לקוד עובד
- **תיעוד API**: ראו את מדור עיון ה־API

## דוגמה: פונקציית ארגז חול מלאה

זה משקף את `run_user_code(account, service, sugar)` האמיתי ב־
`examples/5_usercode/17_usercode.py` — החיבור כבר בוצע עבורכם, כך שאתם
רק מוסיפים לוגיקה:

```python
async def run_user_code(account, service, sugar):
    """ארגז החול שלכם. `account`, `service`, `sugar` מחוברים ומוכנים."""

    # מצב החשבון
    try:
        summary = await service.account_summary()
        print(f"יתרה: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"שגיאת יתרה: {e}")
        return

    # גודל לוט לפי סיכון (1% עם SL של 50 פיפים)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"שגיאת גודל לוט: {e}")
        return

    # פתיחת פקודת שוק עם SL/TP בפיפים
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] הפקודה נפתחה: #{ticket} עם {lots:.2f} לוט")
    except Exception as e:
        print(f"שגיאת פקודה: {e}")
        return

    print("ביצוע האסטרטגיה הושלם!")
```

**מסחר נעים!**
