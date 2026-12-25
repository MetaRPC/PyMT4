# ইউজার কোড স্যান্ডবক্স নির্দেশিকা

## এটি কী?

এটি Python-এ কাস্টম MT4 ট্রেডিং কোড লেখার **আপনার স্যান্ডবক্স**। সংযোগ সেটআপ ইতিমধ্যে হয়ে গেছে — আপনাকে শুধু আপনার ট্রেডিং লজিক যোগ করতে হবে!

## 🏁 দ্রুত শুরু

1. **ইতিমধ্যে main.py-এ যুক্ত**
   - `examples/main.py` খুলুন
   - এন্ট্রি **17** ("আপনার স্যান্ডবক্স") ব্যবহারের জন্য প্রস্তুত

2. **`examples/5_usercode/17_usercode.py` খুলুন**
   - `run_user_code(account, service, sugar)`-এর ভিতরে আপনার কোড লিখুন অথবা ভিতরের উদাহরণগুলোর কমেন্ট সরান

3. **চালান:**
   ```bash
   cd examples
   python main.py usercode
   ```

ব্যস! আপনার কোড ইতিমধ্যে প্রতিষ্ঠিত লাইভ MT4 সংযোগ দিয়ে চলে।

## কীভাবে ব্যবহার করবেন

স্যান্ডবক্স `run_user_code(account, service, sugar)`-এর ভিতরে তিনটি প্রস্তুত অবজেক্ট দেয়:

- `account` - লো-লেভেল gRPC ক্লায়েন্ট (`MT4Account`)
- `service` - টাইপযুক্ত facade (`MT4Service`)
- `sugar` - হাই-লেভেল হেল্পার (`MT4Sugar`)

### বিকল্প ১: একটি উদাহরণের কমেন্ট সরান

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

সক্রিয় করতে শুধু `#` সরান।

### বিকল্প ২: নিজের কোড লিখুন

```python
# =================================================================
# এখানে আপনার কোড
# =================================================================

# এখানে আপনার ট্রেডিং স্ট্র্যাটেজি...

# =================================================================
```

## উপলব্ধ কমান্ড

```bash
# examples ডিরেক্টরি থেকে
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## যা ইতিমধ্যে কনফিগার করা আছে

+ **সংযোগ** - gRPC-এর মাধ্যমে MT4 টার্মিনাল সংযুক্ত
+ **কনফিগারেশন** - `examples/0_common/settings.json` থেকে লোড করা
+ **account** - লো-লেভেল gRPC ক্লায়েন্ট (`MT4Account`)
+ **service** - টাইপযুক্ত facade (`MT4Service`)
+ **sugar** - হাই-লেভেল Sugar API (`MT4Sugar`)
+ **async/await** - সব method অ্যাসিঙ্ক্রোনাস

## 🧩 API স্তর মিশিয়ে ব্যবহার করা যায়?

**হ্যাঁ!** তিনটি অবজেক্টই একই সংযোগ ব্যবহার করে:

```python
# লো-লেভেল (সরাসরি gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# মিড-লেভেল (MT4Service) - একই protobuf অবজেক্ট, facade-এর মাধ্যমে
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# হাই-লেভেল (MT4Sugar) - সুবিধাজনক হেল্পার
q = await sugar.last_quote("EURUSD")
```

- `account` - পূর্ণ নিয়ন্ত্রণের জন্য (gRPC protobuf)
- `service` - MT4Account-এর ওপর টাইপযুক্ত facade
- `sugar` - সবচেয়ে সহজ এক-লাইনের কলের জন্য

## দ্রুত রেফারেন্স

### অ্যাকাউন্ট তথ্য নিন

```python
# অ্যাকাউন্টের অবস্থা account_summary() থেকে আসে (protobuf অবজেক্ট)
summary = await service.account_summary()
print(f"ব্যালেন্স: {summary.account_balance:.2f} {summary.account_currency}")
print(f"ইকুইটি:  {summary.account_equity:.2f}")
print(f"উপলব্ধ মার্জিন: {summary.account_margin_free:.2f}")
```

### বর্তমান দাম নিন

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### মার্কেট অর্ডার খুলুন

```python
# Sugar API (lots শুধু keyword হিসেবে)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"অর্ডার খোলা হয়েছে: #{ticket}")
except Exception as e:
    print(f"অর্ডার ব্যর্থ: {e}")

