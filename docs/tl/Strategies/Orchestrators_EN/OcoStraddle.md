# OCO Straddle (breakout)

> Breakout sa dalawang direksyon: **buy-stop sa itaas + sell-stop sa ibaba** ng presyo; kapag nag-trigger ang isa, kinakansela ang isa (OCO).

* **Pinagmulan:** `Strategy/orchestrator/oco_straddle.py`
* **Entry:** `run_oco_straddle(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## Ano ang ginagawa nito

1. Naglalagay ng **buy stop** na `offset_pips` sa itaas at **sell stop** na `offset_pips` sa ibaba ng
   kasalukuyang presyo, bawat isa ay may sariling bracket.
2. Naghihintay hanggang `timeout_s`. Kapag nag-trigger ang isang panig, **kinakansela nito ang kabaligtarang** pending order.
3. Sinusukat ang bawat leg ayon sa `risk_mode` (`"per_leg_full"` = buong risk sa bawat leg).
4. Nagbabalik ng resultang `dict`.

Gamitin ito para hulihin ang breakout sa alinmang direksyon (hal. sa paligid ng news o consolidation).

---

## Lagda

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # distansya sa itaas/ibaba ng presyo para sa mga stop
    timeout_s: int = 1200,              # gaano katagal maghintay ng breakout
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## Halimbawa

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

> Maaaring pansamantalang i-trigger ng slippage sa mabilis na breakout ang parehong leg — kinakansela ng orchestrator ang natalo sa sandaling mapuno ang isa.

---

## 📚 Tingnan din

* [Strategies — Pangkalahatang-ideya](../Strategies.Master.Overview.md)
* [Mga Preset](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending Bracket](./PendingBracket.md)
