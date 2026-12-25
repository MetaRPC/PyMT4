# 미결 주문 손익 스트림

> 미결 주문의 P/L 업데이트를 timer 간격으로 전달하고 계정 스냅샷도 함께 제공합니다.

**API 정보:**

* **저수준 API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **페이로드:** `OnOpenedOrdersProfitData`

## 💬 핵심만 보기

* **무엇인가요?** `timer_period_milliseconds`마다 각 미결 주문의 현재 미실현 P/L을 전달합니다.
* **왜 필요한가요?** 반복 조회 없이 미실현 P/L을 실시간으로 확인해 위험 대시보드와 trailing / 청산 로직에 사용할 수 있습니다.
* **언제 쓰나요?** 실시간 P/L 감시와 목표 수익 자동화에 사용합니다. `cancellation_event`로 스트림을 제어하세요.

---

## 🎯 용도

* 주문별 실시간 손익
* 데이터 전달 간격 설정
* 각 업데이트와 함께 계정 스냅샷 제공

---

## 메서드 시그니처

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**페이로드 메시지:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | 업데이트 전달 간격입니다. 기본값은 1000입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 설정하면 스트림을 종료합니다. |

---

## ⬆️ 반환값 — 비동기 제너레이터 `OnOpenedOrdersProfitData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 이벤트 그룹 |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | 실시간 P/L이 포함된 미결 주문 |

각 `OnOpenedOrdersProfitOrderInfo`에는 `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, `type` (`SUB_ORDER_OPERATION_TYPE`)이 포함됩니다.

---

## 🧱 관련 enum (proto 정의)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — `type` 필드

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `OrderProfit` | 0 | 손익 업데이트 그룹 |
| `OrderUpdate` | 1 | 주문 상태 변경 |

### `SUB_ORDER_OPERATION_TYPE` — 주문 `type`

| 상수 | 값 | 의미 |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | 시장가 매수 |
| `SUB_OP_SELL` | 1 | 시장가 매도 |
| `SUB_OP_BUYLIMIT` | 2 | 매수 limit |
| `SUB_OP_SELLLIMIT` | 3 | 매도 limit |
| `SUB_OP_BUYSTOP` | 4 | 매수 stop |
| `SUB_OP_SELLSTOP` | 5 | 매도 stop |

> Access via `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` and
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 참고 사항과 팁

* 이 항목의 손익 필드는 `profit`이 아니라 **`order_profit`입니다.**
* **timer 기준으로 전달됩니다.** 틱 발생 여부와 무관하게 `timer_period_milliseconds`마다 업데이트되므로 가격이 변하지 않는 동안에도 P/L 정보를 받습니다.
* **[on_trade](on_trade.md)와 같은 작업 enum을 사용합니다.** 주문 `type`은 `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`)입니다.
* **시장이 닫혀 있어도 작동합니다** (timer마다 현재 주문 가치를 다시 계산). 단, 가격이 바뀌지 않으면 P/L도 변하지 않습니다.
* **항상 `cancellation_event`를 전달하고**, 스트림을 중지할 때는 `.set()`을 호출하세요. 자세한 내용은 [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)를 참고하세요.

---

## 🔗 사용 예제

### 1) 주문별 실시간 P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) 전체 미실현 손실 알림

미실현 P/L 합계가 한도를 넘으면 스트림을 멈추고 알립니다.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"미실현 손익: {total:+.2f}")
        if total <= max_loss:
            print(f"[ALERT] 미실현 손익 {total:.2f} <= {max_loss} — 위험 노출을 줄이세요")
            cancel.set()
            break
```

### 3) 목표 수익에 도달하면 주문 청산

스트림을 감시하다가 주문 손익이 목표에 도달하면 티켓을 청산합니다.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} 목표 수익 {target:.2f} 도달 -> 청산 완료")
                cancel.set()
                return
```

---

## ⚠️ 주의할 점

* **손익 필드는 `order_profit`입니다.** `profit`이 아니므로 주의하세요. 흔한 `AttributeError` 원인입니다.
* **취소 처리를 하지 않으면 리소스가 계속 사용됩니다.** `cancellation_event`를 설정해 스트림을 종료하세요.
* **반복문 안에서 작업할 때.** 스트림을 소비하는 중 주문을 청산하거나 수정해도 되지만 각 틱에서 수행하는 작업은 가볍게 유지하세요.
* **미결 주문이 없는 계정.** 열린 주문이 없으면 `opened_orders_with_profit_updated`가 비어 있습니다.

---

## 🧪 테스트 제안

* **미결 주문이 있는 경우.** 각 업데이트에 미결 티켓이 나열되고 가격에 따라 `order_profit`이 변하는지 확인합니다.
* **합계.** `order_profit`을 더한 값이 [account_summary](../1. Account_Information/account_summary.md)의 `equity − balance`와 대략 일치하는지 확인합니다.
* **정상 종료.** `cancellation_event.set()` 후 task를 남기지 않고 반복이 끝나는지 확인합니다.

---

## 📚 관련 문서

* [미결 주문 티켓 스트림](on_opened_orders_tickets.md)
* [거래 이벤트 스트림](on_trade.md)
* [계정 요약](../1. Account_Information/account_summary.md)
* [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **돌아가기:** [스트림 메서드 — 개요](Streaming_Methods.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
