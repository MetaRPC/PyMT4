# मार्केट वन-शॉट

> ऑटोमैटिक SL/TP ब्रैकेट के साथ मार्केट ऑर्डर खोलें — सबसे सरल ऑर्केस्ट्रेटर।

* **स्रोत:** `Strategy/orchestrator/market_one_shot.py`
* **एंट्री:** `run_market_one_shot(service, strategy, risk) -> dict`
* **डेमो:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## यह क्या करता है

1. `StrategyPreset` (सिंबल, लॉट, magic) और `RiskPreset` (पिप्स में sl/tp) पढ़ता है।
2. MT4Sugar के ज़रिए **मार्केट** ऑर्डर खोलता है।
3. ब्रैकेट जोड़ता है — स्टॉप-लॉस और टेक-प्रॉफिट जोखिम प्रीसेट के पिप्स से निकाले जाते हैं।
4. खुले ऑर्डर / परिणाम का वर्णन करने वाला `dict` लौटाता है।

जब आप बस एक कॉल में सुरक्षित मार्केट एंट्री चाहते हों, तब इसका उपयोग करें।

---

## सिग्नेचर

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `svc` | `MT4Service` | कनेक्टेड सर्विस (या अंदर `service.sugar` इस्तेमाल होता है)। |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`। `use_market=True`। |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — साइज़िंग और ब्रैकेट। |

**लौटाता है:** परिणाम वाला `dict` (टिकट और वे कुंजियां जो ऑर्केस्ट्रेटर रिपोर्ट करता है)।

---

## उदाहरण

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("परिणाम कुंजियां:", list(result.keys()))
```

> अगर `StrategyPreset` में `lots` छोड़ा गया हो, तो साइज़िंग MT4Sugar के `calc_lot_by_risk` के ज़रिए `risk_percent` + `sl_pips` से आ सकती है।

---

## 📚 यह भी देखें

* [रणनीतियां — मुख्य अवलोकन](../Strategies.Master.Overview.md)
* [प्रीसेट](../Presets/Presets.md)
* [ब्रैकेट + ट्रेलिंग](./BracketTrailing.md) · [पेंडिंग ब्रैकेट](./PendingBracket.md)
