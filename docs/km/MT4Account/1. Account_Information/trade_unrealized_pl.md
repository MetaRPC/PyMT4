# តម្លៃខ្ពស់/ទាបបំផុតនៃ P/L មិនទាន់ទទួលស្គាល់

> សម្រាប់ order ដែលបើកនីមួយៗ **P/L អណ្តែតល្អបំផុត និងអាក្រក់បំផុត** ដែលវាធ្លាប់ដល់ (ព្រមទាំងពេលវេលា) — ទិន្នន័យចលនា MFE / MAE បែបបុរាណ។

**ព័ត៌មាន API៖**

* **API កម្រិតទាប៖** `MT4Account.trade_unrealized_pl(...)` (កំណត់ក្នុង `package/MetaRpcMT4/mt4_account.py`)
* **សេវា gRPC៖** `mt4_term_api.TradeStats`
* **RPC៖** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload៖** `TradeUnrealizedPLData`

## 💬 ចំណុចសំខាន់

* **អ្វីដែលវាជា។** តាម order ដែលបើក P/L អណ្តែតអំណោយផលអតិបរមា (`max_unrealized_pl`) និង P/L អណ្តែតមិនអំណោយផលអតិបរមា (`min_unrealized_pl`) ដែលដល់តាំងពីបើក នីមួយៗព្រមទាំងពេលវេលា។
* **ហេតុអ្វីត្រូវការ។** ការវិភាគ MFE/MAE — ការជួញដូររត់ទៅទិសអំណោយផលឆ្ងាយប៉ុណ្ណាមុនចេញ និងធ្លាក់ជ្រៅប៉ុណ្ណាមុនស្តារឡើងវិញ។
* **ពេលណាត្រូវប្រើ។** កែទីតាំង stop-loss / take-profit និងតក្ក trailing ពីឥរិយាបថពិត។

---

## 🎯 គោលបំណង

* មើលចំណេញកំពូលដែល order បើកនីមួយៗធ្លាប់ដល់ (MFE)
* មើល drawdown ជ្រៅបំផុតដែល order បើកនីមួយៗឆ្លងកាត់បាន (MAE)
* ពេលវេលានៃតម្លៃខ្ពស់/ទាបទាំងពីរ (ម៉ាស៊ីនមេ និង UTC)
* ជំរុញការសម្រេចចិត្ត SL/TP និង trailing ពីទិន្នន័យ

---

## ទម្រង់ហៅ

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**សារ Request៖**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ពេលចាប់ផ្តើម ISO-8601; ទទេ = ប្រវត្តិពេញ
  string from_utc = 2;   // ពេលចាប់ផ្តើម ISO-8601 ជា UTC
}
```

**សារ Payload៖**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // ពេលចំណេញដល់កំពូល
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — P/L អណ្តែតល្អបំផុត
  Timestamp min_unrealized_time = 6;      // ពេលខាតដល់ជម្រៅបំផុត
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — P/L អណ្តែតអាក្រក់បំផុត
}
```

---

## 🔽 ទិន្នន័យចូល

| ប៉ារ៉ាម៉ែត្រ | ប្រភេទ | ការពិពណ៌នា |
|-----------|------|-------------|
| `from_time` | datetime, ជាជម្រើស | ចំណុចចាប់ផ្តើមនៃចន្លោះពេល; ត្រូវបាន serialize ជាខ្សែអក្សរ ISO-8601។ លុបចោលដើម្បីយកប្រវត្តិពេញ។ |
| `deadline` | datetime, ជាជម្រើស | ពេលផុតកំណត់ UTC ដាច់ខាតសម្រាប់ការហៅ gRPC។ |
| `cancellation_event` | asyncio.Event, ជាជម្រើស | កំណត់ដើម្បីបោះបង់សំណើ។ |

---

## ⬆️ ទិន្នន័យចេញ — `TradeUnrealizedPLData`

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | មួយធាតុក្នុងមួយ order ដែលមានទិន្នន័យចលនា |

ធាតុ `TradeUnrealizedExtremaData` នីមួយៗ៖

