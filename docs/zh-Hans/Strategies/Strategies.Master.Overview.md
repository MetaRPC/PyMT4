# Strategies — 总览

> 快速了解 PyMT4 附带的现成 **orchestrator** 和 **preset**，如何选择和运行，以及各自的说明文档。

---

## ⚠️ 仅供学习和演示

此处的 orchestrator 和 preset 都是**演示示例**，用于帮助你构建自己的策略，并非可直接用于生产环境的交易系统。

- 逻辑经过简化，没有组合级风险控制，也未集成经济日历。
- **仅限模拟账户使用。**请先阅读代码并在模拟账户上测试；考虑实盘前，应添加自己的风险管理。
- 交易存在重大亏损风险；交易决策由你自行负责。

这些代码位于仓库的 `Strategy/orchestrator/` 和 `Strategy/presets/` 目录中，通过 [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) 运行。编号为 `11`–`16` 的示例可启动这些策略。

---

## 🚦 Orchestrator

这五个 orchestrator 位于仓库的 [`examples/4_orchestrators/`](https://github.com/MetaRPC/PyMT4/blob/main/examples/4_orchestrators) 目录中，可通过交互菜单（`examples/main.py`）运行。

每个 orchestrator 都是一个 `async def run_*(service, strategy, risk, ...)` 协程，接收 [`StrategyPreset`](./Presets/Presets.md#strategypreset)（交易什么/在哪里入场）和 [`RiskPreset`](./Presets/Presets.md#riskpreset)（承担多少风险/如何保护），并返回 `dict` 结果。

| Orchestrator | 入口方法 | 功能 | 演示命令 |
|--------------|-------|--------------|------|
| **[市价单一次入场](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | 开立市价单并自动设置 SL/TP bracket。 | `python main.py market`（11） |
| **[Bracket + 移动止损](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | 带 bracket 入场；价格盈利达到指定幅度后启用移动止损。 | `python main.py trailing`（12） |
| **[Grid DCA（共用 SL）](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | 创建多笔分层加仓订单，并共用一个止损。 | `python main.py grid`（13） |
| **[OCO 双向突破](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | 上方设置 buy-stop、下方设置 sell-stop；一方触发后取消另一方。 | `python main.py oco`（14） |
| **[挂单 Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | 创建带自动 bracket 的挂单，并等待成交。 | `python main.py pending`（15） |

---

## 🎛️ Preset

两个轻量 dataclass 用于配置所有 orchestrator（参见 **[Preset](./Presets/Presets.md)**）：

* **`StrategyPreset`** — `symbol`、`use_market`、`entry_price`、`lots`、`magic`、`deviation_pips`、`comment`。
* **`RiskPreset`** — `risk_percent`、`sl_pips`、`tp_pips`、`trailing_pips`、`be_trigger_pips`、`be_plus_pips`。

项目也提供现成 preset 和 factory：`MarketEURUSD`、`LimitEURUSD(price)`、`BreakoutBuy(...)`、`Conservative`、风险配置（`ScalperEURUSD()`、`SwingEURUSD()`）、按品种创建 preset 的 factory（`strategy_symbols`），以及基于 ATR 和交易时段的风险配置。示例 `16`（`python main.py presets`）会打印所有 preset。

---

## 🔌 使用方式（Python async/await）

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
    risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

    result = await run_market_one_shot(service, strategy, risk)
    print(result)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧭 如何选择 orchestrator？

* **简单入场并设置保护** → [市价单一次入场](./Orchestrators_EN/MarketOneShot.md)
* **让盈利订单继续运行** → [Bracket + 移动止损](./Orchestrators_EN/BracketTrailing.md)
* **在区间内分层加仓** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **双向交易突破** → [OCO 双向突破](./Orchestrators_EN/OcoStraddle.md)
* **在指定价格等待挂单成交** → [挂单 Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 相关文档

* [MT4Account — 总览](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — 概览](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — 总览](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC Stream 管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode Sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*谨慎交易，保持代码整洁——и всегда закрывайте открытые вами позиции.*
