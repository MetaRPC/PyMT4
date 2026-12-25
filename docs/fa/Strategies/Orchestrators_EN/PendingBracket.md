# براکت معلق

> یک سفارش معلق را در قیمت انتخاب‌شده با براکت خودکار SL/TP بگذارید، سپس منتظر پر شدن آن بمانید.

* **منبع:** `Strategy/orchestrator/pending_bracket.py`
* **ورودی:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **دمو:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## چه کاری انجام می‌دهد

1. یک سفارش **معلق** (limit/stop) در `strategy.entry_price` با براکت از
   پیش‌تنظیم ریسک می‌گذارد.
2. تا `timeout_s` منتظر پر شدن سفارش می‌ماند.
3. یک نتیجه `dict` برمی‌گرداند (پر شده / هنوز معلق / مهلت تمام شده).

از آن برای ورودهایی از نوع «قیمت خود را بگذارید و صبر کنید تا بازار به سوی شما بیاید» استفاده کنید.

---

## امضای تابع

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # مدت انتظار برای پر شدن
) -> dict
```

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `svc` | `MT4Service` | سرویس متصل. |
| `strategy` | `StrategyPreset` | `use_market=False`، `entry_price` تنظیم‌شده (قیمت معلق)، `lots`، `magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` برای براکت. |
| `timeout_s` | `int` | پس از این تعداد ثانیه لغو/توقف انتظار. |

---

## مثال

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # یک BUY LIMIT حدود ۳۰ پیپ زیر بازار

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("کلیدهای نتیجه:", list(result.keys()))
```

> در یک دموی کوتاه معمولاً limit پر نمی‌شود — از `timeout_s` کوتاه استفاده کنید و پس از آن سفارش معلق را با [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) پاک کنید.

---

## 📚 همچنین ببینید

* [استراتژی‌ها — نمای کلی اصلی](../Strategies.Master.Overview.md)
* [پیش‌تنظیم‌ها](../Presets/Presets.md)
* [ورود یک‌باره بازار](./MarketOneShot.md) · [استرادل OCO](./OcoStraddle.md)
