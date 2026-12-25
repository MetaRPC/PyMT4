# 브래킷 및 트레일링 활성화

> SL/TP 브래킷을 설정해 진입하고 거래가 충분한 수익 구간에 도달한 뒤에만 **트레일링 스톱을 활성화합니다.**

* **구현 파일:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **진입:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **데모:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## 동작 방식

1. `StrategyPreset`에 따라 시장가 또는 예약 주문을 브래킷과 함께 엽니다.
2. 포지션 손익을 핍 단위로 반복 확인합니다.
3. 수익이 `activate_trailing_at_pips`에 도달하면 트레일링 스톱을 **활성화**합니다.
   `trailing_distance_pips` 값을 사용하며, 이 값을 지정하지 않으면 `risk.trailing_pips`를 사용합니다.
   이후 `trailing_step_pips` 간격으로 스톱 가격을 조정합니다.
4. `dict` 결과를 반환합니다.

첫 핍부터 트레일링을 시작하지 않고도 현재 수익을 보호하면서 수익 포지션을 유지할 수 있습니다.

---

## 시그니처

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" 또는 "sell"
    activate_trailing_at_pips: float = 12.0,        # 트레일링을 시작하기 전에 필요한 수익(핍)
    trailing_distance_pips: float | None = None,    # 트레일링 거리; 기본값은 rp.trailing_pips
    trailing_step_pips: float = 1.0,                # 트레일링 스톱을 조정하는 간격
    wait_fill_timeout_s: int = 1200,                # 예약 주문 체결을 기다리는 제한 시간
    max_spread_pips: float | None = None,           # 선택적 Spread 제한값
    poll_interval_s: float = 1.0,                   # 수익 조회 간격
) -> dict
```

---

## 예제

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # 12핍 수익이 나면 트레일링 시작
    trailing_step_pips=1,
)
```

> 트레일링에는 MT4Sugar의 [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md)을 사용하고 브래킷 SL/TP는 `RiskPreset`에서 가져옵니다.

---

## 📚 관련 문서

* [전략 — 전체 개요](../Strategies.Master.Overview.md)
* [프리셋](../Presets/Presets.md)
* [일회성 시장가 주문](./MarketOneShot.md) · [예약 주문 브래킷](./PendingBracket.md)
