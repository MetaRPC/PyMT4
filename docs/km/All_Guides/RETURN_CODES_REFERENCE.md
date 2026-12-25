# ឯកសារយោងកំហុស / Return Code របស់ MT4 - Python

## 🛡️ របៀបដែល MT4 រាយការណ៍កំហុស

MT5 ត្រឡប់ `returned_code` / `TRADE_RETCODE_*` ជាលេខលើលទ្ធផលជួញដូររាល់ដង។
**MT4 រាយការណ៍ការបរាជ័យជា Python exception**។ ការហៅជួញដូរមួយអាច៖

- **ជោគជ័យ** — ហើយត្រឡប់ទិន្នន័យរបស់វា (ឧ. `order_send` ត្រឡប់ ticket) ឬ
- **បរាជ័យ** — ហើយបង្កើត exception ដែលផ្ទុកកំហុសមានរចនាសម្ព័ន្ធ។

> ក្នុង PyMT4 **គ្មាន** field `returned_code` និង **គ្មាន** ថេរ `TRADE_RETCODE_*` ទេ។
> លេខកូដកំហុស MQL4 បុរាណស្ថិតក្នុង enum `MqlErrorCode` (មើលខាងក្រោម)។

### ឧទាហរណ៍រហ័ស

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ បានបើក order៖ #{ticket}")
except ApiExceptionMT4 as e:
    # e.error គឺជា protobuf Error ដែលមានរចនាសម្ព័ន្ធ
    print(f"✗ ការជួញដូរបរាជ័យ៖ {e.error.mql_error_description} "
          f"(កូដ {e.error.mql_error_int_code})")
```

**ចំណុចសំខាន់៖** គ្មាន exception = ការជួញដូរបានឆ្លងកាត់; exception ប្រាប់អ្នកពី *មូលហេតុ* ដែលវា
មិនបានឆ្លងកាត់។

---

## លេខកូដមកពីណា?

លេខកូដកំហុសគឺជា **លេខកូដកំហុស MQL4** ស្តង់ដារ ដែលកំណត់ក្នុង protobuf enum
`MqlErrorCode` នៅក្នុង `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`។ ពួកវាត្រូវបានត្រឡប់ដោយ
ម៉ាស៊ីនមេជួញដូរ ហើយឆ្លុះបញ្ចាំងលេខកូដដែល `GetLastError()` ត្រឡប់ក្នុង MQL4 EA។

---

## របៀបដែលកំហុសលេចឡើងក្នុង API

### កម្រិតទាប — `MT4Account`

`MT4Account` បង្កើត exception ពីរប្រភេទ (កំណត់ក្នុង `MetaRpcMT4.mt4_account`)៖

| ប្រភេទ Exception | ពេលណា |
|-----------|------|
| `ConnectExceptionMT4` | method ត្រូវបានហៅមុន `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | ម៉ាស៊ីនមេបានត្រឡប់កំហុសសម្រាប់ request |

`ApiExceptionMT4.error` គឺជា protobuf message `Error` ដែលមាន field ទាំងនេះ៖

