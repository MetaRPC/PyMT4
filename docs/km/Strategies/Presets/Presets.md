# Preset យុទ្ធសាស្ត្រ និងហានិភ័យ

> dataclass តូចពីរដែលកំណត់ orchestrator នីមួយៗ ព្រមទាំង preset និង factory ដែលមានស្រាប់។

* **ប្រភព៖** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **ការសាកល្បង៖** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

orchestrator ទទួល `StrategyPreset` មួយ (ជួញដូរអ្វី / ចូលនៅឯណា) និង `RiskPreset` មួយ
(ហានិភ័យប៉ុន្មាន / ការពារយ៉ាងណា)៖

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset (preset យុទ្ធសាស្ត្រ)

ជួញដូរអ្វី និងចូលនៅឯណា។

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True មានន័យថា market, False មានន័យថា pending (ត្រូវការ entry_price)
    entry_price: float | None = None    # តម្លៃ pending order
    lots: float | None = None           # None -> គណនាទំហំតាមហានិភ័យ
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### ដែលមានស្រាប់ / factory (`strategy.py`)

| ឈ្មោះ | ការពិពណ៌នា |
|------|-------------|
| `MarketEURUSD` | preset market EURUSD (magic 777)។ |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD នៅ `price`។ |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | preset pending បែប breakout។ |

### factory តាម symbol (`strategy_symbols.py`)

factory limit/breakout សម្រាប់ឧបករណ៍ជាច្រើន — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … ព្រមទាំង `REGISTRY` dict របស់ពួកវា។

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset (preset ហានិភ័យ)

ហានិភ័យប៉ុន្មាន និងការពារយ៉ាងណា។

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # ផ្លាស់ទៅ breakeven បន្ទាប់ពី N pip
    be_plus_pips: float | None = None      # breakeven + N pip
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### ដែលមានស្រាប់ / ទម្រង់ហានិភ័យ

| ឈ្មោះ | ប្រភព | ការពិពណ៌នា |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`។ |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | ទម្រង់ហានិភ័យ scalping តឹង។ |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | ទម្រង់ហានិភ័យ swing ធំទូលាយ។ |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ហានិភ័យតាម ATR និង session

* **`risk_atr.py`** — បង្កើត `RiskPreset` ដែល stop ប្រែប្រួលតាមភាពប្រែប្រួលថ្មីៗ (ATR)។
* **`risk_session.py`** — កែហានិភ័យតាម session ជួញដូរ (ឧ. តឹងជាងនៅក្រៅម៉ោងសន្ទនីយភាព)។

---

## បង្កើតផ្ទាល់ខ្លួន

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="យុទ្ធសាស្ត្ររបស់ខ្ញុំ")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 មើលផងដែរ

* [Strategies — ទិដ្ឋភាពទូទៅ](../Strategies.Master.Overview.md)
* [ចូល market ម្តង](../Orchestrators_EN/MarketOneShot.md) · [Bracket + បើក Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — ការគណនាទំហំតាមហានិភ័យ](../../MT4Sugar/4.%20Risk_Sizing.md)
