# מספרי Ticket של פקודות פתוחות

> רק מספרי ה־ticket של פקודות פתוחות כרגע — הדרך הזולה ביותר לסקר "מה פתוח עכשיו".

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.opened_orders_tickets(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 העיקר בקצרה

* **מה זה.** רשימה שטוחה של מספרי ticket פתוחים — בלי מחירים, בלי רווח, רק מזהים.
* **למה זה נחוץ.** Payload מינימלי לבדיקות בתדירות גבוהה של "האם משהו פתוח / האם זה השתנה?".
* **מתי להשתמש.** בלולאות סקר. כשצריך את הפרטים עצמם, קראו ל־[opened_orders](opened_orders.md).

---

## 🎯 מטרה

* Payload מינימלי — מזהי ticket בלבד
* זול לקריאה בלולאה צפופה
* שילוב עם [opened_orders](opened_orders.md) כדי למשוך פירוט רק כשמשהו השתנה

---

## חתימת המתודה

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**הודעת Payload:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // מספרי ticket של פקודות פתוחות (שוק + ממתינות)
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OpenedOrdersTicketsData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `tickets` | `list[int]` | מספרי ticket של כל הפקודות הפתוחות (שוק + ממתינות) |

---

## 🧩 הערות וטיפים

* **רשימה שטוחה אחת.** בניגוד למתודת ההזרמה [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (שמפצלת פוזיציות מממתינות), כאן מוחזרת רשימת `tickets` אחת שמכסה את שתיהן.
* **חישובי קבוצות עוזרים.** המירו ל־`set` כדי להשוות לסקר הקודם ולזהות מה נפתח או נסגר.
* **משכו פירוט רק בשינוי.** סקרו את המתודה הזו; כשהקבוצה משתנה, קראו פעם אחת ל־[opened_orders](opened_orders.md) כדי לקבל את הפרטים החדשים — זול בהרבה ממשיכת פירוט מלא בכל טיק.

---

## 🔗 דוגמאות שימוש

### 1) האם משהו פתוח?

בדיקה מהירה אם יש פקודות פתוחות או חשיפה.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) זיהוי פתיחה / סגירה בין סקרים

השוו שתי תמונות מצב כדי להגיב רק כשקבוצת הפקודות הפתוחות משתנה.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("נפתחו:", sorted(opened))
        if closed:
            print("נסגרו:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) סקר זול, משיכת פירוט בשינוי

משכו פירוט מלא של הפקודות רק כשקבוצת ה־ticket באמת משתנה.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # קריאה מפורטת אחת, רק כשצריך
        print(f"כרגע {len(details.order_infos)} פקודה/ות פתוחה/ות")
        return now, details
    return now, None
```

---

## ⚠️ בעיות נפוצות

* **מזהים בלבד.** אין כאן מחירים, SL/TP או רווח — אל תקבלו החלטות סיכון מהקריאה הזו לבדה.
* **שוק וממתינות מעורבבים.** הרשימה לא אומרת אילו ticket מולאו ואילו ממתינים; השתמשו ב־[opened_orders](opened_orders.md) לשם כך.
* **ריק כשאין פוזיציות.** אין פקודות פתוחות → רשימת `tickets` ריקה.

---

## 🧪 הצעות לבדיקה

* **חשבון ללא פוזיציות.** `tickets` ריק.
* **אחרי פתיחת פקודה.** ה־ticket החדש מופיע ב־`tickets` ותואם ל־ticket שהחזירה [order_send](../4. Trading_Operations/order_send.md).
* **לוגיקת השוואה.** פתחו ואז סגרו פקודה בין שני סקרים וודאו שמזהה השינויים מדווח פעם אחת כפתיחה ופעם אחת כסגירה.

---

## 📚 ראו גם

* [פקודות פתוחות](opened_orders.md)
* [היסטוריית פקודות](orders_history.md)
* [הזרמת מספרי Ticket של פקודות פתוחות](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **חזרה אל:** [פקודות והיסטוריה — סקירה](Orders_History.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
