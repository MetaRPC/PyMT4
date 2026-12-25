# ប៉ារ៉ាម៉ែត្រ symbol

> សៀវភៅច្បាប់តាម symbol៖ ខ្ទង់ទសភាគ, ដែនកំណត់ lot, កម្រិត stops, តម្លៃ tick, របៀបជួញដូរ និងផ្សេងទៀត — សម្រាប់ symbol មួយ ឬទាំងអស់។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.symbol_params_many(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.AccountHelper`
* **RPC៖** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload៖** `SymbolParamsManyData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** លក្ខណៈជួញដូររបស់ symbol — លេខដែលអ្នកត្រូវការដើម្បីកំណត់ទំហំ, បង្គត់ និងផ្ទៀងផ្ទាត់ order។
* **ហេតុអ្វីត្រូវការ។** ដើម្បីធ្វើឱ្យ volume/តម្លៃស្តង់ដារ, គោរពចម្ងាយ stop អប្បបរមារបស់ broker និងគណនាប្រាក់ក្នុងមួយ pip។
* **ពេលណាត្រូវប្រើ។** មុនពេលកំណត់ទំហំ ឬផ្ញើ order; រក្សាទុកលទ្ធផល និងធ្វើបច្ចុប្បន្នភាពម្ដងម្កាល។

---

## 🎯 គោលបំណង

* Volume min / max / step / limit
* ខ្ទង់ទសភាគ និងទំហំ point (ភាពច្បាស់)
* កម្រិត stops និង freeze (ចម្ងាយ SL/TP អប្បបរមា)
* តម្លៃ tick / ទំហំ tick / ទំហំកិច្ចសន្យា (គណនា P/L)
* របៀបជួញដូរ, របៀបប្រតិបត្តិ, របៀបគណនា margin
* Swap, margin, រូបិយប័ណ្ណ base/profit/margin

---

## ទម្រង់ហៅ

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ request៖**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // symbol មួយ; លុបចោល/ទទេសម្រាប់ទាំងអស់
}
```

**សារ payload៖**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` មាន 67 វាល; វាលដែលពាក់ព័ន្ធនឹងការជួញដូរមានខាងក្រោម។

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `symbol_name` | str, ជាជម្រើស | កំណត់ត្រឹម symbol មួយ; លុបចោលសម្រាប់ symbol ទាំងអស់។ |
| `deadline` | datetime, ជាជម្រើស | ពេលកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់ request។ |

---

## ⬆️ ទិន្នន័យចេញ — `SymbolParamsManyData`

`symbol_infos` — បញ្ជី `SymbolParamsManyInfo`។ វាលសំខាន់ (ចំណាំឈ្មោះ PascalCase)៖

**អត្តសញ្ញាណ និងភាពច្បាស់**

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `SymbolName` | `str` | ឈ្មោះ symbol |
| `Digits` | `int` | ខ្ទង់ទសភាគនៃតម្លៃ |
| `Point` | `float` | ទំហំ point (ឧ. 0.00001) |
| `SymDescription` | `str` | ការពិពណ៌នាសម្រាប់មនុស្ស |
| `Path` | `str` | ផ្លូវ/ប្រភេទក្នុង Market Watch |

**ទំហំ volume (lot)**

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | lot អប្បបរមា / អតិបរមាក្នុងមួយ order |
| `VolumeStep` | `float` | ជំហាន lot |
| `VolumeLimit` | `float` | volume សរុបអតិបរមាក្នុងមួយ symbol (0 = គ្មាន) |

**ច្បាប់ជួញដូរ**

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | ចម្ងាយអប្បបរមា (points) សម្រាប់ SL/TP ពីតម្លៃ |
| `TradeFreezeLevel` | `int` | ចម្ងាយ freeze (points) នៅជិតតម្លៃ |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | អ្វីដែលអនុញ្ញាត (ពេញ / តែ long / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | គំរូប្រតិបត្តិ |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | របៀបគណនា margin |

**គណនា P/L និងថ្លៃ**

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | ប្រាក់ក្នុងមួយ tick សម្រាប់ 1 lot |
| `TradeTickSize` | `float` | ការប្រែប្រួលតម្លៃនៃ tick មួយ |
| `TradeContractSize` | `float` | ឯកតាក្នុងមួយ lot |
| `SwapLong` / `SwapShort` | `float` | អត្រា swap |
| `MarginInitial` | `float` | margin ដំបូងក្នុងមួយ lot |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | រូបិយប័ណ្ណរបស់ symbol |

**តម្លៃ** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) ក៏មានសម្រាប់ភាពងាយស្រួល។

---

