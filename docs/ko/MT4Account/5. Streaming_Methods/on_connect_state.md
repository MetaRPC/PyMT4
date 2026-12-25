# 연결 상태 스트림

> 터미널 연결 상태 변경을 실시간 비동기 스트림으로 전달합니다.

**API 정보:**

* **저수준 API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **페이로드:** `ConnectStateData`

## 💬 핵심만 보기

* **무엇인가요?** 연결 / 활성 상태, 서버, 계정, timestamp를 포함한 터미널 연결 상태를 전달하는 비동기 제너레이터입니다.
* **왜 필요한가요?** 연결 끊김과 복구에 대응해 상태를 모니터링하고 자동 복구할 수 있습니다.
* **언제 쓰나요?** 장시간 실행되는 봇을 감시할 때 사용하며 `cancellation_event`로 스트림을 제어하세요.

---

## 🎯 용도

* 터미널 세션 연결 / 활성 상태 flag
* 서버 및 계정 정보
* 이벤트 timestamp 및 오류 메시지

---

## 메서드 시그니처

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // 현재 세션을 대상으로 할 때 생략
}
```

**페이로드 메시지:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // 예: "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `terminal_ids` | list[str], optional | 특정 terminal id로 범위를 제한합니다. 생략하면 현재 세션을 대상으로 합니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 설정하면 스트림을 종료합니다. |

---

## ⬆️ 반환값 — 비동기 제너레이터 `ConnectStateData`

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `state` | `str` | 상태 이름 (예: `"Connected"`) |
| `is_connected` | `bool` | 세션의 서버 연결 여부 |
| `is_alive` | `bool` | 터미널 활성 여부 |
| `api_is_alive` | `bool` | API 계층 활성 여부 |
| `server` | `str` | 서버 이름 |
| `account` | `int` | 계정 로그인 ID |
| `error_message` | `str` | 오류가 있는 경우 오류 내용 |
| `timestamp` | `datetime` | 이벤트 시각 |
| `id` | `str` | 터미널 / 세션 ID |

---

## 🧩 참고 사항과 팁

* **`state`는 enum이 아니라 문자열입니다.** `"Connected"` 같은 레이블과 비교하거나 `is_connected` / `is_alive` 불리언을 확인하세요.
* **활성 상태 flag는 세 가지입니다.** `is_connected` (브로커 연결), `is_alive` (터미널), `api_is_alive` (gateway)이며 정상 세션에서는 모두 true입니다.
* flag가 false로 바뀌면 **`error_message`를 확인하세요.** 변경 원인이 담겨 있습니다.
* **시장 운영 시간과 관계없이 작동합니다.** 가격이 아니라 세션 상태를 전달합니다.
* **항상 `cancellation_event`를 전달하고** 종료할 때 `.set()`을 호출하세요. [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)를 참고하세요.

---

## 🔗 사용 예제

### 1) 연결 상태 감시

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} 연결={ev.is_connected} 활성={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) 연결될 때까지 대기

세션이 정상 상태를 알릴 때까지 제한 시간을 두고 대기합니다.

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) 연결이 끊기면 알림

연결이 끊기는 즉시 콜백을 실행합니다.

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ 주의할 점

* **`state`는 자유 형식 문자열입니다.** 가능하면 문자열 비교보다 불리언 플래그를 사용하세요.
* **취소 처리를 하지 않으면 리소스가 계속 사용됩니다.** `cancellation_event`를 설정해 스트림을 종료하세요.
* **이벤트가 자주 오지 않을 수 있습니다.** 상태 변경이나 하트비트 때 전달되므로 일정한 스트림을 기대하지 말고 대기 시 제한 시간을 사용하세요.

---

## 🧪 테스트 제안

* **정상 세션.** 연결 직후 이벤트의 `state == "Connected"`이고 세 가지 활성 flag가 모두 true인지 확인합니다.
* **`wait_connected`.** 활성 상태의 데모 세션에서 제한 시간 안에 True를 반환하는지 확인합니다.
* **정상 종료.** `cancellation_event.set()` 후 task를 남기지 않고 반복이 끝나는지 확인합니다.

---

## 📚 관련 문서

* [거래 이벤트 스트림](on_trade.md)
* [미결 주문 손익 스트림](on_opened_orders_profit.md)
* [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **돌아가기:** [스트림 메서드 — 개요](Streaming_Methods.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
