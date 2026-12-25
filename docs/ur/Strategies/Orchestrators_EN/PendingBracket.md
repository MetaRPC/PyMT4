# پینڈنگ بریکٹ

> منتخب قیمت پر خودکار SL/TP بریکٹ کے ساتھ پینڈنگ آرڈر رکھیں، پھر اس کے فل ہونے کا انتظار کریں۔

* **ماخذ:** `Strategy/orchestrator/pending_bracket.py`
* **انٹری:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **ڈیمو:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## یہ کیا کرتا ہے

1. `strategy.entry_price` پر **پینڈنگ** آرڈر (limit/stop) رکھتا ہے، رسک پری سیٹ سے بریکٹ کے ساتھ۔
2. آرڈر کے فل ہونے کا زیادہ سے زیادہ `timeout_s` انتظار کرتا ہے۔
3. `dict` نتیجہ واپس کرتا ہے (فل / ابھی پینڈنگ / ٹائم آؤٹ)۔

اسے "اپنی قیمت طے کریں اور مارکیٹ کے آپ تک آنے کا انتظار کریں" والے داخلوں کے لیے استعمال کریں۔

---

## دستخط

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # فل کا کتنا انتظار کرنا ہے
) -> dict
```

| پیرامیٹر | قسم | تفصیل |
|-----------|------|-------------|
| `svc` | `MT4Service` | منسلک سروس۔ |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` سیٹ (پینڈنگ قیمت)، `lots`, `magic`. |
| `risk` | `RiskPreset` | بریکٹ کے لیے `sl_pips` / `tp_pips`. |
| `timeout_s` | `int` | اتنے سیکنڈ بعد منسوخ / انتظار بند کریں۔ |

---

## مثال

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # مارکیٹ سے تقریباً 30 pips نیچے BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("نتیجے کی کلیدیں:", list(result.keys()))
```

> مختصر ڈیمو میں limit عموماً فل نہیں ہوتا — مختصر `timeout_s` استعمال کریں اور بعد میں [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) سے پینڈنگ آرڈر صاف کریں۔

---

## 📚 یہ بھی دیکھیں

* [حکمتِ عملیاں — مرکزی جائزہ](../Strategies.Master.Overview.md)
* [پری سیٹس](../Presets/Presets.md)
* [مارکیٹ ون شاٹ](./MarketOneShot.md) · [OCO اسٹریڈل](./OcoStraddle.md)
