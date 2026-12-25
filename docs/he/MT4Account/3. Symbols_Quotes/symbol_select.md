# בחירת סימבול (Market Watch)

> הוספת סימבול ל־Market Watch או הסרתו ממנו.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.symbol_select(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 העיקר בקצרה

* **מה זה.** החלפת מצב של סימבול ב־Market Watch של הטרמינל (בחירה = הוספה, ביטול בחירה = הסרה).
* **למה זה נחוץ.** חלק מהברוקרים לא יצטטו או יסחרו בסימבול עד שהוא נבחר.
* **מתי להשתמש.** לפני ציטוט/מסחר בסימבול שעשוי עדיין לא להיות ב־Market Watch.

---

## 🎯 מטרה

* הוספת סימבול ל־Market Watch
* הסרת סימבול מ־Market Watch
* אישור הפעולה דרך `success`

---

## חתימת המתודה

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = הוספה ל־Market Watch, False = הסרה
}
```

**הודעת Payload:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbol` | `str` | שם הסימבול. |
| `select` | `bool` | `True` להוספה ל־Market Watch, `False` להסרה. ברירת מחדל `True`. |
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `SymbolSelectData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `success` | `bool` | True אם הבחירה/ביטול הבחירה הוחלו |

---

## 🧩 הערות וטיפים

* **בחרו לפני ציטוט/מסחר** בסימבולים שאינם ב־Market Watch — חלק מהברוקרים דוחים נתונים/פקודות לסימבולים שלא נבחרו.
* **בטלו בחירה כדי לסדר** (`select=False`), אבל אל תסירו סימבול שעדיין יש לו פקודות פתוחות או מנויים פעילים.
* **כמעט אידמפוטנטי.** בחירה בסימבול שכבר נבחר פשוט מחזירה `success=True`.
* **אמתו את השם קודם** עם [symbols](symbols.md) — בחירת סימבול שאינו קיים נכשלת.

---

## 🔗 דוגמאות שימוש

### 1) ודאו שסימבול מוכן לשימוש

פונקציית עזר לקריאה לפני ציטוט/מסחר בסימבול לא מוכר.

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"לא ניתן לבחור את {symbol}")
    return res.success

# שימוש:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) הוספה ואז הסרה

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: Bid={q.bid} Ask={q.ask}")
    await account.symbol_select(symbol, False)   # ניקוי
```

### 3) הכנת רשימת מעקב

בחרו מראש את כל מה שהאסטרטגיה צריכה.

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("הבחירה נכשלה:", missing)
    return ok
```

---

## ⚠️ בעיות נפוצות

* **סימבול לא תקין.** בחירת שם שאינו בחשבון נכשלת (או מעלה חריגה) — פתרו אותו מול [symbols](symbols.md) קודם.
* **אל תבטלו בחירה בסימבולים פעילים.** הסרת סימבול עם פקודות פתוחות או זרמים חיים עלולה לשבש אותם.
* **בחירה אינה ערובה לנתונים.** `success=True` אומר שהסימבול ב־Market Watch; הציטוט הראשון עדיין עשוי להתעכב רגע בזמן שהוא מתמלא.

---

## 🧪 הצעות לבדיקה

* **בחירת סימבול תקין.** מחזיר `success=True`; קריאת [quote](quote.md) לאחר מכן עובדת.
* **ביטול בחירה.** `select=False` מחזיר `success=True` לסימבול שנבחר.
* **שם לא תקין.** סימבול בדוי מחזיר `success=False` או מעלה `ApiExceptionMT4`.

---

## 📚 ראו גם

* [סימבולים](symbols.md)
* [ציטוט](quote.md)
* [פרמטרי סימבול](symbol_params_many.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
