# 주문 전송

> 시장가 주문 또는 예약 주문을 전송합니다. 저수준 거래 진입 메서드입니다.

**API 정보:**

* **저수준 API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **페이로드:** `OrderSendData`

## 💬 핵심만 보기

* **무엇인가요?** 선택적으로 SL/TP, 설명, 매직 번호를 지정해 시장가 주문을 열거나 예약 주문을 설정합니다.
* **왜 필요한가요?** 저수준에서 주문의 모든 필드를 직접 제어할 수 있습니다.
* **언제 쓰나요?** 세부 항목을 직접 제어해야 할 때 사용합니다. 핍 기준 SL/TP, 정규화, 위험 기준 규모 계산에는 이 메서드를 감싼 MT4Sugar (`buy_market`, `buy_limit`, …)를 사용하는 편이 좋습니다.

---

## 🎯 용도

* 시장가 주문 (BUY / SELL)
* 예약 주문 (LIMIT / STOP)
* SL / TP, 설명, 매직 번호 지정
* 슬리피지 및 예약 주문 만료 시각 설정

---

## 메서드 시그니처

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**페이로드 메시지:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbol` | `str` | 심볼 이름입니다. |
| `operation_type` | `OrderSendOperationType` | 매수 / 매도, 시장가 또는 예약 주문 (enum 참고)입니다. |
| `volume` | `float` | 랏 단위 거래량입니다. |
| `price` | float, 선택 사항 | 진입 가격입니다. **예약 주문에는 필수**이며 시장가 주문에서는 생략할 수 있습니다. |
| `slippage` | int, 선택 사항 | 최대 허용 슬리피지 (포인트 단위, 시장가 주문)입니다. |
| `stoploss` | float, 선택 사항 | 손절 가격입니다 (미설정 시 0 또는 생략). |
| `takeprofit` | float, 선택 사항 | 이익 실현 가격입니다 (미설정 시 0 또는 생략). |
| `comment` | str, 선택 사항 | 주문에 붙일 설명입니다. |
| `magic_number` | int, 선택 사항 | 주문을 식별하기 위한 EA / 매직 번호입니다. |
| `expiration` | datetime, 선택 사항 | 예약 주문의 만료 시각입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OrderSendData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `ticket` | `int` | 새 주문의 ticket |
| `volume` | `float` | 체결 / 설정된 거래량 |
| `price` | `float` | 체결 가격 (시장가) 또는 예약 가격 |
| `open_time` / `open_time_utc` | `datetime` | 개설 / 설정 시각 (서버 시간 / UTC) |

> 실패하면 `ApiExceptionMT4`가 발생합니다. `e.error.mql_error_int_code` / `e.error.mql_error_description`를 확인하세요 ([반환 코드 참조](../../All_Guides/RETURN_CODES_REFERENCE.md) 참고).

---

## 🧱 관련 enum (proto 정의)

### `OrderSendOperationType` — 입력 `operation_type`

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | 시장가 매수 |
| `OC_OP_SELL` | 1 | 시장가 매도 |
| `OC_OP_BUYLIMIT` | 2 | 매수 LIMIT (현재 가격 아래의 예약 주문) |
| `OC_OP_SELLLIMIT` | 3 | 매도 LIMIT (현재 가격 위의 예약 주문) |
| `OC_OP_BUYSTOP` | 4 | 매수 STOP (현재 가격 위의 예약 주문) |
| `OC_OP_SELLSTOP` | 5 | 매도 STOP (현재 가격 아래의 예약 주문) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`를 통해 접근합니다.

---

## 🧩 참고 사항과 팁

* **시장가와 예약 주문의 차이.** `OC_OP_BUY` / `OC_OP_SELL`은 즉시 체결되므로 `price`를 생략할 수 있습니다. `*LIMIT` / `*STOP` 유형은 예약 주문이며 `price`가 **필수**입니다.
* **SL/TP는 절대 가격입니다.** `stoploss` / `takeprofit`은 핍 단위 거리가 아니라 가격입니다. 심볼의 `TradeStopsLevel` ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))을 지키지 않으면 `ERR_INVALID_STOPS` (130)가 발생합니다.
* **먼저 정규화하세요.** `volume`은 `VolumeStep`에, 가격은 `Digits`에 맞춰 반올림합니다. MT4Sugar는 이를 자동으로 처리합니다.
* **`magic_number`로 표시하세요.** 나중에 [opened_orders](../2. Orders_History/opened_orders.md)에서 내 주문을 식별할 수 있습니다.
* **성공하면 ticket을 반환합니다.** MT5와 달리 숫자 `returned_code`는 없으며 오류는 예외로 발생합니다.

---

## 🔗 사용 예제

> ⚠️ 아래 예제는 연결된 데모 계정에 **실제 주문을 전송합니다**. 0.01랏을 사용하고 작업 후 주문을 정리하세요.

### 1) 시장가 BUY 주문 열기

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"주문 #{res.ticket}을(를) {res.volume}랏, 가격 {res.price:.5f}에 열었습니다")
    return res.ticket
```

### 2) SL/TP, 주문 설명과 매직 번호를 지정해 시장가 SELL 주문

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 숏 포지션 진입가보다 20핍 위
    tp = round(q.bid - 0.0030, 5)   # 30핍 아래
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="데모 매도", magic_number=777,
    )
    print(f"주문 #{res.ticket}을(를) 열었습니다. SL={sl}, TP={tp}")
    return res.ticket
```

### 3) 현재 가격 아래에 BUY LIMIT 설정

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 현재 Ask보다 30핍 아래
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT #{res.ticket}을(를) {price}에 설정했습니다")
    return res.ticket
```

### 4) error-handling을 포함한 안전한 주문 전송

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("잔액이 부족합니다")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP가 가격에 너무 가깝습니다")
        else:
            print(f"주문 거부: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ 주의할 점

* **예약 주문에는 `price`가 필요합니다.** `*LIMIT` / `*STOP` 주문에서 생략하면 실패합니다.
* **SL/TP는 가격입니다.** `TradeStopsLevel`을 지켜야 하며 너무 가까우면 `ERR_INVALID_STOPS` (130)가 발생합니다.
* **`volume` / `price`를 정규화하지 않은 경우.** 브로커의 거래량 증분 / 가격 소수 자릿수 규칙을 벗어난 값은 거부됩니다 (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **주문 거부는 반환 코드가 아니라 예외로 발생합니다.** 거래 호출은 항상 `try/except ApiExceptionMT4`로 감싸세요.
* **데모 주문을 정리하세요.** 열어 둔 주문은 [order_close_delete](order_close_delete.md)로 청산하세요.

---

## 🧪 테스트 제안

* **정상 경로 (데모 계정).** 0.01 시장가 BUY가 양수 `ticket`을 반환하고 해당 ticket이 [opened_orders](../2. Orders_History/opened_orders.md)에 나타나는지 확인합니다.
* **왕복 확인.** 주문을 연 뒤 [order_close_delete](order_close_delete.md)로 ticket을 청산하고 `opened_orders`에서 사라지는지 확인합니다.
* **실패 경로.** 지나치게 큰 volume을 전송해 적절한 `mql_error_int_code`를 포함한 `ApiExceptionMT4`가 발생하는지 확인합니다.

---

## 📚 관련 문서

* [주문 수정](order_modify.md)
* [주문 청산 / 삭제](order_close_delete.md)
* [주문 상호 청산](order_close_by.md)
* [미결 주문](../2. Orders_History/opened_orders.md)

* **돌아가기:** [거래 작업 — 개요](Trading_Operations.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
