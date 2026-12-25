# মার্কেট ওয়ান-শট

> স্বয়ংক্রিয় SL/TP ব্র্যাকেটসহ একটি মার্কেট অর্ডার খুলুন — সবচেয়ে সহজ অর্কেস্ট্রেটর।

* **সোর্স:** `Strategy/orchestrator/market_one_shot.py`
* **এন্ট্রি:** `run_market_one_shot(service, strategy, risk) -> dict`
* **ডেমো:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## এটি কী করে

1. `StrategyPreset` (সিম্বল, লট, magic) এবং `RiskPreset` (পিপে sl/tp) পড়ে।
2. MT4Sugar দিয়ে একটি **মার্কেট** অর্ডার খোলে।
3. একটি ব্র্যাকেট যোগ করে — ঝুঁকি প্রিসেটের পিপ থেকে স্টপ-লস ও টেক-প্রফিট নির্ধারিত হয়।
4. খোলা অর্ডার / ফলাফল বর্ণনা করা একটি `dict` ফেরত দেয়।

এক কলে সুরক্ষিত মার্কেট এন্ট্রি চাইলে এটি ব্যবহার করুন।

---

## সিগনেচার

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `svc` | `MT4Service` | একটি সংযুক্ত সার্ভিস (অথবা ভিতরে `service.sugar` ব্যবহৃত হয়)। |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`। `use_market=True`। |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — সাইজিং ও ব্র্যাকেট। |

**রিটার্ন:** ফলাফলসহ একটি `dict` (টিকেট এবং অর্কেস্ট্রেটর যে কীগুলো রিপোর্ট করে)।

---

## উদাহরণ

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("ফলাফলের কী:", list(result.keys()))
```

> `StrategyPreset`-এ `lots` বাদ দিলে, MT4Sugar-এর `calc_lot_by_risk` দিয়ে `risk_percent` + `sl_pips` থেকে সাইজ আসতে পারে।

---

## 📚 আরও দেখুন

* [Strategies — প্রধান ওভারভিউ](../Strategies.Master.Overview.md)
* [প্রিসেট](../Presets/Presets.md)
* [ব্র্যাকেট + ট্রেইলিং](./BracketTrailing.md) · [পেন্ডিং ব্র্যাকেট](./PendingBracket.md)
