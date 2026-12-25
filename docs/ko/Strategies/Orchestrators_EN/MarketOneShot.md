# Market One-Shot

> SL/TP 브래킷을 자동으로 설정해 시장가 주문을 여는 가장 간단한 오케스트레이터입니다.

* **구현 파일:** `Strategy/orchestrator/market_one_shot.py`
* **진입:** `run_market_one_shot(service, strategy, risk) -> dict`
* **데모:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## 동작 방식

1. `StrategyPreset`에서 심볼, 랏, 매직 넘버를 읽고 `RiskPreset`에서 핍 단위 SL/TP 값을 가져옵니다.
2. MT4Sugar를 통해 **시장가** 주문을 엽니다.
3. 브래킷을 설정합니다. 손절 가격과 이익 실현 가격은 `RiskPreset`의 핍 값으로 계산합니다.
4. 개설된 주문 및 결과를 설명하는 `dict`를 반환합니다.

보호 설정을 포함한 시장가 주문을 한 번의 호출로 간단히 열 때 사용합니다.

---

## 시그니처

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| 매개변수 | 유형 | 설명 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 연결된 서비스입니다 (`service.sugar`가 내부에서 사용될 수도 있습니다). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment` 값을 지정합니다. `use_market=True`여야 합니다. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` 값으로 랏 크기와 브래킷을 설정합니다. |

**반환값:** 결과를 담은 `dict` (티켓 및 오케스트레이터가 제공하는 키)입니다.

---

## 예제

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="PyMT4 시장가 일회성 전략")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("결과 키:", list(result.keys()))
```

> `StrategyPreset`에서 `lots`를 생략하면 MT4Sugar의 `calc_lot_by_risk`가 `risk_percent`와 `sl_pips`를 바탕으로 랏 크기를 계산합니다.

---

## 📚 관련 문서

* [전략 — 전체 개요](../Strategies.Master.Overview.md)
* [프리셋](../Presets/Presets.md)
* [브래킷 + 추적 손절](./BracketTrailing.md) · [예약 주문 브래킷](./PendingBracket.md)
