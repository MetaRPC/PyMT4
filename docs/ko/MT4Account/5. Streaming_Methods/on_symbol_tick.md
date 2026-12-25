# 심볼 틱 스트림

> 하나 또는 여러 심볼의 틱 (Bid / Ask) 업데이트를 실시간 비동기 스트림으로 제공합니다.

**API 정보:**

* **저수준 API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py`에 정의됨)
* **gRPC 서비스:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **페이로드:** `OnSymbolTickData`

## 💬 핵심만 보기

* **무엇인가요?** 구독 중인 심볼의 가격이 바뀔 때마다 틱을 내보내는 비동기 제너레이터입니다.
* **왜 필요한가요?** [quote](../3. Symbols_Quotes/quote.md)를 반복 호출하는 대신 가격 변화에 실시간으로 대응할 수 있습니다.
* **언제 쓰나요?** 실시간 전략, 대시보드, Spread 및 가격 감시에 사용합니다. 항상 `cancellation_event`로 스트림을 제어하세요.

---

## 🎯 용도

* 심볼별 실시간 Bid / Ask
* 하나의 스트림에서 여러 심볼 구독
* 취소 이벤트로 깔끔하게 종료

---

## 메서드 시그니처

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**요청 메시지:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**페이로드 메시지:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 입력

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `symbols` | `list[str]` | 구독할 심볼 목록입니다. |
| `cancellation_event` | asyncio.Event, 선택 사항 | 설정하면 스트림을 종료합니다. |

---

## ⬆️ 반환값 — `OnSymbolTickData`를 반환하는 비동기 제너레이터

각 항목에는 `symbol_tick` (`OnSymbolMqlTickInfo`)이 있습니다:

| 필드 | Python 유형 | 설명 |
|-------|-------------|-------------|
| `symbol` | `str` | 심볼 |
| `bid` / `ask` | `float` | 현재 Bid / Ask |
| `last` | `float` | 마지막 가격 (제공되는 경우) |
| `volume` | `int` | 틱 거래량 |
| `time` / `time_utc` | `datetime` | 틱 시각 (서버 시간 / UTC) |

---

## 🧩 참고 사항과 팁

* **`async for`로 소비하세요.** 반복 한 번마다 구독한 심볼 중 하나의 틱이 전달됩니다. 심볼을 구분하려면 `tick.symbol`을 확인하세요.
* **항상 `cancellation_event`를 전달하고** 깔끔하게 종료할 때 `.set()`을 호출하세요. 그렇지 않으면 스트림과 재연결 루프가 계속 실행됩니다. [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)를 참고하세요.
* **자동 재연결.** 일시적인 gRPC 연결 끊김은 내부에서 재시도하며 재연결 후에도 `async for`가 계속 데이터를 받습니다.
* **시장이 닫히면 틱이 없습니다.** 주말이나 휴일에는 스트림이 열린 채 아무 값도 전달하지 않을 수 있으므로 무기한 대기하지 않도록 제한 시간을 사용하세요.
* **가격을 한 번 조회하려면** [quote](../3. Symbols_Quotes/quote.md), 여러 심볼을 한 번에 조회하려면 [quote_many](../3. Symbols_Quotes/quote_many.md)를 사용하세요.

---

## 🔗 사용 예제

### 1) 틱 N개를 받은 뒤 스트림 종료

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: Bid={t.bid:.5f} Ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) 심볼별 최신 가격 유지

다른 곳에서 읽을 수 있도록 최신 상태를 dict에 보관합니다.

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # 호출자가 종료를 요청할 때까지 실행
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) 특정 가격 도달 시 알림

목표 가격에 도달하면 스트림을 즉시 종료합니다.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol}이(가) 목표가 {target}에 도달했습니다 (Bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ 주의할 점

* **취소 처리를 하지 않으면 리소스가 계속 사용됩니다.** `cancellation_event`를 설정하지 않으면 스트림과 재연결 루프가 종료되지 않습니다.
* **거래가 없는 시장에서는 대기할 수 있습니다.** 세션이 닫히면 틱이 오지 않으므로 소비 코드를 `asyncio.wait_for` / `asyncio.timeout`으로 감싸세요.
* **각 틱의 처리는 빨라야 합니다.** 반복문 안에서 오래 걸리는 작업을 하면 스트림 처리가 밀립니다. queue 또는 task로 넘기세요.
* **심볼을 구분하세요.** 여러 심볼을 구독할 때는 항상 `tick.symbol`을 기준으로 분기하세요.

---

## 🧪 테스트 제안

* **시장 개장.** 유동성이 높은 심볼을 구독하면 1초 이내 틱이 도착하고 `ask >= bid`인지 확인합니다.
* **정상 종료.** `cancellation_event.set()` 뒤 `async for`가 빠르게 끝나고 task가 남지 않는지 확인합니다.
* **제한 시간 처리.** 시장이 닫힌 상태에서 `wait_for(..., timeout=5)`가 무기한 대기하지 않고 반환되거나 예외를 발생시키는지 확인합니다.

---

## 📚 관련 문서

* [시세](../3. Symbols_Quotes/quote.md)
* [거래 이벤트 스트림](on_trade.md)
* [gRPC 스트림 관리](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **돌아가기:** [스트림 메서드 — 개요](Streaming_Methods.Overview.md) · [MT4Account — 전체 개요](../MT4Account.Master.Overview.md)
