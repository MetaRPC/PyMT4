# 전략 및 위험 프리셋

> 모든 오케스트레이터의 설정에 사용하는 두 데이터 클래스와 미리 정의된 프리셋 및 생성 함수를 설명합니다.

* **구현 파일:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **데모:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

오케스트레이터에는 `StrategyPreset`(무엇을 어디서 진입할지)과 `RiskPreset`(위험 규모와 보호 방법)을
하나씩 전달합니다.

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## `StrategyPreset`

진입할 종목과 주문 방식을 지정합니다.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = 시장가, False = 예약 주문 (entry_price 필요)
    entry_price: float | None = None    # 예약 주문 가격
    lots: float | None = None           # None이면 위험 기준으로 규모 계산
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### 미리 정의된 프리셋 및 생성 함수 (`strategy.py`)

| 이름 | 설명 |
|------|-------------|
| `MarketEURUSD` | 시장가 EURUSD 프리셋 (magic 777). |
| `LimitEURUSD(price)` | `price`에 EURUSD BUY / SELL LIMIT 주문을 설정합니다. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | 돌파 전략형 예약 주문 프리셋입니다. |

### 심볼별 생성 함수 (`strategy_symbols.py`)

여러 종목의 LIMIT 주문 및 돌파 전략 생성 함수를 제공합니다: `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … 및 이를 모아 둔 `REGISTRY` dict입니다.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## `RiskPreset`

위험 규모 및 보호 방법을 지정합니다.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N핍 수익 후 손익분기점으로 이동
    be_plus_pips: float | None = None      # 손익분기점 + N핍
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### 미리 정의된 프리셋 및 프로필

| 이름 | 출처 | 설명 |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | 손절 및 이익 실현 범위가 짧은 스캘핑용 위험 프로필입니다. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | 손절 및 이익 실현 범위가 넓은 스윙용 위험 프로필입니다. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR 및 세션 기준 위험 설정

* **`risk_atr.py`** — 최근 변동성(ATR)에 따라 손절 거리를 조정하는 `RiskPreset`을 만듭니다.
* **`risk_session.py`** — 거래 세션에 따라 위험 설정을 조정합니다 (예: 유동성이 낮은 시간에는 손절 및 이익 실현 범위를 더 좁게 설정).

---

## 직접 프리셋 만들기

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="내 전략")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 관련 문서

* [전략 — 전체 개요](../Strategies.Master.Overview.md)
* [일회성 시장가 주문](../Orchestrators_EN/MarketOneShot.md) · [브래킷 + 추적 손절](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — 위험 기준 규모 계산](../../MT4Sugar/4.%20Risk_Sizing.md)
