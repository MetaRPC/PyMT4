# பயனர் code sandbox வழிகாட்டி

## இது என்ன?

இது Python-இல் தனிப்பயன் MT4 வர்த்தக code எழுதுவதற்கான **உங்கள் sandbox**. இணைப்பு அமைப்பு ஏற்கனவே முடிந்துவிட்டது — நீங்கள் உங்கள் வர்த்தக logic-ஐ மட்டும் சேர்க்க வேண்டும்!

## 🏁 விரைவு தொடக்கம்

1. **ஏற்கனவே main.py-இல் இணைக்கப்பட்டுள்ளது**
   - `examples/main.py`-ஐத் திறக்கவும்
   - உள்ளீடு **17** ("உங்கள் sandbox") பயன்படுத்தத் தயாராக உள்ளது

2. **`examples/5_usercode/17_usercode.py`-ஐத் திறக்கவும்**
   - `run_user_code(account, service, sugar)` உள்ளே உங்கள் code-ஐ எழுதவும் அல்லது எடுத்துக்காட்டுகளின் comment-ஐ நீக்கவும்

3. **இயக்கவும்:**
   ```bash
   cd examples
   python main.py usercode
   ```

அவ்வளவுதான்! ஏற்கனவே நிறுவப்பட்ட நேரடி MT4 இணைப்புடன் உங்கள் code இயங்கும்.

## எவ்வாறு பயன்படுத்துவது

`run_user_code(account, service, sugar)` உள்ளே sandbox உங்களுக்கு மூன்று தயார் object-களைத் தருகிறது:

- `account` - கீழ்நிலை gRPC client (`MT4Account`)
- `service` - typed facade (`MT4Service`)
- `sugar` - உயர்நிலை helper-கள் (`MT4Sugar`)

### விருப்பம் 1: எடுத்துக்காட்டின் comment-ஐ நீக்குதல்

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

செயல்படுத்த `#`-ஐ நீக்கினால் போதும்.

### விருப்பம் 2: உங்கள் சொந்த code-ஐ எழுதுதல்

```python
# =================================================================
# உங்கள் CODE இங்கே
# =================================================================

# உங்கள் வர்த்தக strategy இங்கே...

# =================================================================
```

## கிடைக்கும் கட்டளைகள்

```bash
# examples கோப்பகத்திலிருந்து
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## ஏற்கனவே உள்ளமைக்கப்பட்டவை

+ **இணைப்பு** - gRPC வழியாக MT4 terminal இணைக்கப்பட்டுள்ளது
+ **உள்ளமைவு** - `examples/0_common/settings.json`-இலிருந்து ஏற்றப்பட்டது
+ **account** - கீழ்நிலை gRPC client (`MT4Account`)
+ **service** - typed facade (`MT4Service`)
+ **sugar** - உயர்நிலை Sugar API (`MT4Sugar`)
+ **async/await** - அனைத்து method-களும் asynchronous

## 🧩 API அடுக்குகளைக் கலக்கலாமா?

**ஆம்!** மூன்று object-களும் ஒரே இணைப்புடன் பேசுகின்றன:

```python
# கீழ்நிலை (நேரடி gRPC protobuf)
summary = await account.account_summary()
balance_pb = summary.account_balance

# நடுநிலை (MT4Service) - அதே protobuf object, facade வழியாக
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# உயர்நிலை (MT4Sugar) - வசதியான helper-கள்
q = await sugar.last_quote("EURUSD")
```

- `account` - முழுக் கட்டுப்பாட்டிற்கு (gRPC protobuf)
- `service` - MT4Account மீதான typed facade
- `sugar` - எளிய ஒரே வரி அழைப்புகளுக்கு

## விரைவு குறிப்பு

### கணக்குத் தகவலைப் பெறுதல்

```python
# கணக்கு நிலை account_summary()-இலிருந்து வரும் (protobuf object)
summary = await service.account_summary()
print(f"இருப்பு: {summary.account_balance:.2f} {summary.account_currency}")
print(f"Equity:  {summary.account_equity:.2f}")
print(f"கிடைக்கும் margin: {summary.account_margin_free:.2f}")
```

### தற்போதைய விலையைப் பெறுதல்

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### Market order திறத்தல்

```python
# Sugar API (lots keyword-only)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order திறக்கப்பட்டது: #{ticket}")
except Exception as e:
    print(f"Order தோல்வி: {e}")

