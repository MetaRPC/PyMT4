# פקודות פתוחות

> כל פקודה פתוחה כרגע (שוק **וגם** ממתינה) עם פירוט מלא, בסדר המיון שתבחרו.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.opened_orders(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 העיקר בקצרה

* **מה זה.** הרשימה המלאה של הפקודות הפעילות בחשבון — פוזיציות שוק ופקודות ממתינות שממתינות למילוי — כל אחת עם מחיר, SL/TP, רווח, magic וזמנים.
* **למה זה נחוץ.** כדי לבדוק, לנהל או לסגור את החשיפה הנוכחית.
* **מתי להשתמש.** בכל פעם שצריך פרטי פקודה. אם צריך רק מספרי ticket, השתמשו ב־[opened_orders_tickets](opened_orders_tickets.md) (זול יותר).

---

## 🎯 מטרה

* כל פקודות השוק והפקודות הממתינות הפתוחות בקריאה אחת
* פירוט מלא לכל פקודה (מחיר, SL/TP, רווח, swap, magic)
* בחירת סדר המיון
* סינון בקוד לפי סימבול / magic / כיוון

---

## חתימת המתודה

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**הודעת Payload:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | סדר המיון; ברירת המחדל היא `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OpenedOrdersData`

`order_infos` — רשימה של `OpenedOrderInfo`:

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `ticket` | `int` | ticket של הפקודה |
| `symbol` | `str` | סימבול |
| `order_type` | `OpenedOrderType` (`int`) | פעולה (`OO_OP_*`) |
| `lots` | `float` | נפח |
| `open_price` | `float` | מחיר פתיחה / מחיר פקודה ממתינה |
| `stop_loss` / `take_profit` | `float` | מחיר SL / TP (0 אם לא הוגדר) |
| `profit` | `float` | רווח צף נוכחי |
| `swap` / `commision` | `float` | swap / עמלה (שימו לב לאיות ב־proto: `commision`) |
| `magic_number` | `int` | מזהה Expert/magic |
| `comment` | `str` | הערת הפקודה |
| `open_time` / `_utc` | `datetime` | זמן פתיחה (שרת / UTC) |
| `expiration_time` / `_utc` | `datetime` | מועד תפוגה של פקודה ממתינה |

---

## 🧱 enum קשורים (מ־proto)

### `EnumOpenedOrderSortType` — קלט `sort_mode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | לפי זמן פתיחה, בסדר עולה |
| `SORT_BY_OPEN_TIME_DESC` | 1 | לפי זמן פתיחה, בסדר יורד |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | לפי מזהה ticket, בסדר עולה |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | לפי מזהה ticket, בסדר יורד |

### `OpenedOrderType` — שדה `order_type`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | קניית שוק |
| `OO_OP_SELL` | 1 | מכירת שוק |
| `OO_OP_BUYLIMIT` | 2 | Buy Limit (ממתינה) |
| `OO_OP_SELLLIMIT` | 3 | Sell Limit (ממתינה) |
| `OO_OP_BUYSTOP` | 4 | Buy Stop (ממתינה) |
| `OO_OP_SELLSTOP` | 5 | Sell Stop (ממתינה) |
| `OO_OP_BALANCE` | 6 | רשומת יתרה (לא ניתנת למסחר) |
| `OO_OP_CREDIT` | 7 | רשומת אשראי (לא ניתנת למסחר) |

> ב־Python ניגשים לערכים דרך `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 הערות וטיפים

* **שוק וממתינות ברשימה אחת.** `order_type` מבדיל ביניהן: `OO_OP_BUY`/`OO_OP_SELL` הן פקודות שוק שמולאו; הווריאנטים `*LIMIT`/`*STOP` הן פקודות ממתינות שממתינות למילוי.
* **כיוון קנייה מול מכירה.** כיוון הקנייה = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; הערכים האי־זוגיים (1,3,5) הם כיוון המכירה.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** הן רשומות הנהלת חשבונות, לא פקודות למסחר — דלגו עליהן כשמסכמים חשיפה.
* **`profit` הוא רווח צף** ואינו כולל `swap`/`commision`; הוסיפו אותם כדי לקבל את עלות ההחזקה האמיתית.
* **איות ב־proto:** שדה העמלה הוא `commision` (s אחת) — השתמשו בו כפי שהוא.
* **חלופה קלה:** [opened_orders_tickets](opened_orders_tickets.md) מחזירה רק מספרי ticket לסקרים מהירים.

---

## 🔗 דוגמאות שימוש

### 1) טבלת פקודות פתוחות

הדפיסו תמונת מצב קריאה של כל מה שפתוח כרגע.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'סימבול':<8} {'Type':<10} {'Lots':>6} {'Price':>10} {'Profit':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"סה״כ רווח צף: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) רק הפקודות של הבוט שלי

סננו לפי `magic_number` כדי לבודד פקודות שאסטרטגיה מסוימת פתחה.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} פקודה/ות, נטו {floating:+.2f}")
    return mine
```

### 3) חשיפה נטו לכל סימבול

סכמו לוטים עם סימן לכל סימבול כדי לראות את החשיפה הכיוונית האמיתית (פקודות שוק בלבד).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "long" if lots > 0 else "short" if lots < 0 else "flat"
        print(f"{sym:<8} {lots:+.2f} לוטים ({'לונג' if lots > 0 else 'שורט' if lots < 0 else 'ללא פוזיציה'})")
    return dict(net)
```

---

## ⚠️ בעיות נפוצות

* **לפקודות ממתינות עדיין אין רווח.** פקודת `*LIMIT`/`*STOP` לא מולאה — ה־`profit` שלה הוא 0; אל תספרו אותה כחשיפה.
* **דלגו על רשומות יתרה/אשראי.** `OO_OP_BALANCE` / `OO_OP_CREDIT` מופיעות כאן אבל אינן עסקאות — הוציאו אותן מחישובי לוטים/חשיפה.
* **SL/TP של 0 פירושו "לא הוגדר"**, לא מחיר אפס.
* **תמונת מצב.** הרשימה משקפת את רגע הקריאה; השתמשו ב־[on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) כדי להגיב לשינויים בזמן אמת.

---

## 🧪 הצעות לבדיקה

* **חשבון ללא פוזיציות.** `order_infos` ריק; הטבלה מדפיסה סכום אפס בלי שגיאה.
* **עם פקודת שוק פתוחה.** ה־ticket החדש מופיע עם `order_type == OO_OP_BUY`/`OO_OP_SELL` ו־`open_price` סביר.
* **סינון לפי magic.** פתחו שתי פקודות עם magic שונים וודאו ש־`my_orders()` מחזירה רק את זו שתואמת.

---

## 📚 ראו גם

* [מספרי Ticket של פקודות פתוחות](opened_orders_tickets.md)
* [היסטוריית פקודות](orders_history.md)
* [שליחת פקודה](../4. Trading_Operations/order_send.md)

* **חזרה אל:** [פקודות והיסטוריה — סקירה](Orders_History.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
