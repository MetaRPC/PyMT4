# Quote ច្រើន

> quote ចុងក្រោយសម្រាប់ symbol ច្រើនក្នុងការហៅម្តង។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.quote_many(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.MarketInfo`
* **RPC៖** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload៖** `QuoteManyData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** ការអានតម្លៃជាក្រុម — ការហៅម្តងត្រឡប់ `QuoteData` សម្រាប់ symbol ដែលបានស្នើនីមួយៗ។
* **ហេតុអ្វីត្រូវការ។** ការហៅម្តងសម្រាប់កញ្ចប់ symbol ជំនួសការហៅ [quote](quote.md) ដាច់ដោយឡែក N ដង។
* **ពេលណាត្រូវប្រើ។** ផ្ទាំងតម្លៃ, strategy ពហុ symbol, ការស្កេន correlation/spread។

---

## 🎯 គោលបំណង

* quote សម្រាប់បញ្ជី symbol ក្នុងពេលតែមួយ
* ការហៅតិចជាងការរង្វិល [quote](quote.md)
* វាលតាម symbol ដូច quote មួយ

---

## ទម្រង់ហៅ

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**សារ payload៖**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // QuoteData មួយក្នុងមួយ symbol
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbols` | `list[str]` | ឈ្មោះ symbol ឧ. `["EURUSD", "GBPUSD"]`។ |
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `QuoteManyData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | quote មួយក្នុងមួយ symbol ដែលបានស្នើ |

`QuoteData` នីមួយៗមាន `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — មើល [quote](quote.md) សម្រាប់ព័ត៌មានវាល។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ប្រើវិធីនេះជំនួសរង្វិល។** សម្រាប់ symbol ច្រើន ការហៅ `quote_many` ម្តងប្រសើរជាងការហៅ `quote` N ដង — ការហៅតិច និងរូបថតពេលហៅស៊ីសង្វាក់គ្នា។
* **ផ្គូផ្គងតាម `symbol` មិនមែនតាមទីតាំង។** សន្ទស្សន៍លទ្ធផលតាម `q.symbol` ជំនួសការសន្មតថាលំដាប់ response ត្រូវនឹងលំដាប់ request។
* **ទម្រង់ដូច quote មួយ** — spread គឺ `ask − bid` ពេលវេលាជា protobuf Timestamp។
* **កញ្ចប់ធំ។** ការស្នើ symbol ច្រើនមិនមានបញ្ហា ប៉ុន្តែរក្សាបញ្ជីត្រឹមអ្វីដែលអ្នកប្រើពិត។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) យក quote កញ្ចប់ទៅក្នុង dict

សន្ទស្សន៍តាម symbol ដើម្បីឱ្យការស្វែងរកមិនអាស្រ័យលំដាប់។

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask} (តម្លៃផ្ទាល់)")
    return by_symbol
```

### 2) រៀបចំ symbol តាម spread

រកឧបករណ៍ដែលថ្លៃចូលថោកបំផុត/ថ្លៃបំផុតឥឡូវនេះ។

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} spread={sp:.5f} (គម្លាតតម្លៃ)")
    return rows
```

### 3) ធ្វើបច្ចុប្បន្នភាពរូបថត watchlist

ទាញ watchlist ទាំងមូលក្នុងពេលតែមួយសម្រាប់ផ្ទាំងតម្លៃ។

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} តម្លៃកណ្តាល={mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **កុំសន្មតលំដាប់។** ផ្គូផ្គងលទ្ធផលតាម `q.symbol`; បញ្ជី response អាចមិនដូចលំដាប់ request ហើយ symbol មិនស្គាល់អាចត្រូវបានលុបចោល។
* **រូបថតពេលហៅ មិនមែនលំហូរទេ។** សម្រាប់ការធ្វើបច្ចុប្បន្នភាពបន្ត ប្រើ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ជាមួយបញ្ជី symbol។
* **Spread ខុសគ្នាតាម symbol។** ប្រៀបធៀបជា pip (តាម [symbol_params_many](symbol_params_many.md)) ពេលរៀបចំឆ្លងឧបករណ៍ដែលមានទំហំ pip ខុសគ្នា។

---

## 🧪 ការណែនាំសាកល្បង

* **ការគ្របដណ្តប់។** ការស្នើ symbol ត្រឹមត្រូវ 3 ត្រឡប់ quote រហូតដល់ 3; `symbol` នីមួយៗជាមួយក្នុងបញ្ជីដែលបានស្នើ។
* **មិនអាស្រ័យលំដាប់។** បង្កើត dict ហើយបញ្ជាក់ថាការស្វែងរកតាមឈ្មោះជោគជ័យ ទោះលំដាប់ response យ៉ាងណាក៏ដោយ។
* **ស៊ីគ្នាជាមួយ quote មួយ។** ធាតុ `quote_many` របស់ symbol ត្រូវនឹងការហៅ [quote](quote.md) ដាច់ដោយឡែកនៅពេលដូចគ្នា (ក្នុងកម្រិតសំឡេង tick)។

---

## 📚 មើលផងដែរ

* [Quote ចុងក្រោយ](quote.md)
* [ប្រវត្តិ quote (OHLC)](quote_history.md)
* [លំហូរ tick របស់ symbol](../5. Streaming_Methods/on_symbol_tick.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
