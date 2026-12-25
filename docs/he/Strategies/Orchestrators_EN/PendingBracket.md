# בראקט לפקודה ממתינה

> הציבו פקודה ממתינה במחיר שנבחר עם בראקט SL/TP אוטומטי, ואז המתינו למילוי שלה.

* **מקור:** `Strategy/orchestrator/pending_bracket.py`
* **כניסה:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **הדגמה:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## מה הוא עושה

1. מציב פקודה **ממתינה** (limit/stop) ב־`strategy.entry_price` עם בראקט מפריסט
   הסיכון.
2. ממתין עד `timeout_s` למילוי הפקודה.
3. מחזיר תוצאת `dict` (מולאה / עדיין ממתינה / פג הזמן).

השתמשו בו לכניסות בסגנון "קבעו את המחיר והמתינו שהשוק יגיע אליכם".

---

## חתימה

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # כמה זמן להמתין למילוי
) -> dict
```

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `svc` | `MT4Service` | שירות מחובר. |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` מוגדר (מחיר ההמתנה), `lots`, `magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` עבור הבראקט. |
| `timeout_s` | `int` | ביטול/הפסקת ההמתנה אחרי מספר השניות הזה. |

---

## דוגמה

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT כ־30 פיפים מתחת לשוק

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("מפתחות התוצאה:", list(result.keys()))
```

> בהדגמה קצרה ה־limit בדרך כלל לא יתמלא — השתמשו ב־`timeout_s` קצר ונקו את הפקודה הממתינה אחר כך באמצעות [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md).

---

## 📚 ראו גם

* [אסטרטגיות — סקירה כללית](../Strategies.Master.Overview.md)
* [פריסטים](../Presets/Presets.md)
* [כניסת שוק חד-פעמית](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
