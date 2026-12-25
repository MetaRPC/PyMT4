# בראקט + הפעלת סטופ נגרר

> כניסה עם בראקט SL/TP; ה**סטופ הנגרר נדלק** רק אחרי שהעסקה רחוקה מספיק ברווח.

* **מקור:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **כניסה:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **הדגמה:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## מה הוא עושה

1. פותח פקודה (שוק או ממתינה לפי `StrategyPreset`) עם בראקט.
2. דוגם את רווח הפוזיציה בפיפים.
3. כשהרווח מגיע ל־`activate_trailing_at_pips`, הוא **מפעיל** סטופ נגרר במרחק
   `trailing_distance_pips` (עם נפילה חזרה ל־`risk.trailing_pips`), ונגרר בצעדים של
   `trailing_step_pips`.
4. מחזיר תוצאת `dict`.

השתמשו בו כדי להגן על רווח פתוח ולתת לעסקה להמשיך, בלי להתחיל לגרור כבר מהפיפ הראשון.

---

## חתימה

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" או "sell"
    activate_trailing_at_pips: float = 12.0,        # הרווח הנדרש לפני שהגרירה נדלקת
    trailing_distance_pips: float | None = None,    # מרחק הגרירה; נופל חזרה ל־rp.trailing_pips
    trailing_step_pips: float = 1.0,                # צעד הגרירה
    wait_fill_timeout_s: int = 1200,                # timeout למילוי פקודה ממתינה
    max_spread_pips: float | None = None,           # הגנת ספרד אופציונלית
    poll_interval_s: float = 1.0,                   # מחזור דגימת הרווח
) -> dict
```

---

## דוגמה

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # התחלת גרירה אחרי +12 פיפים
    trailing_step_pips=1,
)
```

> הגרירה משתמשת ב־[`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) של MT4Sugar; ה־SL/TP של הבראקט מגיעים מ־`RiskPreset`.

---

## 📚 ראו גם

* [אסטרטגיות — סקירה כללית](../Strategies.Master.Overview.md)
* [פריסטים](../Presets/Presets.md)
* [כניסת שוק חד-פעמית](./MarketOneShot.md) · [בראקט לפקודה ממתינה](./PendingBracket.md)
