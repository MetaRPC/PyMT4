# បញ្ជី symbol

> បញ្ជីពេញនៃ symbol ដែលមាននៅលើគណនី — ឈ្មោះ និងលេខសន្ទស្សន៍របស់ពួកវា។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.symbols(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.MarketInfo`
* **RPC៖** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload៖** `SymbolsData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** ឧបករណ៍ជួញដូរទាំងអស់ដែល broker បង្ហាញនៅលើគណនីនេះ ជាគូ `(name, index)`។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីស្វែងរក symbol ដែលអាចជួញដូរបានពេលដំណើរការ និងផ្ទៀងផ្ទាត់ការបញ្ចូលរបស់អ្នកប្រើ។
* **ពេលណាត្រូវប្រើ។** ពេលចាប់ផ្តើម, ពេលបង្កើតបញ្ជីជ្រើស symbol, ឬមុនពេលយក quote / ជួញដូរឈ្មោះដែលមិនស្គាល់។

---

## 🎯 គោលបំណង

* បញ្ជី symbol ពេញពី broker
* ផ្ទៀងផ្ទាត់ឈ្មោះ symbol មុនពេលប្រើ
* បង្កើតតារាងស្វែងរក (ឈ្មោះ → លេខសន្ទស្សន៍) សម្រាប់ការហៅផ្សេងទៀត

---

## ទម្រង់ហៅ

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message SymbolsRequest {
}
```

**សារ payload៖**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `SymbolsData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | symbol ទាំងអស់ដែលមាន |

`SymbolNameInfo` នីមួយៗ៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `symbol_name` | `str` | ឈ្មោះ symbol (ឧ. `"EURUSD"`) |
| `symbol_index` | `int` | លេខសន្ទស្សន៍ដែល broker កំណត់ |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ប្រុងប្រយ័ត្នឈ្មោះវាល។** វាលដដែលៗគឺ `SymbolNameInfos` (PascalCase) — ប្រើ `data.SymbolNameInfos` មិនមែន `symbol_name_infos` ទេ។
* **ឈ្មោះជារបស់ broker។** symbol អាចមានបច្ច័យ (`EURUSD.m`, `EURUSD-ECN`) — កុំសន្មតថា `"EURUSD"` ដោយគ្មានបច្ច័យមានជានិច្ច; ពិនិត្យបញ្ជី។
* **នេះជាបញ្ជីឧបករណ៍ មិនមែនច្បាប់ជួញដូរទេ។** សម្រាប់ដែនកំណត់ lot, ខ្ទង់ទសភាគ និងរបៀបជួញដូរ ប្រើ [symbol_params_many](symbol_params_many.md); សម្រាប់តម្លៃ ប្រើ [quote](quote.md)។
* **Market Watch។** broker ខ្លះតម្រូវឱ្យជ្រើស symbol មុនពេលយក quote — មើល [symbol_select](symbol_select.md)។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) រាយ និងរាប់

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"មាន {len(names)} symbol ឧ. {names[:8]}")
    return names
```

### 2) តើ symbol មានឬទេ (អនុញ្ញាតបច្ច័យ)?

ផ្ទៀងផ្ទាត់ symbol ដែលចង់បាន ដោយទទួលយកបច្ច័យរបស់ broker។

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # ប្រើឈ្មោះដំបូងដែលចាប់ផ្តើមដោយ symbol មូលដ្ឋាន
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"រកមិនឃើញ '{wanted}'; ប្រើ '{matches[0]}'")
        return matches[0]
    raise ValueError(f"គ្មាន symbol ដែលត្រូវនឹង {wanted!r}")
```

### 3) ផែនទីឈ្មោះ → លេខសន្ទស្សន៍

បង្កើតតារាងស្វែងរកដែលអាចប្រើឡើងវិញនៅកន្លែងផ្សេង។

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **ឈ្មោះវាលខុស។** ឈ្មោះត្រឹមត្រូវគឺ `SymbolNameInfos` (អក្សរ S ធំ និងពហុវចនៈ) — ជាប្រភព `AttributeError` ទូទៅ។
* **បច្ច័យ។** កុំសរសេរ `"EURUSD"` ជាប់ក្នុងកូដ; ដោះស្រាយឈ្មោះតាមបញ្ជីពិត ដើម្បីឱ្យដំណើរការជាមួយ broker ដែលប្រើបច្ច័យ។
* **មានតែបញ្ជីឧបករណ៍។** គ្មានតម្លៃ ឬច្បាប់ជួញដូរនៅទីនេះទេ — ភ្ជាប់ជាមួយ [quote](quote.md) / [symbol_params_many](symbol_params_many.md)។

---

## 🧪 ការណែនាំសាកល្បង

* **បញ្ជីមិនទទេ។** នៅលើគណនី demo ដែលបានភ្ជាប់ `SymbolNameInfos` មានធាតុច្រើន ហើយឈ្មោះមិនស្ទួន។
* **ការដោះស្រាយឈ្មោះ។** `resolve_symbol("EURUSD")` ត្រឡប់ឈ្មោះពិតដែលមានក្នុងបញ្ជី។
* **ភាពត្រឹមត្រូវនៃផែនទី។** ផែនទីឈ្មោះ→លេខសន្ទស្សន៍មានប្រវែងដូចបញ្ជី symbol (គ្មានឈ្មោះស្ទួន)។

---

## 📚 មើលផងដែរ

* [Quote ចុងក្រោយ](quote.md)
* [ប៉ារ៉ាម៉ែត្រ symbol](symbol_params_many.md)
* [ជ្រើស symbol (Market Watch)](symbol_select.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
