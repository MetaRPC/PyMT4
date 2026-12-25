# 市价单一次入场

> 开立市价单并自动设置 SL/TP bracket——最简单的 orchestrator。

* **源文件：**`Strategy/orchestrator/market_one_shot.py`
* **入口：**`run_market_one_shot(service, strategy, risk) -> dict`
* **演示：**`examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## 功能

1. 读取 `StrategyPreset`（品种、手数、magic）和 `RiskPreset`（以 pip 表示的 SL/TP）。
2. 通过 MT4Sugar 开立**市价单**。
3. 添加 bracket——根据 risk preset 中的 pip 距离计算止损和止盈。
4. 返回描述已开立订单/执行结果的 `dict`。

如果你只需一次调用创建带保护的市价单，可使用此方法。

---

## 签名

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| 参数 | 类型 | 说明 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 已连接的 service（也可在内部使用 `service.sugar`）。 |
| `strategy` | `StrategyPreset` | `symbol`、`lots`、`magic`、`deviation_pips`、`comment`；`use_market=True`。 |
| `risk` | `RiskPreset` | `risk_percent`、`sl_pips`、`tp_pips`——用于计算手数和 bracket。 |

**返回：**描述执行结果的 `dict`（包括 ticket 以及 orchestrator 返回的其他键）。

---

## 示例

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("结果字段：", list(result.keys()))
```

> 如果 `StrategyPreset` 未提供 `lots`，可通过 `risk_percent` + `sl_pips` 使用 MT4Sugar 的 `calc_lot_by_risk` 计算手数。

---

## 📚 另请参阅

* [Strategies — 总览](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Bracket + 移动止损](./BracketTrailing.md) · [挂单 Bracket](./PendingBracket.md)
