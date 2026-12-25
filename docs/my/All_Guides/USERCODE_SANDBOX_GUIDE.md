# User Code Sandbox လမ်းညွှန်

## ဤအရာက ဘာလဲ။

ဤသည်မှာ Python ဖြင့် စိတ်ကြိုက် MT4 trading ကုဒ်ရေးရန် **သင့် sandbox** ဖြစ်သည်။ ချိတ်ဆက်မှု setup ပြီးသားဖြစ်ပြီး သင်၏ trading logic ကိုသာ ထည့်ရန် လိုသည်။

## 🏁 အမြန်စတင်ရန်

1. **main.py ထဲသို့ ချိတ်ပြီးသား**
   - `examples/main.py` ကို ဖွင့်ပါ
   - အချက် **17** ("သင့် sandbox") ကို အသုံးပြုရန် အဆင်သင့်ဖြစ်သည်

2. **`examples/5_usercode/17_usercode.py` ကို ဖွင့်ပါ**
   - `run_user_code(account, service, sugar)` အတွင်း ကုဒ်ရေးပါ သို့မဟုတ် ဥပမာများ၏ comment ကို ဖြုတ်ပါ

3. **Run လုပ်ပါ:**
   ```bash
   cd examples
   python main.py usercode
   ```

ပြီးပါပြီ။ သင့်ကုဒ်သည် တည်ဆောက်ပြီးသား live MT4 ချိတ်ဆက်မှုဖြင့် အလုပ်လုပ်သည်။

## အသုံးပြုပုံ

Sandbox သည် `run_user_code(account, service, sugar)` အတွင်း အဆင်သင့် object သုံးခု ပေးသည်:

- `account` - အောက်ခြေအလွှာ gRPC client (`MT4Account`)
- `service` - typed facade (`MT4Service`)
- `sugar` - အပေါ်အလွှာ helper များ (`MT4Sugar`)

### ရွေးချယ်မှု ၁: ဥပမာတစ်ခု၏ comment ကို ဖြုတ်ပါ

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

အသက်ဝင်စေရန် `#` ကို ဖယ်ရုံသာ လိုသည်။

### ရွေးချယ်မှု ၂: ကိုယ်ပိုင်ကုဒ် ရေးပါ

```python
# =================================================================
# သင့်ကုဒ်ကို ဤနေရာတွင် ရေးပါ
# =================================================================

# သင့် trading strategy ကို ဤနေရာတွင် ရေးပါ...

# =================================================================
```

## ရရှိနိုင်သော command များ

```bash
# examples directory မှ
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## ကြိုတင်ပြင်ဆင်ပြီးသား အရာများ

+ **ချိတ်ဆက်မှု** - MT4 terminal ကို gRPC မှတစ်ဆင့် ချိတ်ဆက်ထားသည်
+ **Configuration** - `examples/0_common/settings.json` မှ ဖတ်ယူထားသည်
+ **account** - အောက်ခြေအလွှာ gRPC client (`MT4Account`)
+ **service** - typed facade (`MT4Service`)
+ **sugar** - အပေါ်အလွှာ Sugar API (`MT4Sugar`)
+ **async/await** - method အားလုံးသည် asynchronous ဖြစ်သည်

## 🧩 API အလွှာများကို ရောသုံးနိုင်ပါသလား။

**ရပါသည်။** object သုံးခုလုံးသည် ချိတ်ဆက်မှု တစ်ခုတည်းကို သုံးသည်:

```python
# အောက်ခြေအလွှာ (တိုက်ရိုက် gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# အလယ်အလွှာ (MT4Service) - facade မှတစ်ဆင့် protobuf object တူညီသည်
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# အပေါ်အလွှာ (MT4Sugar) - အဆင်ပြေသော helper များ
q = await sugar.last_quote("EURUSD")
```

- `account` - အပြည့်အဝ ထိန်းချုပ်ရန် (gRPC protobuf)
- `service` - MT4Account အပေါ်ရှိ typed facade
- `sugar` - အရိုးရှင်းဆုံး တစ်ကြောင်းခေါ်ဆိုမှုများအတွက်

## အမြန်ကိုးကားချက်

### အကောင့်အချက်အလက် ရယူခြင်း

```python
# အကောင့်အခြေအနေသည် account_summary() မှ လာသည် (protobuf object)
summary = await service.account_summary()
print(f"Balance: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Equity:  {summary.account_equity:.2f}")
print(f"အသုံးပြုနိုင်သော margin: {summary.account_margin_free:.2f}")
```

### လက်ရှိဈေးနှုန်း ရယူခြင်း

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Market order ဖွင့်ခြင်း

```python
# Sugar API (lots သည် keyword-only ဖြစ်သည်)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order ဖွင့်ပြီး: #{ticket}")
except Exception as e:
    print(f"Order မအောင်မြင်: {e}")

