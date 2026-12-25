# ខ្សែ equity

> ស៊េរីពេលវេលានៃចំណុច balance/equity ព្រមទាំង drawdown កំពុងដំណើរការ — ខ្សែ equity របស់អ្នក រួចរាល់សម្រាប់គូសក្រាហ្វ ឬនាំចេញ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.equity_history(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradeStats`
* **RPC៖** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload៖** `EquityHistoryData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បញ្ជីចំណុចតាមលំដាប់ពេលវេលា ចំណុចនីមួយៗមាន balance, equity, drawdown កំពុងដំណើរការ និងលំហូរសាច់ប្រាក់នៅពេលនោះ។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីគូសខ្សែ equity វាស់ drawdown អតិបរមា ឬនាំចេញលទ្ធផលទៅសៀវភៅបញ្ជី។
* **ពេលណាត្រូវប្រើ។** ការរាយការណ៍ ការគូសក្រាហ្វ ការវិភាគ drawdown។

---

## 🎯 គោលបំណង

* Balance និង equity តាមពេលវេលា (ខ្សែ)
* Drawdown នៃ balance/equity កំពុងដំណើរការ (ប្រាក់ និង %)
* P/L ដែលបានទទួលស្គាល់ / មិនទាន់ទទួលស្គាល់ និងលំហូរសាច់ប្រាក់តាមចំណុច
* ផ្តល់ទិន្នន័យសម្រាប់ក្រាហ្វ ការនាំចេញ CSV និងរបាយការណ៍ហានិភ័យ

---

## ទម្រង់ហៅ

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ពេលចាប់ផ្តើម ISO-8601; ទទេ = ប្រវត្តិពេញ
  string from_utc = 2;          // ពេលចាប់ផ្តើម ISO-8601 ជា UTC
  bool exclude_same_bars = 3;   // បង្រួមចំណុចស្មើគ្នាជាប់គ្នា
}
```

**សារ Payload៖**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // ភាគរយ
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // ភាគរយ
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // ការដាក់/ដកប្រាក់នៅចំណុចនេះ
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `from_time` | datetime, ជាជម្រើស | ចំណុចចាប់ផ្តើមនៃចន្លោះពេល; ត្រូវបាន serialize ជាខ្សែអក្សរ ISO-8601។ លុបចោលដើម្បីយកប្រវត្តិពេញ។ |
| `exclude_same_bars` | bool, ជាជម្រើស | បង្រួមចំណុចស្មើគ្នាជាប់គ្នា ដើម្បីបង្រួម payload។ |
| `deadline` | datetime, ជាជម្រើស | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់សំណើ។ |

---

## ⬆️ ទិន្នន័យចេញ — `EquityHistoryData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | ចំណុចខ្សែ equity តាមលំដាប់ពេលវេលា |

ចំណុច `EquityPointData` នីមួយៗ៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | ពេលវេលានៃចំណុច (ម៉ាស៊ីនមេ / UTC) |
| `balance` | `float` | Balance នៅចំណុចនេះ |
| `equity` | `float` | Equity នៅចំណុចនេះ |
| `balance_drawdown_raw` / `_relative` | `float` | Drawdown នៃ balance (ប្រាក់ / %) |
| `equity_drawdown_raw` / `_relative` | `float` | Drawdown នៃ equity (ប្រាក់ / %) |
| `realized_pl` | `float` | P/L ដែលបានទទួលស្គាល់ដល់ចំណុចនេះ |
| `unrealized_pl` | `float` | P/L អណ្តែតនៅចំណុចនេះ |
| `cash_flow` | `float` | ការដាក់/ដកប្រាក់ដែលអនុវត្តនៅចំណុចនេះ |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **Drawdown ត្រូវបានគណនាជាមុន។** អ្នកមិនចាំបាច់រកកំពូលកំពុងដំណើរការដោយខ្លួនឯងទេ — `equity_drawdown_relative` គឺជា % ក្រោមកម្រិតខ្ពស់បំផុតនៅចំណុចនីមួយៗរួចហើយ។
* **`cash_flow` បំបែកការដាក់ប្រាក់ចេញពីការជួញដូរ។** ការកើនឡើងនៃ `balance` ដែលត្រូវនឹង `cash_flow` គឺជាការដាក់/ដកប្រាក់ មិនមែនការជួញដូរទេ — ដកវាចេញពេលវាស់លទ្ធផលជួញដូរ។
* **Payload នេះអាចធំ។** គណនីដែលប្រើយូរមានចំណុចច្រើន; បញ្ជូន `from_time` ដើម្បីកំណត់ចន្លោះ និង/ឬ `exclude_same_bars=True` ដើម្បីដកចន្លោះរាប។
* **ពេលវេលាជា protobuf Timestamp** — បម្លែងដោយ `.ToDatetime()`។
* **ប្រើគូជាមួយ [trade_stats](trade_stats.md)។** ប្រើ `trade_stats` សម្រាប់សមាមាត្រសំខាន់ និង `equity_history` សម្រាប់ខ្សែ ឬ [trade_stats_equity_history](trade_stats_equity_history.md) ដើម្បីទាញទាំងពីរព្រមគ្នា។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) នាំចេញខ្សែជា CSV

