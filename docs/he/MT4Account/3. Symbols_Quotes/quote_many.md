# ציטוטים מרובים

> הציטוטים האחרונים למספר סימבולים בקריאה אחת.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.quote_many(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 העיקר בקצרה

* **מה זה.** קריאת מחירים באצווה — קריאה אחת מחזירה `QuoteData` לכל סימבול שהתבקש.
* **למה זה נחוץ.** קריאה אחת לרשימת סימבולים, במקום N קריאות נפרדות ל־[quote](quote.md).
* **מתי להשתמש.** לוחות מחוונים, אסטרטגיות מרובות סימבולים, סריקות מתאם/מרווח.

---

## 🎯 מטרה

* ציטוטים לרשימת סימבולים בבת אחת
* פחות קריאות מלולאה על [quote](quote.md)
* אותם שדות לכל סימבול כמו בציטוט יחיד

---

## חתימת המתודה

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**הודעת Payload:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // QuoteData אחד לכל סימבול
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbols` | `list[str]` | שמות סימבולים, למשל `["EURUSD", "GBPUSD"]`. |
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `QuoteManyData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | ציטוט אחד לכל סימבול שהתבקש |

לכל `QuoteData` יש `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — לפירוט השדות ראו [quote](quote.md).

---

## 🧩 הערות וטיפים

* **העדיפו זאת על פני לולאה.** לכמה סימבולים, `quote_many` אחד עדיף על N קריאות `quote` — פחות קריאות ותמונת מצב עקבית.
* **התאימו לפי `symbol`, לא לפי מיקום.** אינדקסו את התוצאה לפי `q.symbol` במקום להניח שסדר התשובה תואם לסדר הבקשה.
* **אותה צורה כמו ציטוט יחיד** — המרווח הוא `ask − bid`, הזמנים הם protobuf Timestamps.
* **סלים גדולים.** בקשת סימבולים רבים תקינה, אבל השאירו ברשימה רק את מה שאתם באמת משתמשים בו.

---

## 🔗 דוגמאות שימוש

### 1) ציטוט סל לתוך מילון

אינדקסו לפי סימבול כך שהחיפוש לא תלוי בסדר.

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} Bid={bid} Ask={ask}")
    return by_symbol
```

### 2) דירוג סימבולים לפי מרווח

מצאו אילו מכשירים הם הזולים או היקרים ביותר לכניסה כרגע.

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} מרווח={sp:.5f}")
    return rows
```

### 3) רענון תמונת מצב של רשימת מעקב

משכו את כל רשימת המעקב בבת אחת לעדכון לוח המחוונים.

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} אמצע={mid:.5f}  (Bid {q.bid:.5f} / Ask {q.ask:.5f})")
```

---

## ⚠️ בעיות נפוצות

* **אל תניחו סדר.** מפו תוצאות לפי `q.symbol`; רשימת התשובה עלולה לא לשקף את סדר הבקשה, וסימבולים לא ידועים עלולים להיות מושמטים.
* **תמונת מצב, לא זרם.** לעדכונים רציפים השתמשו ב־[on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) עם רשימת סימבולים.
* **המרווחים שונים בין סימבולים.** השוו בפיפים (דרך [symbol_params_many](symbol_params_many.md)) כשמדרגים מכשירים עם גדלי פיפ שונים.

---

## 🧪 הצעות לבדיקה

* **כיסוי.** בקשת 3 סימבולים תקינים מחזירה עד 3 ציטוטים; כל `symbol` הוא אחד מאלה שהתבקשו.
* **אי־תלות בסדר.** בנו את המילון וודאו שחיפוש לפי שם מצליח בלי קשר לסדר התשובה.
* **התאמה לציטוט יחיד.** רשומת `quote_many` של סימבול תואמת לקריאת [quote](quote.md) נפרדת באותו רגע (בתוך רעש Tick).

---

## 📚 ראו גם

* [ציטוט](quote.md)
* [היסטוריית ציטוטים (OHLC)](quote_history.md)
* [Tick של סימבול (זרם)](../5. Streaming_Methods/on_symbol_tick.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
