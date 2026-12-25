# Strategies — အဓိက အကျဉ်းချုပ်

> အမြန် လမ်းညွှန်ရန် စာမျက်နှာတစ်ခု: PyMT4 နှင့်အတူ ပါရှိသော အဆင်သင့် **orchestrator** များနှင့် **preset** များ၊ တစ်ခုကို မည်သို့ ရွေးချယ်ရမည်၊ နှင့် spec တစ်ခုချင်းစီသို့ လင့်ခ်များ။

---

## ⚠️ ပညာရေးနှင့် သရုပ်ပြအတွက်သာ

ဤနေရာရှိ orchestrator နှင့် preset များသည် **သရုပ်ပြ ဥပမာများ** ဖြစ်သည် — ကိုယ်ပိုင် strategy များ တည်ဆောက်ရန် ပုံစံများဖြစ်ပြီး production trading စနစ်များ မဟုတ်ပါ။

- ရိုးရှင်းအောင် ပြုလုပ်ထားသော logic၊ portfolio အဆင့် risk ထိန်းချုပ်မှု မရှိ၊ economic-calendar ပေါင်းစပ်မှု မရှိ။
- **Demo account များသာ။** code ကို လေ့လာပါ၊ demo တွင် စမ်းသပ်ပါ၊ live တစ်ခုခုကို စဉ်းစားမီ ကိုယ်ပိုင် risk management ထည့်ပါ။
- Trading တွင် ဆုံးရှုံးမှု အန္တရာယ် ကြီးမားသည်။ ဆုံးဖြတ်ချက်များအတွက် သင် တာဝန်ရှိသည်။

၎င်းတို့သည် repo အတွင်း `Strategy/orchestrator/` နှင့် `Strategy/presets/` တွင် ရှိပြီး [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ဖြင့် မောင်းနှင်သည်။ နံပါတ်တပ် ဥပမာ `11`–`16` များက ၎င်းတို့ကို run လုပ်သည်။

---

## 🚦 Orchestrator များ

orchestrator တစ်ခုချင်းစီသည် `async def run_*(service, strategy, risk, ...)` coroutine တစ်ခုဖြစ်ပြီး
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (ဘာကို/ဘယ်မှာ ဝင်မည်) နှင့်
[`RiskPreset`](./Presets/Presets.md#riskpreset) (မည်မျှ risk ယူမည် / ကာကွယ်မည်) ကို လက်ခံကာ
`dict` ရလဒ်ကို ပြန်ပေးသည်။

| Orchestrator | ခေါ်ဆိုမှု | လုပ်ဆောင်ချက် | သရုပ်ပြ |
|--------------|-------|--------------|------|
| **[Market တစ်ကြိမ်ဝင်ခြင်း](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | SL/TP bracket အလိုအလျောက်ပါသော market order ကို ဖွင့်သည်။ | `python main.py market` (11) |
| **[Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | bracket ဖြင့် ဝင်သည်။ ဈေးနှုန်း အမြတ်ရရှိမှု လုံလောက်သောအခါ trailing stop ဖွင့်သည်။ | `python main.py trailing` (12) |
| **[Grid DCA (SL တူညီ)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | stop-loss တစ်ခုတည်း မျှသုံးသော averaging entry များ၏ grid။ | `python main.py grid` (13) |
| **[OCO Straddle](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | အပေါ်တွင် buy-stop + အောက်တွင် sell-stop။ တစ်ခု trigger ဖြစ်လျှင် အခြားတစ်ခု ပယ်ဖျက်သည် (breakout)။ | `python main.py oco` (14) |
| **[Pending order Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | bracket အလိုအလျောက်ပါသော pending order ထားပြီး fill စောင့်သည်။ | `python main.py pending` (15) |

---

## 🎛️ Preset များ

dataclass အသေးနှစ်ခုက orchestrator တိုင်းကို configure လုပ်သည် (**[Preset များ](./Presets/Presets.md)** ကို ကြည့်ပါ):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`။
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`။

အဆင်သင့် preset နှင့် factory များလည်း ပါရှိသည် — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, risk profile များ (`ScalperEURUSD()`, `SwingEURUSD()`), symbol တစ်ခုချင်း factory များ (`strategy_symbols`), ထို့အပြင် ATR နှင့် session အခြေခံ risk။ ဥပမာ `16` (`python main.py presets`) က ၎င်းတို့အားလုံးကို print လုပ်သည်။

---

## 🔌 အသုံးပြုပုံ (Python async/await)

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

## 🧭 မည်သည့် orchestrator ကို ရွေးမည်နည်း။

* **ကာကွယ်မှုပါသော ရိုးရှင်းသည့် ဝင်ရောက်မှု** → [Market တစ်ကြိမ်ဝင်ခြင်း](./Orchestrators_EN/MarketOneShot.md)
* **အမြတ်ရသူများကို ဆက်လက်ထားရှိရန်** → [Bracket + Trailing](./Orchestrators_EN/BracketTrailing.md)
* **range အတွင်း ပျမ်းမျှဝင်ရန်** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **breakout ကို နှစ်ဖက်စလုံး ကုန်သွယ်ရန်** → [OCO Straddle](./Orchestrators_EN/OcoStraddle.md)
* **ဈေးနှုန်းတစ်ခုတွင် bracket ဖြင့် စောင့်ရန်** → [Pending order Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 ဆက်စပ် စာရွက်စာတမ်း

* [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — အကျဉ်းချုပ်](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — အဓိက အကျဉ်းချုပ်](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*လုံခြုံစွာ ကုန်သွယ်ပါ၊ code ကို သန့်ရှင်းစွာ ရေးပါ — ဖွင့်ထားသမျှကို အမြဲ ပိတ်ပါ။*
