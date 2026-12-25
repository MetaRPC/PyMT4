# গ্রিড DCA (যৌথ SL)

> গড় করার (DCA) এন্ট্রির একটি গ্রিড, যা সবগুলো **একটি যৌথ স্টপ-লস** ভাগ করে নেয়।

* **সোর্স:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **এন্ট্রি:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **ডেমো:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## এটি কী করে

1. `base_price` থেকে (`None` হলে মিড প্রাইস) `side` দিকে,
   `step_pips` ব্যবধানে `steps`টি পেন্ডিং অর্ডারের একটি সিঁড়ি রাখে।
2. লেগ ফিল হলে (অন্তত `arm_when_filled_at_least`), `sl_anchor` অনুযায়ী
   নোঙর করা **একটি যৌথ স্টপ-লস** পরিচালনা করে।
3. গ্রিড জুড়ে ঝুঁকি ভাগ করে (`risk_mode="split_total"`) অথবা প্রতিটি লেগে পূর্ণ ঝুঁকি নেয়
   (`"per_leg_full"`)।
4. একটি `dict` ফলাফল ফেরত দেয়।

একটি নিয়ন্ত্রিত ঝুঁকি সীমার মধ্যে মুভমেন্টে গড় করে এন্ট্রি নিতে এটি ব্যবহার করুন — রেঞ্জ / মিন-রিভার্সনে সবচেয়ে উপযোগী।

---

## সিগনেচার

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> মিড প্রাইস
    arm_when_filled_at_least: int = 1,       # N ফিলের পর যৌথ SL পরিচালনা
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # ভাগ করার সময় মোট ঝুঁকি
    # ... আরও টিউনিং অপশন
) -> dict
```

---

## উদাহরণ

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

> ⚠️ আরও লেগ ফিল হলে গ্রিড এক্সপোজার বাড়ায় — `steps` পরিমিত রাখুন এবং যৌথ SL টাইট রাখুন।

---

## 📚 আরও দেখুন

* [Strategies — প্রধান ওভারভিউ](../Strategies.Master.Overview.md)
* [প্রিসেট](../Presets/Presets.md)
* [OCO স্ট্র্যাডল](./OcoStraddle.md) · [পেন্ডিং ব্র্যাকেট](./PendingBracket.md)
