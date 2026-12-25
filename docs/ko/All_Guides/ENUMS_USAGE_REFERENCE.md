# ENUM 사용 현황 — MT4Account (Python)

> MT4Account의 모든 저수준 메서드에서 ENUM을 사용하는지 정리한 표입니다.
> 아래의 메서드, enum 이름, 값의 개수는 모두
> `MetaRpcMT4`의 protobuf 정의를 기준으로 합니다.

---

## ✅ 요약 통계

| 메서드 그룹 | ENUM 사용 | 전체 | 비율 |
|--------------|------------|-------|------|
| **계좌 정보** | 1 | 1 | 100% |
| **주문 및 내역** | 2 | 3 | 67% |
| **심볼 및 시세** | 2 | 6 | 33% |
| **거래 작업** | 2 | 4 | 50% |
| **스트리밍 메서드** | 2 | 4 | 50% |
| **합계** | **9** | **18** | **50%** |

> MT4에는 주문 목록이 하나만 있으며, MT5처럼 포지션과 거래 내역이 분리되지 않습니다.
> Depth-of-Market, `order_check`, `order_calc_*` 메서드도 없습니다. 이 기능은 MT5 전용입니다.

---

## 👤 1. 계좌 정보 (메서드 1개)

### 1/1개 메서드에서 ENUM 사용 (100%)

| 메서드 | ENUM 수 | 설명 | 입력 ENUM | 출력 ENUM |
|--------|---------|------|-----------|-----------|
| **account_summary** | **[입력: 0, 출력: 2]**<br>총 ENUM 2개 | 한 번의 호출로 계좌 정보를 모두 가져옵니다(권장) | - | `EnumAccountTradeMode` (값 3개) - 계좌 유형: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (값 3개) - 증거금 계산 방식 |

---

## 📋 2. 주문 및 내역 (메서드 3개)

### 2/3개 메서드에서 ENUM 사용 (67%)

| 메서드 | ENUM 수 | 설명 | 입력 ENUM | 출력 ENUM |
|--------|---------|------|-----------|-----------|
| **opened_orders** | **[입력: 1, 출력: 1]**<br>총 ENUM 2개 | 현재 열려 있는 모든 주문(시장가 및 예약 주문)을 가져옵니다 | `EnumOpenedOrderSortType` (값 4개) - 정렬 방식 | `OpenedOrderType` (값 8개) - 주문 유형: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 티켓 번호만 가져옵니다(간단한 조회) | - | - |
| **orders_history** | **[입력: 1, 출력: 1]**<br>총 ENUM 2개 | 페이지 단위로 과거의 청산된 주문을 가져옵니다 | `EnumOrderHistorySortType` (값 6개) - 정렬 방식 | `OpenedOrderType` (값 8개) - 주문 유형 |

---

## 📊 3. 심볼 및 시세 (메서드 6개)

### 2/6개 메서드에서 ENUM 사용 (33%)

| 메서드 | ENUM 수 | 설명 | 입력 ENUM | 출력 ENUM |
|--------|---------|------|-----------|-----------|
| **symbols** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 계좌에서 사용할 수 있는 모든 심볼을 나열합니다 | - | - |
| **quote** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 심볼 하나의 시세(Bid/Ask)를 가져옵니다 | - | - |
| **quote_many** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 여러 심볼의 시세를 한 번에 가져옵니다 | - | - |
| **quote_history** | **[입력: 1, 출력: 0]**<br>총 ENUM 1개 (값 9개) | 심볼의 OHLC 캔들 이력을 가져옵니다 | `ENUM_QUOTE_HISTORY_TIMEFRAME` (값 9개) - 시간 단위: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[입력: 0, 출력: 3]**<br>총 ENUM 3개 | 여러 심볼의 상세 매개변수를 가져옵니다 | - | **SymbolParamsManyInfo의 ENUM 3개:**<br>`SP_ENUM_TRADE_CALC_MODE` (값 3개) - 증거금 계산 방식<br>`SP_ENUM_SYMBOL_TRADE_MODE` (값 5개) - 거래 허용 상태<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (값 4개) - 체결 방식 |
| **tick_value_with_size** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 심볼별 틱 가치, 틱 크기, 계약 크기를 가져옵니다 | - | - |

