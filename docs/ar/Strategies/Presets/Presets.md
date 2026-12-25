# إعدادات الاستراتيجية والمخاطر المسبقة

> الصنفان الصغيران من نوع dataclass اللذان يضبطان كل منسّق، إضافة إلى الإعدادات المسبقة والمصانع الجاهزة.

* **المصدر:** `Strategy/presets/` (`strategy.py`، `risk.py`، `risk_profiles.py`، `risk_atr.py`، `risk_session.py`، `strategy_symbols.py`)
* **العرض التجريبي:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

تأخذ المنسّقات `StrategyPreset` واحدًا (ماذا/أين تدخل) و`RiskPreset` واحدًا
(كم تخاطر / كيف تحمي):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

ماذا وأين تدخل.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = سوق، False = معلّق (يحتاج entry_price)
    entry_price: float | None = None    # سعر الأمر المعلّق
    lots: float | None = None           # None -> الحجم وفق المخاطر
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### جاهز / مصانع (`strategy.py`)

| الاسم | الوصف |
|------|-------------|
| `MarketEURUSD` | إعداد مسبق لسوق EURUSD (magic 777). |
| `LimitEURUSD(price)` | أمر BUY/SELL LIMIT على EURUSD عند `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | إعداد مسبق معلّق بأسلوب الاختراق. |

### مصانع لكل رمز (`strategy_symbols.py`)

مصانع limit/breakout لكثير من الأدوات — `LimitGBPUSD(price)`، `LimitXAUUSD(price)`،
`BreakoutGBPUSD`، `BreakoutXAUUSD`، … إضافة إلى قاموس `REGISTRY` لها.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

كم تخاطر وكيف تحمي.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # الانتقال إلى نقطة التعادل بعد N نقطة
    be_plus_pips: float | None = None      # نقطة التعادل + N نقطة
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### جاهز / ملفات تعريف

| الاسم | المصدر | الوصف |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | ملفات مخاطر ضيقة للمضاربة السريعة. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | ملفات مخاطر أوسع لتداول التأرجح. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### مخاطر مبنية على ATR والجلسة

* **`risk_atr.py`** — يبني `RiskPreset` تتناسب فيه مستويات الوقف مع التقلب الأخير (ATR).
* **`risk_session.py`** — يضبط المخاطر حسب جلسة التداول (مثل تضييقها خارج ساعات السيولة).

---

## ابنِ إعدادك الخاص

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="استراتيجيتي")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 انظر أيضًا

* [الاستراتيجيات — نظرة عامة شاملة](../Strategies.Master.Overview.md)
* [أمر سوق لمرة واحدة](../Orchestrators_EN/MarketOneShot.md) · [قوس الحماية + الوقف المتحرك](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — تحجيم المخاطر](../../MT4Sugar/4.%20Risk_Sizing.md)
