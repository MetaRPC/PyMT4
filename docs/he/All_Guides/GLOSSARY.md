# מילון מונחים של PyMT4

> מונחים ומושגים ייחודיים לפרויקט. מילון זה מכסה את הארכיטקטורה של PyMT4, את הרכיבים ואת מונחי אוטומציית המסחר שמשמשים בכל בסיס הקוד.

---

## 🏗️ מונחי ארכיטקטורה

### ארכיטקטורה תלת-שכבתית

תבנית העיצוב המרכזית של PyMT4, עם שלוש רמות הפשטה:

- **שכבה 1 (MT4Account):** תקשורת gRPC ברמה נמוכה עם טרמינל MT4
- **שכבה 2 (MT4Service):** מעטפת עם טיפוסים מעל MT4Account, עם מתודות עזר נוחות למסחר
- **שכבה 3 (MT4Sugar):** API ברמה גבוהה לפעולות בשורה אחת, עם תבניות מוכנות

---

### MT4Account

**🔹 שכבה 1 - API ברמה נמוכה**

שכבת הבסיס שמספקת גישה ישירה לטרמינל MT4 דרך פרוטוקול gRPC.

**מאפיינים עיקריים:**

- קריאות gRPC גולמיות לטרמינל MT4
- עמידות חיבור מובנית עם התחברות מחדש אוטומטית (`execute_with_reconnect`)
- עבודה עם אובייקטי Request/Response של protobuf
- שליטה מלאה, מורכבות מרבית
- **18 מתודות API ליבה** (חשבון, פקודות, היסטוריה, סימבולים/ציטוטים, מסחר, streaming) וכן מתודות עזר לחיבור ולזרמים
- מחזירה אובייקטי Data של protobuf
- ניהול סשן דרך ה־GUID של סשן הטרמינל (`terminalInstanceGuid`)

**מתי להשתמש:** משתמשים מתקדמים שזקוקים לשליטה מדויקת, לאינטגרציות מותאמות או לבניית מעטפות מותאמות.

**מיקום:** `package/MetaRpcMT4/mt4_account.py` (~1200 שורות)

