# 전략 — 전체 개요

> PyMT4에 포함된 **오케스트레이터**와 **프리셋**을 빠르게 파악하고 적합한 항목을 고를 수 있도록 각 사양 링크를 모은 안내 페이지입니다.

---

## ⚠️ 교육 및 데모 전용

여기에 있는 오케스트레이터와 프리셋은 **데모 예제**입니다. 직접 전략을 만드는 데 참고할 템플릿이며 실제 운영용 거래 시스템이 아닙니다.

- 로직은 단순하며 포트폴리오 단위의 위험 관리나 경제 일정 연동 기능은 없습니다.
- **데모 계정에서만 사용하세요.** 코드를 살펴보고 데모에서 테스트한 뒤 실제 거래를 고려하기 전에 자체 위험 관리를 추가하세요.
- 거래에는 상당한 손실 위험이 따르며 거래 결정에 대한 책임은 사용자에게 있습니다.

저장소의 `Strategy/orchestrator/`와 `Strategy/presets/`에 있으며 [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)로 실행합니다. 번호가 붙은 예제 `11`–`16`에서 확인할 수 있습니다.

---

## 🚦 전략 오케스트레이터

각 오케스트레이터는 `async def run_*(service, strategy, risk, ...)` 형식의 코루틴 하나로 구성됩니다.
[`StrategyPreset`](./Presets/Presets.md#strategypreset) (무엇을 어디서 진입할지)과
[`RiskPreset`](./Presets/Presets.md#riskpreset) (위험 규모 및 보호 방법)을 받고
`dict` 결과를 반환합니다.

| 오케스트레이터 | 진입 메서드 | 기능 | 데모 |
|--------------|-------|--------------|------|
| **[시장가 일회성 주문](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | SL/TP 브래킷을 자동으로 설정해 시장가 주문을 엽니다. | `python main.py market` (11) |
| **[브래킷 + 트레일링](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | 브래킷으로 진입하고 가격이 충분한 수익 구간에 도달하면 트레일링 스톱을 시작합니다. | `python main.py trailing` (12) |
| **[그리드 DCA (공통 SL)](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | 공통 손절 가격 하나를 두고 여러 차례 진입하는 그리드 전략입니다. | `python main.py grid` (13) |
| **[OCO 양방향 예약 주문](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | 현재 가격 위에는 BUY STOP 주문을, 아래에는 SELL STOP 주문을 배치합니다. 한쪽이 체결되면 다른 주문은 취소됩니다(OCO 돌파 전략). | `python main.py oco` (14) |
| **[예약 주문 브래킷](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | SL/TP 브래킷을 자동으로 설정한 예약 주문을 배치하고 체결을 기다립니다. | `python main.py pending` (15) |

---

## 🎛️ 프리셋

두 데이터 클래스로 모든 오케스트레이터를 설정합니다 (**[프리셋](./Presets/Presets.md)** 참고):

* **`StrategyPreset`** — `symbol`, `use_market`, `entry_price`, `lots`, `magic`, `deviation_pips`, `comment` 값을 설정합니다.
* **`RiskPreset`** — `risk_percent`, `sl_pips`, `tp_pips`, `trailing_pips`, `be_trigger_pips`, `be_plus_pips` 값으로 위험 규모와 보호 방식을 설정합니다.

미리 준비된 프리셋과 생성 함수도 있습니다. 예를 들어 `MarketEURUSD`, `LimitEURUSD(price)`, `BreakoutBuy(...)`, `Conservative`, 위험 프로필인 `ScalperEURUSD()`와 `SwingEURUSD()`, 심볼별 생성 함수(`strategy_symbols`), ATR 및 세션 기준 위험 프리셋을 제공합니다. 예제 `16` (`python main.py presets`)에서 전체 목록을 출력합니다.

---

## 🔌 사용 패턴 (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 어떤 오케스트레이터를 사용할까요?

* **보호 설정을 포함한 간단한 진입** → [시장가 일회성 주문](./Orchestrators_EN/MarketOneShot.md)
* **수익 포지션을 유지** → [브래킷 + 트레일링](./Orchestrators_EN/BracketTrailing.md)
* **구간별 분할 진입** → [그리드 DCA](./Orchestrators_EN/GridDCA.md)
* **양방향 돌파 거래** → [OCO 양방향 예약 주문](./Orchestrators_EN/OcoStraddle.md)
* **브래킷을 설정해 목표 가격 대기** → [예약 주문 브래킷](./Orchestrators_EN/PendingBracket.md)

---

## 📖 관련 문서

* [MT4Account — 전체 개요](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — 개요](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — 전체 개요](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC 스트림 관리](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*안전하게 거래하고 깔끔하게 코드를 작성하세요. 개설한 주문은 항상 청산하세요.*
