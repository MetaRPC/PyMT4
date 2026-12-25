# Grid DCA (공통 SL)

> 모든 진입에 **하나의 공통 손절 가격**을 적용하는 그리드 평균 진입(DCA) 전략입니다.

* **구현 파일:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **진입:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **데모:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## 동작 방식

1. `base_price`(값이 `None`이면 중간 가격)부터 `side` 방향으로 `step_pips` 간격을 두고 예약 주문 `steps`개를 차례로 배치합니다.
2. 최소 `arm_when_filled_at_least`개의 주문이 체결되면 `sl_anchor`에 따라 **공통 손절 가격 하나**를 관리합니다.
3. 그리드 전체에 위험을 나누어 적용하거나 (`risk_mode="split_total"`), 각 진입 건에 전체 위험을 적용합니다 (`"per_leg_full"`).
4. `dict` 결과를 반환합니다.

위험 한도를 하나로 관리하면서 가격 움직임에 따라 나누어 진입할 때 사용합니다. 횡보장이나 평균 회귀 장세에 적합합니다.

---

## 시그니처

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None이면 중간 가격 사용
    arm_when_filled_at_least: int = 1,       # N개 체결 후 공통 SL 관리 시작
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # 분할 시 전체 위험 비율
    # ... 필요에 따라 조정할 설정 ...
) -> dict
```

---

## 예제

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ 주문이 많이 체결될수록 포지션 규모가 커집니다. `steps`를 적절히 제한하고 공통 SL을 짧게 설정하세요.

---

## 📚 관련 문서

* [전략 — 전체 개요](../Strategies.Master.Overview.md)
* [프리셋](../Presets/Presets.md)
* [OCO 양방향 예약 주문](./OcoStraddle.md) · [예약 주문 브래킷](./PendingBracket.md)
