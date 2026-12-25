# 거래 이벤트 스트림

> 주문 개설, 수정, 삭제 등 거래 이벤트를 실시간 비동기 스트림으로 전달합니다.

**API 정보:**

* **저수준 API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **페이로드:** `OnTradeData`

## 💬 핵심만 보기

* **무엇인가요?** 주문 상태가 새로 생성, 수정, 종료 / 삭제될 때마다 이벤트를 내보내는 비동기 제너레이터입니다.
* **왜 필요한가요?** 반복 조회 대신 주문 활동에 즉시 대응해 모니터, copier, 대시보드에 반영할 수 있습니다.
* **언제 쓰나요?** 주문과 관련된 이벤트 기반 로직에 사용합니다. `cancellation_event`로 스트림을 제어하세요.

---

## 🎯 용도

* 주문 생성 / 수정 / 삭제 이벤트
* 주문별 작업 유형 (`SUB_OP_*`)
* 이벤트 그룹 유형 (손익 또는 변경)
* 각 이벤트와 함께 계정 스냅샷 제공

---

## 메서드 시그니처

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OnTradeRequest {}
```

**페이로드 메시지:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // 각 항목에 이전 값 / 현재 값 포함
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, 선택 사항 | 설정하면 스트림을 종료합니다. |

---

## ⬆️ 반환값 — 비동기 제너레이터 `OnTradeData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 이벤트 그룹 (손익 또는 변경) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | 새로 개설 / 설정된 주문 |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | 변경된 주문 (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | 종료 / 삭제된 주문 |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | 이력으로 이동한 주문 |

각 `OnTradeOrderInfo`에는 `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, `type` (`SUB_ORDER_OPERATION_TYPE`)이 포함됩니다.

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 참고 사항과 팁

* **이벤트마다 네 가지 목록을 제공합니다.** `event_data`는 `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders`로 변경을 나눕니다. 필요한 목록을 순회하세요.
* **수정 이벤트에는 변경 전후 값이 있습니다.** 각 `updated_orders` 항목의 `.previous`와 `.current` (`OnTradeOrderInfo`)를 비교하면 SL/TP 등 정확히 바뀐 내용을 확인할 수 있습니다.
* **스트림과 거래 메서드의 주문 enum은 다릅니다.** 스트림은 [order_send](../4. Trading_Operations/order_send.md)의 `OC_OP_*`가 아니라 `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`)을 사용합니다. 작업은 같지만 enum이 다릅니다.
* **항상 `cancellation_event`를 전달하고** 종료할 때 `.set()`을 호출하세요. [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)를 참고하세요.
* **거래 활동이 없으면 이벤트도 없습니다.** 이벤트가 오지 않을 것으로 예상되는 상황에서 대기할 때는 제한 시간을 사용하세요.

---

## 🔗 사용 예제

### 1) 새 주문 기록

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[NEW] {LABEL.get(o.type,'?')} 주문 #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) SL/TP 변경 감시

`previous` / `current` 쌍을 비교해 정확히 변경된 값을 표시합니다.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[MOD] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) 주문 청산 시 콜백 실행

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ 주의할 점

* **enum을 혼동하지 마세요.** 이 스트림의 주문 작업은 `OC_OP_*`가 아니라 `SUB_OP_*`입니다. 서로 바꿔 쓰면 값이 맞지 않습니다.
* **취소 처리를 하지 않으면 리소스가 계속 사용됩니다.** `cancellation_event`를 설정해 스트림을 종료하세요.
* **거래가 없는 시간.** 활동이 없으면 이벤트도 오지 않습니다. 무기한 기다리지 말고 제한 시간을 사용하세요.
* **수정 이벤트는 이전 / 현재 값을 비교하세요.** 무엇이 바뀌었는지 추측하지 말고 `previous`와 `current`를 비교합니다.

---

## 🧪 테스트 제안

* **시장 개장.** 구독 중 0.01 주문을 열고 청산해 `new_orders`와 `removed_orders`에서 각각 확인되는지 봅니다.
* **주문 수정.** 주문의 SL을 바꾼 뒤 `updated_orders`에 나타나고 `previous` / `current` 값이 다른지 확인합니다.
* **정상 종료.** `cancellation_event.set()` 후 task를 남기지 않고 `async for`가 끝나는지 확인합니다.

---

## 📚 관련 문서

* [심볼 틱 스트림](on_symbol_tick.md)
* [미결 주문 손익 스트림](on_opened_orders_profit.md)
* [주문 전송](../4. Trading_Operations/order_send.md)
* [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **돌아가기:** [스트림 메서드 — 개요](Streaming_Methods.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
