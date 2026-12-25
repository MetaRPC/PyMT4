# سترادل OCO (اختراق)

> اختراق ثنائي الاتجاه: **أمر شراء معلّق فوق السعر + أمر بيع معلّق تحته**؛ عندما يُفعَّل أحدهما يُلغى الآخر (OCO).

* **المصدر:** `Strategy/orchestrator/oco_straddle.py`
* **المدخل:** `run_oco_straddle(service, strategy, risk, ...)`
* **العرض التجريبي:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## ماذا يفعل

1. يضع **أمر شراء معلّق** على بعد `offset_pips` فوق السعر الحالي و**أمر بيع معلّق** على بعد `offset_pips` تحته،
   ولكل منهما قوس حماية خاص.
2. ينتظر حتى `timeout_s`. عندما يُفعَّل أحد الجانبين، **يلغي** الأمر المعلّق المقابل.
3. يحجّم كل رجل وفق `risk_mode` (`"per_leg_full"` = مخاطر كاملة على كل رجل).
4. يعيد نتيجة من نوع `dict`.

استخدمه لالتقاط اختراق في أي اتجاه (مثلًا حول الأخبار أو فترة التماسك).

---

## التوقيع

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # المسافة فوق/تحت السعر لأوامر الوقف
    timeout_s: int = 1200,              # مدة الانتظار لاختراق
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

> قد يؤدي الانزلاق السعري أثناء الاختراقات السريعة إلى تفعيل الرجلين لفترة وجيزة — يلغي المنسّق الرجل الخاسرة فور تنفيذ إحداهما.

---

## 📚 انظر أيضًا

* [الاستراتيجيات — نظرة عامة شاملة](../Strategies.Master.Overview.md)
* [الإعدادات المسبقة](../Presets/Presets.md)
* [شبكة DCA](./GridDCA.md) · [قوس الحماية للأمر المعلّق](./PendingBracket.md)
