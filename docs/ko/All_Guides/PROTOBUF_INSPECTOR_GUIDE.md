# Protobuf Inspector - 대화형 타입 탐색 도구

> **MT4 gRPC API의 protobuf 타입, 필드, enum, 데이터 구조를 탐색하는 개발자용 대화형 도구**

---

## 🏛️ 이 도구의 기능

Protobuf Inspector는 MT4 gRPC API의 구조를 살펴볼 수 있는 **대화형 명령줄 도구**입니다.

- 타입, 필드, enum을 대화형으로 검색
- protobuf 메시지 구조 확인
- 특정 필드를 포함하는 타입 검색
- 데이터 유형(double, string, enum 등)으로 필드 검색
- enum에 포함된 모든 값 확인
- 특정 enum이 사용되는 위치 검색
- 필터를 적용해 타입 탐색
- JSON 내보내기 - 문서 작성을 위해 타입 구조 저장
- 통계 - 필드 유형, enum 개수 등 상세 지표 확인

이 도구는 **오프라인으로 작동**합니다. 생성된 `MetaRpcMT4` protobuf descriptor를 읽으므로 MT4에 연결할 필요가 없습니다.

---

## 🏁 시작하기

### Inspector 실행

```bash
cd examples
python main.py inspect
```

대화형 프롬프트가 표시됩니다:

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 사용 가능한 명령

| 명령 | 설명 | 예시 |
|---------|-------------|---------|
| `list` 또는 `ls` | 사용 가능한 모든 protobuf 타입 표시 | `list` |
| `list --request` | Request 타입만 표시 | `list --request` |
| `list --reply` | Reply 타입만 표시 | `list --reply` |
| `<TypeName>` | 지정한 타입 구조 확인 | `OpenedOrderInfo` |
| `search <text>` 또는 `find <text>` | 입력한 문자열이 포함된 타입 검색 | `search Order` |
| `field <name>` | 특정 필드를 가진 모든 타입 검색 | `field ticket` |
| `findtype <type>` | 지정한 유형의 모든 필드 검색 | `findtype double` |
| `enum <name>` | enum의 모든 값 표시 | `enum OrderSendOperationType` |
| `whereenum <name>` | enum이 사용되는 위치를 찾습니다 | `whereenum OpenedOrderType` |
| `export <TypeName>` | 타입 구조를 JSON으로 내보내기 | `export OrderSendData` |
| `stats` | 상세 통계 표시 | `stats` |
| `help` 또는 `?` | 도움말 표시 | `help` |
| `exit` / `quit` / `q` | Inspector 종료 | `exit` |

---

## 활용 예제

### 예제 1: 타입의 필드 확인

**명령:**
```
> OpenedOrderInfo
```

**출력:**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### 예제 2: ticket 필드를 가진 타입 검색

**명령:**
```
> field ticket
```

**출력:**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### 예제 3: 주문 작업 enum 값 확인

MT4에는 용도에 따라 서로 다른 주문 작업 enum이 있습니다. 주문을
**전송**할 때 사용하는 enum:

**명령:**
```
> enum OrderSendOperationType
```

**출력:**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

**열린 주문 및 내역 주문**에 반환되는 enum:

**명령:**
```
> enum OpenedOrderType
```

**출력:**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**참고:** 스트리밍 이벤트에서는 `SUB_ORDER_OPERATION_TYPE`(`SUB_OP_*`)도 사용됩니다. 자세한 내용은
[ENUM 사용 현황](ENUMS_USAGE_REFERENCE.md)을 참고하세요.

---

### 예제 4: Order와 관련된 타입 검색

**명령:**
```
> search Order
```

**출력:**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### 예제 5: 사용 가능한 모든 타입 표시

**명령:**
```
> list
```

**출력(분류별):**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### 예제 6: enum이 사용되는 위치 검색

**명령:**
```
> whereenum OpenedOrderType
```

**출력:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### 예제 7: 타입을 JSON으로 내보내기

**명령:**
```
> export OrderSendData
```

**출력:**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### 예제 8: 통계 표시

**명령:**
```
> stats
```

**출력:**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ 탐색 범위

Inspector를 실행하면 다음 항목을 확인합니다:

- **메시지 타입:** 193개(MetaRpcMT4 gRPC 메시지 전체)
- **Enum:** 18개(값 총 99개)
- **필드:** 모든 타입에 걸쳐 816개
- **필드 유형:** 서로 다른 protobuf 타입 108개

---

## 자주 사용하는 Enum

| Enum 이름 | 설명 | 값 개수 |
|-----------|-------------|--------|
| `OrderSendOperationType` | `order_send`에서 사용하는 주문 작업 유형 (`OC_OP_*`) | 6 |
| `OpenedOrderType` | 열린 주문과 이력에 기록되는 주문 유형(OO_OP_*, BALANCE/CREDIT 포함) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | 스트리밍 이벤트의 작업 유형(SUB_OP_*) | 6 |
| `OrderCloseDeleteMode` | 시장가 주문 청산 또는 예약 주문 삭제 모드(OCD_*) | 2 |
| `EnumOpenedOrderSortType` | `opened_orders` 정렬 방식 | 4 |
| `EnumOrderHistorySortType` | `orders_history` 정렬 방식 | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | `quote_history`의 시간 단위 | 9 |
| `EnumAccountTradeMode` | 계좌 유형: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | 증거금 계산 방식 | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 심볼 거래 허용 여부(`symbol_params_many`에서 제공) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 스트리밍 이벤트 그룹(OrderProfit / OrderUpdate) | 2 |

