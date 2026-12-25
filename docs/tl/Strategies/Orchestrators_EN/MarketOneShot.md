# Market One-Shot

> Magbukas ng market order na may automatic na SL/TP bracket — ang pinakasimpleng orchestrator.

* **Pinagmulan:** `Strategy/orchestrator/market_one_shot.py`
* **Entry:** `run_market_one_shot(service, strategy, risk) -> dict`
* **Demo:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## Ano ang ginagawa nito

1. Binabasa ang `StrategyPreset` (symbol, lots, magic) at `RiskPreset` (sl/tp sa pips).
2. Nagbubukas ng **market** order sa pamamagitan ng MT4Sugar.
3. Naglalagay ng bracket — stop-loss at take-profit na hinango mula sa pips ng risk preset.
4. Nagbabalik ng `dict` na naglalarawan sa nabuksang order / resulta.

Gamitin ito kapag gusto mo lang ng protektadong market entry sa isang tawag.

---

## Lagda

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| Parameter | Uri | Paglalarawan |
|-----------|------|-------------|
| `svc` | `MT4Service` | Nakakonektang service (o `service.sugar` ang ginagamit sa loob). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — sizing at bracket. |

**Ibinabalik:** isang `dict` na may resulta (ticket at ang mga key na iniuulat ng orchestrator).

---

## Halimbawa

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("mga key ng resulta:", list(result.keys()))
```

> Kung tinanggal ang `lots` sa `StrategyPreset`, maaaring manggaling ang sizing mula sa `risk_percent` + `sl_pips` sa pamamagitan ng `calc_lot_by_risk` ng MT4Sugar.

---

## 📚 Tingnan din

* [Strategies — Pangkalahatang-ideya](../Strategies.Master.Overview.md)
* [Mga Preset](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending Bracket](./PendingBracket.md)