# pips-இல் SL/TP உடன்
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# Risk அடிப்படையிலான lot அளவு (50-pip SL உடன் 2%)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### Pending order வைத்தல்

```python
# முழுமையான விலை மற்றும் pips-இல் SL/TP உடன் Buy Limit
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# முழுமையான விலையுடன் Buy Stop
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# முழுமையான SL/TP விலைகளுடன் Sell Limit
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### திறந்த order-களைப் பட்டியலிடுதல்

```python
# Sugar API - dict-களின் பட்டியலைத் திருப்பி அளிக்கும்
orders = await sugar.find_orders(symbol="EURUSD")
print(f"திறந்த order-கள்: {len(orders)}")
for o in orders:
    print(o)

# Service API - கீழ்நிலை protobuf
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, லாபம்: {o.profit:.2f}")
```

### Order-களை மூடுதல்

```python
# குறிப்பிட்ட order-ஐ மூடுதல் (market) அல்லது pending ஒன்றை நீக்குதல்
await sugar.close(ticket)

# ஒரு symbol-க்கான அனைத்து order-களையும் மூடுதல்
await sugar.close_all(symbol="EURUSD")

# அனைத்து order-களையும் மூடுதல் (அனைத்து symbol-களும்)
await sugar.close_all()

# Pending order-களை மட்டும் ரத்து செய்தல்
await sugar.cancel_pendings(symbol="EURUSD")
```

### Order-ஐ மாற்றுதல்

```python
# முழுமையான விலைகளால் SL/TP-ஐ மாற்றுதல்
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# நுழைவுக்கு ஒப்பீட்டளவில் pips-ஆல் SL/TP-ஐ மாற்றுதல்
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### Lot அளவைக் கணக்கிடுதல்

```python
# Risk அடிப்படையிலான lot அளவு
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"20-pip SL உடன் 2% risk-க்கான lot-கள்: {lots:.2f}")

# பின்னர் அதைப் பயன்படுத்தவும்
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ பிழை கையாளுதல்

PyMT4 தோல்விகளை **Python exception**-களாகக் காட்டுகிறது (வாக்கெடுக்க MT5 பாணி
`returned_code` இல்லை). Order helper-கள் வெற்றி பெற்றால் **ticket எண்ணைத்** திருப்பி அளிக்கின்றன.

- சேவையகப் பிழைகளில் `MT4Account` `ApiExceptionMT4`-ஐ எழுப்பும்; இணைப்பதற்கு முன்
  ஒரு method-ஐ அழைத்தால் `ConnectExceptionMT4`-ஐ எழுப்பும்.
- `MT4Sugar` `MT4Error` துணைவகுப்புகளை எழுப்பும் (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`).

### பரிந்துரைக்கப்பட்ட முறை

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] Order திறக்கப்பட்டது: #{ticket}")
except OrderRejected as e:
    print(f"[X] Order நிராகரிக்கப்பட்டது: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] பிழை: {e}")
