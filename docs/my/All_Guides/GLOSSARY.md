# PyMT4 ဝေါဟာရစာရင်း

> ပရောဂျက်အလိုက် ဝေါဟာရများနှင့် အယူအဆများ။ ဤဝေါဟာရစာရင်းသည် codebase တစ်လျှောက် အသုံးပြုသော PyMT4 ဗိသုကာ၊ အစိတ်အပိုင်းများနှင့် trading အလိုအလျောက်လုပ်ဆောင်မှု ဝေါဟာရများကို ဖုံးအုပ်သည်။

---

## 🏗️ ဗိသုကာ ဝေါဟာရများ

### အဆင့်သုံးဆင့် ဗိသုကာ

အနှစ်ချုပ်အဆင့် သုံးခုပါသော PyMT4 ၏ အဓိက ဒီဇိုင်းပုံစံ:

- **အဆင့် ၁ (MT4Account):** MT4 terminal နှင့် low-level gRPC ဆက်သွယ်မှု
- **အဆင့် ၂ (MT4Service):** MT4Account ပေါ်ရှိ typed facade နှင့် အဆင်ပြေသော trade helper များ
- **အဆင့် ၃ (MT4Sugar):** အဆင်သင့်ပုံစံများပါသော high-level တစ်ကြောင်း API

---

### MT4Account

**🔹 အဆင့် ၁ - Low-Level API**

gRPC ပရိုတိုကောမှတစ်ဆင့် MT4 terminal သို့ တိုက်ရိုက်ဝင်ရောက်ခွင့် ပေးသော အခြေခံအလွှာ။

**အဓိက လက္ခဏာများ:**

- MT4 terminal သို့ raw gRPC ခေါ်ဆိုမှုများ
- အလိုအလျောက် ပြန်ချိတ်ဆက်ခြင်း (`execute_with_reconnect`) ပါသော ချိတ်ဆက်မှု ခံနိုင်ရည်
- protobuf Request/Response object များနှင့် အလုပ်လုပ်သည်
- ထိန်းချုပ်မှု အပြည့်၊ ရှုပ်ထွေးမှု အများဆုံး
- **အဓိက API method ၁၈ ခု** (account၊ order၊ history၊ symbol/quote၊ trading၊ streaming) နှင့် ချိတ်ဆက်မှုနှင့် stream helper များ
- protobuf Data object များကို ပြန်ပေးသည်
- terminal session GUID (`terminalInstanceGuid`) မှတစ်ဆင့် session စီမံခန့်ခွဲမှု

**အသုံးပြုသင့်သည့်အခါ:** အသေးစိတ် ထိန်းချုပ်မှု၊ စိတ်ကြိုက် ပေါင်းစပ်မှု၊ စိတ်ကြိုက် wrapper တည်ဆောက်ရန် လိုအပ်သော အဆင့်မြင့် အသုံးပြုသူများ။

**တည်နေရာ:** `package/MetaRpcMT4/mt4_account.py` (~စာကြောင်း ၁၂၀၀)

