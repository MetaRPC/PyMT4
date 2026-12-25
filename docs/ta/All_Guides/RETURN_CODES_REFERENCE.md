# MT4 பிழை / Return Code-கள் குறிப்பு - Python

## 🛡️ MT4 பிழைகளை எவ்வாறு தெரிவிக்கிறது

MT5-ஐப் போலல்லாமல் (ஒவ்வொரு வர்த்தக முடிவிலும் எண் `returned_code` / `TRADE_RETCODE_*` திருப்பி அளிக்கும்), **MT4 தோல்விகளை Python exception-களாகத் தெரிவிக்கிறது**. ஒரு வர்த்தக அழைப்பு:

- **வெற்றி பெறும்** — அதன் தரவைத் திருப்பி அளிக்கும் (எ.கா. `order_send` ஒரு ticket-ஐத் திருப்பி அளிக்கும்), அல்லது
- **தோல்வியடையும்** — கட்டமைக்கப்பட்ட பிழையுடன் ஒரு exception-ஐ எழுப்பும்.

> PyMT4-இல் `returned_code` புலம் **இல்லை**, `TRADE_RETCODE_*` மாறிலிகளும் **இல்லை**.
> பாரம்பரிய MQL4 பிழைக் குறியீடுகள் `MqlErrorCode` enum-இல் உள்ளன (கீழே பார்க்கவும்).

### விரைவு எடுத்துக்காட்டு

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Order திறக்கப்பட்டது: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error என்பது கட்டமைக்கப்பட்ட protobuf Error
    print(f"✗ வர்த்தகம் தோல்வி: {e.error.mql_error_description} "
          f"(குறியீடு {e.error.mql_error_int_code})")
```

**முக்கியப் புள்ளி:** exception இல்லை என்றால் வர்த்தகம் நடந்தது; exception இருந்தால் அது
ஏன் நடக்கவில்லை என்பதைச் *சொல்லும்*.

---

## குறியீடுகள் எங்கிருந்து வருகின்றன?

பிழைக் குறியீடுகள் நிலையான **MQL4 பிழைக் குறியீடுகள்**; அவை `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` உள்ளே உள்ள
protobuf enum `MqlErrorCode`-இல் வரையறுக்கப்பட்டுள்ளன. அவை வர்த்தகச் சேவையகத்தால் திருப்பி அளிக்கப்படுகின்றன,
மேலும் MQL4 EA-க்குள் `GetLastError()` திருப்பி அளிக்கும் குறியீடுகளைப் பிரதிபலிக்கின்றன.

---

## API-இல் பிழைகள் எவ்வாறு வெளிப்படுகின்றன

### கீழ்நிலை — `MT4Account`

`MT4Account` இரண்டு exception வகைகளை எழுப்பும் (`MetaRpcMT4.mt4_account`-இல் வரையறுக்கப்பட்டவை):

| Exception | எப்போது |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port`-க்கு முன் ஒரு method அழைக்கப்பட்டது |
| `ApiExceptionMT4` | request-க்குச் சேவையகம் ஒரு பிழையைத் திருப்பி அளித்தது |

`ApiExceptionMT4.error` என்பது இந்தப் புலங்களுடன் கூடிய protobuf `Error` செய்தி:

