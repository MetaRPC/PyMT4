# ເອກະສານອ້າງອີງລະຫັດຂໍ້ຜິດພາດ / ລະຫັດສົ່ງຄືນ MT4 — Python

## 🛡️ MT4 ລາຍງານຂໍ້ຜິດພາດແນວໃດ

ແຕກຕ່າງຈາກ MT5 (ທີ່ສົ່ງຄືນ `returned_code` / `TRADE_RETCODE_*` ແບບຕົວເລກໃນທຸກຜົນການເທຣດ),
**MT4 ລາຍງານຄວາມລົ້ມເຫຼວເປັນ Python exception**. ການເອີ້ນເທຣດຈະ:

- **ສຳເລັດ** — ແລະສົ່ງຄືນຂໍ້ມູນ (ເຊັ່ນ `order_send` ສົ່ງຄືນ ticket), ຫຼື
- **ລົ້ມເຫຼວ** — ແລະຍົກ exception ທີ່ມີຂໍ້ຜິດພາດແບບມີໂຄງສ້າງ.

> ໃນ PyMT4 **ບໍ່ມີ** ຟິວ `returned_code` ແລະ **ບໍ່ມີ** ຄ່າຄົງທີ່ `TRADE_RETCODE_*`.
> ລະຫັດຂໍ້ຜິດພາດ MQL4 ແບບດັ້ງເດີມຢູ່ໃນ enum `MqlErrorCode` (ເບິ່ງດ້ານລຸ່ມ).

### ຕົວຢ່າງດ່ວນ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ ເປີດ order ແລ້ວ: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error ແມ່ນ protobuf Error ແບບມີໂຄງສ້າງ
    print(f"✗ ການເທຣດລົ້ມເຫຼວ: {e.error.mql_error_description} "
          f"(ລະຫັດ {e.error.mql_error_int_code})")
```

**ຈຸດສຳຄັນ:** ບໍ່ມີ exception = ການເທຣດຜ່ານແລ້ວ; exception ບອກ *ເຫດຜົນ* ທີ່ມັນບໍ່ຜ່ານ.

---

## ລະຫັດມາຈາກໃສ?

ລະຫັດຂໍ້ຜິດພາດແມ່ນ **ລະຫັດຂໍ້ຜິດພາດ MQL4** ມາດຕະຖານ ທີ່ກຳນົດໃນ protobuf enum
`MqlErrorCode` ພາຍໃນ `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. ພວກມັນຖືກສົ່ງຄືນໂດຍ
ເຊີບເວີເທຣດ ແລະສອດຄ່ອງກັບລະຫັດທີ່ `GetLastError()` ສົ່ງຄືນພາຍໃນ MQL4 EA.

---

## ຂໍ້ຜິດພາດປາກົດໃນ API ແນວໃດ

### ລະດັບຕ່ຳ — `MT4Account`

`MT4Account` ຍົກ exception ສອງປະເພດ (ກຳນົດໃນ `MetaRpcMT4.mt4_account`):

