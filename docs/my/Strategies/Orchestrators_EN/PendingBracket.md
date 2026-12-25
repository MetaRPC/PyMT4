# Pending order Bracket

> ရွေးချယ်ထားသော ဈေးနှုန်းတွင် SL/TP bracket အလိုအလျောက်ပါသော pending order ကို ထားပြီး fill ဖြစ်သည်အထိ စောင့်သည်။

* **မူရင်း:** `Strategy/orchestrator/pending_bracket.py`
* **ခေါ်ဆိုမှု:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **သရုပ်ပြ:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## လုပ်ဆောင်ပုံ

1. `strategy.entry_price` တွင် **pending** order (limit/stop) ကို risk preset မှ bracket ဖြင့်
   ထားသည်။
2. order fill ဖြစ်ရန် `timeout_s` အထိ စောင့်သည်။
3. `dict` ရလဒ်ကို ပြန်ပေးသည် (fill ဖြစ်ပြီး / pending အဖြစ် ကျန်ရှိ / အချိန်ကုန်)။

"ဈေးနှုန်း သတ်မှတ်ပြီး ဈေးကွက် သင့်ထံ ရောက်လာသည်အထိ စောင့်ရန်" ဝင်ရောက်မှုများအတွက် အသုံးပြုပါ။

---

## ခေါ်ဆိုမှုပုံစံ

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # fill အတွက် စောင့်မည့် အချိန်
) -> dict
```

| ပါရာမီတာ | အမျိုးအစား | ဖော်ပြချက် |
|-----------|------|-------------|
| `svc` | `MT4Service` | ချိတ်ဆက်ပြီးသော service။ |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` သတ်မှတ်ပြီး (pending ဈေးနှုန်း), `lots`, `magic`။ |
| `risk` | `RiskPreset` | bracket အတွက် `sl_pips` / `tp_pips`။ |
| `timeout_s` | `int` | ဤစက္ကန့်အရေအတွက်ပြီးနောက် ပယ်ဖျက်/စောင့်ခြင်း ရပ်သည်။ |

---

## ဥပမာ

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # ဈေးကွက်အောက် ~30 pip တွင် BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("ရလဒ် key များ:", list(result.keys()))
```

> တိုတောင်းသော demo တွင် limit သည် ပုံမှန်အားဖြင့် fill မဖြစ်ပါ — `timeout_s` ကို တိုအောင် ထားပြီး နောက်ပိုင်းတွင် [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) ဖြင့် pending order ကို ရှင်းလင်းပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Strategies — အဓိက အကျဉ်းချုပ်](../Strategies.Master.Overview.md)
* [Preset များ](../Presets/Presets.md)
* [Market တစ်ကြိမ်ဝင်ခြင်း](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
