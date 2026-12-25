# ট্রেড পরিসংখ্যান

> এক কলে সমষ্টিগত ট্রেড পরিসংখ্যান — প্রফিট ফ্যাক্টর, জয়/পরাজয়, ড্রডাউন, এক্সপেক্টেন্সি এবং প্রতি-মার্কেট বিভাজন।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.trade_stats(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload:** `StatsData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** আপনার ট্রেডিং পারফরম্যান্সের সারাংশ: প্রধান অনুপাত, ড্রডাউন, এবং প্রতি মার্কেটের বিভাজন।
* **কেন দরকার।** ড্যাশবোর্ড বা সাপ্তাহিক পর্যালোচনার যে সংখ্যাগুলো লাগে — কাঁচা ইতিহাস থেকে নিজে হিসাব না করেই।
* **কখন ব্যবহার করবেন।** রিপোর্টিং, পর্যায়ক্রমিক পারফরম্যান্স যাচাই, "আমি কেমন করছি?" স্ক্রিন।

---

## 🎯 উদ্দেশ্য

* প্রফিট ফ্যাক্টর, এক্সপেক্টেন্সি, শার্প রেশিও, GHPR, Z-score
* জয়/পরাজয়ের সংখ্যা ও শতাংশ
* ব্যালেন্স ও ইকুইটি ড্রডাউন (পরম ও আপেক্ষিক)
* প্রতি-মার্কেট বিভাজন (ট্রেড, লট, মুনাফা, জয়ের হার)
* অ্যাকাউন্ট মোট: জমা, উত্তোলন, বৃদ্ধি %

---

## মেথড সিগনেচার

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request মেসেজ:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ISO-8601 শুরু; খালি = পুরো ইতিহাস
  string from_utc = 2;   // UTC-তে ISO-8601 শুরু
}
```

**Payload মেসেজ (শীর্ষ স্তর):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // খোলা/দিন/সপ্তাহ/মাস/মোট মুনাফা
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // শতাংশ
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // শতাংশ
  repeated MarketTradeCountData markets = 6; // প্রতি-সিম্বল বিভাজন
  ProfitabilityData profitability = 7;       // জয়/পরাজয়ের সংখ্যা ও শতাংশ
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // পিপ ও ডলার
  double ghpr = 25;                          // জ্যামিতিক হোল্ডিং-পিরিয়ড রিটার্ন
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `from_time` | datetime, ঐচ্ছিক | উইন্ডোর শুরু; ISO-8601 স্ট্রিংয়ে সিরিয়ালাইজ হয়। পুরো ইতিহাসের জন্য বাদ দিন। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `StatsData`

প্রধান **স্কেলার**:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `profit_factor` | `float` | মোট মুনাফা ÷ মোট ক্ষতি (> 1 মানে লাভজনক) |
| `expectancy` | `ExpectancyData` | প্রতি ট্রেডের প্রত্যাশিত ফল (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | ঝুঁকি-সমন্বিত রিটার্ন |
| `ghpr` | `float` | জ্যামিতিক হোল্ডিং-পিরিয়ড রিটার্ন |
| `standard_deviation` | `float` | ট্রেড ফলাফলের স্ট্যান্ডার্ড ডেভিয়েশন |
| `pips` / `lots` / `comissions` | `float` | মোট পিপ, ট্রেড করা লট, কমিশন |
| `trades` | `int` | মোট ট্রেড সংখ্যা |
| `growth_percent` | `float` | অ্যাকাউন্ট বৃদ্ধি, % |
| `deposits` / `withdrawals` | `float` | জমার মুদ্রায় মোট |
| `max_balance_drawdown_raw` | `float` | সবচেয়ে খারাপ ব্যালেন্স ড্রডাউন (টাকা) |
| `max_balance_drawdown_relative` | `float` | সবচেয়ে খারাপ ব্যালেন্স ড্রডাউন (%) |
| `max_equity_drawdown_raw` | `float` | সবচেয়ে খারাপ ইকুইটি ড্রডাউন (টাকা) |
| `max_equity_drawdown_relative` | `float` | সবচেয়ে খারাপ ইকুইটি ড্রডাউন (%) |
| `average_trade_length` | `str` | গড় হোল্ডিং সময় |

নেস্টেড **সাবমেসেজ**:

| ফিল্ড | মেসেজ | মূল ফিল্ড |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 নোট ও টিপস

* **`summary` হলো "আজ/এই সপ্তাহ/এই মাস" ব্লক** — সংক্ষিপ্ত P/L উইজেটের জন্য উপযুক্ত, সর্বকালীন অনুপাত থেকে আলাদা।
* **ড্রডাউন দুই ধরনের:** ব্যালেন্স বনাম ইকুইটি, প্রতিটি কাঁচা টাকা ও আপেক্ষিক % হিসেবে। ঝুঁকির জন্য সাধারণত ইকুইটি ড্রডাউনই গুরুত্বপূর্ণ।
* **`markets` হলো আপনার প্রতি-সিম্বল অ্যাট্রিবিউশন** — কোন ইনস্ট্রুমেন্ট আসলে লাভ বা ক্ষতি করছে দেখতে এটি ইটারেট করুন।
* **proto বানান দেখুন।** ফিল্ড নামে সার্ভারের বানান থাকে: `comissions`, `tiket`, `won_persent` — যেমন আছে তেমনই ব্যবহার করুন।
* **`from_time` উইন্ডো ছোট করে।** পুরো অ্যাকাউন্ট ইতিহাসের জন্য বাদ দিন; একটি সময়সীমায় (যেমন এই মাস) পরিসংখ্যান সীমিত করতে পাঠান — এটি ISO-8601 স্ট্রিং হিসেবে যায়।
* **[equity_history](equity_history.md)-এর সঙ্গে জোড়া।** সংখ্যার জন্য `trade_stats` এবং কার্ভের জন্য `equity_history` ব্যবহার করুন, অথবা এক রাউন্ড-ট্রিপে দুটোই পেতে [trade_stats_equity_history](trade_stats_equity_history.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) সাপ্তাহিক পারফরম্যান্স রিপোর্ট

পরিসংখ্যানকে পঠনযোগ্য রিপোর্ট লাইনে রূপান্তর করুন — যা আপনি লগ করেন বা চ্যানেলে পোস্ট করেন।

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── পারফরম্যান্স ──────────────────────────────")
    print(f" ট্রেড          : {s.trades}  (জয় {win_rate:.1f}%)")
    print(f" প্রফিট ফ্যাক্টর : {s.profit_factor:.2f}")
    print(f" এক্সপেক্টেন্সি  : {s.expectancy.dollar:+.2f} / ট্রেড")
    print(f" বৃদ্ধি         : {s.growth_percent:+.2f}%")
    print(f" সর্বোচ্চ DD (ইকুইটি): {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" এই সপ্তাহ     : {s.summary.week_profit:+,.2f}")
```

### 2) কোন মার্কেট লাভ করে?

প্রতি-মার্কেট বিভাজন র‍্যাঙ্ক করুন যাতে ক্ষতিরগুলো কাটতে এবং লাভেরগুলোতে সাইজ বাড়াতে পারেন।

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'সিম্বল':<10}{'ট্রেড':>7}{'জয়%':>7}{'মুনাফা':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"সবচেয়ে খারাপ: {worst.market_name} ({worst.profit:,.2f}) — পর্যালোচনা বা নিষ্ক্রিয় করুন")
```

### 3) মাসের শুরু থেকে আজ পর্যন্ত অবস্থা যাচাই

পরিসংখ্যান চলতি মাসে সীমিত করুন এবং দুর্বল প্রফিট ফ্যাক্টর চিহ্নিত করুন।

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"মাসের শুরু থেকে: ট্রেড={s.trades} PF={s.profit_factor:.2f} "
          f"ফল={s.summary.month_profit:+,.2f} -> {'ঠিক' if ok else 'দুর্বল'}")
    return ok
```

---

## ⚠️ সতর্কতা

* **খালি ইতিহাস।** বন্ধ ট্রেডহীন একেবারে নতুন অ্যাকাউন্ট শূন্য পরিসংখ্যান ফেরত দেয় — ভাগ রক্ষা করুন (যেমন `trades == 0` হলে `profit_factor`-এ ভরসা করবেন না)।
* **সম্ভাব্য ভারী।** ট্রেড করা সিম্বলের সংখ্যার সঙ্গে `markets` তালিকা বাড়ে; সব প্রিন্ট না করে সারাংশ করা ঠিক আছে।
* **বানানের অদ্ভুততা।** `comissions`, `tiket`, `won_persent`ই আসল ফিল্ড নাম — টাইপো মনে হলেও সেই অ্যাট্রিবিউট অ্যাক্সেসই সঠিক।
* **স্কোপ সম্পর্কে সচেতন থাকুন।** সংখ্যাগুলো `from_time` উইন্ডো প্রতিফলিত করে (বাদ দিলে পুরো ইতিহাস) — মাস-সীমিত কলকে সর্বকালীন কলের সঙ্গে তুলনা করবেন না।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (ইতিহাসসহ ডেমো)।** `trades > 0`, `profit_factor` সসীম, `len(markets) >= 1`।
* **নতুন অ্যাকাউন্ট।** বন্ধ ট্রেড না থাকলেও কল সফল হয় এবং আপনার রিপোর্ট শূন্য দিয়ে ভাগ না করে শূন্য সামলায় — তা নিশ্চিত করুন।
* **উইন্ডোয়িং।** আজকের `from_time` বনাম এক বছর আগেরটি ভিন্ন `trades` সংখ্যা দেয়; সীমিত সংখ্যা ≤ পুরো সংখ্যা তা নিশ্চিত করুন।

---

## 📚 আরও দেখুন

* [অ্যাকাউন্ট সারাংশ](account_summary.md)
* [অবাস্তবায়িত P/L চরম মান](trade_unrealized_pl.md)
* [ইকুইটি কার্ভ](equity_history.md)
* [পরিসংখ্যান + ইকুইটি + ট্রেড](trade_stats_equity_history.md)

* **ফিরে যান:** [অ্যাকাউন্ট তথ্য — ওভারভিউ](Account_Information.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