| Exception | ເມື່ອໃດ |
|-----------|------|
| `ConnectExceptionMT4` | ເອີ້ນ method ກ່ອນ `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | ເຊີບເວີສົ່ງຄືນຂໍ້ຜິດພາດສຳລັບ request |

`ApiExceptionMT4.error` ແມ່ນຂໍ້ຄວາມ protobuf `Error` ທີ່ມີຟິວດັ່ງນີ້:

| ຟິວ | ປະເພດ | ຄວາມໝາຍ |
|-------|------|---------|
| `type` | `ErrorType` | ໝວດລະດັບສູງ: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | ລະຫັດຂໍ້ຜິດພາດຂອງ gateway (ເຊັ່ນ `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | ຂໍ້ຄວາມ gateway ທີ່ອ່ານໄດ້ |
| `mql_error_code` | `MqlErrorCode` | ຂໍ້ຜິດພາດ MQL4 ແບບສັນຍາລັກ (ເຊັ່ນ `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | ຂໍ້ຜິດພາດ MQL4 ແບບຕົວເລກ (ເຊັ່ນ `134`) |
| `mql_error_description` | `string` | ຄຳອະທິບາຍຂໍ້ຜິດພາດ MQL4 |
| `stack_trace` | `string` | stack trace ຝັ່ງເຊີບເວີ (ສຳລັບວິນິດໄສ) |
| `command_type_name` | `string` | RPC ໃດທີ່ສ້າງຂໍ້ຜິດພາດ |

### ລະດັບສູງ — `MT4Service` / `MT4Sugar`

ຊັ້ນ Sugar ແປຂໍ້ຜິດພາດຝັ່ງ backend ເປັນ exception ຂອງໂດເມນຈາກ
`app/Helper/errors.py`:

| Exception | ຍົກສຳລັບ (ຕາມບໍລິບົດ) |
|-----------|-------------------------|
| `OrderRejected` | ຄວາມລົ້ມເຫຼວຂອງ `order_send` / `place_order` |
| `ModifyRejected` | ຄວາມລົ້ມເຫຼວຂອງ `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | ບັນຫາການເຊື່ອມຕໍ່ໃໝ່ / session / handshake |
| `RateLimitExceeded` | ຕົວກັ້ນອັດຕາຝັ່ງ client ຖືກກະຕຸ້ນ |
| `MT4Error` | ຄລາສພື້ນຖານ / ກໍລະນີອື່ນ |

ແຕ່ລະ `MT4Error` ມີຄຸນສົມບັດ `.code` ແລະ `.details` ແບບທາງເລືອກ ແລະຂໍ້ຄວາມຂອງມັນຫໍ່
ຂໍ້ຜິດພາດລະດັບຕ່ຳເດີມ.

---

## ລະຫັດຂໍ້ຜິດພາດ MQL4 (`MqlErrorCode`)

### ເຊີບເວີເທຣດ ແລະລະຫັດທົ່ວໄປ

| ລະຫັດ | ຄ່າຄົງທີ່ | ຄວາມໝາຍ |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | ບໍ່ມີຂໍ້ຜິດພາດ (ສຳເລັດ) |
| **1** | `ERR_NO_RESULT` | ບໍ່ມີຂໍ້ຜິດພາດ ແຕ່ຜົນບໍ່ຮູ້ |
| **2** | `ERR_COMMON_ERROR` | ຂໍ້ຜິດພາດທົ່ວໄປ |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | ພາຣາມິເຕີການເທຣດບໍ່ຖືກຕ້ອງ |
| **4** | `ERR_SERVER_BUSY` | ເຊີບເວີເທຣດກຳລັງຫຍຸ້ງ |
| **5** | `ERR_OLD_VERSION` | ເວີຊັນ terminal ເກົ່າ |
| **6** | `ERR_NO_CONNECTION` | ບໍ່ມີການເຊື່ອມຕໍ່ກັບເຊີບເວີເທຣດ |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | ສິດບໍ່ພຽງພໍ |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | ສົ່ງ request ຖີ່ເກີນໄປ |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | ການດຳເນີນການເທຣດຜິດປົກກະຕິ |
| **64** | `ERR_ACCOUNT_DISABLED` | ບັນຊີຖືກປິດໃຊ້ |
| **65** | `ERR_INVALID_ACCOUNT` | ບັນຊີບໍ່ຖືກຕ້ອງ |
| **128** | `ERR_TRADE_TIMEOUT` | ການເທຣດໝົດເວລາ |
| **129** | `ERR_INVALID_PRICE` | ລາຄາບໍ່ຖືກຕ້ອງ |
| **130** | `ERR_INVALID_STOPS` | stops ບໍ່ຖືກຕ້ອງ (SL/TP ໃກ້ລາຄາເກີນໄປ) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | ປະລິມານການເທຣດບໍ່ຖືກຕ້ອງ |
| **132** | `ERR_MARKET_CLOSED` | ຕະຫຼາດປິດ |
| **133** | `ERR_TRADE_DISABLED` | ການເທຣດຖືກປິດໃຊ້ |
| **134** | `ERR_NOT_ENOUGH_MONEY` | ເງິນບໍ່ພຽງພໍ |
| **135** | `ERR_PRICE_CHANGED` | ລາຄາປ່ຽນ |
| **136** | `ERR_OFF_QUOTES` | ບໍ່ມີລາຄາ (off quotes) |
| **137** | `ERR_BROKER_BUSY` | ນາຍໜ້າກຳລັງຫຍຸ້ງ |
| **138** | `ERR_REQUOTE` | ລາຄາໃໝ່ (requote) |
| **139** | `ERR_ORDER_LOCKED` | order ຖືກລັອກ |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | ອະນຸຍາດສະເພາະຕຳແໜ່ງ long |
| **141** | `ERR_TOO_MANY_REQUESTS` | request ຫຼາຍເກີນໄປ |
| **145** | `ERR_TRADE_MODIFY_DENIED` | ການແກ້ໄຂຖືກປະຕິເສດ (order ໃກ້ຕະຫຼາດເກີນໄປ) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | ບໍລິບົດການເທຣດກຳລັງຫຍຸ້ງ |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | ນາຍໜ້າປະຕິເສດການຕັ້ງວັນໝົດອາຍຸ |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | order ທີ່ເປີດ / pending ຫຼາຍເກີນໄປ |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | ຫ້າມ hedging |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | ຫ້າມຕາມກົດ FIFO |

> ລະຫັດ **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) ແມ່ນຂໍ້ຜິດພາດ *runtime* ຂອງ MQL4
> ແລະປາກົດໜ້ອຍໃນການເທຣດຜ່ານ API. enum ເຕັມມີ 112 ລາຍການ — ກວດ
> `MqlErrorCode` ໃນ `mrpc_mt4_error_pb2` ເພື່ອເບິ່ງລາຍການຄົບ.

