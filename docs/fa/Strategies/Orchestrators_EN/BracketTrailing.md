# براکت + فعال‌سازی حد ضرر متحرک

> با براکت SL/TP وارد شوید؛ **حد ضرر متحرک فقط وقتی روشن می‌شود** که معامله به‌اندازه کافی در سود باشد.

* **منبع:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **ورودی:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **دمو:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## چه کاری انجام می‌دهد

1. یک سفارش (بازار یا معلق مطابق `StrategyPreset`) با براکت باز می‌کند.
2. سود موقعیت را بر حسب پیپ به‌طور دوره‌ای می‌خواند.
3. وقتی سود به `activate_trailing_at_pips` برسد، حد ضرر متحرک را در
   `trailing_distance_pips` **فعال** می‌کند (با بازگشت به `risk.trailing_pips`)، و در
   گام‌های `trailing_step_pips` دنبال می‌کند.
4. یک نتیجه `dict` برمی‌گرداند.

از آن برای حفاظت از سود باز و اجازه دادن به ادامه برنده‌ها استفاده کنید، بدون دنبال کردن از همان پیپ اول.

---

## امضای تابع

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" یا "sell"
    activate_trailing_at_pips: float = 12.0,        # سود لازم پیش از روشن شدن حد ضرر متحرک
    trailing_distance_pips: float | None = None,    # فاصله دنبال‌کردن؛ در صورت نبود به rp.trailing_pips برمی‌گردد
    trailing_step_pips: float = 1.0,                # گام دنبال‌کردن
    wait_fill_timeout_s: int = 1200,                # مهلت پر شدن سفارش معلق
    max_spread_pips: float | None = None,           # محافظ اختیاری اسپرد
    poll_interval_s: float = 1.0,                   # چرخه خواندن دوره‌ای سود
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
    activate_trailing_at_pips=12,   # پس از +12 پیپ دنبال‌کردن را شروع کن
    trailing_step_pips=1,
)
```

> حد ضرر متحرک از [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) در MT4Sugar استفاده می‌کند؛ SL/TP براکت از `RiskPreset` می‌آیند.

---

## 📚 همچنین ببینید

* [استراتژی‌ها — نمای کلی اصلی](../Strategies.Master.Overview.md)
* [پیش‌تنظیم‌ها](../Presets/Presets.md)
* [ورود یک‌باره بازار](./MarketOneShot.md) · [براکت معلق](./PendingBracket.md)
