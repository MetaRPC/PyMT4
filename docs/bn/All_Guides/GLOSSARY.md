# PyMT4 শব্দকোষ

> প্রজেক্ট-নির্দিষ্ট পরিভাষা ও ধারণা। এই শব্দকোষে PyMT4-এর আর্কিটেকচার, কম্পোনেন্ট এবং কোডবেসজুড়ে ব্যবহৃত ট্রেডিং অটোমেশনের পরিভাষা আছে।

---

## 🏗️ আর্কিটেকচার পরিভাষা

### তিন-স্তরের আর্কিটেকচার

PyMT4-এর মূল ডিজাইন প্যাটার্ন, তিনটি অ্যাবস্ট্রাকশন স্তরসহ:

- **স্তর ১ (MT4Account):** MT4 টার্মিনালের সঙ্গে লো-লেভেল gRPC যোগাযোগ
- **স্তর ২ (MT4Service):** MT4Account-এর ওপর টাইপড facade, সুবিধাজনক ট্রেড helperসহ
- **স্তর ৩ (MT4Sugar):** তৈরি প্যাটার্নসহ হাই-লেভেল এক-লাইনের API

---

### MT4Account

**🔹 স্তর ১ - লো-লেভেল API**

gRPC প্রোটোকলের মাধ্যমে MT4 টার্মিনালে সরাসরি অ্যাক্সেস দেওয়া বেস স্তর।

**মূল বৈশিষ্ট্য:**

- MT4 টার্মিনালে সরাসরি (raw) gRPC কল
- স্বয়ংক্রিয় পুনঃসংযোগসহ অন্তর্নির্মিত সংযোগ স্থিতিশীলতা (`execute_with_reconnect`)
- protobuf Request/Response অবজেক্ট নিয়ে কাজ করে
- পূর্ণ নিয়ন্ত্রণ, সর্বোচ্চ জটিলতা
- **১৮টি মূল API method** (অ্যাকাউন্ট, অর্ডার, হিস্টরি, সিম্বল/কোট, ট্রেডিং, স্ট্রিমিং) এবং সংযোগ ও স্ট্রিম helper
- protobuf Data অবজেক্ট ফেরত দেয়
- টার্মিনাল সেশন GUID (`terminalInstanceGuid`) দিয়ে সেশন ব্যবস্থাপনা

**কখন ব্যবহার করবেন:** যাঁদের সূক্ষ্ম নিয়ন্ত্রণ, কাস্টম ইন্টিগ্রেশন বা কাস্টম wrapper তৈরি দরকার—এমন অভিজ্ঞ ব্যবহারকারী।

**অবস্থান:** `package/MetaRpcMT4/mt4_account.py` (~১২০০ লাইন)

