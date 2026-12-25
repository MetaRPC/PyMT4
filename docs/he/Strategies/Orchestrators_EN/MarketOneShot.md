# כניסת שוק חד-פעמית

> פתיחת פקודת שוק עם בראקט SL/TP אוטומטי — האורקסטרטור הפשוט ביותר.

* **מקור:** `Strategy/orchestrator/market_one_shot.py`
* **כניסה:** `run_market_one_shot(service, strategy, risk) -> dict`
* **הדגמה:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## מה הוא עושה

1. קורא את `StrategyPreset` (סימבול, לוטים, magic) ואת `RiskPreset` (sl/tp בפיפים).
2. פותח פקודת **שוק** באמצעות MT4Sugar.
3. מצרף בראקט — סטופ-לוס וטייק-פרופיט הנגזרים מהפיפים של פריסט הסיכון.
4. מחזיר `dict` שמתאר את הפקודה שנפתחה / התוצאה.

השתמשו בו כשאתם רוצים פשוט כניסת שוק מוגנת בקריאה אחת.

---

## חתימה

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| פרמטר | טיפוס | תיאור |
|-----------|------|-------------|
| `svc` | `MT4Service` | שירות מחובר (או ש־`service.sugar` משמש פנימית). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — חישוב גודל ובראקט. |

**מחזיר:** `dict` עם התוצאה (ה־ticket והשדות שהאורקסטרטור מדווח).

---

## דוגמה

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("מפתחות התוצאה:", list(result.keys()))
```

> אם `lots` הושמט ב־`StrategyPreset`, חישוב הגודל יכול להגיע מ־`risk_percent` + `sl_pips` באמצעות `calc_lot_by_risk` של MT4Sugar.

---

## 📚 ראו גם

* [אסטרטגיות — סקירה כללית](../Strategies.Master.Overview.md)
* [פריסטים](../Presets/Presets.md)
* [בראקט + סטופ נגרר](./BracketTrailing.md) · [בראקט לפקודה ממתינה](./PendingBracket.md)
