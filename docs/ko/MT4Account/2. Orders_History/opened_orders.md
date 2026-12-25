# 미결 주문

> 현재 열린 모든 주문(시장가 **및** 예약 주문)의 상세 정보를 원하는 정렬 순서로 가져옵니다.

**API 정보:**

* **저수준 API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **페이로드:** `OpenedOrdersData`

## 💬 핵심만 보기

* **무엇인가요?** 계좌의 모든 미결 주문 목록입니다. 시장가 주문과 예약 주문별로 가격, SL/TP, 손익, 매직 넘버, 시각 정보를 함께 제공합니다.
* **왜 필요한가요?** 현재 포지션을 확인하고 관리하거나 청산할 때 필요합니다.
* **언제 쓰나요?** 주문 상세 정보가 필요할 때 사용합니다. 티켓 번호만 필요하다면 더 가벼운 [opened_orders_tickets](opened_orders_tickets.md)를 사용하세요.

---

## 🎯 용도

* 한 번의 호출로 시장가 주문과 예약 주문 모두 조회
* 주문별 상세 정보(가격, SL/TP, 손익, swap, 매직 넘버)
* 정렬 기준 선택
* 코드에서 심볼 / 매직 넘버 / 방향 기준으로 필터링

---

## 메서드 시그니처

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**페이로드 메시지:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | 정렬 기준입니다. 기본값은 `SORT_BY_OPEN_TIME_ASC`입니다. |
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo` 목록:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `ticket` | `int` | 주문 티켓 |
| `symbol` | `str` | 심볼 |
| `order_type` | `OpenedOrderType` (`int`) | 주문 유형 (`OO_OP_*`) |
| `lots` | `float` | 거래량 |
| `open_price` | `float` | 진입 가격 / 예약 가격 |
| `stop_loss` / `take_profit` | `float` | SL / TP 가격 (설정되지 않았으면 0) |
| `profit` | `float` | 현재 미실현 손익 |
| `swap` / `commision` | `float` | swap / 수수료(실제 protobuf 필드명은 `commision`) |
| `magic_number` | `int` | Expert Advisor / 매직 넘버 ID |
| `comment` | `str` | 주문 메모 |
| `open_time` / `_utc` | `datetime` | 진입 시각 (서버 시간 / UTC) |
| `expiration_time` / `_utc` | `datetime` | 예약 주문 만료 시각 |

---

## 🧱 관련 enum (proto 정의)

### `EnumOpenedOrderSortType` — 입력 `sort_mode`

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | 진입 시각 오름차순 |
| `SORT_BY_OPEN_TIME_DESC` | 1 | 진입 시각 내림차순 |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | 티켓 ID 오름차순 |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | 티켓 ID 내림차순 |

### `OpenedOrderType` — `order_type` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | 시장가 매수 |
| `OO_OP_SELL` | 1 | 시장가 매도 |
| `OO_OP_BUYLIMIT` | 2 | 매수 지정가 (예약 주문) |
| `OO_OP_SELLLIMIT` | 3 | 매도 지정가 (예약 주문) |
| `OO_OP_BUYSTOP` | 4 | 매수 stop (예약 주문) |
| `OO_OP_SELLSTOP` | 5 | 매도 stop (예약 주문) |
| `OO_OP_BALANCE` | 6 | 잔액 내역 (거래 불가) |
| `OO_OP_CREDIT` | 7 | 크레딧 내역 (거래 불가) |

> Python에서는 `account_helper_pb2.OpenedOrderType.OO_OP_BUY`처럼 값에 접근합니다.

---

## 🧩 참고 사항과 팁

* **시장가 주문과 예약 주문이 한 목록에 있습니다.** `order_type`으로 구분할 수 있습니다. `OO_OP_BUY` / `OO_OP_SELL`은 체결된 시장가 주문이고 `*LIMIT` / `*STOP` 항목은 대기 중인 예약 주문입니다.
* **매수와 매도 방향.** 매수 유형은 `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`이고 홀수 값(1, 3, 5)은 매도 유형입니다.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`**는 거래 주문이 아니라 잔액 또는 크레딧 내역입니다. 순노출 규모를 계산할 때 제외하세요.
* **`profit`은 미실현 손익입니다.** `swap`과 `commision`은 포함되지 않으므로 실제 순손익을 계산할 때 합산하세요.
* **protobuf 필드명 철자:** 수수료 필드의 실제 이름은 `commision`입니다. 철자가 잘못된 것처럼 보여도 그대로 사용하세요.
* **가벼운 대안:** [opened_orders_tickets](opened_orders_tickets.md)는 빠른 반복 조회에 필요한 티켓 번호만 반환합니다.

---

## 🔗 사용 예제

### 1) 미결 주문 표

현재 열린 주문을 알아보기 쉬운 표로 출력합니다.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'티켓':>10} {'심볼':<8} {'유형':<10} {'랏':>6} {'가격':>10} {'손익':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"미실현 손익 합계: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) 내 봇의 주문만 조회

`magic_number`로 필터링해 특정 전략이 연 주문만 추립니다.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"매직 넘버 {magic}: 주문 {len(mine)}개, 순손익 {floating:+.2f}")
    return mine
```

### 3) 심볼별 순 포지션 규모

심볼별 거래량에 매수·매도 방향을 반영해 실제 순노출 규모를 계산합니다(시장가 주문만 해당).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "매수" if lots > 0 else "매도" if lots < 0 else "없음"
        print(f"{sym:<8} {lots:+.2f}랏 ({side})")
    return dict(net)
```

---

## ⚠️ 주의할 점

* **예약 주문은 아직 손익이 없습니다.** `*LIMIT` / `*STOP` 주문은 체결 전이므로 `profit`은 0입니다. 순노출 규모를 계산할 때 포함하지 마세요.
* **잔액 / 크레딧 항목은 제외하세요.** `OO_OP_BALANCE` / `OO_OP_CREDIT`는 반환 목록에 포함될 수 있지만 거래가 아니므로 거래량과 순노출 규모를 계산할 때 제외해야 합니다.
* **SL/TP가 0이면 미설정 상태입니다.** 가격이 0이라는 뜻이 아닙니다.
* **스냅샷 데이터입니다.** 목록은 호출 시점의 상태를 보여 줍니다. 실시간 변경을 감지하려면 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)를 사용하세요.

---

## 🧪 테스트 제안

* **미결 주문이 없는 계정.** `order_infos`가 비어 있어도 표에서 합계 0을 오류 없이 출력하는지 확인합니다.
* **시장가 주문을 연 경우.** 새 티켓이 나타나고 `order_type == OO_OP_BUY` 또는 `OO_OP_SELL`이며 `open_price`가 적절한 값인지 확인합니다.
* **매직 넘버 필터.** 서로 다른 매직 넘버를 사용해 주문 두 개를 연 뒤 `my_orders()`가 조건에 맞는 주문만 반환하는지 확인합니다.

---

## 📚 관련 문서

* [미결 주문 티켓 목록](opened_orders_tickets.md)
* [주문 이력](orders_history.md)
* [주문 전송](../4. Trading_Operations/order_send.md)

* **돌아가기:** [주문 및 이력 — 개요](Orders_History.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
