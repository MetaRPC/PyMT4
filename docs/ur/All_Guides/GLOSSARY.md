# PyMT4 لغت

> پروجیکٹ کی مخصوص اصطلاحات اور تصورات۔ یہ لغت PyMT4 آرکیٹیکچر، اجزاء، اور کوڈ بیس میں استعمال ہونے والی ٹریڈنگ آٹومیشن کی اصطلاحات کا احاطہ کرتی ہے۔

---

## 🏗️ آرکیٹیکچرل اصطلاحات

### تین تہوں والا آرکیٹیکچر

PyMT4 کا بنیادی ڈیزائن پیٹرن، تین تجریدی سطحوں کے ساتھ:

- **تہہ 1 (MT4Account):** MT4 ٹرمینل کے ساتھ لو لیول gRPC مواصلت
- **تہہ 2 (MT4Service):** MT4Account پر ٹائپ شدہ facade، سہولت والے ٹریڈ ہیلپرز کے ساتھ
- **تہہ 3 (MT4Sugar):** تیار شدہ پیٹرنز کے ساتھ ہائی لیول ایک سطری API

---

### MT4Account

**🔹 تہہ 1 - لو لیول API**

بنیادی تہہ جو gRPC پروٹوکول کے ذریعے MT4 ٹرمینل تک براہِ راست رسائی فراہم کرتی ہے۔

**اہم خصوصیات:**

- MT4 ٹرمینل کو خام gRPC کالز
- خودکار دوبارہ کنکشن کے ساتھ بلٹ اِن کنکشن لچک (`execute_with_reconnect`)
- protobuf Request/Response آبجیکٹس کے ساتھ کام کرتی ہے
- مکمل اختیار، زیادہ سے زیادہ پیچیدگی
- **18 بنیادی API طریقے** (اکاؤنٹ، آرڈرز، ہسٹری، سمبلز/کوٹس، ٹریڈنگ، اسٹریمنگ) نیز کنکشن اور اسٹریم ہیلپرز
- protobuf Data آبجیکٹس واپس کرتی ہے
- ٹرمینل سیشن GUID (`terminalInstanceGuid`) کے ذریعے سیشن مینجمنٹ

**کب استعمال کریں:** اعلیٰ درجے کے صارفین جنہیں باریک بینی سے اختیار، حسبِ ضرورت انضمام، یا حسبِ ضرورت wrappers بنانے کی ضرورت ہو۔

**مقام:** `package/MetaRpcMT4/mt4_account.py` (~1200 سطریں)

