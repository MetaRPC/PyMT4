# مارکیٹ ون شاٹ

> خودکار SL/TP بریکٹ کے ساتھ مارکیٹ آرڈر کھولیں — سب سے سادہ آرکیسٹریٹر۔

* **ماخذ:** `Strategy/orchestrator/market_one_shot.py`
* **انٹری:** `run_market_one_shot(service, strategy, risk) -> dict`
* **ڈیمو:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## یہ کیا کرتا ہے

1. `StrategyPreset` (symbol، lots، magic) اور `RiskPreset` (pips میں sl/tp) پڑھتا ہے۔
2. MT4Sugar کے ذریعے **مارکیٹ** آرڈر کھولتا ہے۔
3. بریکٹ لگاتا ہے — اسٹاپ لاس اور ٹیک پرافٹ رسک پری سیٹ کے pips سے اخذ ہوتے ہیں۔
4. کھلے آرڈر / نتیجے کی تفصیل والا `dict` واپس کرتا ہے۔

اسے تب استعمال کریں جب آپ ایک کال میں محفوظ مارکیٹ داخلہ چاہتے ہوں۔

---

## دستخط

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `svc` | `MT4Service` | منسلک سروس (یا اندرونی طور پر `service.sugar` استعمال ہوتا ہے)۔ |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — سائزنگ اور بریکٹ۔ |

**واپسی:** نتیجے والا `dict` (ticket اور وہ کلیدیں جو آرکیسٹریٹر رپورٹ کرتا ہے)۔

---

## مثال

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("نتیجے کی کلیدیں:", list(result.keys()))
```

> اگر `StrategyPreset` میں `lots` چھوڑ دیا جائے تو سائزنگ `risk_percent` + `sl_pips` سے MT4Sugar کے `calc_lot_by_risk` کے ذریعے آ سکتی ہے۔

---

## 📚 یہ بھی دیکھیں

* [حکمتِ عملیاں — مرکزی جائزہ](../Strategies.Master.Overview.md)
* [پری سیٹس](../Presets/Presets.md)
* [بریکٹ + ٹریلنگ](./BracketTrailing.md) · [پینڈنگ بریکٹ](./PendingBracket.md)
