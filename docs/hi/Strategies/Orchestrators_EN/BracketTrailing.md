# ब्रैकेट + ट्रेलिंग एक्टिवेशन

> SL/TP ब्रैकेट के साथ एंट्री करें; **ट्रेलिंग स्टॉप तभी चालू होता है** जब ट्रेड पर्याप्त मुनाफ़े में हो।

* **स्रोत:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **एंट्री:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **डेमो:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## यह क्या करता है

1. ब्रैकेट के साथ ऑर्डर खोलता है (`StrategyPreset` के अनुसार मार्केट या पेंडिंग)।
2. पोज़िशन का मुनाफ़ा पिप्स में पोल करता है।
3. जब मुनाफ़ा `activate_trailing_at_pips` तक पहुंचता है, तो यह `trailing_distance_pips` पर
   ट्रेलिंग स्टॉप **चालू** करता है (न मिलने पर `risk.trailing_pips` इस्तेमाल होता है), और
   `trailing_step_pips` स्टेप में ट्रेल करता है।
4. `dict` परिणाम लौटाता है।

खुले मुनाफ़े की सुरक्षा के लिए और जीतने वाले ट्रेड चलने देने के लिए इसका उपयोग करें, पहले पिप्स से ही ट्रेलिंग शुरू किए बिना।

---

## सिग्नेचर

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" या "sell"
    activate_trailing_at_pips: float = 12.0,        # ट्रेलिंग चालू होने से पहले ज़रूरी मुनाफ़ा
    trailing_distance_pips: float | None = None,    # ट्रेल दूरी; न मिले तो rp.trailing_pips
    trailing_step_pips: float = 1.0,                # ट्रेल स्टेप
    wait_fill_timeout_s: int = 1200,                # पेंडिंग-फ़िल टाइमआउट
    max_spread_pips: float | None = None,           # वैकल्पिक स्प्रेड गार्ड
    poll_interval_s: float = 1.0,                   # मुनाफ़ा पोल साइकिल
) -> dict
```

---

## उदाहरण

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # +12 पिप्स के बाद ट्रेलिंग शुरू करें
    trailing_step_pips=1,
)
```

> ट्रेलिंग MT4Sugar के [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) का उपयोग करती है; ब्रैकेट SL/TP `RiskPreset` से आते हैं।

---

## 📚 यह भी देखें

* [रणनीतियां — मुख्य अवलोकन](../Strategies.Master.Overview.md)
* [प्रीसेट](../Presets/Presets.md)
* [मार्केट वन-शॉट](./MarketOneShot.md) · [पेंडिंग ब्रैकेट](./PendingBracket.md)
