# OCO Straddle (breakout)

> இருதிசை breakout: விலைக்கு **மேலே buy-stop + கீழே sell-stop**; ஒன்று தூண்டப்படும்போது, மற்றொன்று ரத்து செய்யப்படும் (OCO).

* **மூலம்:** `Strategy/orchestrator/oco_straddle.py`
* **நுழைவு:** `run_oco_straddle(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## இது என்ன செய்கிறது

1. தற்போதைய விலைக்கு மேலே `offset_pips` தூரத்தில் **buy stop** மற்றும் கீழே `offset_pips`
   தூரத்தில் **sell stop** வைக்கும்; ஒவ்வொன்றுக்கும் தனி bracket உண்டு.
2. `timeout_s` வரை காத்திருக்கும். ஒரு பக்கம் தூண்டப்படும்போது, **எதிர்** pending order-ஐ ரத்து செய்யும்.
3. `risk_mode`-க்கு ஏற்ப ஒவ்வொரு leg-ஐயும் அளவிடும் (`"per_leg_full"` = ஒவ்வொரு leg-இலும் முழு risk).
4. `dict` முடிவைத் திருப்பி அளிக்கும்.

எந்தத் திசையிலும் breakout-ஐப் பிடிக்க இதைப் பயன்படுத்துங்கள் (எ.கா. செய்திகள் அல்லது விலை ஒருங்கிணைப்பின் போது).

---

## கையொப்பம்

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # stop-களுக்கான விலைக்கு மேலே/கீழே தூரம்
    timeout_s: int = 1200,              # breakout-க்காக எவ்வளவு நேரம் காத்திருப்பது
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## எடுத்துக்காட்டு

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

> வேகமான breakout-களில் slippage இரு leg-களையும் சிறிது நேரம் தூண்டலாம் — ஒன்று fill ஆனதும் orchestrator தோற்றவரை ரத்து செய்யும்.

---

## 📚 மேலும் பார்க்க

* [Strategies — முதன்மை மேலோட்டம்](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending Bracket](./PendingBracket.md)
