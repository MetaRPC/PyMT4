# پیش‌تنظیم‌های استراتژی و ریسک

> دو dataclass کوچک که هر ارکستراتور را پیکربندی می‌کنند، به‌علاوه پیش‌تنظیم‌ها و کارخانه‌های آماده.

* **منبع:** `Strategy/presets/` (`strategy.py`، `risk.py`، `risk_profiles.py`، `risk_atr.py`، `risk_session.py`، `strategy_symbols.py`)
* **دمو:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

ارکستراتورها یک `StrategyPreset` (چه چیزی/کجا وارد شود) و یک `RiskPreset`
(چقدر ریسک / چگونه محافظت) می‌گیرند:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

چه چیزی و کجا وارد شود.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = بازار، False = معلق (به entry_price نیاز دارد)
    entry_price: float | None = None    # قیمت سفارش معلق
    lots: float | None = None           # None -> اندازه بر اساس ریسک
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### آماده / کارخانه‌ها (`strategy.py`)

| نام | توضیح |
|------|-------------|
| `MarketEURUSD` | پیش‌تنظیم بازار EURUSD (magic برابر 777). |
| `LimitEURUSD(price)` | یک BUY/SELL LIMIT روی EURUSD در `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | یک پیش‌تنظیم معلق به سبک شکست. |

### کارخانه‌های هر نماد (`strategy_symbols.py`)

کارخانه‌های limit/شکست برای بسیاری از ابزارها — `LimitGBPUSD(price)`، `LimitXAUUSD(price)`،
`BreakoutGBPUSD`، `BreakoutXAUUSD`، … به‌علاوه یک dict به نام `REGISTRY` از آن‌ها.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

چقدر ریسک شود و چگونه محافظت شود.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # پس از N پیپ به نقطه سربه‌سر منتقل شود
    be_plus_pips: float | None = None      # نقطه سربه‌سر + N پیپ
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### آماده / پروفایل‌ها

| نام | منبع | توضیح |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | پروفایل‌های ریسک اسکالپ تنگ. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | پروفایل‌های ریسک سوئینگ بازتر. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ریسک مبتنی بر ATR و نشست معاملاتی

* **`risk_atr.py`** — یک `RiskPreset` می‌سازد که حدهای ضررش با نوسان اخیر (ATR) مقیاس می‌گیرند.
* **`risk_session.py`** — ریسک را بر اساس نشست معاملاتی تنظیم می‌کند (مثلاً تنگ‌تر بیرون از ساعات نقدشونده).

---

## پیش‌تنظیم خودتان را بسازید

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="استراتژی من")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 همچنین ببینید

* [استراتژی‌ها — نمای کلی اصلی](../Strategies.Master.Overview.md)
* [ورود یک‌باره بازار](../Orchestrators_EN/MarketOneShot.md) · [براکت + حد ضرر متحرک](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — اندازه‌گذاری ریسک](../../MT4Sugar/4.%20Risk_Sizing.md)
