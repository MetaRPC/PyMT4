# មគ្គុទ្ទេសក៍ប្រអប់សាកល្បងកូដអ្នកប្រើ

## នេះជាអ្វី?

នេះគឺជា**ប្រអប់សាកល្បងរបស់អ្នក** សម្រាប់សរសេរកូដជួញដូរ MT4 ផ្ទាល់ខ្លួនជា Python។ ការរៀបចំការភ្ជាប់បានធ្វើរួចហើយ អ្នកគ្រាន់តែបន្ថែមតក្កវិជ្ជាជួញដូររបស់អ្នក!

## 🏁 ចាប់ផ្តើមរហ័ស

1. **បានភ្ជាប់រួចក្នុង main.py**
   - បើក `examples/main.py`
   - ធាតុ **17** («ប្រអប់សាកល្បងរបស់អ្នក») រួចរាល់សម្រាប់ប្រើ

2. **បើក `examples/5_usercode/17_usercode.py`**
   - សរសេរកូដរបស់អ្នក ឬដកសញ្ញាមតិចេញពីឧទាហរណ៍ក្នុង `run_user_code(account, service, sugar)`

3. **ដំណើរការ៖**
   ```bash
   cd examples
   python main.py usercode
   ```

រួចហើយ! កូដរបស់អ្នកដំណើរការជាមួយការភ្ជាប់ MT4 ផ្ទាល់ដែលបានបង្កើតរួច។

## របៀបប្រើ

ប្រអប់សាកល្បងផ្តល់ឱ្យអ្នកនូវវត្ថុរួចរាល់បីក្នុង `run_user_code(account, service, sugar)`៖

- `account` - ម៉ាស៊ីនភ្ញៀវ gRPC កម្រិតទាប (`MT4Account`)
- `service` - facade មានប្រភេទ (`MT4Service`)
- `sugar` - ឧបករណ៍ជំនួយកម្រិតខ្ពស់ (`MT4Sugar`)

### ជម្រើសទី ១៖ ដកសញ្ញាមតិចេញពីឧទាហរណ៍

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

គ្រាន់តែលុប `#` ដើម្បីបើកដំណើរការ។

### ជម្រើសទី ២៖ សរសេរកូដផ្ទាល់ខ្លួន

```python
# =================================================================
# សរសេរកូដរបស់អ្នកនៅទីនេះ
# =================================================================

# យុទ្ធសាស្ត្រជួញដូររបស់អ្នកនៅទីនេះ...

# =================================================================
```

## ពាក្យបញ្ជាដែលមាន

```bash
# ពីថត examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## អ្វីដែលបានកំណត់រួចហើយ

+ **ការភ្ជាប់** - terminal MT4 បានភ្ជាប់តាម gRPC
+ **ការកំណត់រចនាសម្ព័ន្ធ** - ផ្ទុកពី `examples/0_common/settings.json`
+ **account** - ម៉ាស៊ីនភ្ញៀវ gRPC កម្រិតទាប (`MT4Account`)
+ **service** - facade មានប្រភេទ (`MT4Service`)
+ **sugar** - Sugar API កម្រិតខ្ពស់ (`MT4Sugar`)
+ **async/await** - method ទាំងអស់ជា asynchronous

## 🧩 តើខ្ញុំអាចលាយកម្រិត API បានទេ?

**បាន!** វត្ថុទាំងបីនិយាយទៅការភ្ជាប់តែមួយ៖

```python
# កម្រិតទាប (gRPC protobuf ផ្ទាល់)
summary = await account.account_summary()
balance_pb = summary.account_balance

# កម្រិតមធ្យម (MT4Service) - វត្ថុ protobuf ដូចគ្នា តាម facade
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# កម្រិតខ្ពស់ (MT4Sugar) - ឧបករណ៍ជំនួយងាយស្រួល
q = await sugar.last_quote("EURUSD")
```

- `account` - សម្រាប់ការគ្រប់គ្រងពេញលេញ (gRPC protobuf)
- `service` - facade មានប្រភេទលើ MT4Account
- `sugar` - សម្រាប់ការហៅមួយបន្ទាត់សាមញ្ញបំផុត

## ឯកសារយោងរហ័ស

### ទទួលព័ត៌មានគណនី

```python
# ស្ថានភាពគណនីមកពី account_summary() (វត្ថុ protobuf)
summary = await service.account_summary()
print(f"សមតុល្យ៖ {summary.account_balance:.2f} {summary.account_currency}")
print(f"មូលធនសុទ្ធ៖  {summary.account_equity:.2f}")
print(f"margin ដែលប្រើបាន៖ {summary.account_margin_free:.2f}")
```

### ទទួលតម្លៃបច្ចុប្បន្ន

```python
# API របស់ Sugar
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# API របស់ Service
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### បើក market order