នាំចេញខ្សែ equity ដើម្បីគូសក្នុងសៀវភៅបញ្ជី ឬ notebook។

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"បានសរសេរ {len(data.points)} ចំណុច -> {path}")
```

### 2) Drawdown អតិបរមាពីខ្សែ

រក drawdown នៃ equity ដែលជ្រៅបំផុត និងពេលដែលវាកើតឡើង។

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("គ្មានប្រវត្តិ equity")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"Drawdown equity អតិបរមា៖ {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) នៅ {when:%Y-%m-%d %H:%M} UTC")
```

### 3) លទ្ធផលពីការជួញដូរតែប៉ុណ្ណោះ (ដកការដាក់ប្រាក់ចេញ)

បំបែកលទ្ធផលជួញដូរចេញពីការដាក់/ដកប្រាក់ ដោយប្រើ `cash_flow`។

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"balance {start:,.2f} -> {end:,.2f} | ដាក់/ដកប្រាក់ {net_cash:+,.2f} "
          f"| P/L ការជួញដូរ {trading:+,.2f}")
    return trading
```

---

## ⚠️ ចំណុចគួរប្រុងប្រយ័ត្ន

* **Payload ធំ។** ប្រវត្តិពេញអាចធំ — កំណត់ដោយ `from_time` និង/ឬ `exclude_same_bars=True`; បោះពុម្ពចំនួន ជំនួសការបោះពុម្ពគ្រប់ចំណុច។
* **ការដាក់ប្រាក់ធ្វើឱ្យភាពខុសគ្នានៃ balance ដើមខុស។** ប្រើ `cash_flow` ដើម្បីបំបែក P/L ការជួញដូរចេញពីការបញ្ចូលប្រាក់គណនី។
* **ប្រវត្តិទទេ។** គណនីថ្មីត្រឡប់បញ្ជី `points` ទទេ — ពិនិត្យមុនចូលប្រើ `points[0]` / `points[-1]`។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា (demo ដែលមានប្រវត្តិ)។** `points` មិនទទេ និងរៀបតាមពេលវេលា; `equity_drawdown_relative >= 0` សម្រាប់គ្រប់ចំណុច។
* **`exclude_same_bars`។** ការហៅបង្រួមត្រឡប់ចំនួនចំណុចមិនលើសការហៅពេញ។
* **ការកំណត់ចន្លោះ។** `from_time` ថ្មីៗត្រឡប់ចំនួនចំណុចតិចជាងប្រវត្តិពេញ។

---

## 📚 មើលផងដែរ

* [សង្ខេបគណនី](account_summary.md)
* [ស្ថិតិការជួញដូរ](trade_stats.md)
* [តម្លៃខ្ពស់/ទាបបំផុតនៃ P/L មិនទាន់ទទួលស្គាល់](trade_unrealized_pl.md)
* [ស្ថិតិ + equity + ការជួញដូរ](trade_stats_equity_history.md)

* **ត្រឡប់ទៅ៖** [ព័ត៌មានគណនី — ទិដ្ឋភាពទូទៅ](Account_Information.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
