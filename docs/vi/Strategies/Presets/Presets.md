# Preset Strategy và Risk

> Hai dataclass nhỏ dùng để cấu hình mọi orchestrator, cùng các preset và factory có sẵn.

* **Mã nguồn:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **Demo:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orchestrator nhận một `StrategyPreset` (vào lệnh gì và ở đâu) và một `RiskPreset`
(mức rủi ro và cách bảo vệ):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

Xác định vào lệnh gì và ở đâu.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = market, False = pending (cần entry_price)
    entry_price: float | None = None    # giá pending order
    lots: float | None = None           # None -> size by risk
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### Preset và factory có sẵn (`strategy.py`)

| Tên | Mô tả |
|------|-------------|
| `MarketEURUSD` | Preset market EURUSD (magic 777). |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD tại `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | Preset pending theo kiểu breakout. |

### Factory theo symbol (`strategy_symbols.py`)

Các factory LIMIT/breakout cho nhiều sản phẩm — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … cùng dict `REGISTRY` chứa chúng.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

Xác định mức rủi ro và cách bảo vệ.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # chuyển về hòa vốn sau N pip
    be_plus_pips: float | None = None      # breakeven + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### Preset và profile có sẵn

| Tên | Mã nguồn | Mô tả |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | Profile rủi ro scalping với phạm vi hẹp. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | Profile rủi ro swing với phạm vi rộng. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### Rủi ro theo ATR và phiên

* **`risk_atr.py`** — tạo `RiskPreset` với khoảng stop thay đổi theo biến động gần đây (ATR).
* **`risk_session.py`** — điều chỉnh rủi ro theo phiên giao dịch (ví dụ thu hẹp ngoài giờ thanh khoản cao).

---

## Tự tạo preset

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="my strategy")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 Xem thêm

* [Strategies — Master Overview](../Strategies.Master.Overview.md)
* [Market One-Shot](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Risk Sizing](../../MT4Sugar/4.%20Risk_Sizing.md)
