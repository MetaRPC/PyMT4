# Sanggunian ng Error / Return Code ng MT4 - Python

## 🛡️ Paano nag-uulat ng error ang MT4

Hindi tulad ng MT5 (na nagbabalik ng numeric na `returned_code` / `TRADE_RETCODE_*` sa bawat resulta ng trade), **inuulat ng MT4 ang mga pagkabigo bilang Python exception**. Ang isang trading call ay maaaring:

- **magtagumpay** — at ibalik ang data nito (hal. nagbabalik ang `order_send` ng ticket), o
- **mabigo** — at maglabas ng exception na may structured error.

> **Walang** field na `returned_code` at **walang** constant na `TRADE_RETCODE_*` sa
> PyMT4. Ang klasikong MQL4 error code ay nasa enum na `MqlErrorCode` (tingnan sa ibaba).

### Mabilisang halimbawa

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Nabuksan ang order: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error ang structured protobuf Error
    print(f"✗ Nabigo ang trade: {e.error.mql_error_description} "
          f"(code {e.error.mql_error_int_code})")
```

**Pangunahing punto:** walang exception = tumuloy ang trade; sinasabi ng exception *kung bakit* hindi ito tumuloy.

---

## Saan nanggagaling ang mga code?

Ang mga error code ay ang standard na **MQL4 error code**, na tinukoy sa protobuf enum
na `MqlErrorCode` sa loob ng `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. Ibinabalik ang mga ito ng
trading server at tumutugma sa mga code na ibinabalik ng `GetLastError()` sa loob ng MQL4 EA.

---

## Paano lumilitaw ang mga error sa API

### Low-level — `MT4Account`

Naglalabas ang `MT4Account` ng dalawang uri ng exception (tinukoy sa `MetaRpcMT4.mt4_account`):

| Exception | Kailan |
|-----------|------|
| `ConnectExceptionMT4` | Tinawag ang isang method bago ang `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | Nagbalik ang server ng error para sa request |

Ang `ApiExceptionMT4.error` ay protobuf `Error` message na may mga field na ito:

| Field | Uri | Kahulugan |
|-------|------|---------|
| `type` | `ErrorType` | High-level na kategorya: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Error code ng gateway (hal. `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | Nababasang mensahe ng gateway |
| `mql_error_code` | `MqlErrorCode` | Simbolikong MQL4 error (hal. `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | Numeric na MQL4 error (hal. `134`) |
| `mql_error_description` | `string` | Paglalarawan ng MQL4 error |
| `stack_trace` | `string` | Stack trace sa panig ng server (diagnostics) |
| `command_type_name` | `string` | Aling RPC ang gumawa ng error |

### High-level — `MT4Service` / `MT4Sugar`

Isinasalin ng Sugar layer ang mga backend error sa domain exception mula sa
`app/Helper/errors.py`:

| Exception | Inilalabas para sa (ayon sa konteksto) |
|-----------|-------------------------|
| `OrderRejected` | Mga pagkabigo ng `order_send` / `place_order` |
| `ModifyRejected` | Mga pagkabigo ng `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | Mga isyu sa reconnect / session / handshake |
| `RateLimitExceeded` | Na-trip ang client-side rate-limit guard |
| `MT4Error` | base class / anumang iba pa |

May opsyonal na attribute na `.code` at `.details` ang bawat `MT4Error`, at binabalot ng mensahe nito
ang orihinal na low-level error.

---

## Mga MQL4 Error Code (`MqlErrorCode`)

### Trade server at mga karaniwang code

| Code | Constant | Kahulugan |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | Walang error (tagumpay) |
| **1** | `ERR_NO_RESULT` | Walang error, pero hindi alam ang resulta |
| **2** | `ERR_COMMON_ERROR` | Karaniwang error |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | Hindi wastong parameter ng trade |
| **4** | `ERR_SERVER_BUSY` | Abala ang trade server |
| **5** | `ERR_OLD_VERSION` | Lumang bersyon ng terminal |
| **6** | `ERR_NO_CONNECTION` | Walang koneksyon sa trade server |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | Kulang ang karapatan |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | Masyadong madalas ang mga request |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | May sira ang trade operation |
| **64** | `ERR_ACCOUNT_DISABLED` | Naka-disable ang account |
| **65** | `ERR_INVALID_ACCOUNT` | Hindi wastong account |
| **128** | `ERR_TRADE_TIMEOUT` | Timeout ang trade |
| **129** | `ERR_INVALID_PRICE` | Hindi wastong presyo |
| **130** | `ERR_INVALID_STOPS` | Hindi wastong stops (masyadong malapit ang SL/TP sa presyo) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | Hindi wastong volume ng trade |
| **132** | `ERR_MARKET_CLOSED` | Sarado ang market |
| **133** | `ERR_TRADE_DISABLED` | Naka-disable ang trading |
| **134** | `ERR_NOT_ENOUGH_MONEY` | Kulang ang pera |
| **135** | `ERR_PRICE_CHANGED` | Nagbago ang presyo |
| **136** | `ERR_OFF_QUOTES` | Off quotes (walang presyo) |
| **137** | `ERR_BROKER_BUSY` | Abala ang broker |
| **138** | `ERR_REQUOTE` | Requote |
| **139** | `ERR_ORDER_LOCKED` | Naka-lock ang order |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | Long position lamang ang pinapayagan |
| **141** | `ERR_TOO_MANY_REQUESTS` | Masyadong maraming request |
| **145** | `ERR_TRADE_MODIFY_DENIED` | Tinanggihan ang pagbabago (masyadong malapit ang order sa market) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | Abala ang trade context |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | Tinanggihan ng broker ang setting ng expiration |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | Masyadong maraming bukas na order / pending order |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Ipinagbabawal ang hedging |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | Ipinagbabawal ng FIFO rule |

> Ang mga code na **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) ay MQL4 *runtime* error
> at bihirang lumabas sa API trading. May 112 entry ang buong enum — i-introspect ang
> `MqlErrorCode` sa `mrpc_mt4_error_pb2` para sa kumpletong listahan.