## 🧱 enum ពាក់ព័ន្ធ (ពី proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — វាល `TradeMode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ការជួញដូរត្រូវបានបិទ |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | តែ long |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | តែ short |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | តែបិទ |
| `SYMBOL_TRADE_MODE_FULL` | 4 | សិទ្ធិពេញ |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — វាល `TradeExeMode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | ប្រតិបត្តិតាម request |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | ប្រតិបត្តិភ្លាមៗ |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | ប្រតិបត្តិ market |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | ប្រតិបត្តិតាមផ្សារ |

### `SP_ENUM_TRADE_CALC_MODE` — វាល `TradeCalcMode`

| ថេរ | តម្លៃ | អត្ថន័យ |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | គណនា margin Forex |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | គណនា margin Futures |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | គណនា margin CFD |

> ចូលប្រើតាម `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` ជាដើម។

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **ឈ្មោះវាល PascalCase។** វាលភាគច្រើនគឺ `Digits`, `Point`, `VolumeMin`, `TradeMode` — អក្សរធំដំបូង ខុសពី snake_case នៅកន្លែងផ្សេងក្នុង API។
* **កម្រិត stops ជា points មិនមែន pips។** `TradeStopsLevel` គឺជាចម្ងាយ SL/TP អប្បបរមាជា points — បម្លែងដោយ `Point` (ហើយចាំថា 1 pip = 10 points លើ symbol 5 ខ្ទង់)។
* **នេះជាប្រភពសម្រាប់ការធ្វើឱ្យស្តង់ដារ។** `VolumeMin/Max/Step` បង្គត់ lot; `Digits`/`Point` បង្គត់តម្លៃ។ `normalize_lot` / `normalize_price` របស់ MT4Sugar បង្កើតលើតម្លៃទាំងនេះ។
* **ស្នើមួយ ឬទាំងអស់។** បញ្ជូន `symbol_name` សម្រាប់ symbol មួយ; លុបចោលដើម្បីយកតារាងទាំងមូល (អាចធំ)។
* **រក្សាទុក។** តម្លៃទាំងនេះកម្រផ្លាស់ប្តូរក្នុងថ្ងៃ — យកម្តងហើយប្រើឡើងវិញ ធ្វើបច្ចុប្បន្នភាពម្ដងម្កាល។

---

## 🔗 ឧទាហរណ៍ប្រើប្រាស់

### 1) ធ្វើឱ្យ lot ស្តង់ដារតាមច្បាប់ broker

បង្គត់ volume ដែលចង់បានទៅក្នុងចន្លោះ `[min, max]` ដែលអនុញ្ញាត តាមជំហានត្រឹមត្រូវ។

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) តើ SL របស់ខ្ញុំឆ្ងាយពីតម្លៃគ្រប់គ្រាន់ឬទេ?

ផ្ទៀងផ្ទាត់ចម្ងាយ stop តាម `TradeStopsLevel` មុនពេលផ្ញើ order។

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL ជិតពេក៖ {sl_distance_price:.5f} < អប្បបរមា {min_distance:.5f}")
        return False
    return True
```

### 3) ប្រាក់ក្នុងមួយ pip សម្រាប់ lot មួយ

គណនាតម្លៃ P/L នៃ pip មួយសម្រាប់កំណត់ទំហំតាមហានិភ័យ។

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # pip = 10 points លើ symbol 5/3 ខ្ទង់ បើមិនដូច្នោះ 1 point
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} ក្នុងមួយ pip សម្រាប់ {lots} lot")
    return value
```

---

## ⚠️ បញ្ហាដែលត្រូវប្រុងប្រយ័ត្ន

* **PascalCase មិនមែន snake_case។** ប្រើ `info.VolumeMin` មិនមែន `info.volume_min` — ងាយបង្ក `AttributeError`។
* **Points និង pips។** `TradeStopsLevel`, `TradeFreezeLevel` និង `Point` ជា points; បម្លែងជា pips មុនពេលប្រៀបធៀបជាមួយ SL/TP ដែលគិតជា pip។
* **`TradeStopsLevel` អាចជា 0។** broker ខ្លះរាយការណ៍ 0 (គ្មានអប្បបរមា) — SL/TP អាចដាក់នៅទីណាក៏បាន ប៉ុន្តែនៅតែត្រូវធ្វើឱ្យស្តង់ដារតាម `Digits`។
* **Payload ធំសម្រាប់ "ទាំងអស់"។** ការលុបចោល `symbol_name` ត្រឡប់ symbol ទាំងអស់ — ស្នើមួយពេលអ្នកត្រូវការតែមួយ។

---

## 🧪 ការណែនាំសាកល្បង

* **symbol មួយ។** `symbol_params_many("EURUSD").symbol_infos` មានធាតុមួយជាមួយ `SymbolName == "EURUSD"`។
* **ការធ្វើឱ្យស្តង់ដារ។** `normalize_lot(..., 0.0234)` ត្រឡប់ពហុគុណនៃ `VolumeStep` ក្នុង `[VolumeMin, VolumeMax]`។
* **symbol ទាំងអស់។** ការលុបចោល `symbol_name` ត្រឡប់ធាតុច្រើន; នីមួយៗមាន `Digits` និង `VolumeStep` វិជ្ជមាន។

---

## 📚 មើលផងដែរ

* [តម្លៃ tick និងទំហំ](tick_value_with_size.md)
* [បញ្ជី symbol](symbols.md)
* [Quote ចុងក្រោយ](quote.md)

* **ត្រឡប់ទៅ៖** [Symbol និង Quote — ទិដ្ឋភាពទូទៅ](Symbols_Quotes.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅមេ](../MT4Account.Master.Overview.md)
