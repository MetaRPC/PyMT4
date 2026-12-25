# MT4 오류/반환 코드 참조 — Python

## 🛡️ MT4의 오류 보고 방식

MT5는 각 거래 결과에 숫자 `returned_code` / `TRADE_RETCODE_*`를 반환하지만, MT4는
**실패를 Python 예외로 알립니다.** 거래 호출의 결과는 다음 둘 중 하나입니다:

- **성공** — 결과 데이터를 반환합니다(예: `order_send`는 ticket을 반환).
- **실패** — 구조화된 오류 정보를 담은 예외를 발생시킵니다.

> PyMT4에는 `returned_code` 필드도 `TRADE_RETCODE_*` 상수도 **없습니다.**
> 기존 MQL4 오류 코드는 아래의 `MqlErrorCode` enum에 정의되어 있습니다.

### 간단한 예제

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ 주문 열림: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error에는 구조화된 protobuf Error가 들어 있습니다
    print(f"✗ 거래 실패: {e.error.mql_error_description} "
          f"(코드 {e.error.mql_error_int_code})")
```

**핵심:** 예외가 없으면 거래가 성공한 것이고, 예외가 있으면 실패한 *이유*를 알 수 있습니다.


---

## 오류 코드는 어디서 오나요?

오류 코드는 protobuf enum에 정의된 표준 **MQL4 오류 코드**이며,
`package/MetaRpcMT4/mrpc_mt4_error_pb2.py`의 `MqlErrorCode`에 정의되어 있습니다. 거래 서버가 반환하며,
MQL4 EA에서 `GetLastError()`가 반환하는 코드와 같습니다.

---

## API에서 오류가 전달되는 방식

### 저수준 — `MT4Account`

`MT4Account`는 `MetaRpcMT4.mt4_account`에 정의된 두 종류의 예외를 발생시킵니다:

| 예외 | 발생 조건 |
|-----------|------|
| `ConnectExceptionMT4` | `connect_by_server_name` 또는 `connect_by_host_port`를 호출하기 전에 메서드를 호출한 경우 |
| `ApiExceptionMT4` | 서버가 요청에 대해 오류를 반환한 경우 |

`ApiExceptionMT4.error`는 다음 필드를 가진 protobuf `Error` 메시지입니다:

| 필드 | 유형 | 설명 |
|-------|------|---------|
| `type` | `ErrorType` | 상위 수준 오류 분류: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT` 등 |
| `error_code` | `string` | 게이트웨이 오류 코드 (예: `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | 사람이 읽을 수 있는 게이트웨이 메시지 |
| `mql_error_code` | `MqlErrorCode` | MQL4 오류 상수 (예: `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | 숫자 형식의 MQL4 오류 (예: `134`) |
| `mql_error_description` | `string` | MQL4 오류 설명 |
| `stack_trace` | `string` | 서버 측 stack trace(진단 정보) |
| `command_type_name` | `string` | 오류를 발생시킨 RPC |

### 고수준 — `MT4Service` / `MT4Sugar`

Sugar 계층은 백엔드 오류를 다음 도메인 예외로 변환합니다:
`app/Helper/errors.py`:

| 예외 | 발생 조건 |
|-----------|-------------------------|
| `OrderRejected` | `order_send` / `place_order` 실패 |
| `ModifyRejected` | `order_modify` / `order_close_delete` / `order_close_by` 실패 |
| `ConnectivityError` | 재연결, 세션, 핸드셰이크 관련 문제 |
| `RateLimitExceeded` | client 측 rate limit 제한에 걸린 경우 |
| `MT4Error` | 기본 클래스 및 기타 오류 |

각 `MT4Error`에는 선택 사항인 `.code`와 `.details` 속성이 있으며, 메시지에 원래 저수준 오류가 포함됩니다.


---

## MQL4 오류 코드 (`MqlErrorCode`)

### 거래 서버 및 일반 오류 코드

| 코드 | 상수 | 설명 |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | 오류 없음(성공) |
| **1** | `ERR_NO_RESULT` | 오류는 없지만 결과를 알 수 없음 |
| **2** | `ERR_COMMON_ERROR` | 일반 오류 |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | 잘못된 거래 매개변수 |
| **4** | `ERR_SERVER_BUSY` | 거래 서버 사용 중 |
| **5** | `ERR_OLD_VERSION` | 오래된 터미널 버전 |
| **6** | `ERR_NO_CONNECTION` | 거래 서버에 연결되지 않음 |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | 권한 부족 |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | 요청이 너무 잦음 |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | 거래 작업 오류 |
| **64** | `ERR_ACCOUNT_DISABLED` | 계좌 비활성화 |
| **65** | `ERR_INVALID_ACCOUNT` | 잘못된 계좌 |
| **128** | `ERR_TRADE_TIMEOUT` | 거래 시간 초과 |
| **129** | `ERR_INVALID_PRICE` | 잘못된 가격 |
| **130** | `ERR_INVALID_STOPS` | 잘못된 손절/익절 설정(SL/TP가 현재 가격에 너무 가까움) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | 잘못된 거래량 |
| **132** | `ERR_MARKET_CLOSED` | 시장이 닫힘 |
| **133** | `ERR_TRADE_DISABLED` | 거래가 비활성화됨 |
| **134** | `ERR_NOT_ENOUGH_MONEY` | 잔액 부족 |
| **135** | `ERR_PRICE_CHANGED` | 가격이 변경됨 |
| **136** | `ERR_OFF_QUOTES` | 호가 없음 |
| **137** | `ERR_BROKER_BUSY` | 브로커 사용 중 |
| **138** | `ERR_REQUOTE` | 재호가 |
| **139** | `ERR_ORDER_LOCKED` | 주문이 잠김 |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | 롱 포지션만 허용됨 |
| **141** | `ERR_TOO_MANY_REQUESTS` | 요청이 너무 많음 |
| **145** | `ERR_TRADE_MODIFY_DENIED` | 수정 거부(주문 가격이 시장 가격과 너무 가까움) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | 거래 컨텍스트 사용 중 |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | 브로커가 만료 시간 설정을 거부함 |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | 열린 주문 또는 예약 주문이 너무 많음 |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | 헤징 금지 |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | FIFO 규칙에 따라 금지됨 |

> **4000 이상** 코드(`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE` 등)는 MQL4 *실행 시* 오류이며
> API 거래에서는 거의 나타나지 않습니다. enum 전체에는 112개 항목이 있습니다. 전체 목록은
> `mrpc_mt4_error_pb2`에서 `MqlErrorCode`를 조회하세요.

---

## 오류 확인하기

### 저수준 — `MT4Account`

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ 주문 #{result.ticket}이 {result.price:.5f} 가격에 체결되었습니다")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("잔액 부족 — 거래량을 줄이거나 증거금을 추가하세요")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("시장이 닫힘 — 거래 시간에 다시 시도하세요")
    else:
        print(f"거래 실패: {e.error.mql_error_description} (코드 {code})")
```

### 고수준 — `MT4Service` / `MT4Sugar`

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ 주문 #{ticket}을 열었습니다")
except OrderRejected as e:
    print(f"주문 거부: {e}")      # 메시지에 서버 오류가 포함됩니다
    print(f"세부 정보: {e.details}")     # 오류 정보(symbol, lots 등)
except MT4Error as e:
    print(f"SDK 오류: {e}")
```

---

## 일시적 오류 재시도

일부 코드는 **일시적**이므로 잠시 기다린 뒤 재시도해도 됩니다.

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
    err_pb2.MqlErrorCode.ERR_TOO_MANY_REQUESTS,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1초, 2초, …
                continue
            raise
    raise RuntimeError(f"{max_retries}회 재시도했지만 실패했습니다")
```

**영구 오류**는 재시도하지 마세요: `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133). 요청이나 거래 조건을 수정하세요.

