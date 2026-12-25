# شبکه DCA (حد ضرر مشترک)

> شبکه‌ای از ورودهای میانگین‌گیری (DCA) که همگی **یک حد ضرر مشترک** دارند.

* **منبع:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **ورودی:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **دمو:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## چه کاری انجام می‌دهد

1. نردبانی از `steps` سفارش معلق، با فاصله `step_pips`، از `base_price`
   (قیمت میانی اگر `None` باشد)، در جهت `side` می‌گذارد.
2. با پر شدن پاها (دست‌کم `arm_when_filled_at_least`)، **یک حد ضرر مشترک** را
   مطابق `sl_anchor` لنگر می‌اندازد و مدیریت می‌کند.
3. ریسک را روی شبکه تقسیم می‌کند (`risk_mode="split_total"`) یا روی هر پا به‌طور کامل ریسک می‌کند
   (`"per_leg_full"`).
4. یک نتیجه `dict` برمی‌گرداند.

از آن برای میانگین‌گیری در یک حرکت با یک پوشش ریسک واحد و کنترل‌شده استفاده کنید — بهترین کاربرد در محدوده‌ها / بازگشت به میانگین.

---

## امضای تابع

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> قیمت میانی
    arm_when_filled_at_least: int = 1,       # پس از N پر شدن، حد ضرر مشترک را مدیریت کن
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # ریسک کل هنگام تقسیم
    # ... پارامترهای تنظیم بیشتر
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

> ⚠️ شبکه‌ها با پر شدن پاهای بیشتر، مواجهه را افزایش می‌دهند — `steps` را کم نگه دارید و حد ضرر مشترک را تنگ.

---

## 📚 همچنین ببینید

* [استراتژی‌ها — نمای کلی اصلی](../Strategies.Master.Overview.md)
* [پیش‌تنظیم‌ها](../Presets/Presets.md)
* [استرادل OCO](./OcoStraddle.md) · [براکت معلق](./PendingBracket.md)
