# זרם רווח של פקודות פתוחות

> טיקר P/L חי לפקודות פתוחות, שנשלח לפי טיימר — בתוספת צילום מצב החשבון.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.on_opened_orders_profit(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 העיקר בקצרה

* **מה זה.** כל `timer_period_milliseconds` הוא מפיק את ה־P/L הצף הנוכחי של כל פקודה פתוחה.
* **למה זה נחוץ.** P/L צף בזמן אמת בלי סקר — לוחות סיכון, לוגיקת גרירה/יציאה.
* **מתי להשתמש.** ניטור P/L חי ואוטומציה של יעד רווח. הפעילו אותו עם `cancellation_event`.

---

## 🎯 מטרה

* רווח חי לכל פקודה
* שליטה במרווח הפליטה
* צילום מצב החשבון לצד כל עדכון

---

## חתימת המתודה

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**הודעת Payload:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | באיזו תדירות נפלטים עדכונים. ברירת מחדל 1000. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לעצור את הזרם. |

---

## ⬆️ פלט — מחולל async של `OnOpenedOrdersProfitData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | קבוצת אירועים |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | פקודות פתוחות עם P/L חי |

כל `OnOpenedOrdersProfitOrderInfo` נושא את `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit` ו־`type` (`SUB_ORDER_OPERATION_TYPE`).

---

## 🧱 enum קשורים (מ־proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — שדה `type`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `OrderProfit` | 0 | קבוצת עדכון רווח |
| `OrderUpdate` | 1 | שינוי במחזור החיים של הפקודה |

### `SUB_ORDER_OPERATION_TYPE` — `type` של הפקודה

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | קניית שוק |
| `SUB_OP_SELL` | 1 | מכירת שוק |
| `SUB_OP_BUYLIMIT` | 2 | קנייה בלימיט |
| `SUB_OP_SELLLIMIT` | 3 | מכירה בלימיט |
| `SUB_OP_BUYSTOP` | 4 | קנייה בסטופ |
| `SUB_OP_SELLSTOP` | 5 | מכירה בסטופ |

> גישה דרך `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` ו־
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 הערות וטיפים

* **שדה הרווח הוא `order_profit`** (לא `profit`) בפריטים האלה.
* **מונע בטיימר.** העדכונים מגיעים לפי `timer_period_milliseconds`, בלי תלות בטיקים — כך מקבלים עדכוני P/L גם בין שינויי מחיר.
* **אותו enum פעולה כמו ב־[on_trade](on_trade.md).** ה־`type` של הפקודה הוא `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **עובד בשוק סגור** (הוא מעריך מחדש את הפקודות הנוכחיות לפי טיימר), אם כי ה־P/L לא יזוז בלי שינויי מחיר.
* **תמיד העבירו `cancellation_event`** וקראו ל־`.set()` כדי לעצור — ראו [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 דוגמאות שימוש

### 1) P/L חי לכל פקודה

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) התראה על הפסד צף כולל

עצרו והתריעו כשה־P/L הצף המצטבר חוצה מגבלה.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"צף: {total:+.2f}")
        if total <= max_loss:
            print(f"[ALERT] צף {total:.2f} <= {max_loss} — הפחיתו סיכון!")
            cancel.set()
            break
```

### 3) סגירת פקודה כשהיא מגיעה ליעד רווח

עקבו אחרי הזרם וסגרו את ה־ticket ברגע שהרווח שלו מגיע ליעד.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} הגיע ל־{target:.2f} -> נסגר")
                cancel.set()
                return
```

---

## ⚠️ בעיות נפוצות

* **השדה הוא `order_profit`.** לא `profit` — `AttributeError` נפוץ.
* **בלי ביטול = דליפה.** עצרו עם `cancellation_event` שאתם קוראים לו `.set()`.
* **פעולה בתוך הלולאה.** סגירה/שינוי מתוך הזרם תקינים, אבל שמרו על עבודה קלה לכל טיק.
* **בלי פקודות פתוחות.** כשאין דבר פתוח, `opened_orders_with_profit_updated` ריק.

---

## 🧪 הצעות לבדיקה

* **עם פקודות פתוחות.** כל עדכון מפרט את ה־tickets הפתוחים שלכם; `order_profit` זז עם המחיר.
* **סכום.** סכום `order_profit` תואם בקירוב ל־`equity − balance` מ־[account_summary](../1. Account_Information/account_summary.md).
* **עצירה נקייה.** `cancellation_event.set()` מסיים את הלולאה בלי להשאיר משימות דולפות.

---

## 📚 ראו גם

* [זרם tickets של פקודות פתוחות](on_opened_orders_tickets.md)
* [זרם אירועי מסחר](on_trade.md)
* [סיכום חשבון](../1. Account_Information/account_summary.md)
* [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **חזרה אל:** [שיטות סטרימינג — סקירה](Streaming_Methods.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
