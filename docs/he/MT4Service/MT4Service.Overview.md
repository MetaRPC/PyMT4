# MT4Service — סקירה

> **המעטפת ברמה הבינונית**: אותן פעולות כמו `MT4Account`, אבל עם חתימות Python נוחות יותר ותוצאות פרוסות.

`MT4Service` היא **שכבה 2**. היא עוטפת [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) שכבר מחובר, ו:

* מקבלת **ערכי enum כמחרוזות** (`timeframe="H1"`, `sort="open_desc"`) במקום קבועי protobuf,
* **פורסת** מכלי protobuf לרשימות Python רגילות,
* מקבלת **שמות מילות מפתח נוחים** (`side`, `lots`, `sl`, `tp`, `magic`) וממפה אותם לבקשה הגולמית,
* ממלאת **ברירות מחדל הגיוניות** (למשל חלון היסטוריה עבור `quote_history`).

פעולות בשורה אחת וחישוב גודל לפי סיכון נמצאים שכבה אחת למעלה ב־[`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (נגיש כ־`service.sugar`).

```
MT4Sugar    (HIGH)   פעולות בשורה אחת, חישוב גודל לפי סיכון, מעקבים
MT4Service  (MID)    מעטפת נוחה  ← אתם כאן
MT4Account  (LOW)    gRPC / protobuf גולמי
```

---

## 🚦 קבוצות מתודות

כל קבוצה מתועדת בעמוד אחד; עקבו אחר הקישורים.

* **[1. מידע על החשבון](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. פקודות והיסטוריה](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. סימבולים וציטוטים](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. פעולות מסחר](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** עזרי `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. שיטות סטרימינג](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 חיבור ומחזור חיים

`MT4Service` עוטפת `MT4Account`; אפשר להתחבר דרך כל אחד מהם.

| מתודה | תיאור |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | התחברות לפי שם שרת הברוקר. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | התחברות ל־host/port של הטרמינל. |
| `reconnect()` | הקמת הסשן מחדש. |
| `disconnect(delete=False)` | שחרור הסשן. |
| `get_headers()` | כותרות metadata הנוכחיות של gRPC. |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 המאפיין `sugar`

`service.sugar` מחזיר [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) מוכן הקשור לשירות זה — ה־API ברמה הגבוהה:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ עזרי מסחר — `MT4ServiceTrade`

עזרי הפקודות הנוחים נמצאים במחלקה נלווית קטנה, `MT4ServiceTrade`, הבנויה על `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="הבוט שלי")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

הם מתועדים ב־[4. פעולות מסחר](./4.%20Trading_Operations.md).

---

## ראו גם

* [MT4Account — סקירה ראשית](../MT4Account/MT4Account.Master.Overview.md)
* [מדריך MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [מדריך קודי החזרה](../All_Guides/RETURN_CODES_REFERENCE.md)
