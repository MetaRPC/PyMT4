# שליחת פקודה

> שליחת פקודת שוק או פקודה ממתינה — נקודת הכניסה ברמה הנמוכה לפתיחת עסקאות.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.order_send(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 העיקר בקצרה

* **מה זה.** פותחת פקודת שוק או מציבה פקודה ממתינה, עם SL/TP, הערה ו־magic אופציונליים.
* **למה זה נחוץ.** שליטה מלאה בכל שדה של הפקודה ברמה הנמוכה ביותר.
* **מתי להשתמש.** כשצריך שליטה גולמית. ל־SL/TP מבוססי פיפים, נרמול וגודל לפי סיכון, העדיפו את MT4Sugar (`buy_market`, `buy_limit`, …) שעוטפת את המתודה הזו.

---

## 🎯 מטרה

* פתיחת פקודות שוק (BUY / SELL)
* הצבת פקודות ממתינות (LIMIT / STOP)
* צירוף SL / TP, הערה ומספר magic
* הגדרת החלקה ומועד תפוגה לפקודה ממתינה

---

## חתימת המתודה

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (וגם expiration_utc)
}
```

**הודעת Payload:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `symbol` | `str` | שם הסימבול. |
| `operation_type` | `OrderSendOperationType` | קנייה/מכירה, שוק או ממתינה (ראו enum). |
| `volume` | `float` | לוטים. |
| `price` | float, אופציונלי | מחיר כניסה — **חובה לפקודות ממתינות**; לפקודות שוק אפשר להשמיט. |
| `slippage` | int, אופציונלי | החלקה מרבית בנקודות (פקודות שוק). |
| `stoploss` | float, אופציונלי | מחיר סטופ־לוס (0 / השמטה אם אין). |
| `takeprofit` | float, אופציונלי | מחיר טייק־פרופיט (0 / השמטה אם אין). |
| `comment` | str, אופציונלי | הערת הפקודה. |
| `magic_number` | int, אופציונלי | מזהה Expert/magic לסימון הפקודה. |
| `expiration` | datetime, אופציונלי | מועד תפוגה לפקודות ממתינות. |
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OrderSendData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `ticket` | `int` | ticket של הפקודה החדשה |
| `volume` | `float` | נפח שמולא / הוצב |
| `price` | `float` | מחיר מילוי (שוק) או מחיר ממתינה |
| `open_time` / `open_time_utc` | `datetime` | זמן פתיחה/הצבה (שרת / UTC) |

> בכישלון הקריאה זורקת `ApiExceptionMT4` — בדקו את `e.error.mql_error_int_code` / `e.error.mql_error_description` (ראו את [מדריך קודי החזרה](../../All_Guides/RETURN_CODES_REFERENCE.md)).

---

## 🧱 enum קשורים (מ־proto)

### `OrderSendOperationType` — קלט `operation_type`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | קניית שוק |
| `OC_OP_SELL` | 1 | מכירת שוק |
| `OC_OP_BUYLIMIT` | 2 | Buy Limit (ממתינה, מתחת למחיר) |
| `OC_OP_SELLLIMIT` | 3 | Sell Limit (ממתינה, מעל המחיר) |
| `OC_OP_BUYSTOP` | 4 | Buy Stop (ממתינה, מעל המחיר) |
| `OC_OP_SELLSTOP` | 5 | Sell Stop (ממתינה, מתחת למחיר) |

> גישה דרך `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 הערות וטיפים

* **שוק מול ממתינה.** `OC_OP_BUY`/`OC_OP_SELL` מתמלאות מיד (המחיר אופציונלי); הווריאנטים `*LIMIT`/`*STOP` ממתינים ו**דורשים** `price`.
* **מחירי SL/TP מוחלטים.** `stoploss`/`takeprofit` הם מחירים, לא מרחקי פיפים. כבדו את `TradeStopsLevel` של הסימבול ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) אחרת תקבלו `ERR_INVALID_STOPS` (130).
* **נרמלו קודם.** עגלו את `volume` ל־`VolumeStep` ואת המחירים ל־`Digits`; MT4Sugar עושה זאת אוטומטית.
* **סמנו עם `magic_number`.** כך מזהים אחר כך את הפקודות "שלי" ב־[opened_orders](../2. Orders_History/opened_orders.md).
* **מחזירה ticket** בהצלחה — אין `returned_code` מספרי (זה של MT5); שגיאות הן חריגות.

---

## 🔗 דוגמאות שימוש

> ⚠️ אלה מציבות **פקודות אמיתיות בחשבון המחובר (דמו)**. השתמשו ב־0.01 לוט ונקו אחרי כן.

### 1) פתיחת BUY בשוק

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"נפתח #{res.ticket} {res.volume} לוט @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL בשוק עם SL/TP, הערה ו־magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 20 פיפים מעל לשורט
    tp = round(q.bid - 0.0030, 5)   # 30 פיפים מתחת
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="מכירת דמו", magic_number=777,
    )
    print(f"נפתח #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) הצבת BUY LIMIT מתחת לשוק

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 30 פיפים מתחת ל־Ask הנוכחי
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"הוצב BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) שליחה עמידה עם טיפול בשגיאות

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("אין מספיק כסף")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP קרובים מדי למחיר")
        else:
            print(f"נדחה: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ בעיות נפוצות

* **פקודות ממתינות צריכות `price`.** השמטה שלו לפקודת `*LIMIT`/`*STOP` נכשלת.
* **SL/TP הם מחירים.** וחייבים לכבד את `TradeStopsLevel` — סטופים קרובים מדי זורקים `ERR_INVALID_STOPS` (130).
* **נפח/מחיר לא מנורמלים.** ערכים שאינם לפי צעד/ספרות הברוקר נדחים (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **דחיות הן חריגות**, לא קוד החזרה — תמיד עטפו קריאות מסחר ב־`try/except ApiExceptionMT4`.
* **נקו את הדמו.** סגרו את מה שפתחתם עם [order_close_delete](order_close_delete.md).

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (דמו).** BUY בשוק של 0.01 מחזיר `ticket` חיובי; ה־ticket מופיע ב־[opened_orders](../2. Orders_History/opened_orders.md).
* **סבב מלא.** פתחו ואז [order_close_delete](order_close_delete.md) את ה־ticket; הוא יוצא מ־`opened_orders`.
* **מסלול כישלון.** שלחו נפח גדול מדי וודאו `ApiExceptionMT4` עם `mql_error_int_code` סביר.

---

## 📚 ראו גם

* [שינוי פקודה](order_modify.md)
* [סגירה / מחיקה של פקודה](order_close_delete.md)
* [סגירה באמצעות פקודה נגדית](order_close_by.md)
* [פקודות פתוחות](../2. Orders_History/opened_orders.md)

* **חזרה אל:** [פעולות מסחר — סקירה](Trading_Operations.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
