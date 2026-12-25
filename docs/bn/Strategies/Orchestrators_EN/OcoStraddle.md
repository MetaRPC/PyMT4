# OCO স্ট্র্যাডল (ব্রেকআউট)

> দ্বিমুখী ব্রেকআউট: দামের **উপরে buy-stop + নিচে sell-stop**; একটি ট্রিগার হলে অন্যটি বাতিল হয় (OCO)।

* **সোর্স:** `Strategy/orchestrator/oco_straddle.py`
* **এন্ট্রি:** `run_oco_straddle(service, strategy, risk, ...)`
* **ডেমো:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## এটি কী করে

1. বর্তমান দামের `offset_pips` উপরে একটি **buy stop** এবং `offset_pips` নিচে একটি
   **sell stop** রাখে; প্রতিটির নিজস্ব ব্র্যাকেট থাকে।
2. সর্বোচ্চ `timeout_s` অপেক্ষা করে। এক পাশ ট্রিগার হলে **বিপরীত** পেন্ডিং অর্ডার বাতিল করে।
3. `risk_mode` অনুযায়ী প্রতিটি লেগের সাইজ নির্ধারণ করে (`"per_leg_full"` = প্রতিটি লেগে পূর্ণ ঝুঁকি)।
4. একটি `dict` ফলাফল ফেরত দেয়।

যেকোনো দিকের ব্রেকআউট ধরতে এটি ব্যবহার করুন (যেমন নিউজ বা কনসলিডেশনের চারপাশে)।

---

## সিগনেচার

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # স্টপের জন্য দামের উপরে/নিচে দূরত্ব
    timeout_s: int = 1200,              # ব্রেকআউটের জন্য কতক্ষণ অপেক্ষা
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## উদাহরণ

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

> দ্রুত ব্রেকআউটে স্লিপেজ অল্প সময়ের জন্য দুই লেগই ট্রিগার করতে পারে — একটি ফিল হলেই অর্কেস্ট্রেটর হারা পক্ষ বাতিল করে।

---

## 📚 আরও দেখুন

* [Strategies — প্রধান ওভারভিউ](../Strategies.Master.Overview.md)
* [প্রিসেট](../Presets/Presets.md)
* [গ্রিড DCA](./GridDCA.md) · [পেন্ডিং ব্র্যাকেট](./PendingBracket.md)
