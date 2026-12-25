# ग्रिड DCA (साझा SL)

> औसत (DCA) एंट्री का ग्रिड, जो सभी **एक साझा स्टॉप-लॉस** इस्तेमाल करती हैं।

* **स्रोत:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **एंट्री:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **डेमो:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## यह क्या करता है

1. `base_price` से (`None` हो तो मिड भाव) `side` दिशा में `steps` पेंडिंग ऑर्डर की सीढ़ी लगाता है,
   जो `step_pips` की दूरी पर होते हैं।
2. जैसे-जैसे लेग फ़िल होते हैं (कम से कम `arm_when_filled_at_least`), यह `sl_anchor` के अनुसार
   **एक साझा स्टॉप-लॉस** मैनेज करता है।
3. जोखिम को ग्रिड में बांटता है (`risk_mode="split_total"`) या हर लेग पर पूरा जोखिम लेता है
   (`"per_leg_full"`)।
4. `dict` परिणाम लौटाता है।

एक नियंत्रित जोखिम सीमा के साथ किसी मूव में औसत एंट्री के लिए इसका उपयोग करें — रेंज / मीन-रिवर्ज़न में सबसे उपयुक्त।

---

## सिग्नेचर

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> मिड भाव
    arm_when_filled_at_least: int = 1,       # N फ़िल के बाद साझा SL मैनेज करें
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # बांटते समय कुल जोखिम
    # ... और ट्यूनिंग विकल्प
) -> dict
```

---

## उदाहरण

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ जैसे-जैसे ज़्यादा लेग फ़िल होते हैं, ग्रिड एक्सपोज़र बढ़ाता है — `steps` सीमित रखें और साझा SL टाइट रखें।

---

## 📚 यह भी देखें

* [रणनीतियां — मुख्य अवलोकन](../Strategies.Master.Overview.md)
* [प्रीसेट](../Presets/Presets.md)
* [OCO स्ट्रैडल](./OcoStraddle.md) · [पेंडिंग ब्रैकेट](./PendingBracket.md)
