# Bracket + Pag-activate ng Trailing

> Pumasok na may SL/TP bracket; **bubukas ang trailing stop** kapag sapat na ang layo ng trade sa kita.

* **Pinagmulan:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **Entry:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## Ano ang ginagawa nito

1. Nagbubukas ng order (market o pending ayon sa `StrategyPreset`) na may bracket.
2. Sinusuri ang kita ng position sa pips.
3. Kapag umabot ang kita sa `activate_trailing_at_pips`, **ina-activate** nito ang trailing stop sa
   `trailing_distance_pips` (babalik sa `risk.trailing_pips` kung wala), na sinusundan sa
   mga hakbang na `trailing_step_pips`.
4. Nagbabalik ng resultang `dict`.

Gamitin ito para protektahan ang bukas na kita at hayaan tumakbo ang mga panalo nang hindi nagta-trail mula sa unang pip.

---

## Lagda

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" o "sell"
    activate_trailing_at_pips: float = 12.0,        # kitang kailangan bago bumukas ang trailing
    trailing_distance_pips: float | None = None,    # distansya ng trail; babalik sa rp.trailing_pips
    trailing_step_pips: float = 1.0,                # hakbang ng trail
    wait_fill_timeout_s: int = 1200,                # timeout ng pending fill
    max_spread_pips: float | None = None,           # opsyonal na spread guard
    poll_interval_s: float = 1.0,                   # cycle ng pagsusuri ng kita
) -> dict
```

---

## Halimbawa

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # simulan ang trailing pagkatapos ng +12 pips
    trailing_step_pips=1,
)
```

> Ginagamit ng trailing ang [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) ng MT4Sugar; ang SL/TP ng bracket ay galing sa `RiskPreset`.

---

## 📚 Tingnan din

* [Strategies — Pangkalahatang-ideya](../Strategies.Master.Overview.md)
* [Mga Preset](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [Pending Bracket](./PendingBracket.md)