# পিপে SL/TP সহ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# ঝুঁকি অনুযায়ী লট সাইজ (৫০-পিপ SL সহ ২%)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### পেন্ডিং অর্ডার রাখুন

```python
# নির্দিষ্ট দাম এবং পিপে SL/TP সহ Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# নির্দিষ্ট দামসহ Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# SL/TP-এর নির্দিষ্ট দামসহ Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### খোলা অর্ডার তালিকাভুক্ত করুন

```python
# Sugar API - dict-এর একটি তালিকা ফেরত দেয়
orders = await sugar.find_orders(symbol="EURUSD")
print(f"খোলা অর্ডার: {len(orders)}")
for o in orders:
    print(o)

# Service API - লো-লেভেল protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} লট, লাভ: {o.profit:.2f}")
```

### অর্ডার বন্ধ করুন

```python
# নির্দিষ্ট অর্ডার বন্ধ করুন (মার্কেট) অথবা একটি পেন্ডিং মুছুন
await sugar.close(ticket)

# একটি সিম্বলের সব অর্ডার বন্ধ করুন
await sugar.close_all(symbol="EURUSD")

# সব অর্ডার বন্ধ করুন (সব সিম্বল)
await sugar.close_all()

# শুধু পেন্ডিং অর্ডার বাতিল করুন
await sugar.cancel_pendings(symbol="EURUSD")
```

### অর্ডার পরিবর্তন করুন

```python
# নির্দিষ্ট দাম দিয়ে SL/TP পরিবর্তন করুন
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# এন্ট্রির সাপেক্ষে পিপ দিয়ে SL/TP পরিবর্তন করুন
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### লট সাইজ হিসাব করুন

```python
# ঝুঁকি অনুযায়ী লট সাইজ
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"২০-পিপ SL সহ ২% ঝুঁকির জন্য লট: {lots:.2f}")

# তারপর সেটি ব্যবহার করুন
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ ত্রুটি হ্যান্ডলিং

PyMT4 ব্যর্থতা **Python exception** হিসেবে দেখায় (পোল করার মতো MT5-ধাঁচের
`returned_code` নেই)। অর্ডার হেল্পার সফল হলে **টিকেট নম্বর** ফেরত দেয়।

- সার্ভার ত্রুটিতে `MT4Account` `ApiExceptionMT4` তোলে; সংযোগের আগে
  কোনো method কল করলে `ConnectExceptionMT4` তোলে।
- `MT4Sugar` `MT4Error`-এর সাবক্লাস তোলে (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)।

### প্রস্তাবিত প্যাটার্ন

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] অর্ডার খোলা হয়েছে: #{ticket}")
except OrderRejected as e:
    print(f"[X] অর্ডার প্রত্যাখ্যাত: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] ত্রুটি: {e}")
```

## 📝 ডকুমেন্টেশন

- [MT4Account API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md) - লো-লেভেল API (১৮টি মূল method)
- [MT4Service ওভারভিউ](../MT4Service/MT4Service.Overview.md) - টাইপযুক্ত facade + ট্রেড হেল্পার
- [MT4Sugar রেফারেন্স](../MT4Sugar/MT4Sugar.Master.Overview.md) - হাই-লেভেল Sugar API (~৬০টি method)
- [ENUMS ব্যবহার রেফারেন্স](ENUMS_USAGE_REFERENCE.md) - সব ENUM এক জায়গায়
- [রিটার্ন কোড রেফারেন্স](RETURN_CODES_REFERENCE.md) - ত্রুটি / রিটার্ন কোড

## 🔑 কনফিগারেশন

### settings.json

