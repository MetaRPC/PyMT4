# ورود یک‌باره بازار

> یک سفارش بازار با براکت خودکار SL/TP باز کنید — ساده‌ترین ارکستراتور.

* **منبع:** `Strategy/orchestrator/market_one_shot.py`
* **ورودی:** `run_market_one_shot(service, strategy, risk) -> dict`
* **دمو:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## چه کاری انجام می‌دهد

1. `StrategyPreset` (نماد، لات، magic) و `RiskPreset` (حد ضرر/حد سود بر حسب پیپ) را می‌خواند.
2. یک سفارش **بازار** را از طریق MT4Sugar باز می‌کند.
3. یک براکت وصل می‌کند — حد ضرر و حد سود از پیپ‌های پیش‌تنظیم ریسک مشتق می‌شوند.
4. یک `dict` توصیف‌کننده سفارش بازشده / نتیجه برمی‌گرداند.

وقتی فقط یک ورود بازار محافظت‌شده در یک فراخوانی می‌خواهید، از آن استفاده کنید.

---

## امضای تابع

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `svc` | `MT4Service` | یک سرویس متصل (یا `service.sugar` در داخل استفاده می‌شود). |
| `strategy` | `StrategyPreset` | `symbol`، `lots`، `magic`، `deviation_pips`، `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`، `sl_pips`، `tp_pips` — اندازه‌گذاری و براکت. |

**مقدار بازگشتی:** یک `dict` با نتیجه (تیکت و کلیدهایی که ارکستراتور گزارش می‌کند).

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
print("کلیدهای نتیجه:", list(result.keys()))
```

> اگر `lots` در `StrategyPreset` حذف شود، اندازه‌گذاری می‌تواند از `risk_percent` + `sl_pips` از طریق `calc_lot_by_risk` در MT4Sugar بیاید.

---

## 📚 همچنین ببینید

* [استراتژی‌ها — نمای کلی اصلی](../Strategies.Master.Overview.md)
* [پیش‌تنظیم‌ها](../Presets/Presets.md)
* [براکت + حد ضرر متحرک](./BracketTrailing.md) · [براکت معلق](./PendingBracket.md)
