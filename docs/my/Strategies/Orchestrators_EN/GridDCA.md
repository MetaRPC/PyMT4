# Grid DCA (SL တူညီ)

> averaging (DCA) entry များ၏ grid ဖြစ်ပြီး အားလုံးသည် **stop-loss တစ်ခုတည်း** ကို မျှသုံးသည်။

* **မူရင်း:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **ခေါ်ဆိုမှု:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **သရုပ်ပြ:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## လုပ်ဆောင်ပုံ

1. `base_price` မှ (`None` ဖြစ်ပါက mid price) `side` ဦးတည်ချက်သို့ `step_pips` ခြား၍
   `steps` pending order များ၏ လှေကားကို ထားသည်။
2. leg များ fill ဖြစ်လာသည်နှင့် (အနည်းဆုံး `arm_when_filled_at_least`) `sl_anchor` အရ
   ချိတ်ထားသော **stop-loss တစ်ခုတည်း** ကို စီမံသည်။
3. grid တစ်လျှောက် risk ကို ခွဲဝေသည် (`risk_mode="split_total"`) သို့မဟုတ် leg တစ်ခုချင်းစီတွင် risk အပြည့် ယူသည်
   (`"per_leg_full"`)။
4. `dict` ရလဒ်ကို ပြန်ပေးသည်။

ထိန်းချုပ်ထားသော risk အကာအကွယ် တစ်ခုတည်းဖြင့် ရွေ့လျားမှုအတွင်း ပျမ်းမျှဝင်ရန် အသုံးပြုပါ — range / mean-reversion တွင် အကောင်းဆုံး။

---

## ခေါ်ဆိုမှုပုံစံ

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
    arm_when_filled_at_least: int = 1,       # fill N ခုပြီးနောက် SL တူညီကို စီမံ
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # ခွဲဝေသောအခါ စုစုပေါင်း risk
    # ... နောက်ထပ် ချိန်ညှိရန် ခလုတ်များ
) -> dict
```

---

## ဥပမာ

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

> ⚠️ Grid များသည် leg ပိုများများ fill ဖြစ်လာသည်နှင့် exposure တိုးလာသည် — `steps` ကို အနည်းငယ်သာ ထားပြီး SL တူညီကို ကျဉ်းအောင် ထားပါ။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Strategies — အဓိက အကျဉ်းချုပ်](../Strategies.Master.Overview.md)
* [Preset များ](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending order Bracket](./PendingBracket.md)
