# 미결 주문 티켓 스트림

> 미결 포지션과 예약 주문 티켓 목록을 주기적으로 전달하는 스트림입니다.

**API 정보:**

* **저수준 API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **페이로드:** `OnOpenedOrdersTicketsData`

## 💬 핵심만 보기

* **무엇인가요?** 가벼운 하트비트입니다. `pull_interval_milliseconds`마다 현재 미결 포지션과 예약 주문 티켓 목록을 전달합니다.
* **왜 필요한가요?** 전체 주문 상세 정보를 가져오지 않고도 현재 열린 주문을 부담 없이 확인할 수 있습니다.
* **언제 쓰나요?** 변경 감지와 상태 확인에 사용합니다. 변경이 있을 때 전체 상세 정보가 필요하면 [opened_orders](../2. Orders_History/opened_orders.md)를 호출하세요.

---

## 🎯 용도

* 포지션 및 예약 주문 티켓 목록 분리 제공
* 서버 측 샘플링 간격 설정
* 모니터링 반복 작업에 적합한 최소 데이터

---

## 메서드 시그니처

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**페이로드 메시지:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | 서버가 티켓 목록을 샘플링하는 간격입니다. 기본값은 500입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 설정하면 스트림을 종료합니다. |

---

## ⬆️ 반환값 — 비동기 제너레이터 `OnOpenedOrdersTicketsData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | 미결 포지션 (시장가 주문) 티켓 |
| `pending_order_tickets` | `list[int]` | 예약 주문 티켓 |
| `server_time` / `server_time_utc` | `datetime` | 샘플 시각 (서버 시간 / UTC) |

---

## 🧩 참고 사항과 팁

* **여기서는 포지션과 예약 주문이 분리됩니다.** 단일 호출 메서드 [opened_orders_티켓](../2. Orders_History/opened_orders_tickets.md)는 하나의 목록으로 반환합니다.
* **`pull_interval_milliseconds`를 조정하세요.** 500 ms는 빠르게 반응합니다. 느린 전략에서는 간격을 늘려 (예: 2000) 요청량을 줄이세요.
* **변경이 있을 때 상세 정보를 가져오세요.** 티켓 집합이 바뀌면 [opened_orders](../2. Orders_History/opened_orders.md)를 한 번 호출하세요. 전체 상세 정보를 스트림으로 받지는 마세요.
* **항상 `cancellation_event`를 전달하고** 종료할 때 `.set()`을 호출하세요. [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)를 참고하세요.
* **시장이 닫혀 있어도 하트비트는 작동합니다** (틱이 아니라 현재 상태를 샘플링합니다).

---

## 🔗 사용 예제

### 1) 미결 티켓 하트비트

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"포지션={list(ev.position_tickets)} 대기 주문={list(ev.pending_order_tickets)}")
```

### 2) 포지션 개설 / 청산 감지

연속된 샘플을 비교해 변경이 있을 때만 대응합니다.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("새로 열린 주문:", now - prev, "청산된 주문:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) 예약 주문이 생기면 대응

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ 주의할 점

* **ID만 반환합니다.** 가격이나 손익은 포함되지 않으므로 상세 정보는 [opened_orders](../2. Orders_History/opened_orders.md)에서 가져오세요.
* **취소 처리를 하지 않으면 리소스가 계속 사용됩니다.** `cancellation_event`를 설정해 스트림을 종료하세요.
* **조회 간격의 균형을 맞추세요.** `pull_interval_milliseconds`가 너무 작으면 요청이 많아지고 너무 크면 반응이 늦습니다. 필요에 맞게 조정하세요.

---

## 🧪 테스트 제안

* **기존 주문.** 미결 주문이 있을 때 `position_tickets`가 단일 호출 메서드 [opened_orders_티켓](../2. Orders_History/opened_orders_tickets.md)의 결과와 일치하는지 확인합니다.
* **변경 감지.** 주문을 열고 청산한 뒤 비교 결과에 개설과 청산이 각각 한 번씩 표시되는지 확인합니다.
* **정상 종료.** `cancellation_event.set()` 후 task를 남기지 않고 반복이 끝나는지 확인합니다.

---

## 📚 관련 문서

* [미결 주문 티켓 목록](../2. Orders_History/opened_orders_tickets.md)
* [미결 주문 손익 스트림](on_opened_orders_profit.md)
* [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **돌아가기:** [스트림 메서드 — 개요](Streaming_Methods.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
