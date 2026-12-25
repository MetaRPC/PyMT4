# זרם אירועי מסחר

> זרם async חי של אירועי מסחר — פקודות שנפתחו, עודכנו והוסרו.

**מידע API:**

* **API ברמה נמוכה:** `MT4Account.on_trade(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 העיקר בקצרה

* **מה זה.** מחולל async שמופעל בכל פעם שמחזור החיים של פקודה משתנה — חדשה, שונתה, נסגרה/הוסרה.
* **למה זה נחוץ.** כדי להגיב מיד לפעילות פקודות (ניטורים, מעתיקים, לוחות מחוונים) במקום לבצע סקר.
* **מתי להשתמש.** כל לוגיקה מונחית־אירועים סביב פקודות. הפעילו אותו עם `cancellation_event`.

---

## 🎯 מטרה

* אירועי פקודה חדשה / מעודכנת / שהוסרה
* סוג פעולה לכל פקודה (`SUB_OP_*`)
* סוג קבוצת אירועים (רווח מול עדכון)
* צילום מצב החשבון לצד כל אירוע

---

## חתימת המתודה

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OnTradeRequest {}
```

**הודעת Payload:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // לכל פריט יש previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לעצור את הזרם. |

---

## ⬆️ פלט — מחולל async של `OnTradeData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | קבוצת אירועים (רווח מול עדכון) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | פקודות שנפתחו/הוצבו זה עתה |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | פקודות שהשתנו (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | פקודות שנסגרו / נמחקו |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | פקודות שעברו להיסטוריה |

כל `OnTradeOrderInfo` נושא את `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit` ו־`type` (`SUB_ORDER_OPERATION_TYPE`).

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 הערות וטיפים

* **ארבעה דליים לכל אירוע.** `event_data` מפצל שינויים ל־`new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — עברו על אלה שמעניינים אתכם.
* **עדכונים נושאים לפני/אחרי.** לכל פריט ב־`updated_orders` יש `.previous` ו־`.current` (שניהם `OnTradeOrderInfo`) — השוו ביניהם כדי לראות בדיוק מה השתנה (למשל SL/TP).
* **enum פעולת הפקודה שונה ממסחר.** הסטרימינג משתמש ב־`SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`), לא ב־`OC_OP_*` שמשמש את [order_send](../4. Trading_Operations/order_send.md) — אותן פעולות, enum שונה.
* **תמיד העבירו `cancellation_event`** וקראו ל־`.set()` כדי לעצור — ראו [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **אין אירועים בלי פעילות.** אם שום דבר לא נסחר, שום דבר לא מופק — השתמשו בtimeout כשאתם מצפים לשקט.

---

## 🔗 דוגמאות שימוש

### 1) רישום פקודות חדשות

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[NEW] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} במחיר {o.open_price:.5f}")
```

### 2) מעקב אחר שינויי SL/TP

השתמשו בזוג `previous`/`current` כדי לדווח בדיוק מה זז.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[MOD] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) הפעלת callback בכל סגירה

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ בעיות נפוצות

* **enum שגוי.** פעולות הפקודה כאן הן `SUB_OP_*`, לא `OC_OP_*` — ערבוב ביניהן גורם לאי־התאמה שקטה.
* **בלי ביטול = דליפה.** תמיד עצרו את הזרם עם `cancellation_event` שאתם קוראים לו `.set()`.
* **תקופות שקטות.** אין פעילות מסחר → אין אירועים; אל תיחסמו לנצח, השתמשו בtimeout.
* **עדכונים דורשים לפני/אחרי.** השוו `previous` מול `current` במקום להניח מה השתנה.

---

## 🧪 הצעות לבדיקה

* **שוק פתוח.** פתחו ואז סגרו פקודה של 0.01 בזמן הרשמה — תראו אותה ב־`new_orders` ואז ב־`removed_orders`.
* **שינוי.** שנו את ה־SL של פקודה וודאו שהיא מופיעה ב־`updated_orders` עם `previous`/`current` שונים.
* **עצירה נקייה.** `cancellation_event.set()` מסיים את ה־`async for` בלי להשאיר משימות דולפות.

---

## 📚 ראו גם

* [זרם טיקים של סימבול](on_symbol_tick.md)
* [זרם רווח של פקודות פתוחות](on_opened_orders_profit.md)
* [שליחת פקודה](../4. Trading_Operations/order_send.md)
* [ניהול זרמי gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **חזרה אל:** [שיטות סטרימינג — סקירה](Streaming_Methods.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