**دستاویزات:** [MT4Account API حوالہ](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 تہہ 2 - ٹائپ شدہ facade**

درمیانی تہہ جو proto boilerplate کے بغیر سادہ طریقہ دستخط فراہم کرتی ہے۔

**اہم خصوصیات:**

- **MT4Account کے تمام 18 آپریشنز** کو ایک کے مقابلے میں ایک لپیٹتی ہے (وہی نام: `account_summary`، `opened_orders`، `orders_history`، `order_send`، `quote`، …)
- سہولت والے **ٹریڈ ہیلپرز** شامل کرتی ہے: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- مشترکہ آرڈر ڈیفالٹس کے لیے `order_send_with_defaults` / `set_trade_defaults`
- `service.sugar` پراپرٹی کے ذریعے ہائی لیول تہہ ظاہر کرتی ہے
- بنیادی مقصد: وہ آرکیٹیکچرل مڈل ویئر تہہ جس پر MT4Sugar بنایا گیا ہے

**کب استعمال کریں:** ایسی حسبِ ضرورت حکمتِ عملیاں بنانا جنہیں Sugar سے زیادہ اختیار چاہیے لیکن MT4Account سے کم boilerplate۔

**مقام:** `app/MT4Service.py` (~985 سطریں)

**دستاویزات:** [MT4Service جائزہ](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 تہہ 3 - سہولت API**

عام ٹریڈنگ آپریشنز کے لیے ہائی لیول API۔

**اہم خصوصیات:**

- async context-manager سپورٹ (`async with MT4Sugar(service) as sugar`)
- pips کو ترجیح دینے والے ہیلپرز (`sl_pips` / `tp_pips`، `pips_to_price`، `price_to_pips`)
- متحد آرڈر انٹری (`place_order`) ذہین ڈیفالٹس کے ساتھ (`set_defaults` / `with_defaults`)
- ایک سطری آپریشنز اور پس منظر کے واچرز
- ہر جگہ ٹائپ ہنٹس
- **~60 ہائی لیول طریقے**
- زیادہ تر استعمال کے لیے **بہترین نقطۂ آغاز**

**اہم فیچرز:**

- `buy_market(symbol, lots=...)` - مارکیٹ آرڈر کھولنے کے لیے ایک سطر
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - رسک کے مطابق خودکار لاٹ سائزنگ
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - pips میں SL/TP کے ساتھ کھولیں
- `set_trailing_stop(ticket, distance_pips=...)` - سرور سائیڈ طرز کی ٹریلنگ
- `close_all(symbol=...)` - اجتماعی بندش / ہنگامی اخراج

**کب استعمال کریں:** تیز ترقی، پروٹوٹائپنگ، سادہ حکمتِ عملیاں، فوری اسکرپٹس۔

**مقام:** `app/MT4Sugar.py` (~2230 سطریں)

**دستاویزات:** [MT4Sugar حوالہ](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python سے مخصوص تصورات

### Async/Await پیٹرن
Python کا بلٹ اِن غیر ہم وقتی پروگرامنگ ماڈل۔

**PyMT4 کے تمام طریقے async ہیں:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # بنائیں اور کنیکٹ کریں
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # تمام async آپریشنز کے لیے 'await' استعمال کرنا لازم ہے
    summary = await account.account_summary()
    print(f"بیلنس: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# async فنکشن چلائیں
asyncio.run(main())
```

**async کیوں؟**

- gRPC کالز کے لیے نان بلاکنگ I/O
- متعدد آپریشنز کے لیے بہتر کارکردگی
- اسٹریمنگ ڈیٹا کو مؤثر طریقے سے سنبھال سکتا ہے
- نیٹ ورک آپریشنز کے لیے Python کا معیاری پیٹرن

**دستاویزات:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclasses
Python کے ساختی ڈیٹا کنٹینرز۔

**Strategy تہہ صاف، ٹائپ شدہ کنفیگریشن کے لیے `@dataclass` پری سیٹس استعمال کرتی ہے:**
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

> اکاؤنٹ ڈیٹا (`account_summary`) **protobuf آبجیکٹ** کے طور پر واپس آتا ہے، dataclass کے طور پر نہیں۔
> اس کے ٹائپ شدہ فیلڈز تک براہِ راست رسائی حاصل کریں:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**dataclasses کے فوائد:**

- IDE آٹو کمپلیٹ کے لیے ٹائپ ہنٹس
- صاف ایٹریبیوٹ رسائی (dict کلیدیں نہیں)
- خودکار `__repr__` اور `__eq__`

---

### Async Generators
غیر ہم وقتی طور پر ڈیٹا اسٹریم کرنے کا Python طریقہ۔

**لو لیول اسٹریمنگ طریقے async generators واپس کرتے ہیں:**
```python
# اسٹریمنگ ایک async generator واپس کرتی ہے
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # کسی بھی وقت توڑ سکتے ہیں
    if some_condition:
        break

# لوپ ختم ہونے پر خودکار صفائی
```

**اہم قواعد:**

- ڈیٹا استعمال کرنے کے لیے `async for` استعمال کریں
- جب آپ break کریں تو generator خود رک جاتا ہے
- دستی صفائی کی ضرورت نہیں

**ٹائم آؤٹ کے ساتھ مثال:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("پروسیسنگ ٹائم آؤٹ")
```

---

### اکاؤنٹ کی حالت پڑھنا
MT4Sugar بیلنس/ایکوئٹی کو پراپرٹیز کے طور پر **ظاہر نہیں** کرتا۔ اکاؤنٹ کی حالت
`account_summary()` سے آتی ہے (Service یا Account کے ذریعے)، جو ایک protobuf آبجیکٹ واپس کرتا ہے:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

لائیو قیمتوں کے لیے Sugar کے کوٹ ہیلپرز استعمال کریں:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # pips میں اسپریڈ
```

---

### Context Managers
وسائل کی خودکار صفائی کے لیے Python کا پیٹرن۔

**MT4Sugar `async with` کو سپورٹ کرتا ہے:**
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

# context manager کے ساتھ sugar استعمال کریں
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# دستی channel صفائی اب بھی تجویز کی جاتی ہے
await account.channel.close()
```

**context managers کیوں؟**

- صاف کوڈ ساخت
- Python کا معیاری پیٹرن
- دائرہ کار میں وسائل کا استعمال

**اہم: دستی channel صفائی**

`account.channel` MT4 ٹرمینل سے gRPC کنکشن ہے۔ یہ کرنے کے لیے `await account.channel.close()` کال کریں:

- مستقل gRPC کنکشن بند کرنا
- نیٹ ورک وسائل آزاد کرنا
- کنکشن لیکس روکنا

**درست صفائی کے ساتھ تجویز کردہ پیٹرن:**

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

    # یہاں کام کریں
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # ہمیشہ صفائی کریں
```

---

## 📦 تکنیکی تصورات

### نارملائزیشن
بروکر کی ضروریات کے مطابق ٹریڈنگ پیرامیٹرز کی ایڈجسٹمنٹ۔

**کیا نارملائز ہوتا ہے:**

- **والیومز (لاٹس):** بروکر کے والیوم اسٹیپ پر راؤنڈ (مثلاً 0.01)
- **قیمتیں:** سمبل کے digits/tick size پر راؤنڈ (مثلاً EURUSD کے لیے 5 اعشاریے)

**PyMT4 میں:** MT4Sugar واضح ہیلپرز فراہم کرتا ہے تاکہ آپ کو اندازہ نہ لگانا پڑے:

```python
# لاٹ سائز کو بروکر کے والیوم اسٹیپ پر راؤنڈ کریں
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# قیمت کو سمبل کے digits پر راؤنڈ کریں
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# سمبل کے لیے Point / pip سائز
point = await sugar.point("EURUSD")       # مثلاً 0.00001 (5 ہندسوں والا بروکر)
pip   = await sugar.pip_size("EURUSD")    # مثلاً 0.0001
```

> `buy_market` / `buy_limit` / … لاٹس اور قیمتیں اندرونی طور پر نارملائز کرتے ہیں، اس لیے دستی
> نارملائزیشن صرف آپ کے اپنے حسابات کے لیے درکار ہے۔

---

### رسک پر مبنی لاٹ حساب
مقررہ لاٹ سائز کے بجائے اکاؤنٹ رسک کی بنیاد پر پوزیشن سائز کا حساب۔

**طریقے (MT4Sugar):**

```python
# دیے گئے % رسک اور pips میں SL فاصلے کے لیے لاٹ سائز
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# رسک پر مبنی لاٹ استعمال کر کے کھولیں
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# دیے گئے لاٹ + SL فاصلے کے لیے مالیاتی رسک
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**استعمال کا موقع:** تمام ٹریڈز میں یکساں رسک مینجمنٹ۔

---

### Points بمقابلہ Pips
**Point:** کسی سمبل کی سب سے چھوٹی قیمت حرکت (1 tick)۔

**Pip:** روایتی فاریکس اکائی (زیادہ تر جوڑوں کے لیے 0.0001)۔

**تعلق:**

- **5 ہندسوں والے بروکرز:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **3 ہندسوں والے بروکرز:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**PyMT4 میں:** MT4Sugar **pips کو ترجیح** دیتا ہے — ہاتھ سے حساب کے بجائے ہیلپرز سے تبدیل کریں:

```python
# pip سائز / point سائز
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# pips <-> مطلق قیمت فرق میں تبدیلی
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### Pip پر مبنی آرڈر انٹری
SL/TP کو pips میں ظاہر کر کے آرڈرز کھولنا (فاریکس ٹریڈرز کے لیے مانوس)۔

**طریقے (MT4Sugar):**

```python
# pips میں SL/TP کے ساتھ مارکیٹ آرڈرز
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# پینڈنگ آرڈرز: مطلق قیمت + pips میں SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> آپ pip اقسام کے بجائے مطلق `sl_price=` / `tp_price=` بھی دے سکتے ہیں۔

---

### Trailing Stop
متحرک Stop Loss جو منافع کی سمت میں قیمت کا پیچھا کرتا ہے۔

**PyMT4 میں:** MT4Sugar آپ کے لیے پس منظر میں ٹریلنگ ورکر چلاتا ہے:

```python
# ٹریلنگ شروع کریں: SL کو قیمت سے ~20 pips پیچھے رکھیں، 5-pip قدموں میں اپ ڈیٹ کریں
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# اس ticket کی ٹریلنگ روکیں
await sugar.unset_trailing_stop(ticket)
```

**استعمال کا موقع:** رجحان والی مارکیٹوں میں منافع محفوظ کرنا۔

---

### بریک ایون
رسک ختم کرنے کے لیے Stop Loss کو انٹری قیمت پر (یا اس سے آگے) منتقل کرنا۔

**طریقے (MT4Sugar):**
```python
# انٹری قیمت سے بریک ایون قیمت کا حساب (sync ہیلپر — await نہیں)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# جب آرڈر کافی منافع میں ہو تو SL کو خودکار طور پر بریک ایون پر منتقل کریں
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# یا دستی طور پر SL کو مطلق قیمت پر منتقل کریں
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### ہیجنگ
موجودہ منافع/نقصان کی سطح محفوظ کرنے کے لیے مخالف آرڈر کھولنا۔

**عمل درآمد:**
```python
# مرکزی آرڈر
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... قیمت آپ کے خلاف حرکت کرتی ہے ...

# ہیج
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**انتباہ:** تمام بروکرز/ضوابط ہیجنگ کی اجازت نہیں دیتے۔ امریکی بروکرز عموماً اسے سپورٹ نہیں کرتے۔

---

### پینڈنگ آرڈر
وہ آرڈر جو قیمت کے مقررہ سطح تک پہنچنے پر خودکار طور پر عمل میں آتا ہے۔

**اقسام:**

- **BUY LIMIT:** موجودہ قیمت سے **نیچے** خریدیں (واپسی کی توقع، پھر اوپر)
- **SELL LIMIT:** موجودہ قیمت سے **اوپر** بیچیں (ریلی کی توقع، پھر نیچے)
- **BUY STOP:** موجودہ قیمت سے **اوپر** خریدیں (اوپر کی طرف بریک آؤٹ)
- **SELL STOP:** موجودہ قیمت سے **نیچے** بیچیں (نیچے کی طرف بریک آؤٹ)

**طریقے (MT4Sugar):**
```python
# SL/TP کے بغیر Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# pips میں SL/TP کے ساتھ Buy limit
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# مطلق SL/TP کے ساتھ Sell stop
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# پینڈنگ آرڈرز منسوخ کریں (اختیاری طور پر symbol/magic سے فلٹر)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC اور پروٹوکول اصطلاحات

### gRPC
HTTP/2 استعمال کرنے والا اعلیٰ کارکردگی RPC (Remote Procedure Call) فریم ورک۔

**PyMT4 میں:**

- MT4Account تہہ MetaRPC گیٹ وے کو gRPC درخواستیں بھیجتی ہے
- تمام آپریشنز کے لیے Request/Response پیٹرن
- نان بلاکنگ کالز کے لیے Async/await

**کنکشن سیٹ اپ:**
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

**دستاویزات:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - Google کا زبان سے آزاد ڈیٹا سیریلائزیشن فارمیٹ۔

**PyMT4 میں:**

- تمام MT4Account طریقے protobuf Request/Response پیغامات استعمال کرتے ہیں
- `MetaRpcMT4.mt4_term_api_*_pb2` ماڈیولز میں تیار کیے جاتے ہیں
- مؤثر بائنری سیریلائزیشن، ٹائپ محفوظ پیغام ساختیں

**مثال:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM اقدار تیار شدہ pb2 ماڈیولز پر رہتی ہیں
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account protobuf Data آبجیکٹس واپس کرتا ہے۔ MT4Service اور MT4Sugar وہ حصے کھولتے ہیں
> جن کی آپ کو عموماً ضرورت ہوتی ہے، سادہ Python اقسام میں (float، int، dict، int ticket)۔

---

### واپسی کے کوڈز اور خرابیاں
PyMT4 میں ٹریڈ ناکامیاں کیسے سامنے آتی ہیں۔

- **MT4Account** جب سرور خرابی واپس کرے تو `ApiExceptionMT4` اٹھاتا ہے، اور
  اگر آپ کنیکٹ کرنے سے پہلے کوئی طریقہ کال کریں تو `ConnectExceptionMT4`۔
- **MT4Sugar** ساختی تفصیلات کے ساتھ `MT4Error` ذیلی کلاسیں اٹھاتا ہے (`OrderRejected`، `ModifyRejected`،
  `ConnectivityError`، `RateLimitExceeded`)۔
- آرڈر ہیلپرز کامیابی پر **ticket نمبر** (`int`) واپس کرتے ہیں۔

**مثال:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"ٹریڈ کامیاب! Ticket: {ticket}")
except OrderRejected as e:
    print(f"آرڈر مسترد: {e}")
except ApiExceptionMT4 as e:
    print(f"سرور خرابی: {e}")
```

**دستاویزات:** [واپسی کے کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md)

---

### 📡 اسٹریمنگ پیٹرن
ریئل ٹائم ڈیٹا اسٹریمز۔

**لو لیول (MT4Account پر async generators):**
```python
# tick ڈیٹا اسٹریم کریں
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # خودکار صفائی

# ٹریڈ ایونٹس اسٹریم کریں
async for ev in account.on_trade():
    print(f"قسم: {ev.type}")

# کھلے آرڈر کے P&L اپ ڈیٹس اسٹریم کریں
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**ہائی لیول (MT4Sugar پر callback واچرز):**
```python
# callback رجسٹر کریں؛ ایک watch id واپس کرتا ہے
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... بعد میں ...
await sugar.unwatch(watch_id)
```

**ٹائم آؤٹ کے ساتھ (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # زیادہ سے زیادہ 60 سیکنڈ
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**دستاویزات:** [gRPC اسٹریم مینجمنٹ](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ ٹریڈنگ اصطلاحات

### بنیادی ٹریڈنگ اصطلاحات

وہ بنیادی ٹریڈنگ تصورات جو ہر ٹریڈر کو MT4 کے ساتھ کام کرنے سے پہلے سمجھنے چاہئیں۔

| اصطلاح | تفصیل | مثال / تفصیلات |
|------|-------------|-------------------|
| **Bid** | وہ قیمت جس پر بروکر آپ سے **خریدتا** ہے (آپ Bid پر **بیچتے** ہیں) | EURUSD Bid: 1.10000 |
| **Ask** | وہ قیمت جس پر بروکر آپ کو **بیچتا** ہے (آپ Ask پر **خریدتے** ہیں) | EURUSD Ask: 1.10002 |
| **Spread** | Ask اور Bid کا فرق (بروکر کا کمیشن) | Ask 1.10002 − Bid 1.10000 = 2 pips اسپریڈ |
| **Long / Buy** | BUY آرڈر کھولنا (قیمت بڑھنے پر منافع) | 1.10000 پر EURUSD خریدیں، 1.10050 پر بند کریں = +50 pips |
| **Short / Sell** | SELL آرڈر کھولنا (قیمت گرنے پر منافع) | 1.10000 پر EURUSD بیچیں، 1.09950 پر بند کریں = +50 pips |
| **Order** | اکاؤنٹ پر ایک ٹریڈ — مارکیٹ یا پینڈنگ (MT4 کی ایک ہی آرڈر فہرست ہے) | 1.10000 پر BUY 0.1 lot EURUSD |
| **Market Order** | وہ آرڈر جو موجودہ قیمت پر فوراً عمل میں آتا ہے | موجودہ Ask قیمت پر EURUSD خریدیں |
| **Pending Order** | وہ آرڈر جو قیمت کے کسی سطح تک پہنچنے پر خودکار طور پر ٹرگر ہوتا ہے | 1.09950 پر BUY LIMIT |
| **Lot / Volume** | پوزیشن سائز (1 lot = بنیادی کرنسی کی 100,000 اکائیاں) | 0.01 lot = 1,000 اکائیاں (مائیکرو لاٹ) |
| **Stop Loss (SL)** | نقصان محدود کرنے والے خودکار اخراج کی قیمت سطح | 1.09950 پر SL نقصان کو 50 pips تک محدود کرتا ہے |
| **Take Profit (TP)** | منافع لینے والے خودکار اخراج کی قیمت سطح | 1.10050 پر TP 50 pips منافع محفوظ کرتا ہے |
| **Pip** | قیمت حرکت کی معیاری اکائی (زیادہ تر فاریکس کے لیے 0.0001) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | سب سے چھوٹی قیمت حرکت (1 tick) | 5 ہندسوں والے بروکر کے لیے: 1 pip = 10 points |
| **Leverage** | بروکر سے ادھار لیا گیا سرمایہ (مثلاً 1:100) | 1:100 کے ساتھ، $1,000 مارجن سے $100,000 کنٹرول کریں |
| **Margin** | کھلے آرڈرز کے لیے ضمانت کے طور پر مقفل فنڈز | 1:100 پر 1 lot EURUSD ≈ $1,000 مارجن |
| **Free Margin** | نئے آرڈرز کھولنے کے لیے دستیاب فنڈز | Equity − Margin |
| **Balance** | کھلے آرڈرز کو مدنظر رکھے بغیر اکاؤنٹ فنڈز | ابتدائی جمع + بند ٹریڈز کا P/L |
| **Equity** | اکاؤنٹ کی موجودہ قیمت (Balance ± تیرتا P/L) | Balance $10,000 + تیرتا $500 = Equity $10,500 |
| **Floating P/L** | کھلے آرڈرز کا غیر حقیقی منافع/نقصان | آرڈر اس وقت +$50 (ابھی بند نہیں) |
| **Margin Level** | Equity اور Margin کا تناسب (%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | جب Margin Level حد سے نیچے گرے تو انتباہ | بروکر 100% Margin Level پر خبردار کرتا ہے |
| **Stop Out** | جب Margin Level خطرناک حد تک کم ہو تو جبری بندش | بروکر ~50% Margin Level پر آرڈرز بند کرتا ہے |
| **Drawdown** | چوٹی کے بیلنس/ایکوئٹی سے گراوٹ | چوٹی $11,000 → $10,000 = $1,000 ڈراڈاؤن |
| **Slippage** | متوقع اور عمل شدہ قیمت کا فرق | درخواست 1.10000، فل 1.10003 = 3 pts سلپیج |

**API استعمال کے لیے اہم:**

```python
# قیمتیں
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# اکاؤنٹ کی حالت
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# کھلے آرڈرز
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# آرڈر بند کریں
await sugar.close(buy_ticket)

# SL/TP میں ترمیم (مطلق قیمتیں)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### رسک کی رقم
وہ اکاؤنٹ رقم جسے آپ Stop Loss لگنے پر رسک میں ڈالنے کو تیار ہیں۔

**استعمال:**

```python
# 50-pip SL کے ساتھ 2% رسک کے لیے لاٹ سائز
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# رسک پر مبنی لاٹ کے ساتھ کھولیں
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### گرڈ ٹریڈنگ
موجودہ قیمت کے گرد برابر وقفوں پر متعدد پینڈنگ آرڈرز رکھنے کی حکمتِ عملی۔

**یہ کیسے کام کرتی ہے:**

1. موجودہ قیمت سے نیچے Buy Limit آرڈرز رکھیں (مثلاً ہر 20 pips)
2. موجودہ قیمت سے اوپر Sell Limit آرڈرز رکھیں (مثلاً ہر 20 pips)
3. جیسے قیمت اوپر نیچے ہو، آرڈرز ٹرگر ہوتے ہیں اور TP پر بند ہوتے ہیں
4. رینجنگ مارکیٹوں میں بہترین کام کرتی ہے

**عمل درآمد:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask سے نیچے Buy Limit
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid سے اوپر Sell Limit
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> پروجیکٹ ایک تیار `grid_dca` آرکیسٹریٹر فراہم کرتا ہے — Strategies دستاویزات دیکھیں۔

**انتباہ:** زیادہ اتار چڑھاؤ بہت سے آرڈرز ٹرگر کر سکتا ہے، جس سے ایکسپوژر بڑھتا ہے۔

---

### اسکیلپنگ
چھوٹے منافع (5–25 pips) اور تنگ اسٹاپس (10–20 pips) والی تیز حکمتِ عملی۔

**عمل درآمد:**
```python
# 10-pip SL، 15-pip TP کے ساتھ اسکیلپ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### نیوز ٹریڈنگ (OCO اسٹریڈل)
کسی بڑے نیوز ایونٹ سے پہلے قیمت کے دونوں اطراف اسٹاپ آرڈرز رکھنا۔

**عمل درآمد:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... ایک سمت ٹرگر ہونے کے بعد، باقی پینڈنگ آرڈر ہٹائیں ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> پروجیکٹ ایک تیار `oco_straddle` آرکیسٹریٹر فراہم کرتا ہے — Strategies دستاویزات دیکھیں۔

**انتباہ:** خبروں کے دوران سلپیج دونوں آرڈرز ٹرگر کر سکتا ہے۔

---

### والیوم حدود
آرڈر سائز پر بروکر کی پابندیاں (کم از کم / زیادہ سے زیادہ / اسٹیپ)۔

**PyMT4 میں:** `normalize_lot` کسی بھی قدر کو بروکر کی اجازت یافتہ حد اور اسٹیپ میں لے آتا ہے:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (اسٹیپ 0.01)
```

خام min/max/step MT4Account سطح پر `symbol_params_many` سے آتے ہیں اگر آپ کو
انہیں واضح طور پر درکار ہو۔

---

## 🔑 کنفیگریشن اصطلاحات

### سیٹنگز فائل
مثالیں کنکشن سیٹنگز `examples/0_common/settings.json` سے پڑھتی ہیں:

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

`examples/0_common/demo_helpers.py` یہ فائل لوڈ کرتا ہے اور دو ماحولیاتی
متغیرات کا بھی احترام کرتا ہے جو سیٹ ہونے پر فائل کو اوور رائیڈ کرتے ہیں:

```bash
MRPC_API_KEY=mrpc_live_...        # api_key کو اوور رائیڈ کرتا ہے
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server کو اوور رائیڈ کرتا ہے
```

**Python میں لوڈ کریں:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **حقیقی اسناد کبھی commit نہ کریں۔** commit شدہ `settings.json` پلیس ہولڈرز کے ساتھ آتا ہے؛
> `.terminal_id` git-ignored ہے۔

---

## کراس کمپوننٹ اصطلاحات

### بیچ آپریشنز
ایک ساتھ متعدد آرڈرز پر ایک عمل انجام دینا۔

**طریقے (MT4Sugar):**
```python
# تمام کھلے آرڈرز بند کریں (اختیاری طور پر فلٹر شدہ)
await sugar.close_all()                    # سب کچھ
await sugar.close_all(symbol="EURUSD")     # سمبل کے مطابق
await sugar.close_all(only_profit=True)    # صرف منافع بخش

# پینڈنگ آرڈرز منسوخ کریں
await sugar.cancel_pendings(symbol="EURUSD")
```

**استعمال کا موقع:** ہنگامی اخراج، سیشن کے اختتام پر صفائی، حکمتِ عملی ری سیٹ۔

---

### 📝 ہسٹری کوئریز
تجزیے کے لیے ماضی کے آرڈرز حاصل کرنا۔

**لو لیول (MT4Account):**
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

**ہائی لیول (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**استعمال کا موقع:** کارکردگی کا تجزیہ، ٹریڈ لاگز، حکمتِ عملی کی توثیق۔

---

### تعلیمی پروجیکٹ

PyMT4 مثالیں اور ہیلپرز تعلیمی مواد اور API مظاہرے ہیں، پروڈکشن ٹریڈنگ سسٹم نہیں۔

**مضمرات:**

- کوڈ اور پیٹرنز کا مطالعہ کریں ✅
- اپنی ضروریات کے مطابق ترمیم کریں ✅
- ڈیمو اکاؤنٹس پر آزمائیں ✅
- اپنی حکمتِ عملیوں کے سانچوں کے طور پر استعمال کریں ✅
- حقیقی رقم کے ساتھ جوں کا توں استعمال نہ کریں ❌
- پروڈکشن درجے کے رسک مینجمنٹ کی توقع نہ کریں ❌

**یاد رکھیں:** یہ تعلیمی مثالیں ہیں، میدان میں آزمائے گئے پروڈکشن سسٹم نہیں۔

---

## Python سے مخصوص پیٹرنز

### استثنا ہینڈلنگ
API خرابیوں کے لیے Python کا ایرر ہینڈلنگ طریقہ کار۔

**کنکشن / API استثناات:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"کنکشن ناکام: {e}")
except ApiExceptionMT4 as e:
    print(f"API خرابی: {e}")
```

**ٹریڈنگ آپریشن خرابیاں (Sugar تہہ):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"آرڈر کھل گیا: ticket {ticket}")
except OrderRejected as e:
    print(f"آرڈر مسترد: {e}")
except MT4Error as e:
    print(f"SDK خرابی: {e}")
```

---

### ٹائپ ہنٹس
بہتر IDE سپورٹ کے لیے Python کی اختیاری جامد ٹائپنگ۔

**تمام PyMT4 کوڈ ٹائپ ہنٹس استعمال کرتا ہے:**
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
    """BUY مارکیٹ آرڈر کھولیں۔ ticket نمبر واپس کرتا ہے۔"""
    ...
```

**فوائد:**

- IDE آٹو کمپلیٹ
- جامد ٹائپ چیکنگ (mypy)
- رن ٹائم سے پہلے خرابیاں پکڑنا

---

### 🧱 Enums
protobuf اقدار کے لیے نامزد مستقلات۔

**PyMT4 enums تیار شدہ `mt4_term_api_*_pb2` ماڈیولز پر رہتے ہیں:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# آرڈر آپریشن (order_send استعمال کرتا ہے)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# ہسٹری ترتیب موڈ
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar سطح پر آپ شاذ و نادر ہی enums کو براہِ راست چھوتے ہیں — آپ `"buy"` / `"sell"`،
> pip فاصلے اور قیمتیں دیتے ہیں، اور SDK انہیں درست enum اقدار پر میپ کرتا ہے۔

**دستاویزات:** [Enums استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md)

---

## یہ بھی دیکھیں

- **[MT4Account API حوالہ](../MT4Account/MT4Account.Master.Overview.md)** - لو لیول API حوالہ
- **[MT4Service جائزہ](../MT4Service/MT4Service.Overview.md)** - ٹائپ شدہ facade API
- **[MT4Sugar حوالہ](../MT4Sugar/MT4Sugar.Master.Overview.md)** - ہائی لیول Sugar API
- **[gRPC اسٹریم مینجمنٹ](GRPC_STREAM_MANAGEMENT.md)** - اسٹریمنگ سبسکرپشنز کی رہنمائی
- **[واپسی کے کوڈز کا حوالہ](RETURN_CODES_REFERENCE.md)** - واپسی کے کوڈز کا حوالہ
- **[یوزر کوڈ سینڈ باکس گائیڈ](USERCODE_SANDBOX_GUIDE.md)** - حسبِ ضرورت کوڈ کیسے لکھیں
- **[آپ کا پہلا پروجیکٹ](Your_First_Project.md)** - سیٹ اپ اور فوری آغاز گائیڈ
- **[Enums استعمال کا حوالہ](ENUMS_USAGE_REFERENCE.md)** - تمام دستیاب enums
- **[Protobuf Inspector گائیڈ](PROTOBUF_INSPECTOR_GUIDE.md)** - protobuf اقسام دریافت کریں

---

"محفوظ ٹریڈ کریں، صاف کوڈ لکھیں، اور آپ کے async فنکشنز ہمیشہ شائستگی سے await کریں۔"
