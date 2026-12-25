# אסטרטגיות — סקירה כללית

> עמוד אחד להתמצאות מהירה: ה**אורקסטרטורים** וה**פריסטים** המוכנים שמגיעים עם PyMT4, איך לבחור אחד מהם, וקישורים למפרט של כל אחד.

---

## ⚠️ ללימוד ולהדגמה בלבד

האורקסטרטורים והפריסטים כאן הם **דוגמאות הדגמה** — תבניות לבניית האסטרטגיות שלכם, ולא מערכות מסחר לייצור.

- לוגיקה מפושטת, בלי בקרות סיכון ברמת תיק, בלי שילוב לוח כלכלי.
- **חשבונות דמו בלבד.** למדו את הקוד, בדקו בדמו, והוסיפו ניהול סיכונים משלכם לפני ששוקלים מסחר אמיתי.
- מסחר כרוך בסיכון משמעותי להפסד; אתם אחראים להחלטות שלכם.

הם נמצאים במאגר תחת `Strategy/orchestrator/` ו־`Strategy/presets/`, ומופעלים באמצעות [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md). הדוגמאות הממוספרות `11`–`16` מריצות אותם.

---

## 🚦 אורקסטרטורים

כל אורקסטרטור הוא קורוטינה יחידה `async def run_*(service, strategy, risk, ...)` שמקבלת
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (מה/איפה להיכנס) ו־
[`RiskPreset`](./Presets/Presets.md#riskpreset) (כמה לסכן / להגן), ומחזירה
תוצאת `dict`.

| אורקסטרטור | כניסה | מה הוא עושה | הדגמה |
|--------------|-------|--------------|------|
| **[כניסת שוק חד-פעמית](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | פתיחת פקודת שוק עם בראקט SL/TP אוטומטי. | `python main.py market` (11) |
| **[בראקט + סטופ נגרר](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | כניסה עם בראקט; הסטופ הנגרר נדלק כשהמחיר רחוק מספיק ברווח. | `python main.py trailing` (12) |
| **[Grid DCA (SL משותף)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | רשת של כניסות מיצוע שחולקות סטופ-לוס משותף אחד. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | buy-stop מעל + sell-stop מתחת; אחד מופעל, השני מבוטל (פריצה). | `python main.py oco` (14) |
| **[בראקט לפקודה ממתינה](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | הצבת פקודה ממתינה עם בראקט אוטומטי, והמתנה למילוי. | `python main.py pending` (15) |

---

## 🎛️ פריסטים

שני dataclasses קטנים מגדירים כל אורקסטרטור (ראו **[פריסטים](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

מגיעים גם פריסטים ופונקציות יצירה מוכנים — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, פרופילי סיכון (`ScalperEURUSD()`, `SwingEURUSD()`), פונקציות יצירה לפי סימבול (`strategy_symbols`), וכן סיכון מבוסס ATR ומבוסס סשן. דוגמה `16` (`python main.py presets`) מדפיסה את כולם.

---

## 🔌 דפוס שימוש (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 איזה אורקסטרטור?

* **כניסה פשוטה עם הגנה** → [כניסת שוק חד-פעמית](./Orchestrators_EN/MarketOneShot.md)
* **להגן על רווח ולתת לו להמשיך** → [בראקט + סטופ נגרר](./Orchestrators_EN/BracketTrailing.md)
* **מיצוע כניסות בתוך טווח** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **מסחר בפריצה לכל כיוון** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **המתנה במחיר עם בראקט** → [בראקט לפקודה ממתינה](./Orchestrators_EN/PendingBracket.md)

---

## 📖 תיעוד קשור

* [MT4Account — סקירה כללית](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — סקירה](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — סקירה כללית](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [ניהול זרם gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*סחרו בבטחה, כתבו קוד נקי — ותמיד סגרו את מה שפתחתם.*
