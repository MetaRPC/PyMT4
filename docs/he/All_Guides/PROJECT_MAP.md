# 🗺️ מפת הפרויקט של PyMT4

> כל הפרויקט כעץ אחד עם הערות וקישורים. **הקישורים מובילים ל*סקירות* של הסעיפים, ולא לדפי מתודה בודדים** — פתחו סקירה כדי לרדת לדפי המתודות שלה.

---

## 🧱 שלוש השכבות

PyMT4 בנויה משלוש שכבות נפרדות. הקוד שלכם יכול להתחיל מכל אחת מהן.

| שכבה | מקור | מה היא עושה | סקירה |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | שכבת נוחות מעל MT4Service: SL/TP לפי פיפים, חישוב גודל לפי סיכון, נרמול מחיר ונפח, סטופ נגרר ונקודת איזון, סגירה וביטול בכמות, ומעקבים. | [סקירת MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | מעטפת עם טיפוסים: חתימות נוחות (מסגרות זמן כמחרוזות, מסכות, מיון) ונתוני Python רגילים, בלי proto גולמי. זו השכבה שרוב הקוד משתמש בה. | [סקירת MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | gRPC ברמה נמוכה: בקשה ותשובה של proto, חיבור וסשן, חיבור מחדש אוטומטי, וסטרימינג. כל השאר בנוי עליה. | [סקירת MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
הקוד שלכם  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  שער MetaRPC → טרמינל MT4
```

---

## 🌳 עץ המאגר

- **`PyMT4/`** — שורש המאגר (שכבות ה־SDK ופרויקט הדגמה שאפשר להריץ)
  - **`app/`** — השכבות ברמה הבינונית והגבוהה
    - `MT4Service.py` — מקור **שכבה 2** → [סקירת MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — מקור **שכבה 3** → [סקירת MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (חריגות של התחום), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — שכבת gRPC ברמה נמוכה (כלולה במאגר)
    - `mt4_account.py` — מקור **שכבה 1** → [סקירת MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — stubs של gRPC / protobuf שנוצרו אוטומטית (החוזה הגולמי)
  - **`Strategy/`** — ספריית האסטרטגיות (הדוגמאות של האורקסטרטורים מייבאות אותה)
    - **`orchestrator/`** — חמשת האורקסטרטורים → [סקירת האסטרטגיות](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — פריסטים מוכנים לאסטרטגיה ולסיכון
  - **`examples/`** — הדגמות שאפשר להריץ (התפריט הממוספר), מתוך `main.py`
    - `main.py` — תפריט אינטראקטיבי / מריץ משורת הפקודה → [תחילת העבודה](GETTING_STARTED.md)
    - **`0_common/`** — כלי עזר משותפים (`demo_helpers.py`, `progress_bar.py`) ו־`settings.json` (פרטי ההתחברות שלכם ל־MT4) · בודק protobuf (18) → [בודק Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [סקירת MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [סקירת MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [סקירת MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [סקירת האסטרטגיות](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [ארגז החול של UserCode](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — אתר התיעוד הזה (ראו את המפה למטה)
  - `mkdocs.yml` — הגדרות אתר התיעוד · `.github/workflows/` — CI

---

## 📚 עץ התיעוד

- **`docs/`**
  - [דף הבית](../index.md) — דף הנחיתה
  - **`All_Guides/`** — המדריכים (תחילת העבודה, הפרויקט הראשון שלכם, מילון מונחים, סינכרוני מול אסינכרוני, סטרימינג gRPC, ערכי ENUM, קודי החזרה, …); אפשר לעיין בהם בניווט השמאלי או ב־[אתר התיעוד](https://metarpc.github.io/PyMT4/)
  - **`MT4Account/`** — תיעוד gRPC ברמה נמוכה → [סקירה](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(דפי המתודות נמצאים בפנים)*
  - **`MT4Service/`** — תיעוד המעטפת עם הטיפוסים → [סקירה](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(דפי הקבוצות נמצאים בפנים)*
  - **`MT4Sugar/`** — תיעוד ממשק הנוחות → [סקירה](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(דפי הקבוצות נמצאים בפנים)*
  - **`Strategies/`** — האורקסטרטורים → [סקירה](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(דפי האסטרטגיות נמצאים בפנים)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — קבצי עיצוב ונכסים

> התיקיות `MT4Account/`, `MT4Service/`, `MT4Sugar/` ו־`Strategies/` מחזיקות את דפי הפירוט. המפה הזו מקשרת רק אל **הסקירות** שלהן — כל סקירה היא נקודת הכניסה לדפים שלה.

---

## 🎯 באיזו שכבה כדאי להשתמש?

- **רוב יישומי המסחר → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** SL/TP לפי פיפים, חישוב גודל לפי סיכון ונרמול אוטומטי מגנים מפני דחייה בגלל ציטוט לא עדכני או נפח לא חוקי.
- **ביצוע מותאם אישית → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** קריאות עם טיפוסים, כשאתם מנהלים בעצמכם את חישוב הגודל והנרמול.
- **שליטה ברמת הפרוטוקול → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** מבני proto גולמיים וזרמים.