| វាល | ប្រភេទ Python | ការពិពណ៌នា |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket នៃ order |
| `symbol` | `str` | និមិត្តសញ្ញា |
| `max_unrealized_pl` | `float` | **MFE** — P/L អណ្តែតខ្ពស់បំផុតដែលដល់ |
| `max_unrealized_time` / `_utc` | `datetime` | ពេល MFE កើតឡើង (ម៉ាស៊ីនមេ / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — P/L អណ្តែតទាបបំផុតដែលដល់ |
| `min_unrealized_time` / `_utc` | `datetime` | ពេល MAE កើតឡើង (ម៉ាស៊ីនមេ / UTC) |

---

## 🧩 កំណត់ចំណាំ និងគន្លឹះ

* **MFE និង MAE។** `max_unrealized_pl` គឺថាការជួញដូរល្អបានប៉ុណ្ណា (Maximum Favorable Excursion); `min_unrealized_pl` គឺថាវាអាក្រក់បានប៉ុណ្ណា (Maximum Adverse Excursion)។ ទាំងពីរជាតម្លៃ *អណ្តែត* ដែលឃើញពេល order បើក មិនមែនលទ្ធផលដែលបានទទួលស្គាល់ទេ។
* **ប្រើដើម្បីកំណត់ទំហំ stop។** បើអ្នកឈ្នះជាញឹកញាប់ធ្លាក់ដល់ −15 pip (MAE) មុនរត់បន្ត stop −10 pip តឹងពេក។ បើ MFE ខ្ពស់ជាងចំណុចចេញពិតឆ្ងាយ TP របស់អ្នកកំពុងទុកប្រាក់នៅលើតុ។
* **សញ្ញាសំខាន់។** `max_unrealized_pl` ជាញឹកញាប់ ≥ 0 និង `min_unrealized_pl` ជាញឹកញាប់ ≤ 0 ប៉ុន្តែការជួញដូរដែលមិនធ្លាប់ចំណេញអាចមាន MFE អវិជ្ជមាន — កុំសន្មតថាជាវិជ្ជមាន។
* **ពេលវេលាជា protobuf Timestamp** — បម្លែងដោយ `.ToDatetime()`។
* **`from_time` កំណត់សំណុំទិន្នន័យ**; លុបចោលដើម្បីយកអ្វីៗដែលមាន។

---

## 🔗 ឧទាហរណ៍ការប្រើ

### 1) តារាង MFE / MAE

បង្ហាញតាម order ថាវារត់ទៅទិសអំណោយផលឆ្ងាយប៉ុណ្ណា និងធ្លាក់ជ្រៅប៉ុណ្ណា។

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'Ticket លេខ':>10} {'និមិត្តសញ្ញា':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) stop របស់ខ្ញុំតឹងពេកឬ?

រកអ្នកឈ្នះដែលមុននេះធ្លាក់ទៅខាត — MAE របស់ពួកវាប្រាប់ចម្ងាយ stop ដែលពួកវាត្រូវការពិត។

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # ជ្រៅបំផុតមុន
    print(f"{len(deep)} order ធ្លាក់ក្រោម {threshold:.2f} មុននេះ៖")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} នៅ {when:%Y-%m-%d %H:%M}")
```

### 3) ឧបករណ៍រកការប្រគល់ចំណេញវិញ

សម្គាល់ order ដែលដល់កំពូលច្បាស់ — បេក្ខភាពដែល trailing stop ឬ TP មុនអាចចាក់សោបានច្រើនជាង។

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: ដល់កំពូល {e.max_unrealized_pl:.2f} "
                  f"(អាក្រក់បំផុត {e.min_unrealized_pl:.2f}) — ពិនិត្យការចេញ/trailing")
```

---

## ⚠️ ចំណុចគួរប្រុងប្រយ័ត្ន

* **តែ order ដែលបើក។** តម្លៃខ្ពស់/ទាបទាំងនេះពិពណ៌នាដំណើរដល់ពេលនេះរបស់ order ដែលបើក; សម្រាប់លទ្ធផលការជួញដូរដែលបិទ ប្រើ [orders_history](../2. Orders_History/orders_history.md) ឬ [trade_stats](trade_stats.md)។
* **អណ្តែត មិនមែនបានទទួលស្គាល់។** MFE ខ្ពស់មិនមានន័យថាអ្នកបានទទួលវាទេ — នោះជាគោលបំណងនៃការពិនិត្យការប្រគល់ចំណេញវិញ។
* **ទទេពេលគ្មាន order បើក។** ពេលគ្មាន order បើក `extrema` ទទេ — ដោះស្រាយករណីសូន្យ។

---

## 🧪 ការណែនាំសាកល្បង

* **មាន order បើក។** `extrema` មិនទទេ; សម្រាប់ធាតុនីមួយៗ `max_unrealized_pl >= min_unrealized_pl`។
* **គណនីគ្មាន order បើក។** ត្រឡប់បញ្ជី `extrema` ទទេដោយគ្មានកំហុស។
* **ពិនិត្យពេលវេលា។** `min_unrealized_time` / `max_unrealized_time` បម្លែងជា datetime ដែលនៅក្រោយពេលបើករបស់ order។

---

## 📚 មើលផងដែរ

* [សង្ខេបគណនី](account_summary.md)
* [ស្ថិតិការជួញដូរ](trade_stats.md)
* [ខ្សែ equity](equity_history.md)
* [ស្ថិតិ + equity + ការជួញដូរ](trade_stats_equity_history.md)

* **ត្រឡប់ទៅ៖** [ព័ត៌មានគណនី — ទិដ្ឋភាពទូទៅ](Account_Information.Overview.md) · [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
