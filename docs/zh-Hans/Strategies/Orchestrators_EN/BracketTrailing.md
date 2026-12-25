# Bracket + 启用移动止损

> 入场时设置 SL/TP bracket；只有交易盈利达到一定幅度后才会**启用移动止损**。

* **源文件：**`Strategy/orchestrator/bracket_trailing_activation.py`
* **入口：**`run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **演示：**`examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## 功能

1. 根据 `StrategyPreset` 以市价单或挂单入场，并设置 bracket。
2. 轮询持仓的 pip 盈利。
3. 当盈利达到 `activate_trailing_at_pips` 时，启用移动止损；止损距离为 `trailing_distance_pips`（未指定时使用 `risk.trailing_pips`），并按 `trailing_step_pips` 的步长移动。
4. 返回 `dict` 结果。

使用此方法可保护已有盈利并让盈利订单继续运行，而无需从第一个 pip 开始移动止损。

---

## 签名

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" 或 "sell"
    activate_trailing_at_pips: float = 12.0,        # 启用移动止损所需的盈利 pip 数
    trailing_distance_pips: float | None = None,    # 移动距离；默认使用 rp.trailing_pips
    trailing_step_pips: float = 1.0,                # 移动步长
    wait_fill_timeout_s: int = 1200,                # 等待挂单成交的超时时间
    max_spread_pips: float | None = None,           # 可选的 Spread 限制
    poll_interval_s: float = 1.0,                   # 盈利轮询间隔
) -> dict
```

---

## 示例

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # 盈利达到 12 pip 后开始移动止损
    trailing_step_pips=1,
)
```

> 移动止损通过 MT4Sugar 的 [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) 实现；bracket 的 SL/TP 来自 `RiskPreset`。

---

## 📚 另请参阅

* [Strategies — 总览](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [市价单一次入场](./MarketOneShot.md) · [挂单 Bracket](./PendingBracket.md)
