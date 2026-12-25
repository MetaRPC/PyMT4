# סגירה באמצעות פקודה נגדית

> סגירת פקודה באמצעות פקודה בכיוון הנגדי באותו סימבול — קיזוז גידור בפעולה אחת.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.order_close_by(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 העיקר בקצרה

* **מה זה.** סוגרת פקודה אחת באמצעות פקודה בכיוון הנגדי באותו סימבול, ומקזזת אותן זו מול זו.
* **למה זה נחוץ.** כדי לפרק גידור (קנייה ומכירה באותו סימבול) בפעולה אחת במקום לסגור כל רגל בנפרד.
* **מתי להשתמש.** כשמחזיקים פקודות נגדיות בסימבול אחד ורוצים לקזז אותן.

---

## 🎯 מטרה

* סגירה נגדית בין שני ticket בכיוונים הפוכים
* קיזוז גידור בקריאה אחת
* קבלת מחיר הסגירה / הרווח שנוצרו

---

## חתימת המתודה

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**הודעת Payload:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `ticket_to_close` | `int` | ה־ticket שיש לסגור. |
| `opposite_ticket_closing_by` | `int` | ה־ticket בכיוון הנגדי שמשמש לסגירה. |
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OrderCloseByData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `close_price` | `float` | המחיר שבו הסגירה הנגדית נסגרה |
| `profit` | `float` | רווח ממומש מהפעולה |
| `close_time` / `close_time_utc` | `datetime` | זמן סגירה (שרת / UTC) |

---

## 🧩 הערות וטיפים

* **שתי הרגליים חייבות להיות נגדיות ובאותו סימבול.** BUY ו־SELL באותו מכשיר; הסגירה הנגדית מקזזת אותן.
* **סדר ה־ticket חשוב.** `ticket_to_close` היא הפקודה שנסגרת; `opposite_ticket_closing_by` היא פקודת הנגד.
* **תמיכת הברוקר משתנה.** לא כל הברוקרים מאפשרים סגירה נגדית (וגם גידור חייב להיות מותר); הגדרות שאינן נתמכות זורקות `ApiExceptionMT4`.
* **חלופה:** סגרו כל רגל בנפרד עם [order_close_delete](order_close_delete.md) אם סגירה נגדית אינה זמינה.
* **השוק חייב להיות פתוח** — סשן סגור זורק `ERR_MARKET_CLOSED` (132).

---

## 🔗 דוגמאות שימוש

### 1) סגירת פקודה אחת באמצעות אחרת

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"נסגר #{ticket} באמצעות #{opposite}: רווח={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) קיזוז גידור בסימבול

מצאו קנייה ומכירה באותו סימבול וסגרו אותן זו מול זו.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"קוזז {symbol}: רווח={res.profit:+.2f}")
        return res
    print(f"אין זוג נגדי ב־{symbol}")
```

---

## ⚠️ בעיות נפוצות

* **חייב להיות זוג נגדי אמיתי.** אותו סימבול, כיוונים הפוכים — אחרת הקריאה נדחית.
* **ייתכן שהגידור כבוי.** ברוקרים שאוסרים גידור (או סגירה נגדית) זורקים `ApiExceptionMT4`; עברו ל־[order_close_delete](order_close_delete.md).
* **השוק סגור.** זורק `ERR_MARKET_CLOSED` (132) בסשן סגור.
* **חריגות, לא קודים.** עטפו ב־`try/except`.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (שוק פתוח, גידור מותר).** פתחו BUY ו־SELL של 0.01 בסימבול אחד, ואז `order_close_by` → שתיהן יוצאות מ־[opened_orders](../2. Orders_History/opened_orders.md).
* **לא נתמך.** בברוקר בלי גידור, ודאו שהקריאה זורקת במקום לא לעשות כלום בשקט.
* **שדות התוצאה.** `close_price` ו־`close_time` מאוכלסים בהצלחה.

---

## 📚 ראו גם

* [שליחת פקודה](order_send.md)
* [סגירה / מחיקה של פקודה](order_close_delete.md)
* [שינוי פקודה](order_modify.md)

* **חזרה אל:** [פעולות מסחר — סקירה](Trading_Operations.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
