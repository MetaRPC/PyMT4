# 예약 주문 브래킷

> 선택한 가격에 SL/TP 브래킷이 자동 설정된 예약 주문을 배치하고 체결을 기다립니다.

* **구현 파일:** `Strategy/orchestrator/pending_bracket.py`
* **진입:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **데모:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## 동작 방식

1. `strategy.entry_price`에 **예약 주문** (LIMIT / STOP)을 배치하고
   `RiskPreset`을 바탕으로 브래킷을 설정합니다.
2. 주문이 체결될 때까지 최대 `timeout_s` 동안 기다립니다.
3. `dict` 결과 (체결 / 대기 중 / 제한 시간)를 반환합니다.

진입 가격을 미리 지정하고 시장 가격이 도달할 때까지 기다리는 전략에 사용합니다.

---

## 시그니처

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # 체결을 기다리는 최대 시간
) -> dict
```

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 연결된 서비스입니다. |
| `strategy` | `StrategyPreset` | `use_market=False`로 설정하고 `entry_price` (예약 가격), `lots`, `magic`을 지정합니다. |
| `risk` | `RiskPreset` | 브래킷에 사용할 `sl_pips` / `tp_pips`입니다. |
| `timeout_s` | `int` | 지정한 시간이 지나면 대기를 종료합니다. |

---

## 예제

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # 현재 가격보다 약 30핍 아래에 BUY LIMIT 주문 배치

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="PyMT4 예약 주문")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("결과 키:", list(result.keys()))
```

> 짧은 데모 시간 안에는 LIMIT 주문이 체결되지 않을 수 있습니다. `timeout_s`를 짧게 지정하고, 이후 [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md)를 호출해 예약 주문을 정리하세요.

---

## 📚 관련 문서

* [전략 — 전체 개요](../Strategies.Master.Overview.md)
* [프리셋](../Presets/Presets.md)
* [일회성 시장가 주문](./MarketOneShot.md) · [OCO 양방향 예약 주문](./OcoStraddle.md)
