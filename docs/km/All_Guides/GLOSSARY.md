# សទ្ទានុក្រម PyMT4

> ពាក្យ និងគំនិតជាក់លាក់របស់គម្រោង។ សទ្ទានុក្រមនេះគ្របដណ្តប់ស្ថាបត្យកម្ម PyMT4 សមាសភាគ និងពាក្យស្វ័យប្រវត្តិកម្មការជួញដូរដែលប្រើនៅក្នុងមូលដ្ឋានកូដទាំងមូល។

---

## 🏗️ ពាក្យស្ថាបត្យកម្ម

### ស្ថាបត្យកម្មបីស្រទាប់

គំរូរចនាសម្ព័ន្ធស្នូលរបស់ PyMT4 ដែលមានកម្រិតអរូបីយកម្មបី៖

- **ស្រទាប់ទី ១ (MT4Account)៖** ការទំនាក់ទំនង gRPC កម្រិតទាបជាមួយ terminal MT4
- **ស្រទាប់ទី ២ (MT4Service)៖** facade មានប្រភេទនៅលើ MT4Account ជាមួយឧបករណ៍ជំនួយជួញដូរងាយស្រួល
- **ស្រទាប់ទី ៣ (MT4Sugar)៖** API កម្រិតខ្ពស់បែបមួយបន្ទាត់ ជាមួយគំរូដែលមានស្រាប់

---

### MT4Account

**🔹 ស្រទាប់ទី ១ - API កម្រិតទាប**

ស្រទាប់មូលដ្ឋានដែលផ្តល់ការចូលប្រើដោយផ្ទាល់ទៅ terminal MT4 តាមពិធីការ gRPC។

**លក្ខណៈសំខាន់៖**

- ការហៅ gRPC ដើមទៅ terminal MT4
- ភាពធន់នៃការតភ្ជាប់ដែលមានស្រាប់ ជាមួយការតភ្ជាប់ឡើងវិញដោយស្វ័យប្រវត្តិ (`execute_with_reconnect`)
- ធ្វើការជាមួយវត្ថុ protobuf Request/Response
- ការគ្រប់គ្រងពេញលេញ ភាពស្មុគស្មាញអតិបរមា
- **វិធីសាស្ត្រ API ស្នូល ១៨** (គណនី បញ្ជាទិញ ប្រវត្តិ និមិត្តសញ្ញា/តម្លៃ ការជួញដូរ ការផ្សាយបន្ត) បូកឧបករណ៍ជំនួយការតភ្ជាប់ និងស្ទ្រីម
- ត្រឡប់វត្ថុ protobuf Data
- ការគ្រប់គ្រងសម័យតាម GUID សម័យ terminal (`terminalInstanceGuid`)

**ពេលណាត្រូវប្រើ៖** អ្នកប្រើកម្រិតខ្ពស់ដែលត្រូវការការគ្រប់គ្រងលម្អិត ការរួមបញ្ចូលផ្ទាល់ខ្លួន ការសាងសង់ wrapper ផ្ទាល់ខ្លួន។

**ទីតាំង៖** `package/MetaRpcMT4/mt4_account.py` (~១២០០ បន្ទាត់)