---

## 권장 사항

### ✅ 권장

1. 거래 호출을 `try/except`로 감싸세요. MT4는 이 방식으로 실패를 알립니다.
2. 구체적인 실패 원인을 확인하려면 `e.error.mql_error_int_code`를 검사하세요.
3. 매직 넘버(`134`) 대신 `MqlErrorCode` enum의 상수(`ERR_NOT_ENOUGH_MONEY`)를 사용하세요.
4. 일시적 오류만 잠시 기다린 뒤 재시도하세요.

### ❌ 피해야 할 점

1. `returned_code`를 확인하려 하지 마세요. MT4에는 이 값이 없으며 ticket이 반환되면 거래는 성공한 것입니다.
2. 잔액 부족, 잘못된 stop 설정, 시장 닫힘 같은 영구 오류는 재시도하지 마세요.
3. 예외를 조용히 무시하지 말고 `e.error.mql_error_description`을 기록하세요.

---

## 빠른 참고 표

| 분류 | 코드 | 조치 |
|----------|-------|--------|
| **성공** | 0 (`ERR_NO_ERROR`) 및 ticket 반환 | 계속 진행 |
| **일시적 오류** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | 잠시 기다린 뒤 재시도 |
| **잘못된 요청** | 3, 129, 130, 131 | 매개변수 수정 |
| **제한** | 132, 133, 140, 149, 150 | 거래 조건 확인 |
| **한도** | 134, 148 | 거래량 축소 또는 주문 청산 |
| **계좌 / 권한** | 7, 64, 65 | 계좌와 권한 확인 |

---

## 관련 문서

- [ENUM 사용 현황](ENUMS_USAGE_REFERENCE.md) - protobuf enum 전체 목록
- [MT4Account API 참조](../MT4Account/MT4Account.Master.Overview.md) - 저수준 API 참고
- [사용자 코드 샌드박스 안내](USERCODE_SANDBOX_GUIDE.md) - 실제 오류 처리 패턴 안내
