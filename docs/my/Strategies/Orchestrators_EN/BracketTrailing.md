# Bracket + Trailing ဖွင့်ခြင်း

> SL/TP bracket ဖြင့် ဝင်သည်။ trade သည် အမြတ်ရရှိမှု လုံလောက်မှသာ **trailing stop ဖွင့်သည်**။

* **မူရင်း:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **ခေါ်ဆိုမှု:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **သရုပ်ပြ:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## လုပ်ဆောင်ပုံ

1. `StrategyPreset` အရ order (market သို့မဟုတ် pending) ကို bracket ဖြင့် ဖွင့်သည်။
2. position ၏ pip အမြတ်ကို poll လုပ်သည်။
3. အမြတ်သည် `activate_trailing_at_pips` သို့ ရောက်သောအခါ `trailing_distance_pips` တွင် trailing stop ကို **ဖွင့်သည်**
   (`risk.trailing_pips` သို့ ပြန်ကျနိုင်သည်)၊ `trailing_step_pips` အဆင့်များဖြင့် trail လုပ်သည်။
4. `dict` ရလဒ်ကို ပြန်ပေးသည်။

ဖွင့်ထားသော အမြတ်ကို ကာကွယ်ပြီး ပထမ pip မှ စ၍ trail မလုပ်ဘဲ အမြတ်ရသူများကို ဆက်လက်ထားရှိရန် အသုံးပြုပါ။

---

## ခေါ်ဆိုမှုပုံစံ

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" သို့မဟုတ် "sell"
    activate_trailing_at_pips: float = 12.0,        # trailing မဖွင့်မီ လိုအပ်သော အမြတ်
    trailing_distance_pips: float | None = None,    # trail အကွာအဝေး; rp.trailing_pips သို့ ပြန်ကျသည်
    trailing_step_pips: float = 1.0,                # trail အဆင့်
    wait_fill_timeout_s: int = 1200,                # pending-fill timeout
    max_spread_pips: float | None = None,           # ရွေးချယ်နိုင်သော spread ကာကွယ်မှု
    poll_interval_s: float = 1.0,                   # အမြတ် poll စက်ဝန်း
) -> dict
```

---

## ဥပမာ

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # +12 pip ပြီးနောက် trailing စတင်
    trailing_step_pips=1,
)
```

> Trailing သည် MT4Sugar ၏ [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) ကို အသုံးပြုသည်။ bracket SL/TP များသည် `RiskPreset` မှ လာသည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Strategies — အဓိက အကျဉ်းချုပ်](../Strategies.Master.Overview.md)
* [Preset များ](../Presets/Presets.md)
* [Market တစ်ကြိမ်ဝင်ခြင်း](./MarketOneShot.md) · [Pending order Bracket](./PendingBracket.md)
