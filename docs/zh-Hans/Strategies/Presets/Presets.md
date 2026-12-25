# 策略与风险 Preset

> 用于配置各 orchestrator 的两个轻量 dataclass，以及项目提供的现成 preset 和 factory。

* **源文件：**`Strategy/presets/`（`strategy.py`、`risk.py`、`risk_profiles.py`、`risk_atr.py`、`risk_session.py`、`strategy_symbols.py`）
* **演示：**`examples/4_orchestrators/16_presets.py` · `python main.py presets`

每个 orchestrator 接收一个 `StrategyPreset`（设置交易什么/在哪里入场）和一个 `RiskPreset`（设置承担多少风险/如何保护）：

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

设置交易什么以及在哪里入场。

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = 市价单，False = 挂单（需要 entry_price）
    entry_price: float | None = None    # 挂单价格
    lots: float | None = None           # None -> 按风险计算手数
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### 现成 preset / factory（`strategy.py`）

| 名称 | 说明 |
|------|-------------|
| `MarketEURUSD` | EURUSD 市价单 preset（magic 为 777）。 |
| `LimitEURUSD(price)` | 在 `price` 处设置 EURUSD BUY/SELL LIMIT。 |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | 用于突破交易的挂单 preset。 |

### 按品种创建 preset 的 factory（`strategy_symbols.py`）

为多个交易品种提供 limit/breakout factory，例如 `LimitGBPUSD(price)`、`LimitXAUUSD(price)`、`BreakoutGBPUSD`、`BreakoutXAUUSD` 等；也提供包含这些 factory 的 `REGISTRY` dict。

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

设置风险大小和保护方式。

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # 盈利 N pip 后移至保本位
    be_plus_pips: float | None = None      # 保本位 + N pip
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### 现成 preset / 风险配置

| 名称 | 源文件 | 说明 |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`。 |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | 止损距离较紧的 scalping 风险配置。 |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | 止损距离较宽的 swing 风险配置。 |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### 基于 ATR 和交易时段的风险设置

* **`risk_atr.py`** — 构建一个止损距离随近期波动率（ATR）变化的 `RiskPreset`。
* **`risk_session.py`** — 根据交易时段调整风险（例如在流动性较低的时段采用更紧的设置）。

---

## 创建自己的 preset

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="我的策略")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 另请参阅

* [Strategies — 总览](../Strategies.Master.Overview.md)
* [市价单一次入场](../Orchestrators_EN/MarketOneShot.md) · [Bracket + 移动止损](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — 风险仓位计算](../../MT4Sugar/4.%20Risk_Sizing.md)
