# ស្ថិតិការជួញដូរ

> ស្ថិតិការជួញដូរបូកសរុប — profit factor, ឈ្នះ/ចាញ់, drawdown, expectancy និងការបែងចែកតាមទីផ្សារ ក្នុងការហៅម្តង។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.trade_stats(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradeStats`
* **RPC៖** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **Payload៖** `StatsData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** ការសង្ខេបលទ្ធផលជួញដូររបស់អ្នក៖ សមាមាត្រសំខាន់ drawdown និងការបែងចែកតាមទីផ្សារ។
* **ហេតុអ្វីត្រូវការ។** តួលេខដែលផ្ទាំងគ្រប់គ្រង ឬការពិនិត្យប្រចាំសប្តាហ៍ត្រូវការ — ដោយមិនចាំបាច់គណនាដោយខ្លួនឯងពីប្រវត្តិដើម។
* **ពេលណាត្រូវប្រើ។** ការរាយការណ៍ ការពិនិត្យលទ្ធផលតាមកាលកំណត់ អេក្រង់ "ខ្ញុំធ្វើបានយ៉ាងណា?"។

---

## 🎯 គោលបំណង

* Profit factor, expectancy, Sharpe ratio, GHPR, Z-score (សូចនាករសំខាន់)
* ចំនួន និងភាគរយឈ្នះ/ចាញ់
* Drawdown នៃ balance និង equity (ដាច់ខាត និងធៀប)
* ការបែងចែកតាមទីផ្សារ (ការជួញដូរ, lots, ចំណេញ, អត្រាឈ្នះ)
* សរុបគណនី៖ ការដាក់ប្រាក់ ការដកប្រាក់ ការលូតលាស់ %

---

## ទម្រង់ហៅ

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message TradeStatsRequest {
  string from = 1;       // ពេលចាប់ផ្តើម ISO-8601; ទទេ = ប្រវត្តិពេញ
  string from_utc = 2;   // ពេលចាប់ផ្តើម ISO-8601 ជា UTC
}
```

**សារ Payload (កម្រិតខាងលើ)៖**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // ចំណេញបើក/ថ្ងៃ/សប្តាហ៍/ខែ/សរុប
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // ភាគរយ
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // ភាគរយ
  repeated MarketTradeCountData markets = 6; // ការបែងចែកតាម symbol
  ProfitabilityData profitability = 7;       // ចំនួន និងភាគរយឈ្នះ/ចាញ់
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
  ExpectancyData expectancy = 24;            // pip និងប្រាក់
  double ghpr = 25;                          // ផលត្រឡប់ធរណីមាត្រតាមរយៈពេលកាន់
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `from_time` | datetime, ជាជម្រើស | ចំណុចចាប់ផ្តើមនៃចន្លោះពេល; ត្រូវបាន serialize ជាខ្សែអក្សរ ISO-8601។ លុបចោលដើម្បីយកប្រវត្តិពេញ។ |
| `deadline` | datetime, ជាជម្រើស | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់សំណើ។ |

---

## ⬆️ ទិន្នន័យចេញ — `StatsData`

តម្លៃ **scalar** សំខាន់៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `profit_factor` | `float` | ចំណេញសរុប ÷ ខាតសរុប (> 1 មានន័យថាចំណេញ) |
| `expectancy` | `ExpectancyData` | លទ្ធផលរំពឹងទុកក្នុងមួយការជួញដូរ (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | ផលត្រឡប់ដែលកែតាមហានិភ័យ |
| `ghpr` | `float` | ផលត្រឡប់ធរណីមាត្រតាមរយៈពេលកាន់ |
| `standard_deviation` | `float` | គម្លាតស្តង់ដារនៃលទ្ធផលជួញដូរ |
| `pips` / `lots` / `comissions` | `float` | pip សរុប lots ដែលបានជួញដូរ កម្រៃជើងសារ |
| `trades` | `int` | ចំនួនការជួញដូរសរុប |
| `growth_percent` | `float` | ការលូតលាស់គណនី, % |
| `deposits` / `withdrawals` | `float` | សរុបក្នុងរូបិយប័ណ្ណដាក់ប្រាក់ |
| `max_balance_drawdown_raw` | `float` | Drawdown នៃ balance អាក្រក់បំផុត (ប្រាក់) |
| `max_balance_drawdown_relative` | `float` | Drawdown នៃ balance អាក្រក់បំផុត (%) |
| `max_equity_drawdown_raw` | `float` | Drawdown នៃ equity អាក្រក់បំផុត (ប្រាក់) |
| `max_equity_drawdown_relative` | `float` | Drawdown នៃ equity អាក្រក់បំផុត (%) |
| `average_trade_length` | `str` | រយៈពេលកាន់ជាមធ្យម |

**សាររង** ដែលដាក់ក្នុង៖

| វាល | សារ | វាលសំខាន់ |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (repeated) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **`summary` គឺជាប្លុក "ថ្ងៃនេះ/សប្តាហ៍នេះ/ខែនេះ"** — សមស្របសម្រាប់ធាតុ P/L តូច ដាច់ពីសមាមាត្រពេញប្រវត្តិ។
* **Drawdown មានពីរប្រភេទ៖** balance និង equity នីមួយៗមានទាំងប្រាក់ដើម និង % ធៀប។ Drawdown នៃ equity ជាញឹកញាប់ជាតម្លៃសំខាន់សម្រាប់ហានិភ័យ។
* **`markets` គឺជាការបែងចែកលទ្ធផលតាម symbol** — វិលដើម្បីមើលថាឧបករណ៍ណាចំណេញ ឬខាតពិត។
* **ប្រុងប្រយ័ត្នការប្រកបក្នុង proto។** ឈ្មោះវាលរក្សាការប្រកបរបស់ម៉ាស៊ីនមេ៖ `comissions`, `tiket`, `won_persent` — ប្រើតាមនោះ។
* **`from_time` កាត់ចន្លោះពេល។** លុបចោលដើម្បីយកប្រវត្តិគណនីពេញ; បញ្ជូនដើម្បីកំណត់ស្ថិតិឱ្យរយៈពេលមួយ (ឧ. ខែនេះ) — វាត្រូវបានផ្ញើជាខ្សែអក្សរ ISO-8601។
* **ប្រើគូជាមួយ [equity_history](equity_history.md)។** ប្រើ `trade_stats` សម្រាប់តួលេខ និង `equity_history` សម្រាប់ខ្សែ ឬ [trade_stats_equity_history](trade_stats_equity_history.md) ដើម្បីបានទាំងពីរក្នុងការហៅម្តង។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) របាយការណ៍លទ្ធផលប្រចាំសប្តាហ៍

បម្លែងស្ថិតិជាជួររបាយការណ៍ងាយអាន — ប្រភេទដែលអ្នកកត់ log ឬផ្ញើទៅឆានែល។

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── លទ្ធផល ──────────────────────────────")
    print(f" ការជួញដូរ        : {s.trades}  (ឈ្នះ {win_rate:.1f}%)")
    print(f" Profit factor កត្តាចំណេញ : {s.profit_factor:.2f}")
    print(f" Expectancy តម្លៃរំពឹង : {s.expectancy.dollar:+.2f} / ការជួញដូរ")
    print(f" ការលូតលាស់        : {s.growth_percent:+.2f}%")
    print(f" DD អតិបរមា (eq)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" សប្តាហ៍នេះ     : {s.summary.week_profit:+,.2f}")
```

### 2) ទីផ្សារណាដែលចំណេញ?

តម្រៀបការបែងចែកតាមទីផ្សារ ដើម្បីកាត់អ្នកខាត និងបង្កើនទំហំអ្នកឈ្នះ។

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'និមិត្តសញ្ញា':<10}{'ការជួញដូរ':>7}{'ឈ្នះ%':>7}{'ចំណេញ':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"អាក្រក់បំផុត៖ {worst.market_name} ({worst.profit:,.2f}) — ពិនិត្យឡើងវិញ ឬបិទ")
```

### 3) ពិនិត្យសុខភាពពីដើមខែដល់ថ្ងៃនេះ

កំណត់ស្ថិតិឱ្យខែបច្ចុប្បន្ន ហើយសម្គាល់ពេល profit factor ខ្សោយ។

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"ដើមខែដល់ថ្ងៃនេះ៖ ការជួញដូរ={s.trades} PF={s.profit_factor:.2f} "
          f"លទ្ធផល={s.summary.month_profit:+,.2f} -> {'ធម្មតា' if ok else 'ខ្សោយ'}")
    return ok
```

