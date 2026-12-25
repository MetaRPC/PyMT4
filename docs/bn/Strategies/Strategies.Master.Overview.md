# Strategies — প্রধান ওভারভিউ

> দ্রুত পরিচিতির জন্য এক পাতা: PyMT4-এর সঙ্গে আসা তৈরি **অর্কেস্ট্রেটর** ও **প্রিসেট**, কোনটি বেছে নেবেন, এবং প্রতিটি স্পেকের লিংক।

---

## ⚠️ শুধু শিক্ষা ও প্রদর্শনের জন্য

এখানকার অর্কেস্ট্রেটর ও প্রিসেটগুলো **প্রদর্শনী উদাহরণ** — নিজের স্ট্র্যাটেজি তৈরির টেমপ্লেট; এগুলো প্রোডাকশন ট্রেডিং সিস্টেম নয়।

- সরলীকৃত লজিক; পোর্টফোলিও-স্তরের ঝুঁকি নিয়ন্ত্রণ নেই; অর্থনৈতিক ক্যালেন্ডার ইন্টিগ্রেশন নেই।
- **শুধু ডেমো অ্যাকাউন্ট।** কোড পড়ুন, ডেমোতে পরীক্ষা করুন, লাইভ বিবেচনার আগে নিজের ঝুঁকি ব্যবস্থাপনা যোগ করুন।
- ট্রেডিংয়ে উল্লেখযোগ্য ক্ষতির ঝুঁকি আছে; আপনার সিদ্ধান্তের দায় আপনার।

এগুলো রিপোতে `Strategy/orchestrator/` ও `Strategy/presets/`-এর অধীনে থাকে, এবং [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) দিয়ে চালানো হয়। নম্বরযুক্ত উদাহরণ `11`–`16` এগুলো চালায়।

---

## 🚦 অর্কেস্ট্রেটর

প্রতিটি অর্কেস্ট্রেটর একটি `async def run_*(service, strategy, risk, ...)` কোরুটিন, যা
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (কী/কোথায় এন্ট্রি) এবং
[`RiskPreset`](./Presets/Presets.md#riskpreset) (কত ঝুঁকি নিতে / কীভাবে সুরক্ষা) নেয়, এবং একটি
`dict` ফলাফল ফেরত দেয়।

| অর্কেস্ট্রেটর | এন্ট্রি | এটি কী করে | ডেমো |
|--------------|-------|--------------|------|
| **[মার্কেট ওয়ান-শট](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | স্বয়ংক্রিয় SL/TP ব্র্যাকেটসহ একটি মার্কেট অর্ডার খোলে। | `python main.py market` (11) |
| **[ব্র্যাকেট + ট্রেইলিং](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | ব্র্যাকেটসহ এন্ট্রি; দাম যথেষ্ট লাভে গেলে ট্রেইলিং স্টপ চালু হয়। | `python main.py trailing` (12) |
| **[গ্রিড DCA (যৌথ SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | একটি যৌথ স্টপ-লস ভাগ করে নেওয়া গড় এন্ট্রির গ্রিড। | `python main.py grid` (13) |
| **[OCO স্ট্র্যাডল](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | উপরে buy-stop + নিচে sell-stop; একটি ট্রিগার হলে অন্যটি বাতিল হয় (ব্রেকআউট)। | `python main.py oco` (14) |
| **[পেন্ডিং ব্র্যাকেট](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | স্বয়ংক্রিয় ব্র্যাকেটসহ পেন্ডিং অর্ডার রাখে, ফিলের অপেক্ষা করে। | `python main.py pending` (15) |

---

## 🎛️ প্রিসেট

দুটি ছোট dataclass প্রতিটি অর্কেস্ট্রেটর কনফিগার করে (দেখুন **[প্রিসেট](./Presets/Presets.md)**):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment`।
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips`।

তৈরি প্রিসেট ও ফ্যাক্টরিও আসে — `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, ঝুঁকি প্রোফাইল (`ScalperEURUSD()`, `SwingEURUSD()`), প্রতি-সিম্বল ফ্যাক্টরি (`strategy_symbols`), এবং ATR ও সেশন-ভিত্তিক ঝুঁকি। উদাহরণ `16` (`python main.py presets`) সবগুলো প্রিন্ট করে।

---

## 🔌 ব্যবহারের ধরন (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 কোন অর্কেস্ট্রেটর?

* **সুরক্ষাসহ সহজ এন্ট্রি** → [মার্কেট ওয়ান-শট](./Orchestrators_EN/MarketOneShot.md)
* **লাভজনক অর্ডার চলতে দিন** → [ব্র্যাকেট + ট্রেইলিং](./Orchestrators_EN/BracketTrailing.md)
* **একটি রেঞ্জে গড় করে এন্ট্রি** → [গ্রিড DCA](./Orchestrators_EN/GridDCA.md)
* **যেকোনো দিকে ব্রেকআউট ট্রেড** → [OCO স্ট্র্যাডল](./Orchestrators_EN/OcoStraddle.md)
* **ব্র্যাকেটসহ একটি দামে অপেক্ষা** → [পেন্ডিং ব্র্যাকেট](./Orchestrators_EN/PendingBracket.md)

---

## 📖 সম্পর্কিত ডকুমেন্টেশন

* [MT4Account — প্রধান ওভারভিউ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — ওভারভিউ](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — প্রধান ওভারভিউ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC স্ট্রিম ব্যবস্থাপনা](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode স্যান্ডবক্স](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*নিরাপদে ট্রেড করুন, পরিষ্কার কোড লিখুন — এবং যা খোলেন তা সবসময় বন্ধ করুন।*
