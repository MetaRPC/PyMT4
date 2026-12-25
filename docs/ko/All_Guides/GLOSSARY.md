# PyMT4 용어집

> PyMT4의 구조와 구성 요소, 코드 전반에 쓰이는 자동매매 용어를 정리한 프로젝트 전용 용어집입니다.

---

## 🏗️ 아키텍처 용어

### 3계층 아키텍처

PyMT4의 핵심 설계 방식으로, 세 가지 추상화 계층으로 구성됩니다.

- **계층 1 (MT4Account):** MT4 터미널과 저수준 gRPC로 통신
- **계층 2 (MT4Service):** 거래 도우미를 제공하는 MT4Account 기반의 타입이 지정된 façade
- **계층 3 (MT4Sugar):** 바로 활용할 수 있는 패턴을 제공하는 고수준 API

---

### MT4Account

**🔹 계층 1 — 저수준 API**

gRPC 프로토콜로 MT4 터미널에 직접 접근하는 기반 계층입니다.

**주요 특징:**

- gRPC를 통해 MT4 터미널에 직접 요청
- 자동 재연결을 통한 내장 연결 복구 기능 (`execute_with_reconnect`)
- protobuf 요청 및 응답 객체를 사용
- 세밀하게 제어할 수 있지만 사용 방식이 가장 복잡함
- **핵심 API 메서드 18개**(계좌, 주문, 이력, 심볼/시세, 거래, 스트리밍)과 연결 및 스트림 도우미를 제공합니다
- protobuf Data 객체 반환
- 터미널 세션 GUID를 이용한 세션 관리 (`terminalInstanceGuid`)

**사용 시기:** 세부 동작을 제어하거나 사용자 정의 통합이나 래퍼를 구현하려는 고급 사용자에게 적합합니다.

**파일 위치:** `package/MetaRpcMT4/mt4_account.py` (약 1,200줄)

