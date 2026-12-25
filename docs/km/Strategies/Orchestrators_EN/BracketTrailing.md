# Bracket + បើក Trailing

> ចូលជាមួយ bracket SL/TP; **trailing stop បើក** តែនៅពេល trade ចំណេញគ្រប់គ្រាន់។

* **ប្រភព៖** `Strategy/orchestrator/bracket_trailing_activation.py`
* **ចំណុចចូល៖** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **ការសាកល្បង៖** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## អ្វីដែលវាធ្វើ

1. បើក order (market ឬ pending តាម `StrategyPreset`) ជាមួយ bracket។
2. ស្ទង់ចំណេញរបស់ position ជា pip។
3. នៅពេលចំណេញដល់ `activate_trailing_at_pips` វា**បើក** trailing stop នៅ
   `trailing_distance_pips` (បើគ្មាន ប្រើ `risk.trailing_pips`) ហើយផ្លាស់តាមជំហាន
   `trailing_step_pips`។
4. ត្រឡប់លទ្ធផល `dict`។

ប្រើដើម្បីការពារចំណេញដែលបើក និងទុកឱ្យ order ចំណេញដំណើរការបន្ត ដោយមិន trailing ពី pip ដំបូង។

---

## ទម្រង់ហៅ

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" ឬ "sell"
    activate_trailing_at_pips: float = 12.0,        # ចំណេញដែលត្រូវការមុន trailing បើក
    trailing_distance_pips: float | None = None,    # ចម្ងាយ trailing; បើគ្មាន ប្រើ rp.trailing_pips
    trailing_step_pips: float = 1.0,                # ជំហាន trailing
    wait_fill_timeout_s: int = 1200,                # ពេលអស់សម្រាប់រង់ចាំ pending បំពេញ
    max_spread_pips: float | None = None,           # ការការពារ spread ជាជម្រើស
    poll_interval_s: float = 1.0,                   # វដ្តស្ទង់ចំណេញ
) -> dict
```

---

## ឧទាហរណ៍

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # ចាប់ផ្តើម trailing បន្ទាប់ពី +12 pip
    trailing_step_pips=1,
)
```

> Trailing ប្រើ [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) របស់ MT4Sugar; SL/TP នៃ bracket មកពី `RiskPreset`។

---

## 📚 មើលផងដែរ

* [Strategies — ទិដ្ឋភាពទូទៅ](../Strategies.Master.Overview.md)
* [Preset យុទ្ធសាស្ត្រ និងហានិភ័យ](../Presets/Presets.md)
* [ចូល market ម្តង](./MarketOneShot.md) · [Pending Bracket (រង់ចាំបំពេញ)](./PendingBracket.md)
