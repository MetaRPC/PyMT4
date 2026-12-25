# قوس الحماية للأمر المعلّق

> ضع أمرًا معلّقًا عند سعر تختاره مع قوس SL/TP تلقائي، ثم انتظر تنفيذه.

* **المصدر:** `Strategy/orchestrator/pending_bracket.py`
* **المدخل:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **العرض التجريبي:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## ماذا يفعل

1. يضع أمرًا **معلّقًا** (limit/stop) عند `strategy.entry_price` مع قوس حماية من
   إعداد المخاطر المسبق.
2. ينتظر حتى `timeout_s` لتنفيذ الأمر.
3. يعيد نتيجة من نوع `dict` (نُفّذ / ما زال معلّقًا / انتهت المهلة).

استخدمه لدخول من نوع «حدّد سعرك وانتظر أن يأتي السوق إليك».

---

## التوقيع

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # مدة الانتظار للتنفيذ
) -> dict
```

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `svc` | `MT4Service` | خدمة متصلة. |
| `strategy` | `StrategyPreset` | `use_market=False`، و`entry_price` مضبوط (سعر الأمر المعلّق)، و`lots`، و`magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` لقوس الحماية. |
| `timeout_s` | `int` | ألغِ/أوقف الانتظار بعد هذا العدد من الثواني. |

---

## مثال

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # أمر BUY LIMIT بنحو 30 نقطة تحت السوق

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("مفاتيح النتيجة:", list(result.keys()))
```

> في عرض تجريبي قصير لن يُنفَّذ أمر الحد عادةً — استخدم `timeout_s` قصيرًا ونظّف الأمر المعلّق بعد ذلك عبر [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md).

---

## 📚 انظر أيضًا

* [الاستراتيجيات — نظرة عامة شاملة](../Strategies.Master.Overview.md)
* [الإعدادات المسبقة](../Presets/Presets.md)
* [أمر سوق لمرة واحدة](./MarketOneShot.md) · [سترادل OCO](./OcoStraddle.md)