각 enum을 사용하는 메서드는 [ENUM 사용 현황](ENUMS_USAGE_REFERENCE.md)에서 확인하세요.

---

## 기능

| 기능 | 설명 |
|---------|-------------|
| **대소문자를 구분하지 않는 검색** | `search Order` = `search order` |
| **필드명 부분 일치 검색** | `field profit`으로 `profit`, `take_profit`을 찾습니다 |
| **타입 분류** | `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` 태그 표시 |
| **분류 필터** | `list --request`, `list --reply` |
| **필드 유형 검색** | `findtype double`로 모든 double 필드 검색 |
| **Enum 사용 위치 추적** | `whereenum <name>`으로 enum 사용 위치 확인 |
| **JSON 내보내기** | `export <TypeName>`으로 구조화된 JSON 출력 |
| **상세 통계** | `stats`로 상세 지표 표시 |
| **Protobuf 필드 번호** | 각 필드의 `#N` 번호 표시 |
| **오류 안내** | 타입을 찾지 못하면 대안을 제안 |

---

## 구현 방식

Protobuf Inspector는 Python 리플렉션을 사용해 다음 작업을 수행합니다:

1. 시작할 때 모든 protobuf 타입을 등록합니다
2. 메모리 내 인덱스를 생성합니다(필드 이름 → 타입, 필드 유형 → 필드, enum → 사용 위치)
3. 즉시 검색 및 조회를 제공합니다
4. 모든 메타데이터를 포함해 JSON으로 내보냅니다

**소스 파일:** `examples/0_common/16_protobuf_inspector.py`

**검색 대상 모듈:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (스트리밍 이벤트)
- `mt4_term_api_connection_pb2` (연결 관리)

---

## 기술 참고 사항

- **MT4 연결 불필요** — 오프라인으로 타입 정의를 확인합니다.
- **즉시 검색** — 빠른 조회를 위해 메모리 내 인덱스를 사용합니다.
- **개발용** — 실제 운영 환경에서 사용할 도구가 아닙니다.
- **Python 리플렉션** — protobuf `DESCRIPTOR` API로 구조를 분석합니다.
- **JSON 내보내기** — 외부 문서 도구와 함께 사용할 수 있습니다.

---

## 이 도구를 사용할 상황

**다음과 같은 경우 Inspector를 사용하세요:**

- MT4 gRPC API 구조를 익힐 때
- 필드를 찾을 수 없다는 오류를 분석할 때
- 사용 가능한 protobuf 타입을 살펴볼 때
- enum 값을 확인할 때
- API 호출에 맞는 요청과 응답에 해당하는 타입을 찾을 때
- 코드를 작성하기 전에 메시지 구조를 파악할 때

**다음 용도로는 사용하지 마세요:**

- 실행 중인 데이터 확인(대신 디버거 사용)
- 운영 코드에 포함하는 것(개발용 도구입니다)
- API 연결 테스트(대신 모의 환경을 사용하세요)

---

## 빠른 시작 순서

```bash
# 1. Inspector 실행
cd examples
python main.py inspect

# 2. 사용 가능한 항목 확인
> list

# 3. 필요한 내용 검색
> search Order

# 4. 타입 구조 확인
> OpenedOrderInfo

# 5. enum 값 확인
> enum OrderSendOperationType

# 6. 특정 필드를 포함하는 타입 검색
> field ticket

# 7. 유형별 필드 검색
> findtype double

# 8. enum 사용 위치 확인
> whereenum OpenedOrderType

# 9. 상세 통계 확인
> stats

# 10. JSON으로 내보내기
> export OrderSendData
```

---

## 문제 해결

**질문: 타입을 찾을 수 없음**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**답변:** MT5에서 사용하는 타입 이름이라 MT4에는 없을 수 있습니다. 이름의 일부로
검색해 MT4에 해당하는 타입이 있는지 확인하세요(예: `search Order`).

---

**질문: `*Request`, `*Reply`, `*Data`, `*Info` 타입은 어떻게 다른가요?**

- `*Request` — API 메서드에 전달하는 입력 데이터
- `*Reply` — `data` 또는 `error`를 담는 전체 응답
- `*Data` — 응답에 포함된 데이터(예: `OrderSendData`, `AccountSummaryData`)
- `*Info` — 데이터에 포함된 구조화된 레코드(예: `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**질문: 어떤 필드가 double이고 어떤 필드가 int32인가요?**

```
> findtype double    # 가격, 거래량, 손익
> findtype int32     # ticket, magic number, index
> findtype string    # 심볼, comment
```

---

## 요약

Protobuf Inspector는 MT4 gRPC API를 탐색할 때 유용한 도구입니다. 다음 작업에 활용할 수 있습니다:

1. 사용 가능한 타입과 구조 **탐색**
2. 메시지 필드 이름과 유형 **확인**
3. 필드 이름과 유형 관련 문제 **디버깅**
4. enum 값과 사용 위치 **확인**
5. 팀에서 참고할 JSON 문서 **내보내기**

**기억하세요:** 명령 도움말이 필요하면 언제든 `help`를 입력하세요.

---

## 다음 단계

- `python main.py inspect`를 실행해 살펴보세요.
- API 문서는 [MT4Account API 참조](../MT4Account/MT4Account.Master.Overview.md)를 확인하세요.
- enum과 메서드의 대응 관계는 [ENUM 사용 현황](ENUMS_USAGE_REFERENCE.md)을 참고하세요.
- 코드 예제는 [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md)를 참고하세요.
