# MT4 Error / Return Code ကိုးကား - Python

## 🛡️ MT4 သည် error များကို မည်သို့ အစီရင်ခံသနည်း

MT5 (trade ရလဒ်တိုင်းတွင် ဂဏန်း `returned_code` / `TRADE_RETCODE_*` ပြန်ပေးသည်) နှင့် မတူဘဲ၊ **MT4 သည် ပျက်ကွက်မှုများကို Python exception အဖြစ် အစီရင်ခံသည်**။ Trading ခေါ်ဆိုမှုသည်:

- **အောင်မြင်သည်** — နှင့် ၎င်း၏ ဒေတာကို ပြန်ပေးသည် (ဥပမာ `order_send` သည် ticket ပြန်ပေးသည်)၊ သို့မဟုတ်
- **ပျက်ကွက်သည်** — နှင့် ဖွဲ့စည်းထားသော error ပါသော exception ကို ထုတ်သည်။

> PyMT4 တွင် `returned_code` field **မရှိ** နှင့် `TRADE_RETCODE_*` constant များ **မရှိ**ပါ။
> ရိုးရာ MQL4 error code များသည် `MqlErrorCode` enum တွင် ရှိသည် (အောက်တွင် ကြည့်ပါ)။

### အမြန် ဥပမာ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Order ဖွင့်ပြီး: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error သည် ဖွဲ့စည်းထားသော protobuf Error ဖြစ်သည်
    print(f"✗ Trade ပျက်ကွက်: {e.error.mql_error_description} "
          f"(ကုဒ် {e.error.mql_error_int_code})")
```

**အဓိကအချက်:** exception မရှိ = trade အောင်မြင်သည်; exception က *အဘယ်ကြောင့်* မအောင်မြင်သည်ကို ပြောပြသည်။

---

## code များ မည်သည့်နေရာမှ လာသနည်း။

error code များသည် စံ **MQL4 error code** များဖြစ်ပြီး `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` အတွင်းရှိ protobuf enum
`MqlErrorCode` တွင် သတ်မှတ်ထားသည်။ ၎င်းတို့ကို trading server က ပြန်ပေးပြီး
MQL4 EA အတွင်း `GetLastError()` ပြန်ပေးသော code များနှင့် ကိုက်ညီသည်။

---

## API တွင် error များ မည်သို့ ပေါ်လာသနည်း

### အောက်ခြေအလွှာ — `MT4Account`

`MT4Account` သည် exception အမျိုးအစား နှစ်ခု ထုတ်သည် (`MetaRpcMT4.mt4_account` တွင် သတ်မှတ်ထားသည်):

| Exception | မည်သည့်အခါ |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port` မတိုင်မီ method ကို ခေါ်သောအခါ |
| `ApiExceptionMT4` | server က request အတွက် error ပြန်ပေးသောအခါ |

`ApiExceptionMT4.error` သည် ဤ field များပါသော protobuf `Error` message ဖြစ်သည်:

