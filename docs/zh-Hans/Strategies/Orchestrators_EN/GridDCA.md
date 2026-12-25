# Grid DCA（共用 SL）

> 创建一组分层加仓（DCA）订单，并让所有订单共用**一个止损**。

* **源文件：**`Strategy/orchestrator/grid_dca_common_sl.py`
* **入口：**`run_grid_dca_common_sl(service, strategy, risk, ...)`
* **演示：**`examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## 功能

1. 从 `base_price`（未指定时使用中间价）开始，按 `side` 方向创建 `steps` 笔挂单；相邻订单相隔 `step_pips`。
2. 当成交的订单达到 `arm_when_filled_at_least` 笔后，根据 `sl_anchor` 设置并管理**一个共用止损**。
3. 可将风险分摊到整个网格（`risk_mode="split_total"`），也可让每一笔订单分别承担完整风险（`"per_leg_full"`）。
4. 返回 `dict` 结果。

适用于在区间/均值回归行情中逐步建仓，并通过一个统一的风险边界控制整体风险。

---

## 签名

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> 中间价
    arm_when_filled_at_least: int = 1,       # 至少成交 N 笔后开始管理共用 SL
    sl_anchor: str = "lowest_leg",           # "lowest_leg"（BUY）/ "highest_leg"（SELL）
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # 分摊时的总风险百分比
    # ... 其他调节参数
) -> dict
```

---

## 示例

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

> ⚠️ 随着更多订单成交，网格的总敞口会增加；请控制 `steps` 数量，并合理设置共用 SL。

---

## 📚 另请参阅

* [Strategies — 总览](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [OCO 双向突破](./OcoStraddle.md) · [挂单 Bracket](./PendingBracket.md)
