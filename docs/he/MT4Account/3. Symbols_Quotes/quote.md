# ציטוט

> הציטוט האחרון לסימבול יחיד — Bid, Ask, שיא/שפל יומי וחותמת זמן.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.quote(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 העיקר בקצרה

* **מה זה.** קריאת מחיר חד־פעמית לסימבול אחד: `bid`/`ask` נוכחיים, `high`/`low` של הסשן, וזמן הציטוט.
* **למה זה נחוץ.** כדי לקרוא את השוק לפני שליחת פקודה או ניהולה.
* **מתי להשתמש.** בקריאות בודדות. לזרם רציף השתמשו ב־[on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).

---

## 🎯 מטרה

* Bid / Ask נוכחיים לסימבול
* שיא / שפל של הסשן
* חותמת זמן של הציטוט (שרת / UTC)
* חישוב מרווח ובדיקת יכולת מסחר

---

## חתימת המתודה

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**הודעת Payload:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // שיא הסשן
  double low = 6;       // שפל הסשן
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbol` | `str` | שם הסימבול, למשל `"EURUSD"`. |
| `deadline` | datetime, אופציונלי | מועד אחרון מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `QuoteData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `symbol` | `str` | סימבול |
| `bid` | `float` | Bid נוכחי (מוכרים ב־Bid) |
| `ask` | `float` | Ask נוכחי (קונים ב־Ask) |
| `high` / `low` | `float` | שיא / שפל של הסשן |
| `date_time` / `date_time_utc` | `datetime` | זמן הציטוט (שרת / UTC) |

---

## 🧩 הערות וטיפים

* **מרווח = `ask − bid`.** ביחידות מחיר; חלקו בגודל הפיפ של הסימבול כדי לבטא אותו בפיפים.
* **קנייה ב־Ask, מכירה ב־Bid.** קניית שוק מתמלאת ליד `ask`, מכירת שוק ליד `bid` — המרווח הוא העלות המיידית של הכניסה.
* **שדה הזמן הוא `date_time`** (לא `time`). זהו protobuf Timestamp — המירו עם `.ToDatetime()`.
* **סימבול אחד לכל קריאה.** לכמה סימבולים השתמשו ב־[quote_many](quote_many.md); לזרם חי השתמשו ב־[on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **Market Watch.** אם הברוקר לא מחזיר מחיר, ייתכן שצריך לבחור את הסימבול קודם — ראו [symbol_select](symbol_select.md).

---

## 🔗 דוגמאות שימוש

### 1) Bid / Ask / מרווח

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: Bid={q.bid:.5f} Ask={q.ask:.5f} מרווח={spread:.5f}")
    return q
```

### 2) סחרו רק כשהמרווח צר

בדיקה שקוראים לה לפני כניסה — דלגו על כניסות כשהמרווח רחב באופן חריג (חדשות, שעות דלות בנזילות).

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: מרווח {spread:.5f} > {max_spread:.5f} — דילוג על כניסה")
        return False
    return True

# שימוש: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) איפה המחיר בטווח של היום?

מקמו את המחיר האמצעי הנוכחי בתוך שיא/שפל הסשן (0% = שפל, 100% = שיא).

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: אמצע={mid:.5f} בטווח [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% מהטווח")
    return pct
```

---

## ⚠️ בעיות נפוצות

* **תמונת מצב, לא זרם.** הציטוט הוא המחיר ברגע הקריאה; אל תשאלו אותו בלולאה צפופה — לעדכונים חיים השתמשו ב־[on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md).
* **המרווח ביחידות מחיר.** המירו לפיפים לפי גודל הפיפ של הסימבול (ראו [symbol_params_many](symbol_params_many.md)) לפני השוואה בין סימבולים.
* **סימבולים שלא נבחרו.** חלק מהברוקרים מחזירים שגיאה/מחיר ריק עד שהסימבול נמצא ב־Market Watch.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין.** `ask >= bid`, שניהם חיוביים; `low <= bid <= high` (בקירוב) במהלך הסשן.
* **סימבול לא ידוע.** שם בדוי מעלה `ApiExceptionMT4`, ולא מחזיר אפס בשקט.
* **שער מרווח.** `spread_ok()` מחזיר False עבור `max_spread` זעיר ו־True עבור ערך נדיב.

---

## 📚 ראו גם

* [ציטוטים מרובים](quote_many.md)
* [היסטוריית ציטוטים (OHLC)](quote_history.md)
* [Tick של סימבול (זרם)](../5. Streaming_Methods/on_symbol_tick.md)

* **חזרה אל:** [סימבולים וציטוטים — סקירה](Symbols_Quotes.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
