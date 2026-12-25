# តម្លៃ tick និងទំហំ

> តម្លៃ tick, ទំហំ tick និងទំហំកិច្ចសន្យាតាម symbol — ទិន្នន័យចូលសម្រាប់គណនា P/L និងកំណត់ទំហំ position តាមហានិភ័យ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.tick_value_with_size(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.AccountHelper`
* **RPC៖** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload៖** `TickValueWithSizeData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** សម្រាប់ symbol ដែលបានស្នើនីមួយៗ៖ តម្លៃប្រាក់នៃ tick មួយ, ទំហំតម្លៃនៃ tick មួយ និងទំហំកិច្ចសន្យា (ឯកតាក្នុងមួយ lot)។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីបម្លែង pip ទៅជាប្រាក់ — ប្រាក់ក្នុងមួយ pip, ការប៉ាន់ស្មាន P/L និងកំណត់ទំហំ lot តាមហានិភ័យ។
* **ពេលណាត្រូវប្រើ។** ពេលគណនាទំហំ position ពីហានិភ័យជាដុល្លារ/ភាគរយ ឬវាយតម្លៃការផ្លាស់ទីតម្លៃ។

---

## 🎯 គោលបំណង

* តម្លៃ tick (ប្រាក់ក្នុងមួយ tick សម្រាប់ 1 lot)
* ទំហំ tick (ការប្រែប្រួលតម្លៃនៃ tick មួយ)
* ទំហំកិច្ចសន្យា (ឯកតាក្នុងមួយ lot)
* ស្រាល — មានតែលេខដែលត្រូវការសម្រាប់កំណត់ទំហំ

---

## ទម្រង់ហៅ

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**សារ payload៖**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // ប្រាក់ក្នុងមួយ tick, 1 lot
  double TradeTickSize = 4;       // ការប្រែប្រួលតម្លៃក្នុងមួយ tick
  double TradeContractSize = 5;   // ឯកតាក្នុងមួយ lot
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | symbol ដែលត្រូវសួរ ឧ. `["EURUSD", "XAUUSD"]`។ |
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `TickValueWithSizeData`

`infos` — បញ្ជី `SymbolTickValueWithSizeInfo`៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `symbolName` | `str` | ឈ្មោះ symbol (ចំណាំ camelCase) |
| `TradeTickValue` | `float` | តម្លៃប្រាក់នៃ tick មួយ សម្រាប់ 1 lot (ជារូបិយប័ណ្ណដាក់ប្រាក់) |
| `TradeTickSize` | `float` | ការប្រែប្រួលតម្លៃនៃ tick មួយ |
| `TradeContractSize` | `float` | ឯកតាក្នុងមួយ lot |
| `index` | `int` | ទីតាំងក្នុង request |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **នេះជាផ្នែករងនៃ [symbol_params_many](symbol_params_many.md)** ដែលត្រូវការសម្រាប់កំណត់ទំហំ — ប្រើវិធីនេះពេលអ្នកត្រូវការតែលេខ tick/កិច្ចសន្យាសម្រាប់ symbol ច្រើនក្នុងពេលតែមួយ។
* **ប្រាក់ក្នុងមួយ pip** = `TradeTickValue × (pip_size / TradeTickSize)` ដែល `pip_size` គឺ 10 × point លើ FX 5/3 ខ្ទង់ (យក `Point`/`Digits` ពី [symbol_params_many](symbol_params_many.md))។
* **ឈ្មោះវាលមានអក្សរធំតូចចម្រុះ។** `symbolName` ជា camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` ជា PascalCase។
* **តម្លៃគិតក្នុង 1 lot** ជារូបិយប័ណ្ណដាក់ប្រាក់របស់គណនី — គុណនឹងទំហំ lot របស់អ្នក។
* **MT4Sugar បង្កើតលើវិធីនេះ** សម្រាប់ `calc_lot_by_risk` / `calc_cash_risk`។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) តម្លៃ tick សម្រាប់កញ្ចប់ symbol

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} តម្លៃ_tick={i.TradeTickValue:.5f} "
              f"ទំហំ_tick={i.TradeTickSize:.5f} កិច្ចសន្យា={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) ប្រាក់ក្នុងមួយ pip

បម្លែងតម្លៃ tick ទៅជាតម្លៃក្នុងមួយ pip (ត្រូវការទំហំ pip របស់ symbol)។

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} ក្នុងមួយ pip សម្រាប់ {lots} lot")
    return value
```

### 3) ទំហំ lot តាមហានិភ័យ

កំណត់ទំហំ position ដើម្បីឱ្យការប៉ះ stop-loss ចំណាយចំនួនថេរ។

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # ក្នុងមួយ pip សម្រាប់ 1 lot
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # បង្គត់តាមជំហាន volume របស់ broker
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"ហានិភ័យ {risk_amount:.2f} @ SL {sl_pips} pip -> {lots:.2f} lot")
    return round(lots, 2)
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **វាលអក្សរធំតូចចម្រុះ។** `symbolName` (camelCase) ប៉ុន្តែ `TradeTickValue` (PascalCase) — ត្រូវឱ្យដូចគ្នាទាំងស្រុង។
* **ក្នុង 1 lot។** ចាំគុណតាមទំហំ lot; តម្លៃដើមសន្មតថា lot មួយ។
* **Pip និង tick។** Tick មិនស្មើ pip។ បម្លែងតាមទំហំ pip របស់ symbol (`Point`/`Digits` ពី [symbol_params_many](symbol_params_many.md))។
* **រូបិយប័ណ្ណដាក់ប្រាក់។** `TradeTickValue` មានរួចជារូបិយប័ណ្ណគណនី — មិនចាំបាច់បម្លែង FX ទេ។

---

## 🧪 ការណែនាំសាកល្បង

* **symbol ដែលស្គាល់។** សម្រាប់ EURUSD លើគណនី USD `TradeTickValue` ≈ 1.0 សម្រាប់ 1 lot នៅទំហំ tick 0.00001។
* **ជាក្រុម។** ការស្នើ symbol 3 ត្រឡប់ `infos` រហូតដល់ 3; ផ្គូផ្គងតាម `symbolName`។
* **ភាពសមហេតុផលនៃទំហំ។** `lot_for_risk(risk=50, sl_pips=50)` លើ EURUSD ត្រឡប់ប្រហែល 0.10 lot (≈ $1/pip) — កែតាមតម្លៃ tick ពិត។

---

## 📚 មើលផងដែរ

* [ប៉ារ៉ាម៉ែត្រ symbol](symbol_params_many.md)
* [បញ្ជី symbol](symbols.md)
* [សង្ខេបគណនី](../1. Account_Information/account_summary.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
