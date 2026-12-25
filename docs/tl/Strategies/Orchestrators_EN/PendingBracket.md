# Pending Bracket

> Maglagay ng pending order sa napiling presyo na may automatic na SL/TP bracket, pagkatapos ay hintayin itong mapuno.

* **Pinagmulan:** `Strategy/orchestrator/pending_bracket.py`
* **Entry:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **Demo:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## Ano ang ginagawa nito

1. Naglalagay ng **pending** order (limit/stop) sa `strategy.entry_price` na may bracket mula sa
   risk preset.
2. Naghihintay hanggang `timeout_s` para mapuno ang order.
3. Nagbabalik ng resultang `dict` (napuno / pending pa rin / nag-timeout).

Gamitin ito para sa mga entry na "itakda ang presyo at hintayin ang market na lumapit sa iyo".

---

## Lagda

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # gaano katagal maghintay ng fill
) -> dict
```

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `svc` | `MT4Service` | Nakakonektang service. |
| `strategy` | `StrategyPreset` | `use_market=False`, nakatakda ang `entry_price` (ang pending price), `lots`, `magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` para sa bracket. |
| `timeout_s` | `int` | Kanselahin/itigil ang paghihintay pagkatapos ng ganitong dami ng segundo. |

---

## Halimbawa

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT na ~30 pips sa ibaba ng market

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("mga key ng resulta:", list(result.keys()))
```

> Sa maikling demo, karaniwang hindi mapupuno ang limit — gumamit ng maikling `timeout_s` at linisin ang pending order pagkatapos gamit ang [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md).

---

## 📚 Tingnan din

* [Strategies — Pangkalahatang-ideya](../Strategies.Master.Overview.md)
* [Mga Preset](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
