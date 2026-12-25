# Tham khảo Error / Return Codes của MT4 - Python

## 🛡️ MT4 báo lỗi như thế nào

Khác với MT5 (trả về `returned_code` dạng số / `TRADE_RETCODE_*` trong mỗi kết quả giao dịch), **MT4 báo lỗi bằng exception Python**. Một lần gọi giao dịch sẽ:

- **thành công** — trả về dữ liệu (ví dụ `order_send` trả về ticket), hoặc
- **thất bại** — và phát sinh exception chứa thông tin lỗi có cấu trúc.

> PyMT4 **không có** field `returned_code` và **không có** hằng số `TRADE_RETCODE_*`. Mã lỗi MQL4 cổ điển nằm trong enum `MqlErrorCode` (xem bên dưới).

### Ví dụ nhanh

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ Order opened: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error là protobuf Error có cấu trúc
    print(f"✗ Trade failed: {e.error.mql_error_description} "
          f"(code {e.error.mql_error_int_code})")
```

**Điểm chính:** không có exception nghĩa là giao dịch đã thành công; exception cho biết
*vì sao* giao dịch không thực hiện được.

---

## Các mã này đến từ đâu?

Các mã lỗi là **mã lỗi MQL4** tiêu chuẩn, được định nghĩa trong enum protobuf
`MqlErrorCode` trong `package/MetaRpcMT4/mrpc_mt4_error_pb2.py`. Các mã này do
server giao dịch trả về và tương ứng với mã do `GetLastError()` trả về trong EA MQL4.

---

## Lỗi xuất hiện trong API như thế nào

### Low level — `MT4Account`

`MT4Account` phát sinh hai kiểu exception (được định nghĩa trong `MetaRpcMT4.mt4_account`):

| Exception | Khi nào phát sinh |
|-----------|------|
| `ConnectExceptionMT4` | Gọi phương thức trước `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | Server trả về lỗi cho request |

`ApiExceptionMT4.error` là message `Error` của protobuf với các field sau:

| Field | Type | Meaning |
|-------|------|---------|
| `type` | `ErrorType` | Nhóm lỗi cấp cao: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | Mã lỗi gateway (ví dụ: `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | Thông báo gateway dễ đọc |
| `mql_error_code` | `MqlErrorCode` | Mã lỗi MQL4 dạng symbol (ví dụ: `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | Mã lỗi MQL4 dạng số (ví dụ: `134`) |
| `mql_error_description` | `string` | Mô tả lỗi MQL4 |
| `stack_trace` | `string` | Stack trace phía server (dùng để chẩn đoán) |
| `command_type_name` | `string` | RPC nào tạo ra lỗi |

### High level — `MT4Service` / `MT4Sugar`

Lớp Sugar chuyển lỗi backend thành các domain exception trong
`app/Helper/errors.py`:

| Exception | Phát sinh trong trường hợp |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` thất bại |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` thất bại |
| `ConnectivityError` | sự cố reconnect / session / handshake |
| `RateLimitExceeded` | chạm giới hạn rate-limit ở phía client |
| `MT4Error` | lớp cơ sở / các trường hợp khác |

Mỗi `MT4Error` có thể có các thuộc tính `.code` và `.details`; message của nó bao bọc
lỗi low-level ban đầu.

---

## Mã lỗi MQL4 (`MqlErrorCode`)

### Code phổ biến của trade server

| Code | Constant | Meaning |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | Không có lỗi (thành công) |
| **1** | `ERR_NO_RESULT` | Không có lỗi nhưng chưa rõ kết quả |
| **2** | `ERR_COMMON_ERROR` | Lỗi chung |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | Tham số giao dịch không hợp lệ |
| **4** | `ERR_SERVER_BUSY` | Server giao dịch đang bận |
| **5** | `ERR_OLD_VERSION` | Phiên bản terminal cũ |
| **6** | `ERR_NO_CONNECTION` | Không có kết nối tới server giao dịch |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | Không đủ quyền |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | Request quá thường xuyên |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | Thao tác giao dịch bị lỗi |
| **64** | `ERR_ACCOUNT_DISABLED` | Tài khoản bị vô hiệu hóa |
| **65** | `ERR_INVALID_ACCOUNT` | Tài khoản không hợp lệ |
| **128** | `ERR_TRADE_TIMEOUT` | Hết thời gian giao dịch |
| **129** | `ERR_INVALID_PRICE` | Giá không hợp lệ |
| **130** | `ERR_INVALID_STOPS` | Stop không hợp lệ (SL/TP quá gần giá) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | Khối lượng giao dịch không hợp lệ |
| **132** | `ERR_MARKET_CLOSED` | Thị trường đã đóng |
| **133** | `ERR_TRADE_DISABLED` | Giao dịch bị vô hiệu hóa |
| **134** | `ERR_NOT_ENOUGH_MONEY` | Không đủ tiền |
| **135** | `ERR_PRICE_CHANGED` | Giá đã thay đổi |
| **136** | `ERR_OFF_QUOTES` | Không có báo giá |
| **137** | `ERR_BROKER_BUSY` | Broker đang bận |
| **138** | `ERR_REQUOTE` | Requote |
| **139** | `ERR_ORDER_LOCKED` | Order đang bị khóa |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | Chỉ cho phép vị thế long |
| **141** | `ERR_TOO_MANY_REQUESTS` | Quá nhiều request |
| **145** | `ERR_TRADE_MODIFY_DENIED` | Không cho phép sửa đổi (order quá gần thị trường) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | Trade context đang bận |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | Broker không cho phép đặt thời hạn |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | Có quá nhiều order đang mở / pending order |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | Không cho phép hedging |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | Bị cấm theo quy tắc FIFO |

> Các code **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) là lỗi *runtime* của MQL4
> và hiếm khi xuất hiện khi giao dịch qua API. Enum đầy đủ có 112 entry — hãy kiểm tra
> `MqlErrorCode` trong `mrpc_mt4_error_pb2` để xem toàn bộ danh sách.

