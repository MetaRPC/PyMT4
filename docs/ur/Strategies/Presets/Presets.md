# حکمتِ عملی اور رسک پری سیٹس

> وہ دو چھوٹے dataclass جو ہر آرکیسٹریٹر کو ترتیب دیتے ہیں، نیز تیار پری سیٹس اور فیکٹریاں۔

* **ماخذ:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **ڈیمو:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

آرکیسٹریٹرز ایک `StrategyPreset` (کیا/کہاں داخل ہونا ہے) اور ایک `RiskPreset`
(کتنا رسک / تحفظ) لیتے ہیں:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

کیا اور کہاں داخل ہونا ہے۔

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = مارکیٹ، False = پینڈنگ (entry_price درکار)
    entry_price: float | None = None    # پینڈنگ آرڈر کی قیمت
    lots: float | None = None           # None -> رسک کے مطابق سائز
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### تیار / فیکٹریاں (`strategy.py`)

| نام | تفصیل |
|------|-------------|
| `MarketEURUSD` | مارکیٹ EURUSD پری سیٹ (magic 777)۔ |
| `LimitEURUSD(price)` | `price` پر EURUSD کا BUY/SELL LIMIT۔ |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | بریک آؤٹ طرز کا پینڈنگ پری سیٹ۔ |

### فی symbol فیکٹریاں (`strategy_symbols.py`)

کئی آلات کے لیے limit/breakout فیکٹریاں — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … نیز ان کا ایک `REGISTRY` dict۔

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

کتنا رسک لینا ہے اور تحفظ کیسے کرنا ہے۔

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N pips کے بعد بریک ایون پر منتقل کریں
    be_plus_pips: float | None = None      # بریک ایون + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### تیار / پروفائلز

| نام | ماخذ | تفصیل |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | تنگ اسکیلپنگ رسک پروفائلز۔ |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | وسیع سوئنگ رسک پروفائلز۔ |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR اور سیشن پر مبنی رسک

* **`risk_atr.py`** — ایسا `RiskPreset` بناتا ہے جس کے اسٹاپ حالیہ اتار چڑھاؤ (ATR) کے ساتھ بڑھتے گھٹتے ہیں۔
* **`risk_session.py`** — ٹریڈنگ سیشن کے مطابق رسک ایڈجسٹ کرتا ہے (مثلاً سیال گھنٹوں کے باہر تنگ)۔

---

## اپنا بنائیں

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="میری حکمتِ عملی")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 یہ بھی دیکھیں

* [حکمتِ عملیاں — مرکزی جائزہ](../Strategies.Master.Overview.md)
* [مارکیٹ ون شاٹ](../Orchestrators_EN/MarketOneShot.md) · [بریکٹ + ٹریلنگ](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — رسک سائزنگ](../../MT4Sugar/4.%20Risk_Sizing.md)
