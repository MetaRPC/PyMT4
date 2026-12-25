# Grid DCA (SL រួម)

> grid នៃការចូលធ្វើមធ្យម (DCA) ដែលទាំងអស់ប្រើ **stop-loss រួមតែមួយ**។

* **ប្រភព៖** `Strategy/orchestrator/grid_dca_common_sl.py`
* **ចំណុចចូល៖** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **ការសាកល្បង៖** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## អ្វីដែលវាធ្វើ

1. ដាក់ជណ្តើរ pending order ចំនួន `steps` ឃ្លាតគ្នា `step_pips` ពី `base_price`
   (តម្លៃកណ្តាល បើ `None`) តាមទិស `side`។
2. នៅពេល leg បំពេញ (យ៉ាងហោចណាស់ `arm_when_filled_at_least`) វាគ្រប់គ្រង **stop-loss រួមមួយ**
   ដែលភ្ជាប់តាម `sl_anchor`។
3. ចែកហានិភ័យលើ grid (`risk_mode="split_total"`) ឬឱ្យ leg នីមួយៗហានិភ័យពេញ
   (`"per_leg_full"`)។
4. ត្រឡប់លទ្ធផល `dict`។

ប្រើដើម្បីធ្វើមធ្យមចូលក្នុងចលនា ជាមួយស្រោមហានិភ័យតែមួយដែលគ្រប់គ្រងបាន — ល្អបំផុតក្នុងចន្លោះតម្លៃ / mean-reversion។

---

## ទម្រង់ហៅ

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> តម្លៃកណ្តាល
    arm_when_filled_at_least: int = 1,       # គ្រប់គ្រង SL រួម បន្ទាប់ពីបំពេញ N
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # ហានិភ័យសរុបពេលចែក
    # ... ប៉ារ៉ាម៉ែត្រកែបន្ថែម
) -> dict
```

---

## ឧទាហរណ៍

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

> ⚠️ Grid បង្កើនការប៉ះពាល់នៅពេល leg បំពេញកាន់តែច្រើន — រក្សា `steps` ឱ្យតូច និង SL រួមឱ្យតឹង។

---

## 📚 មើលផងដែរ

* [Strategies — ទិដ្ឋភាពទូទៅ](../Strategies.Master.Overview.md)
* [Preset យុទ្ធសាស្ត្រ និងហានិភ័យ](../Presets/Presets.md)
* [OCO Straddle (breakout ពីរទិស)](./OcoStraddle.md) · [Pending Bracket (រង់ចាំបំពេញ)](./PendingBracket.md)
