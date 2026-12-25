# Pending Bracket

> தேர்ந்தெடுத்த விலையில் தானியங்கி SL/TP bracket-உடன் pending order வைத்து, அது fill ஆகும் வரை காத்திருங்கள்.

* **மூலம்:** `Strategy/orchestrator/pending_bracket.py`
* **நுழைவு:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **Demo:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## இது என்ன செய்கிறது

1. risk preset-இலிருந்து bracket-உடன் `strategy.entry_price`-இல் **pending** order (limit/stop)
   வைக்கும்.
2. order fill ஆக `timeout_s` வரை காத்திருக்கும்.
3. `dict` முடிவைத் திருப்பி அளிக்கும் (filled / இன்னும் pending / timed out).

"உங்கள் விலையை அமைத்து, சந்தை உங்களிடம் வரும் வரை காத்திருங்கள்" நுழைவுகளுக்கு இதைப் பயன்படுத்துங்கள்.

---

## கையொப்பம்

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # fill-க்காக எவ்வளவு நேரம் காத்திருப்பது
) -> dict
```

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `svc` | `MT4Service` | இணைக்கப்பட்ட service. |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` அமைக்கப்பட்டது (pending விலை), `lots`, `magic`. |
| `risk` | `RiskPreset` | bracket-க்கான `sl_pips` / `tp_pips`. |
| `timeout_s` | `int` | இந்த வினாடிகளுக்குப் பிறகு ரத்து / காத்திருப்பதை நிறுத்து. |

---

## எடுத்துக்காட்டு

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # சந்தைக்குக் கீழே சுமார் 30 pips BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("முடிவு விசைகள்:", list(result.keys()))
```

> குறுகிய demo-வில் limit பொதுவாக fill ஆகாது — குறுகிய `timeout_s` பயன்படுத்தி, பின்னர் [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) மூலம் pending order-ஐச் சுத்தம் செய்யுங்கள்.

---

## 📚 மேலும் பார்க்க

* [Strategies — முதன்மை மேலோட்டம்](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