```

## 📝 ஆவணங்கள்

- [MT4Account API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md) - கீழ்நிலை API (18 முக்கிய method-கள்)
- [MT4Service மேலோட்டம்](../MT4Service/MT4Service.Overview.md) - typed facade + வர்த்தக helper-கள்
- [MT4Sugar குறிப்பு](../MT4Sugar/MT4Sugar.Master.Overview.md) - உயர்நிலை Sugar API (~60 method-கள்)
- [ENUMS பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md) - அனைத்து ENUM-களும் ஒரே இடத்தில்
- [Return code-கள் குறிப்பு](RETURN_CODES_REFERENCE.md) - பிழை / return code-கள்

## 🔑 உள்ளமைவு

### settings.json

`examples/0_common/settings.json`-ஐத் திருத்தவும்:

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

### சூழல் மாறி மேலெழுதல்கள்

அமைக்கப்பட்டால், `examples/0_common/demo_helpers.py` இரண்டு சூழல் மாறிகள் கோப்பை
மேலெழுத அனுமதிக்கிறது (CI-க்கு அல்லது JSON-ஐத் திருத்தாமல் சேவையகங்களை மாற்ற வசதியானது):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## குறிப்புகள்

1. **எளிமையாகத் தொடங்குங்கள்** - ஒரு நேரத்தில் ஒரு எடுத்துக்காட்டின் comment-ஐ நீக்குங்கள்
2. **Sugar API-ஐப் பயன்படுத்துங்கள்** - `buy_market(..., sl_pips=, tp_pips=)` மற்றும் `calc_lot_by_risk()` கீழ்நிலை அழைப்புகளை விட எளிதானவை
3. **Exception-களைக் கையாளுங்கள்** - வர்த்தக அழைப்புகளை `try/except`-இல் சுற்றுங்கள்
4. **Demo-வில் சோதியுங்கள்** - முதலில் நீங்கள் demo கணக்கில் இருப்பதை உறுதிப்படுத்துங்கள்
5. **ஆவணங்களைப் படியுங்கள்** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) பிழை code-களை விளக்குகிறது
6. **async/await-ஐப் பயன்படுத்துங்கள்** - அனைத்து method-களும் asynchronous
7. **Type hint-கள்** - IDE தானியங்கு நிரப்பலை நம்புங்கள்
8. **எடுத்துக்காட்டுகளைப் பாருங்கள்** - `examples/` கோப்புறையில் இயங்கும் எடுத்துக்காட்டுகளின் முழுத் தொகுப்பு உள்ளது

## பொதுவான தவறுகள்

[X] **await பயன்படுத்த மறந்தது**
```python
q = sugar.last_quote("EURUSD")  # await-ஐ மறக்க வேண்டாம்!
```

[+] **எப்போதும் await பயன்படுத்துங்கள்**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **lots-ஐ positional ஆக அனுப்புதல்**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots keyword-only!
```

[+] **lots-ஐ keyword ஆக அனுப்புங்கள்**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **Exception-களைக் கையாளாதது**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # try/except இல்லை!
```

[+] **எப்போதும் exception-களைக் கையாளுங்கள்**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"Order திறக்கப்பட்டது: #{ticket}")
except Exception as e:
    print(f"பிழை: {e}")
```

## உதவி பெறுதல்

- **Protobuf type-கள்**: அனைத்து protobuf வரையறைகளுக்கும் `package/MetaRpcMT4/` கோப்புறையைப் பாருங்கள்
- **பிழை code-கள்**: [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) பார்க்கவும்
- **எடுத்துக்காட்டுகள்**: இயங்கும் code-க்கு `examples/` கோப்புறையைப் பாருங்கள்
- **API ஆவணங்கள்**: API குறிப்புப் பிரிவைப் பாருங்கள்

## எடுத்துக்காட்டு: முழுமையான sandbox செயல்பாடு

இது `examples/5_usercode/17_usercode.py`-இல் உள்ள உண்மையான
`run_user_code(account, service, sugar)`-ஐப் பிரதிபலிக்கிறது — இணைப்பு உங்களுக்காக ஏற்கனவே முடிந்துவிட்டது, எனவே
நீங்கள் logic-ஐ மட்டும் சேர்க்க வேண்டும்:

```python
async def run_user_code(account, service, sugar):
    """உங்கள் sandbox. `account`, `service`, `sugar` இணைக்கப்பட்டு தயாராக உள்ளன."""

    # கணக்கு நிலை
    try:
        summary = await service.account_summary()
        print(f"இருப்பு: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"இருப்பு பிழை: {e}")
        return

    # Risk அடிப்படையிலான lot அளவு (50-pip SL உடன் 1%)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"Lot அளவு பிழை: {e}")
        return

    # pips-இல் SL/TP உடன் market order திறத்தல்
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] Order திறக்கப்பட்டது: #{ticket}, {lots:.2f} lot உடன்")
    except Exception as e:
        print(f"Order பிழை: {e}")
        return

    print("Strategy செயல்பாடு முடிந்தது!")
```

**நல்ல வர்த்தகம்!**
