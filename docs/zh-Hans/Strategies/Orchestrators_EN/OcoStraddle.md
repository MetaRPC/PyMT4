# OCO 双向突破

> 双向突破策略：在价格上方设置 **buy-stop、下方设置 sell-stop**；一方触发后，取消另一方（OCO）。

* **源文件：**`Strategy/orchestrator/oco_straddle.py`
* **入口：**`run_oco_straddle(service, strategy, risk, ...)`
* **演示：**`examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## 功能

1. 在当前价格上方 `offset_pips` 处设置 **buy stop**，并在下方相同距离设置 **sell stop**；两笔订单分别带有 bracket。
2. 最多等待 `timeout_s`。任一方向触发后，**取消另一笔**挂单。
3. 根据 `risk_mode` 计算每一笔订单的手数（`"per_leg_full"` 表示每一笔都承担完整风险）。
4. 返回 `dict` 结果。

适用于捕捉任一方向的突破行情，例如新闻发布或盘整结束时。

---

## 签名

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # 两笔 stop 与当前价格的距离
    timeout_s: int = 1200,              # 等待突破的最长时间
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## 示例

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> 突发行情中的滑点可能导致两边订单短暂地都被触发；任一订单成交后，orchestrator 会尽快取消另一笔。

---

## 📚 另请参阅

* [Strategies — 总览](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [挂单 Bracket](./PendingBracket.md)
