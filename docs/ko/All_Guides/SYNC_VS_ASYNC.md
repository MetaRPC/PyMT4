# 동기 메서드와 비동기 메서드 — 언제 무엇을 사용할까 (Python)

> PyMT4의 실행 모델을 이해하고 스크립트, 노트북, 봇에서 사용하는 방법을 알아봅니다. PyMT4는 **비동기 방식이 기본**입니다.

---

## 🎯 핵심 요약

**PyMT4는 처음부터 끝까지 비동기로 동작합니다.** `MT4Account`,
`MT4Service`, `MT4Sugar`의 모든 네트워크 메서드는 `async def`로 정의되며
asyncio 이벤트 루프 안에서 `await`로 호출해야 합니다. **네트워크 요청을 동기식으로
감싸는 wrapper는 없습니다.** 비동기가 아닌 메서드는 `set_defaults` 같은
설정 변경 도우미나 `breakeven_price` 같은 순수 계산 함수뿐입니다.

따라서 PyMT4에서 동기와 비동기를 비교할 때는 다음 두 가지를 생각하면 됩니다.

1. **이벤트 루프를 어떻게 실행할까?** — 스크립트에서는 `asyncio.run(...)`을 사용하고,
   노트북에서는 바로 `await`를 사용합니다(Jupyter/IPython에 루프가 이미 실행 중입니다).
2. **순차 실행과 동시 실행 중 무엇을 쓸까?** — 일반 `await` 호출은 차례로 실행됩니다.
   `asyncio.gather`는 여러 호출을 동시에 실행하고, `async for`는 스트림 이벤트를 처리합니다.

---

## 🧭 실행 방식 선택하기

| 항목 | 순차 `await` | 동시 실행 (`gather` / 스트리밍) |
|--------|--------------------|-----------------------------------|
| **스레드 점유** | 비차단 (await 중 루프에 제어권을 넘김) | 비차단 |
| **처리량** | 한 번에 하나의 작업 | 여러 작업이나 이벤트를 동시에 처리 |
| **실시간 데이터** | ⚠️ 연속 스트림에는 적합하지 않음 | ✅ tick 및 trade 스트림에 적합 |
| **단순성** | 가장 단순하고 읽기 쉬움 | 실행 순서와 취소를 신경 써야 함 |
| **적합한 용도** | 스크립트, 노트북, 일회성 작업 | 봇, 여러 심볼 거래, 서비스 |

---

## ▶️ 스크립트에서 실행하기

`asyncio.run()`으로 루프를 시작한 다음 내부에서 `await`를 사용합니다.

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"잔액: {summary.account_balance}, 자산: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 노트북에서 실행하기 (Jupyter / IPython)

노트북에서는 이벤트 루프가 이미 실행 중이므로 바로 `await`를 사용합니다.
**`asyncio.run()`은 호출하지 마세요.** “event loop is already running” 오류가 발생합니다.

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 동시 실행 패턴

### 1. 시세 스트리밍

tick은 계속 들어옵니다. 루프를 막지 않도록 `async for`로 받아 처리하세요.

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

취소와 정리 방법은 [gRPC 스트림 관리](GRPC_STREAM_MANAGEMENT.md)를 참고하세요.

### 2. 여러 심볼에 동시 요청하기

독립된 요청을 하나씩 기다리는 대신,
`asyncio.gather`로 묶어 동시에 실행하세요.

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 요약

- 네트워크를 사용하는 메서드는 모두 `async`이므로 항상 `await`로 호출합니다.
- **스크립트**에서는 코드를 `async def`로 감싸고 `asyncio.run()`으로 실행합니다.
- **노트북**에서는 루프가 이미 실행 중이므로 바로 `await`를 사용합니다.
- 동시 실행이나 실시간 스트림이 필요하면 `asyncio.gather`와 `async for`를 사용합니다.
