# PyMT4 சொற்களஞ்சியம்

> திட்டத்திற்கே உரிய சொற்களும் கருத்துகளும். இந்தச் சொற்களஞ்சியம் PyMT4 கட்டமைப்பு, கூறுகள், மற்றும் codebase முழுவதும் பயன்படுத்தப்படும் வர்த்தக தானியக்கச் சொற்களை உள்ளடக்கியது.

---

## 🏗️ கட்டமைப்புச் சொற்கள்

### மூன்று அடுக்கு கட்டமைப்பு

PyMT4-இன் முதன்மை வடிவமைப்பு முறை; மூன்று சுருக்க நிலைகள்:

- **அடுக்கு 1 (MT4Account):** MT4 terminal-உடன் கீழ்நிலை gRPC தொடர்பு
- **அடுக்கு 2 (MT4Service):** MT4Account மீதான typed facade; வசதியான trade helper-கள் உடன்
- **அடுக்கு 3 (MT4Sugar):** தயார் முறைகளுடன் உயர்நிலை ஒரே வரி API

---

### MT4Account

**🔹 அடுக்கு 1 - கீழ்நிலை API**

gRPC நெறிமுறை வழியாக MT4 terminal-ஐ நேரடியாக அணுகும் அடிப்படை அடுக்கு.

**முக்கிய பண்புகள்:**

- MT4 terminal-க்கு raw gRPC அழைப்புகள்
- தானியங்கி மறுஇணைப்புடன் உள்ளமைந்த இணைப்பு மீள்திறன் (`execute_with_reconnect`)
- protobuf Request/Response பொருள்களுடன் செயல்படும்
- முழுக் கட்டுப்பாடு, அதிகபட்ச சிக்கல்
- **18 முதன்மை API method-கள்** (கணக்கு, order-கள், வரலாறு, symbol/quote-கள், வர்த்தகம், streaming) மற்றும் இணைப்பு & stream helper-கள்
- protobuf Data பொருள்களைத் திருப்பி அளிக்கும்
- terminal session GUID (`terminalInstanceGuid`) வழியாக session மேலாண்மை

**எப்போது பயன்படுத்த வேண்டும்:** நுணுக்கமான கட்டுப்பாடு, தனிப்பயன் ஒருங்கிணைப்புகள், தனிப்பயன் wrapper-கள் உருவாக்க வேண்டிய மேம்பட்ட பயனர்கள்.

**இடம்:** `package/MetaRpcMT4/mt4_account.py` (~1200 வரிகள்)