---

## ⚠️ ចំណុចគួរប្រុងប្រយ័ត្ន

* **ប្រវត្តិទទេ។** គណនីថ្មីដែលគ្មានការជួញដូរបិទត្រឡប់ស្ថិតិសូន្យ — ពិនិត្យការចែក (ឧ. កុំទុកចិត្ត `profit_factor` ពេល `trades == 0`)។
* **អាចធ្ងន់។** បញ្ជី `markets` លូតតាមចំនួន symbol ដែលបានជួញដូរ; សង្ខេបជំនួសការបោះពុម្ពទាំងអស់ក៏បាន។
* **ការប្រកបពិសេស។** `comissions`, `tiket`, `won_persent` ជាឈ្មោះវាលពិត — ការចូលប្រើ attribute ដែលមើលទៅដូចខុសប្រកបគឺត្រឹមត្រូវ។
* **ដឹងពីវិសាលភាព។** តួលេខឆ្លុះបញ្ចាំងចន្លោះ `from_time` (ឬប្រវត្តិពេញបើលុបចោល) — កុំប្រៀបធៀបការហៅកំណត់ខែជាមួយការហៅពេញប្រវត្តិ។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា (demo ដែលមានប្រវត្តិ)។** `trades > 0`, `profit_factor` ជាតម្លៃកំណត់, `len(markets) >= 1`។
* **គណនីថ្មី។** ពេលគ្មានការជួញដូរបិទ បញ្ជាក់ថាការហៅនៅតែជោគជ័យ ហើយរបាយការណ៍របស់អ្នកដោះស្រាយតម្លៃសូន្យដោយមិនចែកនឹងសូន្យ។
* **ការកំណត់ចន្លោះ។** `from_time` ជាថ្ងៃនេះ និងមួយឆ្នាំមុន ត្រឡប់ចំនួន `trades` ខុសគ្នា; បញ្ជាក់ថាចំនួនកំណត់ ≤ ចំនួនពេញ។

---

## 📚 មើលផងដែរ

* [សង្ខេបគណនី](account_summary.md)
* [តម្លៃខ្ពស់/ទាបបំផុតនៃ P/L មិនទាន់ទទួលស្គាល់](trade_unrealized_pl.md)
* [ខ្សែ equity](equity_history.md)
* [ស្ថិតិ + equity + ការជួញដូរ](trade_stats_equity_history.md)

* **ត្រឡប់ទៅ៖** [ព័ត៌មានគណនី — ទិដ្ឋភាពទូទៅ](Account_Information.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
