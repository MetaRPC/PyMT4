# Pending Bracket (រង់ចាំបំពេញ)

> ដាក់ pending order នៅតម្លៃដែលបានជ្រើស ជាមួយ bracket SL/TP ស្វ័យប្រវត្តិ រួចរង់ចាំឱ្យវាបំពេញ។

* **ប្រភព៖** `Strategy/orchestrator/pending_bracket.py`
* **ចំណុចចូល៖** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **ការសាកល្បង៖** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## អ្វីដែលវាធ្វើ

1. ដាក់ order **pending** (limit/stop) នៅ `strategy.entry_price` ជាមួយ bracket ពី
   risk preset។
2. រង់ចាំរហូតដល់ `timeout_s` ឱ្យ order បំពេញ។
3. ត្រឡប់លទ្ធផល `dict` (បានបំពេញ / នៅ pending / អស់ពេល)។

ប្រើសម្រាប់ការចូលបែប «កំណត់តម្លៃរបស់អ្នក ហើយរង់ចាំទីផ្សារមករកអ្នក»។

---

## ទម្រង់ហៅ

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # រយៈពេលរង់ចាំការបំពេញ
) -> dict
```

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `svc` | `MT4Service` | service ដែលបានភ្ជាប់។ |
| `strategy` | `StrategyPreset` | `use_market=False`, កំណត់ `entry_price` (តម្លៃ pending), `lots`, `magic`។ |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` សម្រាប់ bracket។ |
| `timeout_s` | `int` | លុប / ឈប់រង់ចាំបន្ទាប់ពីចំនួនវិនាទីនេះ។ |

---

## ឧទាហរណ៍

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT ប្រហែល 30 pip ខាងក្រោមទីផ្សារ

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("key លទ្ធផល៖", list(result.keys()))
```

> ក្នុង demo ខ្លី limit ជាទូទៅមិនបំពេញទេ — ប្រើ `timeout_s` ខ្លី ហើយសម្អាត pending order បន្ទាប់មកដោយ [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md)។

---

## 📚 មើលផងដែរ

* [Strategies — ទិដ្ឋភាពទូទៅ](../Strategies.Master.Overview.md)
* [Preset យុទ្ធសាស្ត្រ និងហានិភ័យ](../Presets/Presets.md)
* [ចូល market ម្តង](./MarketOneShot.md) · [OCO Straddle (breakout ពីរទិស)](./OcoStraddle.md)
