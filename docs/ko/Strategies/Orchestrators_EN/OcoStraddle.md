# OCO 스트래들 (돌파)

> 양방향 돌파 전략입니다. 현재 가격 위에는 **BUY STOP**, 아래에는 **SELL STOP** 주문을 배치합니다. 한쪽 주문이 체결되면 다른 주문은 취소됩니다(OCO).

* **구현 파일:** `Strategy/orchestrator/oco_straddle.py`
* **진입:** `run_oco_straddle(service, strategy, risk, ...)`
* **데모:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## 동작 방식

1. 현재 가격보다 `offset_pips` 위에 **BUY STOP**, 아래에 **SELL STOP**을 각각 배치하고
   각 주문에 SL/TP 브래킷을 설정합니다.
2. 최대 `timeout_s` 동안 대기합니다. 한쪽 주문이 발동되면 반대편 예약 주문을 **취소합니다.**
3. `risk_mode`에 따라 각 주문 규모를 정합니다 (`"per_leg_full"`은 각 주문에 전체 위험을 적용).
4. `dict` 결과를 반환합니다.

뉴스 발표나 가격 통합 구간처럼 어느 방향으로든 돌파를 포착할 때 사용합니다.

---

## 시그니처

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # 현재 가격에서 위쪽 / 아래쪽 주문까지의 거리
    timeout_s: int = 1200,              # 돌파를 기다리는 최대 시간
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## 예제

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> 급격한 돌파가 발생하면 슬리피지로 인해 두 주문이 짧은 순간 모두 체결될 수 있습니다. 한쪽 주문이 체결되면 오케스트레이터가 다른 주문을 즉시 취소합니다.

---

## 📚 관련 문서

* [전략 — 전체 개요](../Strategies.Master.Overview.md)
* [프리셋](../Presets/Presets.md)
* [그리드 DCA](./GridDCA.md) · [예약 주문 브래킷](./PendingBracket.md)