---

## Kiểm tra lỗi

### Low level (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ Order #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("Không đủ tiền — giảm volume hoặc bổ sung margin")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("Thị trường đã đóng — hãy thử trong giờ giao dịch")
    else:
        print(f"Trade failed: {e.error.mql_error_description} (code {code})")
```

### High level (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ Order #{ticket} opened")
except OrderRejected as e:
    print(f"Order bị từ chối: {e}")      # message bao bọc lỗi server
    print(f"details: {e.details}")     # payload (symbol, lots, …)
except MT4Error as e:
    print(f"SDK error: {e}")
```

---

## Thử lại các lỗi tạm thời

Một số code là **tạm thời** và có thể thử lại an toàn (tốt nhất nên chờ backoff ngắn):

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
    raise RuntimeError(f"Failed after {max_retries} attempts")
```

Các lỗi **không thể khắc phục bằng retry** (không thử lại): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). Hãy sửa request hoặc điều kiện giao dịch.

---

## Thực hành tốt

### ✅ DO

1. **Bọc các call giao dịch trong `try/except`** — đó là cách MT4 báo lỗi.
2. **Kiểm tra `e.error.mql_error_int_code`** để phân nhánh theo nguyên nhân chính xác.
3. **Dùng enum `MqlErrorCode`** thay cho các magic number (`ERR_NOT_ENOUGH_MONEY`, không dùng `134`).
4. **Chỉ retry các code tạm thời** với backoff ngắn.

### ❌ DON'T

1. **Không poll `returned_code`** — MT4 không có field này; ticket trả về đã có nghĩa là thành công.
2. **Không retry lỗi không thể khắc phục** (không đủ tiền, stop không hợp lệ, thị trường đóng).
3. **Không nuốt exception một cách im lặng** — hãy log `e.error.mql_error_description`.

---

## Bảng tra cứu nhanh

| Nhóm | Code | Hành động |
|----------|-------|--------|
| **Thành công** | 0 (`ERR_NO_ERROR`) + ticket trả về | Tiếp tục |
| **Tạm thời** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | Retry sau một khoảng trễ |
| **Request không hợp lệ** | 3, 129, 130, 131 | Sửa tham số |
| **Hạn chế** | 132, 133, 140, 149, 150 | Kiểm tra điều kiện giao dịch |
| **Giới hạn** | 134, 148 | Giảm volume / đóng order |
| **Tài khoản / quyền** | 7, 64, 65 | Kiểm tra tài khoản và quyền |

---

## Xem thêm

- [ENUMS Usage Reference](ENUMS_USAGE_REFERENCE.md) - all protobuf enums
- [Tham khảo API MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API low-level
- [Hướng dẫn User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) - các pattern error-handling trong thực tế
