# ស្ថិតិ + equity + ការជួញដូរ

> ស្ថិតិ ខ្សែ equity **និង** បញ្ជីការជួញដូរ — អ្វីៗដែលរបាយការណ៍លទ្ធផលត្រូវការ ក្នុងការហៅម្តង។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.trade_stats_equity_history(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradeStats`
* **RPC៖** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload៖** `StatsWithChartsData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** Payload រួម៖ `StatsData` ដូច [trade_stats](trade_stats.md), `charts` នៃ equity (ចំណុចដូច [equity_history](equity_history.md)), ព្រមទាំងបញ្ជីការជួញដូរដែលបិទ និងដែលបើក។
* **ហេតុអ្វីត្រូវការ។** បង្កើតរបាយការណ៍ពេញ (តួលេខ + ខ្សែ + ការជួញដូរ) ដោយមិនចាំបាច់ហៅដាច់បីដង។
* **ពេលណាត្រូវប្រើ។** អេក្រង់របាយការណ៍/នាំចេញ ដែលចង់បានទិន្នន័យស៊ីសង្វាក់ និងបានក្នុងការហៅម្តង។

---

## 🎯 គោលបំណង

* ស្ថិតិសំខាន់ (`stats`)
* ចំណុចខ្សែ equity (`charts`)
* ការជួញដូរដែលបិទ (`trades`) និងការជួញដូរដែលបើកបច្ចុប្បន្ន (`open_trades`)
* ការហៅម្តងសម្រាប់របាយការណ៍ពេញលេញ

---

## ទម្រង់ហៅ

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ពេលចាប់ផ្តើម ISO-8601; ទទេ = ប្រវត្តិពេញ
  string from_utc = 2;          // ពេលចាប់ផ្តើម ISO-8601 ជា UTC
  bool exclude_same_bars = 3;   // បង្រួមចំណុច equity ស្មើគ្នាជាប់គ្នា
}
```

**សារ Payload៖**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // មើល trade_stats
  repeated EquityPointData charts = 2;         // មើល equity_history
  repeated TradeHistoryItemData trades = 3;    // ការជួញដូរដែលបិទ
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `from_time` | datetime, ជាជម្រើស | ចំណុចចាប់ផ្តើមនៃចន្លោះពេល; ត្រូវបាន serialize ជាខ្សែអក្សរ ISO-8601។ លុបចោលដើម្បីយកប្រវត្តិពេញ។ |
| `exclude_same_bars` | bool, ជាជម្រើស | បង្រួមចំណុច equity ស្មើគ្នាជាប់គ្នា ដើម្បីបង្រួម `charts`។ |
| `deadline` | datetime, ជាជម្រើស | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់សំណើ។ |

---

## ⬆️ ទិន្នន័យចេញ — `StatsWithChartsData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `stats` | `StatsData` | ស្ថិតិសំខាន់ — មើល [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | ចំណុចខ្សែ equity — មើល [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | ការជួញដូរដែលបិទ |
| `open_trades` | `list[TradeHistoryItemData]` | ការជួញដូរដែលបើកបច្ចុប្បន្ន |

ធាតុ `TradeHistoryItemData` នីមួយៗ៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket នៃការជួញដូរ |
| `symbol` | `str` | និមិត្តសញ្ញា |
| `is_buy` | `bool` | True = ទិញ, False = លក់ |
| `lots` | `float` | បរិមាណ |
| `open_price` / `close_price` | `float` | តម្លៃចូល / ចេញ |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | ពេលចូល / ចេញ |
| `profit` | `float` | ចំណេញការជួញដូរ (មិនរួម commission/swap) |
| `commission` / `swap` | `float` | ថ្លៃដើម |
| `comment` | `str` | មតិយោបល់នៃ order |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ការហៅម្តង ទិដ្ឋភាពបី។** `stats` ជាសង្ខេប, `charts` ជាខ្សែ, `trades`/`open_trades` ជាជួរដើម — អ្វីៗស៊ីសង្វាក់គ្នា ព្រោះជារូបភាពស្ថានភាពតែមួយ។
* **លទ្ធផលសុទ្ធក្នុងមួយការជួញដូរ** គឺ `profit + commission + swap` (commission និង swap ជាញឹកញាប់ជាតម្លៃអវិជ្ជមាន)។ កុំភ្លេចថ្លៃដើមពេលបូកសរុប។
* **`is_buy` គឺជាទិស** — នៅទីនេះគ្មាន enum ប្រភេទ order ដាច់; `True` = long, `False` = short។
* **អាចធំ។** `charts` និង `trades` លូតតាមអាយុគណនី — កំណត់ដោយ `from_time` និង `exclude_same_bars=True` សម្រាប់ខ្សែ។
* **ប្រើវិធីនេះជំនួសការហៅបីដង** ពេលត្រូវការទាំងបីព្រមគ្នា; ប្រើ method ដាច់ពេលត្រូវការតែមួយ។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) របាយការណ៍ពេញក្នុងការហៅម្តង

ទាញអ្វីៗទាំងអស់ ហើយបោះពុម្ពក្បាលរបាយការណ៍តូច។

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── របាយការណ៍ ───────────────────────────────────")
    print(f" Profit factor កត្តាចំណេញ : {s.profit_factor:.2f}")
    print(f" ការជួញដូរ        : {s.trades}  (បើកឥឡូវ៖ {len(r.open_trades)})")
    print(f" ការលូតលាស់        : {s.growth_percent:+.2f}%")
    print(f" ចំណុច equity : {len(r.charts)}")
    print(f" ការជួញដូរដែលបិទ : {len(r.trades)}")
```

### 2) តារាងការជួញដូរដែលបិទថ្មីៗ

បង្ហាញការជួញដូរដែលបិទថ្មីៗពីរបី ព្រមទាំងទិស ទំហំ និងលទ្ធផលសុទ្ធ។

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'Ticket លេខ':>10} {'និមិត្តសញ្ញា':<8} {'ទិស':<5} {'Lots ទំហំ':>6} {'សុទ្ធ':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) ការប៉ះពាល់ដែលបើកឥឡូវ

សង្ខេបការជួញដូរដែលបើកបច្ចុប្បន្ន (ចំនួន, lots, P/L អណ្តែត) ដោយផ្ទាល់ពី `open_trades`។

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"ការជួញដូរដែលបើក៖ {len(r.open_trades)} | lots: {lots:.2f} | អណ្តែត៖ {floating:+.2f}")
```

---

## ⚠️ ចំណុចគួរប្រុងប្រយ័ត្ន

* **ការហៅធ្ងន់បំផុតក្នុងក្រុម។** វាត្រឡប់ស្ថិតិ + ខ្សែ + គ្រប់ការជួញដូរ — កំណត់វា (`from_time`, `exclude_same_bars`) ហើយសង្ខេប ជំនួសការបោះពុម្ពគ្រប់ជួរ។
* **ថ្លៃដើមដាច់។** `profit` មិនរួម `commission` និង `swap`; បូកពួកវាដើម្បីបានលទ្ធផលសុទ្ធពិត។
* **គណនីទទេ។** `trades`, `open_trades` និង `charts` អាចទទេទាំងអស់ — ពិនិត្យមុនចូលប្រើសន្ទស្សន៍។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា (demo ដែលមានប្រវត្តិ)។** `stats.trades` ស្មើ `len(r.trades)` សម្រាប់ចន្លោះដូចគ្នា; `charts` មិនទទេ។
* **បើក និងបិទ។** `len(open_trades)` ត្រូវនឹងអ្វីដែល [opened_orders](../2. Orders_History/opened_orders.md) រាយការណ៍។
* **ភាពស៊ីសង្វាក់។** `stats` នៅទីនេះស្មើការហៅ [trade_stats](trade_stats.md) ដាច់ ដោយ `from_time` ដូចគ្នា។

---

## 📚 មើលផងដែរ

* [សង្ខេបគណនី](account_summary.md)
* [ស្ថិតិការជួញដូរ](trade_stats.md)
* [តម្លៃខ្ពស់/ទាបបំផុតនៃ P/L មិនទាន់ទទួលស្គាល់](trade_unrealized_pl.md)
* [ខ្សែ equity](equity_history.md)

* **ត្រឡប់ទៅ៖** [ព័ត៌មានគណនី — ទិដ្ឋភាពទូទៅ](Account_Information.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
