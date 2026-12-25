# MT4 ত্রুটি / রিটার্ন কোড রেফারেন্স - Python

## 🛡️ MT4 কীভাবে ত্রুটি জানায়

MT5-এর সঙ্গে পার্থক্য হলো (MT5 প্রতিটি ট্রেড ফলাফলে সংখ্যাসূচক `returned_code` / `TRADE_RETCODE_*` ফেরত দেয়), **MT4 ব্যর্থতা Python এক্সেপশন হিসেবে জানায়**। একটি ট্রেডিং কল হয়:

- **সফল হয়** — এবং তার ডেটা ফেরত দেয় (যেমন `order_send` একটি টিকেট ফেরত দেয়), অথবা
- **ব্যর্থ হয়** — এবং কাঠামোবদ্ধ ত্রুটিসহ একটি এক্সেপশন তোলে।

> PyMT4-এ **কোনো** `returned_code` ফিল্ড নেই এবং **কোনো** `TRADE_RETCODE_*` কনস্ট্যান্ট নেই। ক্লাসিক MQL4 ত্রুটি কোড `MqlErrorCode` enum-এ থাকে (নিচে দেখুন)।

### দ্রুত উদাহরণ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ অর্ডার খোলা হয়েছে: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error হলো কাঠামোবদ্ধ protobuf Error
    print(f"✗ ট্রেড ব্যর্থ: {e.error.mql_error_description} "
          f"(কোড {e.error.mql_error_int_code})")
```

**মূল বিষয়:** এক্সেপশন না থাকলে ট্রেড সম্পন্ন হয়েছে; এক্সেপশন বলে দেয় *কেন* হয়নি।

---

## কোডগুলো কোথা থেকে আসে?

ত্রুটি কোডগুলো মানক **MQL4 ত্রুটি কোড**, যা `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`-এর ভিতরে protobuf enum
`MqlErrorCode`-এ সংজ্ঞায়িত। এগুলো ট্রেডিং সার্ভার ফেরত দেয় এবং MQL4 EA-এর ভিতরে `GetLastError()` যে কোড ফেরত দেয় তার সঙ্গে মিলে যায়।

---

## API-তে ত্রুটি কীভাবে দেখা যায়

### লো-লেভেল — `MT4Account`

`MT4Account` দুই ধরনের এক্সেপশন তোলে (`MetaRpcMT4.mt4_account`-এ সংজ্ঞায়িত):

| এক্সেপশন | কখন |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` / `connect_by_host_port`-এর আগে কোনো মেথড কল করা হয়েছে |
| `ApiExceptionMT4` | সার্ভার অনুরোধের জন্য ত্রুটি ফেরত দিয়েছে |

`ApiExceptionMT4.error` একটি protobuf `Error` মেসেজ, যাতে এই ফিল্ডগুলো থাকে:

