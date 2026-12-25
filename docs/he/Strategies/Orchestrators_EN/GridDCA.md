# Grid DCA (SL משותף)

> רשת של כניסות מיצוע (DCA) שכולן חולקות **סטופ-לוס משותף אחד**.

* **מקור:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **כניסה:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **הדגמה:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## מה הוא עושה

1. מציב סולם של `steps` פקודות ממתינות, במרחק `step_pips` זו מזו, מ־`base_price`
   (מחיר אמצע אם `None`), בכיוון `side`.
2. ככל שרגליים מתמלאות (לפחות `arm_when_filled_at_least`), הוא מנהל **סטופ-לוס משותף אחד**
   המעוגן לפי `sl_anchor`.
3. מפצל את הסיכון על פני הרשת (`risk_mode="split_total"`) או מסכן כל רגל במלואה
   (`"per_leg_full"`).
4. מחזיר תוצאת `dict`.

השתמשו בו כדי למצע לתוך תנועה עם מעטפת סיכון אחת ומבוקרת — מתאים במיוחד לטווחים / חזרה לממוצע.

---

## חתימה

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> מחיר אמצע
    arm_when_filled_at_least: int = 1,       # ניהול SL משותף אחרי N מילויים
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # הסיכון הכולל בפיצול
    # ... כפתורי כוונון נוספים
) -> dict
```

---

## דוגמה

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ רשתות מגדילות את החשיפה ככל שיותר רגליים מתמלאות — שמרו על `steps` מתון ועל SL משותף הדוק.

---

## 📚 ראו גם

* [אסטרטגיות — סקירה כללית](../Strategies.Master.Overview.md)
* [פריסטים](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [בראקט לפקודה ממתינה](./PendingBracket.md)
