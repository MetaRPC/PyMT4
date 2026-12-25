# Strategies — ទិដ្ឋភាពទូទៅ

> ទំព័រមួយសម្រាប់ស្គាល់រហ័ស៖ **orchestrator** និង **preset** ដែលភ្ជាប់មកជាមួយ PyMT4 របៀបជ្រើសរើស និងតំណទៅឯកសារលម្អិតនីមួយៗ។

---

## ⚠️ សម្រាប់ការសិក្សា និងការបង្ហាញតែប៉ុណ្ណោះ

orchestrator និង preset នៅទីនេះគឺជា**ឧទាហរណ៍បង្ហាញ** — គំរូសម្រាប់បង្កើត strategy ផ្ទាល់ខ្លួន មិនមែនជាប្រព័ន្ធជួញដូរសម្រាប់ប្រើពិតទេ។

- តក្កវិជ្ជាសាមញ្ញ គ្មានការគ្រប់គ្រងហានិភ័យកម្រិត portfolio គ្មានការភ្ជាប់ប្រតិទិនសេដ្ឋកិច្ច។
- **គណនី demo តែប៉ុណ្ណោះ។** សិក្សាកូដ សាកល្បងលើ demo បន្ថែមការគ្រប់គ្រងហានិភ័យផ្ទាល់ខ្លួន មុនពិចារណាជួញដូរពិត។
- ការជួញដូរមានហានិភ័យខាតបង់ខ្ពស់។ ការសម្រេចចិត្តជារបស់អ្នក។

ពួកវាស្ថិតក្នុង repo ក្រោម `Strategy/orchestrator/` និង `Strategy/presets/` ហើយដំណើរការតាម [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)។ ឧទាហរណ៍លេខ `11`–`16` ដំណើរការពួកវា។

---

## 🚦 Orchestrator (អ្នកសម្របសម្រួល)

orchestrator នីមួយៗគឺជា coroutine `async def run_*(service, strategy, risk, ...)` តែមួយ ដែល
ទទួល [`StrategyPreset`](./Presets/Presets.md#strategypreset) (ជួញដូរអ្វី / ចូលនៅឯណា) និង
[`RiskPreset`](./Presets/Presets.md#riskpreset) (ហានិភ័យប៉ុន្មាន / ការពារយ៉ាងណា) ហើយត្រឡប់
លទ្ធផល `dict`។

| Orchestrator (អ្នកសម្របសម្រួល) | ចំណុចចូល | អ្វីដែលវាធ្វើ | ការសាកល្បង |
|--------------|-------|--------------|------|
| **[ចូល market ម្តង](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | បើក market order ជាមួយ bracket SL/TP ស្វ័យប្រវត្តិ។ | `python main.py market` (11) |
| **[Bracket + បើក Trailing](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | ចូលជាមួយ bracket; trailing stop បើកនៅពេលតម្លៃចំណេញគ្រប់គ្រាន់។ | `python main.py trailing` (12) |
| **[Grid DCA (SL រួម)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | grid នៃការចូលបន្ថែមដើម្បីធ្វើមធ្យម ដែលប្រើ stop-loss រួមតែមួយ។ | `python main.py grid` (13) |
| **[OCO Straddle (breakout ពីរទិស)](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | buy-stop ខាងលើ + sell-stop ខាងក្រោម; មួយដំណើរការ មួយទៀតត្រូវបានលុប (breakout)។ | `python main.py oco` (14) |
| **[Pending Bracket (រង់ចាំបំពេញ)](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | ដាក់ pending order ជាមួយ bracket ស្វ័យប្រវត្តិ រួចរង់ចាំការបំពេញ។ | `python main.py pending` (15) |

---

## 🎛️ Preset (ការកំណត់ជាមុន)

dataclass តូចពីរកំណត់ orchestrator ទាំងអស់ (មើល **[Preset យុទ្ធសាស្ត្រ និងហានិភ័យ](./Presets/Presets.md)**)៖

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`។
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`។

preset និង factory ដែលមានស្រាប់ក៏ភ្ជាប់មកដែរ — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, ទម្រង់ហានិភ័យ (`ScalperEURUSD()`, `SwingEURUSD()`), factory តាម symbol (`strategy_symbols`), ព្រមទាំងហានិភ័យតាម ATR និង session។ ឧទាហរណ៍ `16` (`python main.py presets`) បោះពុម្ពពួកវាទាំងអស់។

---

## 🔌 របៀបប្រើ (Python async/await)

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

## 🧭 ជ្រើស orchestrator មួយណា?

* **ចូលសាមញ្ញជាមួយការការពារ** → [ចូល market ម្តង](./Orchestrators_EN/MarketOneShot.md)
* **ទុកឱ្យ order ចំណេញដំណើរការបន្ត** → [Bracket + បើក Trailing](./Orchestrators_EN/BracketTrailing.md)
* **ធ្វើមធ្យមក្នុងចន្លោះតម្លៃ** → [Grid DCA (SL រួម)](./Orchestrators_EN/GridDCA.md)
* **ជួញដូរ breakout ទាំងពីរទិស** → [OCO Straddle (breakout ពីរទិស)](./Orchestrators_EN/OcoStraddle.md)
* **រង់ចាំនៅតម្លៃមួយជាមួយ bracket** → [Pending Bracket (រង់ចាំបំពេញ)](./Orchestrators_EN/PendingBracket.md)

---

## 📖 ឯកសារពាក់ព័ន្ធ

* [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — ទិដ្ឋភាពទូទៅ](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — ទិដ្ឋភាពទូទៅ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [ការគ្រប់គ្រង gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox (ប្រអប់សាកល្បង)](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*ជួញដូរដោយប្រុងប្រយ័ត្ន សរសេរកូដឱ្យស្អាត — ហើយបិទអ្វីដែលអ្នកបើកជានិច្ច។*
