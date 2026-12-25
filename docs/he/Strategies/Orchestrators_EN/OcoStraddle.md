# OCO Straddle (פריצה)

> פריצה דו-כיוונית: **buy-stop מעל + sell-stop מתחת** למחיר; כשאחד מופעל, השני מבוטל (OCO).

* **מקור:** `Strategy/orchestrator/oco_straddle.py`
* **כניסה:** `run_oco_straddle(service, strategy, risk, ...)`
* **הדגמה:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## מה הוא עושה

1. מציב **buy stop** במרחק `offset_pips` מעל ו־**sell stop** במרחק `offset_pips` מתחת
   למחיר הנוכחי, כל אחד עם בראקט משלו.
2. ממתין עד `timeout_s`. כשצד אחד מופעל, הוא **מבטל את הפקודה הממתינה הנגדית**.
3. מחשב גודל לכל רגל לפי `risk_mode` (`"per_leg_full"` = סיכון מלא על כל רגל).
4. מחזיר תוצאת `dict`.

השתמשו בו כדי לתפוס פריצה לכל כיוון (למשל סביב חדשות או קונסולידציה).

---

## חתימה

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # מרחק מעל/מתחת למחיר עבור הסטופים
    timeout_s: int = 1200,              # כמה זמן להמתין לפריצה
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## דוגמה

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> החלקה בזמן פריצות מהירות עלולה להפעיל לרגע את שתי הרגליים — האורקסטרטור מבטל את המפסידה ברגע שאחת מתמלאת.

---

## 📚 ראו גם

* [אסטרטגיות — סקירה כללית](../Strategies.Master.Overview.md)
* [פריסטים](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [בראקט לפקודה ממתינה](./PendingBracket.md)