**문서:** [MT4Account API 참조](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 계층 2 — 타입이 지정된 façade**

protobuf 관련 반복 코드를 줄이고 간결한 메서드 시그니처를 제공하는 중간 계층입니다.

**주요 특징:**

- MT4Account의 **18개 작업을 모두** 일대일로 감쌉니다(메서드 이름은 동일합니다: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- 편리한 **거래 도우미**도 제공합니다: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults`를 사용해 공통 주문 기본값을 설정합니다
- 고수준 기능은 `service.sugar` 속성을 통해 사용할 수 있습니다.
- 아키텍처상 중간 계층으로, MT4Sugar의 기반이 됩니다.

**사용 시기:** Sugar보다 세밀하게 제어하면서 MT4Account보다 적은 반복 코드를 원하는 사용자 정의 전략을 만들 때 적합합니다.

**파일 위치:** `app/MT4Service.py` (약 985줄)

**문서:** [MT4Service 개요](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 계층 3 — 편의 API**

자주 사용하는 거래 작업을 위한 고수준 API입니다.

**주요 특징:**

- 비동기 컨텍스트 매니저 지원(`async with MT4Sugar(service) as sugar`)
- pip 단위 도우미를 우선 제공 (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- 통합 주문 진입 메서드(`place_order`)와 스마트 기본값(`set_defaults` / `with_defaults`)을 제공합니다.
- 간결한 호출과 백그라운드 감시 기능
- 메서드 전반에 type hint 제공
- **고수준 메서드 약 60개**
- 대부분의 경우 **가장 먼저 사용하기 좋은 계층**

**주요 기능:**

- `buy_market(symbol, lots=...)` - 한 번의 호출로 시장가 주문 실행
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - 위험 비율에 따른 랏 크기 자동 계산
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - pip 단위 SL/TP를 설정해 주문
- `set_trailing_stop(ticket, distance_pips=...)` — 서버 측 추적 손절 설정
- `close_all(symbol=...)` — 주문 일괄 청산

**사용 시기:** 빠른 개발과 프로토타입 제작, 간단한 전략 및 일회성 스크립트에 적합합니다.

**파일 위치:** `app/MT4Sugar.py` (약 2,230줄)

**문서:** [MT4Sugar 참조](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 Python 관련 개념

### Async/Await 패턴
Python에 내장된 비동기 프로그래밍 방식입니다.

**PyMT4의 모든 네트워크 메서드는 비동기 방식입니다.**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # 객체를 만들고 연결합니다.
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # 모든 비동기 작업에는 'await'를 사용해야 합니다.
    summary = await account.account_summary()
    print(f"잔액: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# 비동기 함수를 실행합니다.
asyncio.run(main())
```

**왜 async를 사용하나요?**

- gRPC 호출 중에도 다른 작업을 처리할 수 있는 비차단 I/O
- 여러 작업을 처리할 때 더 나은 성능
- 스트리밍 데이터를 효율적으로 처리
- 네트워크 작업에 사용하는 표준 Python 패턴

**문서:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
Python의 구조화된 데이터 컨테이너입니다.

**Strategy 계층은 깔끔하고 타입이 명확한 설정을 위해 `@dataclass` preset을 사용합니다:**
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> 계좌 데이터(`account_summary`)는 dataclass가 아니라 **protobuf 객체**로 반환됩니다.
> 타입이 지정된 필드에 직접 접근할 수 있습니다:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**dataclass의 장점:**

- IDE 자동 완성을 돕는 type hint
- dict의 key 대신 명확한 속성으로 접근
- `__repr__`과 `__eq__`가 자동으로 구현됩니다.

---

### Async generator
Python에서 데이터를 비동기로 스트리밍하는 방식입니다.

**저수준 스트리밍 메서드는 async generator를 반환합니다.**
```python
# 스트리밍 메서드는 async generator를 반환합니다.
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # 언제든 루프를 빠져나올 수 있습니다.
    if some_condition:
        break

# 루프를 빠져나오면 자동으로 정리됩니다.
```

**꼭 알아둘 점:**

- `async for`로 데이터를 처리합니다.
- `break`하면 generator가 자동으로 종료됩니다.
- 별도 정리 작업이 필요하지 않습니다.

**timeout을 사용하는 예:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("시간 초과 처리 중")
```

---

### 계좌 상태 읽기
MT4Sugar에는 balance/equity 속성이 없습니다. 계좌 상태는 Service 또는 Account의
`account_summary()` 메서드로 조회하며, 결과는 protobuf 객체로 반환됩니다.

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

실시간 시세는 Sugar의 시세 도우미로 조회합니다:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # spread(핍 단위)
```

---

### Context manager
리소스를 자동으로 정리하는 Python 방식입니다.

**MT4Sugar는 `async with` 구문을 지원합니다:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# 컨텍스트 매니저 안에서 sugar를 사용합니다.
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# 채널은 직접 닫아야 합니다.
await account.channel.close()
```

**컨텍스트 매니저를 사용하는 이유:**

- 코드 구조가 더 깔끔해짐
- 표준 Python 패턴
- 정해진 범위 안에서 리소스 사용

**중요: channel은 직접 닫아야 합니다**

`account.channel`은 MT4 터미널에 연결된 gRPC 채널입니다. `await account.channel.close()`를 호출해 직접 닫습니다:

- 열린 gRPC 연결을 닫습니다.
- 네트워크 리소스를 해제합니다.
- 연결이 누수되지 않도록 합니다.

**리소스를 올바르게 정리하는 방법:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # 여기에 작업 코드를 작성합니다.
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # 마지막에 항상 정리합니다.
```

---

## 📦 기술 개념

### 정규화
거래 매개변수를 브로커의 요구사항에 맞게 조정하는 과정입니다.

**정규화되는 값:**

- **거래량(lot):** 브로커가 정한 거래량 단위(step)에 맞춰 반올림합니다(예: 0.01).
- **가격:** 심볼의 소수 자릿수와 tick size에 맞춰 반올림합니다(예: EURUSD는 소수점 이하 5자리).

**PyMT4에서는:** MT4Sugar가 전용 도우미를 제공하므로 값을 직접 추측할 필요가 없습니다.

```python
# lot 크기를 브로커의 거래량 단위에 맞춰 반올림합니다.
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# 가격을 심볼의 소수 자릿수에 맞춰 반올림합니다.
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# 심볼의 point / pip 크기
point = await sugar.point("EURUSD")       # 예: 0.00001 (소수점 이하 5자리 브로커)
pip   = await sugar.pip_size("EURUSD")    # 예: 0.0001
```

> `buy_market`, `buy_limit` 등은 lot과 가격을 내부에서 정규화합니다. 직접 계산한
> 값을 주문에 전달할 때만 별도로 정규화하면 됩니다.

---

### 위험 기반 lot 계산
고정 lot 대신 계좌 리스크를 기준으로 포지션 크기를 계산합니다.

**MT4Sugar 메서드:**

```python
# 지정한 리스크 비율과 SL 거리(pip)에 맞는 lot 크기
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# 리스크 기준으로 계산한 lot을 사용해 주문을 엽니다.
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# lot과 SL 거리에 따른 금액 기준 리스크
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**사용 예:** 모든 거래의 위험을 일관된 기준으로 관리할 수 있습니다.

---

### Point와 pip의 차이
**Point:** 심볼에서 가격이 움직이는 최소 단위(1 tick)입니다.

**Pip:** 외환에서 사용하는 전통적인 가격 단위입니다. 대부분의 통화쌍에서 1 pip은 0.0001입니다.

**관계:**

- **소수점 5자리 브로커:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **소수점 3자리 브로커:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**PyMT4에서는:** MT4Sugar가 **pip 단위 사용을 우선**합니다. 직접 계산하는 대신 도우미 메서드로 변환하세요.

```python
# pip 크기 / point 크기
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# pip과 절대 가격 차이를 서로 변환합니다.
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### pip 단위로 주문하기
외환 거래자에게 익숙한 pip 단위로 SL/TP를 지정해 주문을 엽니다.

**MT4Sugar 메서드:**

```python
# pip 단위 SL/TP를 설정하는 시장가 주문
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# 예약 주문: 절대 가격과 pip 단위 SL/TP
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> pip 단위 옵션 대신 절대 가격인 `sl_price=` / `tp_price=`를 전달할 수도 있습니다.

---

### Trailing stop
가격이 이익 방향으로 움직일 때 따라가는 동적 Stop Loss입니다.

**PyMT4에서는:** MT4Sugar가 백그라운드 worker로 추적 손절을 실행합니다.

```python
# 추적 손절 시작: 가격에서 약 20 pip 떨어진 곳에 SL을 두고 5 pip 간격으로 갱신
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# 해당 ticket의 추적 손절을 중지합니다.
await sugar.unset_trailing_stop(ticket)
```

**사용 예:** 추세가 이어지는 시장에서 이익을 지킬 때 사용합니다.

---

### 손익분기점
손실 위험을 줄이기 위해 Stop Loss를 진입 가격이나 그보다 유리한 가격으로 옮기는 것입니다.

**MT4Sugar 메서드:**
```python
# 진입 가격 기준으로 손익분기 가격을 계산합니다(동기 도우미이므로 await가 필요하지 않음)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# 주문 이익이 충분히 커지면 SL을 자동으로 손익분기점으로 이동
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# 또는 SL을 절대 가격으로 직접 이동
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### 헤징
현재 포지션의 손익 변동을 상쇄하려고 반대 방향의 주문을 여는 방식입니다.

**사용 예:**
```python
# 기본 주문
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... 가격이 예상과 반대로 움직입니다 ...

# 헤지 주문
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**주의:** 모든 브로커와 규제 환경에서 헤징을 허용하는 것은 아닙니다. 미국 브로커는 일반적으로 헤징을 지원하지 않습니다.

---

### 예약 주문
가격이 지정한 수준에 도달했을 때 자동으로 실행되도록 미리 설정하는 주문입니다.

**유형:**

- **BUY LIMIT:** 현재 가격보다 낮은 가격에 매수(조정 후 상승을 예상)
- **SELL LIMIT:** 현재 가격보다 높은 가격에 매도(상승 후 하락을 예상)
- **BUY STOP:** 현재 가격보다 높은 가격에 매수(상방 돌파)
- **SELL STOP:** 현재 가격보다 낮은 가격에 매도(하방 돌파)

**MT4Sugar 메서드:**
```python
# SL/TP 없이 Buy Limit 주문
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# pip 단위 SL/TP를 설정한 Buy Limit 주문
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# 절대 가격으로 SL/TP를 설정한 Sell Stop 주문
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# symbol 또는 magic으로 필터링해 예약 주문 취소
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 gRPC 및 프로토콜 용어

### gRPC
HTTP/2를 사용하는 고성능 RPC(Remote Procedure Call) 프레임워크입니다.

**PyMT4에서:**

- MT4Account 계층이 MetaRPC 게이트웨이로 gRPC 요청을 보냅니다.
- 모든 작업은 요청과 응답 방식으로 처리됩니다.
- 호출 중 실행이 차단되지 않도록 async/await를 사용합니다.

**연결 설정:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**문서:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers는 Google이 만든 언어 중립적인 데이터 직렬화 형식입니다.

**PyMT4에서:**

- 모든 MT4Account 메서드는 protobuf Request/Response 메시지를 사용합니다.
- 다음 모듈로 생성됩니다: `MetaRpcMT4.mt4_term_api_*_pb2` 
- 효율적인 바이너리 직렬화와 타입 안전성을 갖춘 메시지 구조를 제공합니다.

**예제:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ENUM 값은 생성된 pb2 모듈에 정의되어 있습니다 
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account는 protobuf Data 객체를 반환합니다. MT4Service와 MT4Sugar는 필요한 데이터를
> 일반 Python 타입(float, int, dict, 티켓용 int)으로 변환해 제공합니다.

---

### 반환 코드 및 오류
PyMT4에서 거래 실패가 전달되는 방식입니다.

- 서버가 오류를 반환하면 **MT4Account**는 `ApiExceptionMT4`를 발생시키고,
  연결하기 전에 메서드를 호출하면 `ConnectExceptionMT4`를 발생시킵니다.
- **MT4Sugar**는 `MT4Error` 하위 예외(`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)를 구조화된 세부 정보와 함께 발생시킵니다.
- 주문 도우미는 성공하면 **ticket 번호**(`int`)를 반환합니다.

**예제:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"거래 성공! 티켓: {ticket}")
except OrderRejected as e:
    print(f"주문 거부: {e}")
except ApiExceptionMT4 as e:
    print(f"서버 오류: {e}")
```

**문서:** [반환 코드 참조](RETURN_CODES_REFERENCE.md)

---

### 📡 스트리밍 패턴
실시간 데이터를 전달하는 스트림입니다.

**저수준(MT4Account async generator):**
```python
# tick 데이터를 스트림으로 받습니다
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # auto cleanup

# 거래 이벤트를 스트림으로 받습니다
async for ev in account.on_trade():
    print(f"유형: {ev.type}")

# 열린 주문의 P/L 업데이트를 스트림으로 받습니다
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**고수준(MT4Sugar callback 감시 기능):**
```python
# 콜백을 등록하고 감시 ID를 반환합니다
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... 이후 ...
await sugar.unwatch(watch_id)
```

**timeout 설정(Python 3.11 이상):**
```python
import asyncio

async with asyncio.timeout(60):  # 최대 60초
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**문서:** [gRPC 스트림 관리](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ 거래 용어

### 기본 거래 용어

MT4를 사용하기 전에 알아두어야 할 기본 거래 개념입니다.

| 용어 | 설명 | 예시 / 세부 정보 |
|------|-------------|-------------------|
| **Bid** | 브로커가 매수하는 가격으로, 사용자는 이 가격에 매도합니다 | EURUSD Bid: 1.10000 |
| **Ask** | 브로커가 매도하는 가격으로, 사용자는 이 가격에 매수합니다 | EURUSD Ask: 1.10002 |
| **Spread** | Ask와 Bid의 차이(거래 비용) | Ask 1.10002 − Bid 1.10000 = 2 pips |
| **Long / Buy** | BUY 주문을 열며 가격이 오르면 이익이 발생합니다 | EURUSD를 1.10000에 매수하고 1.10050에 청산하면 +50 pips |
| **Short / Sell** | SELL 주문을 열며 가격이 내리면 이익이 발생합니다 | EURUSD를 1.10000에 매도하고 1.09950에 청산하면 +50 pips |
| **Order** | 계좌의 거래 항목으로, 시장가 또는 예약 주문입니다(MT4는 주문 목록 하나로 관리합니다) | EURUSD 0.1 lot BUY at 1.10000 |
| **Market Order** | 현재 가격으로 즉시 실행되는 주문 | 현재 Ask 가격에 EURUSD 매수 |
| **Pending Order** | 가격이 지정한 수준에 도달하면 자동으로 실행되는 주문 | BUY LIMIT at 1.09950 |
| **Lot / Volume** | 포지션 크기(1 lot은 기준 통화 100,000 단위) | 0.01 lot = 1,000 units (마이크로 lot) |
| **Stop Loss (SL)** | 손실을 제한하기 위해 자동 청산할 가격 | SL을 1.09950에 설정하면 손실을 50 pips로 제한 |
| **Take Profit (TP)** | 이익 실현을 위해 자동 청산할 가격 | TP를 1.10050에 설정해 50 pips 수익 확보 |
| **Pip** | 일반적인 가격 변동 단위(대부분의 외환 통화쌍에서 0.0001) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | 가장 작은 가격 변동 단위(1 tick) | 소수점 5자리 브로커: 1 pip = 10 points |
| **Leverage** | 브로커가 제공하는 차입 자금(예: 1:100) | 레버리지 1:100이면 증거금 $1,000으로 $100,000 규모의 포지션을 운용할 수 있습니다. |
| **Margin** | 열린 주문의 담보로 묶인 자금 | EURUSD 1 lot, 레버리지 1:100일 때 필요한 증거금은 약 $1,000 |
| **Free Margin** | 새 주문을 열 때 사용할 수 있는 자금 | Equity − Margin |
| **Balance** | 열린 주문의 손익을 반영하지 않은 계좌 자금 | 초기 입금액 + 청산된 거래의 손익(P/L) |
| **Equity** | 현재 계좌 평가액(Balance ± floating P/L) | 잔액 $10,000 + 미실현 손익 $500 = 자산 $10,500 |
| **Floating P/L** | 열린 주문의 미실현 손익 | 현재 +$50인 미청산 주문 |
| **Margin Level** | Equity와 Margin의 비율(%) | Equity $10,500 / Margin $1,000 = 1050% |
| **Margin Call** | Margin Level이 기준치 아래로 내려갔을 때의 경고 | 브로커가 Margin Level 100%에서 경고 |
| **Stop Out** | Margin Level이 위험 수준으로 낮아졌을 때 강제 청산 | 브로커가 Margin Level 약 50%에서 주문을 청산 |
| **Drawdown** | 잔액 또는 자산이 최고점에서 하락한 폭 | 최고점 $11,000 → $10,000 = $1,000 낙폭 |
| **Slippage** | 주문 요청 가격과 실제 체결 가격의 차이 | 요청 가격 1.10000, 체결 가격 1.10003 = 3 points 슬리피지 |

**API 사용 시 핵심 사항:**

```python
# 가격
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# 계좌 상태
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# 열린 주문
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# 주문 청산
await sugar.close(buy_ticket)

# 절대 가격으로 SL/TP 수정
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### 위험 금액
Stop Loss가 발동했을 때 감수하게 되는 계좌 손실액입니다.

**사용 예:**

```python
# 위험 비율 2%, SL 50 pip일 때 lot 계산
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# 위험 기준으로 계산한 lot으로 주문
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### 그리드 거래
현재 가격을 기준으로 일정한 간격을 두고 여러 예약 주문을 배치하는 전략입니다.

**작동 방식:**

1. 현재 가격 아래에 Buy Limit 주문을 일정 간격(예: 20 pips)으로 배치합니다.
2. 현재 가격 위에 Sell Limit 주문을 일정 간격(예: 20 pips)으로 배치합니다.
3. 가격이 오르내리면 주문이 체결되고 TP에서 청산됩니다.
4. 가격이 일정 범위 안에서 움직이는 시장에서 효과적입니다.

**사용 예:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Ask보다 낮은 가격에 Buy Limit 주문
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Bid보다 높은 가격에 Sell Limit 주문
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> 프로젝트에는 바로 사용할 수 있는 `grid_dca` orchestrator가 포함되어 있습니다. 자세한 내용은 Strategies 문서를 참고하세요.

**경고:** 변동성이 크면 많은 주문이 체결되어 위험 노출이 커질 수 있습니다.

---

### 스캘핑
짧은 시간 안에 작은 수익(5~25 pips)을 노리며 손절 폭(10~20 pips)을 좁게 설정하는 전략입니다.

**사용 예:**
```python
# SL 10 pip, TP 15 pip으로 스캘핑
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### 뉴스 거래(OCO 스트래들)
주요 뉴스 발표 전에 현재 가격의 양쪽에 stop 주문을 배치하는 방식입니다.

**사용 예:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pips

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... 한쪽 주문이 체결되면 남은 예약 주문을 취소합니다 ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> 프로젝트에는 바로 사용할 수 있는 `oco_straddle` orchestrator가 포함되어 있습니다. 자세한 내용은 Strategies 문서를 참고하세요.

**경고:** 뉴스 발표 때 slippage가 발생하면 양쪽 주문이 모두 체결될 수 있습니다.

---

### 거래량 제한
주문 크기에 적용되는 브로커 제한(최소 / 최대 / 증분)입니다.

**PyMT4에서:** `normalize_lot` 입력값을 브로커가 허용하는 범위와 증분에 맞춥니다:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (step 0.01)
```

최소값, 최대값, 증분은 MT4Account 계층의 `symbol_params_many`에서 가져옵니다. 필요하면
이 메서드로 각 값을 직접 조회할 수 있습니다.

---

## 🔑 설정 용어

### 설정 파일
예제는 다음 파일에서 연결 설정을 읽습니다: `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py`가 이 파일을 읽습니다. 다음 두 환경 변수를 설정하면
파일의 해당 값을 덮어씁니다:

```bash
MRPC_API_KEY=mrpc_live_...        # api_key 값을 덮어씁니다
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server 값을 덮어씁니다
```

**Python에서 불러오기:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **실제 인증 정보를 commit하지 마세요.** 저장소의 `settings.json`에는
> placeholder가 들어 있으며 `.terminal_id`는 git에서 제외됩니다.

---

## 구성 요소 간 공통 용어

### 일괄 작업
여러 주문에 작업을 한 번에 적용하는 것입니다.

**MT4Sugar 메서드:**
```python
# 열린 주문 전체를 청산합니다(필요한 경우 필터 적용)
await sugar.close_all()                    # 전체 주문
await sugar.close_all(symbol="EURUSD")     # 심볼별
await sugar.close_all(only_profit=True)    # 수익 중인 주문만

# 예약 주문을 취소합니다
await sugar.cancel_pendings(symbol="EURUSD")
```

**사용 사례:** 긴급 청산, session 종료 시 정리, 전략 초기화.

---

### 📝 거래 내역 조회
분석을 위해 과거 주문 내역을 가져옵니다.

**저수준(MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**고수준(MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**사용 사례:** 성과 분석, 거래 기록 확인, 전략 검증.

---

### 학습용 프로젝트

PyMT4 예제와 helper는 학습 자료이자 API 사용 예시이며, 실제 운영용 거래 시스템이 아닙니다.

**사용 시 유의 사항:**

- 코드와 패턴을 학습 자료로 살펴보세요 ✅
- 필요에 맞게 수정할 수 있습니다 ✅
- 모의 계좌에서 테스트하세요 ✅
- 전략을 작성할 때 참고용으로 활용할 수 있습니다 ✅
- 그대로 실계좌 거래에 사용하지 마세요 ❌
- 운영 수준의 위험 관리가 갖춰져 있다고 기대하지 마세요 ❌

**기억하세요:** 이 자료는 학습용 예제이며 충분한 실전 검증을 거친 운영 시스템이 아닙니다.

---

## Python 고유 패턴

### 예외 처리
Python에서 API 오류를 처리하는 방법입니다.

**연결 및 API 예외:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"연결 실패: {e}")
except ApiExceptionMT4 as e:
    print(f"API 오류: {e}")
```

**거래 작업 오류(Sugar 계층):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"주문 열림: 티켓 {ticket}")
except OrderRejected as e:
    print(f"주문 거부: {e}")
except MT4Error as e:
    print(f"SDK 오류: {e}")
```

---

### 타입 힌트
IDE 지원을 돕는 Python의 선택적 정적 타입 지정 기능입니다.

**PyMT4 코드에는 type hint가 사용됩니다:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """BUY 시장가 주문을 엽니다. 티켓 번호를 반환합니다."""
    ...
```

**장점:**

- IDE 자동 완성
- 정적 타입 검사(mypy)
- 실행 전에 오류 발견

---

### 🧱 Enum
protobuf 값에 이름을 붙인 상수입니다.

**PyMT4의 enum은 생성된 `mt4_term_api_*_pb2` 모듈에 정의되어 있습니다:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# 주문 작업 유형(order_send에서 사용)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# 내역 정렬 방식
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> Sugar 계층에서는 enum을 직접 다룰 일이 거의 없습니다. `buy` / `sell`,
> pip 거리와 가격을 전달하면 SDK가 해당 enum 값으로 변환합니다.

**문서:** [Enum 사용 참고서](ENUMS_USAGE_REFERENCE.md)

---

## 관련 문서

- **[MT4Account API 참고서](../MT4Account/MT4Account.Master.Overview.md)** - 저수준 API 참고
- **[MT4Service 개요](../MT4Service/MT4Service.Overview.md)** - 타입이 지정된 façade API
- **[MT4Sugar 참고서](../MT4Sugar/MT4Sugar.Master.Overview.md)** - 고수준 Sugar API
- **[gRPC 스트림 관리](GRPC_STREAM_MANAGEMENT.md)** - 스트리밍 구독 안내
- **[반환 코드 참고서](RETURN_CODES_REFERENCE.md)** - 반환 코드 참고
- **[사용자 코드 sandbox 안내서](USERCODE_SANDBOX_GUIDE.md)** - 사용자 코드 작성 방법
- **[첫 프로젝트](Your_First_Project.md)** - 설정 및 빠른 시작 안내
- **[Enum 사용 참고서](ENUMS_USAGE_REFERENCE.md)** - 사용 가능한 enum 전체
- **[Protobuf Inspector 안내서](PROTOBUF_INSPECTOR_GUIDE.md)** - protobuf 타입 탐색

---

"안전하게 거래하고, 깔끔하게 코딩하고, 비동기 함수에는 언제나 await를 사용하세요."