`examples/0_common/settings.json` সম্পাদনা করুন:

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

### এনভায়রনমেন্ট ওভাররাইড

সেট করা থাকলে `examples/0_common/demo_helpers.py` দুটি এনভায়রনমেন্ট ভেরিয়েবলকে
ফাইলের মান ওভাররাইড করতে দেয় (CI-এর জন্য, অথবা JSON না বদলে সার্ভার বদলানোর জন্য সুবিধাজনক):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## টিপস

1. **সহজ থেকে শুরু করুন** - একবারে একটি উদাহরণের কমেন্ট সরান
2. **Sugar API ব্যবহার করুন** - `buy_market(..., sl_pips=, tp_pips=)` এবং `calc_lot_by_risk()` লো-লেভেল কলের চেয়ে সহজ
3. **exception হ্যান্ডেল করুন** - ট্রেডিং কলগুলো `try/except`-এ মুড়ে নিন
4. **ডেমোতে পরীক্ষা করুন** - আগে নিশ্চিত করুন আপনি ডেমো অ্যাকাউন্টে আছেন
5. **ডকুমেন্টেশন পড়ুন** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) ত্রুটি কোড ব্যাখ্যা করে
6. **async/await ব্যবহার করুন** - সব method অ্যাসিঙ্ক্রোনাস
7. **টাইপ হিন্ট** - IDE অটোকমপ্লিটের ওপর নির্ভর করুন
8. **উদাহরণ দেখুন** - `examples/` ফোল্ডারে চলমান উদাহরণের পূর্ণ সেট আছে

## সাধারণ ভুল

[X] **await ব্যবহার করতে ভুলে যাওয়া**
```python
q = sugar.last_quote("EURUSD")  # await ভুলবেন না!
```

[+] **সবসময় await ব্যবহার করুন**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots পজিশনালভাবে পাঠানো**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots শুধু keyword!
```

[+] **lots keyword হিসেবে পাঠান**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **exception হ্যান্ডেল না করা**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except নেই!
```

[+] **সবসময় exception হ্যান্ডেল করুন**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"অর্ডার খোলা হয়েছে: #{ticket}")
except Exception as e:
    print(f"ত্রুটি: {e}")
```

## সাহায্য পাওয়া

- **Protobuf টাইপ**: সব protobuf সংজ্ঞার জন্য `package/MetaRpcMT4/` ফোল্ডার দেখুন
- **ত্রুটি কোড**: [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) দেখুন
- **উদাহরণ**: চলমান কোডের জন্য `examples/` ফোল্ডার দেখুন
- **API ডকুমেন্টেশন**: API রেফারেন্স বিভাগ দেখুন

## উদাহরণ: সম্পূর্ণ স্যান্ডবক্স ফাংশন

এটি `examples/5_usercode/17_usercode.py`-এর আসল
`run_user_code(account, service, sugar)`-এর প্রতিফলন — সংযোগ আপনার জন্য ইতিমধ্যে হয়ে গেছে, তাই
আপনাকে শুধু লজিক যোগ করতে হবে:

```python
async def run_user_code(account, service, sugar):
    """আপনার স্যান্ডবক্স। `account`, `service`, `sugar` সংযুক্ত ও প্রস্তুত।"""

    # অ্যাকাউন্টের অবস্থা
    try:
        summary = await service.account_summary()
        print(f"ব্যালেন্স: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"ব্যালেন্স ত্রুটি: {e}")
        return

    # ঝুঁকি অনুযায়ী লট সাইজ (৫০-পিপ SL সহ ১%)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"লট-সাইজ ত্রুটি: {e}")
        return

    # পিপে SL/TP সহ মার্কেট অর্ডার খুলুন
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] অর্ডার খোলা হয়েছে: #{ticket}, {lots:.2f} লট সহ")
    except Exception as e:
        print(f"অর্ডার ত্রুটি: {e}")
        return

    print("স্ট্র্যাটেজি সম্পাদন সম্পন্ন!")
```

**শুভ ট্রেডিং!**