```python
# Sugar API (lots ជា keyword-only)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"បានបើក order៖ #{ticket}")
except Exception as e:
    print(f"order បរាជ័យ៖ {e}")

# ជាមួយ SL/TP ជា pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# ទំហំ lot តាមហានិភ័យ (២% ជាមួយ SL ៥០ pip)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### ដាក់ pending order

```python
# Buy Limit ជាមួយតម្លៃដាច់ខាត និង SL/TP ជា pip
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop ជាមួយតម្លៃដាច់ខាត
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit ជាមួយតម្លៃ SL/TP ដាច់ខាត
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### បង្ហាញ order ដែលបើក

```python
# Sugar API - ត្រឡប់បញ្ជី dict
orders = await sugar.find_orders(symbol="EURUSD")
print(f"order ដែលបើក៖ {len(orders)}")
for o in orders:
    print(o)

# Service API - protobuf កម្រិតទាប
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, ចំណេញ៖ {o.profit:.2f}")
```

### បិទ order

```python
# បិទ order ជាក់លាក់ (market) ឬលុប pending
await sugar.close(ticket)

# បិទ order ទាំងអស់សម្រាប់ symbol មួយ
await sugar.close_all(symbol="EURUSD")

# បិទ order ទាំងអស់ (គ្រប់ symbol)
await sugar.close_all()

# លុបតែ pending order
await sugar.cancel_pendings(symbol="EURUSD")
```

### កែ order

```python
# កែ SL/TP តាមតម្លៃដាច់ខាត
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# កែ SL/TP ជា pip ធៀបនឹងតម្លៃចូល
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### គណនាទំហំ lot

```python
# ទំហំ lot តាមហានិភ័យ
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"lot សម្រាប់ហានិភ័យ ២% ជាមួយ SL ២០ pip៖ {lots:.2f}")

# បន្ទាប់មកប្រើវា
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ ការគ្រប់គ្រងកំហុស

PyMT4 បង្ហាញការបរាជ័យជា **Python exception** (គ្មាន `returned_code` បែប MT5
សម្រាប់ poll)។ ឧបករណ៍ជំនួយ order ត្រឡប់ **លេខ ticket** នៅពេលជោគជ័យ។

- `MT4Account` បោះ `ApiExceptionMT4` នៅពេលមានកំហុសម៉ាស៊ីនមេ និង `ConnectExceptionMT4`
  ប្រសិនបើអ្នកហៅ method មុនពេលភ្ជាប់។
- `MT4Sugar` បោះថ្នាក់រងរបស់ `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)។

### ទម្រង់ដែលណែនាំ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] បានបើក order៖ #{ticket}")
except OrderRejected as e:
    print(f"[X] order ត្រូវបានបដិសេធ៖ {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] កំហុស៖ {e}")
```

## 📝 ឯកសារ

