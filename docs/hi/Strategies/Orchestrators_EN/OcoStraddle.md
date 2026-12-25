# OCO स्ट्रैडल (ब्रेकआउट)

> दो-दिशा ब्रेकआउट: भाव के **ऊपर बाय-स्टॉप + नीचे सेल-स्टॉप**; जब एक ट्रिगर होता है, दूसरा कैंसल हो जाता है (OCO)।

* **स्रोत:** `Strategy/orchestrator/oco_straddle.py`
* **एंट्री:** `run_oco_straddle(service, strategy, risk, ...)`
* **डेमो:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## यह क्या करता है

1. मौजूदा भाव से `offset_pips` ऊपर **बाय स्टॉप** और `offset_pips` नीचे **सेल स्टॉप** लगाता है,
   हर एक के अपने ब्रैकेट के साथ।
2. `timeout_s` तक इंतज़ार करता है। जब एक साइड ट्रिगर होता है, तो यह **विपरीत** पेंडिंग ऑर्डर कैंसल करता है।
3. हर लेग का आकार `risk_mode` के अनुसार तय करता है (`"per_leg_full"` = हर लेग पर पूरा जोखिम)।
4. `dict` परिणाम लौटाता है।

किसी भी दिशा में ब्रेकआउट पकड़ने के लिए इसका उपयोग करें (जैसे न्यूज़ या कंसॉलिडेशन के आसपास)।

---

## सिग्नेचर

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # स्टॉप के लिए भाव के ऊपर/नीचे दूरी
    timeout_s: int = 1200,              # ब्रेकआउट का कितनी देर इंतज़ार करें
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## उदाहरण

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> तेज़ ब्रेकआउट के दौरान स्लिपेज थोड़ी देर दोनों लेग ट्रिगर कर सकता है — एक फ़िल होते ही ऑर्केस्ट्रेटर हारने वाले को कैंसल कर देता है।

---

## 📚 यह भी देखें

* [रणनीतियां — मुख्य अवलोकन](../Strategies.Master.Overview.md)
* [प्रीसेट](../Presets/Presets.md)
* [ग्रिड DCA](./GridDCA.md) · [पेंडिंग ब्रैकेट](./PendingBracket.md)
