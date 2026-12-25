# סימבולים

> הרשימה המלאה של הסימבולים הזמינים בחשבון — שמות והאינדקס שלהם.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.symbols(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 העיקר בקצרה

* **מה זה.** כל מכשיר שהברוקר חושף בחשבון זה, כזוגות `(name, index)`.
* **למה זה נחוץ.** כדי לגלות סימבולים סחירים בזמן ריצה ולאמת קלט משתמש.
* **מתי להשתמש.** בהפעלה, בבניית בוחרי סימבול, או לפני ציטוט/מסחר בשם לא מוכר.

---

## 🎯 מטרה

* רשימת סימבולים מלאה מהברוקר
* אימות שם סימבול לפני השימוש בו
* בניית טבלאות חיפוש (שם → אינדקס) לקריאות אחרות

---

## חתימת המתודה

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message SymbolsRequest {
}
```

**הודעת Payload:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `SymbolsData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | כל הסימבולים הזמינים |

כל `SymbolNameInfo`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `symbol_name` | `str` | שם הסימבול (למשל `"EURUSD"`) |
| `symbol_index` | `int` | אינדקס שהברוקר הקצה |

---

## 🧩 הערות וטיפים

* **שימו לב לשם השדה.** השדה החוזר הוא `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, ולא `symbol_name_infos`.
* **השמות שייכים לברוקר.** לסימבולים עשויות להיות סיומות (`EURUSD.m`, `EURUSD-ECN`) — אל תניחו שקיים `"EURUSD"` בלי סיומת; בדקו את הרשימה.
* **זה הקטלוג, לא הכללים.** למגבלות לוט, ספרות ומצב מסחר השתמשו ב־[symbol_params_many](symbol_params_many.md); למחירים השתמשו ב־[quote](quote.md).
* **Market Watch.** חלק מהברוקרים דורשים לבחור סימבול לפני ציטוטו — ראו [symbol_select](symbol_select.md).

---

## 🔗 דוגמאות שימוש

### 1) רשימה וספירה

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"נמצאו {len(names)} סימבולים, למשל {names[:8]}")
    return names
```

### 2) האם סימבול קיים (עם תמיכה בסיומות)?

אמתו סימבול רצוי, תוך סובלנות לסיומות של הברוקר.

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # חזרה לשם הראשון שמתחיל בסימבול הבסיס
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' לא נמצא; משתמשים ב־'{matches[0]}'")
        return matches[0]
    raise ValueError(f"אין סימבול התואם ל־{wanted!r}")
```

### 3) מפת שם → אינדקס

בנו טבלת חיפוש שאפשר לעשות בה שימוש חוזר במקומות אחרים.

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ בעיות נפוצות

* **שם שדה שגוי.** השם הוא `SymbolNameInfos` (S גדולה, ברבים) — מקור נפוץ ל־`AttributeError`.
* **סיומות.** אל תקבעו `"EURUSD"` בקוד; פתרו מול הרשימה האמיתית כדי לעבוד גם עם ברוקרים שמשתמשים בסיומות.
* **קטלוג בלבד.** כאן אין מחירים או כללי מסחר — שלבו עם [quote](quote.md) / [symbol_params_many](symbol_params_many.md).

---

## 🧪 הצעות לבדיקה

* **לא ריק.** בחשבון דמו מחובר, ל־`SymbolNameInfos` יש רשומות רבות והשמות ייחודיים.
* **פתרון שם.** `resolve_symbol("EURUSD")` מחזיר שם אמיתי שמופיע ברשימה.
* **שלמות המפה.** למפת שם→אינדקס אותו אורך כמו לרשימת הסימבולים (אין שמות כפולים).

---

## 📚 ראו גם

* [ציטוט](quote.md)
* [פרמטרי סימבול](symbol_params_many.md)
* [בחירת סימבול (Market Watch)](symbol_select.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
