# استرادل OCO (شکست)

> یک شکست دوطرفه: **buy-stop بالای قیمت + sell-stop زیر قیمت**؛ وقتی یکی فعال شود، دیگری لغو می‌شود (OCO).

* **منبع:** `Strategy/orchestrator/oco_straddle.py`
* **ورودی:** `run_oco_straddle(service, strategy, risk, ...)`
* **دمو:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## چه کاری انجام می‌دهد

1. یک **buy stop** به فاصله `offset_pips` بالای قیمت جاری و یک **sell stop** به فاصله `offset_pips` زیر
   قیمت جاری می‌گذارد، هر کدام با براکت خودش.
2. تا `timeout_s` صبر می‌کند. وقتی یک سمت فعال شود، سفارش معلق **مقابل را لغو** می‌کند.
3. هر پا را مطابق `risk_mode` اندازه می‌گیرد (`"per_leg_full"` = ریسک کامل روی هر پا).
4. یک نتیجه `dict` برمی‌گرداند.

از آن برای گرفتن شکست در هر دو جهت استفاده کنید (مثلاً پیرامون اخبار یا یک تثبیت).

---

## امضای تابع

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # فاصله بالای/زیر قیمت برای استاپ‌ها
    timeout_s: int = 1200,              # مدت انتظار برای شکست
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

> لغزش قیمت در شکست‌های سریع می‌تواند هر دو پا را برای لحظه‌ای فعال کند — ارکستراتور به‌محض پر شدن یکی، بازنده را لغو می‌کند.

---

## 📚 همچنین ببینید

* [استراتژی‌ها — نمای کلی اصلی](../Strategies.Master.Overview.md)
* [پیش‌تنظیم‌ها](../Presets/Presets.md)
* [شبکه DCA](./GridDCA.md) · [براکت معلق](./PendingBracket.md)