---

## ການກວດຂໍ້ຜິດພາດ

### ລະດັບຕ່ຳ (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("ເງິນບໍ່ພຽງພໍ — ຫຼຸດປະລິມານ ຫຼືເພີ່ມ margin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("ຕະຫຼາດປິດ — ລອງໃນຊ່ວງເວລາເທຣດ")
    else:
        print(f"ການເທຣດລົ້ມເຫຼວ: {e.error.mql_error_description} (ລະຫັດ {code})")
```

### ລະດັບສູງ (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ ເປີດ order #{ticket} ແລ້ວ")
except OrderRejected as e:
    print(f"order ຖືກປະຕິເສດ: {e}")      # ຂໍ້ຄວາມຫໍ່ຂໍ້ຜິດພາດຂອງເຊີບເວີ
    print(f"ລາຍລະອຽດ: {e.details}")     # payload (ສັນຍາລັກ, lots, …)
except MT4Error as e:
    print(f"ຂໍ້ຜິດພາດ SDK: {e}")
```

---

## ການລອງໃໝ່ຂໍ້ຜິດພາດຊົ່ວຄາວ

ບາງລະຫັດເປັນ **ຊົ່ວຄາວ** ແລະລອງໃໝ່ໄດ້ຢ່າງປອດໄພ (ຄວນລໍຖ້າສັ້ນໆກ່ອນລອງໃໝ່):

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
    raise RuntimeError(f"failed after {max_retries} attempts")
```

ຂໍ້ຜິດພາດ **ຖາວອນ** (ຢ່າລອງໃໝ່): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). ແກ້ request ຫຼືເງື່ອນໄຂ.

---

## ຫຼັກປະຕິບັດທີ່ດີ

### ✅ ຄວນເຮັດ

1. **ຫໍ່ການເອີ້ນເທຣດດ້ວຍ `try/except`** — ນັ້ນແມ່ນວິທີທີ່ MT4 ລາຍງານຄວາມລົ້ມເຫຼວ.
2. **ກວດ `e.error.mql_error_int_code`** ເພື່ອແຍກສາຂາຕາມເຫດຜົນທີ່ແນ່ນອນ.
3. **ໃຊ້ enum `MqlErrorCode`** ແທນຕົວເລກວິເສດ (ໃຊ້ `ERR_NOT_ENOUGH_MONEY` ບໍ່ແມ່ນ `134`).
4. **ລອງໃໝ່ສະເພາະລະຫັດຊົ່ວຄາວ** ພ້ອມການລໍຖ້າສັ້ນໆ.

### ❌ ບໍ່ຄວນເຮັດ

1. **ຢ່າ poll `returned_code`** — MT4 ບໍ່ມີ; ticket ທີ່ສົ່ງຄືນແລ້ວໝາຍເຖິງຄວາມສຳເລັດ.
2. **ຢ່າລອງໃໝ່ຂໍ້ຜິດພາດຖາວອນ** (ເງິນບໍ່ພຽງພໍ, stops ບໍ່ຖືກຕ້ອງ, ຕະຫຼາດປິດ).
3. **ຢ່າກືນ exception ແບບງຽບ** — ບັນທຶກ `e.error.mql_error_description`.

---

## ຕາຕະລາງອ້າງອີງດ່ວນ

| ໝວດ | ລະຫັດ | ການກະທຳ |
|----------|-------|--------|
| **ສຳເລັດ** | 0 (`ERR_NO_ERROR`) + ticket ທີ່ສົ່ງຄືນ | ສືບຕໍ່ |
| **ຊົ່ວຄາວ** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | ລອງໃໝ່ຫຼັງລໍຖ້າ |
| **request ບໍ່ຖືກຕ້ອງ** | 3, 129, 130, 131 | ແກ້ພາຣາມິເຕີ |
| **ຂໍ້ຈຳກັດ** | 132, 133, 140, 149, 150 | ກວດເງື່ອນໄຂການເທຣດ |
| **ຂີດຈຳກັດ** | 134, 148 | ຫຼຸດປະລິມານ / ປິດ order |
| **ບັນຊີ / ສິດ** | 7, 64, 65 | ກວດບັນຊີ ແລະສິດ |

---

## ເບິ່ງເພີ່ມ

- [ເອກະສານອ້າງອີງການໃຊ້ ENUM](ENUMS_USAGE_REFERENCE.md) - protobuf enum ທັງໝົດ
- [ເອກະສານອ້າງອີງ API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API ລະດັບຕ່ຳ
- [ຄູ່ມື User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) - ຮູບແບບຈັດການຂໍ້ຜິດພາດໃນການໃຊ້ຈິງ
