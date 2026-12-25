# סגירה / מחיקה של פקודה

> סגירת פקודת שוק (במלואה או חלקית) או מחיקת פקודה ממתינה — קריאה אחת לשתי הפעולות.

**מידע על ה־API:**

* **API ברמה נמוכה:** `MT4Account.order_close_delete(...)` (מוגדר ב־`package/MetaRpcMT4/mt4_account.py`)
* **שירות gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 העיקר בקצרה

* **מה זה.** סוגרת פקודת שוק שמולאה (כולה או חלקה) או מסירה פקודה ממתינה — השרת בוחר את הפעולה הנכונה לפי סוג הפקודה.
* **למה זה נחוץ.** כדי לצאת מפוזיציות, לקחת רווח חלקי או לבטל ממתינות.
* **מתי להשתמש.** לקיחת רווח/הפסד, יציאה מדורגת או ניקוי. `close` / `close_all` / `cancel_pendings` של MT4Sugar עוטפות את המתודה הזו.

---

## 🎯 מטרה

* סגירת פקודת שוק במלואה
* סגירה חלקית של פקודת שוק (העבירו `lots`)
* מחיקת פקודה ממתינה
* לדעת איזו פעולה התרחשה דרך `mode`

---

## חתימת המתודה

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**הודעת בקשה:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // נפח סגירה חלקית; השמיטו לסגירה מלאה
  double closing_price = 3;   // מחיר סגירה לפקודת שוק (אופציונלי)
  int32 slippage = 4;
}
```

**הודעת Payload:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // איזו פעולה התרחשה
  string history_order_comment = 2;
}
```

---

## 🔽 קלט

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `order_ticket` | `int` | ticket לסגירה או למחיקה. |
| `lots` | float, אופציונלי | לוטים לסגירה (חלקית); השמיטו כדי לסגור במלואה. |
| `closing_price` | float, אופציונלי | מחיר סגירה לפקודות שוק. |
| `slippage` | int, אופציונלי | החלקה מרבית בנקודות. |
| `deadline` | datetime, אופציונלי | מועד סיום מוחלט ב־UTC לקריאת ה־gRPC. |
| `cancellation_event` | asyncio.Event, אופציונלי | הגדירו כדי לבטל את הבקשה. |

---

## ⬆️ פלט — `OrderCloseDeleteData`

| שדה | טיפוס Python | תיאור |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | האם נסגרה פקודת שוק או נמחקה פקודה ממתינה |
| `history_order_comment` | `str` | הערת היסטוריה/סגירה שנוצרה |

---

## 🧱 enum קשורים (מ־proto)

### `OrderCloseDeleteMode` — שדה `mode`

| קבוע | ערך | משמעות |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | פקודת שוק נסגרה |
| `OCD_PENDING_ORDER` | 1 | פקודה ממתינה נמחקה |

> גישה דרך `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 הערות וטיפים

* **קריאה אחת, שתי פעולות.** אתם לא בוחרים סגירה מול מחיקה — השרת עושה זאת לפי סוג הפקודה ומדווח על כך ב־`mode`.
* **סגירה חלקית.** העבירו `lots` קטן מנפח הפקודה; השארית נשארת פתוחה כ־ticket נפרד.
* **מחיקת ממתינה מתעלמת מ־`lots`.** בפקודה ממתינה כל הפקודה מוסרת.
* **השוק חייב להיות פתוח** כדי לסגור פקודת שוק — סוף שבוע/שוק סגור זורק `ERR_MARKET_CLOSED` (132).
* **יציאות מרובות.** לסגירת פקודות רבות השתמשו ב־`close_all` / `cancel_pendings` של MT4Sugar במקום לולאה ידנית על המתודה הזו.

---

## 🔗 דוגמאות שימוש

### 1) סגירת פקודה במלואה

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "נסגרה פקודת שוק" if res.mode == 0 else "נמחקה פקודה ממתינה"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) סגירה חלקית (יציאה מדורגת)

סגרו חצי מפוזיציה, והשאירו את השאר לרוץ.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: נסגרו {half} לוט, השאר נשאר פתוח")
```

### 3) סגירת הכול בסימבול

משכו פקודות פתוחות, ואז סגרו כל ticket תואם.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"נסגר #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} נכשל: {e}")
```

---

## ⚠️ בעיות נפוצות

* **השוק סגור.** סגירת פקודת שוק כשהסשן סגור זורקת `ERR_MARKET_CLOSED` (132) — ממתינות בדרך כלל עדיין ניתנות למחיקה.
* **מגבלות סגירה חלקית.** `lots` חייב לכבד את צעד הנפח של הסימבול ולהיות ≤ נפח הפקודה.
* **חריגות, לא קודים.** כישלונות זורקים `ApiExceptionMT4`; עטפו ב־`try/except`.
* **כבר נסגרה.** סגירת ticket שכבר איננו זורקת — סבלו זאת בלולאות ניקוי.

---

## 🧪 הצעות לבדיקה

* **סבב מלא (שוק פתוח).** [order_send](order_send.md) ואז `order_close_delete` → `mode == OCD_MARKET_ORDER`; ה־ticket יוצא מ־[opened_orders](../2. Orders_History/opened_orders.md).
* **מחיקת ממתינה.** הציבו פקודה ממתינה ומחקו אותה → `mode == OCD_PENDING_ORDER`.
* **חלקית.** סגרו חלק מפוזיציה של 0.02 וודאו ששארית של 0.01 נשארת פתוחה.

---

## 📚 ראו גם

* [שליחת פקודה](order_send.md)
* [שינוי פקודה](order_modify.md)
* [סגירה באמצעות פקודה נגדית](order_close_by.md)

* **חזרה אל:** [פעולות מסחר — סקירה](Trading_Operations.Overview.md) · [MT4Account — סקירה כללית](../MT4Account.Master.Overview.md)
