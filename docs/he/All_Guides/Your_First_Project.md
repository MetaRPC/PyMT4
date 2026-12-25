# הפרויקט הראשון שלכם בתוך 10 דקות (Python)

> **התחלה מהירה מעשית** — צרו מאפס פרויקט מסחר עובד עם MetaTrader 4 ו־PyMT4.

---

## שלב 0: השגת מפתח ה־API

כדי להתחבר לנקודות הקצה של MetaRPC (`mt4.mrpc.pro:443`), השיגו את מפתח ה־API שלכם:
1. הירשמו בחינם בכתובת [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. צרו את אסימון ה־API שלכם בלוח הבקרה בכתובת [https://mrpc.pro/my](https://mrpc.pro/my).
3. הגדירו את האסימון בסביבה או בהגדרות החיבור.

---

## שלב 1: יצירת הפרויקט

צרו תיקייה חדשה לבוט המסחר שלכם:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

התקינו את החבילה:

```bash
pip install MetaRpcMT4
```

---

## שלב 2: כתיבת קוד המסחר

צרו את `main.py` והדביקו את התוכנית המלאה הבאה:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # יצירת Session ID ב־Connect והאימות מתבצעים אוטומטית
    account = MT4Account(
        user=12345678,            # חשבון ההתחברות שלכם ב־MT4
        password="your_password",   # סיסמת ה־MT4 שלכם
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # או המפתח שלכם מ־mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # שם שרת ה־MT4 של הברוקר שלכם
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"יתרה: {summary.account_balance}, שווי: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## שלב 3: הרצת התוכנית

הריצו את היישום:

```bash
python main.py
```

פלט צפוי (הערכים תלויים בחשבון שלכם):

```text
יתרה: 10000.00, שווי: 10000.00
```

---

## 🚀 הצעדים הבאים

מזל טוב! יצרתם בהצלחה חיבור gRPC ישיר ל־MetaTrader 4. בהמשך:
- עיינו ב־**[סטרימינג gRPC](GRPC_STREAM_MANAGEMENT.md)** כדי להאזין לטיקים חיים.
- בדקו את **[עיון ה־API](../MT4Account/MT4Account.Master.Overview.md)** לכל 18 מתודות הליבה של הטרמינל.
- למדו על ניהול סיכונים ברמה גבוהה ועל נרמול אוטומטי ב־**[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