| Field | အမျိုးအစား | အဓိပ္ပာယ် |
|-------|------|---------|
| `type` | `ErrorType` | အဆင့်မြင့် အမျိုးအစား: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Gateway error code (ဥပမာ `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | လူဖတ်နိုင်သော gateway message |
| `mql_error_code` | `MqlErrorCode` | သင်္ကေတ MQL4 error (ဥပမာ `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | ဂဏန်း MQL4 error (ဥပမာ `134`) |
| `mql_error_description` | `string` | MQL4 error ၏ ဖော်ပြချက် |
| `stack_trace` | `string` | Server ဘက် stack trace (ရောဂါရှာဖွေရန်) |
| `command_type_name` | `string` | မည်သည့် RPC က error ထုတ်သနည်း |

### အပေါ်အလွှာ — `MT4Service` / `MT4Sugar`

Sugar အလွှာသည် backend error များကို
`app/Helper/errors.py` မှ domain exception များသို့ ဘာသာပြန်သည်:

| Exception | ထုတ်သည့်အကြောင်း (context အလိုက်) |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` ပျက်ကွက်မှုများ |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` ပျက်ကွက်မှုများ |
| `ConnectivityError` | reconnect / session / handshake ပြဿနာများ |
| `RateLimitExceeded` | client-side rate-limit guard အလုပ်လုပ်သွားခြင်း |
| `MT4Error` | base class / အခြားအရာအားလုံး |

`MT4Error` တစ်ခုချင်းစီတွင် ရွေးချယ်နိုင်သော `.code` နှင့် `.details` attribute များ ရှိပြီး၊ ၎င်း၏ message သည်
မူရင်း low-level error ကို ထုပ်ပိုးထားသည်။

---

## MQL4 Error Code များ (`MqlErrorCode`)

### Trade server နှင့် အဖြစ်များသော code များ

| Code | Constant | အဓိပ္ပာယ် |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | Error မရှိ (အောင်မြင်) |
| **1** | `ERR_NO_RESULT` | Error မရှိသော်လည်း ရလဒ် မသိ |
| **2** | `ERR_COMMON_ERROR` | အဖြစ်များသော error |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | Trade parameter မမှန်ကန် |
| **4** | `ERR_SERVER_BUSY` | Trade server အလုပ်များနေသည် |
| **5** | `ERR_OLD_VERSION` | Terminal ဗားရှင်း ဟောင်းနေသည် |
| **6** | `ERR_NO_CONNECTION` | Trade server သို့ ချိတ်ဆက်မှု မရှိ |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | အခွင့်အရေး မလုံလောက် |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | Request များ အလွန်မကြာခဏ |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | Trade လုပ်ဆောင်ချက် ချို့ယွင်း |
| **64** | `ERR_ACCOUNT_DISABLED` | အကောင့် ပိတ်ထားသည် |
| **65** | `ERR_INVALID_ACCOUNT` | အကောင့် မမှန်ကန် |
| **128** | `ERR_TRADE_TIMEOUT` | Trade timeout |
| **129** | `ERR_INVALID_PRICE` | ဈေးနှုန်း မမှန်ကန် |
| **130** | `ERR_INVALID_STOPS` | Stop မမှန်ကန် (SL/TP သည် ဈေးနှုန်းနှင့် အလွန်နီး) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | Trade volume မမှန်ကန် |
| **132** | `ERR_MARKET_CLOSED` | ဈေးကွက် ပိတ်ထားသည် |
| **133** | `ERR_TRADE_DISABLED` | Trading ပိတ်ထားသည် |
| **134** | `ERR_NOT_ENOUGH_MONEY` | ငွေ မလုံလောက် |
| **135** | `ERR_PRICE_CHANGED` | ဈေးနှုန်း ပြောင်းသွားသည် |
| **136** | `ERR_OFF_QUOTES` | Quote မရှိ (ဈေးနှုန်း မရှိ) |
| **137** | `ERR_BROKER_BUSY` | Broker အလုပ်များနေသည် |
| **138** | `ERR_REQUOTE` | Requote |
| **139** | `ERR_ORDER_LOCKED` | Order လော့ခ်ချထားသည် |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | Long position များသာ ခွင့်ပြုသည် |
| **141** | `ERR_TOO_MANY_REQUESTS` | Request များလွန်းသည် |
| **145** | `ERR_TRADE_MODIFY_DENIED` | ပြင်ဆင်မှု ငြင်းပယ်ခံရသည် (order သည် ဈေးကွက်နှင့် အလွန်နီး) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | Trade context အလုပ်များနေသည် |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | Broker က expiration သတ်မှတ်မှုကို ငြင်းပယ်သည် |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | ဖွင့်ထားသော order / pending order များလွန်းသည် |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Hedging တားမြစ်ထားသည် |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO စည်းမျဉ်းဖြင့် တားမြစ်ထားသည် |

> Code **4000+** (`ERR_NO_MQLERROR`၊ `ERR_ZERO_DIVIDE`၊ …) များသည် MQL4 *runtime* error များ
> ဖြစ်ပြီး API trading အတွက် ရှားရှားပါးပါး ပေါ်သည်။ enum အပြည့်တွင် အချက် 112 ခု ရှိသည် — စာရင်းအပြည့်အတွက်
> `mrpc_mt4_error_pb2` အတွင်းရှိ `MqlErrorCode` ကို စစ်ဆေးပါ။

---

## Error များကို စစ်ဆေးခြင်း

### အောက်ခြေအလွှာ (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket}၊ ဈေးနှုန်း {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("ငွေ မလုံလောက် — volume လျှော့ပါ သို့မဟုတ် margin ထည့်ပါ")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("ဈေးကွက် ပိတ်ထားသည် — trading အချိန်အတွင်း ကြိုးစားပါ")
    else:
        print(f"Trade ပျက်ကွက်: {e.error.mql_error_description} (ကုဒ် {code})")
```

### အပေါ်အလွှာ (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Order #{ticket} ဖွင့်ပြီး")
except OrderRejected as e:
    print(f"Order ငြင်းပယ်ခံရ: {e}")      # message သည် server error ကို ထုပ်ပိုးထားသည်
    print(f"အသေးစိတ်: {e.details}")     # payload (symbol၊ lots၊ …)
except MT4Error as e:
    print(f"SDK အမှား: {e}")
```

---

## ယာယီ error များကို ပြန်ကြိုးစားခြင်း

အချို့ code များသည် **ယာယီ** ဖြစ်ပြီး ပြန်ကြိုးစားရန် လုံခြုံသည် (တိုတောင်းသော backoff ဖြင့် အကောင်းဆုံး):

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
                await asyncio.sleep(attempt)   # 1 စက္ကန့်၊ 2 စက္ကန့်၊ …
                continue
            raise
    raise RuntimeError(f"{max_retries} ကြိမ် ကြိုးစားပြီးနောက် ပျက်ကွက်")
```

**အမြဲတမ်း** error များ (ပြန်မကြိုးစားပါနှင့်): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). Request သို့မဟုတ် အခြေအနေများကို ပြင်ပါ။

---

## အကောင်းဆုံး အလေ့အကျင့်များ

### ✅ လုပ်ပါ

1. **Trading ခေါ်ဆိုမှုများကို `try/except` ဖြင့် ထုပ်ပါ** — MT4 သည် ပျက်ကွက်မှုများကို ထိုသို့ အစီရင်ခံသည်။
2. **`e.error.mql_error_int_code` ကို စစ်ဆေးပါ** တိကျသော အကြောင်းရင်းအလိုက် ခွဲခြားရန်။
3. **magic number အစား `MqlErrorCode` enum ကို အသုံးပြုပါ** (`134` မဟုတ်ဘဲ `ERR_NOT_ENOUGH_MONEY`)။
4. **ယာယီ code များကိုသာ** တိုတောင်းသော backoff ဖြင့် ပြန်ကြိုးစားပါ။

### ❌ မလုပ်ပါနှင့်

1. **`returned_code` ကို poll မလုပ်ပါနှင့်** — MT4 တွင် မရှိပါ; ticket ပြန်ရခြင်းသည် အောင်မြင်ခြင်း ဖြစ်ပြီးသား။
2. **အမြဲတမ်း error များကို ပြန်မကြိုးစားပါနှင့်** (ငွေ မလုံလောက်၊ stop မမှန်ကန်၊ ဈေးကွက် ပိတ်)။
3. **exception များကို တိတ်တဆိတ် မမျိုချပါနှင့်** — `e.error.mql_error_description` ကို log လုပ်ပါ။

---

## အမြန် ကိုးကားဇယား

| အမျိုးအစား | Code များ | လုပ်ဆောင်ချက် |
|----------|-------|--------|
| **အောင်မြင်** | 0 (`ERR_NO_ERROR`) + ticket ပြန်ရ | ဆက်လုပ် |
| **ယာယီ** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | နှောင့်နှေးပြီး ပြန်ကြိုးစား |
| **Request မမှန်ကန်** | 3, 129, 130, 131 | Parameter များ ပြင် |
| **ကန့်သတ်ချက်များ** | 132, 133, 140, 149, 150 | Trading အခြေအနေများ စစ်ဆေး |
| **ကန့်သတ်အရေအတွက်** | 134, 148 | Volume လျှော့ / order များ ပိတ် |
| **အကောင့် / အခွင့်အရေး** | 7, 64, 65 | အကောင့်နှင့် ခွင့်ပြုချက်များ စစ်ဆေး |

---

## ဆက်စပ် ကြည့်ရန်

- [ENUMS အသုံးပြုမှု ကိုးကား](ENUMS_USAGE_REFERENCE.md) - protobuf enum အားလုံး
- [MT4Account API ကိုးကား](../MT4Account/MT4Account.Master.Overview.md) - low-level API
- [User Code Sandbox လမ်းညွှန်](USERCODE_SANDBOX_GUIDE.md) - လက်တွေ့ error-handling ပုံစံများ