# SL/TP ကို pips ဖြင့် သတ်မှတ်ခြင်း
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Risk အပေါ်အခြေခံ၍ lot အရွယ်အစား (SL 50 pip ဖြင့် 2%)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Pending order ထားခြင်း

```python
# တိကျသောဈေးနှုန်းနှင့် SL/TP ကို pips ဖြင့် Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# တိကျသောဈေးနှုန်းဖြင့် Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# SL/TP တိကျသောဈေးနှုန်းများဖြင့် Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### ဖွင့်ထားသော order များ စာရင်းပြုခြင်း

```python
# Sugar API - dict စာရင်း ပြန်ပေးသည်
orders = await sugar.find_orders(symbol="EURUSD")
print(f"ဖွင့်ထားသော order များ: {len(orders)}")
for o in orders:
    print(o)

# Service API - အောက်ခြေအလွှာ protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, အမြတ်: {o.profit:.2f}")
```

### Order ပိတ်ခြင်း

```python
# သတ်မှတ်ထားသော order ကို ပိတ်ပါ (market) သို့မဟုတ် pending တစ်ခုကို ဖျက်ပါ
await sugar.close(ticket)

# symbol တစ်ခုအတွက် order အားလုံး ပိတ်ပါ
await sugar.close_all(symbol="EURUSD")

# order အားလုံး ပိတ်ပါ (symbol အားလုံး)
await sugar.close_all()

# Pending order များကိုသာ ပယ်ဖျက်ပါ
await sugar.cancel_pendings(symbol="EURUSD")
```

### Order ပြင်ဆင်ခြင်း

```python
# SL/TP ကို တိကျသောဈေးနှုန်းဖြင့် ပြင်ပါ
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# ဝင်ဈေးနှင့် ဆက်စပ်သော pips ဖြင့် SL/TP ပြင်ပါ
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Lot အရွယ်အစား တွက်ချက်ခြင်း

```python
# Risk အပေါ်အခြေခံ၍ lot အရွယ်အစား
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"SL 20 pip ဖြင့် risk 2% အတွက် lots: {lots:.2f}")

# ထို့နောက် ၎င်းကို သုံးပါ
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ အမှားကိုင်တွယ်ခြင်း

PyMT4 သည် မအောင်မြင်မှုများကို **Python exception** အဖြစ် ပြသည် (MT5 ကဲ့သို့ poll လုပ်ရန် `returned_code` မရှိပါ)။ Order helper များသည် အောင်မြင်ပါက **ticket နံပါတ်** ကို ပြန်ပေးသည်။

- ဆာဗာအမှားများတွင် `MT4Account` သည် `ApiExceptionMT4` ကို raise လုပ်သည်။ ချိတ်ဆက်မီ method ခေါ်ပါက `ConnectExceptionMT4` ကို raise လုပ်သည်။
- `MT4Sugar` သည် `MT4Error` ၏ subclass များ (`OrderRejected`, `ModifyRejected`, `ConnectivityError`, `RateLimitExceeded`) ကို raise လုပ်သည်။

### အကြံပြုထားသော ပုံစံ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Order ဖွင့်ပြီး: #{ticket}")
except OrderRejected as e:
    print(f"[X] Order ငြင်းပယ်ခံရ: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] အမှား: {e}")
```

## 📝 စာရွက်စာတမ်း

- [MT4Account API ကိုးကားချက်](../MT4Account/MT4Account.Master.Overview.md) - အောက်ခြေအလွှာ API (အဓိက method ၁၈ ခု)
- [MT4Service အကျဉ်းချုပ်](../MT4Service/MT4Service.Overview.md) - typed facade + trade helper များ
- [MT4Sugar ကိုးကားချက်](../MT4Sugar/MT4Sugar.Master.Overview.md) - အပေါ်အလွှာ Sugar API (method ~၆၀)
- [ENUMS အသုံးပြုမှု ကိုးကားချက်](ENUMS_USAGE_REFERENCE.md) - ENUM အားလုံးကို တစ်နေရာတည်းတွင်
- [Return Code ကိုးကားချက်](RETURN_CODES_REFERENCE.md) - အမှား / return code များ

## 🔑 Configuration

### settings.json

`examples/0_common/settings.json` ကို ပြင်ပါ:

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

### ပတ်ဝန်းကျင်ကိန်းရှင်များဖြင့် အစားထိုးခြင်း