**ডকুমেন্টেশন:** [MT4Account API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 স্তর ২ - টাইপড facade**

মধ্যবর্তী স্তর, যা proto boilerplate ছাড়াই সরলীকৃত method সিগনেচার দেয়।

**মূল বৈশিষ্ট্য:**

- **MT4Account-এর সব ১৮টি অপারেশন** এক-এক করে মোড়ায় (একই নাম: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- সুবিধাজনক **ট্রেড helper** যোগ করে: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- শেয়ার করা অর্ডার default-এর জন্য `order_send_with_defaults` / `set_trade_defaults`
- `service.sugar` প্রপার্টির মাধ্যমে হাই-লেভেল স্তর উন্মুক্ত করে
- মূল উদ্দেশ্য: আর্কিটেকচারাল মিডলওয়্যার স্তর, যার ওপর MT4Sugar তৈরি

**কখন ব্যবহার করবেন:** কাস্টম স্ট্র্যাটেজি তৈরি করতে, যেখানে Sugar-এর চেয়ে বেশি নিয়ন্ত্রণ দরকার কিন্তু MT4Account-এর চেয়ে কম boilerplate চাই।

**অবস্থান:** `app/MT4Service.py` (~৯৮৫ লাইন)

**ডকুমেন্টেশন:** [MT4Service ওভারভিউ](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 স্তর ৩ - সুবিধাজনক API**

সাধারণ ট্রেডিং অপারেশনের জন্য হাই-লেভেল API।

**মূল বৈশিষ্ট্য:**

- Async context-manager সাপোর্ট (`async with MT4Sugar(service) as sugar`)
- পিপ-প্রথম helper (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- একীভূত অর্ডার এন্ট্রি (`place_order`), বুদ্ধিমান defaultসহ (`set_defaults` / `with_defaults`)
- এক লাইনের অপারেশন ও ব্যাকগ্রাউন্ড watcher
- সব জায়গায় type hint
- **~৬০টি হাই-লেভেল method**
- বেশিরভাগ ব্যবহারের জন্য **সেরা শুরুর জায়গা**

**মূল ফিচার:**

- `buy_market(symbol, lots=...)` - এক লাইনে মার্কেট অর্ডার খোলা
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - ঝুঁকি অনুযায়ী স্বয়ংক্রিয় লট সাইজ
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - পিপে SL/TP দিয়ে খোলা
- `set_trailing_stop(ticket, distance_pips=...)` - সার্ভার-সাইড ধাঁচের ট্রেইলিং
- `close_all(symbol=...)` - একসঙ্গে বন্ধ / জরুরি প্রস্থান

**কখন ব্যবহার করবেন:** দ্রুত ডেভেলপমেন্ট, প্রোটোটাইপিং, সহজ স্ট্র্যাটেজি, দ্রুত স্ক্রিপ্ট।

**অবস্থান:** `app/MT4Sugar.py` (~২২৩০ লাইন)

**ডকুমেন্টেশন:** [MT4Sugar রেফারেন্স](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python-নির্দিষ্ট ধারণা

### Async/Await প্যাটার্ন
Python-এর অন্তর্নির্মিত অ্যাসিঙ্ক্রোনাস প্রোগ্রামিং মডেল।

**PyMT4-এর সব method async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # তৈরি করুন ও সংযোগ করুন
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # সব async অপারেশনে 'await' ব্যবহার করতে হবে
    summary = await account.account_summary()
    print(f"ব্যালেন্স: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# async ফাংশন চালান
asyncio.run(main())
```

**কেন async?**

- gRPC কলের জন্য নন-ব্লকিং I/O
- একাধিক অপারেশনে ভালো পারফরম্যান্স
- স্ট্রিমিং ডেটা দক্ষভাবে সামলাতে পারে
- নেটওয়ার্ক অপারেশনের জন্য Python-এর স্ট্যান্ডার্ড প্যাটার্ন

**ডকুমেন্টেশন:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
Python-এর কাঠামোবদ্ধ ডেটা কন্টেইনার।

**Strategy স্তর পরিষ্কার, টাইপড কনফিগারেশনের জন্য `@dataclass` প্রিসেট ব্যবহার করে:**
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

> অ্যাকাউন্ট ডেটা (`account_summary`) **protobuf অবজেক্ট** হিসেবে ফেরে, dataclass হিসেবে নয়।
> এর টাইপড ফিল্ড সরাসরি অ্যাক্সেস করুন:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**dataclass-এর সুবিধা:**

- IDE অটোকমপ্লিটের জন্য type hint
- পরিষ্কার অ্যাট্রিবিউট অ্যাক্সেস (dict কী লাগে না)
- স্বয়ংক্রিয় `__repr__` ও `__eq__`

---

### Async Generator
অ্যাসিঙ্ক্রোনাসভাবে ডেটা স্ট্রিম করার Python-এর উপায়।

**লো-লেভেল স্ট্রিমিং method async generator ফেরত দেয়:**
```python
# স্ট্রিমিং একটি async generator ফেরত দেয়
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # যেকোনো সময় বেরিয়ে আসা যায়
    if some_condition:
        break

# লুপ শেষ হলে স্বয়ংক্রিয় ক্লিনআপ
```

**গুরুত্বপূর্ণ নিয়ম:**

- ডেটা নিতে `async for` ব্যবহার করুন
- break করলে generator নিজে থেকে থেমে যায়
- ম্যানুয়াল ক্লিনআপ লাগে না

**টাইমআউটসহ উদাহরণ:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("প্রসেসিং টাইমআউট")
```

---

### অ্যাকাউন্ট স্টেট পড়া
MT4Sugar ব্যালেন্স/ইকুইটি **প্রপার্টি হিসেবে দেয় না**। অ্যাকাউন্ট স্টেট আসে
`account_summary()` থেকে (Service বা Account-এর মাধ্যমে), যা একটি protobuf অবজেক্ট ফেরত দেয়:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

লাইভ দামের জন্য Sugar-এর কোট helper ব্যবহার করুন:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread in pips
```

---

### Context Manager
রিসোর্স স্বয়ংক্রিয়ভাবে পরিষ্কার করার Python প্যাটার্ন।

**MT4Sugar `async with` সাপোর্ট করে:**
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

# context manager দিয়ে sugar ব্যবহার করুন
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# ম্যানুয়াল channel ক্লিনআপ এখনও সুপারিশকৃত
await account.channel.close()
```

**কেন context manager?**

- পরিষ্কার কোড কাঠামো
- Python-এর স্ট্যান্ডার্ড প্যাটার্ন
- নির্দিষ্ট স্কোপে রিসোর্স ব্যবহার

**গুরুত্বপূর্ণ: ম্যানুয়াল channel ক্লিনআপ**

`account.channel` হলো MT4 টার্মিনালের সঙ্গে gRPC সংযোগ। নিচের কাজগুলোর জন্য `await account.channel.close()` কল করুন:

- স্থায়ী gRPC সংযোগ বন্ধ করা
- নেটওয়ার্ক রিসোর্স মুক্ত করা
- সংযোগ লিক রোধ করা

**সঠিক ক্লিনআপসহ সুপারিশকৃত প্যাটার্ন:**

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

    # এখানে কাজ করুন
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # সবসময় ক্লিনআপ করুন
```

---

## 📦 টেকনিক্যাল ধারণা

### নরমালাইজেশন
ব্রোকারের প্রয়োজন অনুযায়ী ট্রেডিং প্যারামিটার সমন্বয়।

**কী নরমালাইজ হয়:**

- **ভলিউম (লট):** ব্রোকারের ভলিউম স্টেপে রাউন্ড হয় (যেমন ০.০১)
- **দাম:** সিম্বলের digits/tick size অনুযায়ী রাউন্ড হয় (যেমন EURUSD-এ ৫ দশমিক)

**PyMT4-এ:** MT4Sugar স্পষ্ট helper দেয়, যাতে অনুমান করতে না হয়:

```python
# লট সাইজ ব্রোকারের ভলিউম স্টেপে রাউন্ড করুন
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# দাম সিম্বলের digits অনুযায়ী রাউন্ড করুন
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# সিম্বলের point / pip সাইজ
point = await sugar.point("EURUSD")       # e.g. 0.00001 (5-digit broker)
pip   = await sugar.pip_size("EURUSD")    # e.g. 0.0001
```

> `buy_market` / `buy_limit` / … ভেতরে লট ও দাম নরমালাইজ করে, তাই ম্যানুয়াল
> নরমালাইজেশন শুধু নিজের হিসাবের জন্য দরকার।

---

### ঝুঁকিভিত্তিক লট হিসাব
নির্দিষ্ট লট সাইজের বদলে অ্যাকাউন্টের ঝুঁকি অনুযায়ী পজিশন সাইজ হিসাব করা।

**Method (MT4Sugar):**

```python
# নির্দিষ্ট % ঝুঁকি ও পিপে SL দূরত্বের জন্য লট সাইজ
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# ঝুঁকিভিত্তিক লট দিয়ে খুলুন
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# নির্দিষ্ট লট + SL দূরত্বের জন্য আর্থিক ঝুঁকি
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**ব্যবহার:** সব ট্রেডে ধারাবাহিক ঝুঁকি ব্যবস্থাপনা।

---

### পয়েন্ট বনাম পিপ
**পয়েন্ট:** একটি সিম্বলের সবচেয়ে ছোট দাম পরিবর্তন (১ টিক)।

**পিপ:** প্রচলিত ফরেক্স একক (বেশিরভাগ পেয়ারে ০.০০০১)।

**সম্পর্ক:**

- **৫-ডিজিট ব্রোকার:** ১ পিপ = ১০ পয়েন্ট (EURUSD: 1.10000 → 1.10010 = ১ পিপ)
- **৩-ডিজিট ব্রোকার:** ১ পিপ = ১০ পয়েন্ট (USDJPY: 110.000 → 110.010 = ১ পিপ)

**PyMT4-এ:** MT4Sugar **পিপ-প্রথম** — হাতে হিসাব না করে helper দিয়ে রূপান্তর করুন:

```python
# pip সাইজ / point সাইজ
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# পিপ <-> পরম দামের পার্থক্য রূপান্তর
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### পিপভিত্তিক অর্ডার এন্ট্রি
SL/TP পিপে প্রকাশ করে অর্ডার খোলা (ফরেক্স ট্রেডারদের পরিচিত পদ্ধতি)।

**Method (MT4Sugar):**

```python
# পিপে SL/TPসহ মার্কেট অর্ডার
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# পেন্ডিং অর্ডার: পরম দাম + পিপে SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> পিপ ভ্যারিয়েন্টের বদলে পরম `sl_price=` / `tp_price=`ও পাঠাতে পারেন।

---

### ট্রেইলিং স্টপ
লাভের দিকে দাম অনুসরণ করা গতিশীল Stop Loss।

**PyMT4-এ:** MT4Sugar আপনার জন্য ব্যাকগ্রাউন্ডে একটি ট্রেইলিং ওয়ার্কার চালায়:

```python
# ট্রেইলিং শুরু: দামের পেছনে SL ~২০ পিপ রাখুন, ৫-পিপ ধাপে আপডেট করুন
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# সেই ticket-এর ট্রেইলিং বন্ধ করুন
await sugar.unset_trailing_stop(ticket)
```

**ব্যবহার:** ট্রেন্ড চলা বাজারে লাভ লক করা।

---

### ব্রেকইভেন
ঝুঁকি শূন্য করতে Stop Loss-কে এন্ট্রি দামে (বা তার পরে) সরানো।

**Method (MT4Sugar):**
```python
# এন্ট্রি দাম থেকে ব্রেকইভেন দাম হিসাব (sync helper — await লাগে না)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# অর্ডার যথেষ্ট লাভে গেলে SL স্বয়ংক্রিয়ভাবে ব্রেকইভেনে সরান
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# অথবা ম্যানুয়ালি SL পরম দামে সরান
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### হেজিং
বর্তমান লাভ/ক্ষতির স্তর লক করতে বিপরীত অর্ডার খোলা।

**বাস্তবায়ন:**
```python
# মূল অর্ডার
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... দাম আপনার বিপক্ষে যায় ...

# হেজ
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**সতর্কতা:** সব ব্রোকার/নিয়ন্ত্রক হেজিং অনুমোদন করে না। মার্কিন ব্রোকাররা সাধারণত এটি সাপোর্ট করে না।

---

### পেন্ডিং অর্ডার
দাম নির্দিষ্ট স্তরে পৌঁছালে স্বয়ংক্রিয়ভাবে এক্সিকিউট হওয়া অর্ডার।

**ধরন:**

- **BUY LIMIT:** বর্তমান দামের **নিচে** কেনা (প্রত্যাশা: পুলব্যাক, তারপর ওপরে)
- **SELL LIMIT:** বর্তমান দামের **ওপরে** বেচা (প্রত্যাশা: র‍্যালি, তারপর নিচে)
- **BUY STOP:** বর্তমান দামের **ওপরে** কেনা (ওপরের দিকে ব্রেকআউট)
- **SELL STOP:** বর্তমান দামের **নিচে** বেচা (নিচের দিকে ব্রেকআউট)

**Method (MT4Sugar):**
```python
# SL/TP ছাড়া Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# পিপে SL/TPসহ Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# পরম SL/TPসহ Sell stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# পেন্ডিং অর্ডার বাতিল (ঐচ্ছিকভাবে সিম্বল/magic দিয়ে ফিল্টার)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC ও প্রোটোকল পরিভাষা

### gRPC
HTTP/2 ব্যবহার করা উচ্চ-পারফরম্যান্সের RPC (Remote Procedure Call) ফ্রেমওয়ার্ক।

**PyMT4-এ:**

- MT4Account স্তর MetaRPC গেটওয়েতে gRPC রিকোয়েস্ট পাঠায়
- সব অপারেশনে Request/Response প্যাটার্ন
- নন-ব্লকিং কলের জন্য async/await

**সংযোগ সেটআপ:**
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

**ডকুমেন্টেশন:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - Google-এর ভাষা-নিরপেক্ষ ডেটা সিরিয়ালাইজেশন ফরম্যাট।

**PyMT4-এ:**

- MT4Account-এর সব method protobuf Request/Response মেসেজ ব্যবহার করে
- `MetaRpcMT4.mt4_term_api_*_pb2` মডিউলে জেনারেট হয়
- দক্ষ বাইনারি সিরিয়ালাইজেশন, টাইপ-নিরাপদ মেসেজ কাঠামো

**উদাহরণ:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM মান জেনারেটেড pb2 মডিউলে থাকে
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account protobuf Data অবজেক্ট ফেরত দেয়। MT4Service ও MT4Sugar সাধারণত যে অংশগুলো দরকার,
> সেগুলো সাধারণ Python টাইপে খুলে দেয় (float, int, dict, int ticket)।

---

### রিটার্ন কোড ও ত্রুটি
PyMT4-এ ট্রেড ব্যর্থতা কীভাবে প্রকাশ পায়।

- সার্ভার ত্রুটি ফেরত দিলে **MT4Account** `ApiExceptionMT4` তোলে, আর
  সংযোগের আগে method কল করলে `ConnectExceptionMT4` তোলে।
- **MT4Sugar** কাঠামোবদ্ধ বিবরণসহ `MT4Error` সাবক্লাস তোলে (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)।
- অর্ডার helper সফল হলে **ticket নম্বর** (`int`) ফেরত দেয়।

**উদাহরণ:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ট্রেড সফল! Ticket: {ticket}")
except OrderRejected as e:
    print(f"অর্ডার প্রত্যাখ্যাত: {e}")
except ApiExceptionMT4 as e:
    print(f"সার্ভার ত্রুটি: {e}")
```

**ডকুমেন্টেশন:** [রিটার্ন কোড রেফারেন্স](RETURN_CODES_REFERENCE.md)

---

### 📡 স্ট্রিমিং প্যাটার্ন
রিয়েল-টাইম ডেটা স্ট্রিম।

**লো-লেভেল (MT4Account-এ async generator):**
```python
# টিক ডেটা স্ট্রিম করুন
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # স্বয়ংক্রিয় ক্লিনআপ

# ট্রেড ইভেন্ট স্ট্রিম করুন
async for ev in account.on_trade():
    print(f"ধরন: {ev.type}")

# খোলা অর্ডারের P&L আপডেট স্ট্রিম করুন
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**হাই-লেভেল (MT4Sugar-এ callback watcher):**
```python
# একটি callback নিবন্ধন করুন; একটি watch id ফেরত দেয়
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... পরে ...
await sugar.unwatch(watch_id)
```

**টাইমআউটসহ (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # সর্বোচ্চ ৬০ সেকেন্ড
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**ডকুমেন্টেশন:** [gRPC স্ট্রিম ব্যবস্থাপনা](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ ট্রেডিং পরিভাষা

### মৌলিক ট্রেডিং পরিভাষা

MT4 নিয়ে কাজ শুরুর আগে প্রতিটি ট্রেডারের যে মূল ধারণাগুলো বোঝা দরকার।

| পরিভাষা | বিবরণ | উদাহরণ / বিবরণ |
|------|-------------|-------------------|
| **Bid** | যে দামে ব্রোকার আপনার কাছ থেকে **কেনে** (আপনি Bid-এ **বেচেন**) | EURUSD Bid: 1.10000 |
| **Ask** | যে দামে ব্রোকার আপনাকে **বেচে** (আপনি Ask-এ **কেনেন**) | EURUSD Ask: 1.10002 |
| **Spread** | Ask ও Bid-এর পার্থক্য (ব্রোকারের কমিশন) | Ask 1.10002 − Bid 1.10000 = ২ পিপ স্প্রেড |
| **Long / Buy** | BUY অর্ডার খোলা (দাম বাড়লে লাভ) | 1.10000-এ EURUSD কিনুন, 1.10050-এ বন্ধ = +৫০ পিপ |
| **Short / Sell** | SELL অর্ডার খোলা (দাম কমলে লাভ) | 1.10000-এ EURUSD বেচুন, 1.09950-এ বন্ধ = +৫০ পিপ |
| **অর্ডার** | অ্যাকাউন্টের একটি ট্রেড — মার্কেট বা পেন্ডিং (MT4-এ একটিমাত্র অর্ডার তালিকা) | BUY 0.1 lot EURUSD at 1.10000 |
| **মার্কেট অর্ডার** | বর্তমান দামে সঙ্গে সঙ্গে এক্সিকিউট হওয়া অর্ডার | বর্তমান Ask দামে EURUSD কিনুন |
| **পেন্ডিং অর্ডার** | দাম একটি স্তরে পৌঁছালে স্বয়ংক্রিয়ভাবে ট্রিগার হওয়া অর্ডার | BUY LIMIT at 1.09950 |
| **লট / ভলিউম** | পজিশন সাইজ (১ লট = বেস মুদ্রার ১,০০,০০০ ইউনিট) | 0.01 lot = 1,000 units (micro lot) |
| **Stop Loss (SL)** | ক্ষতি সীমিত করে স্বয়ংক্রিয় প্রস্থানের দাম স্তর | 1.09950-এ SL ক্ষতি ৫০ পিপে সীমিত করে |
| **Take Profit (TP)** | লাভ নিয়ে স্বয়ংক্রিয় প্রস্থানের দাম স্তর | 1.10050-এ TP ৫০ পিপ লাভ লক করে |
| **পিপ** | দাম পরিবর্তনের স্ট্যান্ডার্ড একক (বেশিরভাগ ফরেক্সে ০.০০০১) | EURUSD: 1.10000 → 1.10010 = ১ পিপ |
| **পয়েন্ট** | সবচেয়ে ছোট দাম পরিবর্তন (১ টিক) | ৫-ডিজিট ব্রোকারে: ১ পিপ = ১০ পয়েন্ট |
| **লিভারেজ** | ব্রোকারের কাছ থেকে ধার করা মূলধন (যেমন ১:১০০) | ১:১০০-এ $1,000 মার্জিন দিয়ে $100,000 নিয়ন্ত্রণ |
| **মার্জিন** | খোলা অর্ডারের জামানত হিসেবে আটকে থাকা তহবিল | 1 lot EURUSD at 1:100 ≈ $1,000 margin |
| **উপলব্ধ মার্জিন** | নতুন অর্ডার খোলার জন্য উপলব্ধ তহবিল | ইকুইটি − মার্জিন |
| **ব্যালেন্স** | খোলা অর্ডার বিবেচনা না করে অ্যাকাউন্টের তহবিল | প্রাথমিক জমা + বন্ধ ট্রেডের P/L |
| **ইকুইটি** | অ্যাকাউন্টের বর্তমান মূল্য (ব্যালেন্স ± ভাসমান P/L) | ব্যালেন্স $10,000 + ভাসমান $500 = ইকুইটি $10,500 |
| **ভাসমান P/L** | খোলা অর্ডারের অবাস্তবায়িত লাভ/ক্ষতি | অর্ডার এখন +$50 (এখনও বন্ধ হয়নি) |
| **মার্জিন লেভেল** | ইকুইটি ও মার্জিনের অনুপাত (%) | ইকুইটি $10,500 / মার্জিন $1,000 = 1050% |
| **মার্জিন কল** | মার্জিন লেভেল একটি সীমার নিচে নামলে সতর্কতা | ব্রোকার ১০০% মার্জিন লেভেলে সতর্ক করে |
| **স্টপ আউট** | মার্জিন লেভেল সংকটজনকভাবে কম হলে জোরপূর্বক বন্ধ | ব্রোকার ~৫০% মার্জিন লেভেলে অর্ডার বন্ধ করে |
| **ড্রডাউন** | সর্বোচ্চ ব্যালেন্স/ইকুইটি থেকে পতন | সর্বোচ্চ $11,000 → $10,000 = $1,000 ড্রডাউন |
| **স্লিপেজ** | প্রত্যাশিত ও এক্সিকিউটেড দামের পার্থক্য | অনুরোধ 1.10000, ফিল 1.10003 = ৩ পয়েন্ট স্লিপেজ |

**API ব্যবহারে গুরুত্বপূর্ণ:**

```python
# দাম
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# অ্যাকাউন্ট স্টেট
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# খোলা অর্ডার
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# অর্ডার বন্ধ
await sugar.close(buy_ticket)

# SL/TP পরিবর্তন (পরম দাম)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### ঝুঁকির পরিমাণ
Stop Loss লাগলে অ্যাকাউন্টের যে পরিমাণ ঝুঁকি নিতে আপনি রাজি।

**ব্যবহৃত হয়:**

```python
# ৫০-পিপ SLসহ ২% ঝুঁকির জন্য লট সাইজ
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# ঝুঁকিভিত্তিক লট দিয়ে খুলুন
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### গ্রিড ট্রেডিং
বর্তমান দামের চারপাশে সমান ব্যবধানে একাধিক পেন্ডিং অর্ডার রাখার স্ট্র্যাটেজি।

**কীভাবে কাজ করে:**

1. বর্তমান দামের নিচে Buy Limit অর্ডার রাখুন (যেমন প্রতি ২০ পিপে)
2. বর্তমান দামের ওপরে Sell Limit অর্ডার রাখুন (যেমন প্রতি ২০ পিপে)
3. দাম ওঠানামা করলে অর্ডার ট্রিগার হয় এবং TP-তে বন্ধ হয়
4. রেঞ্জ চলা বাজারে সবচেয়ে ভালো কাজ করে

**বাস্তবায়ন:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask-এর নিচে Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid-এর ওপরে Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> প্রজেক্টে তৈরি `grid_dca` অর্কেস্ট্রেটর আছে — Strategies ডকুমেন্টেশন দেখুন।

**সতর্কতা:** উচ্চ ভোলাটিলিটি অনেক অর্ডার ট্রিগার করতে পারে, ফলে এক্সপোজার বাড়ে।

---

### স্ক্যাল্পিং
ছোট লাভ (৫–২৫ পিপ) ও কাছাকাছি স্টপ (১০–২০ পিপ) নিয়ে দ্রুত স্ট্র্যাটেজি।

**বাস্তবায়ন:**
```python
# ১০-পিপ SL, ১৫-পিপ TP দিয়ে স্ক্যাল্প
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### নিউজ ট্রেডিং (OCO স্ট্র্যাডল)
বড় নিউজ ইভেন্টের আগে দামের দুই পাশে stop অর্ডার রাখা।

**বাস্তবায়ন:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... এক পাশ ট্রিগার হলে বাকি পেন্ডিং অর্ডার সরান ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> প্রজেক্টে তৈরি `oco_straddle` অর্কেস্ট্রেটর আছে — Strategies ডকুমেন্টেশন দেখুন।

**সতর্কতা:** নিউজের সময় স্লিপেজ দুটো অর্ডারই ট্রিগার করতে পারে।

---

### ভলিউম সীমা
অর্ডার সাইজে ব্রোকারের সীমাবদ্ধতা (সর্বনিম্ন / সর্বোচ্চ / স্টেপ)।

**PyMT4-এ:** `normalize_lot` যেকোনো মানকে ব্রোকারের অনুমোদিত পরিসর ও স্টেপে মিলিয়ে দেয়:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

কাঁচা সর্বনিম্ন/সর্বোচ্চ/স্টেপ MT4Account স্তরে `symbol_params_many` থেকে আসে, যদি
সেগুলো স্পষ্টভাবে দরকার হয়।

---

## 🔑 কনফিগারেশন পরিভাষা

### সেটিংস ফাইল
উদাহরণগুলো `examples/0_common/settings.json` থেকে সংযোগ সেটিংস পড়ে:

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

`examples/0_common/demo_helpers.py` এই ফাইল লোড করে এবং দুটি এনভায়রনমেন্ট
ভেরিয়েবলও মানে, যেগুলো সেট থাকলে ফাইলের মান ওভাররাইড করে:

```bash
MRPC_API_KEY=mrpc_live_...        # overrides api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # overrides grpc_server
```

**Python-এ লোড:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **আসল ক্রেডেনশিয়াল কখনো কমিট করবেন না।** কমিট করা `settings.json`-এ
> প্লেসহোল্ডার থাকে; `.terminal_id` git-ignored।

---

## ক্রস-কম্পোনেন্ট পরিভাষা

### ব্যাচ অপারেশন
একসঙ্গে একাধিক অর্ডারে একটি কাজ চালানো।

**Method (MT4Sugar):**
```python
# সব খোলা অর্ডার বন্ধ করুন (ঐচ্ছিক ফিল্টারসহ)
await sugar.close_all()                    # সবকিছু
await sugar.close_all(symbol="EURUSD")     # সিম্বল অনুযায়ী
await sugar.close_all(only_profit=True)    # শুধু লাভজনক

# পেন্ডিং অর্ডার বাতিল
await sugar.cancel_pendings(symbol="EURUSD")
```

**ব্যবহার:** জরুরি প্রস্থান, সেশন শেষে পরিষ্কার, স্ট্র্যাটেজি রিসেট।

---

### 📝 হিস্টরি কোয়েরি
বিশ্লেষণের জন্য অতীত অর্ডার আনা।

**লো-লেভেল (MT4Account):**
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

**হাই-লেভেল (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**ব্যবহার:** পারফরম্যান্স বিশ্লেষণ, ট্রেড লগ, স্ট্র্যাটেজি যাচাই।

---

### শিক্ষামূলক প্রজেক্ট

PyMT4 উদাহরণ ও helper শিক্ষামূলক উপকরণ ও API প্রদর্শন, প্রোডাকশন ট্রেডিং সিস্টেম নয়।

**এর অর্থ:**

- কোড ও প্যাটার্ন পড়ুন ✅
- নিজের প্রয়োজনে পরিবর্তন করুন ✅
- ডেমো অ্যাকাউন্টে পরীক্ষা করুন ✅
- নিজের স্ট্র্যাটেজির টেমপ্লেট হিসেবে ব্যবহার করুন ✅
- আসল টাকায় যেমন আছে তেমন ব্যবহার করবেন না ❌
- প্রোডাকশন-মানের ঝুঁকি ব্যবস্থাপনা আশা করবেন না ❌

**মনে রাখবেন:** এগুলো শিক্ষামূলক উদাহরণ, যুদ্ধক্ষেত্রে পরীক্ষিত প্রোডাকশন সিস্টেম নয়।

---

## Python-নির্দিষ্ট প্যাটার্ন

### এক্সসেপশন হ্যান্ডলিং
API ত্রুটির জন্য Python-এর ত্রুটি-ব্যবস্থাপনা পদ্ধতি।

**সংযোগ / API এক্সসেপশন:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"সংযোগ ব্যর্থ: {e}")
except ApiExceptionMT4 as e:
    print(f"API ত্রুটি: {e}")
```

**ট্রেডিং-অপারেশন ত্রুটি (Sugar স্তর):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"অর্ডার খোলা হয়েছে: ticket {ticket}")
except OrderRejected as e:
    print(f"অর্ডার প্রত্যাখ্যাত: {e}")
except MT4Error as e:
    print(f"SDK ত্রুটি: {e}")
```

---

### Type Hint
ভালো IDE সাপোর্টের জন্য Python-এর ঐচ্ছিক স্ট্যাটিক টাইপিং।

**PyMT4-এর সব কোড type hint ব্যবহার করে:**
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
    """একটি BUY মার্কেট অর্ডার খুলুন। ticket নম্বর ফেরত দেয়।"""
    ...
```

**সুবিধা:**

- IDE অটোকমপ্লিট
- স্ট্যাটিক টাইপ চেক (mypy)
- রানটাইমের আগে ত্রুটি ধরা

---

### 🧱 Enum
protobuf মানের জন্য নামযুক্ত ধ্রুবক।

**PyMT4-এর enum জেনারেটেড `mt4_term_api_*_pb2` মডিউলে থাকে:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# অর্ডার অপারেশন (order_send ব্যবহার করে)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# হিস্টরি সর্ট মোড
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar স্তরে enum সরাসরি খুব কমই ছুঁতে হয় — আপনি `"buy"` / `"sell"`,
> পিপ দূরত্ব ও দাম পাঠান, আর SDK সেগুলো সঠিক enum মানে ম্যাপ করে।

**ডকুমেন্টেশন:** [Enum ব্যবহার রেফারেন্স](ENUMS_USAGE_REFERENCE.md)

---

## আরও দেখুন

- **[MT4Account API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md)** - লো-লেভেল API রেফারেন্স
- **[MT4Service ওভারভিউ](../MT4Service/MT4Service.Overview.md)** - টাইপড facade API
- **[MT4Sugar রেফারেন্স](../MT4Sugar/MT4Sugar.Master.Overview.md)** - হাই-লেভেল Sugar API
- **[gRPC স্ট্রিম ব্যবস্থাপনা](GRPC_STREAM_MANAGEMENT.md)** - স্ট্রিমিং সাবস্ক্রিপশনের নির্দেশিকা
- **[রিটার্ন কোড রেফারেন্স](RETURN_CODES_REFERENCE.md)** - রিটার্ন কোড রেফারেন্স
- **[ইউজার কোড স্যান্ডবক্স নির্দেশিকা](USERCODE_SANDBOX_GUIDE.md)** - কাস্টম কোড কীভাবে লিখবেন
- **[আপনার প্রথম প্রজেক্ট](Your_First_Project.md)** - সেটআপ ও দ্রুত শুরুর নির্দেশিকা
- **[Enum ব্যবহার রেফারেন্স](ENUMS_USAGE_REFERENCE.md)** - সব উপলব্ধ enum
- **[Protobuf Inspector নির্দেশিকা](PROTOBUF_INSPECTOR_GUIDE.md)** - protobuf টাইপ অন্বেষণ

---

"নিরাপদে ট্রেড করুন, পরিচ্ছন্নভাবে কোড লিখুন, আর আপনার async ফাংশন যেন সবসময় সুন্দরভাবে await করে।"
