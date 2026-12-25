# 策略與風險預設

> 用來設定每個 orchestrator 的兩個小型 dataclass，以及現成的 preset 與 factory。

* **原始檔：** `Strategy/presets/`（`strategy.py`、`risk.py`、`risk_profiles.py`、`risk_atr.py`、`risk_session.py`、`strategy_symbols.py`）
* **示範：** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orchestrator 接收一個 `StrategyPreset`（交易什麼／在哪裡進場）與一個 `RiskPreset`
（承擔多少風險／如何保護）：

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

交易什麼以及在哪裡進場。

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = 市價，False = 掛單（需要 entry_price）
    entry_price: float | None = None    # 掛單價格
    lots: float | None = None           # None -> 依風險計算手數
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### 現成項目／factory（`strategy.py`）

| 名稱 | 說明 |
|------|-------------|
| `MarketEURUSD` | EURUSD 市價 preset（magic 777）。 |
| `LimitEURUSD(price)` | 在 `price` 掛出 EURUSD 的 BUY/SELL LIMIT。 |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | 突破型掛單 preset。 |

### 依商品建立的 factory（`strategy_symbols.py`）

為多種商品提供 limit／breakout factory——`LimitGBPUSD(price)`、`LimitXAUUSD(price)`、
`BreakoutGBPUSD`、`BreakoutXAUUSD`……以及收錄它們的 `REGISTRY` dict。

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

承擔多少風險，以及如何保護。

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # 獲利 N pip 後移至損益兩平
    be_plus_pips: float | None = None      # 損益兩平 + N pip
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### 現成項目／風險設定檔

| 名稱 | 原始檔 | 說明 |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`。 |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | 停損較緊的當沖風險設定檔。 |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | 停損較寬的波段風險設定檔。 |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### 依 ATR 與交易時段計算的風險

* **`risk_atr.py`** — 建立停損距離隨近期波動率（ATR）縮放的 `RiskPreset`。
* **`risk_session.py`** — 依交易時段調整風險（例如在流動性較低的時段採用較緊的設定）。

---

## 建立你自己的 preset

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="我的策略")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 另請參閱

* [策略 — 總覽](../Strategies.Master.Overview.md)
* [市價單一次進場](../Orchestrators_EN/MarketOneShot.md) · [Bracket + 移動停損](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — 風險部位計算](../../MT4Sugar/4.%20Risk_Sizing.md)
