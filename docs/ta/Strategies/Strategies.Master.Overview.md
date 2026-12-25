# Strategies — முதன்மை மேலோட்டம்

> விரைவாகப் புரிந்துகொள்ள ஒரே பக்கம்: PyMT4-உடன் வரும் தயார் **orchestrator**-களும் **preset**-களும், ஒன்றை எவ்வாறு தேர்வு செய்வது, ஒவ்வொரு விவரக்குறிப்புக்கான இணைப்புகள்.

---

## ⚠️ கல்வி மற்றும் விளக்கத்திற்கு மட்டும்

இங்குள்ள orchestrator-களும் preset-களும் **விளக்க எடுத்துக்காட்டுகள்** — உங்கள் சொந்த strategy-களை உருவாக்கும் வார்ப்புருக்கள்; production வர்த்தக அமைப்புகள் அல்ல.

- எளிமைப்படுத்தப்பட்ட தர்க்கம்; portfolio அளவிலான risk கட்டுப்பாடுகள் இல்லை; பொருளாதார நாட்காட்டி ஒருங்கிணைப்பு இல்லை.
- **Demo கணக்குகள் மட்டும்.** code-ஐப் படியுங்கள், demo-வில் சோதியுங்கள், live-ஐக் கருதும் முன் உங்கள் சொந்த risk மேலாண்மையைச் சேர்க்கவும்.
- வர்த்தகத்தில் கணிசமான இழப்பு risk உள்ளது; உங்கள் முடிவுகளுக்கு நீங்களே பொறுப்பு.

அவை repo-வில் `Strategy/orchestrator/` மற்றும் `Strategy/presets/` கீழ் உள்ளன; [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) மூலம் இயக்கப்படுகின்றன. எண் இடப்பட்ட எடுத்துக்காட்டுகள் `11`–`16` அவற்றை இயக்குகின்றன.

---

## 🚦 Orchestrator-கள்

ஒவ்வொரு orchestrator-ம் ஒரே `async def run_*(service, strategy, risk, ...)` coroutine; இது
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (எதை/எங்கே நுழைய வேண்டும்) மற்றும்
[`RiskPreset`](./Presets/Presets.md#riskpreset) (எவ்வளவு risk எடுக்க / பாதுகாக்க) ஆகியவற்றை எடுத்து,
`dict` முடிவைத் திருப்பி அளிக்கிறது.

| Orchestrator | நுழைவு | என்ன செய்கிறது | Demo |
|--------------|-------|--------------|------|
| **[Market One-Shot](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | தானியங்கி SL/TP bracket-உடன் market order-ஐத் திறக்கும். | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | bracket-உடன் நுழைவு; விலை போதுமான அளவு லாபத்தில் இருக்கும்போது trailing stop இயங்கும். | `python main.py trailing` (12) |
| **[Grid DCA (பொதுவான SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | ஒரே பொதுவான stop-loss-ஐப் பகிரும் சராசரி நுழைவுகளின் grid. | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | மேலே buy-stop + கீழே sell-stop; ஒன்று தூண்டப்படும், மற்றொன்று ரத்து (breakout). | `python main.py oco` (14) |
| **[Pending Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | தானியங்கி bracket-உடன் pending order வைத்து, fill-க்காகக் காத்திருக்கும். | `python main.py pending` (15) |

---

## 🎛️ Preset-கள்

இரண்டு சிறிய dataclass-கள் ஒவ்வொரு orchestrator-ஐயும் உள்ளமைக்கின்றன (**[Presets](./Presets/Presets.md)** பார்க்கவும்):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`.

தயார் preset-களும் factory-களும் வருகின்றன — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, risk profile-கள் (`ScalperEURUSD()`, `SwingEURUSD()`), ஒவ்வொரு symbol-க்கான factory-கள் (`strategy_symbols`), மேலும் ATR மற்றும் session அடிப்படையிலான risk. எடுத்துக்காட்டு `16` (`python main.py presets`) அனைத்தையும் அச்சிடும்.

---

## 🔌 பயன்பாட்டு முறை (Python async/await)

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

## 🧭 எந்த orchestrator?

* **பாதுகாப்புடன் எளிய நுழைவு** → [Market One-Shot](./Orchestrators_EN/MarketOneShot.md)
* **லாப order-களைத் தொடர விடுங்கள்** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **ஒரு வரம்பில் சராசரிப்படுத்துங்கள்** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **எந்தத் திசையிலும் breakout வர்த்தகம்** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **bracket-உடன் ஒரு விலையில் காத்திருங்கள்** → [Pending Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 தொடர்புடைய ஆவணங்கள்

* [MT4Account — முதன்மை மேலோட்டம்](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — மேலோட்டம்](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — முதன்மை மேலோட்டம்](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC Stream மேலாண்மை](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*பாதுகாப்பாக வர்த்தகம் செய்யுங்கள், code-ஐத் தெளிவாக எழுதுங்கள் — திறந்தவற்றை எப்போதும் மூடுங்கள்.*
