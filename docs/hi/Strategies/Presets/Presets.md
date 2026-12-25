# रणनीति और जोखिम प्रीसेट

> वे दो छोटे dataclass जो हर ऑर्केस्ट्रेटर को कॉन्फ़िगर करते हैं, साथ ही तैयार प्रीसेट और फ़ैक्टरियां।

* **स्रोत:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **डेमो:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

ऑर्केस्ट्रेटर एक `StrategyPreset` (क्या/कहाँ एंट्री करें) और एक `RiskPreset`
(कितना जोखिम लें / कैसे सुरक्षा करें) लेते हैं:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

क्या और कहाँ एंट्री करें।

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = मार्केट, False = पेंडिंग (entry_price चाहिए)
    entry_price: float | None = None    # पेंडिंग-ऑर्डर भाव
    lots: float | None = None           # None -> जोखिम के अनुसार आकार
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### तैयार / फ़ैक्टरियां (`strategy.py`)

| नाम | विवरण |
|------|-------------|
| `MarketEURUSD` | मार्केट EURUSD प्रीसेट (magic 777)। |
| `LimitEURUSD(price)` | `price` पर BUY/SELL LIMIT EURUSD। |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | ब्रेकआउट-शैली का पेंडिंग प्रीसेट। |

### प्रति-सिंबल फ़ैक्टरियां (`strategy_symbols.py`)

कई इंस्ट्रूमेंट के लिए लिमिट/ब्रेकआउट फ़ैक्टरियां — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … साथ ही उनका `REGISTRY` dict।

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

कितना जोखिम लें और कैसे सुरक्षा करें।

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N पिप्स के बाद ब्रेकईवन पर ले जाएं
    be_plus_pips: float | None = None      # ब्रेकईवन + N पिप्स
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### तैयार / प्रोफ़ाइल

| नाम | स्रोत | विवरण |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`। |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | टाइट स्कैल्पिंग जोखिम प्रोफ़ाइल। |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | चौड़ी स्विंग जोखिम प्रोफ़ाइल। |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR- और सेशन-आधारित जोखिम

* **`risk_atr.py`** — ऐसा `RiskPreset` बनाता है जिसके स्टॉप हाल के उतार-चढ़ाव (ATR) के साथ स्केल होते हैं।
* **`risk_session.py`** — ट्रेडिंग सेशन के अनुसार जोखिम समायोजित करता है (जैसे तरल घंटों के बाहर टाइट)।

---

## अपना बनाएं

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="मेरी रणनीति")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 यह भी देखें

* [रणनीतियां — मुख्य अवलोकन](../Strategies.Master.Overview.md)
* [मार्केट वन-शॉट](../Orchestrators_EN/MarketOneShot.md) · [ब्रैकेट + ट्रेलिंग](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — जोखिम साइज़िंग](../../MT4Sugar/4.%20Risk_Sizing.md)