| ឈ្មោះ field | ប្រភេទ | អត្ថន័យ |
|-------|------|---------|
| `type` | `ErrorType` | ប្រភេទកម្រិតខ្ពស់៖ `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | លេខកូដកំហុស gateway (ឧ. `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | សារកំហុស gateway ដែលអានបាន |
| `mql_error_code` | `MqlErrorCode` | កំហុស MQL4 ជានិមិត្តសញ្ញា (ឧ. `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | កំហុស MQL4 ជាលេខ (ឧ. `134`) |
| `mql_error_description` | `string` | ការពិពណ៌នាកំហុស MQL4 |
| `stack_trace` | `string` | stack trace ខាងម៉ាស៊ីនមេ (សម្រាប់វិនិច្ឆ័យ) |
| `command_type_name` | `string` | RPC ណាដែលបង្កើតកំហុស |

### កម្រិតខ្ពស់ — `MT4Service` / `MT4Sugar`

ស្រទាប់ Sugar បកប្រែកំហុស backend ទៅជា domain exception ពី
`app/Helper/errors.py`៖

| ប្រភេទ Exception | បង្កើតសម្រាប់ (តាមបរិបទ) |
|-----------|-------------------------|
| `OrderRejected` | ការបរាជ័យ `order_send` / `place_order` |
| `ModifyRejected` | ការបរាជ័យ `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | បញ្ហាភ្ជាប់ឡើងវិញ / session / handshake |
| `RateLimitExceeded` | ការពារកំណត់អត្រាខាង client ត្រូវបានបើក |
| `MT4Error` | ថ្នាក់មូលដ្ឋាន / ករណីផ្សេងទៀត |

`MT4Error` នីមួយៗមាន attribute `.code` និង `.details` ជាជម្រើស ហើយសាររបស់វារុំ
កំហុសកម្រិតទាបដើម។

---

## លេខកូដកំហុស MQL4 (`MqlErrorCode`)

### ម៉ាស៊ីនមេជួញដូរ និងលេខកូដទូទៅ

| កូដ | ថេរ | អត្ថន័យ |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | គ្មានកំហុស (ជោគជ័យ) |
| **1** | `ERR_NO_RESULT` | គ្មានកំហុស ប៉ុន្តែលទ្ធផលមិនស្គាល់ |
| **2** | `ERR_COMMON_ERROR` | កំហុសទូទៅ |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | ប៉ារ៉ាម៉ែត្រជួញដូរមិនត្រឹមត្រូវ |
| **4** | `ERR_SERVER_BUSY` | ម៉ាស៊ីនមេជួញដូរកំពុងរវល់ |
| **5** | `ERR_OLD_VERSION` | កំណែ terminal ចាស់ |
| **6** | `ERR_NO_CONNECTION` | គ្មានការភ្ជាប់ទៅម៉ាស៊ីនមេជួញដូរ |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | សិទ្ធិមិនគ្រប់គ្រាន់ |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | request ញឹកញាប់ពេក |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | ប្រតិបត្តិការជួញដូរខូច |
| **64** | `ERR_ACCOUNT_DISABLED` | គណនីត្រូវបានបិទ |
| **65** | `ERR_INVALID_ACCOUNT` | គណនីមិនត្រឹមត្រូវ |
| **128** | `ERR_TRADE_TIMEOUT` | ការជួញដូរអស់ពេល |
| **129** | `ERR_INVALID_PRICE` | តម្លៃមិនត្រឹមត្រូវ |
| **130** | `ERR_INVALID_STOPS` | stop មិនត្រឹមត្រូវ (SL/TP ជិតតម្លៃពេក) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | volume ជួញដូរមិនត្រឹមត្រូវ |
| **132** | `ERR_MARKET_CLOSED` | ទីផ្សារបិទ |
| **133** | `ERR_TRADE_DISABLED` | ការជួញដូរត្រូវបានបិទ |
| **134** | `ERR_NOT_ENOUGH_MONEY` | លុយមិនគ្រប់គ្រាន់ |
| **135** | `ERR_PRICE_CHANGED` | តម្លៃបានផ្លាស់ប្តូរ |
| **136** | `ERR_OFF_QUOTES` | គ្មានតម្លៃ (off quotes) |
| **137** | `ERR_BROKER_BUSY` | broker កំពុងរវល់ |
| **138** | `ERR_REQUOTE` | ការផ្តល់តម្លៃឡើងវិញ (Requote) |
| **139** | `ERR_ORDER_LOCKED` | order ត្រូវបានចាក់សោ |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | អនុញ្ញាតតែ position ទិញ |
| **141** | `ERR_TOO_MANY_REQUESTS` | request ច្រើនពេក |
| **145** | `ERR_TRADE_MODIFY_DENIED` | ការកែត្រូវបានបដិសេធ (order ជិតទីផ្សារពេក) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | បរិបទជួញដូរកំពុងរវល់ |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | ការកំណត់ផុតកំណត់ត្រូវបាន broker បដិសេធ |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | order បើក / pending order ច្រើនពេក |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | ការហាមឃាត់ hedging |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | ហាមឃាត់ដោយច្បាប់ FIFO |

> លេខកូដ **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) គឺជាកំហុស *runtime* របស់ MQL4
> ហើយកម្រលេចឡើងសម្រាប់ការជួញដូរតាម API។ enum ពេញមាន 112 ធាតុ — ពិនិត្យ
> `MqlErrorCode` ក្នុង `mrpc_mt4_error_pb2` សម្រាប់បញ្ជីពេញលេញ។