`examples/0_common/demo_helpers.py` သည် ပတ်ဝန်းကျင်ကိန်းရှင် နှစ်ခု သတ်မှတ်ထားပါက ဖိုင်တန်ဖိုးများကို အစားထိုးသည် (CI အတွက် သို့မဟုတ် JSON မပြင်ဘဲ ဆာဗာပြောင်းရန် အသုံးဝင်သည်):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## အကြံပြုချက်များ

1. **ရိုးရှင်းစွာ စတင်ပါ** - တစ်ကြိမ်လျှင် ဥပမာတစ်ခု၏ comment ကိုသာ ဖြုတ်ပါ
2. **Sugar API ကို သုံးပါ** - `buy_market(..., sl_pips=, tp_pips=)` နှင့် `calc_lot_by_risk()` သည် အောက်ခြေအလွှာ ခေါ်ဆိုမှုများထက် ပိုလွယ်သည်
3. **Exception များကို ကိုင်တွယ်ပါ** - trading ခေါ်ဆိုမှုများကို `try/except` ဖြင့် ပတ်ပါ
4. **Demo တွင် စမ်းပါ** - အရင်ဆုံး demo account ပေါ်တွင် ရှိကြောင်း သေချာပါစေ
5. **စာရွက်စာတမ်း ဖတ်ပါ** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) သည် အမှားကုဒ်များကို ရှင်းပြသည်
6. **async/await ကို သုံးပါ** - method အားလုံးသည် asynchronous ဖြစ်သည်
7. **Type hint များ** - IDE autocomplete ကို အားကိုးပါ
8. **ဥပမာများကို ကြည့်ပါ** - `examples/` ဖိုလ်ဒါတွင် အလုပ်လုပ်သော ဥပမာ အစုံ ရှိသည်

## အဖြစ်များသော အမှားများ

[X] **await သုံးရန် မေ့ခြင်း**
```python
q = sugar.last_quote("EURUSD")  # await ကို မမေ့ပါနှင့်။
```

[+] **await ကို အမြဲသုံးပါ**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots ကို positional အဖြစ် ပို့ခြင်း**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots သည် keyword-only ဖြစ်သည်။
```

[+] **lots ကို keyword အဖြစ် ပို့ပါ**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **Exception များကို မကိုင်တွယ်ခြင်း**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except မရှိပါ။
```

[+] **Exception များကို အမြဲကိုင်တွယ်ပါ**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order ဖွင့်ပြီး: #{ticket}")
except Exception as e:
    print(f"အမှား: {e}")
```

## အကူအညီရယူခြင်း

- **Protobuf type များ**: protobuf အဓိပ္ပာယ်ဖွင့်ဆိုချက်အားလုံးအတွက် `package/MetaRpcMT4/` ဖိုလ်ဒါကို ကြည့်ပါ
- **အမှားကုဒ်များ**: [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) ကို ကြည့်ပါ
- **ဥပမာများ**: အလုပ်လုပ်သော ကုဒ်အတွက် `examples/` ဖိုလ်ဒါကို ကြည့်ပါ
- **API စာရွက်စာတမ်း**: API ကိုးကားချက် အပိုင်းကို ကြည့်ပါ

## ဥပမာ: Sandbox function အပြည့်အစုံ

ဤသည်မှာ `examples/5_usercode/17_usercode.py` အတွင်းရှိ အမှန်တကယ် `run_user_code(account, service, sugar)` ကို ပုံတူကူးထားခြင်းဖြစ်သည် — ချိတ်ဆက်မှုကို သင့်အတွက် ပြီးသားလုပ်ပေးထားသောကြောင့် logic ကိုသာ ထည့်ပါ:

```python
async def run_user_code(account, service, sugar):
    """သင့် sandbox။ `account`၊ `service`၊ `sugar` တို့သည် ချိတ်ဆက်ပြီး အဆင်သင့်ဖြစ်သည်။"""

    # အကောင့်အခြေအနေ
    try:
        summary = await service.account_summary()
        print(f"Balance: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"Balance အမှား: {e}")
        return

    # Risk အပေါ်အခြေခံ၍ lot အရွယ်အစား (SL 50 pip ဖြင့် 1%)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Lot အရွယ်အစား အမှား: {e}")
        return

    # SL/TP ကို pips ဖြင့် market order ဖွင့်ပါ
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Order ဖွင့်ပြီး: #{ticket}၊ {lots:.2f} lot")
    except Exception as e:
        print(f"Order အမှား: {e}")
        return

    print("Strategy လုပ်ဆောင်မှု ပြီးပါပြီ။")
```

**ပျော်ရွှင်စွာ ကုန်သွယ်ပါ။**