| ফিল্ড | টাইপ | অর্থ |
|-------|------|---------|
| `type` | `ErrorType` | উচ্চ-স্তরের শ্রেণি: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | গেটওয়ে ত্রুটি কোড (যেমন `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | মানুষের পড়ার উপযোগী গেটওয়ে বার্তা |
| `mql_error_code` | `MqlErrorCode` | প্রতীকী MQL4 ত্রুটি (যেমন `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | সংখ্যাসূচক MQL4 ত্রুটি (যেমন `134`) |
| `mql_error_description` | `string` | MQL4 ত্রুটির বিবরণ |
| `stack_trace` | `string` | সার্ভার-সাইড স্ট্যাক ট্রেস (ডায়াগনস্টিকস) |
| `command_type_name` | `string` | কোন RPC ত্রুটি তৈরি করেছে |

### হাই-লেভেল — `MT4Service` / `MT4Sugar`

Sugar স্তর ব্যাকএন্ড ত্রুটিকে `app/Helper/errors.py`-এর ডোমেইন এক্সেপশনে রূপান্তর করে:

| এক্সেপশন | কোন প্রসঙ্গে ওঠে |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` ব্যর্থতা |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` ব্যর্থতা |
| `ConnectivityError` | পুনঃসংযোগ / সেশন / হ্যান্ডশেক সমস্যা |
| `RateLimitExceeded` | ক্লায়েন্ট-সাইড রেট-লিমিট গার্ড চালু হয়েছে |
| `MT4Error` | বেস ক্লাস / অন্য যেকোনো কিছু |

প্রতিটি `MT4Error`-এ ঐচ্ছিক `.code` ও `.details` অ্যাট্রিবিউট থাকে, এবং এর বার্তা মূল লো-লেভেল ত্রুটিকে মোড়ে রাখে।

---

## MQL4 ত্রুটি কোড (`MqlErrorCode`)

### ট্রেড সার্ভার ও সাধারণ কোড

| কোড | কনস্ট্যান্ট | অর্থ |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | কোনো ত্রুটি নেই (সফল) |
| **1** | `ERR_NO_RESULT` | কোনো ত্রুটি নেই, কিন্তু ফলাফল অজানা |
| **2** | `ERR_COMMON_ERROR` | সাধারণ ত্রুটি |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | অবৈধ ট্রেড প্যারামিটার |
| **4** | `ERR_SERVER_BUSY` | ট্রেড সার্ভার ব্যস্ত |
| **5** | `ERR_OLD_VERSION` | পুরনো টার্মিনাল সংস্করণ |
| **6** | `ERR_NO_CONNECTION` | ট্রেড সার্ভারের সঙ্গে সংযোগ নেই |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | পর্যাপ্ত অধিকার নেই |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | অতিরিক্ত ঘন ঘন অনুরোধ |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | ত্রুটিপূর্ণ ট্রেড অপারেশন |
| **64** | `ERR_ACCOUNT_DISABLED` | অ্যাকাউন্ট নিষ্ক্রিয় |
| **65** | `ERR_INVALID_ACCOUNT` | অবৈধ অ্যাকাউন্ট |
| **128** | `ERR_TRADE_TIMEOUT` | ট্রেড টাইমআউট |
| **129** | `ERR_INVALID_PRICE` | অবৈধ দাম |
| **130** | `ERR_INVALID_STOPS` | অবৈধ স্টপ (SL/TP দামের খুব কাছে) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | অবৈধ ট্রেড ভলিউম |
| **132** | `ERR_MARKET_CLOSED` | মার্কেট বন্ধ |
| **133** | `ERR_TRADE_DISABLED` | ট্রেডিং নিষ্ক্রিয় |
| **134** | `ERR_NOT_ENOUGH_MONEY` | পর্যাপ্ত অর্থ নেই |
| **135** | `ERR_PRICE_CHANGED` | দাম পরিবর্তিত হয়েছে |
| **136** | `ERR_OFF_QUOTES` | কোট নেই (কোনো দাম নেই) |
| **137** | `ERR_BROKER_BUSY` | ব্রোকার ব্যস্ত |
| **138** | `ERR_REQUOTE` | রিকোট |
| **139** | `ERR_ORDER_LOCKED` | অর্ডার লক করা |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | শুধু লং পজিশন অনুমোদিত |
| **141** | `ERR_TOO_MANY_REQUESTS` | অতিরিক্ত অনুরোধ |
| **145** | `ERR_TRADE_MODIFY_DENIED` | পরিবর্তন প্রত্যাখ্যাত (অর্ডার মার্কেটের খুব কাছে) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | ট্রেড কনটেক্সট ব্যস্ত |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | ব্রোকার মেয়াদ সেটিং প্রত্যাখ্যান করেছে |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | অতিরিক্ত খোলা অর্ডার / পেন্ডিং অর্ডার |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | হেজিং নিষিদ্ধ |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO নিয়মে নিষিদ্ধ |

> **4000+** কোড (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) হলো MQL4 *রানটাইম* ত্রুটি
> এবং API ট্রেডিংয়ে খুব কম দেখা যায়। পূর্ণ enum-এ 112টি এন্ট্রি আছে — সম্পূর্ণ তালিকার জন্য
> `mrpc_mt4_error_pb2`-এ `MqlErrorCode` দেখুন।

---

## ত্রুটি পরীক্ষা করা

### লো-লেভেল (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ অর্ডার #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("পর্যাপ্ত অর্থ নেই — ভলিউম কমান বা মার্জিন যোগ করুন")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("মার্কেট বন্ধ — ট্রেডিং সময়ে চেষ্টা করুন")
    else:
        print(f"ট্রেড ব্যর্থ: {e.error.mql_error_description} (কোড {code})")
```

### হাই-লেভেল (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ অর্ডার #{ticket} খোলা হয়েছে")
except OrderRejected as e:
    print(f"অর্ডার প্রত্যাখ্যাত: {e}")      # বার্তায় সার্ভার ত্রুটি মোড়ানো থাকে
    print(f"বিবরণ: {e.details}")     # পেলোড (সিম্বল, লট, …)
except MT4Error as e:
    print(f"SDK ত্রুটি: {e}")
```

---

## ক্ষণস্থায়ী ত্রুটি পুনরায় চেষ্টা

কিছু কোড **অস্থায়ী** এবং পুনরায় চেষ্টা করা নিরাপদ (আদর্শভাবে ছোট ব্যাকঅফসহ):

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
    raise RuntimeError(f"{max_retries} চেষ্টার পর ব্যর্থ")
```

**স্থায়ী** ত্রুটি (পুনরায় চেষ্টা করবেন না): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133)। অনুরোধ বা শর্ত ঠিক করুন।

---

## সেরা অনুশীলন

### ✅ করুন

1. **ট্রেডিং কল `try/except`-এ মুড়ে নিন** — MT4 এভাবেই ব্যর্থতা জানায়।
2. **`e.error.mql_error_int_code` পরীক্ষা করুন** যাতে সঠিক কারণ অনুযায়ী শাখা বেছে নিতে পারেন।
3. **`MqlErrorCode` enum ব্যবহার করুন**, ম্যাজিক নম্বর নয় (`ERR_NOT_ENOUGH_MONEY`, `134` নয়)।
4. **শুধু ক্ষণস্থায়ী কোড পুনরায় চেষ্টা করুন**, ছোট ব্যাকঅফসহ।

### ❌ করবেন না

1. **`returned_code` পোল করবেন না** — MT4-এ এটি নেই; টিকেট ফেরত এলেই সফলতা বোঝায়।
2. **স্থায়ী ত্রুটি পুনরায় চেষ্টা করবেন না** (অপর্যাপ্ত অর্থ, অবৈধ স্টপ, মার্কেট বন্ধ)।
3. **এক্সেপশন নীরবে গিলে ফেলবেন না** — `e.error.mql_error_description` লগ করুন।

---

## দ্রুত রেফারেন্স টেবিল

| শ্রেণি | কোড | পদক্ষেপ |
|----------|-------|--------|
| **সফল** | 0 (`ERR_NO_ERROR`) + ফেরত আসা টিকেট | চালিয়ে যান |
| **ক্ষণস্থায়ী** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | বিলম্বসহ পুনরায় চেষ্টা |
| **অবৈধ অনুরোধ** | 3, 129, 130, 131 | প্যারামিটার ঠিক করুন |
| **সীমাবদ্ধতা** | 132, 133, 140, 149, 150 | ট্রেডিং শর্ত যাচাই করুন |
| **সীমা** | 134, 148 | ভলিউম কমান / অর্ডার বন্ধ করুন |
| **অ্যাকাউন্ট / অধিকার** | 7, 64, 65 | অ্যাকাউন্ট ও অনুমতি যাচাই করুন |

---

## আরও দেখুন

- [ENUM ব্যবহারের রেফারেন্স](ENUMS_USAGE_REFERENCE.md) - সব protobuf enum
- [MT4Account API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md) - লো-লেভেল API
- [ইউজার কোড স্যান্ডবক্স গাইড](USERCODE_SANDBOX_GUIDE.md) - বাস্তবে ত্রুটি-হ্যান্ডলিং প্যাটার্ন