- [ឯកសារយោង API របស់ MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API កម្រិតទាប (method ស្នូល ១៨)
- [ទិដ្ឋភាពទូទៅ MT4Service](../MT4Service/MT4Service.Overview.md) - facade មានប្រភេទ + ឧបករណ៍ជំនួយជួញដូរ
- [ឯកសារយោង MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - Sugar API កម្រិតខ្ពស់ (~៦០ method)
- [ឯកសារយោងការប្រើ ENUM](ENUMS_USAGE_REFERENCE.md) - ENUM ទាំងអស់នៅកន្លែងតែមួយ
- [ឯកសារយោងកូដត្រឡប់](RETURN_CODES_REFERENCE.md) - កូដកំហុស / កូដត្រឡប់

## 🔑 ការកំណត់រចនាសម្ព័ន្ធ

### settings.json

កែ `examples/0_common/settings.json`៖

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### ការជំនួសដោយអថេរបរិស្ថាន

`examples/0_common/demo_helpers.py` អនុញ្ញាតឱ្យអថេរបរិស្ថានពីរជំនួសឯកសារ
នៅពេលបានកំណត់ (ងាយស្រួលសម្រាប់ CI ឬប្តូរម៉ាស៊ីនមេដោយមិនកែ JSON)៖

```bash
# បរិស្ថាន Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# បរិស្ថាន Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## គន្លឹះ

1. **ចាប់ផ្តើមពីសាមញ្ញ** - ដកសញ្ញាមតិឧទាហរណ៍ម្តងមួយ
2. **ប្រើ Sugar API** - `buy_market(..., sl_pips=, tp_pips=)` និង `calc_lot_by_risk()` ងាយជាងការហៅកម្រិតទាប
3. **គ្រប់គ្រង exception** - រុំការហៅជួញដូរក្នុង `try/except`
4. **សាកល្បងលើ demo** - ត្រូវប្រាកដថាអ្នកនៅលើគណនី demo មុន
5. **អានឯកសារ** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) ពន្យល់កូដកំហុស
6. **ប្រើ async/await** - method ទាំងអស់ជា asynchronous
7. **ប្រើ type hint** - ពឹងផ្អែកលើការបំពេញស្វ័យប្រវត្តិរបស់ IDE
8. **ពិនិត្យឧទាហរណ៍** - ថត `examples/` មានឧទាហរណ៍ដែលដំណើរការបានពេញលេញ

## កំហុសទូទៅ

[X] **ភ្លេចប្រើ await**
```python
q = sugar.last_quote("EURUSD")  # កុំភ្លេច await!
```

[+] **តែងតែប្រើ await**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **បញ្ជូន lots ជាអាគុយម៉ង់ទីតាំង**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots ជា keyword-only!
```

[+] **បញ្ជូន lots ជា keyword**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **មិនគ្រប់គ្រង exception**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # គ្មាន try/except!
```

[+] **តែងតែគ្រប់គ្រង exception**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"បានបើក order៖ #{ticket}")
except Exception as e:
    print(f"កំហុស៖ {e}")
```

## ការទទួលជំនួយ

- **ប្រភេទ protobuf**៖ ពិនិត្យថត `package/MetaRpcMT4/` សម្រាប់និយមន័យ protobuf ទាំងអស់
- **កូដកំហុស**៖ មើល [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **ឧទាហរណ៍**៖ ពិនិត្យថត `examples/` សម្រាប់កូដដែលដំណើរការបាន
- **ឯកសារ API**៖ មើលផ្នែកឯកសារយោង API

## ឧទាហរណ៍៖ អនុគមន៍ប្រអប់សាកល្បងពេញលេញ

នេះឆ្លុះបញ្ចាំង `run_user_code(account, service, sugar)` ពិតក្នុង
`examples/5_usercode/17_usercode.py` — ការភ្ជាប់បានធ្វើរួចសម្រាប់អ្នក ដូច្នេះអ្នក
គ្រាន់តែបន្ថែមតក្កវិជ្ជា៖

```python
async def run_user_code(account, service, sugar):
    """ប្រអប់សាកល្បងរបស់អ្នក។ `account`, `service`, `sugar` បានភ្ជាប់ និងរួចរាល់។"""

    # ស្ថានភាពគណនី
    try:
        summary = await service.account_summary()
        print(f"សមតុល្យ៖ {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"កំហុសសមតុល្យ៖ {e}")
        return

    # ទំហំ lot តាមហានិភ័យ (១% ជាមួយ SL ៥០ pip)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"កំហុសទំហំ lot៖ {e}")
        return

    # បើក market order ជាមួយ SL/TP ជា pip
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] បានបើក order៖ #{ticket} ជាមួយ {lots:.2f} lot")
    except Exception as e:
        print(f"កំហុស order៖ {e}")
        return

    print("ការប្រតិបត្តិយុទ្ធសាស្ត្របានបញ្ចប់!")
```

**សូមជួញដូរដោយរីករាយ!**
