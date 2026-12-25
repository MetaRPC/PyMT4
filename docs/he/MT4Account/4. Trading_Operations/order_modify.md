# שינוי פקודה

> שינוי ה־SL, ה־TP, מחיר הפקודה הממתינה או מועד התפוגה של פקודה קיימת.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.order_modify(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 העיקר בקצרה

* **מה זה.** מעדכנת SL/TP (ולפקודות ממתינות גם את מחיר הכניסה / מועד התפוגה) של פקודה שכבר קיימת.
* **למה זה נחוץ.** כדי לנהל פקודות חיות בלי לסגור אותן — סטופ נגרר, נקודת איזון, תמחור מחדש של ממתינות.
* **מתי להשתמש.** בכל פעם שמתאימים הגנה או מחיר של פקודה ממתינה. `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` של MT4Sugar עוטפות את המתודה הזו.

---

## 🎯 מטרה

* שינוי SL / TP בפקודה חיה
* תמחור מחדש של פקודה ממתינה
* עדכון מועד התפוגה של פקודה ממתינה

---

## חתימת המתודה

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // מחיר פקודה ממתינה
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (וגם new_expiration_utc)
}
```

**הודעת Payload:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `order_ticket` | `int` | ticket לשינוי. |
| `new_price` | float, אופציונלי | מחיר חדש לפקודה ממתינה (מתעלמים ממנו בפקודות שוק שמולאו). |
| `new_stop_loss` | float, אופציונלי | מחיר SL חדש. |
| `new_take_profit` | float, אופציונלי | מחיר TP חדש. |
| `new_expiration` | datetime, אופציונלי | מועד תפוגה חדש (פקודות ממתינות). |
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OrderModifyData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True אם השינוי הוחל |

> בכישלון הקריאה זורקת `ApiExceptionMT4` — למשל `ERR_INVALID_STOPS` (130) כש־SL/TP קרוב מדי, או `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) כששום דבר לא השתנה או שהפקודה קרובה מדי לשוק.

---

## 🧩 הערות וטיפים

* **מחירים, לא פיפים.** `new_stop_loss` / `new_take_profit` הם מחירים מוחלטים — המירו מפיפים בעצמכם (או השתמשו ב־`modify_sl_tp_by_pips` של MT4Sugar).
* **העבירו רק את מה שמשתנה.** ספקו רק את השדות שרוצים לעדכן; השאירו את השאר `None`.
* **כבדו את רמת הסטופים.** SL/TP חדשים חייבים להיות לפחות `TradeStopsLevel` נקודות מהמחיר ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **ממתינה מול שוק.** `new_price`/`new_expiration` רלוונטיים רק לפקודות ממתינות; בפקודות שוק שמולאו, שנו SL/TP.
* **פעולה בלי שינוי היא שגיאה אצל חלק מהברוקרים.** שליחה של ערכים שלא השתנו עלולה לזרוק במקום להצליח בשקט — קראו רק כשמשהו באמת משתנה.

---

## 🔗 דוגמאות שימוש

### 1) הגדרת SL ו־TP לפקודה

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("שונה" if res.order_was_modified else "אין שינוי")
    return res.order_was_modified
```

### 2) סטופ נגרר (הזזת SL בלבד)

העלו את הסטופ בלונג כשהמחיר מתקדם — צעד גרירה אחד.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # עבור BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) תמחור מחדש של פקודה ממתינה

הזיזו BUY LIMIT שממתין לרמה חדשה.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ בעיות נפוצות

* **מחירים מוחלטים.** SL/TP/מחיר הם מחירים, לא מרחקים — חשבו אותם לפני הקריאה.
* **סטופים קרובים מדי.** הפרה של `TradeStopsLevel` זורקת `ERR_INVALID_STOPS` (130).
* **קריאות בלי שינוי.** שליחה חוזרת של ערכים זהים עלולה לזרוק (`ERR_TRADE_MODIFY_DENIED` 145 / אין תוצאה) — הגנו מפני זה.
* **חריגות, לא קודים.** כישלונות זורקים `ApiExceptionMT4`; עטפו ב־`try/except`.

---

## 🧪 הצעות לבדיקה

* **מסלול תקין (שוק פתוח).** שינוי SL/TP של פקודה פתוחה מחזיר `order_was_modified == True` והערכים החדשים מופיעים ב־[opened_orders](../2. Orders_History/opened_orders.md).
* **SL קרוב מדי.** סטופ בתוך `TradeStopsLevel` זורק `ERR_INVALID_STOPS` (130).
* **בלי שינוי.** החלה חוזרת של אותו SL/TP מחזירה False או זורקת — ודאו שהקוד שלכם סובל את שני המקרים.

---

## 📚 ראו גם

* [שליחת פקודה](order_send.md)
* [סגירה / מחיקה של פקודה](order_close_delete.md)
* [פקודות פתוחות](../2. Orders_History/opened_orders.md)

* **חזרה אל:** [פעולות מסחר — סקירה](Trading_Operations.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