---

## 💰 4. 거래 작업 (메서드 4개)

### 2/4개 메서드에서 ENUM 사용 (50%)

| 메서드 | ENUM 수 | 설명 | 입력 ENUM | 출력 ENUM |
|--------|---------|------|-----------|-----------|
| **order_send** | **[입력: 1, 출력: 0]**<br>총 ENUM 1개 (값 6개) | 시장가 또는 예약 주문을 전송합니다 | `OrderSendOperationType` (값 6개) - 주문 유형: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 기존 주문의 SL/TP/가격을 변경합니다 | - | - |
| **order_close_delete** | **[입력: 0, 출력: 1]**<br>총 ENUM 1개 (값 2개) | 시장가 주문을 청산하거나 예약 주문을 삭제합니다 | - | `OrderCloseDeleteMode` (값 2개): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | 반대 주문으로 기존 주문을 청산합니다 | - | - |

---

## 📡 5. 스트리밍 메서드 (메서드 4개)

### 2/4개 메서드에서 ENUM 사용 (50%)

| 메서드 | ENUM 수 | 설명 | 입력 ENUM | 출력 ENUM |
|--------|---------|------|-----------|-----------|
| **on_symbol_tick** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | tick 데이터(Bid/Ask 업데이트)를 스트리밍합니다 | - | - |
| **on_trade** | **[입력: 0, 출력: 2]**<br>총 ENUM 2개 | 거래 이벤트(새 주문 및 변경된 주문)를 스트리밍합니다 | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (값 2개) - 이벤트 그룹: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (값 6개) - 이벤트 데이터에 포함된 주문 유형 |
| **on_opened_orders_tickets** | **[입력: 0, 출력: 0]**<br>총 ENUM 0개 | ticket 목록의 변경을 스트리밍합니다 | - | - |
| **on_opened_orders_profit** | **[입력: 0, 출력: 2]**<br>총 ENUM 2개 | 열린 주문의 손익(P&L) 업데이트를 스트리밍합니다 | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (값 2개) - 이벤트 그룹<br>`SUB_ORDER_OPERATION_TYPE` (값 6개) - 이벤트 데이터에 포함된 주문 유형 |

---

## 🗂 전체 ENUM 한눈에 보기

| ENUM | 값 개수 | 모듈 | 사용 메서드 |
|------|--------|------|------------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (출력) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (출력) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (입력) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (입력) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (출력) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (출력) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (출력) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (출력) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (입력) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (출력) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (입력) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (출력) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (출력) |

---

## 중요 참고사항

### Python에서 ENUM 사용하기

Python에서는 `mt4_term_api_*` protobuf 모듈을 통해 ENUM에 접근합니다.

**올바른 예:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM 값 사용
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**잘못된 예:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### 예외 사항

**1. 주문 작업에 사용되는 enum은 세 종류입니다.**
`OrderSendOperationType` (`OC_OP_*`, 주문 전송에 사용), `OpenedOrderType`
(`OO_OP_*`, 열린 주문이나 이력에 기록되는 유형), `SUB_ORDER_OPERATION_TYPE`
(`SUB_OP_*`, 스트리밍 이벤트에서 사용)은 같은 여섯 가지 거래 작업을 나타내지만 서로 다른 enum 형식입니다.
서로 다른 enum의 값을 혼용하지 마세요.
`OpenedOrderType`에는 거래 주문이 아닌 `OO_OP_BALANCE`와 `OO_OP_CREDIT`도
포함됩니다. 이 값은 잔액이나 크레딧 내역에 사용됩니다.

**2. 반환 코드는 ENUM이 아닙니다.**
거래 작업의 반환/오류 코드는 열거형이 아니라 일반 정수입니다. 자세한 내용은
[반환 코드 참조](RETURN_CODES_REFERENCE.md)를 확인하세요.

---

## 관련 문서

- [MT4Account — API 참조](../MT4Account/MT4Account.Master.Overview.md)
- [반환 코드 참조](RETURN_CODES_REFERENCE.md)
- [시작하기](GETTING_STARTED.md)
