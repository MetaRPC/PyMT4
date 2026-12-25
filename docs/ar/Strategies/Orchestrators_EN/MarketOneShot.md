# أمر سوق لمرة واحدة

> افتح أمر سوق مع قوس SL/TP تلقائي — أبسط منسّق.

* **المصدر:** `Strategy/orchestrator/market_one_shot.py`
* **المدخل:** `run_market_one_shot(service, strategy, risk) -> dict`
* **العرض التجريبي:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## ماذا يفعل

1. يقرأ `StrategyPreset` (الرمز، اللوتات، magic) و`RiskPreset` (sl/tp بالنقاط).
2. يفتح أمر **سوق** عبر MT4Sugar.
3. يرفق قوس حماية — وقف الخسارة وجني الأرباح مشتقّان من نقاط إعداد المخاطر المسبق.
4. يعيد `dict` يصف الأمر المفتوح / النتيجة.

استخدمه عندما تريد ببساطة دخول سوق محميًا في استدعاء واحد.

---

## التوقيع

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| المعامل | النوع | الوصف |
|-----------|------|-------------|
| `svc` | `MT4Service` | خدمة متصلة (أو يُستخدم `service.sugar` داخليًا). |
| `strategy` | `StrategyPreset` | `symbol`، `lots`، `magic`، `deviation_pips`، `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`، `sl_pips`، `tp_pips` — التحجيم وقوس الحماية. |

**يُرجع:** `dict` بالنتيجة (التذكرة والمفاتيح التي يبلّغ عنها المنسّق).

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
print("مفاتيح النتيجة:", list(result.keys()))
```

> إذا حُذف `lots` في `StrategyPreset`، يمكن أن يأتي التحجيم من `risk_percent` + `sl_pips` عبر `calc_lot_by_risk` في MT4Sugar.

---

## 📚 انظر أيضًا

* [الاستراتيجيات — نظرة عامة شاملة](../Strategies.Master.Overview.md)
* [الإعدادات المسبقة](../Presets/Presets.md)
* [قوس الحماية + الوقف المتحرك](./BracketTrailing.md) · [قوس الحماية للأمر المعلّق](./PendingBracket.md)
