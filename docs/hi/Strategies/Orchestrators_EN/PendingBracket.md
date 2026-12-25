# पेंडिंग ब्रैकेट

> चुने हुए भाव पर ऑटोमैटिक SL/TP ब्रैकेट के साथ पेंडिंग ऑर्डर लगाएं, फिर उसके फ़िल होने का इंतज़ार करें।

* **स्रोत:** `Strategy/orchestrator/pending_bracket.py`
* **एंट्री:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **डेमो:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## यह क्या करता है

1. `strategy.entry_price` पर जोखिम प्रीसेट से ब्रैकेट के साथ **पेंडिंग** ऑर्डर (लिमिट/स्टॉप) लगाता है।
2. ऑर्डर फ़िल होने के लिए `timeout_s` तक इंतज़ार करता है।
3. `dict` परिणाम लौटाता है (फ़िल हुआ / अभी पेंडिंग / टाइमआउट)।

"अपना भाव सेट करें और बाज़ार के आपके पास आने का इंतज़ार करें" वाली एंट्री के लिए इसका उपयोग करें।

---

## सिग्नेचर

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # फ़िल का कितनी देर इंतज़ार करें
) -> dict
```

| पैरामीटर | प्रकार | विवरण |
|-----------|------|-------------|
| `svc` | `MT4Service` | कनेक्टेड सर्विस। |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` सेट (पेंडिंग भाव), `lots`, `magic`। |
| `risk` | `RiskPreset` | ब्रैकेट के लिए `sl_pips` / `tp_pips`। |
| `timeout_s` | `int` | इतने सेकंड बाद कैंसल करें / इंतज़ार रोकें। |

---

## उदाहरण

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # बाज़ार से ~30 पिप्स नीचे BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("परिणाम कुंजियां:", list(result.keys()))
```

> छोटे डेमो में लिमिट आमतौर पर फ़िल नहीं होती — छोटा `timeout_s` इस्तेमाल करें और बाद में पेंडिंग ऑर्डर [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) से साफ़ करें।

---

## 📚 यह भी देखें

* [रणनीतियां — मुख्य अवलोकन](../Strategies.Master.Overview.md)
* [प्रीसेट](../Presets/Presets.md)
* [मार्केट वन-शॉट](./MarketOneShot.md) · [OCO स्ट्रैडल](./OcoStraddle.md)
