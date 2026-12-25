# OCO Straddle (breakout နှစ်ဖက်)

> နှစ်ဖက် breakout: ဈေးနှုန်း၏ **အပေါ်တွင် buy-stop + အောက်တွင် sell-stop**။ တစ်ဖက် trigger ဖြစ်သောအခါ အခြားတစ်ဖက်ကို ပယ်ဖျက်သည် (OCO)။

* **မူရင်း:** `Strategy/orchestrator/oco_straddle.py`
* **ခေါ်ဆိုမှု:** `run_oco_straddle(service, strategy, risk, ...)`
* **သရုပ်ပြ:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## လုပ်ဆောင်ပုံ

1. လက်ရှိ ဈေးနှုန်း၏ အပေါ် `offset_pips` တွင် **buy stop** နှင့် အောက် `offset_pips` တွင် **sell stop** ကို
   ထားပြီး တစ်ခုချင်းစီတွင် ကိုယ်ပိုင် bracket ရှိသည်။
2. `timeout_s` အထိ စောင့်သည်။ တစ်ဖက် trigger ဖြစ်သောအခါ **ဆန့်ကျင်ဘက်** pending order ကို ပယ်ဖျက်သည်။
3. `risk_mode` အရ leg တစ်ခုချင်းစီ၏ အရွယ်အစားကို သတ်မှတ်သည် (`"per_leg_full"` = leg တစ်ခုချင်းစီတွင် risk အပြည့်)။
4. `dict` ရလဒ်ကို ပြန်ပေးသည်။

မည်သည့်ဦးတည်ချက်မှမဆို breakout ကို ဖမ်းရန် အသုံးပြုပါ (ဥပမာ သတင်း သို့မဟုတ် consolidation ပတ်ဝန်းကျင်)။

---

## ခေါ်ဆိုမှုပုံစံ

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # stop များအတွက် ဈေးနှုန်း အပေါ်/အောက် အကွာအဝေး
    timeout_s: int = 1200,              # breakout အတွက် စောင့်မည့် အချိန်
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## ဥပမာ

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

> မြန်သော breakout အတွင်း slippage ကြောင့် leg နှစ်ခုစလုံး ခဏ trigger ဖြစ်နိုင်သည် — တစ်ခု fill ဖြစ်သည်နှင့် orchestrator က ရှုံးသောဘက်ကို ပယ်ဖျက်သည်။

---

## 📚 ဆက်လက်ကြည့်ရန်

* [Strategies — အဓိက အကျဉ်းချုပ်](../Strategies.Master.Overview.md)
* [Preset များ](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending order Bracket](./PendingBracket.md)
