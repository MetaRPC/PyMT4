# Grid DCA (பொதுவான SL)

> அனைத்தும் **ஒரே பொதுவான stop-loss**-ஐப் பகிரும் சராசரி (DCA) நுழைவுகளின் grid.

* **மூலம்:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **நுழைவு:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## இது என்ன செய்கிறது

1. `base_price`-இலிருந்து (`None` என்றால் mid price) `side` திசையில்,
   `step_pips` இடைவெளியில் `steps` pending order-களின் ஏணியை வைக்கும்.
2. leg-கள் fill ஆகும்போது (குறைந்தது `arm_when_filled_at_least`), `sl_anchor`-க்கு ஏற்ப
   நிலைநிறுத்தப்பட்ட **ஒரே பொதுவான stop-loss**-ஐ நிர்வகிக்கும்.
3. grid முழுவதும் risk-ஐப் பிரிக்கும் (`risk_mode="split_total"`) அல்லது ஒவ்வொரு leg-ஐயும் முழுமையாக risk செய்யும்
   (`"per_leg_full"`).
4. `dict` முடிவைத் திருப்பி அளிக்கும்.

ஒரே கட்டுப்படுத்தப்பட்ட risk உறையுடன் ஒரு நகர்வில் சராசரிப்படுத்த இதைப் பயன்படுத்துங்கள் — வரம்புகள் / mean-reversion-இல் சிறந்தது.

---

## கையொப்பம்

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
    arm_when_filled_at_least: int = 1,       # N fill-களுக்குப் பிறகு பொதுவான SL-ஐ நிர்வகி
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # பிரிக்கும்போது மொத்த risk
    # ... மேலும் சரிசெய்தல் அமைப்புகள்
) -> dict
```

---

## எடுத்துக்காட்டு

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

> ⚠️ அதிக leg-கள் fill ஆகும்போது grid-கள் exposure-ஐ அதிகரிக்கும் — `steps`-ஐ மிதமாகவும் பொதுவான SL-ஐ இறுக்கமாகவும் வைத்திருங்கள்.

---

## 📚 மேலும் பார்க்க

* [Strategies — முதன்மை மேலோட்டம்](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending Bracket](./PendingBracket.md)
