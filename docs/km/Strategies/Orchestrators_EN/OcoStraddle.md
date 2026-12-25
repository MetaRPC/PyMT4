# OCO Straddle (breakout ពីរទិស)

> breakout ពីរទិស៖ **buy-stop ខាងលើ + sell-stop ខាងក្រោម** តម្លៃ; នៅពេលមួយដំណើរការ មួយទៀតត្រូវបានលុប (OCO)។

* **ប្រភព៖** `Strategy/orchestrator/oco_straddle.py`
* **ចំណុចចូល៖** `run_oco_straddle(service, strategy, risk, ...)`
* **ការសាកល្បង៖** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## អ្វីដែលវាធ្វើ

1. ដាក់ **buy stop** ខាងលើ `offset_pips` និង **sell stop** ខាងក្រោម `offset_pips` ពី
   តម្លៃបច្ចុប្បន្ន នីមួយៗមាន bracket ផ្ទាល់ខ្លួន។
2. រង់ចាំរហូតដល់ `timeout_s`។ នៅពេលម្ខាងដំណើរការ វា**លុប pending order ម្ខាងទៀត**។
3. គណនាទំហំ leg នីមួយៗតាម `risk_mode` (`"per_leg_full"` = ហានិភ័យពេញលើ leg នីមួយៗ)។
4. ត្រឡប់លទ្ធផល `dict`។

ប្រើដើម្បីចាប់ breakout ទិសណាមួយ (ឧ. ជុំវិញព័ត៌មាន ឬការប្រមូលផ្តុំតម្លៃ)។

---

## ទម្រង់ហៅ

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # ចម្ងាយខាងលើ/ខាងក្រោមតម្លៃសម្រាប់ stop
    timeout_s: int = 1200,              # រយៈពេលរង់ចាំ breakout
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## ឧទាហរណ៍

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

> Slippage ពេល breakout លឿនអាចធ្វើឱ្យ leg ទាំងពីរដំណើរការបណ្តោះអាសន្ន — orchestrator លុបម្ខាងដែលចាញ់ភ្លាមៗនៅពេលម្ខាងបំពេញ។

---

## 📚 មើលផងដែរ

* [Strategies — ទិដ្ឋភាពទូទៅ](../Strategies.Master.Overview.md)
* [Preset យុទ្ធសាស្ត្រ និងហានិភ័យ](../Presets/Presets.md)
* [Grid DCA (SL រួម)](./GridDCA.md) · [Pending Bracket (រង់ចាំបំពេញ)](./PendingBracket.md)