**စာရွက်စာတမ်း:** [MT4Account API ကိုးကားချက်](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 အဆင့် ၂ - Typed Facade**

proto boilerplate မပါဘဲ ရိုးရှင်းသော method signature များ ပေးသော အလယ်အလွှာ။

**အဓိက လက္ခဏာများ:**

- **MT4Account လုပ်ဆောင်မှု ၁၈ ခုလုံး** ကို တစ်ခုချင်း wrapper လုပ်သည် (အမည်တူ: `account_summary`၊ `opened_orders`၊ `orders_history`၊ `order_send`၊ `quote`၊ …)
- အဆင်ပြေသော **trade helper** များ ထည့်သည်: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`၊ `close`၊ `close_by`၊ `close_partial`၊ `modify_sl_tp`
- မျှသုံးသော order default များအတွက် `order_send_with_defaults` / `set_trade_defaults`
- `service.sugar` property မှတစ်ဆင့် high-level အလွှာကို ဖော်ထုတ်သည်
- အဓိက ရည်ရွယ်ချက်: MT4Sugar တည်ဆောက်ထားသည့် ဗိသုကာ middleware အလွှာ

**အသုံးပြုသင့်သည့်အခါ:** Sugar ထက် ထိန်းချုပ်မှု ပိုလိုပြီး MT4Account ထက် boilerplate နည်းသော စိတ်ကြိုက် strategy များ တည်ဆောက်ခြင်း။

**တည်နေရာ:** `app/MT4Service.py` (~စာကြောင်း ၉၈၅)

**စာရွက်စာတမ်း:** [MT4Service အကျဉ်းချုပ်](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 အဆင့် ၃ - အဆင်ပြေသော API**

အသုံးများသော trading လုပ်ဆောင်မှုများအတွက် high-level API။

**အဓိက လက္ခဏာများ:**

- Async context-manager ပံ့ပိုးမှု (`async with MT4Sugar(service) as sugar`)
- pip ဦးစားပေး helper များ (`sl_pips` / `tp_pips`၊ `pips_to_price`၊ `price_to_pips`)
- စမတ်ကျသော default များ (`set_defaults` / `with_defaults`) ပါသော ပေါင်းစည်းထားသည့် order ဝင်ရောက်မှု (`place_order`)
- တစ်ကြောင်း လုပ်ဆောင်မှုများနှင့် နောက်ခံ စောင့်ကြည့်သူများ
- နေရာတိုင်းတွင် type hint
- **high-level method ~၆၀**
- အသုံးများသော အခြေအနေအများစုအတွက် **အကောင်းဆုံး စတင်ရာနေရာ**

**အဓိက လုပ်ဆောင်ချက်များ:**

- `buy_market(symbol, lots=...)` - market order ဖွင့်ရန် တစ်ကြောင်း
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - risk အလိုက် lot အရွယ်အစား အလိုအလျောက် သတ်မှတ်ခြင်း
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - pip ဖြင့် SL/TP သတ်မှတ်၍ ဖွင့်ခြင်း
- `set_trailing_stop(ticket, distance_pips=...)` - server-side ပုံစံ trailing
- `close_all(symbol=...)` - အစုလိုက် ပိတ်ခြင်း / အရေးပေါ် ထွက်ခြင်း

**အသုံးပြုသင့်သည့်အခါ:** မြန်ဆန်သော ဖွံ့ဖြိုးမှု၊ ပုံစံငယ် စမ်းသပ်မှု၊ ရိုးရှင်းသော strategy၊ အမြန် script များ။

**တည်နေရာ:** `app/MT4Sugar.py` (~စာကြောင်း ၂၂၃၀)

**စာရွက်စာတမ်း:** [MT4Sugar ကိုးကားချက်](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python အလိုက် အယူအဆများ

### Async/Await ပုံစံ
Python တွင် ပါဝင်ပြီးသား asynchronous programming ပုံစံ။

**PyMT4 ရှိ method အားလုံးသည် async ဖြစ်သည်:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ဖန်တီးပြီး ချိတ်ဆက်ပါ
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # async လုပ်ဆောင်မှုအားလုံးအတွက် 'await' ကို အသုံးပြုရမည်
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# async function ကို run လုပ်ပါ
asyncio.run(main())
```

**async ကို အဘယ်ကြောင့် သုံးသနည်း။**

- gRPC ခေါ်ဆိုမှုများအတွက် မပိတ်ဆို့သော I/O
- လုပ်ဆောင်မှု အများအပြားအတွက် ပိုကောင်းသော စွမ်းဆောင်ရည်
- streaming data ကို ထိရောက်စွာ ကိုင်တွယ်နိုင်သည်
- ကွန်ရက် လုပ်ဆောင်မှုများအတွက် Python စံပုံစံ

**စာရွက်စာတမ်း:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass များ
Python ၏ ဖွဲ့စည်းထားသော data container များ။

**Strategy အလွှာသည် သန့်ရှင်းပြီး type ပါသော configuration အတွက် `@dataclass` preset များကို အသုံးပြုသည်:**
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

> အကောင့် data (`account_summary`) သည် dataclass မဟုတ်ဘဲ **protobuf object** အဖြစ် ပြန်လာသည်။
> ၎င်း၏ type ပါ field များကို တိုက်ရိုက် ဝင်ရောက်ပါ:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**dataclass များ၏ အကျိုးကျေးဇူးများ:**

- IDE အလိုအလျောက် ဖြည့်စွက်ခြင်းအတွက် type hint
- သန့်ရှင်းသော attribute ဝင်ရောက်မှု (dict key မလို)
- အလိုအလျောက် `__repr__` နှင့် `__eq__`

---

### Async Generator များ
data ကို asynchronous အဖြစ် stream လုပ်ရန် Python ၏ နည်းလမ်း။

**အောက်ခြေအဆင့် streaming method များသည် async generator များကို ပြန်ပေးသည်:**
```python
# Streaming သည် async generator ကို ပြန်ပေးသည်
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # အချိန်မရွေး ရပ်နိုင်သည်
    if some_condition:
        break

# loop ထွက်သောအခါ အလိုအလျောက် သန့်ရှင်းရေး
```

**အရေးကြီးသော စည်းမျဉ်းများ:**

- data လက်ခံရန် `async for` ကို အသုံးပြုပါ
- break လုပ်သောအခါ generator သည် အလိုအလျောက် ရပ်သည်
- လက်ဖြင့် သန့်ရှင်းရေး မလိုပါ

**timeout ပါသော ဥပမာ:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("လုပ်ဆောင်မှု အချိန်ကုန်")
```

---

### အကောင့်အခြေအနေ ဖတ်ခြင်း
MT4Sugar သည် balance/equity ကို property အဖြစ် **မဖော်ထုတ်ပါ**။ အကောင့်အခြေအနေသည်
`account_summary()` မှ (Service သို့မဟုတ် Account မှတစ်ဆင့်) လာပြီး protobuf object ကို ပြန်ပေးသည်:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

live ဈေးနှုန်းများအတွက် Sugar quote helper များကို အသုံးပြုပါ:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # pip ဖြင့် spread
```

---

### Context Manager များ
အရင်းအမြစ်များကို အလိုအလျောက် သန့်ရှင်းရန် Python ၏ ပုံစံ။

**MT4Sugar သည် `async with` ကို ပံ့ပိုးသည်:**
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

# context manager ဖြင့် sugar ကို အသုံးပြုပါ
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# channel ကို လက်ဖြင့် သန့်ရှင်းရန် ဆက်လက် အကြံပြုသည်
await account.channel.close()
```

**context manager ကို အဘယ်ကြောင့် သုံးသနည်း။**

- ပိုသန့်ရှင်းသော code ဖွဲ့စည်းပုံ
- Python စံပုံစံ
- အကန့်အသတ်ရှိသော အရင်းအမြစ် အသုံးပြုမှု

**အရေးကြီးသည်: channel ကို လက်ဖြင့် သန့်ရှင်းခြင်း**

`account.channel` သည် MT4 terminal သို့ gRPC ချိတ်ဆက်မှုဖြစ်သည်။ အောက်ပါတို့အတွက် `await account.channel.close()` ကို ခေါ်ပါ:

- တည်မြဲသော gRPC ချိတ်ဆက်မှုကို ပိတ်ရန်
- ကွန်ရက် အရင်းအမြစ်များကို လွှတ်ရန်
- ချိတ်ဆက်မှု ယိုစိမ့်မှုကို ကာကွယ်ရန်

**မှန်ကန်သော သန့်ရှင်းရေးပါသည့် အကြံပြုပုံစံ:**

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

    # ဤနေရာတွင် အလုပ်လုပ်ပါ
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # အမြဲ သန့်ရှင်းပါ
```

---

## 📦 နည်းပညာ အယူအဆများ

### ပုံမှန်ပြုလုပ်ခြင်း
broker လိုအပ်ချက်များနှင့် ကိုက်ညီအောင် trading ပါရာမီတာများကို ချိန်ညှိခြင်း။

**ပုံမှန်ပြုလုပ်သည့်အရာများ:**

- **ပမာဏ (lot):** broker ၏ volume step သို့ အနီးဆုံး ပြုလုပ်သည် (ဥပမာ 0.01)
- **ဈေးနှုန်း:** symbol ၏ digits/tick size သို့ အနီးဆုံး ပြုလုပ်သည် (ဥပမာ EURUSD အတွက် ဒဿမ ၅ နေရာ)

**PyMT4 တွင်:** ခန့်မှန်းစရာ မလိုအောင် MT4Sugar သည် ရှင်းလင်းသော helper များကို ဖော်ထုတ်သည်:

```python
# lot အရွယ်အစားကို broker ၏ volume step သို့ အနီးဆုံး ပြုလုပ်ပါ
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# ဈေးနှုန်းကို symbol ၏ digits သို့ အနီးဆုံး ပြုလုပ်ပါ
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# symbol အတွက် point / pip အရွယ်အစား
point = await sugar.point("EURUSD")       # ဥပမာ 0.00001 (၅ ဂဏန်း broker)
pip   = await sugar.pip_size("EURUSD")    # ဥပမာ 0.0001
```

> `buy_market` / `buy_limit` / … သည် lot နှင့် ဈေးနှုန်းများကို အတွင်းပိုင်းတွင် ပုံမှန်ပြုလုပ်သောကြောင့်
> ကိုယ်ပိုင် တွက်ချက်မှုများအတွက်သာ လက်ဖြင့် ပုံမှန်ပြုလုပ်ရန် လိုအပ်သည်။

---

### Risk အခြေခံ Lot တွက်ချက်ခြင်း
သတ်မှတ်ထားသော lot အရွယ်အစားအစား အကောင့် risk အပေါ် အခြေခံ၍ position အရွယ်အစား တွက်ချက်ခြင်း။

**Method များ (MT4Sugar):**

```python
# သတ်မှတ်ထားသော % risk နှင့် pip ဖြင့် SL အကွာအဝေးအတွက် lot အရွယ်အစား
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# risk အခြေခံ lot ဖြင့် ဖွင့်ပါ
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# သတ်မှတ်ထားသော lot + SL အကွာအဝေးအတွက် ငွေကြေး risk
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**အသုံးပြုမှု:** trade အားလုံးတွင် တသမတ်တည်း risk စီမံခန့်ခွဲမှု။

---

### Point နှင့် Pip
**Point:** symbol တစ်ခုအတွက် အသေးဆုံး ဈေးနှုန်း ရွေ့လျားမှု (၁ tick)။

**Pip:** ရိုးရာ forex ယူနစ် (ငွေကြေးစုံ အများစုအတွက် 0.0001)။

**ဆက်နွယ်မှု:**

- **၅ ဂဏန်း broker များ:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **၃ ဂဏန်း broker များ:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**PyMT4 တွင်:** MT4Sugar သည် **pip ဦးစားပေး** ဖြစ်သည် — လက်တွက်အစား helper များဖြင့် ပြောင်းပါ:

```python
# pip အရွယ်အစား / point အရွယ်အစား
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# pip <-> အကြွင်းမဲ့ ဈေးနှုန်း ကွာခြားချက် ပြောင်းပါ
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Pip အခြေခံ Order ဝင်ခြင်း
SL/TP ကို pip ဖြင့် ဖော်ပြ၍ order ဖွင့်ခြင်း (forex trader များအတွက် ရင်းနှီးသော ပုံစံ)။

**Method များ (MT4Sugar):**

```python
# pip ဖြင့် SL/TP ပါသော market order များ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Pending order များ: အကြွင်းမဲ့ ဈေးနှုန်း + pip ဖြင့် SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> pip ပုံစံများအစား အကြွင်းမဲ့ `sl_price=` / `tp_price=` ကိုလည်း ပေးနိုင်သည်။

---

### Trailing Stop
အမြတ်ဦးတည်ချက်သို့ ဈေးနှုန်းကို လိုက်သော ပြောင်းလဲနိုင်သည့် Stop Loss။

**PyMT4 တွင်:** MT4Sugar သည် သင့်အတွက် နောက်ခံ trailing worker ကို လည်ပတ်စေသည်:

```python
# trailing စတင်ပါ: SL ကို ဈေးနှုန်းနောက် ~20 pip ထားပြီး 5-pip အဆင့်များဖြင့် အပ်ဒိတ်လုပ်ပါ
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# ထို ticket ၏ trailing ကို ရပ်ပါ
await sugar.unset_trailing_stop(ticket)
```

**အသုံးပြုမှု:** လမ်းကြောင်းရှိသော ဈေးကွက်များတွင် အမြတ်ကို သော့ခတ်ခြင်း။

---

### Breakeven
risk ကို ဖယ်ရှားရန် Stop Loss ကို ဝင်ရောက်ဈေးနှုန်းသို့ (သို့မဟုတ် ကျော်၍) ရွှေ့ခြင်း။

**Method များ (MT4Sugar):**
```python
# ဝင်ရောက်ဈေးနှုန်းမှ breakeven ဈေးနှုန်း တွက်ပါ (sync helper — await မလို)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# order သည် အမြတ်လုံလောက်စွာ ရောက်သောအခါ SL ကို breakeven သို့ အလိုအလျောက် ရွှေ့ပါ
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# သို့မဟုတ် SL ကို အကြွင်းမဲ့ ဈေးနှုန်းသို့ လက်ဖြင့် ရွှေ့ပါ
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
လက်ရှိ အမြတ်/အရှုံး အဆင့်ကို သော့ခတ်ရန် ဆန့်ကျင်ဘက် order ဖွင့်ခြင်း။

**အကောင်အထည်ဖော်မှု:**
```python
# အဓိက order
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... ဈေးနှုန်းသည် သင့်ကို ဆန့်ကျင်ဘက် ရွေ့သည် ...

# Hedge လုပ်ပါ
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**သတိပေးချက်:** broker/စည်းမျဉ်း အားလုံးက hedging ကို ခွင့်မပြုပါ။ အမေရိကန် broker များသည် ပုံမှန်အားဖြင့် ပံ့ပိုးမှု မရှိပါ။

---

### Pending Order
ဈေးနှုန်းသည် သတ်မှတ်ထားသော အဆင့်သို့ ရောက်သောအခါ အလိုအလျောက် အကောင်အထည်ဖော်သော order။

**အမျိုးအစားများ:**

- **BUY LIMIT:** လက်ရှိထက် **အောက်** ဈေးနှုန်းတွင် ဝယ်ခြင်း (ပြန်ဆုတ်ပြီး တက်မည်ဟု မျှော်လင့်)
- **SELL LIMIT:** လက်ရှိထက် **အပေါ်** ဈေးနှုန်းတွင် ရောင်းခြင်း (တက်ပြီး ပြန်ကျမည်ဟု မျှော်လင့်)
- **BUY STOP:** လက်ရှိထက် **အပေါ်** ဈေးနှုန်းတွင် ဝယ်ခြင်း (အပေါ်သို့ breakout)
- **SELL STOP:** လက်ရှိထက် **အောက်** ဈေးနှုန်းတွင် ရောင်းခြင်း (အောက်သို့ breakout)

**Method များ (MT4Sugar):**
```python
# SL/TP မပါသော Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# pip ဖြင့် SL/TP ပါသော Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# အကြွင်းမဲ့ SL/TP ပါသော Sell stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# pending order များကို ပယ်ဖျက်ပါ (symbol/magic ဖြင့် စစ်ထုတ်နိုင်သည်)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC နှင့် ပရိုတိုကော ဝေါဟာရများ

### gRPC
HTTP/2 အသုံးပြုသော စွမ်းဆောင်ရည်မြင့် RPC (Remote Procedure Call) framework။

**PyMT4 တွင်:**

- MT4Account အဆင့်သည် MetaRPC gateway သို့ gRPC request များ ပို့သည်
- လုပ်ဆောင်မှုအားလုံးအတွက် Request/Response ပုံစံ
- မပိတ်ဆို့သော ခေါ်ဆိုမှုများအတွက် async/await

**ချိတ်ဆက်မှု သတ်မှတ်ခြင်း:**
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

**စာရွက်စာတမ်း:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - Google ၏ ဘာသာစကား မရွေး data serialization ဖော်မတ်။

**PyMT4 တွင်:**

- MT4Account method အားလုံးသည် protobuf Request/Response message များကို အသုံးပြုသည်
- `MetaRpcMT4.mt4_term_api_*_pb2` module များသို့ ထုတ်ပေးသည်
- ထိရောက်သော binary serialization၊ type-safe message ဖွဲ့စည်းပုံများ

**ဥပမာ:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM တန်ဖိုးများသည် ထုတ်ပေးထားသော pb2 module များပေါ်တွင် ရှိသည်
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account သည် protobuf Data object များကို ပြန်ပေးသည်။ MT4Service နှင့် MT4Sugar သည်
> သင် ပုံမှန် လိုအပ်သော အပိုင်းများကို ရိုးရှင်းသော Python type များ (float၊ int၊ dict၊ int ticket) အဖြစ် ဖြည်ပေးသည်။

---

### Return Code များနှင့် အမှားများ
PyMT4 တွင် trade ပျက်ကွက်မှုများ ပေါ်လာပုံ။

- ဆာဗာက အမှား ပြန်ပေးသောအခါ **MT4Account** သည် `ApiExceptionMT4` ကို raise လုပ်ပြီး
  ချိတ်ဆက်မီ method ခေါ်ပါက `ConnectExceptionMT4` ကို raise လုပ်သည်။
- **MT4Sugar** သည် ဖွဲ့စည်းထားသော အသေးစိတ်များပါသည့် `MT4Error` subclass များ (`OrderRejected`၊ `ModifyRejected`၊
  `ConnectivityError`၊ `RateLimitExceeded`) ကို raise လုပ်သည်။
- Order helper များသည် အောင်မြင်သောအခါ **ticket နံပါတ်** (`int`) ကို ပြန်ပေးသည်။

**ဥပမာ:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Trade အောင်မြင်သည်။ Ticket: {ticket}")
except OrderRejected as e:
    print(f"Order ငြင်းပယ်ခံရသည်: {e}")
except ApiExceptionMT4 as e:
    print(f"ဆာဗာ အမှား: {e}")
```

**စာရွက်စာတမ်း:** [Return Code ကိုးကားချက်](RETURN_CODES_REFERENCE.md)

---

### 📡 Streaming ပုံစံ
အချိန်နှင့်တစ်ပြေးညီ data stream များ။

**အောက်ခြေအဆင့် (MT4Account ပေါ်ရှိ async generator များ):**
```python
# tick data ကို stream လုပ်ပါ
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # အလိုအလျောက် သန့်ရှင်းရေး

# trade event များကို stream လုပ်ပါ
async for ev in account.on_trade():
    print(f"အမျိုးအစား: {ev.type}")

# ဖွင့်ထားသော order ၏ P&L အပ်ဒိတ်များကို stream လုပ်ပါ
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**အပေါ်အဆင့် (MT4Sugar ပေါ်ရှိ callback စောင့်ကြည့်သူများ):**
```python
# callback တစ်ခု မှတ်ပုံတင်ပါ၊ watch id ကို ပြန်ပေးသည်
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... နောက်ပိုင်း ...
await sugar.unwatch(watch_id)
```

**timeout ဖြင့် (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # အများဆုံး ၆၀ စက္ကန့်
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**စာရွက်စာတမ်း:** [gRPC Stream စီမံခန့်ခွဲမှု](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ Trading ဝေါဟာရများ

### အခြေခံ Trading ဝေါဟာရများ

MT4 နှင့် အလုပ်မလုပ်မီ trader တိုင်း နားလည်ရမည့် အဓိက trading အယူအဆများ။

| ဝေါဟာရ | ဖော်ပြချက် | ဥပမာ / အသေးစိတ် |
|------|-------------|-------------------|
| **Bid** | broker က သင့်ထံမှ **ဝယ်**သော ဈေးနှုန်း (သင်သည် Bid တွင် **ရောင်း**သည်) | EURUSD Bid: 1.10000 |
| **Ask** | broker က သင့်အား **ရောင်း**သော ဈေးနှုန်း (သင်သည် Ask တွင် **ဝယ်**သည်) | EURUSD Ask: 1.10002 |
| **Spread** | Ask နှင့် Bid အကြား ကွာခြားချက် (broker ၏ ကော်မရှင်) | Ask 1.10002 − Bid 1.10000 = 2 pips spread |
| **Long / Buy** | BUY order ဖွင့်ခြင်း (ဈေးနှုန်း တက်သောအခါ အမြတ်ရ) | EURUSD ကို 1.10000 တွင် ဝယ်၊ 1.10050 တွင် ပိတ် = +50 pips |
| **Short / Sell** | SELL order ဖွင့်ခြင်း (ဈေးနှုန်း ကျသောအခါ အမြတ်ရ) | EURUSD ကို 1.10000 တွင် ရောင်း၊ 1.09950 တွင် ပိတ် = +50 pips |
| **Order** | အကောင့်ပေါ်ရှိ trade — market သို့မဟုတ် pending (MT4 တွင် order စာရင်း တစ်ခုတည်း ရှိသည်) | 1.10000 တွင် EURUSD 0.1 lot BUY |
| **Market Order** | လက်ရှိ ဈေးနှုန်းတွင် ချက်ချင်း အကောင်အထည်ဖော်သော order | လက်ရှိ Ask ဈေးနှုန်းတွင် EURUSD ဝယ်ခြင်း |
| **Pending Order** | ဈေးနှုန်းသည် အဆင့်တစ်ခုသို့ ရောက်သောအခါ အလိုအလျောက် trigger ဖြစ်သော order | 1.09950 တွင် BUY LIMIT |
| **Lot / Volume** | Position အရွယ်အစား (1 lot = အခြေခံငွေကြေး ယူနစ် ၁၀၀,၀၀၀) | 0.01 lot = ယူနစ် ၁,၀၀၀ (micro lot) |
| **Stop Loss (SL)** | အရှုံးကန့်သတ်သည့် အလိုအလျောက် ထွက်ရန် ဈေးနှုန်းအဆင့် | SL ကို 1.09950 တွင် ထားခြင်းသည် အရှုံးကို 50 pips အထိ ကန့်သတ်သည် |
| **Take Profit (TP)** | အမြတ်ယူသည့် အလိုအလျောက် ထွက်ရန် ဈေးနှုန်းအဆင့် | TP ကို 1.10050 တွင် ထားခြင်းသည် 50 pips အမြတ်ကို သော့ခတ်သည် |
| **Pip** | ဈေးနှုန်း ရွေ့လျားမှု၏ စံယူနစ် (forex အများစုအတွက် 0.0001) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | အသေးဆုံး ဈေးနှုန်း ရွေ့လျားမှု (၁ tick) | ၅ ဂဏန်း broker အတွက်: 1 pip = 10 points |
| **Leverage** | broker ထံမှ ချေးယူသော အရင်းအနှီး (ဥပမာ 1:100) | 1:100 ဖြင့် $1,000 margin ဖြင့် $100,000 ကို ထိန်းချုပ်နိုင်သည် |
| **Margin** | ဖွင့်ထားသော order များအတွက် အာမခံအဖြစ် သော့ခတ်ထားသော ရန်ပုံငွေ | 1:100 တွင် EURUSD 1 lot ≈ $1,000 margin |
| **Free Margin** | order အသစ် ဖွင့်ရန် ရရှိနိုင်သော ရန်ပုံငွေ | Equity − Margin |
| **Balance** | ဖွင့်ထားသော order များကို မထည့်သွင်းသော အကောင့်ရန်ပုံငွေ | ကနဦး အပ်ငွေ + ပိတ်ပြီး trade များ၏ P/L |
| **Equity** | လက်ရှိ အကောင့်တန်ဖိုး (Balance ± floating P/L) | Balance $10,000 + Floating $500 = Equity $10,500 |
| **Floating P/L** | ဖွင့်ထားသော order များ၏ မရရှိသေးသော အမြတ်/အရှုံး | Order သည် လက်ရှိ +$50 (မပိတ်ရသေး) |
| **Margin Level** | Equity နှင့် Margin အချိုး (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Margin Level သည် သတ်မှတ်ချက်အောက် ကျသောအခါ သတိပေးချက် | broker သည် Margin Level 100% တွင် သတိပေးသည် |
| **Stop Out** | Margin Level အလွန်နိမ့်သောအခါ အတင်းပိတ်ခြင်း | broker သည် Margin Level ~50% တွင် order များကို ပိတ်သည် |
| **Drawdown** | အမြင့်ဆုံး balance/equity မှ ကျဆင်းမှု | အမြင့်ဆုံး $11,000 → $10,000 = $1,000 drawdown |
| **Slippage** | မျှော်လင့်ထားသော ဈေးနှုန်းနှင့် အကောင်အထည်ဖော်သော ဈေးနှုန်း ကွာခြားချက် | တောင်းဆို 1.10000၊ ဖြည့် 1.10003 = 3 pts slippage |

**API အသုံးပြုမှုအတွက် အရေးကြီးသည်:**

```python
# ဈေးနှုန်းများ
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# အကောင့်အခြေအနေ
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# ဖွင့်ထားသော order များ
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# order ပိတ်ပါ
await sugar.close(buy_ticket)

# SL/TP ပြင်ပါ (အကြွင်းမဲ့ ဈေးနှုန်းများ)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Risk ပမာဏ
Stop Loss ထိသောအခါ သင် စွန့်စားရန် အဆင်သင့်ရှိသော အကောင့်ပမာဏ။

**အသုံးပြုသည့်နေရာ:**

```python
# 50-pip SL ဖြင့် 2% risk အတွက် lot အရွယ်အစား
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# risk အခြေခံ lot ဖြင့် ဖွင့်ပါ
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Grid Trading
လက်ရှိ ဈေးနှုန်းပတ်လည်တွင် တူညီသော အကွာအဝေးများဖြင့် pending order အများအပြား ထားသော strategy။

**လုပ်ဆောင်ပုံ:**

1. လက်ရှိ ဈေးနှုန်းအောက်တွင် Buy Limit order များ ထားပါ (ဥပမာ ၂၀ pip တိုင်း)
2. လက်ရှိ ဈေးနှုန်းအပေါ်တွင် Sell Limit order များ ထားပါ (ဥပမာ ၂၀ pip တိုင်း)
3. ဈေးနှုန်း လှိုင်းထသောအခါ order များ trigger ဖြစ်ပြီး TP တွင် ပိတ်သည်
4. အတက်အကျ နည်းသော ဈေးကွက်များတွင် အကောင်းဆုံး အလုပ်လုပ်သည်

**အကောင်အထည်ဖော်မှု:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask အောက်တွင် Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid အပေါ်တွင် Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> ပရောဂျက်သည် အဆင်သင့် `grid_dca` orchestrator ကို ပေးသည် — Strategies စာရွက်စာတမ်းများကို ကြည့်ပါ။

**သတိပေးချက်:** မြင့်မားသော volatility သည် order အများအပြားကို trigger လုပ်နိုင်ပြီး ထိတွေ့မှုကို တိုးစေသည်။

---

### Scalping
အမြတ်ငယ် (၅–၂၅ pip) နှင့် ကျဉ်းသော stop (၁၀–၂၀ pip) ပါသော မြန်ဆန်သည့် strategy။

**အကောင်အထည်ဖော်မှု:**
```python
# 10-pip SL၊ 15-pip TP ဖြင့် scalp လုပ်ပါ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### သတင်း Trading (OCO Straddle)
အဓိက သတင်းမတိုင်မီ ဈေးနှုန်း၏ နှစ်ဖက်တွင် stop order များ ထားခြင်း။

**အကောင်အထည်ဖော်မှု:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... တစ်ဖက် trigger ဖြစ်ပြီးနောက် ကျန် pending order ကို ဖယ်ရှားပါ ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> ပရောဂျက်သည် အဆင်သင့် `oco_straddle` orchestrator ကို ပေးသည် — Strategies စာရွက်စာတမ်းများကို ကြည့်ပါ။

**သတိပေးချက်:** သတင်းအတွင်း slippage သည် order နှစ်ခုလုံးကို trigger လုပ်နိုင်သည်။

---

### Volume ကန့်သတ်ချက်များ
order အရွယ်အစားအပေါ် broker ကန့်သတ်ချက်များ (အနည်းဆုံး / အများဆုံး / အဆင့်)။

**PyMT4 တွင်:** `normalize_lot` သည် မည်သည့်တန်ဖိုးကိုမဆို broker ၏ ခွင့်ပြုထားသော အပိုင်းအခြားနှင့် အဆင့်သို့ ချိန်ညှိသည်:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

အနည်းဆုံး/အများဆုံး/အဆင့် အကြမ်းသည် ရှင်းလင်းစွာ လိုအပ်ပါက MT4Account အဆင့်ရှိ
`symbol_params_many` မှ ရရှိသည်။

---

## 🔑 Configuration ဝေါဟာရများ

### ဆက်တင်ဖိုင်
ဥပမာများသည် ချိတ်ဆက်မှု ဆက်တင်များကို `examples/0_common/settings.json` မှ ဖတ်သည်:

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

`examples/0_common/demo_helpers.py` သည် ဤဖိုင်ကို တင်ပြီး သတ်မှတ်ထားသောအခါ ဖိုင်ကို
အစားထိုးသော environment variable နှစ်ခုကိုလည်း လိုက်နာသည်:

```bash
MRPC_API_KEY=mrpc_live_...        # api_key ကို အစားထိုးသည်
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server ကို အစားထိုးသည်
```

**Python တွင် တင်ပါ:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **အစစ်အမှန် အထောက်အထားများကို ဘယ်တော့မှ commit မလုပ်ပါနှင့်။** commit လုပ်ထားသော `settings.json` သည်
> နေရာယူသူများနှင့်အတူ ပါရှိသည်၊ `.terminal_id` ကို git မှ လျစ်လျူရှုထားသည်။

---

## အစိတ်အပိုင်းများအကြား ဝေါဟာရများ

### အစုလိုက် လုပ်ဆောင်မှုများ
order အများအပြားပေါ်တွင် လုပ်ဆောင်ချက်တစ်ခုကို တစ်ပြိုင်နက် အကောင်အထည်ဖော်ခြင်း။

**Method များ (MT4Sugar):**
```python
# ဖွင့်ထားသော order အားလုံးကို ပိတ်ပါ (စစ်ထုတ်နိုင်သည်)
await sugar.close_all()                    # အားလုံး
await sugar.close_all(symbol="EURUSD")     # symbol အလိုက်
await sugar.close_all(only_profit=True)    # အမြတ်ရသူများသာ

# pending order များကို ပယ်ဖျက်ပါ
await sugar.cancel_pendings(symbol="EURUSD")
```

**အသုံးပြုမှု:** အရေးပေါ် ထွက်ခြင်း၊ session အဆုံး သန့်ရှင်းရေး၊ strategy ပြန်လည်သတ်မှတ်ခြင်း။

---

### 📝 History မေးမြန်းမှုများ
ခွဲခြမ်းစိတ်ဖြာရန် အတိတ် order များကို ပြန်ရယူခြင်း။

**အောက်ခြေအဆင့် (MT4Account):**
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

**အပေါ်အဆင့် (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**အသုံးပြုမှု:** စွမ်းဆောင်ရည် ခွဲခြမ်းစိတ်ဖြာမှု၊ trade မှတ်တမ်း၊ strategy အတည်ပြုခြင်း။

---

### ပညာရေး ပရောဂျက်

PyMT4 ဥပမာများနှင့် helper များသည် ပညာရေး ပစ္စည်းများနှင့် API သရုပ်ပြများ ဖြစ်ပြီး production trading စနစ်များ **မဟုတ်ပါ**။

**အကျိုးသက်ရောက်မှုများ:**

- code နှင့် ပုံစံများကို လေ့လာပါ ✅
- သင့်လိုအပ်ချက်အတွက် ပြင်ဆင်ပါ ✅
- demo အကောင့်များတွင် စမ်းသပ်ပါ ✅
- သင့် strategy များအတွက် ပုံစံအဖြစ် အသုံးပြုပါ ✅
- အစစ်အမှန် ငွေဖြင့် ရှိသည့်အတိုင်း မသုံးပါနှင့် ❌
- production အဆင့် risk စီမံခန့်ခွဲမှုကို မမျှော်လင့်ပါနှင့် ❌

**မှတ်ထားပါ:** ဤအရာများသည် ပညာရေး ဥပမာများဖြစ်ပြီး စစ်မြေပြင်တွင် စမ်းသပ်ပြီးသော production စနစ်များ မဟုတ်ပါ။

---

## Python အလိုက် ပုံစံများ

### Exception ကိုင်တွယ်ခြင်း
API အမှားများအတွက် Python ၏ အမှားကိုင်တွယ်မှု ယန္တရား။

**ချိတ်ဆက်မှု / API exception များ:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"ချိတ်ဆက်မှု မအောင်မြင်: {e}")
except ApiExceptionMT4 as e:
    print(f"API အမှား: {e}")
```

**Trading လုပ်ဆောင်မှု အမှားများ (Sugar အလွှာ):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order ဖွင့်ပြီး: ticket {ticket}")
except OrderRejected as e:
    print(f"Order ငြင်းပယ်ခံရသည်: {e}")
except MT4Error as e:
    print(f"SDK အမှား: {e}")
```

---

### Type Hint များ
IDE ပံ့ပိုးမှု ပိုကောင်းစေရန် Python ၏ ရွေးချယ်နိုင်သော static typing။

**PyMT4 code အားလုံးသည် type hint ကို အသုံးပြုသည်:**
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
    """BUY market order ကို ဖွင့်သည်။ ticket နံပါတ်ကို ပြန်ပေးသည်။"""
    ...
```

**အကျိုးကျေးဇူးများ:**

- IDE အလိုအလျောက် ဖြည့်စွက်ခြင်း
- Static type စစ်ဆေးခြင်း (mypy)
- runtime မတိုင်မီ အမှားများကို ဖမ်းခြင်း

---

### 🧱 Enum များ
protobuf တန်ဖိုးများအတွက် အမည်ပေးထားသော ကိန်းသေများ။

**PyMT4 enum များသည် ထုတ်ပေးထားသော `mt4_term_api_*_pb2` module များပေါ်တွင် ရှိသည်:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Order လုပ်ဆောင်ချက် (order_send က အသုံးပြုသည်)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# History စီရန် ပုံစံ
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar အဆင့်တွင် enum များကို တိုက်ရိုက် ထိတွေ့ရခဲသည် — `"buy"` / `"sell"`၊
> pip အကွာအဝေးနှင့် ဈေးနှုန်းများကို ပေးပြီး SDK က မှန်ကန်သော enum တန်ဖိုးများသို့ ချိတ်ဆက်ပေးသည်။

**စာရွက်စာတမ်း:** [Enum အသုံးပြုမှု ကိုးကားချက်](ENUMS_USAGE_REFERENCE.md)

---

## ဆက်လက်ကြည့်ရန်

- **[MT4Account API ကိုးကားချက်](../MT4Account/MT4Account.Master.Overview.md)** - Low-level API ကိုးကားချက်
- **[MT4Service အကျဉ်းချုပ်](../MT4Service/MT4Service.Overview.md)** - Typed facade API
- **[MT4Sugar ကိုးကားချက်](../MT4Sugar/MT4Sugar.Master.Overview.md)** - High-level Sugar API
- **[gRPC Stream စီမံခန့်ခွဲမှု](GRPC_STREAM_MANAGEMENT.md)** - streaming subscription များအတွက် လမ်းညွှန်
- **[Return Code ကိုးကားချက်](RETURN_CODES_REFERENCE.md)** - Return code ကိုးကားချက်
- **[အသုံးပြုသူ Code Sandbox လမ်းညွှန်](USERCODE_SANDBOX_GUIDE.md)** - စိတ်ကြိုက် code ရေးနည်း
- **[သင့်ပထမဆုံး ပရောဂျက်](Your_First_Project.md)** - setup နှင့် အမြန်စတင်ရန် လမ်းညွှန်
- **[Enum အသုံးပြုမှု ကိုးကားချက်](ENUMS_USAGE_REFERENCE.md)** - ရရှိနိုင်သော enum အားလုံး
- **[Protobuf Inspector လမ်းညွှန်](PROTOBUF_INSPECTOR_GUIDE.md)** - protobuf type များကို လေ့လာပါ

---

"လုံခြုံစွာ trade လုပ်ပါ၊ သန့်ရှင်းစွာ code ရေးပါ၊ သင့် async function များ အမြဲ ချောမွေ့စွာ await ဖြစ်ပါစေ။"
