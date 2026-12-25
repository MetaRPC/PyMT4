# פריסטים של אסטרטגיה וסיכון

> שני ה־dataclasses הקטנים שמגדירים כל אורקסטרטור, יחד עם פריסטים ופונקציות יצירה מוכנים.

* **מקור:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **הדגמה:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

אורקסטרטורים מקבלים `StrategyPreset` אחד (מה/איפה להיכנס) ו־`RiskPreset` אחד
(כמה לסכן / להגן):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

מה ואיפה להיכנס.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = שוק, False = ממתינה (נדרש entry_price)
    entry_price: float | None = None    # מחיר פקודה ממתינה
    lots: float | None = None           # None -> חישוב גודל לפי סיכון
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### מוכנים / פונקציות יצירה (`strategy.py`)

| שם | תיאור |
|------|-------------|
| `MarketEURUSD` | פריסט שוק ל־EURUSD (magic 777). |
| `LimitEURUSD(price)` | BUY/SELL LIMIT ל־EURUSD ב־`price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | פריסט ממתין בסגנון פריצה. |

### פונקציות יצירה לפי סימבול (`strategy_symbols.py`)

פונקציות יצירה ל־limit/breakout עבור מכשירים רבים — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … וגם מילון `REGISTRY` שלהן.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

כמה לסכן ואיך להגן.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # העברה לנקודת איזון אחרי N פיפים
    be_plus_pips: float | None = None      # נקודת איזון + N פיפים
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### מוכנים / פרופילים

| שם | מקור | תיאור |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | פרופילי סיכון הדוקים לסקאלפינג. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | פרופילי סיכון רחבים יותר לסווינג. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### סיכון מבוסס ATR וסשן

* **`risk_atr.py`** — בונה `RiskPreset` שהסטופים שלו משתנים לפי התנודתיות האחרונה (ATR).
* **`risk_session.py`** — מתאים את הסיכון לפי סשן המסחר (למשל הדוק יותר מחוץ לשעות הנזילות).

---

## בנו משלכם

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="האסטרטגיה שלי")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 ראו גם

* [אסטרטגיות — סקירה כללית](../Strategies.Master.Overview.md)
* [כניסת שוק חד-פעמית](../Orchestrators_EN/MarketOneShot.md) · [בראקט + סטופ נגרר](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — חישוב גודל לפי סיכון](../../MT4Sugar/4.%20Risk_Sizing.md)
