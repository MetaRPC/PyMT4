# សង្ខេបគណនី (ណែនាំ)

> រូបភាពស្ថានភាពគណនីពេញលេញ (balance, equity, margin, leverage, រូបិយប័ណ្ណ, ម៉ោងម៉ាស៊ីនមេ) ក្នុងការហៅម្តង។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.account_summary(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.AccountHelper`
* **RPC៖** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload៖** `AccountSummaryData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** ការហៅម្តងដែលត្រឡប់គ្រប់លក្ខណៈសំខាន់របស់គណនី។
* **ហេតុអ្វីត្រូវការ។** វិធីមានប្រសិទ្ធភាពបំផុតដើម្បីអាន balance/equity/margin ព្រមគ្នា — ការហៅម្តង ជំនួសការហៅច្រើនដងសម្រាប់វាលនីមួយៗ។
* **ពេលណាត្រូវប្រើ។** នៅពេលចាប់ផ្តើម session (បង្ហាញព័ត៌មានគណនី / ពិនិត្យស្ថានភាព) និងមុនការសម្រេចចិត្តហានិភ័យ ឬដាក់ order។

---

## 🎯 គោលបំណង

* វិធីដែលណែនាំដើម្បីអានស្ថានភាពគណនី
* Balance, equity, credit ក្នុងការហៅម្តង
* លេខចូល ឈ្មោះ ម៉ាស៊ីនមេ ក្រុមហ៊ុន
* Leverage និងរបៀបជួញដូរ (DEMO/REAL)
* រូបិយប័ណ្ណ និងម៉ោងម៉ាស៊ីនមេ

---

## ទម្រង់ហៅ

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message AccountSummaryRequest {
}
```

**សារ Payload៖**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `deadline` | datetime, ជាជម្រើស | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់សំណើ។ |

---

## ⬆️ ទិន្នន័យចេញ — `AccountSummaryData`

| វាល | ប្រភេទ Proto | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | លេខគណនី |
| `account_balance` | double | `float` | Balance ក្នុងរូបិយប័ណ្ណដាក់ប្រាក់ (មិនរួម P/L អណ្តែត) |
| `account_equity` | double | `float` | Equity = balance + P/L អណ្តែតនៃ order ដែលបើក |
| `account_user_name` | string | `str` | ម្ចាស់គណនី |
| `account_leverage` | int64 | `int` | Leverage (ឧ. 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL (គណនី demo / ប្រកួត / ពិត) |
| `account_company_name` | string | `str` | ឈ្មោះ broker |
| `account_currency` | string | `str` | រូបិយប័ណ្ណដាក់ប្រាក់ (ឧ. USD) |
| `server_time` | Timestamp | `datetime` | ម៉ោងម៉ាស៊ីនមេបច្ចុប្បន្ន |
| `server_time_utc` | Timestamp | `datetime` | ម៉ោងម៉ាស៊ីនមេបច្ចុប្បន្នជា UTC |
| `account_credit` | double | `float` | Credit ក្នុងរូបិយប័ណ្ណដាក់ប្រាក់ |
| `is_investor` | bool | `bool` | True ប្រសិនបើភ្ជាប់ដោយពាក្យសម្ងាត់ investor (អានតែប៉ុណ្ណោះ) |
| `utc_server_time_shift_minutes` | int32 | `int` | ការផ្លាស់ម៉ោងម៉ាស៊ីនមេពី UTC ជានាទី |
| `server_utc_offset_seconds` | int32 | `int` | គម្លាត UTC របស់ម៉ាស៊ីនមេ ជាវិនាទី |
| `account_margin` | double | `float` | Margin ដែល order បើកកំពុងប្រើ |
| `account_margin_free` | double | `float` | Free margin ដែលអាចប្រើសម្រាប់ order ថ្មី |
| `account_margin_level` | double | `float` | Margin level % = equity / margin × 100 (កម្រិត margin) |
| `account_margin_mode` | EnumAccountMarginMode | `int` | របៀបគណនា margin |
| `account_trade_allowed` | bool | `bool` | អនុញ្ញាតឱ្យជួញដូរលើគណនី |
| `account_trade_expert` | bool | `bool` | អនុញ្ញាតឱ្យជួញដូរ Expert/ស្វ័យប្រវត្តិ |

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `EnumAccountTradeMode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | គណនី demo / ហាត់ |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | គណនីប្រកួត |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | គណនីពិត (live) |

### `EnumAccountMarginMode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | អតិថិជនរាយ, netting |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | គំរូ margin របស់ផ្សារហ៊ុន |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | អតិថិជនរាយ, hedging (ធម្មតាក្នុង MT4) |

> ក្នុង Python ចូលប្រើតម្លៃតាមម៉ូឌុល pb2 ឧ. `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ការហៅម្តងល្អជាងការហៅច្រើនដង។** `account_summary()` ត្រឡប់ balance, equity, margin, free margin និង margin level ព្រមគ្នា — កុំបំបែកជាការហៅច្រើនសម្រាប់វាលទាំងនេះ។
* **`balance` និង `equity`។** Balance មិនរាប់ order ដែលបើក; equity រួម P/L អណ្តែតរបស់ពួកវា។ ពេលគណនីគ្មាន order បើក តម្លៃទាំងពីរស្មើគ្នា; ពេលមាន order បើក `equity − balance` គឺជា P/L អណ្តែតបច្ចុប្បន្ន។
* **ប្រាក់ស្ថិតក្នុងរូបិយប័ណ្ណដាក់ប្រាក់។** គ្រប់វាលប្រាក់ស្ថិតក្នុង `account_currency`។ កុំលាយជាមួយរូបិយប័ណ្ណដកស្រង់របស់ឧបករណ៍ដោយមិនបម្លែង។
* **`margin_level` ជា 0 ពេលគ្មាន order បើក** (ការចែកដោយ margin សូន្យត្រូវបានរាយការណ៍ជា 0) ដូច្នេះត្រូវពិនិត្យមុនប្រៀបធៀបនឹងកម្រិត stop-out។
* **ម៉ោងម៉ាស៊ីនមេ។** `server_time` / `server_time_utc` ជា protobuf Timestamp — ប្រើ `.ToDatetime()`; `server_utc_offset_seconds` ប្រាប់គម្លាតរបស់ broker។
* **session អានតែប៉ុណ្ណោះ។** ប្រសិនបើ `is_investor` ជា true (ពាក្យសម្ងាត់ investor) ឬ `account_trade_allowed` ជា false ការហៅជួញដូរនឹងត្រូវបានបដិសេធ — ពិនិត្យវាលទាំងនេះមុនដាក់ order។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) បង្ហាញព័ត៌មានគណនីពេលចាប់ផ្តើម session

បោះពុម្ពព័ត៌មានគណនីឱ្យច្បាស់ពេល bot ភ្ជាប់ — ងាយស្រួលសម្រាប់ log និងការពិនិត្យស្ថានភាព។

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" គណនី #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" Broker ឈ្មួញកណ្តាល : {s.account_company_name}")
    print(f" Balance គណនី: {s.account_balance:,.2f} {s.account_currency}")
    print(f" Equity សមធន : {s.account_equity:,.2f}  (អណ្តែត {floating:+,.2f})")
    print(f" Margin ប្រាក់ធានា : បានប្រើ {s.account_margin:,.2f} / ទំនេរ {s.account_margin_free:,.2f}")
    print(f" Leverage អនុបាត 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) ច្រកហានិភ័យមុនជួញដូរ

បដិសេធការបើក order ថ្មី លុះត្រាតែគណនីអាចទទួលបានពិត — ការពិនិត្យដែលអ្នកហៅមុនរាល់ការចូល។

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("គណនីនេះមិនអនុញ្ញាតឱ្យជួញដូរ (អានតែប៉ុណ្ណោះ / បានបិទ)។")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"Free margin ទាបពេក៖ {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level ជា 0 ពេលគ្មានអ្វីបើក — អនុវត្តតែពេលមាន margin កំពុងប្រើ
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"Margin level ទាបពេក៖ {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# របៀបប្រើ៖
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) តាមដាន equity / drawdown

ស្ទង់ equity តាមចន្លោះពេល ហើយជូនដំណឹងពេល drawdown ពីកំពូល session ឆ្លងកម្រិត។

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"equity={eq:,.2f} កំពូល={peak:,.2f} drawdown={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ព្រមាន] drawdown {dd:.2f}% ≥ {max_dd_percent}% — ពិចារណាបន្ថយហានិភ័យ")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ ចំណុចគួរប្រុងប្រយ័ត្ន

* **ជារូបភាពស្ថានភាព មិនមែន stream។** Equity/margin ជាការអាននៅពេលមួយ — សួរឡើងវិញមុនពិនិត្យហានិភ័យ ឬដាក់ order កុំរក្សា cache ឆ្លងពេល។
* **`margin_level` == 0 ពេលគ្មានអ្វីបើក។** ពិនិត្យ `account_margin > 0` មុនប្រៀបធៀបកម្រិតនឹងកម្រិត stop-out/ចូល។
* **រូបិយប័ណ្ណមិនត្រូវគ្នា។** គ្រប់វាលប្រាក់ស្ថិតក្នុង `account_currency`; ការបម្លែង P/L របស់ឧបករណ៍ទៅរូបិយប័ណ្ណគណនីជាភារកិច្ចរបស់អ្នក។
* **គណនីអានតែប៉ុណ្ណោះ / បានបិទ។** `is_investor` ឬ `account_trade_allowed == False` មានន័យថា order នឹងត្រូវបានបដិសេធ ទោះការហៅនេះជោគជ័យក៏ដោយ។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា (demo)។** វាលមានតម្លៃ; `account_currency` មិនទទេ; ពេលគណនីគ្មាន order បើក `equity == balance` និង `account_margin == 0`។
* **មាន order បើក។** `equity != balance`, `account_margin > 0` និង `account_margin_level` ជាភាគរយសមហេតុផល។
* **ច្រកហានិភ័យ។** សាកល្បងឯកតា `can_open()` ជាមួយសង្ខេបសិប្បនិម្មិត (free margin ទាប, session investor, បិទការជួញដូរ) ហើយបញ្ជាក់ថាវាបដិសេធ។

---

## 📚 មើលផងដែរ

* [ស្ថិតិការជួញដូរ](trade_stats.md)
* [តម្លៃខ្ពស់/ទាបបំផុតនៃ P/L មិនទាន់ទទួលស្គាល់](trade_unrealized_pl.md)
* [ខ្សែ equity](equity_history.md)
* [ស្ថិតិ + equity + ការជួញដូរ](trade_stats_equity_history.md)

* **ត្រឡប់ទៅ៖** [ព័ត៌មានគណនី — ទិដ្ឋភាពទូទៅ](Account_Information.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