**ஆவணம்:** [MT4Account API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 அடுக்கு 2 - Typed Facade**

proto boilerplate இல்லாமல் எளிய method signature-களை வழங்கும் நடு அடுக்கு.

**முக்கிய பண்புகள்:**

- **MT4Account-இன் அனைத்து 18 செயல்பாடுகளையும்** ஒன்றுக்கு ஒன்று சுற்றும் (அதே பெயர்கள்: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- வசதியான **trade helper-கள்** சேர்க்கும்: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- பகிரப்பட்ட order default-களுக்கு `order_send_with_defaults` / `set_trade_defaults`
- `service.sugar` property வழியாக உயர்நிலை அடுக்கை வெளிப்படுத்தும்
- முதன்மை நோக்கம்: MT4Sugar கட்டப்படும் கட்டமைப்பு middleware அடுக்கு

**எப்போது பயன்படுத்த வேண்டும்:** Sugar-ஐ விட அதிகக் கட்டுப்பாடும் MT4Account-ஐ விடக் குறைந்த boilerplate-உம் தேவைப்படும் தனிப்பயன் strategy-களை உருவாக்கும்போது.

**இடம்:** `app/MT4Service.py` (~985 வரிகள்)

**ஆவணம்:** [MT4Service மேலோட்டம்](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 அடுக்கு 3 - வசதி API**

பொதுவான வர்த்தகச் செயல்பாடுகளுக்கான உயர்நிலை API.

**முக்கிய பண்புகள்:**

- Async context-manager ஆதரவு (`async with MT4Sugar(service) as sugar`)
- Pips-முதன்மை helper-கள் (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- அறிவார்ந்த default-களுடன் ஒருங்கிணைந்த order நுழைவு (`place_order`) (`set_defaults` / `with_defaults`)
- ஒரே வரி செயல்பாடுகளும் பின்னணி watcher-களும்
- எல்லா இடங்களிலும் type hint-கள்
- **~60 உயர்நிலை method-கள்**
- பெரும்பாலான பயன்பாடுகளுக்கு **சிறந்த தொடக்கப் புள்ளி**

**முக்கிய அம்சங்கள்:**

- `buy_market(symbol, lots=...)` - market order திறக்க ஒரே வரி
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - risk அடிப்படையில் தானியங்கி lot அளவீடு
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - pips-இல் SL/TP-உடன் திறத்தல்
- `set_trailing_stop(ticket, distance_pips=...)` - server-side பாணி trailing
- `close_all(symbol=...)` - மொத்த மூடல் / அவசர வெளியேற்றம்

**எப்போது பயன்படுத்த வேண்டும்:** விரைவு உருவாக்கம், முன்மாதிரி, எளிய strategy-கள், விரைவு script-கள்.

**இடம்:** `app/MT4Sugar.py` (~2230 வரிகள்)

**ஆவணம்:** [MT4Sugar குறிப்பு](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python-க்கே உரிய கருத்துகள்

### Async/Await முறை
Python-இன் உள்ளமைந்த ஒத்திசைவற்ற நிரலாக்க மாதிரி.

**PyMT4-இல் உள்ள அனைத்து method-களும் async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # பொருளை உருவாக்கி இணைக்கவும்
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # அனைத்து async செயல்பாடுகளுக்கும் 'await' பயன்படுத்த வேண்டும்
    summary = await account.account_summary()
    print(f"Balance: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# async செயல்பாட்டை இயக்கவும்
asyncio.run(main())
```

**ஏன் async?**

- gRPC அழைப்புகளுக்குத் தடையற்ற I/O
- பல செயல்பாடுகளுக்கு சிறந்த செயல்திறன்
- streaming தரவை திறமையாகக் கையாள முடியும்
- network செயல்பாடுகளுக்கான நிலையான Python முறை

**ஆவணம்:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass-கள்
Python-இன் கட்டமைக்கப்பட்ட தரவுக் கொள்கலன்கள்.

**Strategy அடுக்கு `@dataclass` preset-களைப் பயன்படுத்துகிறது** — தெளிவான, typed உள்ளமைவுக்கு:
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

> கணக்குத் தரவு (`account_summary`) **protobuf பொருளாக** வரும்; dataclass அல்ல.
> அதன் typed field-களை நேரடியாக அணுகவும்:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**dataclass-களின் நன்மைகள்:**

- IDE autocomplete-க்கு type hint-கள்
- தெளிவான attribute அணுகல் (dict key-கள் இல்லை)
- தானியங்கி `__repr__` மற்றும் `__eq__`

---

### Async Generator-கள்
தரவை ஒத்திசைவற்ற முறையில் stream செய்ய Python-இன் வழி.

**கீழ்நிலை streaming method-கள் async generator-களைத் திருப்பி அளிக்கும்:**
```python
# Streaming ஒரு async generator-ஐத் திருப்பி அளிக்கும்
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # எப்போது வேண்டுமானாலும் நிறுத்தலாம்
    if some_condition:
        break

# loop வெளியேறும்போது தானியங்கி சுத்தம்
```

**முக்கிய விதிகள்:**

- தரவைப் பெற `async for` பயன்படுத்தவும்
- break செய்தால் generator தானாக நிற்கும்
- கைமுறை சுத்தம் தேவையில்லை

**timeout-உடன் எடுத்துக்காட்டு:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("செயலாக்க timeout")
```

---

### கணக்கு நிலையைப் படித்தல்
MT4Sugar balance/equity-ஐ property-களாக **வெளிப்படுத்துவதில்லை**. கணக்கு நிலை
`account_summary()`-இலிருந்து வரும் (Service அல்லது Account வழியாக); இது protobuf பொருளைத் திருப்பி அளிக்கும்:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

நேரடி விலைகளுக்கு, Sugar quote helper-களைப் பயன்படுத்தவும்:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # pips-இல் spread
```

---

### Context Manager-கள்
வளங்களைத் தானாகச் சுத்தம் செய்ய Python-இன் முறை.

**MT4Sugar `async with`-ஐ ஆதரிக்கிறது:**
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

# context manager-உடன் sugar-ஐப் பயன்படுத்தவும்
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# கைமுறை channel சுத்தம் இன்னும் பரிந்துரைக்கப்படுகிறது
await account.channel.close()
```

**ஏன் context manager-கள்?**

- தெளிவான code அமைப்பு
- நிலையான Python முறை
- வரம்புக்குட்பட்ட வளப் பயன்பாடு

**முக்கியம்: கைமுறை channel சுத்தம்**

`account.channel` என்பது MT4 terminal-க்கான gRPC இணைப்பு. `await account.channel.close()`-ஐ அழைத்து:

- நிலையான gRPC இணைப்பை மூடவும்
- network வளங்களை விடுவிக்கவும்
- இணைப்பு கசிவுகளைத் தடுக்கவும்

**சரியான சுத்தத்துடன் பரிந்துரைக்கப்பட்ட முறை:**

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

    # இங்கே வேலை செய்யவும்
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # எப்போதும் சுத்தம் செய்யவும்
```

---

## 📦 தொழில்நுட்பக் கருத்துகள்

### இயல்பாக்கம்
வர்த்தக அளவுருக்களை broker தேவைகளுக்கு ஏற்பச் சரிசெய்தல்.

**எவை இயல்பாக்கப்படும்:**

- **அளவுகள் (lots):** broker-இன் volume step-க்கு வட்டமிடப்படும் (எ.கா. 0.01)
- **விலைகள்:** symbol-இன் digits/tick size-க்கு வட்டமிடப்படும் (எ.கா. EURUSD-க்கு 5 தசம இடங்கள்)

**PyMT4-இல்:** நீங்கள் ஊகிக்க வேண்டியதில்லை என்பதற்காக MT4Sugar வெளிப்படையான helper-களை வழங்குகிறது:

```python
# lot அளவை broker-இன் volume step-க்கு வட்டமிடவும்
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# விலையை symbol-இன் digits-க்கு வட்டமிடவும்
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# symbol-க்கான Point / pip அளவு
point = await sugar.point("EURUSD")       # எ.கா. 0.00001 (5-இலக்க broker)
pip   = await sugar.pip_size("EURUSD")    # எ.கா. 0.0001
```

> `buy_market` / `buy_limit` / … lot-களையும் விலைகளையும் உள்ளேயே இயல்பாக்கும்; எனவே
> உங்கள் சொந்தக் கணக்கீடுகளுக்கு மட்டுமே கைமுறை இயல்பாக்கம் தேவை.

---

### Risk அடிப்படையிலான Lot கணக்கீடு
நிலையான lot அளவுக்குப் பதிலாக கணக்கு risk அடிப்படையில் position அளவைக் கணக்கிடுதல்.

**Method-கள் (MT4Sugar):**

```python
# கொடுக்கப்பட்ட % risk மற்றும் pips-இல் SL தூரத்திற்கான lot அளவு
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# risk அடிப்படையிலான lot-ஐப் பயன்படுத்தித் திறக்கவும்
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# கொடுக்கப்பட்ட lot + SL தூரத்திற்கான பண risk
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**பயன்பாடு:** அனைத்து வர்த்தகங்களிலும் சீரான risk மேலாண்மை.

---

### Point-களும் Pip-களும்
**Point:** ஒரு symbol-க்கான மிகச்சிறிய விலை நகர்வு (1 tick).

**Pip:** பாரம்பரிய forex அலகு (பெரும்பாலான ஜோடிகளுக்கு 0.0001).

**தொடர்பு:**

- **5-இலக்க broker-கள்:** 1 pip = 10 point-கள் (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **3-இலக்க broker-கள்:** 1 pip = 10 point-கள் (USDJPY: 110.000 → 110.010 = 1 pip)

**PyMT4-இல்:** MT4Sugar **pips-முதன்மை** — கைக் கணக்கீட்டுக்குப் பதிலாக helper-களால் மாற்றவும்:

```python
# pip அளவு / point அளவு
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# pips <-> முழுமையான விலை வேறுபாட்டை மாற்றவும்
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Pip அடிப்படையிலான Order நுழைவு
SL/TP-ஐ pips-இல் குறிப்பிட்டு order-களைத் திறத்தல் (forex வர்த்தகர்களுக்குப் பழக்கமானது).

**Method-கள் (MT4Sugar):**

```python
# pips-இல் SL/TP-உடன் market order-கள்
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Pending order-கள்: முழுமையான விலை + pips-இல் SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> pip வகைகளுக்குப் பதிலாக முழுமையான `sl_price=` / `tp_price=`-ஐயும் அனுப்பலாம்.

---

### Trailing Stop
லாபத் திசையில் விலையைப் பின்தொடரும் இயங்குநிலை Stop Loss.

**PyMT4-இல்:** MT4Sugar உங்களுக்காக பின்னணி trailing worker-ஐ இயக்கும்:

```python
# trailing தொடங்கவும்: SL-ஐ விலைக்குப் பின்னால் ~20 pips வைத்து, 5-pip படிகளில் புதுப்பிக்கவும்
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# அந்த ticket-இன் trailing-ஐ நிறுத்தவும்
await sugar.unset_trailing_stop(ticket)
```

**பயன்பாடு:** போக்குச் சந்தைகளில் லாபத்தைப் பூட்டுதல்.

---

### Breakeven
risk-ஐ நீக்க Stop Loss-ஐ நுழைவு விலைக்கு (அல்லது அதற்கு அப்பால்) நகர்த்துதல்.

**Method-கள் (MT4Sugar):**
```python
# நுழைவு விலையிலிருந்து breakeven விலையைக் கணக்கிடவும் (sync helper — await தேவையில்லை)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# order போதுமான அளவு லாபத்தில் இருக்கும்போது SL-ஐ தானாக breakeven-க்கு நகர்த்தவும்
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# அல்லது SL-ஐ கைமுறையாக முழுமையான விலைக்கு நகர்த்தவும்
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### Hedging
தற்போதைய லாப/நஷ்ட நிலையைப் பூட்ட எதிர் order திறத்தல்.

**செயலாக்கம்:**
```python
# முதன்மை order
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... விலை உங்களுக்கு எதிராக நகர்கிறது ...

# Hedge
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**எச்சரிக்கை:** அனைத்து broker-களும்/ஒழுங்குமுறைகளும் hedging-ஐ அனுமதிப்பதில்லை. அமெரிக்க broker-கள் பொதுவாக இதை ஆதரிப்பதில்லை.

---

### Pending Order
விலை குறிப்பிட்ட நிலையை அடையும்போது தானாகச் செயல்படும் order.

**வகைகள்:**

- **BUY LIMIT:** தற்போதைய விலைக்குக் கீழே வாங்குதல் (பின்னடைவு, பின் உயர்வு எதிர்பார்ப்பு)
- **SELL LIMIT:** தற்போதைய விலைக்கு மேலே விற்றல் (ஏற்றம், பின் இறக்கம் எதிர்பார்ப்பு)
- **BUY STOP:** தற்போதைய விலைக்கு மேலே வாங்குதல் (மேல்நோக்கிய breakout)
- **SELL STOP:** தற்போதைய விலைக்குக் கீழே விற்றல் (கீழ்நோக்கிய breakout)

**Method-கள் (MT4Sugar):**
```python
# SL/TP இல்லாமல் Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# pips-இல் SL/TP-உடன் Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# முழுமையான SL/TP-உடன் Sell stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# pending order-களை ரத்து செய்யவும் (விருப்பமாக symbol/magic மூலம் வடிகட்டலாம்)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC மற்றும் நெறிமுறைச் சொற்கள்

### gRPC
HTTP/2-ஐப் பயன்படுத்தும் உயர் செயல்திறன் RPC (Remote Procedure Call) framework.

**PyMT4-இல்:**

- MT4Account அடுக்கு MetaRPC gateway-க்கு gRPC request-களை அனுப்பும்
- அனைத்து செயல்பாடுகளுக்கும் Request/Response முறை
- தடையற்ற அழைப்புகளுக்கு Async/await

**இணைப்பு அமைப்பு:**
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

**ஆவணம்:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - Google-இன் மொழி-நடுநிலை தரவு serialization வடிவம்.

**PyMT4-இல்:**

- அனைத்து MT4Account method-களும் protobuf Request/Response செய்திகளைப் பயன்படுத்தும்
- `MetaRpcMT4.mt4_term_api_*_pb2` module-களாக உருவாக்கப்படும்
- திறமையான binary serialization, type-safe செய்தி அமைப்புகள்

**எடுத்துக்காட்டு:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM மதிப்புகள் உருவாக்கப்பட்ட pb2 module-களில் உள்ளன
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account protobuf Data பொருள்களைத் திருப்பி அளிக்கும். MT4Service மற்றும் MT4Sugar நீங்கள் பொதுவாகத் தேவைப்படும் பகுதிகளை
> எளிய Python type-களாக (float, int, dict, int ticket) பிரித்து எடுக்கும்.

---

### Return Code-களும் பிழைகளும்
PyMT4-இல் வர்த்தகத் தோல்விகள் எவ்வாறு வெளிப்படும்.

- சேவையகம் பிழை திருப்பி அனுப்பும்போது **MT4Account** `ApiExceptionMT4`-ஐ எழுப்பும்; இணைப்பதற்கு
  முன் method அழைத்தால் `ConnectExceptionMT4`-ஐ எழுப்பும்.
- **MT4Sugar** கட்டமைக்கப்பட்ட விவரங்களுடன் `MT4Error` துணைவகுப்புகளை (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) எழுப்பும்.
- Order helper-கள் வெற்றி பெற்றால் **ticket எண்ணை** (`int`) திருப்பி அளிக்கும்.

**எடுத்துக்காட்டு:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"வர்த்தகம் வெற்றி! Ticket: {ticket}")
except OrderRejected as e:
    print(f"Order நிராகரிக்கப்பட்டது: {e}")
except ApiExceptionMT4 as e:
    print(f"சேவையகப் பிழை: {e}")
```

**ஆவணம்:** [Return Code-கள் குறிப்பு](RETURN_CODES_REFERENCE.md)

---

### 📡 Streaming முறை
நேரடித் தரவு stream-கள்.

**கீழ்நிலை (MT4Account-இல் async generator-கள்):**
```python
# tick தரவை stream செய்யவும்
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # தானியங்கி சுத்தம்

# வர்த்தக நிகழ்வுகளை stream செய்யவும்
async for ev in account.on_trade():
    print(f"வகை: {ev.type}")

# திறந்த order P&L புதுப்பிப்புகளை stream செய்யவும்
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**உயர்நிலை (MT4Sugar-இல் callback watcher-கள்):**
```python
# callback-ஐப் பதிவு செய்யவும்; watch id-ஐத் திருப்பி அளிக்கும்
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... பின்னர் ...
await sugar.unwatch(watch_id)
```

**timeout-உடன் (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # அதிகபட்சம் 60 வினாடிகள்
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**ஆவணம்:** [gRPC Stream மேலாண்மை](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ வர்த்தகச் சொற்கள்

### அடிப்படை வர்த்தகச் சொற்கள்

MT4-உடன் பணியாற்றுவதற்கு முன் ஒவ்வொரு வர்த்தகரும் புரிந்துகொள்ள வேண்டிய முதன்மை வர்த்தகக் கருத்துகள்.

| சொல் | விளக்கம் | எடுத்துக்காட்டு / விவரங்கள் |
|------|-------------|-------------------|
| **Bid** | broker உங்களிடமிருந்து **வாங்கும்** விலை (நீங்கள் Bid-இல் **விற்கிறீர்கள்**) | EURUSD Bid: 1.10000 |
| **Ask** | broker உங்களுக்கு **விற்கும்** விலை (நீங்கள் Ask-இல் **வாங்குகிறீர்கள்**) | EURUSD Ask: 1.10002 |
| **Spread** | Ask மற்றும் Bid இடையிலான வேறுபாடு (broker-இன் கட்டணம்) | Ask 1.10002 − Bid 1.10000 = 2 pips spread |
| **Long / Buy** | BUY order திறத்தல் (விலை உயரும்போது லாபம்) | 1.10000-இல் EURUSD வாங்கி, 1.10050-இல் மூடினால் = +50 pips |
| **Short / Sell** | SELL order திறத்தல் (விலை இறங்கும்போது லாபம்) | 1.10000-இல் EURUSD விற்று, 1.09950-இல் மூடினால் = +50 pips |
| **Order** | கணக்கில் ஒரு வர்த்தகம் — market அல்லது pending (MT4-இல் ஒரே order பட்டியல்) | BUY 0.1 lot EURUSD at 1.10000 |
| **Market Order** | தற்போதைய விலையில் உடனடியாகச் செயல்படும் order | தற்போதைய Ask விலையில் EURUSD வாங்குதல் |
| **Pending Order** | விலை ஒரு நிலையை அடையும்போது தானாகத் தூண்டப்படும் order | BUY LIMIT at 1.09950 |
| **Lot / Volume** | position அளவு (1 lot = அடிப்படை நாணயத்தின் 100,000 அலகுகள்) | 0.01 lot = 1,000 அலகுகள் (micro lot) |
| **Stop Loss (SL)** | தானியங்கி நஷ்டக் கட்டுப்பாட்டு வெளியேற்றத்திற்கான விலை நிலை | 1.09950-இல் SL நஷ்டத்தை 50 pips-க்கு வரம்பிடும் |
| **Take Profit (TP)** | தானியங்கி லாப எடுப்பு வெளியேற்றத்திற்கான விலை நிலை | 1.10050-இல் TP 50 pips லாபத்தைப் பூட்டும் |
| **Pip** | விலை நகர்வின் நிலையான அலகு (பெரும்பாலான forex-க்கு 0.0001) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | மிகச்சிறிய விலை நகர்வு (1 tick) | 5-இலக்க broker-க்கு: 1 pip = 10 point-கள் |
| **Leverage** | broker-இடமிருந்து கடன் வாங்கிய மூலதனம் (எ.கா. 1:100) | 1:100-உடன், $1,000 margin-ஆல் $100,000-ஐக் கட்டுப்படுத்தலாம் |
| **Margin** | திறந்த order-களுக்கான பிணையமாகப் பூட்டப்பட்ட நிதி | 1 lot EURUSD at 1:100 ≈ $1,000 margin |
| **Free Margin** | புதிய order-களைத் திறக்கக் கிடைக்கும் நிதி | Equity − Margin |
| **Balance** | திறந்த order-களைக் கருதாத கணக்கு நிதி | தொடக்க வைப்பு + மூடப்பட்ட வர்த்தகங்களின் P/L |
| **Equity** | தற்போதைய கணக்கு மதிப்பு (Balance ± மிதக்கும் P/L) | Balance $10,000 + மிதக்கும் $500 = Equity $10,500 |
| **Floating P/L** | திறந்த order-களின் உணரப்படாத லாபம்/நஷ்டம் | Order தற்போது +$50 (இன்னும் மூடப்படவில்லை) |
| **Margin Level** | Equity-க்கும் Margin-க்கும் உள்ள விகிதம் (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Margin Level ஒரு வரம்புக்குக் கீழே இறங்கும்போது எச்சரிக்கை | Broker 100% Margin Level-இல் எச்சரிக்கும் |
| **Stop Out** | Margin Level மிகக் குறைவாக இருக்கும்போது கட்டாய மூடல் | Broker ~50% Margin Level-இல் order-களை மூடும் |
| **Drawdown** | உச்ச balance/equity-இலிருந்து வீழ்ச்சி | உச்சம் $11,000 → $10,000 = $1,000 drawdown |
| **Slippage** | எதிர்பார்த்த விலைக்கும் செயல்படுத்தப்பட்ட விலைக்கும் உள்ள வேறுபாடு | கோரப்பட்டது 1.10000, நிரப்பப்பட்டது 1.10003 = 3 pts slippage |

**API பயன்பாட்டிற்கு முக்கியமானது:**

```python
# விலைகள்
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# கணக்கு நிலை
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# திறந்த order-கள்
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# order-ஐ மூடவும்
await sugar.close(buy_ticket)

# SL/TP-ஐ மாற்றவும் (முழுமையான விலைகள்)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### Risk தொகை
Stop Loss தாக்கினால் நீங்கள் இழக்கத் தயாராக இருக்கும் கணக்குத் தொகை.

**பயன்படுத்தப்படும் இடம்:**

```python
# 50-pip SL-உடன் 2% risk-க்கான lot அளவு
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# risk அடிப்படையிலான lot-உடன் திறக்கவும்
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### Grid வர்த்தகம்
தற்போதைய விலையைச் சுற்றி சம இடைவெளிகளில் பல pending order-களை வைக்கும் strategy.

**எவ்வாறு செயல்படுகிறது:**

1. தற்போதைய விலைக்குக் கீழே Buy Limit order-களை வைக்கவும் (எ.கா. ஒவ்வொரு 20 pips-க்கும்)
2. தற்போதைய விலைக்கு மேலே Sell Limit order-களை வைக்கவும் (எ.கா. ஒவ்வொரு 20 pips-க்கும்)
3. விலை அலைபாயும்போது, order-கள் தூண்டப்பட்டு TP-இல் மூடப்படும்
4. வரம்புக்குட்பட்ட சந்தைகளில் சிறப்பாகச் செயல்படும்

**செயலாக்கம்:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask-க்குக் கீழே Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid-க்கு மேலே Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> திட்டம் தயார் `grid_dca` orchestrator-ஐ வழங்குகிறது — Strategies ஆவணங்களைப் பார்க்கவும்.

**எச்சரிக்கை:** அதிக ஏற்ற இறக்கம் பல order-களைத் தூண்டி, வெளிப்பாட்டை அதிகரிக்கலாம்.

---

### Scalping
சிறிய லாபங்களுடன் (5–25 pips) இறுக்கமான stop-களுடன் (10–20 pips) விரைவு strategy.

**செயலாக்கம்:**
```python
# 10-pip SL, 15-pip TP-உடன் scalp
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### செய்தி வர்த்தகம் (OCO Straddle)
முக்கிய செய்தி நிகழ்வுக்கு முன் விலையின் இரு பக்கங்களிலும் stop order-களை வைத்தல்.

**செயலாக்கம்:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... ஒரு பக்கம் தூண்டப்பட்ட பிறகு, மீதமுள்ள pending order-ஐ நீக்கவும் ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> திட்டம் தயார் `oco_straddle` orchestrator-ஐ வழங்குகிறது — Strategies ஆவணங்களைப் பார்க்கவும்.

**எச்சரிக்கை:** செய்திகளின் போது slippage இரு order-களையும் தூண்டலாம்.

---

### Volume வரம்புகள்
order அளவில் broker கட்டுப்பாடுகள் (min / max / step).

**PyMT4-இல்:** `normalize_lot` எந்த மதிப்பையும் broker-இன் அனுமதிக்கப்பட்ட வரம்பு மற்றும் step-க்குள் பொருத்தும்:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

மூல min/max/step வெளிப்படையாகத் தேவைப்பட்டால், அவை MT4Account நிலையில்
`symbol_params_many`-இலிருந்து வரும்.

---

## 🔑 உள்ளமைவுச் சொற்கள்

### அமைப்புக் கோப்பு
எடுத்துக்காட்டுகள் இணைப்பு அமைப்புகளை `examples/0_common/settings.json`-இலிருந்து படிக்கும்:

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

`examples/0_common/demo_helpers.py` இந்தக் கோப்பை ஏற்றும்; அமைக்கப்பட்டால் கோப்பை மேலெழுதும் இரண்டு environment
variable-களையும் மதிக்கும்:

```bash
MRPC_API_KEY=mrpc_live_...        # overrides api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # overrides grpc_server
```

**Python-இல் ஏற்றவும்:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **உண்மையான சான்றுகளை ஒருபோதும் commit செய்ய வேண்டாம்.** commit செய்யப்பட்ட `settings.json`
> placeholder-களுடன் வரும்; `.terminal_id` git-ignored.

---

## கூறுகளுக்கு இடையிலான சொற்கள்

### தொகுதி செயல்பாடுகள்
ஒரே நேரத்தில் பல order-களில் ஒரு செயலைச் செயல்படுத்துதல்.

**Method-கள் (MT4Sugar):**
```python
# அனைத்து திறந்த order-களையும் மூடவும் (விருப்பமாக வடிகட்டலாம்)
await sugar.close_all()                    # அனைத்தும்
await sugar.close_all(symbol="EURUSD")     # symbol வாரியாக
await sugar.close_all(only_profit=True)    # லாபகரமானவை மட்டும்

# pending order-களை ரத்து செய்யவும்
await sugar.cancel_pendings(symbol="EURUSD")
```

**பயன்பாடு:** அவசர வெளியேற்றங்கள், session முடிவு சுத்தம், strategy மீட்டமைப்பு.

---

### 📝 வரலாற்று வினவல்கள்
பகுப்பாய்வுக்காக கடந்த order-களைப் பெறுதல்.

**கீழ்நிலை (MT4Account):**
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

**உயர்நிலை (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**பயன்பாடு:** செயல்திறன் பகுப்பாய்வு, வர்த்தகப் பதிவுகள், strategy சரிபார்ப்பு.

---

### கல்வித் திட்டம்

PyMT4 எடுத்துக்காட்டுகளும் helper-களும் கல்விப் பொருட்களும் API விளக்கங்களும் ஆகும்; production வர்த்தக அமைப்புகள் அல்ல.

**தாக்கங்கள்:**

- code மற்றும் முறைகளைப் படியுங்கள் ✅
- உங்கள் தேவைகளுக்கு மாற்றுங்கள் ✅
- demo கணக்குகளில் சோதியுங்கள் ✅
- உங்கள் strategy-களுக்கான வார்ப்புருக்களாகப் பயன்படுத்துங்கள் ✅
- உண்மையான பணத்துடன் உள்ளபடியே பயன்படுத்த வேண்டாம் ❌
- production-தர risk மேலாண்மையை எதிர்பார்க்க வேண்டாம் ❌

**நினைவில் கொள்ளுங்கள்:** இவை கல்வி எடுத்துக்காட்டுகள்; போரில் சோதிக்கப்பட்ட production அமைப்புகள் அல்ல.

---

## Python-க்கே உரிய முறைகள்

### Exception கையாளுதல்
API பிழைகளுக்கான Python-இன் பிழைக் கையாளுதல் பொறிமுறை.

**இணைப்பு / API exception-கள்:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"இணைப்பு தோல்வி: {e}")
except ApiExceptionMT4 as e:
    print(f"API பிழை: {e}")
```

**வர்த்தகச் செயல்பாட்டுப் பிழைகள் (Sugar அடுக்கு):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order திறக்கப்பட்டது: ticket {ticket}")
except OrderRejected as e:
    print(f"Order நிராகரிக்கப்பட்டது: {e}")
except MT4Error as e:
    print(f"SDK பிழை: {e}")
```

---

### Type Hint-கள்
சிறந்த IDE ஆதரவுக்கான Python-இன் விருப்ப நிலையான typing.

**அனைத்து PyMT4 code-உம் type hint-களைப் பயன்படுத்தும்:**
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
    """BUY market order-ஐத் திறக்கும். ticket எண்ணைத் திருப்பி அளிக்கும்."""
    ...
```

**நன்மைகள்:**

- IDE autocomplete
- நிலையான type சரிபார்ப்பு (mypy)
- இயக்கத்திற்கு முன் பிழைகளைப் பிடித்தல்

---

### 🧱 Enum-கள்
protobuf மதிப்புகளுக்கான பெயரிடப்பட்ட மாறிலிகள்.

**PyMT4 enum-கள் உருவாக்கப்பட்ட `mt4_term_api_*_pb2` module-களில் உள்ளன:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# Order செயல்பாடு (order_send பயன்படுத்தும்)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# வரலாற்று வரிசை முறை
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar நிலையில் நீங்கள் enum-களை நேரடியாக அரிதாகவே தொடுவீர்கள் — `"buy"` / `"sell"`,
> pip தூரங்கள் மற்றும் விலைகளை அனுப்புவீர்கள்; SDK அவற்றைச் சரியான enum மதிப்புகளுக்கு வரைபடமாக்கும்.

**ஆவணம்:** [Enum-கள் பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md)

---

## மேலும் பார்க்க

- **[MT4Account API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md)** - கீழ்நிலை API குறிப்பு
- **[MT4Service மேலோட்டம்](../MT4Service/MT4Service.Overview.md)** - Typed facade API
- **[MT4Sugar குறிப்பு](../MT4Sugar/MT4Sugar.Master.Overview.md)** - உயர்நிலை Sugar API
- **[gRPC Stream மேலாண்மை](GRPC_STREAM_MANAGEMENT.md)** - streaming subscription-களுக்கான வழிகாட்டி
- **[Return Code-கள் குறிப்பு](RETURN_CODES_REFERENCE.md)** - Return code-கள் குறிப்பு
- **[பயனர் Code Sandbox வழிகாட்டி](USERCODE_SANDBOX_GUIDE.md)** - தனிப்பயன் code எழுதுவது எப்படி
- **[உங்கள் முதல் திட்டம்](Your_First_Project.md)** - அமைப்பு மற்றும் விரைவு தொடக்க வழிகாட்டி
- **[Enum-கள் பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md)** - கிடைக்கும் அனைத்து enum-கள்
- **[Protobuf Inspector வழிகாட்டி](PROTOBUF_INSPECTOR_GUIDE.md)** - protobuf type-களை ஆராயுங்கள்

---

"பாதுகாப்பாக வர்த்தகம் செய்யுங்கள், code-ஐத் தெளிவாக எழுதுங்கள்; உங்கள் async செயல்பாடுகள் எப்போதும் நயமாக await செய்யட்டும்."
