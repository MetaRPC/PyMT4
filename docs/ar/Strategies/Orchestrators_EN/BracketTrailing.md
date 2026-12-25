# قوس الحماية + تفعيل الوقف المتحرك

> ادخل مع قوس SL/TP؛ **يُفعَّل وقف الخسارة المتحرك** فقط عندما تكون الصفقة بعيدة بما يكفي في الربح.

* **المصدر:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **المدخل:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **العرض التجريبي:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## ماذا يفعل

1. يفتح أمرًا (سوق أو معلّق وفق `StrategyPreset`) مع قوس حماية.
2. يستطلع ربح المركز بالنقاط.
3. عندما يبلغ الربح `activate_trailing_at_pips`، **يفعّل** وقف خسارة متحركًا عند
   `trailing_distance_pips` (مع الرجوع إلى `risk.trailing_pips`)، ويُحرَّك بخطوات
   `trailing_step_pips`.
4. يعيد نتيجة من نوع `dict`.

استخدمه لحماية الربح المفتوح وترك الصفقات الرابحة تستمر دون تحريك الوقف من أول نقطة.

---

## التوقيع

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" أو "sell"
    activate_trailing_at_pips: float = 12.0,        # الربح المطلوب قبل تشغيل الوقف المتحرك
    trailing_distance_pips: float | None = None,    # مسافة التحريك؛ يرجع إلى rp.trailing_pips
    trailing_step_pips: float = 1.0,                # خطوة التحريك
    wait_fill_timeout_s: int = 1200,                # مهلة تنفيذ الأمر المعلّق
    max_spread_pips: float | None = None,           # حارس اختياري للسبريد
    poll_interval_s: float = 1.0,                   # دورة استطلاع الربح
) -> dict
```

---

## مثال

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # ابدأ التحريك بعد +12 نقطة
    trailing_step_pips=1,
)
```

> يستخدم التحريك [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) في MT4Sugar؛ ويأتي SL/TP لقوس الحماية من `RiskPreset`.

---

## 📚 انظر أيضًا

* [الاستراتيجيات — نظرة عامة شاملة](../Strategies.Master.Overview.md)
* [الإعدادات المسبقة](../Presets/Presets.md)
* [أمر سوق لمرة واحدة](./MarketOneShot.md) · [قوس الحماية للأمر المعلّق](./PendingBracket.md)
