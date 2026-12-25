# ចូល market ម្តង

> បើក market order ជាមួយ bracket SL/TP ស្វ័យប្រវត្តិ — orchestrator សាមញ្ញបំផុត។

* **ប្រភព៖** `Strategy/orchestrator/market_one_shot.py`
* **ចំណុចចូល៖** `run_market_one_shot(service, strategy, risk) -> dict`
* **ការសាកល្បង៖** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## អ្វីដែលវាធ្វើ

1. អាន `StrategyPreset` (symbol, lots, magic) និង `RiskPreset` (sl/tp ជា pip)។
2. បើក order **market** តាម MT4Sugar។
3. ភ្ជាប់ bracket — stop-loss និង take-profit គណនាពី pip ក្នុង risk preset។
4. ត្រឡប់ `dict` ដែលពិពណ៌នា order ដែលបានបើក / លទ្ធផល។

ប្រើនៅពេលអ្នកគ្រាន់តែចង់បានការចូល market ដែលមានការការពារ ក្នុងការហៅម្តង។

---

## ទម្រង់ហៅ

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `svc` | `MT4Service` | service ដែលបានភ្ជាប់ (ឬប្រើ `service.sugar` ខាងក្នុង)។ |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`។ `use_market=True`។ |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — ទំហំ និង bracket។ |

**ត្រឡប់៖** `dict` ជាមួយលទ្ធផល (ticket និង key ដែល orchestrator រាយការណ៍)។

---

## ឧទាហរណ៍

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("key លទ្ធផល៖", list(result.keys()))
```

> បើ `lots` ត្រូវបានលុបចោលក្នុង `StrategyPreset` ទំហំអាចមកពី `risk_percent` + `sl_pips` តាម `calc_lot_by_risk` របស់ MT4Sugar។

---

## 📚 មើលផងដែរ

* [Strategies — ទិដ្ឋភាពទូទៅ](../Strategies.Master.Overview.md)
* [Preset យុទ្ធសាស្ត្រ និងហានិភ័យ](../Presets/Presets.md)
* [Bracket + បើក Trailing](./BracketTrailing.md) · [Pending Bracket (រង់ចាំបំពេញ)](./PendingBracket.md)
