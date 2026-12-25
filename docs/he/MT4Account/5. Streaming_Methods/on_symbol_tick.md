# זרם טיקים של סימבול

> זרם async חי של עדכוני טיק (bid/ask) עבור סימבול אחד או יותר.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.on_symbol_tick(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 העיקר בקצרה

* **מה זה.** מחולל async שמפיק טיק בכל פעם שמחיר של סימבול שנרשמתם אליו משתנה.
* **למה זה נחוץ.** כדי להגיב למחיר בזמן אמת במקום לבצע סקר של [ציטוט](../3. Symbols_Quotes/quote.md).
* **מתי להשתמש.** אסטרטגיות חיות, לוחות מחוונים, ניטור מרווח/מחיר. תמיד הפעילו אותו עם `cancellation_event`.

---

## 🎯 מטרה

* bid/ask חי לכל סימבול
* הרשמה לכמה סימבולים בזרם אחד
* עצירה נקייה באמצעות אירוע ביטול

---

## חתימת המתודה

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**הודעת Payload:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbols` | `list[str]` | הסימבולים להרשמה. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לעצור את הזרם. |

---

## ⬆️ פלט — מחולל async של `OnSymbolTickData`

לכל פריט יש `symbol_tick` (`OnSymbolMqlTickInfo`):

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `symbol` | `str` | סימבול |
| `bid` / `ask` | `float` | bid / ask נוכחיים |
| `last` | `float` | מחיר אחרון (אם סופק) |
| `volume` | `int` | נפח טיק |
| `time` / `time_utc` | `datetime` | זמן הטיק (שרת / UTC) |

---

## 🧩 הערות וטיפים

* **צרכו עם `async for`.** כל איטרציה היא טיק אחד של אחד הסימבולים שנרשמתם אליהם — בדקו את `tick.symbol` כדי להבדיל ביניהם.
* **תמיד העבירו `cancellation_event`** וקראו ל־`.set()` כדי לעצור בצורה נקייה, אחרת הזרם (ולולאת החיבור מחדש שלו) ממשיכים לרוץ — ראו [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **חיבור מחדש אוטומטי.** ניתוקי gRPC חולפים מנוסים שוב מאחורי הקלעים; ה־`async for` שלכם ממשיך להפיק גם אחרי חיבור מחדש.
* **אין טיקים בשוק סגור.** בסופי שבוע/חגים הזרם נשאר פתוח אבל לא מפיק דבר — השתמשו בtimeout כדי לא להיחסם לנצח.
* **למחיר חד־פעמי** השתמשו ב־[ציטוט](../3. Symbols_Quotes/quote.md); לכמה בבת אחת ב־[ציטוטים מרובים](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 דוגמאות שימוש

### 1) הזרמת N טיקים ואז עצירה

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) שמירת המחיר האחרון לכל סימבול

החזיקו מילון צילום מצב חי שאפשר לקרוא ממקומות אחרים.

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # ממשיכים עד שהקורא מסמן עצירה
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) התראה ברמת מחיר

עצרו את הזרם ברגע שהיעד מושג.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} הגיע ל־{target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ בעיות נפוצות

* **בלי ביטול = דליפה.** בלי `cancellation_event` שאתם מגדירים, הזרם ולולאת החיבור מחדש שלו רצים לנצח.
* **חסימה בשוק שקט.** סשנים סגורים לא מפיקים טיקים — עטפו את הצריכה ב־`asyncio.wait_for`/`asyncio.timeout`.
* **עבודה לכל טיק חייבת להיות מהירה.** עיבוד כבד בתוך הלולאה מעכב את הזרם — העבירו לתור/משימה.
* **הבדילו בין סימבולים.** עם כמה סימבולים, תמיד הסתעפו לפי `tick.symbol`.

---

## 🧪 הצעות לבדיקה

* **שוק פתוח.** הרשמה לסימבול נזיל מפיקה טיקים בתוך שנייה; `ask >= bid`.
* **עצירה נקייה.** אחרי `cancellation_event.set()` ה־`async for` יוצא במהירות בלי להשאיר משימות דולפות.
* **נתיב timeout.** בשוק סגור, `wait_for(..., timeout=5)` מחזיר/זורק במקום להיתקע.

---

## 📚 ראו גם

* [ציטוט](../3. Symbols_Quotes/quote.md)
* [זרם אירועי מסחר](on_trade.md)
* [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **חזרה אל:** [שיטות סטרימינג — סקירה](Streaming_Methods.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
