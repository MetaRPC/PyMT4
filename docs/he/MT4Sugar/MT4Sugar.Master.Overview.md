# MT4Sugar — סקירה כללית

> ה־**API ברמה גבוהה**: פעולות בשורה אחת, SL/TP לפי פיפים, חישוב גודל לפי סיכון, סטופים נגררים, מעקבים וממתינים. נקודת ההתחלה הטובה ביותר לרוב האסטרטגיות.

`MT4Sugar` היא **שכבה 3**. היא יושבת מעל [`MT4Service`](../MT4Service/MT4Service.Overview.md) והופכת פעולות גולמיות לפעולות נוחות בשורה אחת: מעבירים סימבול, לוטים, פיפים ומחירים, והיא מטפלת בנרמול, במיפוי enum ובתשתית.

```
MT4Sugar    (HIGH)   פעולות בשורה אחת, חישוב גודל לפי סיכון, סטופ נגרר, מעקבים  ← אתם כאן
MT4Service  (MID)    מעטפת נוחה מעל MT4Account
MT4Account  (LOW)    gRPC / protobuf גולמי
```

קבלו מופע מ־service מחובר:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← ה־API ברמה גבוהה

    # פעולות בשורה אחת:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` תומך גם ב־`async with` לשימוש בתחום מוגדר.

---

## 🚦 קבוצות מתודות

* **[1. ברירות מחדל לחיבור](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. מחירים וציטוטים](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. חישובי סימבול ונרמול](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. חישוב גודל לפי סיכון](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. פתיחת פקודות](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. ניהול פקודות](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. סטופ נגרר / נקודת איזון](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. מעקבים וממתינים](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. מידע על פקודה וחשיפה](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 מוסכמות

* **פיפים, לא points.** SL/TP ומרחקים מבוטאים ב־**פיפים** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar ממיר למחירים לפי גודל הפיפ של הסימבול.
* **`lots` מועבר רק כפרמטר עם שם** במתודות הפתיחה (`buy_market("EURUSD", lots=0.01)`).
* **הנרמול אוטומטי.** לוטים מותאמים לצעד הנפח, ומחירים לספרות העשרוניות של הסימבול.
* **ברירות מחדל.** `set_defaults(...)` מגדיר סימבול/magic/deviation/risk ברירת מחדל לשימוש חוזר בין קריאות; `with_defaults(...)` הוא דריסה בתחום מוגדר.
* **שגיאות** מעלות תת־מחלקות של `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — ראו את [מדריך קודי החזרה](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## ראו גם

* [MT4Service — סקירה](../MT4Service/MT4Service.Overview.md)
* [MT4Account — סקירה כללית](../MT4Account/MT4Account.Master.Overview.md)
* [מדריך קודי החזרה](../All_Guides/RETURN_CODES_REFERENCE.md)
* [ניהול gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
