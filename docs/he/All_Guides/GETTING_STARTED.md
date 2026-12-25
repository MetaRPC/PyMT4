# תחילת העבודה עם PyMT4

> **הגדרה מהירה וסקירה** — התחילו להריץ מסחר אוטומטי עם PyMT4 (Python עבור MetaTrader 4) תוך כמה דקות.

---

## 🎯 מה זה PyMT4?

**PyMT4** היא ספריית Python ברמת ייצור, עם בדיקת טיפוסים, לעבודה מול טרמינלי **MetaTrader 4** דרך **gRPC**. היא מחליפה מעטפות C++ DLL מסובכות ומאפשרת מסחר אוטומטי ישיר ואמין.

### 🌟 יתרונות מרכזיים
-  **תפוקה גבוהה**: סטרימינג gRPC מקורי לטיקים של מחיר ולביצוע עסקאות בפחות ממילישנייה.
-  **ארכיטקטורה בשלוש שכבות**: gRPC ברמה נמוכה (`MT4Account`), מתודות מעטפת עם טיפוסים (`MT4Service`), וממשק נוח ברמה גבוהה (`MT4Sugar`).
-  **חיבור יציב**: חיבור מחדש אוטומטי, המתנה הולכת וגדלה בין ניסיונות, ושחזור שקוף של הערוץ.
-  **מוכנה לייצור**: נבדקה בחשבונות מוסדיים, במערכות של קרנות גידור ובבוטי מסחר אוטומטיים.

---

## 📦 התקנה

התקינו את PyMT4 עם מנהל החבילות הרגיל של Python:

```bash
pip install MetaRpcMT4
```

---

## 🔑 מפתח API ואימות

כדי להתחבר לנקודות הקצה של MetaRPC בסביבת הייצור (`mt4.mrpc.pro:443`) צריך מפתח API:

1. **הרשמה**: פתחו חשבון בחינם בכתובת [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. **יצירת מפתח API**: בלוח הבקרה של MetaRPC Portal בכתובת [https://mrpc.pro/my](https://mrpc.pro/my), היכנסו ל־**API Keys**, צרו את הטוקן האישי והעתיקו אותו.
3. **הגדרת החיבור**: העבירו את מפתח / טוקן ה־API יחד עם כתובת השרת (`mt4.mrpc.pro:443`) בהגדרות החיבור.

---

## 🆔 מזהה חשבון אוטומטי ואימות

נקודות הקצה של MetaRPC דורשות אימות וניהול סשן:
1. **`APIKey`**: טוקן האימות האישי שלכם מ־[https://mrpc.pro/my](https://mrpc.pro/my) (אחרי הרשמה ב־[https://mrpc.pro/signup](https://mrpc.pro/signup)). נשלח בכותרת `APIKey`.
2. **`id`**: GUID של סשן הטרמינל שמוחזר מ־`Connect` / `ConnectEx` (`terminalInstanceGuid`).

> 💡 **הכול קורה אוטומטית**: בזמן ההתחברות אין צורך לקרוא ל־`GetId` או לשלוח כותרת `id`. השרת יוצר GUID של סשן ומחזיר אותו. ה־SDK שומר את מזהה הסשן ומצרף אותו, יחד עם ה־`APIKey`, לכל הבקשות ולהרשמות הסטרימינג הבאות.

## 🔌 דוגמת חיבור מינימלית

כך מאתחלים את `MT4Account`, מתחברים לטרמינל MetaTrader וקוראים את יתרת החשבון:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"יתרה: {summary.account_balance}, שווי: {summary.account_equity}")
```

---

## 🗺️ סדר קריאה מומלץ

כדי להפיק מ־PyMT4 את המרב, כדאי לקרוא בסדר הזה:

1.  **[הפרויקט הראשון שלכם](Your_First_Project.md)** — בנו והריצו פרויקט עובד תוך 10 דקות.
2.  **[מפת הפרויקט](PROJECT_MAP.md)** — הבינו את 3 שכבות הארכיטקטורה ואיך הן עובדות יחד.
3.  **[מילון מונחים](GLOSSARY.md)** — מונחים בסיסיים של MetaTrader 4 ושל מסחר אלגוריתמי.
4.  **[MT4 למתחילים](MT4_For_Beginners.md)** — הגדרת הטרמינל וחשבון דמו, צעד אחר צעד.
5.  **[סטרימינג gRPC](GRPC_STREAM_MANAGEMENT.md)** — הרשמה לטיקים, לאירועי מסחר ולעדכוני ticket / רווח.
6.  **[קודי החזרה](RETURN_CODES_REFERENCE.md)** — רשימה מלאה של קודי ההחזרה של הברוקר ושל השער.
