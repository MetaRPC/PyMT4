# Quote ចុងក្រោយ

> quote ចុងក្រោយសម្រាប់ symbol មួយ — bid, ask, តម្លៃខ្ពស់/ទាបប្រចាំថ្ងៃ និងត្រាពេលវេលា។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.quote(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.MarketInfo`
* **RPC៖** `Quote(QuoteRequest) -> QuoteReply`
* **Payload៖** `QuoteData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** ការអានតម្លៃម្តងសម្រាប់ symbol មួយ៖ `bid`/`ask` បច្ចុប្បន្ន, `high`/`low` នៃ session និងពេល quote។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីអានទីផ្សារមុនពេលដាក់ ឬគ្រប់គ្រង order។
* **ពេលណាត្រូវប្រើ។** ការអានម្តង។ សម្រាប់លំហូរបន្ត ប្រើ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)។

---

## 🎯 គោលបំណង

* bid / ask បច្ចុប្បន្នសម្រាប់ symbol
* តម្លៃខ្ពស់ / ទាបនៃ session
* ត្រាពេលវេលា quote (server / UTC)
* គណនា spread និងពិនិត្យថាតើអាចជួញដូរបានឬទេ

---

## ទម្រង់ហៅ

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**សារ payload៖**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // តម្លៃខ្ពស់នៃ session
  double low = 6;       // តម្លៃទាបនៃ session
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbol` | `str` | ឈ្មោះ symbol ឧ. `"EURUSD"`។ |
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `QuoteData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `symbol` | `str` | ឈ្មោះ symbol |
| `bid` | `float` | bid បច្ចុប្បន្ន (អ្នកលក់តាម bid) |
| `ask` | `float` | ask បច្ចុប្បន្ន (អ្នកទិញតាម ask) |
| `high` / `low` | `float` | តម្លៃខ្ពស់ / ទាបនៃ session |
| `date_time` / `date_time_utc` | `datetime` | ពេល quote (server / UTC) |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **Spread = `ask − bid`។** ជាឯកតាតម្លៃ; ចែកនឹងទំហំ pip របស់ symbol ដើម្បីបង្ហាញជា pip។
* **ទិញតាម ask លក់តាម bid។** ការទិញ market បំពេញនៅជិត `ask` ការលក់ market នៅជិត `bid` — spread គឺជាថ្លៃចូលភ្លាមៗ។
* **វាលពេលវេលាគឺ `date_time`** (មិនមែន `time`)។ វាជា protobuf Timestamp — បម្លែងដោយ `.ToDatetime()`។
* **symbol មួយក្នុងមួយការហៅ។** សម្រាប់ symbol ច្រើន ប្រើ [quote_many](quote_many.md); សម្រាប់លំហូរផ្ទាល់ ប្រើ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)។
* **Market Watch។** បើ broker មិនត្រឡប់តម្លៃ symbol អាចត្រូវជ្រើសមុន — មើល [symbol_select](symbol_select.md)។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) Bid, ask និង spread

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} spread={spread:.5f} (តម្លៃផ្ទាល់)")
    return q
```

### 2) ជួញដូរតែពេល spread តូច

ការពិនិត្យដែលអ្នកហៅមុនពេលចូល — រំលងការចូលពេល spread ធំខុសធម្មតា (ព័ត៌មាន, ម៉ោងសន្ទនីយភាពទាប)។

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: spread {spread:.5f} > {max_spread:.5f} — រំលងការចូល")
        return False
    return True

# របៀបប្រើ៖ if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) តម្លៃស្ថិតនៅទីណាក្នុងចន្លោះថ្ងៃនេះ?

ដាក់តម្លៃកណ្តាលបច្ចុប្បន្នក្នុងចន្លោះ high/low នៃ session (0% = ទាប, 100% = ខ្ពស់)។

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: តម្លៃកណ្តាល={mid:.5f} ក្នុង [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% នៃចន្លោះ")
    return pct
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **រូបថតពេលហៅ មិនមែនលំហូរទេ។** quote គឺជាតម្លៃនៅពេលហៅ; កុំស្ទង់ក្នុងរង្វិលជុំតឹង — ប្រើ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) សម្រាប់ការធ្វើបច្ចុប្បន្នភាពផ្ទាល់។
* **Spread ជាឯកតាតម្លៃ។** បម្លែងជា pip ដោយទំហំ pip របស់ symbol (មើល [symbol_params_many](symbol_params_many.md)) មុនពេលប្រៀបធៀបឆ្លង symbol។
* **symbol ដែលមិនទាន់ជ្រើស។** broker ខ្លះត្រឡប់កំហុស/តម្លៃទទេ រហូតដល់ symbol ស្ថិតក្នុង Market Watch។

---

## 🧪 ការណែនាំសាកល្បង

* **ផ្លូវធម្មតា។** `ask >= bid` ទាំងពីរជាលេខវិជ្ជមាន; `low <= bid <= high` (ប្រហាក់ប្រហែល) ក្នុង session។
* **symbol មិនស្គាល់។** ឈ្មោះមិនត្រឹមត្រូវបង្ហាញ `ApiExceptionMT4` មិនមែនសូន្យស្ងាត់ទេ។
* **ច្រក spread។** `spread_ok()` ត្រឡប់ False សម្រាប់ `max_spread` តូច និង True សម្រាប់តម្លៃធំទូលាយ។

---

## 📚 មើលផងដែរ

* [Quote ច្រើន](quote_many.md)
* [ប្រវត្តិ quote (OHLC)](quote_history.md)
* [លំហូរ tick របស់ symbol](../5. Streaming_Methods/on_symbol_tick.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
