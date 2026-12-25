# Grid DCA（共通SL）

> 複数の平均化（DCA）注文に**1つの共通stop-loss**を適用するgrid strategyです。

* **実装ファイル：** `Strategy/orchestrator/grid_dca_common_sl.py`
* **実行関数：** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **デモ：** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## 動作

1. `base_price`（`None`の場合はmid price）から`side`方向に、`step_pips`間隔で`steps`件の指値注文を並べます。
2. `arm_when_filled_at_least`件以上の注文が約定すると、`sl_anchor`に基づいて**共通stop-loss**を管理します。
3. リスクをgrid全体で分割する（`risk_mode="split_total"`）か、各注文に全リスクを割り当てます（`"per_leg_full"`）。
4. 結果を`dict`で返します。

リスク全体をまとめて管理しながら、段階的にポジションを作る方法です。range相場やmean-reversionを狙うstrategyに向いています。

---

## シグネチャ

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # Noneの場合はmid price
    arm_when_filled_at_least: int = 1,       # N件約定後に共通SLの管理を開始
    sl_anchor: str = "lowest_leg",           # "lowest_leg"（BUY）／"highest_leg"（SELL）
    risk_mode: str = "split_total",          # "split_total"または"per_leg_full"
    risk_total_percent: float | None = None, # 分割時の合計リスク
    # ... 追加の調整用引数
) -> dict
```

---

## 使用例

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

> ⚠️ 約定した注文が増えるほどexposureが大きくなります。`steps`を増やしすぎず、共通SLを適切に設定してください。

---

## 📚 関連項目

* [Strategy — 全体概要](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [OCO straddle](./OcoStraddle.md) · [指値注文とbracket](./PendingBracket.md)
