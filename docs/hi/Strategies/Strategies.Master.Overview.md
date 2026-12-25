# रणनीतियां — मुख्य अवलोकन

> जल्दी समझने के लिए एक पेज: PyMT4 के साथ आने वाले तैयार **ऑर्केस्ट्रेटर** और **प्रीसेट**, कोई एक कैसे चुनें, और हर स्पेक के लिंक।

---

## ⚠️ केवल शिक्षा और डेमो के लिए

यहाँ दिए गए ऑर्केस्ट्रेटर और प्रीसेट **डेमो उदाहरण** हैं — अपनी रणनीतियां बनाने के टेम्पलेट, प्रोडक्शन ट्रेडिंग सिस्टम नहीं।

- सरल लॉजिक, पोर्टफोलियो-स्तर के जोखिम नियंत्रण नहीं, आर्थिक कैलेंडर इंटीग्रेशन नहीं।
- **केवल डेमो अकाउंट।** कोड पढ़ें, डेमो पर टेस्ट करें, लाइव सोचने से पहले अपना जोखिम प्रबंधन जोड़ें।
- ट्रेडिंग में नुकसान का बड़ा जोखिम होता है; आपके फ़ैसलों की ज़िम्मेदारी आपकी है।

ये रिपॉज़िटरी में `Strategy/orchestrator/` और `Strategy/presets/` के अंतर्गत हैं, और [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) से चलते हैं। नंबर वाले उदाहरण `11`–`16` इन्हें चलाते हैं।

---

## 🚦 ऑर्केस्ट्रेटर

हर ऑर्केस्ट्रेटर एक `async def run_*(service, strategy, risk, ...)` कोरूटीन है जो
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (क्या/कहाँ एंट्री करें) और
[`RiskPreset`](./Presets/Presets.md#riskpreset) (कितना जोखिम लें / कैसे सुरक्षा करें) लेता है, और
`dict` परिणाम लौटाता है।

| ऑर्केस्ट्रेटर | एंट्री | यह क्या करता है | डेमो |
|--------------|-------|--------------|------|
| **[मार्केट वन-शॉट](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | ऑटोमैटिक SL/TP ब्रैकेट के साथ मार्केट ऑर्डर खोलें। | `python main.py market` (11) |
| **[ब्रैकेट + ट्रेलिंग](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | ब्रैकेट के साथ एंट्री; भाव पर्याप्त मुनाफ़े में जाने पर ट्रेलिंग स्टॉप चालू होता है। | `python main.py trailing` (12) |
| **[ग्रिड DCA (साझा SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | औसत एंट्री का ग्रिड, जो एक साझा स्टॉप-लॉस इस्तेमाल करता है। | `python main.py grid` (13) |
| **[OCO स्ट्रैडल](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | ऊपर बाय-स्टॉप + नीचे सेल-स्टॉप; एक ट्रिगर होता है, दूसरा कैंसल (ब्रेकआउट)। | `python main.py oco` (14) |
| **[पेंडिंग ब्रैकेट](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | ऑटोमैटिक ब्रैकेट के साथ पेंडिंग ऑर्डर लगाएं, फ़िल का इंतज़ार करें। | `python main.py pending` (15) |

---

## 🎛️ प्रीसेट

दो छोटे dataclass हर ऑर्केस्ट्रेटर को कॉन्फ़िगर करते हैं (देखें **[प्रीसेट](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`।
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`।

तैयार प्रीसेट और फ़ैक्टरियां भी साथ आती हैं — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, जोखिम प्रोफ़ाइल (`ScalperEURUSD()`, `SwingEURUSD()`), प्रति-सिंबल फ़ैक्टरियां (`strategy_symbols`), साथ ही ATR- और सेशन-आधारित जोखिम। उदाहरण `16` (`python main.py presets`) इन्हें सब प्रिंट करता है।

---

## 🔌 उपयोग पैटर्न (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 कौन सा ऑर्केस्ट्रेटर?

* **सुरक्षा के साथ सरल एंट्री** → [मार्केट वन-शॉट](./Orchestrators_EN/MarketOneShot.md)
* **जीतने वाले ट्रेड चलने दें** → [ब्रैकेट + ट्रेलिंग](./Orchestrators_EN/BracketTrailing.md)
* **रेंज में औसत एंट्री** → [ग्रिड DCA](./Orchestrators_EN/GridDCA.md)
* **किसी भी दिशा में ब्रेकआउट ट्रेड** → [OCO स्ट्रैडल](./Orchestrators_EN/OcoStraddle.md)
* **ब्रैकेट के साथ किसी भाव पर इंतज़ार** → [पेंडिंग ब्रैकेट](./Orchestrators_EN/PendingBracket.md)

---

## 📖 संबंधित दस्तावेज़

* [MT4Account — मुख्य अवलोकन](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — अवलोकन](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — मुख्य अवलोकन](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC स्ट्रीम प्रबंधन](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode सैंडबॉक्स](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*सुरक्षित ट्रेड करें, साफ़ कोड लिखें — और जो खोलें उसे हमेशा बंद करें।*
