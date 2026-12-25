# MT4Account — סקירה כללית

> עמוד אחד להתמצאות מהירה: לקוח gRPC ברמה נמוכה עבור MetaTrader 4. קפצו מכאן לכל סקירת קבוצה או למפרט מתודה.

`MT4Account` היא **שכבה 1** — קריאות gRPC/protobuf ישירות לשער הטרמינל של MT4. `MT4Service` (מעטפת עם טיפוסים) ו־`MT4Sugar` (עזרים ברמה גבוהה) בנויים מעליה.

היא חושפת **25 מתודות עיקריות** ב־5 קבוצות (בנוסף לעזרי חיבור וזרם). ל־MT4 יש רשימת פקודות אחת — אין פיצול לפוזיציות/עסקאות, עומק שוק, `order_check` או `order_calc_*` (אלה קיימים רק ב־MT5).

---

## 🚦 התחילו כאן — סקירות הסעיפים

* **[1. מידע על החשבון — סקירה](./1.%20Account_Information/Account_Information.Overview.md)**  
  תמונת מצב של החשבון ונתוני ביצועים: יתרה, שווי ומרג'ין, סטטיסטיקת מסחר, עקומת השווי וקיצוני P/L לא ממומש.
* **[2. פקודות והיסטוריה — סקירה](./2.%20Orders_History/Orders_History.Overview.md)**  
  פקודות פתוחות כרגע (שוק + ממתינות), רשימות ה־ticket שלהן, והיסטוריית פקודות סגורות.
* **[3. סימבולים וציטוטים — סקירה](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  רשימת סימבולים, ציטוטים חיים, היסטוריית נרות OHLC, פרמטרים לכל סימבול, ערך טיק, בחירה ב־Market Watch ואזור הזמן של השרת.
* **[4. פעולות מסחר — סקירה](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  שליחת פקודות שוק/ממתינות, שינוי SL/TP/מחיר, סגירה או מחיקה, וסגירה בפקודה נגדית.
* **[5. שיטות סטרימינג — סקירה](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  מחוללי async בזמן אמת: טיקים, אירועי מסחר, רשימות ticket ורווח של פקודות פתוחות.

---

## 🧭 קבוצות מתודות

| קבוצה | מתודות |
|-------|---------|
| מידע על החשבון | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| פקודות והיסטוריה | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| סימבולים וציטוטים | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| פעולות מסחר | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| שיטות סטרימינג | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 תבנית שימוש (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> כל מתודה היא `async` ויש להמתין לה עם `await`. שגיאות מופיעות כחריגות
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — ראו את
> [מדריך קודי החזרה](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## ראו גם

* [מדריך שימוש ב־ENUM](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [ניהול זרמי gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [סקירת MT4Service](../MT4Service/MT4Service.Overview.md) · [מדריך MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
