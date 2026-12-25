# Market တစ်ကြိမ်ဝင်ခြင်း

> SL/TP bracket အလိုအလျောက်ပါသော market order ကို ဖွင့်သည် — အရိုးရှင်းဆုံး orchestrator။

* **မူရင်း:** `Strategy/orchestrator/market_one_shot.py`
* **ခေါ်ဆိုမှု:** `run_market_one_shot(service, strategy, risk) -> dict`
* **သရုပ်ပြ:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## လုပ်ဆောင်ပုံ

1. `StrategyPreset` (symbol, lots, magic) နှင့် `RiskPreset` (pip ဖြင့် sl/tp) ကို ဖတ်သည်။
2. MT4Sugar မှတစ်ဆင့် **market** order ကို ဖွင့်သည်။
3. bracket ကို တွဲပေးသည် — risk preset ၏ pip များမှ ဆင်းသက်သော stop-loss နှင့် take-profit။
4. ဖွင့်ထားသော order / ရလဒ်ကို ဖော်ပြသည့် `dict` ကို ပြန်ပေးသည်။

ခေါ်ဆိုမှု တစ်ကြိမ်တည်းဖြင့် ကာကွယ်မှုပါသော market entry ကို ရိုးရိုးရှင်းရှင်း လိုအပ်သောအခါ အသုံးပြုပါ။

---

## ခေါ်ဆိုမှုပုံစံ

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `svc` | `MT4Service` | ချိတ်ဆက်ပြီးသော service (သို့မဟုတ် အတွင်းပိုင်းတွင် `service.sugar` ကို အသုံးပြုသည်)။ |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`။ `use_market=True`။ |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — အရွယ်အစား သတ်မှတ်ခြင်းနှင့် bracket။ |

**ပြန်ပေးချက်:** ရလဒ်ပါသော `dict` (ticket နှင့် orchestrator က အစီရင်ခံသော key များ)။

---

## ဥပမာ

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("ရလဒ် key များ:", list(result.keys()))
```

> `StrategyPreset` တွင် `lots` ကို ချန်ထားပါက အရွယ်အစားကို `risk_percent` + `sl_pips` မှ MT4Sugar ၏ `calc_lot_by_risk` ဖြင့် ရယူနိုင်သည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Strategies — အဓိက အကျဉ်းချုပ်](../Strategies.Master.Overview.md)
* [Preset များ](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending order Bracket](./PendingBracket.md)
