# ជ្រើស symbol (Market Watch)

> បន្ថែម symbol ទៅ Market Watch ឬដកចេញពីវា។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.symbol_select(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.MarketInfo`
* **RPC៖** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload៖** `SymbolSelectData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** បើក/បិទ symbol ក្នុង Market Watch របស់ terminal (select = បន្ថែម, deselect = ដកចេញ)។
* **ហេតុអ្វីត្រូវការ។** broker ខ្លះមិនផ្តល់ quote ឬអនុញ្ញាតជួញដូរ symbol រហូតដល់វាត្រូវបានជ្រើស។
* **ពេលណាត្រូវប្រើ។** មុនពេលយក quote / ជួញដូរ symbol ដែលអាចមិនទាន់ស្ថិតក្នុង Market Watch។

---

## 🎯 គោលបំណង

* បន្ថែម symbol ទៅ Market Watch
* ដក symbol ចេញពី Market Watch
* បញ្ជាក់ប្រតិបត្តិការតាម `success`

---

## ទម្រង់ហៅ

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = បន្ថែមទៅ Market Watch, False = ដកចេញ
}
```

**សារ payload៖**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbol` | `str` | ឈ្មោះ symbol។ |
| `select` | `bool` | `True` ដើម្បីបន្ថែមទៅ Market Watch, `False` ដើម្បីដកចេញ។ លំនាំដើម `True`។ |
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `SymbolSelectData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `success` | `bool` | True ប្រសិនបើការជ្រើស/ដកការជ្រើសត្រូវបានអនុវត្ត |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ជ្រើសមុនពេលយក quote / ជួញដូរ** symbol ដែលមិនស្ថិតក្នុង Market Watch — broker ខ្លះបដិសេធទិន្នន័យ/order សម្រាប់ symbol ដែលមិនបានជ្រើស។
* **ដកការជ្រើសដើម្បីរៀបចំ** (`select=False`) ប៉ុន្តែកុំដក symbol ដែលនៅមាន order បើក ឬ subscription សកម្ម។
* **ស្ទើរតែ idempotent។** ការជ្រើស symbol ដែលបានជ្រើសរួច ត្រឡប់ `success=True`។
* **ផ្ទៀងផ្ទាត់ឈ្មោះមុន** ដោយ [symbols](symbols.md) — ការជ្រើស symbol ដែលមិនមាននឹងបរាជ័យ។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) ធានាថា symbol រួចរាល់ប្រើ

អនុគមន៍ជំនួយដែលហៅមុនពេលយក quote / ជួញដូរ symbol ដែលមិនស្គាល់។

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"មិនអាចជ្រើស {symbol}")
    return res.success

# របៀបប្រើ៖
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) បន្ថែមរួចដកចេញ

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask} (តម្លៃផ្ទាល់)")
    await account.symbol_select(symbol, False)   # រៀបចំឡើងវិញ
```

### 3) រៀបចំ watchlist

ជ្រើសអ្វីៗដែល strategy ត្រូវការជាមុន។

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("ជ្រើសមិនបាន៖", missing)
    return ok
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **symbol មិនត្រឹមត្រូវ។** ការជ្រើសឈ្មោះដែលមិនមាននៅលើគណនីនឹងបរាជ័យ (ឬបង្កើតកំហុស) — ដោះស្រាយឈ្មោះតាម [symbols](symbols.md) មុន។
* **កុំដកការជ្រើស symbol សកម្ម។** ការដក symbol ដែលមាន order បើក ឬលំហូរផ្ទាល់អាចរំខានពួកវា។
* **ការជ្រើសមិនធានាទិន្នន័យ។** `success=True` មានន័យថាវាស្ថិតក្នុង Market Watch; quote ដំបូងអាចនៅយឺតបន្តិចពេលទិន្នន័យកំពុងបំពេញ។

---

## 🧪 ការណែនាំសាកល្បង

* **ជ្រើស symbol ត្រឹមត្រូវ។** ត្រឡប់ `success=True`; ការហៅ [quote](quote.md) បន្ទាប់ដំណើរការ។
* **ដកការជ្រើស។** `select=False` ត្រឡប់ `success=True` សម្រាប់ symbol ដែលបានជ្រើស។
* **ឈ្មោះមិនត្រឹមត្រូវ។** symbol ក្លែងក្លាយត្រឡប់ `success=False` ឬបង្កើត `ApiExceptionMT4`។

---

## 📚 មើលផងដែរ

* [បញ្ជី symbol](symbols.md)
* [Quote ចុងក្រោយ](quote.md)
* [ប៉ារ៉ាម៉ែត្រ symbol](symbol_params_many.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