| புலம் | வகை | பொருள் |
|-------|------|---------|
| `type` | `ErrorType` | உயர்நிலை வகை: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Gateway பிழைக் குறியீடு (எ.கா. `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | படிக்கக்கூடிய gateway செய்தி |
| `mql_error_code` | `MqlErrorCode` | குறியீட்டு MQL4 பிழை (எ.கா. `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | எண் MQL4 பிழை (எ.கா. `134`) |
| `mql_error_description` | `string` | MQL4 பிழையின் விளக்கம் |
| `stack_trace` | `string` | சேவையகப் பக்க stack trace (கண்டறிதல்) |
| `command_type_name` | `string` | பிழையை உருவாக்கிய RPC |

### உயர்நிலை — `MT4Service` / `MT4Sugar`

Sugar அடுக்கு, backend பிழைகளை `app/Helper/errors.py`-இலிருந்து வரும் domain exception-களாக மாற்றும்:

| Exception | எதற்காக எழுப்பப்படும் (சூழல் வாரியாக) |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` தோல்விகள் |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` தோல்விகள் |
| `ConnectivityError` | மீண்டும் இணைப்பு / session / handshake சிக்கல்கள் |
| `RateLimitExceeded` | client-பக்க rate-limit பாதுகாப்பு தூண்டப்பட்டது |
| `MT4Error` | அடிப்படை வகுப்பு / வேறு எதற்கும் |

ஒவ்வொரு `MT4Error`-க்கும் விருப்ப `.code` மற்றும் `.details` பண்புகள் உள்ளன; அதன் செய்தி
அசல் கீழ்நிலைப் பிழையை உள்ளடக்கியது.

---

## MQL4 பிழைக் குறியீடுகள் (`MqlErrorCode`)

### வர்த்தகச் சேவையகம் மற்றும் பொதுவான குறியீடுகள்

| குறியீடு | மாறிலி | பொருள் |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | பிழை இல்லை (வெற்றி) |
| **1** | `ERR_NO_RESULT` | பிழை இல்லை, ஆனால் முடிவு தெரியவில்லை |
| **2** | `ERR_COMMON_ERROR` | பொதுவான பிழை |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | தவறான வர்த்தக அளவுருக்கள் |
| **4** | `ERR_SERVER_BUSY` | வர்த்தகச் சேவையகம் பிஸியாக உள்ளது |
| **5** | `ERR_OLD_VERSION` | பழைய terminal பதிப்பு |
| **6** | `ERR_NO_CONNECTION` | வர்த்தகச் சேவையகத்துடன் இணைப்பு இல்லை |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | போதிய உரிமைகள் இல்லை |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | மிக அடிக்கடி request-கள் |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | செயலிழந்த வர்த்தகச் செயல்பாடு |
| **64** | `ERR_ACCOUNT_DISABLED` | கணக்கு முடக்கப்பட்டது |
| **65** | `ERR_INVALID_ACCOUNT` | தவறான கணக்கு |
| **128** | `ERR_TRADE_TIMEOUT` | வர்த்தக நேரம் முடிந்தது |
| **129** | `ERR_INVALID_PRICE` | தவறான விலை |
| **130** | `ERR_INVALID_STOPS` | தவறான stop-கள் (SL/TP விலைக்கு மிக அருகில்) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | தவறான வர்த்தக அளவு |
| **132** | `ERR_MARKET_CLOSED` | சந்தை மூடப்பட்டுள்ளது |
| **133** | `ERR_TRADE_DISABLED` | வர்த்தகம் முடக்கப்பட்டுள்ளது |
| **134** | `ERR_NOT_ENOUGH_MONEY` | போதிய பணம் இல்லை |
| **135** | `ERR_PRICE_CHANGED` | விலை மாறியது |
| **136** | `ERR_OFF_QUOTES` | Quote இல்லை (விலைகள் இல்லை) |
| **137** | `ERR_BROKER_BUSY` | Broker பிஸியாக உள்ளார் |
| **138** | `ERR_REQUOTE` | மறு quote |
| **139** | `ERR_ORDER_LOCKED` | Order பூட்டப்பட்டுள்ளது |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | long position-கள் மட்டும் அனுமதி |
| **141** | `ERR_TOO_MANY_REQUESTS` | அதிக request-கள் |
| **145** | `ERR_TRADE_MODIFY_DENIED` | மாற்றம் மறுக்கப்பட்டது (order சந்தைக்கு மிக அருகில்) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | வர்த்தகச் சூழல் பிஸியாக உள்ளது |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | காலாவதி அமைப்பை broker மறுத்தார் |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | திறந்த order-கள் / pending order-கள் அதிகம் |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Hedging தடைசெய்யப்பட்டது |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO விதியால் தடைசெய்யப்பட்டது |

> **4000+** குறியீடுகள் (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) MQL4 *இயக்கநேர* பிழைகள்;
> API வர்த்தகத்தில் அவை அரிதாகவே தோன்றும். முழு enum-இல் 112 பதிவுகள் உள்ளன — முழுப் பட்டியலுக்கு
> `mrpc_mt4_error_pb2`-இல் `MqlErrorCode`-ஐ ஆய்வு செய்யுங்கள்.

---

## பிழைகளை ஆய்வு செய்தல்

### கீழ்நிலை (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("போதிய பணம் இல்லை — அளவைக் குறைக்கவும் அல்லது margin சேர்க்கவும்")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("சந்தை மூடப்பட்டுள்ளது — வர்த்தக நேரத்தில் முயற்சிக்கவும்")
    else:
        print(f"வர்த்தகம் தோல்வி: {e.error.mql_error_description} (குறியீடு {code})")
```

### உயர்நிலை (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Order #{ticket} திறக்கப்பட்டது")
except OrderRejected as e:
    print(f"Order நிராகரிக்கப்பட்டது: {e}")      # செய்தி சேவையகப் பிழையை உள்ளடக்கியது
    print(f"விவரங்கள்: {e.details}")     # payload (symbol, lots, …)
except MT4Error as e:
    print(f"SDK பிழை: {e}")
```

---

## தற்காலிகப் பிழைகளை மீண்டும் முயற்சித்தல்

சில குறியீடுகள் **தற்காலிகமானவை**; அவற்றை மீண்டும் முயற்சிப்பது பாதுகாப்பானது (குறுகிய backoff-உடன் சிறந்தது):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1s, 2s, …
                continue
            raise
    raise RuntimeError(f"{max_retries} முயற்சிகளுக்குப் பிறகு தோல்வி")
```

**நிரந்தர** பிழைகள் (மீண்டும் முயற்சிக்காதீர்கள்): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). request அல்லது நிபந்தனைகளைச் சரிசெய்யுங்கள்.

---

## சிறந்த நடைமுறைகள்

### ✅ செய்யுங்கள்

1. **வர்த்தக அழைப்புகளை `try/except`-இல் சுற்றுங்கள்** — MT4 தோல்விகளை இவ்வாறே தெரிவிக்கிறது.
2. **`e.error.mql_error_int_code`-ஐ ஆய்வு செய்யுங்கள்** — சரியான காரணத்தின் அடிப்படையில் கிளை பிரிய.
3. **`MqlErrorCode` enum-ஐப் பயன்படுத்துங்கள்** — magic எண்களுக்குப் பதிலாக (`ERR_NOT_ENOUGH_MONEY`, `134` அல்ல).
4. **தற்காலிகக் குறியீடுகளை மட்டும்** குறுகிய backoff-உடன் மீண்டும் முயற்சிக்கவும்.

### ❌ செய்யாதீர்கள்

1. **`returned_code`-ஐ poll செய்யாதீர்கள்** — MT4-இல் அது இல்லை; திருப்பி அளிக்கப்பட்ட ticket ஏற்கனவே வெற்றியைக் குறிக்கும்.
2. **நிரந்தரப் பிழைகளை மீண்டும் முயற்சிக்காதீர்கள்** (போதிய பணம் இல்லை, தவறான stop-கள், சந்தை மூடப்பட்டுள்ளது).
3. **exception-களை அமைதியாக விழுங்காதீர்கள்** — `e.error.mql_error_description`-ஐப் பதிவு செய்யுங்கள்.

---

## விரைவுக் குறிப்பு அட்டவணை

| வகை | குறியீடுகள் | செயல் |
|----------|-------|--------|
| **வெற்றி** | 0 (`ERR_NO_ERROR`) + திருப்பி அளிக்கப்பட்ட ticket | தொடரவும் |
| **தற்காலிகம்** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | தாமதத்துடன் மீண்டும் முயற்சிக்கவும் |
| **தவறான request** | 3, 129, 130, 131 | அளவுருக்களைச் சரிசெய்யவும் |
| **கட்டுப்பாடுகள்** | 132, 133, 140, 149, 150 | வர்த்தக நிபந்தனைகளைச் சரிபார்க்கவும் |
| **வரம்புகள்** | 134, 148 | அளவைக் குறைக்கவும் / order-களை மூடவும் |
| **கணக்கு / உரிமைகள்** | 7, 64, 65 | கணக்கு மற்றும் அனுமதிகளைச் சரிபார்க்கவும் |

---

## மேலும் பார்க்க

- [ENUM-கள் பயன்பாட்டுக் குறிப்பு](ENUMS_USAGE_REFERENCE.md) - அனைத்து protobuf enum-கள்
- [MT4Account API குறிப்பு](../MT4Account/MT4Account.Master.Overview.md) - கீழ்நிலை API
- [User Code Sandbox வழிகாட்டி](USERCODE_SANDBOX_GUIDE.md) - நடைமுறையில் பிழை கையாளும் முறைகள்
