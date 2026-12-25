# OCO اسٹریڈل (بریک آؤٹ)

> دو طرفہ بریک آؤٹ: قیمت کے **اوپر buy-stop + نیچے sell-stop**؛ جب ایک ٹرگر ہو تو دوسرا منسوخ ہو جاتا ہے (OCO)۔

* **ماخذ:** `Strategy/orchestrator/oco_straddle.py`
* **انٹری:** `run_oco_straddle(service, strategy, risk, ...)`
* **ڈیمو:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## یہ کیا کرتا ہے

1. موجودہ قیمت سے `offset_pips` اوپر **buy stop** اور `offset_pips` نیچے **sell stop** رکھتا ہے،
   ہر ایک کا اپنا بریکٹ ہوتا ہے۔
2. زیادہ سے زیادہ `timeout_s` انتظار کرتا ہے۔ جب ایک سمت ٹرگر ہو تو **مخالف** پینڈنگ آرڈر منسوخ کرتا ہے۔
3. ہر لیگ کا سائز `risk_mode` کے مطابق طے کرتا ہے (`"per_leg_full"` = ہر لیگ پر پورا رسک)۔
4. `dict` نتیجہ واپس کرتا ہے۔

اسے کسی بھی سمت بریک آؤٹ پکڑنے کے لیے استعمال کریں (مثلاً خبروں یا کنسولیڈیشن کے گرد)۔

---

## دستخط

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # اسٹاپس کے لیے قیمت سے اوپر/نیچے فاصلہ
    timeout_s: int = 1200,              # بریک آؤٹ کا کتنا انتظار کرنا ہے
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## مثال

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

> تیز بریک آؤٹ کے دوران سلپیج مختصر طور پر دونوں لیگز ٹرگر کر سکتی ہے — جیسے ہی ایک فل ہو، آرکیسٹریٹر ہارنے والی کو منسوخ کر دیتا ہے۔

---

## 📚 یہ بھی دیکھیں

* [حکمتِ عملیاں — مرکزی جائزہ](../Strategies.Master.Overview.md)
* [پری سیٹس](../Presets/Presets.md)
* [گرڈ DCA](./GridDCA.md) · [پینڈنگ بریکٹ](./PendingBracket.md)
