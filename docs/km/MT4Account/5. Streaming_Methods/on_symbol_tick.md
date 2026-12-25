# ស្ទ្រីម Tick នៃ Symbol

> ស្ទ្រីម async ផ្ទាល់នៃការអាប់ដេត tick (bid/ask) សម្រាប់ symbol មួយ ឬច្រើន។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.on_symbol_tick(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.SubscriptionService`
* **RPC៖** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload៖** `OnSymbolTickData`

## 💬 ចំណុចសំខាន់

* **វាជាអ្វី។** async generator ដែលផ្តល់ tick រាល់ពេលតម្លៃនៃ symbol ដែលបានជាវផ្លាស់ប្តូរ។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីឆ្លើយតបនឹងតម្លៃពេលវេលាពិត ជំនួសការស្ទង់មើល [quote](../3. Symbols_Quotes/quote.md)។
* **ពេលណាត្រូវប្រើ។** strategy ផ្ទាល់, ផ្ទាំងគ្រប់គ្រង, ការតាមដាន spread/តម្លៃ។ តែងតែគ្រប់គ្រងវាដោយ `cancellation_event`។

---

## 🎯 គោលបំណង

* bid/ask ផ្ទាល់តាម symbol
* ជាវ symbol ច្រើនក្នុង stream មួយ
* បញ្ឈប់ស្អាតតាម cancellation event

---

## ទម្រង់ហៅ Method

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារសំណើ៖**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**សារ Payload៖**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 ធាតុចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbols` | `list[str]` | symbol ដែលត្រូវជាវ។ |
| `cancellation_event` | asyncio.Event, ស្រេចចិត្ត | កំណត់ដើម្បីបញ្ឈប់ stream។ |

---

## ⬆️ ធាតុចេញ — async generator នៃ `OnSymbolTickData`

ធាតុនីមួយៗមាន `symbol_tick` (`OnSymbolMqlTickInfo`)៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `symbol` | `str` | ឈ្មោះ symbol |
| `bid` / `ask` | `float` | bid / ask បច្ចុប្បន្ន |
| `last` | `float` | តម្លៃចុងក្រោយ (ប្រសិនបើមានផ្តល់) |
| `volume` | `int` | បរិមាណ tick |
| `time` / `time_utc` | `datetime` | ពេលវេលា tick (ម៉ាស៊ីនមេ / UTC) |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ប្រើប្រាស់ដោយ `async for`។** ការធ្វើឡើងវិញនីមួយៗគឺ tick មួយសម្រាប់ symbol មួយក្នុងចំណោម symbol ដែលបានជាវ — ពិនិត្យ `tick.symbol` ដើម្បីបែងចែកពួកវា។
* **តែងតែបញ្ជូន `cancellation_event`** ហើយហៅ `.set()` ដើម្បីបញ្ឈប់ស្អាត បើមិនដូច្នោះ stream (និងរង្វិលជុំភ្ជាប់ឡើងវិញ) នៅតែដំណើរការ — មើល [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)។
* **ភ្ជាប់ឡើងវិញស្វ័យប្រវត្តិ។** ការដាច់ gRPC បណ្តោះអាសន្នត្រូវបានព្យាយាមឡើងវិញនៅខាងក្រោម; `async for` របស់អ្នកនៅតែផ្តល់ធាតុឆ្លងកាត់ការភ្ជាប់ឡើងវិញ។
* **គ្មាន tick នៅពេលទីផ្សារបិទ។** នៅចុងសប្តាហ៍/ថ្ងៃឈប់សម្រាក stream នៅបើក ប៉ុន្តែមិនផ្តល់អ្វី — ប្រើ timeout ដើម្បីកុំឱ្យរាំងជារៀងរហូត។
* **សម្រាប់តម្លៃម្តង** ប្រើ [quote](../3. Symbols_Quotes/quote.md); សម្រាប់ច្រើនក្នុងពេលតែមួយ [quote_many](../3. Symbols_Quotes/quote_many.md)។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) ស្ទ្រីម tick ចំនួន N រួចបញ្ឈប់

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) រក្សាតម្លៃចុងក្រោយតាម symbol

រក្សា dict រូបថតផ្ទាល់ដែលអ្នកអាចអានពីកន្លែងផ្សេង។

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # ដំណើរការរហូតដល់អ្នកហៅផ្ញើសញ្ញាបញ្ឈប់
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) ជូនដំណឹងពេលដល់កម្រិតតម្លៃ

បញ្ឈប់ stream ភ្លាមៗពេលគោលដៅត្រូវបានឈានដល់។

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} ឈានដល់ {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ ចំណុចគ្រោះថ្នាក់

* **គ្មានការលុបចោល = លេចធ្លាយ។** បើគ្មាន `cancellation_event` ដែលអ្នកកំណត់ stream និងរង្វិលជុំភ្ជាប់ឡើងវិញដំណើរការជារៀងរហូត។
* **រាំងនៅទីផ្សារស្ងាត់។** session បិទមិនផ្តល់ tick — រុំការប្រើប្រាស់ដោយ `asyncio.wait_for`/`asyncio.timeout`។
* **ការងារតាម tick ត្រូវលឿន។** ការដំណើរការធ្ងន់ក្នុងរង្វិលជុំធ្វើឱ្យ stream កកស្ទះ — ផ្ទេរទៅ queue/task។
* **បែងចែក symbol។** ជាមួយ symbol ច្រើន តែងតែបំបែកតាម `tick.symbol`។

---

## 🧪 ការណែនាំសាកល្បង

* **ទីផ្សារបើក។** ការជាវ symbol ដែលមានសាច់ប្រាក់ផ្តល់ tick ក្នុងមួយវិនាទី; `ask >= bid`។
* **បញ្ឈប់ស្អាត។** បន្ទាប់ពី `cancellation_event.set()` `async for` ចេញភ្លាមៗដោយមិនទុក task លេចធ្លាយ។
* **ផ្លូវ timeout។** នៅទីផ្សារបិទ `wait_for(..., timeout=5)` ត្រឡប់/បង្កើតកំហុស ជំនួសការព្យួរ។

---

## 📚 មើលផងដែរ

* [តម្លៃ Quote](../3. Symbols_Quotes/quote.md)
* [ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ](on_trade.md)
* [ការគ្រប់គ្រង gRPC Stream](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ត្រឡប់ទៅ៖** [Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ](Streaming_Methods.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
