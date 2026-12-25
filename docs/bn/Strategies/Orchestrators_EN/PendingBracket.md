# পেন্ডিং ব্র্যাকেট

> নির্বাচিত দামে স্বয়ংক্রিয় SL/TP ব্র্যাকেটসহ একটি পেন্ডিং অর্ডার রাখুন, তারপর ফিল হওয়ার অপেক্ষা করুন।

* **সোর্স:** `Strategy/orchestrator/pending_bracket.py`
* **এন্ট্রি:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **ডেমো:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## এটি কী করে

1. ঝুঁকি প্রিসেট থেকে ব্র্যাকেটসহ `strategy.entry_price`-এ একটি **পেন্ডিং** অর্ডার (limit/stop)
   রাখে।
2. অর্ডার ফিল হতে সর্বোচ্চ `timeout_s` অপেক্ষা করে।
3. একটি `dict` ফলাফল ফেরত দেয় (ফিল হয়েছে / এখনও পেন্ডিং / টাইমআউট)।

"আপনার দাম সেট করুন এবং বাজার আপনার কাছে আসার অপেক্ষা করুন" ধরনের এন্ট্রির জন্য এটি ব্যবহার করুন।

---

## সিগনেচার

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # ফিলের জন্য কতক্ষণ অপেক্ষা
) -> dict
```

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `svc` | `MT4Service` | সংযুক্ত সার্ভিস। |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` সেট (পেন্ডিং দাম), `lots`, `magic`। |
| `risk` | `RiskPreset` | ব্র্যাকেটের জন্য `sl_pips` / `tp_pips`। |
| `timeout_s` | `int` | এই সেকেন্ডের পর বাতিল / অপেক্ষা বন্ধ। |

---

## উদাহরণ

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # বাজারের প্রায় ৩০ পিপ নিচে একটি BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("ফলাফলের কী:", list(result.keys()))
```

> সংক্ষিপ্ত ডেমোতে limit সাধারণত ফিল হয় না — ছোট `timeout_s` ব্যবহার করুন এবং পরে [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) দিয়ে পেন্ডিং অর্ডার পরিষ্কার করুন।

---

## 📚 আরও দেখুন

* [Strategies — প্রধান ওভারভিউ](../Strategies.Master.Overview.md)
* [প্রিসেট](../Presets/Presets.md)
* [মার্কেট ওয়ান-শট](./MarketOneShot.md) · [OCO স্ট্র্যাডল](./OcoStraddle.md)