**ឯកសារ៖** [ឯកសារយោង API MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 ស្រទាប់ទី ២ - facade មានប្រភេទ**

ស្រទាប់កណ្តាលដែលផ្តល់ហត្ថលេខាវិធីសាស្ត្រសាមញ្ញ ដោយគ្មានកូដគំរូ proto។

**លក្ខណៈសំខាន់៖**

- រុំ **ប្រតិបត្តិការ MT4Account ទាំង ១៨** មួយទល់មួយ (ឈ្មោះដូចគ្នា៖ `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- បន្ថែម **ឧបករណ៍ជំនួយជួញដូរ** ងាយស្រួល៖ `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` សម្រាប់តម្លៃលំនាំដើមនៃបញ្ជាទិញរួម
- បង្ហាញស្រទាប់កម្រិតខ្ពស់តាមលក្ខណៈ `service.sugar`
- គោលបំណងចម្បង៖ ស្រទាប់កណ្តាលស្ថាបត្យកម្មដែល MT4Sugar ត្រូវបានសាងសង់នៅលើ

**ពេលណាត្រូវប្រើ៖** ការសាងសង់យុទ្ធសាស្ត្រផ្ទាល់ខ្លួនដែលត្រូវការការគ្រប់គ្រងច្រើនជាង Sugar ប៉ុន្តែកូដគំរូតិចជាង MT4Account។

**ទីតាំង៖** `app/MT4Service.py` (~៩៨៥ បន្ទាត់)

**ឯកសារ៖** [ទិដ្ឋភាពទូទៅ MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 ស្រទាប់ទី ៣ - API ងាយស្រួល**

API កម្រិតខ្ពស់សម្រាប់ប្រតិបត្តិការជួញដូរទូទៅ។

**លក្ខណៈសំខាន់៖**

- ការគាំទ្រ async context-manager (`async with MT4Sugar(service) as sugar`)
- ឧបករណ៍ជំនួយដែលផ្តោតលើ pip មុន (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- ច្រកចូលបញ្ជាទិញរួម (`place_order`) ជាមួយតម្លៃលំនាំដើមឆ្លាតវៃ (`set_defaults` / `with_defaults`)
- ប្រតិបត្តិការមួយបន្ទាត់ និងអ្នកឃ្លាំមើលផ្ទៃខាងក្រោយ
- ការណែនាំប្រភេទនៅគ្រប់ទីកន្លែង
- **វិធីសាស្ត្រកម្រិតខ្ពស់ ~៦០**
- **ចំណុចចាប់ផ្តើមល្អបំផុត** សម្រាប់ករណីប្រើភាគច្រើន

**មុខងារសំខាន់៖**

- `buy_market(symbol, lots=...)` - មួយបន្ទាត់ដើម្បីបើកបញ្ជាទិញតាមទីផ្សារ
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - ការកំណត់ទំហំ lot ដោយស្វ័យប្រវត្តិតាមហានិភ័យ
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - បើកជាមួយ SL/TP គិតជា pip
- `set_trailing_stop(ticket, distance_pips=...)` - ការតាមដានបែបខាងម៉ាស៊ីនមេ
- `close_all(symbol=...)` - បិទជាក្រុម / ចាកចេញបន្ទាន់

**ពេលណាត្រូវប្រើ៖** ការអភិវឌ្ឍរហ័ស ការធ្វើគំរូដើម យុទ្ធសាស្ត្រសាមញ្ញ ស្គ្រីបរហ័ស។

**ទីតាំង៖** `app/MT4Sugar.py` (~២២៣០ បន្ទាត់)

**ឯកសារ៖** [ឯកសារយោង MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 គំនិតជាក់លាក់របស់ Python

### គំរូ Async/Await
គំរូកម្មវិធីអសមកាលដែលមានស្រាប់របស់ Python។

**វិធីសាស្ត្រទាំងអស់ក្នុង PyMT4 គឺ async៖**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # បង្កើត និងតភ្ជាប់
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # ត្រូវប្រើ 'await' សម្រាប់ប្រតិបត្តិការ async ទាំងអស់
    summary = await account.account_summary()
    print(f"សមតុល្យ៖ {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# ដំណើរការអនុគមន៍ async
asyncio.run(main())
```

**ហេតុអ្វីប្រើ async?**

- I/O មិនរារាំងសម្រាប់ការហៅ gRPC
- ដំណើរការល្អជាងសម្រាប់ប្រតិបត្តិការច្រើន
- អាចគ្រប់គ្រងទិន្នន័យស្ទ្រីមបានយ៉ាងមានប្រសិទ្ធភាព
- គំរូ Python ស្តង់ដារសម្រាប់ប្រតិបត្តិការបណ្តាញ

**ឯកសារ៖** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
ធុងទិន្នន័យមានរចនាសម្ព័ន្ធរបស់ Python។

**ស្រទាប់យុទ្ធសាស្ត្រប្រើ preset `@dataclass`** សម្រាប់ការកំណត់រចនាសម្ព័ន្ធស្អាត និងមានប្រភេទ៖
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> ទិន្នន័យគណនី (`account_summary`) ត្រឡប់មកជា **វត្ថុ protobuf** មិនមែន dataclass ទេ។
> ចូលប្រើវាលមានប្រភេទរបស់វាដោយផ្ទាល់៖

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**អត្ថប្រយោជន៍នៃ dataclass៖**

- ការណែនាំប្រភេទសម្រាប់ការបំពេញស្វ័យប្រវត្តិក្នុង IDE
- ការចូលប្រើគុណលក្ខណៈស្អាត (គ្មានសោ dict)
- `__repr__` និង `__eq__` ដោយស្វ័យប្រវត្តិ

---

### Async generator
វិធីរបស់ Python ដើម្បីផ្សាយទិន្នន័យជាស្ទ្រីមដោយអសមកាល។

**វិធីសាស្ត្រស្ទ្រីមកម្រិតទាបត្រឡប់ async generator៖**
```python
# ការស្ទ្រីមត្រឡប់ async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"តម្លៃទិញ៖ {tick.bid}, តម្លៃលក់៖ {tick.ask}")

    # អាចបញ្ឈប់បានគ្រប់ពេល
    if some_condition:
        break

# សម្អាតដោយស្វ័យប្រវត្តិនៅពេលរង្វិលជុំចេញ
```

**ច្បាប់សំខាន់៖**

- ប្រើ `async for` ដើម្បីទទួលទិន្នន័យ
- Generator ឈប់ដោយស្វ័យប្រវត្តិនៅពេលអ្នក break
- មិនចាំបាច់សម្អាតដោយដៃ

**ឧទាហរណ៍ជាមួយអស់ពេល៖**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("អស់ពេលដំណើរការ")
```

---

### ការអានស្ថានភាពគណនី
MT4Sugar **មិន** បង្ហាញសមតុល្យ/មូលធនសុទ្ធជាលក្ខណៈទេ។ ស្ថានភាពគណនីមកពី
`account_summary()` (តាម Service ឬ Account) ដែលត្រឡប់វត្ថុ protobuf៖

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

សម្រាប់តម្លៃផ្ទាល់ ប្រើឧបករណ៍ជំនួយតម្លៃរបស់ Sugar៖

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # គម្លាតគិតជា pip
```

---

### Context manager
គំរូរបស់ Python សម្រាប់ការសម្អាតធនធានដោយស្វ័យប្រវត្តិ។

**MT4Sugar គាំទ្រ `async with`៖**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# ប្រើ sugar ជាមួយ context manager
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# នៅតែណែនាំឱ្យសម្អាត channel ដោយដៃ
await account.channel.close()
```

**ហេតុអ្វីប្រើ context manager?**

- រចនាសម្ព័ន្ធកូដស្អាតជាង
- គំរូ Python ស្តង់ដារ
- ការប្រើធនធានក្នុងវិសាលភាព

**សំខាន់៖ ការសម្អាត channel ដោយដៃ**

`account.channel` គឺជាការតភ្ជាប់ gRPC ទៅ terminal MT4។ ហៅ `await account.channel.close()` ដើម្បី៖

- បិទការតភ្ជាប់ gRPC ជាប់លាប់
- ដោះលែងធនធានបណ្តាញ
- ការពារការលេចធ្លាយការតភ្ជាប់

**គំរូដែលណែនាំជាមួយការសម្អាតត្រឹមត្រូវ៖**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # ធ្វើការនៅទីនេះ
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # សម្អាតជានិច្ច
```

---

## 📦 គំនិតបច្ចេកទេស

### ការធ្វើឱ្យស្តង់ដារ
ការកែតម្រូវប៉ារ៉ាម៉ែត្រជួញដូរឱ្យស្របតាមតម្រូវការរបស់ broker។

**អ្វីដែលត្រូវបានធ្វើឱ្យស្តង់ដារ៖**

- **បរិមាណ (lot)៖** បង្គត់ទៅជំហានបរិមាណរបស់ broker (ឧ. ០.០១)
- **តម្លៃ៖** បង្គត់ទៅខ្ទង់/ទំហំ tick របស់និមិត្តសញ្ញា (ឧ. ៥ ខ្ទង់សម្រាប់ EURUSD)

**ក្នុង PyMT4៖** MT4Sugar បង្ហាញឧបករណ៍ជំនួយច្បាស់លាស់ ដូច្នេះអ្នកមិនចាំបាច់ទាយ៖

```python
# បង្គត់ទំហំ lot ទៅជំហានបរិមាណរបស់ broker
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# បង្គត់តម្លៃទៅខ្ទង់របស់និមិត្តសញ្ញា
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# ទំហំ point / pip សម្រាប់និមិត្តសញ្ញា
point = await sugar.point("EURUSD")       # ឧ. 0.00001 (broker ៥ ខ្ទង់)
pip   = await sugar.pip_size("EURUSD")    # ឧ. 0.0001
```

> `buy_market` / `buy_limit` / … ធ្វើឱ្យ lot និងតម្លៃស្តង់ដារនៅខាងក្នុង ដូច្នេះការធ្វើឱ្យស្តង់ដារដោយដៃ
> ចាំបាច់តែសម្រាប់ការគណនាផ្ទាល់ខ្លួនរបស់អ្នក។

---

### ការគណនា lot តាមហានិភ័យ
គណនាទំហំទីតាំងតាមហានិភ័យគណនី ជំនួសឱ្យទំហំ lot ថេរ។

**វិធីសាស្ត្រ (MT4Sugar)៖**

```python
# ទំហំ lot សម្រាប់ហានិភ័យ % និងចម្ងាយ SL គិតជា pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# បើកដោយប្រើ lot តាមហានិភ័យ
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# ហានិភ័យជារូបិយប័ណ្ណសម្រាប់ lot និងចម្ងាយ SL ដែលបានផ្តល់
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**ករណីប្រើ៖** ការគ្រប់គ្រងហានិភ័យស៊ីសង្វាក់គ្នានៅគ្រប់ការជួញដូរ។

---

### Point និង Pip
**Point៖** ចលនាតម្លៃតូចបំផុតសម្រាប់និមិត្តសញ្ញា (១ tick)។

**Pip៖** ឯកតា forex ប្រពៃណី (០.០០០១ សម្រាប់គូភាគច្រើន)។

**ទំនាក់ទំនង៖**

- **broker ៥ ខ្ទង់៖** ១ pip = ១០ point (EURUSD៖ 1.10000 → 1.10010 = ១ pip)
- **broker ៣ ខ្ទង់៖** ១ pip = ១០ point (USDJPY៖ 110.000 → 110.010 = ១ pip)

**ក្នុង PyMT4៖** MT4Sugar **ផ្តោតលើ pip មុន** — បម្លែងដោយឧបករណ៍ជំនួយ ជំនួសឱ្យការគណនាដោយដៃ៖

```python
# ទំហំ pip / ទំហំ point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# បម្លែង pip <-> ភាពខុសគ្នានៃតម្លៃដាច់ខាត
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### ការបើកបញ្ជាទិញតាម Pip
បើកបញ្ជាទិញជាមួយ SL/TP ដែលបង្ហាញជា pip (ស៊ាំសម្រាប់អ្នកជួញដូរ forex)។

**វិធីសាស្ត្រ (MT4Sugar)៖**

```python
# បញ្ជាទិញតាមទីផ្សារជាមួយ SL/TP គិតជា pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# បញ្ជាទិញរង់ចាំ៖ តម្លៃដាច់ខាត + SL/TP គិតជា pip
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> អ្នកក៏អាចបញ្ជូន `sl_price=` / `tp_price=` ដាច់ខាត ជំនួសឱ្យវ៉ារ្យង់ pip។

---

### Trailing Stop
Stop Loss ថាមវន្តដែលតាមតម្លៃក្នុងទិសនៃប្រាក់ចំណេញ។

**ក្នុង PyMT4៖** MT4Sugar ដំណើរការកម្មករតាមដានផ្ទៃខាងក្រោយឱ្យអ្នក៖

```python
# ចាប់ផ្តើមការតាមដាន៖ រក្សា SL ~២០ pip នៅពីក្រោយតម្លៃ ធ្វើបច្ចុប្បន្នភាពជាជំហាន ៥ pip
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# បញ្ឈប់ការតាមដាន ticket នោះ
await sugar.unset_trailing_stop(ticket)
```

**ករណីប្រើ៖** ចាក់សោប្រាក់ចំណេញនៅទីផ្សារដែលមាននិន្នាការ។

---

### Breakeven
ការផ្លាស់ Stop Loss ទៅ (ឬហួស) តម្លៃចូល ដើម្បីលុបហានិភ័យ។

**វិធីសាស្ត្រ (MT4Sugar)៖**
```python
# គណនាតម្លៃ breakeven ពីតម្លៃចូល (ឧបករណ៍ជំនួយសមកាល — គ្មាន await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# ផ្លាស់ SL ទៅ breakeven ដោយស្វ័យប្រវត្តិ នៅពេលបញ្ជាទិញមានប្រាក់ចំណេញគ្រប់គ្រាន់
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# ឬផ្លាស់ SL ទៅតម្លៃដាច់ខាតដោយដៃ
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### ការការពារហានិភ័យ (Hedging)
ការបើកបញ្ជាទិញផ្ទុយ ដើម្បីចាក់សោកម្រិតប្រាក់ចំណេញ/ខាតបច្ចុប្បន្ន។

**ការអនុវត្ត៖**
```python
# បញ្ជាទិញចម្បង
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... តម្លៃផ្លាស់ទីប្រឆាំងអ្នក ...

# ការការពារហានិភ័យ
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**ការព្រមាន៖** មិនមែន broker/បទប្បញ្ញត្តិទាំងអស់អនុញ្ញាត hedging ទេ។ broker សហរដ្ឋអាមេរិកជាទូទៅមិនគាំទ្រវា។

---

### បញ្ជាទិញរង់ចាំ
បញ្ជាទិញដែលប្រតិបត្តិដោយស្វ័យប្រវត្តិនៅពេលតម្លៃឈានដល់កម្រិតដែលបានបញ្ជាក់។

**ប្រភេទ៖**

- **BUY LIMIT៖** ទិញនៅតម្លៃក្រោមបច្ចុប្បន្ន (រំពឹងថានឹងថយក្រោយ បន្ទាប់មកឡើង)
- **SELL LIMIT៖** លក់នៅតម្លៃខាងលើបច្ចុប្បន្ន (រំពឹងថានឹងឡើង បន្ទាប់មកចុះ)
- **BUY STOP៖** ទិញនៅតម្លៃខាងលើបច្ចុប្បន្ន (ការទម្លុះឡើង)
- **SELL STOP៖** លក់នៅតម្លៃក្រោមបច្ចុប្បន្ន (ការទម្លុះចុះ)

**វិធីសាស្ត្រ (MT4Sugar)៖**
```python
# Buy limit ដោយគ្មាន SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit ជាមួយ SL/TP គិតជា pip
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop ជាមួយ SL/TP ដាច់ខាត
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# លុបបញ្ជាទិញរង់ចាំ (អាចច្រោះតាមនិមិត្តសញ្ញា/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 ពាក្យ gRPC និងពិធីការ

### gRPC
ក្របខ័ណ្ឌ RPC (Remote Procedure Call) ដំណើរការខ្ពស់ដែលប្រើ HTTP/2។

**ក្នុង PyMT4៖**

- ស្រទាប់ MT4Account ផ្ញើសំណើ gRPC ទៅច្រក MetaRPC
- គំរូ Request/Response សម្រាប់ប្រតិបត្តិការទាំងអស់
- Async/await សម្រាប់ការហៅមិនរារាំង

**ការរៀបចំការតភ្ជាប់៖**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**ឯកសារ៖** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - ទម្រង់សៀរៀលទិន្នន័យឯករាជ្យភាសារបស់ Google។

**ក្នុង PyMT4៖**

- វិធីសាស្ត្រ MT4Account ទាំងអស់ប្រើសារ protobuf Request/Response
- បង្កើតទៅក្នុងម៉ូឌុល `MetaRpcMT4.mt4_term_api_*_pb2`
- សៀរៀលគោលពីរមានប្រសិទ្ធភាព រចនាសម្ព័ន្ធសារមានសុវត្ថិភាពប្រភេទ

**ឧទាហរណ៍៖**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# តម្លៃ ENUM ស្ថិតនៅលើម៉ូឌុល pb2 ដែលបានបង្កើត
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account ត្រឡប់វត្ថុ protobuf Data។ MT4Service និង MT4Sugar ដោះផ្នែក
> ដែលអ្នកត្រូវការជាទូទៅទៅជាប្រភេទ Python ធម្មតា (float, int, dict, ticket int)។

---

### លេខកូដត្រឡប់ និងកំហុស
របៀបដែលការបរាជ័យនៃការជួញដូរបង្ហាញក្នុង PyMT4។

- **MT4Account** បង្កើត `ApiExceptionMT4` នៅពេលម៉ាស៊ីនមេត្រឡប់កំហុស និង
  `ConnectExceptionMT4` ប្រសិនបើអ្នកហៅវិធីសាស្ត្រមុនពេលតភ្ជាប់។
- **MT4Sugar** បង្កើតថ្នាក់រង `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) ជាមួយព័ត៌មានលម្អិតមានរចនាសម្ព័ន្ធ។
- ឧបករណ៍ជំនួយបញ្ជាទិញត្រឡប់ **លេខ ticket** (`int`) នៅពេលជោគជ័យ។

**ឧទាហរណ៍៖**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ការជួញដូរជោគជ័យ! Ticket៖ {ticket}")
except OrderRejected as e:
    print(f"បញ្ជាទិញត្រូវបានបដិសេធ៖ {e}")
except ApiExceptionMT4 as e:
    print(f"កំហុសម៉ាស៊ីនមេ៖ {e}")
```

**ឯកសារ៖** [ឯកសារយោងលេខកូដត្រឡប់](RETURN_CODES_REFERENCE.md)

---

### 📡 គំរូស្ទ្រីម
ស្ទ្រីមទិន្នន័យពេលវេលាពិត។

**កម្រិតទាប (async generator នៅលើ MT4Account)៖**
```python
# ស្ទ្រីមទិន្នន័យ tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"តម្លៃទិញ៖ {tick.bid}, តម្លៃលក់៖ {tick.ask}")
    if should_stop:
        break  # សម្អាតដោយស្វ័យប្រវត្តិ

# ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ
async for ev in account.on_trade():
    print(f"ប្រភេទ៖ {ev.type}")

# ស្ទ្រីមបច្ចុប្បន្នភាព P&L នៃបញ្ជាទិញបើក
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**កម្រិតខ្ពស់ (អ្នកឃ្លាំមើល callback នៅលើ MT4Sugar)៖**
```python
# ចុះឈ្មោះ callback; ត្រឡប់លេខសម្គាល់ការឃ្លាំមើល
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... ក្រោយមក ...
await sugar.unwatch(watch_id)
```

**ជាមួយអស់ពេល (Python 3.11+)៖**
```python
import asyncio

async with asyncio.timeout(60):  # អតិបរមា ៦០ វិនាទី
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**ឯកសារ៖** [ការគ្រប់គ្រងស្ទ្រីម gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ ពាក្យជួញដូរ

### ពាក្យជួញដូរមូលដ្ឋាន

គំនិតជួញដូរស្នូលដែលអ្នកជួញដូរគ្រប់រូបត្រូវយល់ មុនពេលធ្វើការជាមួយ MT4។

| ពាក្យ | ការពិពណ៌នា | ឧទាហរណ៍ / ព័ត៌មានលម្អិត |
|------|-------------|-------------------|
| **Bid** | តម្លៃដែល broker **ទិញ** ពីអ្នក (អ្នក **លក់** នៅ Bid) | EURUSD Bid: 1.10000 |
| **Ask** | តម្លៃដែល broker **លក់** ឱ្យអ្នក (អ្នក **ទិញ** នៅ Ask) | EURUSD Ask: 1.10002 |
| **Spread** | ភាពខុសគ្នារវាង Ask និង Bid (កម្រៃរបស់ broker) | Ask 1.10002 − Bid 1.10000 = គម្លាត ២ pip |
| **Long / Buy** | ការបើកបញ្ជាទិញ BUY (ចំណេញនៅពេលតម្លៃឡើង) | ទិញ EURUSD នៅ 1.10000 បិទនៅ 1.10050 = +៥០ pip |
| **Short / Sell** | ការបើកបញ្ជាទិញ SELL (ចំណេញនៅពេលតម្លៃចុះ) | លក់ EURUSD នៅ 1.10000 បិទនៅ 1.09950 = +៥០ pip |
| **Order** | ការជួញដូរនៅលើគណនី — តាមទីផ្សារ ឬរង់ចាំ (MT4 មានបញ្ជីបញ្ជាទិញតែមួយ) | BUY 0.1 lot EURUSD នៅ 1.10000 |
| **Market Order** | បញ្ជាទិញដែលប្រតិបត្តិភ្លាមៗនៅតម្លៃបច្ចុប្បន្ន | BUY EURUSD នៅតម្លៃ Ask បច្ចុប្បន្ន |
| **Pending Order** | បញ្ជាទិញដែលដំណើរការដោយស្វ័យប្រវត្តិនៅពេលតម្លៃឈានដល់កម្រិត | BUY LIMIT នៅ 1.09950 |
| **Lot / Volume** | ទំហំទីតាំង (១ lot = ១០០,០០០ ឯកតានៃរូបិយប័ណ្ណមូលដ្ឋាន) | 0.01 lot = ១,០០០ ឯកតា (micro lot) |
| **Stop Loss (SL)** | កម្រិតតម្លៃសម្រាប់ការចាកចេញកំណត់ការខាតដោយស្វ័យប្រវត្តិ | SL នៅ 1.09950 កំណត់ការខាតត្រឹម ៥០ pip |
| **Take Profit (TP)** | កម្រិតតម្លៃសម្រាប់ការចាកចេញយកប្រាក់ចំណេញដោយស្វ័យប្រវត្តិ | TP នៅ 1.10050 ចាក់សោប្រាក់ចំណេញ ៥០ pip |
| **Pip** | ឯកតាស្តង់ដារនៃចលនាតម្លៃ (០.០០០១ សម្រាប់ forex ភាគច្រើន) | EURUSD: 1.10000 → 1.10010 = ១ pip |
| **Point** | ចលនាតម្លៃតូចបំផុត (១ tick) | សម្រាប់ broker ៥ ខ្ទង់៖ ១ pip = ១០ point |
| **Leverage** | មូលធនខ្ចីពី broker (ឧ. 1:100) | ជាមួយ 1:100 គ្រប់គ្រង $100,000 ដោយ margin $1,000 |
| **Margin** | មូលនិធិដែលចាក់សោជាវត្ថុបញ្ចាំសម្រាប់បញ្ជាទិញបើក | 1 lot EURUSD នៅ 1:100 ≈ margin $1,000 |
| **Free Margin** | មូលនិធិដែលមានសម្រាប់បើកបញ្ជាទិញថ្មី | Equity − Margin |
| **Balance** | មូលនិធិគណនីដោយមិនគិតបញ្ជាទិញបើក | ប្រាក់ដាក់ដំបូង + P/L នៃការជួញដូរដែលបានបិទ |
| **Equity** | តម្លៃគណនីបច្ចុប្បន្ន (Balance ± P/L អណ្តែត) | Balance $10,000 + អណ្តែត $500 = Equity $10,500 |
| **Floating P/L** | ប្រាក់ចំណេញ/ខាតដែលមិនទាន់បានដឹងរបស់បញ្ជាទិញបើក | បញ្ជាទិញបច្ចុប្បន្ន +$50 (មិនទាន់បិទ) |
| **Margin Level** | សមាមាត្រ Equity ទៅ Margin (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | ការព្រមាននៅពេល Margin Level ធ្លាក់ក្រោមកម្រិត | broker ព្រមាននៅ Margin Level 100% |
| **Stop Out** | ការបិទដោយបង្ខំនៅពេល Margin Level ទាបខ្លាំង | broker បិទបញ្ជាទិញនៅ Margin Level ~50% |
| **Drawdown** | ការធ្លាក់ចុះពីសមតុល្យ/មូលធនសុទ្ធកំពូល | កំពូល $11,000 → $10,000 = drawdown $1,000 |
| **Slippage** | ភាពខុសគ្នារវាងតម្លៃរំពឹង និងតម្លៃប្រតិបត្តិ | ស្នើ 1.10000 បំពេញ 1.10003 = slippage ៣ pts |

**សំខាន់សម្រាប់ការប្រើ API៖**

```python
# តម្លៃ
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# ស្ថានភាពគណនី
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# បញ្ជាទិញបើក
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# បិទបញ្ជាទិញ
await sugar.close(buy_ticket)

# កែ SL/TP (តម្លៃដាច់ខាត)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### ចំនួនហានិភ័យ
ចំនួនគណនីដែលអ្នកសុខចិត្តប្រថុយ ប្រសិនបើ Stop Loss ត្រូវបានប៉ះ។

**ប្រើក្នុង៖**

```python
# ទំហំ lot សម្រាប់ហានិភ័យ ២% ជាមួយ SL ៥០ pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# បើកជាមួយ lot តាមហានិភ័យ
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### ការជួញដូរ Grid
យុទ្ធសាស្ត្រដែលដាក់បញ្ជាទិញរង់ចាំច្រើននៅចន្លោះស្មើគ្នាជុំវិញតម្លៃបច្ចុប្បន្ន។

**របៀបដែលវាដំណើរការ៖**

1. ដាក់បញ្ជាទិញ Buy Limit ក្រោមតម្លៃបច្ចុប្បន្ន (ឧ. រៀងរាល់ ២០ pip)
2. ដាក់បញ្ជាទិញ Sell Limit ខាងលើតម្លៃបច្ចុប្បន្ន (ឧ. រៀងរាល់ ២០ pip)
3. នៅពេលតម្លៃយោល បញ្ជាទិញដំណើរការ និងបិទនៅ TP
4. ដំណើរការល្អបំផុតនៅទីផ្សារដែលមានចន្លោះ

**ការអនុវត្ត៖**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit ក្រោម Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit ខាងលើ Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> គម្រោងភ្ជាប់ orchestrator `grid_dca` ដែលមានស្រាប់ — មើលឯកសារយុទ្ធសាស្ត្រ។

**ការព្រមាន៖** ភាពប្រែប្រួលខ្ពស់អាចធ្វើឱ្យបញ្ជាទិញច្រើនដំណើរការ ដែលបង្កើនការប៉ះពាល់។

---

### Scalping
យុទ្ធសាស្ត្រលឿនជាមួយប្រាក់ចំណេញតូច (៥–២៥ pip) និង stop តឹង (១០–២០ pip)។

**ការអនុវត្ត៖**
```python
# Scalp ជាមួយ SL ១០ pip, TP ១៥ pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### ការជួញដូរតាមព័ត៌មាន (OCO Straddle)
ការដាក់បញ្ជាទិញ stop នៅសងខាងនៃតម្លៃ មុនព្រឹត្តិការណ៍ព័ត៌មានសំខាន់។

**ការអនុវត្ត៖**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... បន្ទាប់ពីម្ខាងដំណើរការ លុបបញ្ជាទិញរង់ចាំដែលនៅសល់ ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> គម្រោងភ្ជាប់ orchestrator `oco_straddle` ដែលមានស្រាប់ — មើលឯកសារយុទ្ធសាស្ត្រ។

**ការព្រមាន៖** Slippage ក្នុងអំឡុងព័ត៌មានអាចធ្វើឱ្យបញ្ជាទិញទាំងពីរដំណើរការ។

---

### ដែនកំណត់បរិមាណ
ការរឹតបន្តឹងរបស់ broker លើទំហំបញ្ជាទិញ (អប្បបរមា / អតិបរមា / ជំហាន)។

**ក្នុង PyMT4៖** `normalize_lot` ដាក់តម្លៃណាមួយទៅក្នុងជួរ និងជំហានដែល broker អនុញ្ញាត៖

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

តម្លៃអប្បបរមា/អតិបរមា/ជំហានដើមមកពី `symbol_params_many` នៅកម្រិត MT4Account ប្រសិនបើអ្នក
ត្រូវការពួកវាច្បាស់លាស់។

---

## 🔑 ពាក្យកំណត់រចនាសម្ព័ន្ធ

### ឯកសារកំណត់
ឧទាហរណ៍អានការកំណត់ការតភ្ជាប់ពី `examples/0_common/settings.json`៖

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` ផ្ទុកឯកសារនេះ ហើយក៏គោរពអថេរបរិស្ថាន
ពីរដែលជំនួសឯកសារនៅពេលបានកំណត់៖

```bash
MRPC_API_KEY=mrpc_live_...        # ជំនួស api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # ជំនួស grpc_server
```

**ផ្ទុកក្នុង Python៖**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **កុំ commit ព័ត៌មានសម្ងាត់ពិត។** `settings.json` ដែលបាន commit ភ្ជាប់មកជាមួយ
> តម្លៃជំនួស; `.terminal_id` ត្រូវបាន git មិនអើពើ។

---

## ពាក្យឆ្លងសមាសភាគ

### ប្រតិបត្តិការជាក្រុម
ការប្រតិបត្តិសកម្មភាពលើបញ្ជាទិញច្រើនក្នុងពេលតែមួយ។

**វិធីសាស្ត្រ (MT4Sugar)៖**
```python
# បិទបញ្ជាទិញបើកទាំងអស់ (អាចច្រោះ)
await sugar.close_all()                    # ទាំងអស់
await sugar.close_all(symbol="EURUSD")     # តាមនិមិត្តសញ្ញា
await sugar.close_all(only_profit=True)    # តែដែលមានប្រាក់ចំណេញ

# លុបបញ្ជាទិញរង់ចាំ
await sugar.cancel_pendings(symbol="EURUSD")
```

**ករណីប្រើ៖** ការចាកចេញបន្ទាន់ ការសម្អាតចុងសម័យ ការកំណត់យុទ្ធសាស្ត្រឡើងវិញ។

---

### 📝 សំណួរប្រវត្តិ
ការទាញយកបញ្ជាទិញកន្លងមកសម្រាប់ការវិភាគ។

**កម្រិតទាប (MT4Account)៖**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**កម្រិតខ្ពស់ (MT4Sugar)៖**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**ករណីប្រើ៖** ការវិភាគដំណើរការ កំណត់ហេតុជួញដូរ ការផ្ទៀងផ្ទាត់យុទ្ធសាស្ត្រ។

---

### គម្រោងសម្រាប់ការសិក្សា

ឧទាហរណ៍ និងឧបករណ៍ជំនួយ PyMT4 គឺជាសម្ភារៈសិក្សា និងការបង្ហាញ API មិនមែនប្រព័ន្ធជួញដូរផលិតកម្មទេ។

**ផលប៉ះពាល់៖**

- សិក្សាកូដ និងគំរូ ✅
- កែសម្រាប់តម្រូវការរបស់អ្នក ✅
- សាកល្បងលើគណនី demo ✅
- ប្រើជាគំរូសម្រាប់យុទ្ធសាស្ត្ររបស់អ្នក ✅
- កុំប្រើដូចដែលមានជាមួយប្រាក់ពិត ❌
- កុំរំពឹងការគ្រប់គ្រងហានិភ័យកម្រិតផលិតកម្ម ❌

**ចងចាំ៖** ទាំងនេះជាឧទាហរណ៍សិក្សា មិនមែនប្រព័ន្ធផលិតកម្មដែលបានសាកល្បងក្នុងសមរភូមិទេ។

---

## គំរូជាក់លាក់របស់ Python

### ការគ្រប់គ្រង Exception
យន្តការគ្រប់គ្រងកំហុសរបស់ Python សម្រាប់កំហុស API។

**Exception ការតភ្ជាប់ / API៖**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"ការតភ្ជាប់បរាជ័យ៖ {e}")
except ApiExceptionMT4 as e:
    print(f"កំហុស API៖ {e}")
```

**កំហុសប្រតិបត្តិការជួញដូរ (ស្រទាប់ Sugar)៖**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"បានបើកបញ្ជាទិញ៖ ticket {ticket}")
except OrderRejected as e:
    print(f"បញ្ជាទិញត្រូវបានបដិសេធ៖ {e}")
except MT4Error as e:
    print(f"កំហុស SDK៖ {e}")
```

---

### ការណែនាំប្រភេទ
ការកំណត់ប្រភេទឋិតិវន្តស្រេចចិត្តរបស់ Python សម្រាប់ការគាំទ្រ IDE ល្អជាង។

**កូដ PyMT4 ទាំងអស់ប្រើការណែនាំប្រភេទ៖**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """បើកបញ្ជាទិញ BUY តាមទីផ្សារ។ ត្រឡប់លេខ ticket។"""
    ...
```

**អត្ថប្រយោជន៍៖**

- ការបំពេញស្វ័យប្រវត្តិក្នុង IDE
- ការពិនិត្យប្រភេទឋិតិវន្ត (mypy)
- ចាប់កំហុសមុនពេលដំណើរការ

---

### 🧱 Enum
ថេរដែលមានឈ្មោះសម្រាប់តម្លៃ protobuf។

**Enum របស់ PyMT4 ស្ថិតនៅលើម៉ូឌុល `mt4_term_api_*_pb2` ដែលបានបង្កើត៖**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# ប្រតិបត្តិការបញ្ជាទិញ (ប្រើដោយ order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# របៀបតម្រៀបប្រវត្តិ
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> នៅកម្រិត Sugar អ្នកកម្រប៉ះ enum ដោយផ្ទាល់ — អ្នកបញ្ជូន `"buy"` / `"sell"`,
> ចម្ងាយ pip និងតម្លៃ ហើយ SDK ផ្គូផ្គងពួកវាទៅតម្លៃ enum ត្រឹមត្រូវ។

**ឯកសារ៖** [ឯកសារយោងការប្រើ Enum](ENUMS_USAGE_REFERENCE.md)

---

## មើលផងដែរ

- **[ឯកសារយោង API MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - ឯកសារយោង API កម្រិតទាប
- **[ទិដ្ឋភាពទូទៅ MT4Service](../MT4Service/MT4Service.Overview.md)** - API facade មានប្រភេទ
- **[ឯកសារយោង MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API Sugar កម្រិតខ្ពស់
- **[ការគ្រប់គ្រងស្ទ្រីម gRPC](GRPC_STREAM_MANAGEMENT.md)** - មគ្គុទ្ទេសក៍ការជាវស្ទ្រីម
- **[ឯកសារយោងលេខកូដត្រឡប់](RETURN_CODES_REFERENCE.md)** - ឯកសារយោងលេខកូដត្រឡប់
- **[មគ្គុទ្ទេសក៍ប្រអប់ខ្សាច់កូដអ្នកប្រើ](USERCODE_SANDBOX_GUIDE.md)** - របៀបសរសេរកូដផ្ទាល់ខ្លួន
- **[គម្រោងដំបូងរបស់អ្នក](Your_First_Project.md)** - មគ្គុទ្ទេសក៍រៀបចំ និងចាប់ផ្តើមរហ័ស
- **[ឯកសារយោងការប្រើ Enum](ENUMS_USAGE_REFERENCE.md)** - enum ដែលមានទាំងអស់
- **[មគ្គុទ្ទេសក៍ Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - រុករកប្រភេទ protobuf

---

"ជួញដូរដោយសុវត្ថិភាព សរសេរកូដឱ្យស្អាត ហើយសូមឱ្យអនុគមន៍ async របស់អ្នក await បានយ៉ាងរលូនជានិច្ច។"
