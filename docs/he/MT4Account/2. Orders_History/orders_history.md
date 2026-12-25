# היסטוריית פקודות

> פקודות סגורות (היסטוריות) בטווח זמן, עם עימוד ומצב מיון — יומן העסקאות שלכם.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.orders_history(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 העיקר בקצרה

* **מה זה.** רשימת הפקודות הסגורות בחלון זמן, כל אחת עם מחיר וזמן פתיחה/סגירה ורווח ממומש.
* **למה זה נחוץ.** דיווח, ניתוח P/L, סטטיסטיקת שיעור הצלחה, אימות אסטרטגיה.
* **מתי להשתמש.** אחרי סשנים, או בכל פעם שבודקים מה באמת קרה.

---

## 🎯 מטרה

* פקודות סגורות בטווח תאריכים
* מחיר פתיחה/סגירה, זמן פתיחה/סגירה ורווח ממומש לכל פקודה
* עימוד להיסטוריות גדולות (`total_count`, `next_page_token`)
* בחירת סדר המיון

---

## חתימת המתודה

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה (שדות עיקריים):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // תחילת החלון
  Timestamp input_to = 3;          // סוף החלון
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**הודעת Payload:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // איות ב־proto (s אחת)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | סדר המיון; ברירת המחדל היא `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, אופציונלי | תחילת החלון (UTC). |
| `to_time` | datetime, אופציונלי | סוף החלון (UTC). |
| `page_number` | int, אופציונלי | אינדקס עמוד שמתחיל ב־0. |
| `items_per_page` | int, אופציונלי | גודל העמוד. |
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OrdersHistoryData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | הפקודות הסגורות בעמוד זה |
| `total_count` | `int` | סך הפקודות שתואמות לשאילתה (על פני כל העמודים) |
| `next_page_token` | `str` | token/סמן לעמוד הבא (אם מעמדים לפי token) |

כל `HistoryOrderInfo` (מוסיף שדות סגירה למבנה של פקודה פתוחה):

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `ticket` | `int` | ticket של הפקודה |
| `symbol` | `str` | סימבול |
| `order_type` | `OpenedOrderType` (`int`) | פעולה (`OO_OP_*`) |
| `lots` | `float` | נפח |
| `open_price` / `close_price` | `float` | מחיר כניסה / יציאה |
| `stop_loss` / `take_profit` | `float` | מחיר SL / TP (0 אם לא הוגדר) |
| `profit` | `float` | רווח ממומש (בלי swap/עמלה) |
| `swap` / `commision` | `float` | עלויות (שימו לב לאיות ב־proto: `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | זמן כניסה / יציאה |
| `magic_number` | `int` | מזהה Expert/magic |
| `comment` | `str` | הערת הפקודה |

---

## 🧱 enum קשורים (מ־proto)

### `EnumOrderHistorySortType` — קלט `sort_mode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | לפי זמן פתיחה, בסדר עולה |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | לפי זמן פתיחה, בסדר יורד |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | לפי זמן סגירה, בסדר עולה |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | לפי זמן סגירה, בסדר יורד (ברירת מחדל) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | לפי מזהה ticket, בסדר עולה |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | לפי מזהה ticket, בסדר יורד |

> `order_type` משתמש באותו enum `OpenedOrderType` (`OO_OP_*`) כמו [opened_orders](opened_orders.md).

---

## 🧩 הערות וטיפים

* **הגבילו את החלון.** העבירו גם את `from_time` וגם את `to_time`; השמטה שלהם מחזירה את עמוד ברירת המחדל של כל ההיסטוריה.
* **`total_count` מניע את העימוד.** זהו מספר ההתאמות המלא — עברו על העמודים כל עוד `page_number * items_per_page < total_count`.
* **התוצאה נטו לכל עסקה** היא `profit + swap + commision` (העלויות בדרך כלל שליליות).
* **רשומות יתרה/אשראי.** כמו בפקודות פתוחות, `OO_OP_BALANCE`/`OO_OP_CREDIT` יכולות להופיע — דלגו עליהן בסטטיסטיקת עסקאות.
* **העדיפו את [trade_stats](../1. Account_Information/trade_stats.md) ליחסים.** היא מחשבת עבורכם מקדם רווח, שיעור הצלחה וירידות מהשיא; השתמשו ב־`orders_history` כשצריך את השורות הגולמיות.

---

## 🔗 דוגמאות שימוש

### 1) 30 הימים האחרונים — טבלת עסקאות סגורות

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} פקודה/ות סגורה/ות ב־{days} ימים")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  נטו={net:+.2f}")
```

### 2) P/L ממומש ושיעור הצלחה לחלון

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} עסקאות | ממומש {realized:+.2f} | שיעור הצלחה {wr:.1f}%")
    return realized
```

### 3) מעבר על היסטוריה ארוכה

השתמשו ב־`total_count` + `items_per_page` כדי לעבור על כל עמוד.

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"נאספו {len(out)} / {res.total_count} פקודות")
    return out
```

---

## ⚠️ בעיות נפוצות

* **העלויות נפרדות.** `profit` אינו כולל `swap`/`commision` — הוסיפו אותם כדי לקבל את הנטו האמיתי.
* **חלון נדרש לתוצאות משמעותיות.** בלי `from_time`/`to_time` מתקבל עמוד ברירת המחדל, לא "הכול".
* **גבולות עימוד.** עצרו כשאספתם `total_count` (או כשעמוד חוזר ריק) כדי להימנע מלולאה אינסופית.
* **איות ב־proto:** `commision` (s אחת).

---

## 🧪 הצעות לבדיקה

* **חלון ידוע.** בחשבון דמו עם היסטוריה, `len(orders_info) <= total_count` וחותמות הזמן נופלות בתוך `[from_time, to_time]`.
* **סבב מלא.** פתחו ואז סגרו פקודה, ואז שאלו חלון שמכסה את עכשיו — ה־ticket מופיע עם `close_time` ו־`profit` ממומש.
* **עימוד.** כש־`items_per_page` קטן מ־`total_count`, חיבור העמודים שווה לקבוצה המלאה בלי כפילויות.

---

## 📚 ראו גם

* [פקודות פתוחות](opened_orders.md)
* [מספרי Ticket של פקודות פתוחות](opened_orders_tickets.md)
* [סטטיסטיקת מסחר](../1. Account_Information/trade_stats.md)

* **חזרה אל:** [פקודות והיסטוריה — סקירה](Orders_History.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