**תיעוד:** [עיון ב־API של MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 שכבה 2 - מעטפת עם טיפוסים**

שכבת הביניים שמספקת חתימות מתודה פשוטות יותר, בלי קוד protobuf חוזר.

**מאפיינים עיקריים:**

- עוטפת את **כל 18 הפעולות של MT4Account** אחת לאחת (אותם שמות: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- מוסיפה **מתודות עזר נוחות למסחר**: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` לברירות מחדל משותפות לפקודות
- חושפת את השכבה הגבוהה דרך המאפיין `service.sugar`
- המטרה העיקרית: שכבת ביניים ארכיטקטונית שעליה נבנית MT4Sugar

**מתי להשתמש:** בניית אסטרטגיות מותאמות שזקוקות ליותר שליטה מ־Sugar, ועם פחות קוד חוזר מאשר ב־MT4Account.

**מיקום:** `app/MT4Service.py` (~985 שורות)

**תיעוד:** [סקירת MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 שכבה 3 - API נוח**

API ברמה גבוהה לפעולות מסחר נפוצות.

**מאפיינים עיקריים:**

- תמיכה במנהל הקשר אסינכרוני (`async with MT4Sugar(service) as sugar`)
- מתודות עזר שמעדיפות פיפים (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- כניסה מאוחדת לפקודות (`place_order`) עם ברירות מחדל חכמות (`set_defaults` / `with_defaults`)
- פעולות בשורה אחת ומעקבים ברקע
- type hints בכל מקום
- **~60 מתודות ברמה גבוהה**
- **נקודת ההתחלה הטובה ביותר** לרוב השימושים

**תכונות עיקריות:**

- `buy_market(symbol, lots=...)` - שורה אחת לפתיחת פקודת שוק
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - חישוב אוטומטי של גודל לוט לפי סיכון
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - פתיחה עם SL/TP בפיפים
- `set_trailing_stop(ticket, distance_pips=...)` - סטופ נגרר בסגנון צד־שרת
- `close_all(symbol=...)` - סגירה מרוכזת / יציאת חירום

**מתי להשתמש:** פיתוח מהיר, אב־טיפוס, אסטרטגיות פשוטות, סקריפטים מהירים.

**מיקום:** `app/MT4Sugar.py` (~2230 שורות)

**תיעוד:** [עיון ב־MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 מושגים ייחודיים ל־Python

### תבנית Async/Await
מודל התכנות האסינכרוני המובנה של Python.

**כל המתודות ב־PyMT4 הן async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # יצירה והתחברות
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # חובה להשתמש ב־'await' בכל פעולה אסינכרונית
    summary = await account.account_summary()
    print(f"יתרה: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# הרצת הפונקציה האסינכרונית
asyncio.run(main())
```

**למה async?**

- קלט/פלט שאינו חוסם לקריאות gRPC
- ביצועים טובים יותר במספר פעולות
- טיפול יעיל בנתוני streaming
- התבנית הסטנדרטית של Python לפעולות רשת

**תיעוד:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclasses
מכלי נתונים מובנים של Python.

**שכבת האסטרטגיה משתמשת בערכות מוכנות עם `@dataclass`** להגדרה נקייה ומטויפסת:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> נתוני החשבון (`account_summary`) חוזרים כ**אובייקט protobuf**, ולא כ־dataclass.
> גשו לשדות המטויפסים שלו ישירות:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**יתרונות של dataclasses:**

- type hints להשלמה אוטומטית ב־IDE
- גישה נקייה למאפיינים (בלי מפתחות מילון)
- `__repr__` ו־`__eq__` אוטומטיים

---

### Async Generators
הדרך של Python להזרים נתונים באופן אסינכרוני.

**מתודות streaming ברמה נמוכה מחזירות async generators:**
```python
# ה־streaming מחזיר async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # אפשר לצאת בכל עת
    if some_condition:
        break

# ניקוי אוטומטי כשהלולאה מסתיימת
```

**כללים קריטיים:**

- השתמשו ב־`async for` כדי לצרוך נתונים
- ה־generator נעצר אוטומטית כשיוצאים עם break
- אין צורך בניקוי ידני

**דוגמה עם timeout:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("פג הזמן לעיבוד")
```

---

### קריאת מצב החשבון
MT4Sugar **אינה** חושפת יתרה/שווי כמאפיינים. מצב החשבון מגיע מ־
`account_summary()` (דרך Service או Account), שמחזירה אובייקט protobuf:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

למחירים חיים השתמשו במתודות העזר של Sugar לציטוטים:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # מרווח בפיפים
```

---

### Context Managers
תבנית של Python לניקוי משאבים אוטומטי.

**MT4Sugar תומכת ב־`async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# שימוש ב־sugar עם מנהל הקשר
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# עדיין מומלץ לנקות את ה־channel ידנית
await account.channel.close()
```

**למה מנהלי הקשר?**

- מבנה קוד נקי יותר
- תבנית סטנדרטית של Python
- שימוש במשאבים בתוך היקף מוגדר

**חשוב: ניקוי ידני של ה־channel**

`account.channel` הוא חיבור ה־gRPC לטרמינל MT4. קראו ל־`await account.channel.close()` כדי:

- לסגור את חיבור ה־gRPC הקבוע
- לשחרר משאבי רשת
- למנוע דליפות חיבור

**תבנית מומלצת עם ניקוי תקין:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # עבודה כאן
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # תמיד לנקות
```

---

## 📦 מושגים טכניים

### נרמול
התאמת פרמטרי מסחר לדרישות הברוקר.

**מה מנורמל:**

- **נפחים (לוטים):** עיגול לצעד הנפח של הברוקר (למשל 0.01)
- **מחירים:** עיגול לספרות/גודל ה־tick של הסימבול (למשל 5 ספרות אחרי הנקודה ב־EURUSD)

**ב־PyMT4:** MT4Sugar חושפת מתודות עזר מפורשות, כך שאין צורך לנחש:

```python
# עיגול גודל לוט לצעד הנפח של הברוקר
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# עיגול מחיר לספרות של הסימבול
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# גודל Point / פיפ של הסימבול
point = await sugar.point("EURUSD")       # למשל 0.00001 (ברוקר עם 5 ספרות)
pip   = await sugar.pip_size("EURUSD")    # למשל 0.0001
```

> `buy_market` / `buy_limit` / … מנרמלים לוטים ומחירים באופן פנימי, ולכן נרמול
> ידני נדרש רק לחישובים שלכם.

---

### חישוב לוט לפי סיכון
חישוב גודל הפוזיציה לפי סיכון החשבון, במקום גודל לוט קבוע.

**מתודות (MT4Sugar):**

```python
# גודל לוט לפי אחוז סיכון ומרחק SL בפיפים
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# פתיחה עם הלוט שחושב לפי סיכון
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# סיכון כספי לפי לוט נתון + מרחק SL
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**שימוש:** ניהול סיכונים עקבי בכל העסקאות.

---

### Points מול פיפים
**Point:** תנועת המחיר הקטנה ביותר של סימבול (1 tick).

**פיפ:** יחידת מט״ח מסורתית (0.0001 ברוב הזוגות).

**הקשר:**

- **ברוקרים עם 5 ספרות:** 1 פיפ = 10 points (EURUSD: 1.10000 → 1.10010 = 1 פיפ)
- **ברוקרים עם 3 ספרות:** 1 פיפ = 10 points (USDJPY: 110.000 → 110.010 = 1 פיפ)

**ב־PyMT4:** MT4Sugar **מעדיפה פיפים** — המירו עם מתודות עזר במקום חישוב ידני:

```python
# גודל פיפ / גודל point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# המרה בין פיפים לבין הפרש מחיר מוחלט
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 פיפים -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 פיפים
```

---

### כניסה לפקודה לפי פיפים
פתיחת פקודות עם SL/TP מבוטאים בפיפים (מוכר לסוחרי מט״ח).

**מתודות (MT4Sugar):**

```python
# פקודות שוק עם SL/TP בפיפים
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# פקודות ממתינות: מחיר מוחלט + SL/TP בפיפים
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> אפשר גם להעביר `sl_price=` / `tp_price=` מוחלטים במקום גרסאות הפיפים.

---

### סטופ נגרר (Trailing Stop)
Stop Loss דינמי שעוקב אחרי המחיר בכיוון הרווח.

**ב־PyMT4:** MT4Sugar מריצה עבורכם מעקב נגרר ברקע:

```python
# התחלת גרירה: שמירת SL במרחק של כ־20 פיפים מאחורי המחיר, עדכון בצעדים של 5 פיפים
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# עצירת הגרירה של אותו ticket
await sugar.unset_trailing_stop(ticket)
```

**שימוש:** נעילת רווח בשווקים עם מגמה.

---

### נקודת איזון (Breakeven)
הזזת ה־Stop Loss למחיר הכניסה (או מעבר לו) כדי לבטל את הסיכון.

**מתודות (MT4Sugar):**
```python
# חישוב מחיר איזון ממחיר כניסה (מתודת עזר סינכרונית — בלי await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# הזזה אוטומטית של SL לנקודת האיזון כשהפקודה מספיק ברווח
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# או הזזה ידנית של SL למחיר מוחלט
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### גידור (Hedging)
פתיחת פקודה הפוכה כדי לנעול את רמת הרווח/ההפסד הנוכחית.

**יישום:**
```python
# הפקודה הראשית
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... המחיר נע נגדכם ...

# גידור
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**אזהרה:** לא כל הברוקרים/הרגולציות מאפשרים גידור. ברוקרים בארה״ב בדרך כלל אינם תומכים בכך.

---

### פקודה ממתינה
פקודה שמתבצעת אוטומטית כשהמחיר מגיע לרמה שצוינה.

**סוגים:**

- **BUY LIMIT:** קנייה במחיר **נמוך** מהנוכחי (ציפייה לתיקון, ואז עלייה)
- **SELL LIMIT:** מכירה במחיר **גבוה** מהנוכחי (ציפייה לעלייה, ואז ירידה)
- **BUY STOP:** קנייה במחיר **גבוה** מהנוכחי (פריצה כלפי מעלה)
- **SELL STOP:** מכירה במחיר **נמוך** מהנוכחי (פריצה כלפי מטה)

**מתודות (MT4Sugar):**
```python
# Buy limit בלי SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit עם SL/TP בפיפים
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop עם SL/TP מוחלטים
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# ביטול פקודות ממתינות (אפשר לסנן לפי סימבול/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 מונחי gRPC ופרוטוקול

### gRPC
מסגרת RPC (קריאה לפרוצדורה מרוחקת) בעלת ביצועים גבוהים, שמשתמשת ב־HTTP/2.

**ב־PyMT4:**

- שכבת MT4Account שולחת בקשות gRPC לשער MetaRPC
- תבנית Request/Response לכל הפעולות
- Async/await לקריאות שאינן חוסמות

**הגדרת חיבור:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**תיעוד:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - פורמט סריאליזציית נתונים של Google, שאינו תלוי בשפת תכנות.

**ב־PyMT4:**

- כל מתודות MT4Account משתמשות בהודעות Request/Response של protobuf
- נוצרות במודולים `MetaRpcMT4.mt4_term_api_*_pb2`
- סריאליזציה בינארית יעילה, מבני הודעות בטוחים מבחינת טיפוסים

**דוגמה:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ערכי ENUM נמצאים במודולי pb2 שנוצרו
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account מחזירה אובייקטי Data של protobuf. MT4Service ו־MT4Sugar פורסות את החלקים
> שבדרך כלל נחוצים לטיפוסי Python רגילים (float, int, dict, ticket מסוג int).

---

### קודי החזרה ושגיאות
כיצד כשלי מסחר מופיעים ב־PyMT4.

- **MT4Account** זורקת `ApiExceptionMT4` כשהשרת מחזיר שגיאה, ו־
  `ConnectExceptionMT4` אם קוראים למתודה לפני ההתחברות.
- **MT4Sugar** זורקת תת־מחלקות של `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) עם פרטים מובנים.
- מתודות העזר לפקודות מחזירות את **מספר ה־ticket** (`int`) בהצלחה.

**דוגמה:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"העסקה הצליחה! Ticket: {ticket}")
except OrderRejected as e:
    print(f"הפקודה נדחתה: {e}")
except ApiExceptionMT4 as e:
    print(f"שגיאת שרת: {e}")
```

**תיעוד:** [עיון בקודי החזרה](RETURN_CODES_REFERENCE.md)

---

### 📡 תבנית Streaming
זרמי נתונים בזמן אמת.

**רמה נמוכה (async generators ב־MT4Account):**
```python
# הזרמת נתוני tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # ניקוי אוטומטי

# הזרמת אירועי מסחר
async for ev in account.on_trade():
    print(f"סוג: {ev.type}")

# הזרמת עדכוני רווח/הפסד של פקודות פתוחות
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**רמה גבוהה (עוקבים עם callback ב־MT4Sugar):**
```python
# רישום callback; מחזיר מזהה ניטור
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... מאוחר יותר ...
await sugar.unwatch(watch_id)
```

**עם timeout (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # לכל היותר 60 שניות
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**תיעוד:** [ניהול זרמי gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ מונחי מסחר

### מונחי מסחר בסיסיים

מושגי מסחר ליבה שכל סוחר חייב להבין לפני עבודה עם MT4.

| מונח | תיאור | דוגמה / פרטים |
|------|-------------|-------------------|
| **Bid** | המחיר שבו הברוקר **קונה** מכם (אתם **מוכרים** ב־Bid) | EURUSD Bid: 1.10000 |
| **Ask** | המחיר שבו הברוקר **מוכר** לכם (אתם **קונים** ב־Ask) | EURUSD Ask: 1.10002 |
| **מרווח (Spread)** | ההפרש בין Ask ל־Bid (עמלת הברוקר) | Ask 1.10002 − Bid 1.10000 = מרווח של 2 פיפים |
| **לונג / קנייה** | פתיחת פקודת BUY (רווח כשהמחיר עולה) | קניית EURUSD ב־1.10000, סגירה ב־1.10050 = +50 פיפים |
| **שורט / מכירה** | פתיחת פקודת SELL (רווח כשהמחיר יורד) | מכירת EURUSD ב־1.10000, סגירה ב־1.09950 = +50 פיפים |
| **פקודה** | עסקה בחשבון — שוק או ממתינה (ב־MT4 יש רשימת פקודות אחת) | BUY 0.1 לוט EURUSD ב־1.10000 |
| **פקודת שוק** | פקודה שמתבצעת מיד במחיר הנוכחי | BUY EURUSD במחיר Ask הנוכחי |
| **פקודה ממתינה** | פקודה שמופעלת אוטומטית כשהמחיר מגיע לרמה | BUY LIMIT ב־1.09950 |
| **לוט / נפח** | גודל הפוזיציה (1 לוט = 100,000 יחידות של מטבע הבסיס) | 0.01 לוט = 1,000 יחידות (מיקרו־לוט) |
| **Stop Loss (SL)** | רמת מחיר ליציאה אוטומטית להגבלת הפסד | SL ב־1.09950 מגביל את ההפסד ל־50 פיפים |
| **Take Profit (TP)** | רמת מחיר ליציאה אוטומטית למימוש רווח | TP ב־1.10050 נועל רווח של 50 פיפים |
| **פיפ** | יחידה סטנדרטית של תנועת מחיר (0.0001 ברוב המט״ח) | EURUSD: 1.10000 → 1.10010 = 1 פיפ |
| **Point** | תנועת המחיר הקטנה ביותר (1 tick) | בברוקר עם 5 ספרות: 1 פיפ = 10 points |
| **מינוף** | הון שאול מהברוקר (למשל 1:100) | עם 1:100, שליטה ב־$100,000 עם מרג'ין של $1,000 |
| **מרג'ין** | כספים שננעלים כביטחון לפקודות פתוחות | 1 לוט EURUSD ב־1:100 ≈ מרג'ין של $1,000 |
| **מרג'ין פנוי** | כספים זמינים לפתיחת פקודות חדשות | שווי − מרג'ין |
| **יתרה** | כספי החשבון בלי להתחשב בפקודות פתוחות | הפקדה ראשונית + רווח/הפסד של עסקאות שנסגרו |
| **שווי** | ערך החשבון הנוכחי (יתרה ± רווח/הפסד צף) | יתרה $10,000 + צף $500 = שווי $10,500 |
| **רווח/הפסד צף** | רווח/הפסד שטרם מומש בפקודות פתוחות | הפקודה כרגע +$50 (עדיין לא נסגרה) |
| **רמת מרג'ין** | היחס בין שווי למרג'ין (%) | שווי $10,500 / מרג'ין $1,000 = 1050% |
| **Margin Call** | אזהרה כשרמת המרג'ין יורדת מתחת לסף | הברוקר מזהיר ברמת מרג'ין של 100% |
| **Stop Out** | סגירה כפויה כשרמת המרג'ין נמוכה באופן קריטי | הברוקר סוגר פקודות ברמת מרג'ין של כ־50% |
| **Drawdown** | ירידה משיא היתרה/השווי | שיא $11,000 → $10,000 = drawdown של $1,000 |
| **החלקה (Slippage)** | ההפרש בין המחיר הצפוי למחיר הביצוע | התבקש 1.10000, בוצע 1.10003 = החלקה של 3 pts |

**קריטי לשימוש ב־API:**

```python
# מחירים
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# מצב החשבון
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# פקודות פתוחות
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# סגירת פקודה
await sugar.close(buy_ticket)

# שינוי SL/TP (מחירים מוחלטים)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### סכום סיכון
סכום בחשבון שאתם מוכנים לסכן אם ה־Stop Loss יופעל.

**בשימוש:**

```python
# גודל לוט לסיכון של 2% עם SL של 50 פיפים
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# פתיחה עם הלוט שחושב לפי סיכון
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### מסחר ברשת (Grid)
אסטרטגיה שמציבה כמה פקודות ממתינות במרווחים שווים סביב המחיר הנוכחי.

**איך זה עובד:**

1. הצבת פקודות Buy Limit מתחת למחיר הנוכחי (למשל כל 20 פיפים)
2. הצבת פקודות Sell Limit מעל המחיר הנוכחי (למשל כל 20 פיפים)
3. כשהמחיר מתנדנד, הפקודות מופעלות ונסגרות ב־TP
4. עובדת הכי טוב בשווקים בטווח

**יישום:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit מתחת ל־Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit מעל Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> הפרויקט כולל orchestrator מוכן `grid_dca` — ראו את תיעוד האסטרטגיות.

**אזהרה:** תנודתיות גבוהה עלולה להפעיל פקודות רבות ולהגדיל את החשיפה.

---

### סקאלפינג
אסטרטגיה מהירה עם רווחים קטנים (5–25 פיפים) וסטופים צמודים (10–20 פיפים).

**יישום:**
```python
# סקאלפ עם SL של 10 פיפים ו־TP של 15 פיפים
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### מסחר בחדשות (OCO Straddle)
הצבת פקודות stop משני צידי המחיר לפני אירוע חדשותי משמעותי.

**יישום:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 פיפים

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... אחרי שצד אחד מופעל, הסירו את הפקודה הממתינה שנותרה ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> הפרויקט כולל orchestrator מוכן `oco_straddle` — ראו את תיעוד האסטרטגיות.

**אזהרה:** החלקה במהלך חדשות עלולה להפעיל את שתי הפקודות.

---

### מגבלות נפח
הגבלות הברוקר על גודל הפקודה (מינימום / מקסימום / צעד).

**ב־PyMT4:** `normalize_lot` מצמידה כל ערך לטווח ולצעד המותרים של הברוקר:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (צעד 0.01)
```

ערכי המינימום/מקסימום/צעד הגולמיים מגיעים מ־`symbol_params_many` ברמת MT4Account אם
אתם צריכים אותם במפורש.

---

## 🔑 מונחי תצורה

### קובץ הגדרות
הדוגמאות קוראות הגדרות חיבור מ־`examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` טוען את הקובץ הזה, ומכבד גם שני משתני
סביבה שדורסים את הקובץ כשהם מוגדרים:

```bash
MRPC_API_KEY=mrpc_live_...        # דורס את api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # דורס את grpc_server
```

**טעינה ב־Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **לעולם אל תבצעו commit לפרטי גישה אמיתיים.** קובץ `settings.json` שבמאגר מגיע עם
> ערכי דוגמה; `.terminal_id` לא נכנס ל־git.

---

## מונחים בין-רכיביים

### פעולות אצווה
ביצוע פעולה על כמה פקודות בבת אחת.

**מתודות (MT4Sugar):**
```python
# סגירת כל הפקודות הפתוחות (אפשר לסנן)
await sugar.close_all()                    # הכול
await sugar.close_all(symbol="EURUSD")     # לפי סימבול
await sugar.close_all(only_profit=True)    # רק רווחיות

# ביטול פקודות ממתינות
await sugar.cancel_pendings(symbol="EURUSD")
```

**שימוש:** יציאות חירום, ניקוי בסוף סשן, איפוס אסטרטגיה.

---

### 📝 שאילתות היסטוריה
שליפת פקודות עבר לניתוח.

**רמה נמוכה (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**רמה גבוהה (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**שימוש:** ניתוח ביצועים, יומני עסקאות, אימות אסטרטגיה.

---

### פרויקט חינוכי

הדוגמאות ומתודות העזר של PyMT4 הן חומרי לימוד והדגמות API, **ולא** מערכות מסחר לייצור.

**השלכות:**

- לימוד הקוד והתבניות ✅
- התאמה לצרכים שלכם ✅
- בדיקה בחשבונות דמו ✅
- שימוש כתבניות לאסטרטגיות שלכם ✅
- אין להשתמש כפי שהן עם כסף אמיתי ❌
- אין לצפות לניהול סיכונים ברמת ייצור ❌

**זכרו:** אלה דוגמאות חינוכיות, ולא מערכות ייצור שנבחנו בשטח.

---

## תבניות ייחודיות ל־Python

### טיפול בחריגות
מנגנון הטיפול בשגיאות של Python לשגיאות API.

**חריגות חיבור / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"החיבור נכשל: {e}")
except ApiExceptionMT4 as e:
    print(f"שגיאת API: {e}")
```

**שגיאות פעולות מסחר (שכבת Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"הפקודה נפתחה: ticket {ticket}")
except OrderRejected as e:
    print(f"הפקודה נדחתה: {e}")
except MT4Error as e:
    print(f"שגיאת SDK: {e}")
```

---

### type hints
טיפוס סטטי אופציונלי של Python לתמיכה טובה יותר ב־IDE.

**כל הקוד של PyMT4 משתמש ב־type hints:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """פתיחת פקודת שוק BUY. מחזירה את מספר ה־ticket."""
    ...
```

**יתרונות:**

- השלמה אוטומטית ב־IDE
- בדיקת טיפוסים סטטית (mypy)
- תפיסת שגיאות לפני זמן הריצה

---

### 🧱 Enums
קבועים בעלי שם לערכי protobuf.

**ה־enums של PyMT4 נמצאים במודולי `mt4_term_api_*_pb2` שנוצרו:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# פעולת פקודה (משמשת את order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# מצב מיון היסטוריה
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> ברמת Sugar כמעט שלא נוגעים ב־enums ישירות — מעבירים `"buy"` / `"sell"`,
> מרחקי פיפים ומחירים, וה־SDK ממפה אותם לערכי ה־enum הנכונים.

**תיעוד:** [עיון בשימוש ב־Enums](ENUMS_USAGE_REFERENCE.md)

---

## ראו גם

- **[עיון ב־API של MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - עיון ב־API ברמה נמוכה
- **[סקירת MT4Service](../MT4Service/MT4Service.Overview.md)** - API של מעטפת עם טיפוסים
- **[עיון ב־MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API Sugar ברמה גבוהה
- **[ניהול זרמי gRPC](GRPC_STREAM_MANAGEMENT.md)** - מדריך להרשמות streaming
- **[עיון בקודי החזרה](RETURN_CODES_REFERENCE.md)** - עיון בקודי החזרה
- **[מדריך ארגז החול לקוד משתמש](USERCODE_SANDBOX_GUIDE.md)** - איך לכתוב קוד מותאם
- **[הפרויקט הראשון שלכם](Your_First_Project.md)** - מדריך הגדרה והתחלה מהירה
- **[עיון בשימוש ב־Enums](ENUMS_USAGE_REFERENCE.md)** - כל ה־enums הזמינים
- **[מדריך Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - חקירת טיפוסי protobuf

---

"סחרו בזהירות, כתבו קוד נקי, ותמיד עשו await לפונקציות האסינכרוניות."
