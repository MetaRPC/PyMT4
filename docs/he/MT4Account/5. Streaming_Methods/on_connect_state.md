# זרם מצב החיבור

> זרם async חי של שינויים במצב החיבור של הטרמינל.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.on_connect_state(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 העיקר בקצרה

* **מה זה.** מחולל async שמפיק את מצב החיבור של הטרמינל — דגלי מחובר/חי, שרת וחשבון, עם חותמת זמן.
* **למה זה נחוץ.** כדי להגיב לשינויי קישוריות (ניתוקים, התאוששויות) לניטור תקינות ולהתאוששות אוטומטית.
* **מתי להשתמש.** בפיקוח על בוט שרץ לאורך זמן. הפעילו אותו עם `cancellation_event`.

---

## 🎯 מטרה

* דגלי מחובר / חי לסשן הטרמינל
* הקשר של שרת וחשבון
* חותמות זמן של אירועים וכל הודעת שגיאה

---

## חתימת המתודה

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // השמיטו עבור הסשן הנוכחי
}
```

**הודעת Payload:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // למשל "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `terminal_ids` | list[str], אופציונלי | הגבלה למזהי טרמינל מסוימים; השמיטו עבור הסשן הנוכחי. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לעצור את הזרם. |

---

## ⬆️ פלט — מחולל async של `ConnectStateData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `state` | `str` | תווית מצב (למשל `"Connected"`) |
| `is_connected` | `bool` | הסשן מחובר לשרת |
| `is_alive` | `bool` | הטרמינל חי |
| `api_is_alive` | `bool` | שכבת ה־API חיה |
| `server` | `str` | שם השרת |
| `account` | `int` | מספר כניסה לחשבון |
| `error_message` | `str` | טקסט השגיאה, אם יש |
| `timestamp` | `datetime` | זמן האירוע |
| `id` | `str` | מזהה טרמינל/סשן |

---

## 🧩 הערות וטיפים

* **`state` הוא מחרוזת**, לא enum — השוו לתוויות כמו `"Connected"`, או הסתמכו על הבוליאניים `is_connected` / `is_alive`.
* **שלושה דגלי חיות.** `is_connected` (לברוקר), `is_alive` (טרמינל), `api_is_alive` (שער) — בסשן תקין שלושתם true.
* **בדקו את `error_message`** כשדגל מתהפך ל־false — הוא נושא את הסיבה.
* **עובד בלי קשר לשעות השוק** — הוא מדווח על תקינות הסשן, לא על מחירים.
* **תמיד העבירו `cancellation_event`** וקראו ל־`.set()` כדי לעצור — ראו [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 דוגמאות שימוש

### 1) מעקב אחר מצב החיבור

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} מחובר={ev.is_connected} חי={ev.is_alive} "
                  f"שרת={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) המתנה עד לחיבור

חסמו עד שהסשן מדווח על מצב תקין (עם timeout).

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) התראה בניתוק

הפעילו callback ברגע שהקישוריות נופלת.

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ בעיות נפוצות

* **`state` הוא טקסט חופשי.** העדיפו את הדגלים הבוליאניים על פני התאמת מחרוזות כשאפשר.
* **בלי ביטול = דליפה.** עצרו עם `cancellation_event` שאתם קוראים לו `.set()`.
* **האירועים דלילים.** המצב מדווח בשינוי/heartbeat — אל תצפו לזרם יציב; השתמשו בtimeout בזמן המתנה.

---

## 🧪 הצעות לבדיקה

* **סשן תקין.** זמן קצר אחרי החיבור, אירוע עם `state == "Connected"` ושלושת דגלי החיות true.
* **`wait_connected`.** מחזיר True בסשן דמו חי בתוך פסק הזמן.
* **עצירה נקייה.** `cancellation_event.set()` מסיים את הלולאה בלי להשאיר משימות דולפות.

---

## 📚 ראו גם

* [זרם אירועי מסחר](on_trade.md)
* [זרם רווח של פקודות פתוחות](on_opened_orders_profit.md)
* [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **חזרה אל:** [שיטות סטרימינג — סקירה](Streaming_Methods.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