---

## Pagsusuri ng mga error

### Low-level (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket} sa {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("Kulang ang pera — bawasan ang volume o magdagdag ng margin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("Sarado ang market — subukan sa oras ng trading")
    else:
        print(f"Nabigo ang trade: {e.error.mql_error_description} (code {code})")
```

### High-level (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Nabuksan ang order #{ticket}")
except OrderRejected as e:
    print(f"Tinanggihan ang order: {e}")      # binabalot ng mensahe ang error ng server
    print(f"mga detalye: {e.details}")     # payload (symbol, lots, …)
except MT4Error as e:
    print(f"Error sa SDK: {e}")
```

---

## Pag-retry ng mga transient error

May ilang code na **pansamantala** at ligtas i-retry (mainam na may maikling backoff):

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
    raise RuntimeError(f"nabigo pagkatapos ng {max_retries} na pagtatangka")
```

**Permanenteng** error (huwag i-retry): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). Ayusin ang request o ang mga kondisyon.

---

## Pinakamahuhusay na Kasanayan

### ✅ GAWIN

1. **Balutin ang mga trading call sa `try/except`** — ganito inuulat ng MT4 ang mga pagkabigo.
2. **Suriin ang `e.error.mql_error_int_code`** para mag-branch ayon sa eksaktong dahilan.
3. **Gamitin ang enum na `MqlErrorCode`** sa halip na magic number (`ERR_NOT_ENOUGH_MONEY`, hindi `134`).
4. **I-retry lamang ang mga transient code** na may maikling backoff.

### ❌ HUWAG

1. **Huwag i-poll ang `returned_code`** — wala nito ang MT4; ang ibinalik na ticket ay tagumpay na.
2. **Huwag i-retry ang mga permanenteng error** (kulang ang pera, hindi wastong stops, sarado ang market).
3. **Huwag lunukin nang tahimik ang mga exception** — i-log ang `e.error.mql_error_description`.

---

## Talahanayan ng Mabilisang Sanggunian

| Kategorya | Mga Code | Aksyon |
|----------|-------|--------|
| **Tagumpay** | 0 (`ERR_NO_ERROR`) + ibinalik na ticket | Magpatuloy |
| **Transient** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | I-retry nang may delay |
| **Hindi wastong request** | 3, 129, 130, 131 | Ayusin ang mga parameter |
| **Mga restriksyon** | 132, 133, 140, 149, 150 | Suriin ang mga kondisyon ng trading |
| **Mga limitasyon** | 134, 148 | Bawasan ang volume / isara ang mga order |
| **Account / karapatan** | 7, 64, 65 | Suriin ang account at mga pahintulot |

---

## Tingnan din

- [Sanggunian sa Paggamit ng ENUM](ENUMS_USAGE_REFERENCE.md) - lahat ng protobuf enum
- [Sanggunian ng API ng MT4Account](../MT4Account/MT4Account.Master.Overview.md) - low-level API
- [Gabay sa User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) - mga pattern ng error-handling sa praktika
