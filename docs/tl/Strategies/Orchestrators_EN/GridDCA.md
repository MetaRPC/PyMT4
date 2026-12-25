# Grid DCA (karaniwang SL)

> Grid ng mga averaging (DCA) entry na lahat ay may **iisang karaniwang stop-loss**.

* **Pinagmulan:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **Entry:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## Ano ang ginagawa nito

1. Naglalagay ng hagdan ng `steps` na pending order, na may pagitan na `step_pips`, mula sa `base_price`
   (mid price kung `None`), sa direksyon ng `side`.
2. Habang napupuno ang mga leg (kahit `arm_when_filled_at_least`), pinamamahalaan nito ang **iisang karaniwang stop-loss**
   na naka-angkla ayon sa `sl_anchor`.
3. Hinahati ang risk sa buong grid (`risk_mode="split_total"`) o buong risk ang bawat leg
   (`"per_leg_full"`).
4. Nagbabalik ng resultang `dict`.

Gamitin ito para mag-average papasok sa isang galaw na may iisa at kontroladong risk envelope — pinakamainam sa mga range / mean-reversion.

---

## Lagda

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> mid price
    arm_when_filled_at_least: int = 1,       # pamahalaan ang karaniwang SL pagkatapos ng N fill
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # kabuuang risk kapag hinahati
    # ... iba pang tuning knob
) -> dict
```

---

## Halimbawa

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

> ⚠️ Tumataas ang exposure ng grid habang mas maraming leg ang napupuno — panatilihing katamtaman ang `steps` at masikip ang karaniwang SL.

---

## 📚 Tingnan din

* [Strategies — Pangkalahatang-ideya](../Strategies.Master.Overview.md)
* [Mga Preset](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending Bracket](./PendingBracket.md)
