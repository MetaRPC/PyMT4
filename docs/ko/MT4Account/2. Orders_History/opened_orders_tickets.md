# 미결 주문 티켓 목록

> 현재 미결 주문의 티켓 번호만 가져옵니다. 열려 있는 주문이 있는지 가볍게 확인할 때 사용합니다.

**API 정보:**

* **저수준 API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **페이로드:** `OpenedOrdersTicketsData`

## 💬 핵심만 보기

* **무엇인가요?** 미결 주문의 티켓 번호만 담은 목록입니다. 가격이나 손익 없이 ID만 반환합니다.
* **왜 필요한가요?** 주문이 열려 있는지 또는 상태가 바뀌었는지 자주 확인할 때 반환 데이터를 최소화할 수 있습니다.
* **언제 쓰나요?** 반복 조회에 사용합니다. 상세 정보가 필요하면 [opened_orders](opened_orders.md)를 호출하세요.

---

## 🎯 용도

* 티켓 번호만 반환해 데이터 최소화
* 짧은 간격으로 반복 호출해도 부담이 적음
* 상태가 바뀐 경우에만 [opened_orders](opened_orders.md)를 호출해 상세 정보 조회

---

## 메서드 시그니처

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**페이로드 메시지:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // 미결 주문 티켓 번호(시장가 + 예약 주문)
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `deadline` | datetime, 선택 사항 | gRPC 호출의 절대 UTC 마감 시각입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 이 이벤트를 설정하면 요청을 취소합니다. |

---

## ⬆️ 반환값 — `OpenedOrdersTicketsData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `tickets` | `list[int]` | 모든 미결 주문(시장가 + 예약 주문)의 티켓 번호 |

---

## 🧩 참고 사항과 팁

* **하나의 목록으로 반환합니다.** 포지션과 예약 주문을 구분하는 스트리밍 메서드인 [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md)와 달리, 여기서는 둘 다 포함한 `tickets` 목록 하나를 반환합니다.
* **set 연산을 활용하세요.** `set`으로 변환해 이전 조회 결과와 비교하면 새로 열리거나 종료된 주문을 찾을 수 있습니다.
* **상태가 바뀔 때만 상세 정보를 가져오세요.** 이 메서드로 반복 조회하다가 set이 달라지면 [opened_orders](opened_orders.md)를 한 번 호출하면 됩니다. 매번 전체 정보를 가져오는 것보다 효율적입니다.

---

## 🔗 사용 예제

### 1) 미결 주문이 있는지 확인

계정에 주문이 열려 있는지 한 줄로 확인합니다.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) 조회 사이에 열린 주문과 종료된 주문 감지

두 번 조회한 결과를 비교해 미결 주문 목록이 바뀐 경우에만 대응합니다.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("새로 열린 주문:", sorted(opened))
        if closed:
            print("종료된 주문:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) 가볍게 조회하고 변경 시 상세 정보 가져오기

티켓 목록이 실제로 바뀐 경우에만 전체 주문 정보를 가져옵니다.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # 필요한 경우에만 상세 조회를 한 번 호출합니다
        print(f"현재 미결 주문: {len(details.order_infos)}개")
        return now, details
    return now, None
```

---

## ⚠️ 주의할 점

* **ID만 반환합니다.** 가격, SL/TP, 손익은 없으므로 이 호출 결과만으로 위험도를 판단하지 마세요.
* **시장가와 예약 주문이 섞여 있습니다.** 각 티켓의 주문 체결 여부는 이 목록으로 알 수 없습니다. [opened_orders](opened_orders.md)에서 확인하세요.
* **미결 주문이 없으면 비어 있습니다.** 주문이 없으면 빈 `tickets` 목록을 반환합니다.

---

## 🧪 테스트 제안

* **미결 주문이 없는 계정.** `tickets`가 비어 있는지 확인합니다.
* **주문을 연 뒤.** 새 티켓이 `tickets`에 나타나고 [order_send](../4. Trading_Operations/order_send.md)가 반환한 티켓과 일치하는지 확인합니다.
* **변경 감지 로직.** 두 번 조회하는 사이 주문을 열고 닫은 뒤, 변경 감지 결과에 열림과 종료가 각각 한 번씩 기록되는지 확인합니다.

---

## 📚 관련 문서

* [미결 주문](opened_orders.md)
* [주문 이력](orders_history.md)
* [미결 주문 티켓 스트림](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **돌아가기:** [주문 및 이력 — 개요](Orders_History.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
