# Grid DCA（共用 SL）

> 一組攤平（DCA）進場的網格，全部共用**同一個停損**。

* **原始檔：** `Strategy/orchestrator/grid_dca_common_sl.py`
* **進入點：** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **示範：** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## 功能

1. 從 `base_price`（若為 `None` 則用中間價）起，沿 `side` 方向掛出 `steps` 筆掛單，
   彼此相隔 `step_pips`。
2. 隨著各腿成交（至少達到 `arm_when_filled_at_least`），依 `sl_anchor` 錨定並管理
   **一個共用停損**。
3. 將風險分攤到整個網格（`risk_mode="split_total"`），或讓每一腿承擔完整風險
   （`"per_leg_full"`）。
4. 傳回 `dict` 結果。

適合在有單一、可控風險邊界的前提下，對一段走勢進行攤平——最適合區間／均值回歸行情。

---

## 簽章

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> 中間價
    arm_when_filled_at_least: int = 1,       # 至少成交 N 筆後開始管理共用 SL
    sl_anchor: str = "lowest_leg",           # "lowest_leg"（BUY）／"highest_leg"（SELL）
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # 分攤時的總風險
    # ... 其他調節參數
) -> dict
```

---

## 範例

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

> ⚠️ 隨著更多腿成交，網格曝險會增加——請把 `steps` 控制在適度範圍，並把共用 SL 設緊。

---

## 📚 另請參閱

* [策略 — 總覽](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [OCO 雙向突破](./OcoStraddle.md) · [掛單 Bracket](./PendingBracket.md)
