# Market One-Shot

> தானியங்கி SL/TP bracket-உடன் market order-ஐத் திறக்கும் — எளிய orchestrator.

* **மூலம்:** `Strategy/orchestrator/market_one_shot.py`
* **நுழைவு:** `run_market_one_shot(service, strategy, risk) -> dict`
* **Demo:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## இது என்ன செய்கிறது

1. `StrategyPreset` (symbol, lots, magic) மற்றும் `RiskPreset` (pips-இல் sl/tp) ஆகியவற்றைப் படிக்கும்.
2. MT4Sugar வழியாக **market** order-ஐத் திறக்கும்.
3. bracket-ஐ இணைக்கும் — risk preset-இன் pips-இலிருந்து stop-loss மற்றும் take-profit கணக்கிடப்படும்.
4. திறக்கப்பட்ட order / முடிவை விவரிக்கும் `dict`-ஐத் திருப்பி அளிக்கும்.

ஒரே அழைப்பில் பாதுகாக்கப்பட்ட market நுழைவு வேண்டும் என்றால் இதைப் பயன்படுத்துங்கள்.

---

## கையொப்பம்

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| அளவுரு | Type | விளக்கம் |
|-----------|------|-------------|
| `svc` | `MT4Service` | இணைக்கப்பட்ட service (அல்லது உள்ளே `service.sugar` பயன்படுத்தப்படும்). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — அளவீடு மற்றும் bracket. |

**திரும்ப அளிப்பது:** முடிவுடன் ஒரு `dict` (ticket மற்றும் orchestrator அறிக்கை செய்யும் விசைகள்).

---

## எடுத்துக்காட்டு

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("முடிவு விசைகள்:", list(result.keys()))
```

> `StrategyPreset`-இல் `lots` விடப்பட்டால், MT4Sugar-இன் `calc_lot_by_risk` வழியாக `risk_percent` + `sl_pips`-இலிருந்து அளவு வரலாம்.

---

## 📚 மேலும் பார்க்க

* [Strategies — முதன்மை மேலோட்டம்](../Strategies.Master.Overview.md)
* [Presets](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending Bracket](./PendingBracket.md)
