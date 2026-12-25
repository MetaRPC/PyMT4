# ব্র্যাকেট + ট্রেইলিং অ্যাক্টিভেশন

> SL/TP ব্র্যাকেটসহ এন্ট্রি নিন; ট্রেড যথেষ্ট লাভে না যাওয়া পর্যন্ত **ট্রেইলিং স্টপ চালু হয় না**।

* **সোর্স:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **এন্ট্রি:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **ডেমো:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## এটি কী করে

1. `StrategyPreset` অনুযায়ী ব্র্যাকেটসহ একটি অর্ডার (মার্কেট বা পেন্ডিং) খোলে।
2. পজিশনের লাভ পিপে পোল করে।
3. লাভ `activate_trailing_at_pips`-এ পৌঁছালে, `trailing_distance_pips` দূরত্বে
   একটি ট্রেইলিং স্টপ **চালু** করে (`risk.trailing_pips`-এ ফিরে যায়),
   `trailing_step_pips` ধাপে ট্রেইল করে।
4. একটি `dict` ফলাফল ফেরত দেয়।

খোলা লাভ সুরক্ষিত রাখতে এবং প্রথম পিপ থেকেই ট্রেইল না করে লাভজনক অর্ডার চলতে দিতে এটি ব্যবহার করুন।

---

## সিগনেচার

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" অথবা "sell"
    activate_trailing_at_pips: float = 12.0,        # ট্রেইলিং চালুর আগে প্রয়োজনীয় লাভ
    trailing_distance_pips: float | None = None,    # ট্রেইল দূরত্ব; rp.trailing_pips-এ ফিরে যায়
    trailing_step_pips: float = 1.0,                # ট্রেইল ধাপ
    wait_fill_timeout_s: int = 1200,                # পেন্ডিং-ফিল টাইমআউট
    max_spread_pips: float | None = None,           # ঐচ্ছিক স্প্রেড গার্ড
    poll_interval_s: float = 1.0,                   # লাভ পোল চক্র
) -> dict
```

---

## উদাহরণ

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # +12 পিপ পর ট্রেইলিং শুরু
    trailing_step_pips=1,
)
```

> ট্রেইলিং MT4Sugar-এর [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) ব্যবহার করে; ব্র্যাকেটের SL/TP আসে `RiskPreset` থেকে।

---

## 📚 আরও দেখুন

* [Strategies — প্রধান ওভারভিউ](../Strategies.Master.Overview.md)
* [প্রিসেট](../Presets/Presets.md)
* [মার্কেট ওয়ান-শট](./MarketOneShot.md) · [পেন্ডিং ব্র্যাকেট](./PendingBracket.md)
