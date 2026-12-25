# מתודות סינכרוניות מול אסינכרוניות — מתי להשתמש במה (Python)

> איך PyMT4 מריץ קוד: הספרייה **אסינכרונית מלכתחילה**, ואיך להפעיל אותה מסקריפט, ממחברת או מבוט.

---

## 🎯 בקצרה

**PyMT4 אסינכרונית לכל אורך הדרך.** כל מתודת רשת ב־`MT4Account`,
ב־`MT4Service` וב־`MT4Sugar` היא `async def`, וצריך להפעיל אותה עם `await` בתוך
לולאת אירועים של asyncio. **אין מעטפות רשת סינכרוניות שחוסמות את הריצה** — החלקים היחידים
שאינם אסינכרוניים הם כלי עזר מקומיים קטנים (הגדרות כמו `set_defaults`,
וחישובים טהורים כמו `breakeven_price`).

לכן "סינכרוני מול אסינכרוני" ב־PyMT4 מסתכם בשתי שאלות מעשיות:

1. **איך מריצים את לולאת האירועים?** — `asyncio.run(...)` בסקריפט, ו־`await` ישיר
   במחברת (ב־Jupyter/IPython הלולאה כבר רצה).
2. **ברצף או במקביל?** — קריאות `await` רגילות רצות אחת אחרי השנייה;
   `asyncio.gather` וזרמי `async for` מריצים עבודה במקביל.

---

## 🧭 איך בוחרים דפוס

| היבט | `await` ברצף | במקביל (`gather` / סטרימינג) |
|--------|--------------------|-----------------------------------|
| **חסימת תהליכון** | לא חוסם (`await` משחרר את הלולאה) | לא חוסם |
| **תפוקה** | פעולה אחת בכל פעם | הרבה פעולות / אירועים במקביל |
| **נתונים בזמן אמת** | ⚠️ פחות מתאים לזרמים רציפים | ✅ מתאים לזרמי טיק ומסחר |
| **פשטות** | הכי פשוט, קל לקריאה מלמעלה למטה | דורש תשומת לב לסדר ולביטול |
| **מתאים ל־** | סקריפטים, מחברות, משימות חד־פעמיות | בוטים, מסחר בכמה סימבולים, שירותים |

---

## ▶️ הרצה מסקריפט

השתמשו ב־`asyncio.run()` כדי להפעיל את הלולאה, ואז בצעו `await` בפנים:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"יתרה: {summary.account_balance}, שווי: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 הרצה ממחברת (Jupyter / IPython)

במחברת לולאת האירועים כבר רצה, ולכן עושים `await` ישירות — **אל** תקראו ל־
`asyncio.run()` (הקריאה תיכשל עם השגיאה "event loop is already running"):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 דפוסי עבודה במקביל

### 1. סטרימינג של נתוני שוק

טיקים מגיעים ברצף. קראו אותם עם `async for`, כדי שהלולאה לא תיתקע:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

לביטול ולניקוי ראו [ניהול זרמי gRPC](GRPC_STREAM_MANAGEMENT.md).

### 2. בקשות במקביל על כמה סימבולים

הריצו קריאות בלתי תלויות יחד עם `asyncio.gather`, במקום לחכות
להן אחת־אחת:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 סיכום

- כל מה שנוגע לרשת הוא `async` — תמיד עשו לו `await`.
- ב־**סקריפט**, עטפו את הקוד ב־`async def` והפעילו עם `asyncio.run()`.
- ב־**מחברת**, עשו `await` ישירות (הלולאה כבר קיימת).
- השתמשו ב־`asyncio.gather` וב־`async for` כשצריך עבודה במקביל או זרמים חיים.
