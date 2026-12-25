# Bracket + Trailing Activation

> SL/TP bracket-உடன் நுழையுங்கள்; trade போதுமான அளவு லாபத்தில் இருக்கும்போது மட்டுமே **trailing stop இயங்கும்**.

* **மூலம்:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **நுழைவு:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## இது என்ன செய்கிறது

1. `StrategyPreset`-க்கு ஏற்ப order-ஐ (market அல்லது pending) bracket-உடன் திறக்கும்.
2. position-இன் லாபத்தை pips-இல் poll செய்யும்.
3. லாபம் `activate_trailing_at_pips`-ஐ அடையும்போது, `trailing_distance_pips`-இல்
   trailing stop-ஐ **இயக்கும்** (`risk.trailing_pips`-க்குத் திரும்பும்),
   `trailing_step_pips` படிகளில் trailing செய்யும்.
4. `dict` முடிவைத் திருப்பி அளிக்கும்.

திறந்த லாபத்தைப் பாதுகாக்கவும், முதல் pip-இலிருந்தே trailing செய்யாமல் லாப order-களைத் தொடர விடவும் இதைப் பயன்படுத்துங்கள்.

---

## கையொப்பம்

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" அல்லது "sell"
    activate_trailing_at_pips: float = 12.0,        # trailing இயங்கும் முன் தேவையான லாபம்
    trailing_distance_pips: float | None = None,    # trail தூரம்; rp.trailing_pips-க்குத் திரும்பும்
    trailing_step_pips: float = 1.0,                # trail படி
    wait_fill_timeout_s: int = 1200,                # pending-fill timeout
    max_spread_pips: float | None = None,           # விருப்ப spread பாதுகாப்பு
    poll_interval_s: float = 1.0,                   # லாப poll சுழற்சி
) -> dict
```

---

## எடுத்துக்காட்டு

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # +12 pips பிறகு trailing தொடங்கு
    trailing_step_pips=1,
)
```

> Trailing, MT4Sugar-இன் [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md)-ஐப் பயன்படுத்தும்; bracket SL/TP `RiskPreset`-இலிருந்து வரும்.

---

## 📚 மேலும் பார்க்க

* [Strategies — முதன்மை மேலோட்டம்](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [Pending Bracket](./PendingBracket.md)