---

## ការពិនិត្យកំហុស

### កម្រិតទាប (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket} នៅតម្លៃ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("លុយមិនគ្រប់គ្រាន់ — បន្ថយ volume ឬបន្ថែម margin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("ទីផ្សារបិទ — សាកល្បងក្នុងម៉ោងជួញដូរ")
    else:
        print(f"ការជួញដូរបរាជ័យ៖ {e.error.mql_error_description} (កូដ {code})")
```

### កម្រិតខ្ពស់ (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Order #{ticket} បានបើក")
except OrderRejected as e:
    print(f"Order ត្រូវបានបដិសេធ៖ {e}")      # សាររុំកំហុសម៉ាស៊ីនមេ
    print(f"ព័ត៌មានលម្អិត៖ {e.details}")     # payload (symbol, lots, …)
except MT4Error as e:
    print(f"កំហុស SDK៖ {e}")
```

---

## ការព្យាយាមឡើងវិញសម្រាប់កំហុសបណ្តោះអាសន្ន

លេខកូដខ្លះជា **បណ្តោះអាសន្ន** ហើយអាចព្យាយាមឡើងវិញដោយសុវត្ថិភាព (ល្អបំផុតជាមួយ backoff ខ្លី)៖

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141)។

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
                await asyncio.sleep(attempt)   # 1 វិនាទី, 2 វិនាទី, …
                continue
            raise
    raise RuntimeError(f"បរាជ័យបន្ទាប់ពី {max_retries} ដង")
```

កំហុស **អចិន្ត្រៃយ៍** (កុំព្យាយាមឡើងវិញ)៖ `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133)។ កែ request ឬលក្ខខណ្ឌ។

---

## ការអនុវត្តល្អបំផុត

### ✅ គួរធ្វើ

1. **រុំការហៅជួញដូរក្នុង `try/except`** — នេះជារបៀបដែល MT4 រាយការណ៍ការបរាជ័យ។
2. **ពិនិត្យ `e.error.mql_error_int_code`** ដើម្បីបំបែកតាមមូលហេតុជាក់លាក់។
3. **ប្រើ enum `MqlErrorCode`** ជំនួសលេខ magic (`ERR_NOT_ENOUGH_MONEY`, មិនមែន `134`)។
4. **ព្យាយាមឡើងវិញតែលេខកូដបណ្តោះអាសន្ន** ជាមួយ backoff ខ្លី។

### ❌ មិនគួរធ្វើ

1. **កុំ poll `returned_code`** — MT4 គ្មាន field នេះ; ticket ដែលត្រឡប់មានន័យថាជោគជ័យរួចហើយ។
2. **កុំព្យាយាមឡើងវិញកំហុសអចិន្ត្រៃយ៍** (លុយមិនគ្រប់, stop មិនត្រឹមត្រូវ, ទីផ្សារបិទ)។
3. **កុំលេប exception ដោយស្ងៀមស្ងាត់** — កត់ត្រា `e.error.mql_error_description`។

---

## តារាងយោងរហ័ស

| ប្រភេទ | កូដ | សកម្មភាព |
|----------|-------|--------|
| **ជោគជ័យ** | 0 (`ERR_NO_ERROR`) + ticket ដែលត្រឡប់ | បន្ត |
| **បណ្តោះអាសន្ន** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | ព្យាយាមឡើងវិញជាមួយការពន្យារ |
| **Request មិនត្រឹមត្រូវ** | 3, 129, 130, 131 | កែប៉ារ៉ាម៉ែត្រ |
| **ការរឹតត្បិត** | 132, 133, 140, 149, 150 | ពិនិត្យលក្ខខណ្ឌជួញដូរ |
| **ដែនកំណត់** | 134, 148 | បន្ថយ volume / បិទ order |
| **គណនី / សិទ្ធិ** | 7, 64, 65 | ពិនិត្យគណនី និងសិទ្ធិ |

---

## មើលផងដែរ

- [ឯកសារយោងការប្រើ ENUM](ENUMS_USAGE_REFERENCE.md) - enum protobuf ទាំងអស់
- [ឯកសារយោង API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API កម្រិតទាប
- [មគ្គុទ្ទេសក៍ User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) - គំរូគ្រប់គ្រងកំហុសក្នុងការអនុវត្ត
