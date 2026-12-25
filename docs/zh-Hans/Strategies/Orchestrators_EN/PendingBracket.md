# 挂单 Bracket

> 在指定价格创建带自动 SL/TP bracket 的挂单，然后等待成交。

* **源文件：**`Strategy/orchestrator/pending_bracket.py`
* **入口：**`run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **演示：**`examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## 功能

1. 在 `strategy.entry_price` 设置一笔**挂单**（limit/stop），并根据 risk preset 添加 bracket。
2. 最多等待 `timeout_s`，直到订单成交。
3. 返回 `dict` 结果，说明订单已成交、仍为挂单或等待超时。

如果你希望“设置目标价格，然后等市场到达该价位”，可使用此方法。

---

## 签名

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # 等待成交的最长时间
) -> dict
```

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 已连接的 service。 |
| `strategy` | `StrategyPreset` | `use_market=False`，设置 `entry_price`（挂单价格）、`lots` 和 `magic`。 |
| `risk` | `RiskPreset` | bracket 使用的 `sl_pips` / `tp_pips`。 |
| `timeout_s` | `int` | 等待指定秒数后取消/停止等待。 |

---

## 示例

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # 在当前市场价格下方约 30 pip 设置 BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("结果字段：", list(result.keys()))
```

> 短时间演示中，limit 通常不会成交；请将 `timeout_s` 设短一些，并在结束后使用 [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) 清理挂单。

---

## 📚 另请参阅

* [Strategies — 总览](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [市价单一次入场](./MarketOneShot.md) · [OCO 双向突破](./OcoStraddle.md)
