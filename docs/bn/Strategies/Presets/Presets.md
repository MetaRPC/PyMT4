# স্ট্র্যাটেজি ও ঝুঁকি প্রিসেট

> প্রতিটি অর্কেস্ট্রেটর কনফিগার করা দুটি ছোট dataclass, এবং তৈরি প্রিসেট ও ফ্যাক্টরি।

* **সোর্স:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **ডেমো:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

অর্কেস্ট্রেটর একটি `StrategyPreset` (কী/কোথায় এন্ট্রি) এবং একটি `RiskPreset`
(কত ঝুঁকি নিতে / কীভাবে সুরক্ষা) নেয়:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

কী এবং কোথায় এন্ট্রি করতে হবে।

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = মার্কেট, False = পেন্ডিং (entry_price লাগে)
    entry_price: float | None = None    # পেন্ডিং-অর্ডারের দাম
    lots: float | None = None           # None -> ঝুঁকি অনুযায়ী সাইজ
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### তৈরি / ফ্যাক্টরি (`strategy.py`)

| নাম | বিবরণ |
|------|-------------|
| `MarketEURUSD` | মার্কেট EURUSD প্রিসেট (magic 777)। |
| `LimitEURUSD(price)` | `price`-এ একটি BUY/SELL LIMIT EURUSD। |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | ব্রেকআউট-ধরনের পেন্ডিং প্রিসেট। |

### প্রতি-সিম্বল ফ্যাক্টরি (`strategy_symbols.py`)

অনেক ইনস্ট্রুমেন্টের জন্য limit/breakout ফ্যাক্টরি — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … এবং এগুলোর একটি `REGISTRY` dict।

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

কত ঝুঁকি নিতে হবে এবং কীভাবে সুরক্ষা দিতে হবে।

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N পিপ পর ব্রেকইভেনে সরান
    be_plus_pips: float | None = None      # ব্রেকইভেন + N পিপ
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### তৈরি / প্রোফাইল

| নাম | সোর্স | বিবরণ |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`। |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | টাইট স্ক্যাল্পিং ঝুঁকি প্রোফাইল। |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | প্রশস্ত সুইং ঝুঁকি প্রোফাইল। |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR ও সেশন-ভিত্তিক ঝুঁকি

* **`risk_atr.py`** — এমন একটি `RiskPreset` তৈরি করে যার স্টপ সাম্প্রতিক ভোলাটিলিটি (ATR) অনুযায়ী স্কেল হয়।
* **`risk_session.py`** — ট্রেডিং সেশন অনুযায়ী ঝুঁকি সমন্বয় করে (যেমন তরল ঘণ্টার বাইরে আরও টাইট)।

---

## নিজের তৈরি করুন

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="আমার স্ট্র্যাটেজি")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 আরও দেখুন

* [Strategies — প্রধান ওভারভিউ](../Strategies.Master.Overview.md)
* [মার্কেট ওয়ান-শট](../Orchestrators_EN/MarketOneShot.md) · [ব্র্যাকেট + ট্রেইলিং](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — ঝুঁকিভিত্তিক সাইজ](../../MT4Sugar/4.%20Risk_Sizing.md)
