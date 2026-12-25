# شبكة DCA (وقف خسارة مشترك)

> شبكة من دخول المتوسط (DCA) تشترك كلها في **وقف خسارة واحد مشترك**.

* **المصدر:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **المدخل:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **العرض التجريبي:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## ماذا يفعل

1. يضع سلّمًا من أوامر معلّقة بعدد `steps`، متباعدة بمقدار `step_pips`، انطلاقًا من `base_price`
   (السعر الوسط إن كانت `None`)، في اتجاه `side`.
2. مع تنفيذ الأرجل (على الأقل `arm_when_filled_at_least`)، يدير **وقف خسارة واحدًا مشتركًا**
   مثبتًا وفق `sl_anchor`.
3. يقسّم المخاطر عبر الشبكة (`risk_mode="split_total"`) أو يخاطر بكل رجل بالكامل
   (`"per_leg_full"`).
4. يعيد نتيجة من نوع `dict`.

استخدمه للمتوسط داخل حركة مع غلاف مخاطر واحد مضبوط — الأنسب في النطاقات / العودة إلى المتوسط.

---

## التوقيع

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> السعر الوسط
    arm_when_filled_at_least: int = 1,       # أدِر وقف الخسارة المشترك بعد N تنفيذ
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # إجمالي المخاطر عند التقسيم
    # ... خيارات ضبط إضافية
) -> dict
```

---

## مثال

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ تزيد الشبكات التعرّض كلما نُفّذت أرجل أكثر — أبقِ `steps` معتدلًا ووقف الخسارة المشترك ضيقًا.

---

## 📚 انظر أيضًا

* [الاستراتيجيات — نظرة عامة شاملة](../Strategies.Master.Overview.md)
* [الإعدادات المسبقة](../Presets/Presets.md)
* [سترادل OCO](./OcoStraddle.md) · [قوس الحماية للأمر المعلّق](./PendingBracket.md)
