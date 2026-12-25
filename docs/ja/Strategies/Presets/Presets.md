# Strategy presetとrisk preset

> orchestratorを設定する2つのdataclassと、すぐ使えるpresetおよびfactoryを紹介します。

* **定義ファイル：** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **デモ：** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

orchestratorには、`StrategyPreset`（何をどこで発注するか）と`RiskPreset`（どの程度のリスクを取り、どう保護するか）を1つずつ渡します。

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

何をどこで発注するかを指定します。

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # Trueなら成行、Falseなら指値（entry_priceが必要）
    entry_price: float | None = None    # 指値価格
    lots: float | None = None           # Noneならリスクに基づきロット数を計算
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### 既製preset／factory（`strategy.py`）

| 名前 | 内容 |
|------|-------------|
| `MarketEURUSD` | EURUSDの成行注文preset（magic 777）。 |
| `LimitEURUSD(price)` | EURUSDを`price`で発注するBUY／SELL LIMIT。 |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | breakout用の注文preset。 |

### シンボル別factory（`strategy_symbols.py`）

複数のinstrumentに対応したlimit／breakout factoryです。`LimitGBPUSD(price)`、`LimitXAUUSD(price)`、
`BreakoutGBPUSD`、`BreakoutXAUUSD`などがあり、`REGISTRY` dictからも参照できます。

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

リスク量とポジションの保護方法を指定します。

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N pipsの利益後にbreak-evenへ移動
    be_plus_pips: float | None = None      # break-even + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### 既製preset／profile

| 名前 | 定義ファイル | 説明 |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`。 |
| `ScalperEURUSD()`／`ScalperXAUUSD()` | `risk_profiles.py` | SL／TP幅を小さくしたscalping向けrisk profile。 |
| `SwingEURUSD()`／`SwingXAUUSD()` | `risk_profiles.py` | SL／TP幅を広く取るswing向けrisk profile。 |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR／sessionに基づくリスク

* **`risk_atr.py`** — 直近のvolatility（ATR）に応じてstop幅を調整し、`RiskPreset`を作成します。
* **`risk_session.py`** — 取引sessionに応じてリスクを調整します（例：流動性の低い時間帯はリスクを抑えます）。

---

## 独自presetを作成

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="独自strategy")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 関連項目

* [Strategy — 全体概要](../Strategies.Master.Overview.md)
* [成行注文の一括発注](../Orchestrators_EN/MarketOneShot.md) · [Bracketとtrailing stop](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — リスクに基づくロット計算](../../MT4Sugar/4.%20Risk_Sizing.md)
