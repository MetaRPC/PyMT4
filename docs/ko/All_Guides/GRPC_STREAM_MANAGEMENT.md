# gRPC 스트리밍 및 구독 관리 안내서

> **PyMT4 실시간 구독을 다루는 전체 안내서**입니다.

이 가이드에서는 다음 내용을 다룹니다.

- ✅ **시장 데이터 스트림을 올바르게 구독하는 방법**
- ✅ **리소스 누수 없이 구독을 중지하는 방법**
- ✅ **기본부터 고급까지 다양한 사용 패턴**
- ✅ **구조와 내장된 안전 장치**
- ✅ **문제 해결 방법과 권장 사항**

---

## 목차

1. [빠른 시작 - 간단한 구독](#quick-start-simple-subscription)
2. [사용 가능한 스트리밍 메서드](#available-streaming-methods)
3. [전체 패턴(간단한 방식부터 고급 방식까지)](#complete-patterns-simple-advanced)
4. [문제: 스트림 관리가 필요한 이유](#problem-why-streams-need-management)
5. [해결 방법 및 권장 사항](#solutions-and-best-practices)
6. [Enum을 활용한 고급 예제](#advanced-examples-with-enums)
7. [여러 스트림 동시 실행](#multiple-concurrent-streams)
8. [구조와 안전성](#architecture-notes)
9. [문제 해결](#troubleshooting-and-async-task-leaks)

---

## 빠른 시작 - 간단한 구독 {#quick-start-simple-subscription}

### 1️⃣ 가장 간단한 패턴(자동 시간 제한)

**asyncio.wait_for 사용** - 지정한 시간이 지나면 자동으로 중지:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 연결 설정
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 10초 동안 스트림을 받은 뒤 자동으로 중지합니다!
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: Bid={tick.bid:.5f}, Ask={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("스트림이 종료되었습니다")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(main())
```

**사용 시점:** 간단한 예제, 테스트, 짧은 시간 동안 모니터링할 때

---

### 2️⃣ 수동 제어 패턴

**직접 제어하려면** - 중지 시점을 코드에서 결정합니다:

```python
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ 취소 이벤트를 생성합니다
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"가격: {tick.bid:.5f}")

    # 백그라운드에서 모니터링을 시작합니다
    monitor_task = asyncio.create_task(monitor_prices())

    # ... 다른 작업을 수행합니다 ...

    # 필요할 때 중지합니다
    await asyncio.sleep(5)
    cancel_event.set()  # 스트림에 중지 신호를 보냅니다
    await asyncio.sleep(0.5)  # 스트림이 정리될 때까지 잠시 기다립니다

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  연결 종료 중 경고: {e}")

asyncio.run(main())
```

**사용 시점:** 장시간 모니터링, 백그라운드 서비스, 운영 환경의 애플리케이션

---

## 사용 가능한 스트리밍 메서드 {#available-streaming-methods}

### MT4Account(저수준 스트림)

모든 스트리밍 메서드는 데이터 객체를 하나씩 전달하는 **async generator**를 반환합니다.

| 메서드 | 설명 | 반환값(async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | 심볼의 실시간 시세 tick | `OnSymbolTickData` |
| `on_trade()` | 거래 이벤트(주문 생성, 수정, 삭제) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | 열린 주문과 예약 주문 ticket의 실시간 목록 | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | 열린 주문의 P/L 업데이트(계좌 정보 포함) | `OnOpenedOrdersProfitData` |

**모든 메서드는 안전하게 중지할 때 사용할 `cancellation_event` 매개변수를 지원합니다.**

> MT4에는 스트리밍 메서드가 네 개 있습니다. `on_trade_transaction`, `on_position_profit`,
> DOM 스트리밍은 지원하지 않으며 MT5에서만 사용할 수 있습니다.

**문서:**
- [스트리밍 메서드 개요](../MT4Account/MT4Account.Master.Overview.md)

**예제:**

- `examples/1_lowlevel/03_streaming_methods.py` - 저수준 스트리밍 예제
- `examples/main.py streaming` - 단일 진입점으로도 같은 예제를 실행할 수 있습니다

---

## 전체 패턴(간단한 방식부터 고급 방식까지) {#complete-patterns-simple-advanced}

### 패턴 1: 빠른 예제(5~10초)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def quick_stream_example():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    try:
        # ✅ 자동 시간 제한 - 테스트에 적합
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"틱 #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(quick_stream_example())
# 틱을 5회 받거나 10초가 지나면 자동으로 중지됩니다 ✅
```

---

### 패턴 2: 이벤트 횟수를 제한한 스트리밍

```python
async def event_limited_streaming():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()
    max_events = 100
    count = 0

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            tick = tick_data.symbol_tick
            print(f"[{count}] {tick.symbol}: {tick.bid:.5f}")

            if count >= max_events:
                print(f"최대 이벤트 수({max_events})에 도달해 중지합니다")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # 스트림 정리가 끝날 때까지 기다립니다
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(event_limited_streaming())
```

---

### 패턴 3: 조건에 따른 중지

```python
async def condition_based_stop():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()

    try:
        # ✅ 특정 조건을 만족하면 중지합니다
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"가격: {tick.bid:.5f}")

            # 가격이 기준값을 넘으면 중지합니다
            if tick.bid > 1.10000:
                print("목표 가격에 도달했습니다!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(condition_based_stop())
```

---

### 패턴 4: 수동 제어가 가능한 background service

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """백그라운드에서 모니터링을 시작합니다."""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """내부 모니터링 루프입니다."""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """각 tick을 처리합니다."""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # 여기에 작업 로직을 작성합니다...

    async def stop(self):
        """모니터링을 안전하게 중지합니다."""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # 스트림이 정리될 시간을 줍니다
            await self.task

# 사용 예:
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    monitor = PriceMonitor(account)
    await monitor.start(["EURUSD", "GBPUSD"])

    print("모니터링 중... 중지하려면 Ctrl+C를 누르세요")
    await asyncio.sleep(30)  # 30초 동안 모니터링합니다

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  연결 종료 중 경고: {e}")

asyncio.run(main())
```

---

## 문제: 스트림 관리가 필요한 이유 {#problem-why-streams-need-management}

PyMT4에서 gRPC 스트리밍을 사용할 때는 스트림의 수명 주기를 이해해야 합니다.

**스트림 구독**( `on_symbol_tick`, `on_trade` 등)은 명시적으로 중지할 때까지 실행되는 **네트워크 연결을 유지하며 실행되는 활성 비동기 작업**입니다.

---

## 문제 설명 {#solutions-and-best-practices}

### 제대로 정리하지 않으면 발생하는 문제

```python
# ❌ 잘못된 예: 스트림이 계속 실행됩니다
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"틱: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ 문제: 스트림이 백그라운드에서 계속 실행됩니다!
                   # ❌ 문제: gRPC 연결이 닫히지 않습니다!

    # ❌ 스트림이 계속 리소스를 사용합니다
    # ❌ 네트워크 연결이 열린 상태로 유지됩니다.
    # ❌ 메모리가 점차 쌓입니다
```

**결과:**

- 백그라운드의 비동기 작업이 리소스를 계속 사용합니다.
- MT4 터미널이 계속 업데이트를 보냅니다.
- **비동기 작업 누수** — 작업이 이벤트 루프에 계속 쌓입니다.
- 네트워크 연결이 열린 상태로 유지됩니다.
- 방치된 스트림이 늘어나면 **심각한 리소스 누수**로 이어집니다.

---

## 해결 방법 및 권장 사항 {#advanced-examples-with-enums}

## 해결 방법 1: `cancellation_event`를 항상 사용 ✅ {#multiple-concurrent-streams}

### 패턴 1: `cancellation_event`를 미리 생성

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ 중요: 취소 이벤트를 생성합니다
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ 스트림에 전달합니다
        ):
            tick = tick_data.symbol_tick
            print(f"가격: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ 올바른 처리: 중지 신호를 보냅니다
                break

    finally:
        # ✅ 중요: 스트림이 정리될 시간을 줍니다
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(proper_cancellation())
```

### 패턴 2: asyncio.wait_for로 시간 제한 설정

```python
async def timeout_pattern():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async def stream_with_limit():
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                print(f"가격: {tick_data.symbol_tick.bid:.5f}")

        # 30초 후 자동으로 중지됩니다
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("스트림 제한 시간에 도달했습니다")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(timeout_pattern())
```

---

## 해결 방법 2: 항상 finally 블록에서 정리 ✅ {#architecture-notes}

**중요:** channel을 닫고 스트림 정리가 끝날 때까지 기다리세요.

### ✅ 올바른 방식 - 적절한 정리

```python
async def proper_cleanup():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # 데이터를 처리합니다...
            pass

    finally:
        # ✅ 중요: 올바른 정리 순서
        # 1단계: 모든 스트림에 중지 신호를 보냅니다
        cancel_event.set()

        # 2단계: 스트림 정리가 끝날 때까지 0.5~1초 기다립니다
        await asyncio.sleep(0.5)

        # 3단계: gRPC 채널을 닫습니다
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(proper_cleanup())
```

---

## 자주 하는 스트리밍 실수 {#troubleshooting-and-async-task-leaks}

### ❌ 실수 1: 취소 이벤트를 사용하지 않음

```python
# ❌ 잘못된 예: 스트림을 안전하게 중지할 방법이 없습니다
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # 중지하려 해도 안전하게 멈출 수 없습니다!
```

**수정 방법:**
```python
# ✅ 올바른 예: 언제든 안전하게 중지할 수 있습니다
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # 이제 cancel_event.set()을 호출해 중지할 수 있습니다
```

---

### ❌ 실수 2: 정리하지 않고 반복문을 끝냄

```python
# ❌ 잘못된 예: break로는 리소스가 정리되지 않습니다
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ 스트림이 계속 실행됩니다!

   # ❌ 정리하지 않아 리소스가 누수됩니다!
```

**수정 방법:**
```python
# ✅ 올바른 예: finally에서 적절히 정리합니다
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            if some_condition:
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ✅ 스트림 정리 대기
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")
```

---

### ❌ 실수 3: channel을 닫지 않음

```python
# ❌ 잘못된 예: 채널을 닫지 않습니다
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # 처리 중...
        pass

    # ❌ 채널을 닫지 않아 연결이 누수됩니다!
```

**수정 방법:**
```python
# ✅ 올바른 예: finally에서 항상 채널을 닫습니다
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # 처리 중...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ 중요: 반드시 닫기
```

---

## Enum을 활용한 고급 예제

### 예제 1: 거래 이벤트 모니터링

`on_trade`는 `OnTradeData`를 생성하며, 여기에는 `type`(`MT4_SUB_ENUM_EVENT_GROUP_TYPE`)과
네 개 목록(`new_orders`, `updated_orders`, `removed_orders`, `new_history_orders`)을 담은
`event_data` 데이터(`OnTadeEventData`)가 포함됩니다. 각 주문의 `type` 필드에는
`SUB_ORDER_OPERATION_TYPE` 값(예: `SUB_OP_BUY`, `SUB_OP_SELL`)이 들어 있습니다.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """거래 이벤트를 모니터링하고 protobuf enum으로 주문 작업 유형을 표시합니다."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 작업 유형 enum 값(SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("거래 이벤트 모니터링 중...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "BUY" if o.type == BUY else ("SELL" if o.type == SELL else str(o.type))
                print(f"[NEW] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"랏={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[UPDATED] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} 손익={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[REMOVED] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(monitor_trade_events())
```

---

### 예제 2: 수익 기준으로 열린 주문 정렬

`on_opened_orders_profit`는 `OnOpenedOrdersProfitData`를 반환하며, 업데이트된 주문은
`opened_orders_with_profit_updated`에 들어 있습니다. 각 항목에는 `ticket`, `symbol`,
`order_profit`, `lots`, `type` 등이 있습니다.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """열린 주문의 P/L을 모니터링하고 손익 기준으로 정렬합니다."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("열린 주문을 수익순으로 모니터링합니다...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ 업데이트된 주문을 모두 모읍니다
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ 수익 내림차순으로 정렬합니다(수익이 큰 주문부터)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[UPDATE] 열린 주문 수: {len(orders_sorted)}")
            print(f"{'심볼':<10} {'티켓':<10} {'수익':<12} {'상태':<10}")
            print("-" * 60)

            # ✅ 수익 상위 5개와 손실 상위 5개를 표시합니다
            for o in orders_sorted[:5]:  # 수익 상위 5개
                status = "✅ 수익" if o.order_profit > 0 else "❌ 손실"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... 중간 주문 생략 ...")

            for o in orders_sorted[-5:]:  # 손실 상위 5개
                status = "✅ 수익" if o.order_profit > 0 else "❌ 손실"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ 통계를 계산합니다
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"총 P/L: {total_profit:+.2f} | 수익 주문: {winners} | 손실 주문: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### 예제 3: 작업 유형으로 예약 주문 골라내기

MT4 주문에는 MT5처럼 주문 상태가 저장되지 않고 작업 **type**(`SUB_ORDER_OPERATION_TYPE`)이 저장됩니다.
`SUB_OP_*LIMIT` / `SUB_OP_*STOP` 값으로 예약 주문을 구분하고
`updated_orders`의 각 항목에서 `previous`와 `current`를 비교해 SL/TP 변경을 확인할 수 있습니다.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """거래 이벤트를 모니터링해 예약 주문(limit/stop)을 추려냅니다."""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 예약 주문 작업 유형 enum 값
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "BUY LIMIT",
        OP.SUB_OP_SELLLIMIT: "SELL LIMIT",
        OP.SUB_OP_BUYSTOP:   "BUY STOP",
        OP.SUB_OP_SELLSTOP:  "SELL STOP",
    }

    try:
        print("예약 주문 모니터링 중...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ 새 주문 중 예약 주문만 남깁니다
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[NEW PENDING] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"랏={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ 업데이트된 주문의 SL/TP 변경을 표시합니다
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[UPDATED] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ 삭제된 주문(체결 또는 취소)을 처리합니다
            for order in event.removed_orders:
                print(f"[REMOVED] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(filter_pending_orders())
```

---

### 예제 4: 여러 symbol의 tick을 모아 정렬

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    여러 심볼의 tick을 모아 스프레드 기준으로 정렬합니다.
    여러 심볼을 함께 처리하는 고급 데이터 처리 예제입니다.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ 각 심볼의 최신 틱을 추적합니다
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"심볼 {len(symbols)}개를 모니터링하고 스프레드순으로 정렬합니다...")
        print("-" * 80)

        update_interval = 5  # 5 tick마다 정렬 결과를 출력합니다
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ 심볼의 최신 틱을 업데이트합니다
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ N회마다 틱 요약을 정렬해 표시합니다
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] 틱 요약(스프레드순):")
                print("-" * 80)
                print(f"{'순위':<6} {'심볼':<10} {'Bid':<12} {'Ask':<12} {'스프레드':<10} {'틱 수':<8}")
                print("-" * 80)

                # ✅ 스프레드를 계산해 정렬합니다
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # 스프레드가 낮은 순서로 정렬합니다.
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ 정렬된 결과를 표시합니다
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # 소수점 이하 4자리 통화쌍 기준
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"받은 tick 수: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## 여러 스트림 동시 실행

### 예제: 여러 스트림 동시 실행

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    여러 스트리밍 메서드를 동시에 실행합니다.
    여러 스트림을 올바르게 관리하는 방법을 보여줍니다.
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ 모든 스트림에서 취소 이벤트 하나를 공유합니다
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """tick 데이터를 모니터링합니다."""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[TICK] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[TICK ERROR] tick 스트림 오류: {e}")

    async def stream_trades():
        """거래 이벤트를 모니터링합니다."""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[TRADE] 거래 이벤트 수신: {trade_data.type}")
        except Exception as e:
            print(f"[TRADE ERROR] 거래 스트림 오류: {e}")

    async def stream_profits():
        """열린 주문의 손익을 모니터링합니다."""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[PROFIT] 업데이트된 주문: {total_orders}개")
        except Exception as e:
            print(f"[PROFIT ERROR] P/L 스트림 오류: {e}")

    async def auto_stop(duration: float):
        """설정한 시간이 지나면 자동으로 중지합니다."""
        await asyncio.sleep(duration)
        print(f"\n[STOP] {duration}초 후 자동으로 중지합니다...")
        cancel_event.set()

    try:
        print("여러 스트림을 동시에 시작합니다...")
        print("-" * 60)

        # ✅ 모든 스트림을 동시에 실행합니다
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # 30초 후 모든 작업을 중지합니다
        )

    finally:
        # ✅ 취소 이벤트가 설정되었는지 확인합니다
        cancel_event.set()

        # ✅ 모든 스트림이 정리될 때까지 기다립니다
        await asyncio.sleep(0.5)

        # ✅ 채널을 닫습니다
        try:
            await account.channel.close()
            print("[DONE] 모든 스트림을 안전하게 중지했습니다")
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## 구조 참고 사항

### MT4Account의 Python 스트리밍 동작 방식

**🔑 핵심 내용:**

**모든 스트리밍 메서드**(`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`)는 내부적으로 **같은 메커니즘**인 `execute_stream_with_reconnect`를 사용합니다.

따라서 다음 사항을 기억하세요:
- `while` 루프 동작은 **모든** 스트리밍 작업에 적용됩니다.
- **모든** 스트리밍 메서드에서 `cancellation_event` 메커니즘을 사용할 수 있습니다.
- 모든 스트리밍 작업에 동일한 리소스 정리 규칙이 적용됩니다.

**내부 구현을 직접 다룰 필요는 없습니다.** `account.on_symbol_tick()`을 호출하면 무한 재연결 루프를 포함한 `execute_stream_with_reconnect`가 내부에서 실행됩니다.

**데이터 흐름:**

```
사용자 코드 (async for 루프)
    ↓
async generator (데이터 전달)
    ↓
execute_stream_with_reconnect (백그라운드 비동기 작업)
    ↓
gRPC ClientStream
    ↓
네트워크 (MT4 터미널 방향)
```

**취소 신호 전달:**
```
사용자 코드 → cancellation_event → async generator → gRPC 호출 → 네트워크
```

**cancellation_event를 설정하면:**

1. 사용자가 코드에서 `cancel_event.set()`을 호출합니다.
2. 다음 반복에서 `while` 루프가 조건을 확인합니다.
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # `.set()` 호출 후 두 조건이 False가 되어 루프가 중지됩니다.
   ```
3. 현재 반복이 끝나고 `async for`가 마지막 데이터를 전달합니다.
4. `finally` 블록이 실행되고 `stream.cancel()`이 gRPC 스트림을 닫습니다 ✅
5. 루프가 끝나며 새 스트림은 생성되지 않습니다.
6. 현재 스트림의 네트워크 연결이 종료됩니다.
7. 리소스가 해제됩니다 ✅

**핵심:** `while` 루프는 매 반복마다 `cancellation_event.is_set()`을 확인합니다. `.set()`을 호출하면 현재 스트림이 끝난 뒤 루프가 종료됩니다.

### MT4Account의 스트림 정리 방식

⚠️ **중요:** 이 메커니즘은 모든 스트리밍 메서드 안에서 작동합니다. `on_symbol_tick`, `on_trade` 등 어떤 메서드를 호출하든 내부적으로 `execute_stream_with_reconnect`를 사용합니다.

`execute_stream_with_reconnect`에는 스트림을 자동으로 정리하는 재연결 로직이 포함되어 있습니다:

```python
# MT4Account 내부 구현 예
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ 중요: 무한 재연결 루프
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # 사용자에게 데이터를 전달합니다
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # 네트워크 오류 발생 → 재연결 시도
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ 현재 gRPC 스트림을 항상 닫습니다

        # 재연결 로직
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ 루프가 계속되어 새 스트림을 생성합니다
        else:
            break  # 여기에서만 루프를 종료합니다
```

**이 코드의 동작:**

✅ **수행하는 작업:**
- `finally` 블록에서 현재 gRPC 스트림을 자동으로 닫습니다.
- 네트워크 오류를 처리하고 자동으로 재연결합니다.
- 각 스트림의 리소스를 정리합니다.

⚠️ **수행하지 않는 작업:**
- `cancellation_event` 없이는 **재연결 루프를 중지하지 않습니다.**
- 새 스트림 생성까지 자동으로 막아주지는 않습니다.

**반드시 이해해야 할 점:**

```python
# ❌ `cancellation_event`가 없는 경우:
async for tick in account.on_symbol_tick(["EURUSD"]):  # cancellation_event를 전달하지 않음
    if count >= 10:
        break  # 사용자가 루프를 빠져나오면 현재 스트림이 닫힙니다 ✅
                # 하지만 while loop가 계속되어 새 stream을 생성합니다 ❌
                # → 누수: 연결이 끊긴 stream이 계속 실행됩니다

# ✅ cancellation_event를 사용하는 경우:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # while 루프를 중지합니다 ✅
        break               # 현재 스트림이 닫힙니다 ✅
                            # → 정리 완료: 새 stream이 생성되지 않습니다
```

**핵심:**
- ✅ `stream.cancel()`은 **현재** 스트림을 정리합니다.
- ❌ **오직** `cancellation_event.set()`만 **재연결 while 루프**를 중지합니다.
- 🔑 **동작 방식:** 매 반복마다 `while cancellation_event is None or not cancellation_event.is_set()` 조건을 확인합니다.
- 🔴 **`cancellation_event`가 없으면** → 조건이 항상 True → 루프가 계속 실행됨 → **누수**
- 🔴 **`cancellation_event`가 있어도 `.set()`을 호출하지 않으면** → 조건이 계속 True → 루프가 계속 실행됨 → **누수**
- ✅ **`cancellation_event.set()`을 호출하면** → 조건이 False가 됨 → 루프가 중지됨 → **정리 완료**
- ✅ gRPC 연결을 해제하려면 **channel도 반드시 닫아야 합니다.**

---

## 권장 사항

### ✅ 권장 사항

1. 스트리밍 메서드에서 `cancellation_event`를 항상 사용하세요.
2. 반복문을 끝내기 전에 **항상 `cancel_event.set()`을 호출하세요.**
3. 정리를 위해 **항상 `try/finally` 블록을 사용하세요.**
4. cancellation_event를 설정한 뒤 **항상 0.5~1초 기다리세요.**
5. finally 블록에서 `await account.channel.close()`를 호출해 channel을 닫으세요.
6. 자동 시간 제한에는 `asyncio.wait_for()`를 사용하세요.
7. 여러 스트림을 동시에 실행하려면 `asyncio.gather()`를 사용하세요.

### ❌ 피해야 할 점

1. **`cancellation_event` 없이 스트리밍을 시작하지 마세요.**
2. **`cancellation_event`를 설정하지 않은 채 반복문을 끝내지 마세요.**
3. 정리 코드가 있는 finally 블록을 빠뜨리지 마세요.
4. 취소 후 대기 시간을 생략하지 마세요.
5. 스트리밍이 끝난 뒤 channel을 열린 채로 두지 마세요.
6. 스트림에서 발생한 예외를 무시하지 마세요.

---

## 문제 해결 및 비동기 작업 누수

### 작업 누수 확인

```python
import asyncio

async def check_task_leaks():
    # 스트리밍 시작 전
    before = len(asyncio.all_tasks())
    print(f"시작 전 작업 수: {before}")

    # 여기에 스트리밍 코드를 작성합니다...
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        count = 0
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            if count >= 5:
                break

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  연결 종료 경고: {e}")

    # 스트리밍 종료 후(정리가 끝날 때까지 잠시 대기)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"종료 후 작업 수: {after}")
    print(f"누수된 작업 수: {after - before}")
    # 올바르게 정리했다면 0~1이어야 합니다

asyncio.run(check_task_leaks())
```

### 대기 중인 작업 디버깅

```python
import asyncio

async def debug_pending_tasks():
    # 모든 작업을 가져옵니다
    tasks = asyncio.all_tasks()

    print(f"대기 중인 작업 수: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"작업 {i}: {task.get_name()}")
        print(f"  코루틴: {task.get_coro()}")
        print(f"  완료: {task.done()}")
        if not task.done():
            print(f"  ⚠️  아직 실행 중입니다!")
        print()
```

### 자주 발생하는 누수 패턴

1. **cancellation_event를 사용하지 않음:**
   ```python
   # ❌ 누수: 스트림이 계속 실행됩니다
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # cancellation_event 매개변수를 전달하지 않음
       pass
   ```

2. **cancellation_event를 설정하지 않음:**
   ```python
   # ❌ 누수: break 후에도 스트림이 계속 실행됩니다
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # cancel_event.set() 호출을 빠뜨림
   ```

3. **channel을 닫지 않음:**
   ```python
   # ❌ 누수: 연결이 열린 상태로 남습니다
   cancel_event.set()
   await asyncio.sleep(0.5)
   # await account.channel.close() 호출을 빠뜨린 경우
   ```

---

## 관련 문서

* **[스트리밍 메서드 개요](../MT4Account/MT4Account.Master.Overview.md)** - 스트리밍 메서드 전체 안내
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - tick 스트림 참고
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - 거래 이벤트 참고
* **[Python asyncio 문서](https://docs.python.org/3/library/asyncio.html)** - asyncio 공식 안내
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - gRPC Python 공식 안내

---

**기억하세요:** 스트림은 실시간 시장 데이터를 다루는 강력한 도구이지만, 수명 주기를 올바르게 관리해야 합니다. `cancellation_event`를 사용하고 항상 `finally` 블록에서 정리하면 안정적이며 리소스 누수가 없는 스트리밍 코드를 작성할 수 있습니다. 즐겁게 스트리밍하세요! 🚀
