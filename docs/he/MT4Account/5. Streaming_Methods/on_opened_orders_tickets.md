# זרם tickets של פקודות פתוחות

> זרם תקופתי של רשימות ה־ticket הפתוחות החיות — פוזיציות ופקודות ממתינות.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.on_opened_orders_tickets(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 העיקר בקצרה

* **מה זה.** heartbeat קל: כל `pull_interval_milliseconds` הוא מפיק את הרשימות הנוכחיות של tickets של פוזיציות פתוחות ופקודות ממתינות.
* **למה זה נחוץ.** ניטור זול של "מה פתוח עכשיו?" בלי למשוך את פרטי הפקודה המלאים.
* **מתי להשתמש.** זיהוי שינוי וחיות. לפרטים מלאים משכו את [opened_orders](../2. Orders_History/opened_orders.md) כשמשהו משתנה.

---

## 🎯 מטרה

* רשימות ticket נפרדות לפוזיציות ולממתינות
* מרווח דגימה בצד השרת
* מטען מינימלי ללולאות ניטור

---

## חתימת המתודה

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**הודעת Payload:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | באיזו תדירות השרת דוגם את רשימות ה־ticket. ברירת מחדל 500. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לעצור את הזרם. |

---

## ⬆️ פלט — מחולל async של `OnOpenedOrdersTicketsData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | tickets של פוזיציות פתוחות (פקודות שוק) |
| `pending_order_tickets` | `list[int]` | tickets של פקודות ממתינות |
| `server_time` / `server_time_utc` | `datetime` | זמן הדגימה (שרת / UTC) |

---

## 🧩 הערות וטיפים

* **פוזיציות וממתינות מפוצלות כאן** — בניגוד לקריאה החד־פעמית [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md), שמחזירה רשימה שטוחה אחת.
* **כווננו את `pull_interval_milliseconds`.** 500 ms מגיב מהר; העלו אותו (למשל 2000) כדי להפחית רעש באסטרטגיות איטיות.
* **משכו פרטים בשינוי.** כשקבוצת tickets משתנה, קראו פעם אחת ל־[opened_orders](../2. Orders_History/opened_orders.md) — אל תזרימו פרטים מלאים.
* **תמיד העבירו `cancellation_event`** וקראו ל־`.set()` כדי לעצור — ראו [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **ה־heartbeat הזה עובד גם בשוק סגור** (הוא דוגם מצב נוכחי, לא טיקים).

---

## 🔗 דוגמאות שימוש

### 1) heartbeat של tickets פתוחים

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"פוזיציות={list(ev.position_tickets)} ממתינות={list(ev.pending_order_tickets)}")
```

### 2) זיהוי פוזיציות שנפתחו / נסגרו

השוו דגימות עוקבות ופעלו רק בשינוי.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("נפתחו:", now - prev, "נסגרו:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) תגובה כשמופיעה פקודה ממתינה

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ בעיות נפוצות

* **מזהים בלבד.** אין כאן מחירים/רווח — משכו את [opened_orders](../2. Orders_History/opened_orders.md) לפרטים.
* **בלי ביטול = דליפה.** עצרו עם `cancellation_event` שאתם קוראים לו `.set()`.
* **פשרת המרווח.** `pull_interval_milliseconds` קטן מדי מייצר רעש; גדול מדי מאחר — כווננו לפי הצורך.

---

## 🧪 הצעות לבדיקה

* **פקודות קיימות.** עם פקודות פתוחות, `position_tickets` תואם לקריאה החד־פעמית [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md).
* **זיהוי שינוי.** פתחו ואז סגרו פקודה וודאו שההפרש מדווח פעם אחת על פתיחה ופעם אחת על סגירה.
* **עצירה נקייה.** `cancellation_event.set()` מסיים את הלולאה בלי להשאיר משימות דולפות.

---

## 📚 ראו גם

* [tickets של פקודות פתוחות](../2. Orders_History/opened_orders_tickets.md)
* [זרם רווח של פקודות פתוחות](on_opened_orders_profit.md)
* [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **חזרה אל:** [שיטות סטרימינג — סקירה](Streaming_Methods.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
