# 策略 — 總覽

> 用一頁快速掌握：PyMT4 隨附的現成 **orchestrator** 與 **preset**、如何挑選，以及各規格的連結。

---

## ⚠️ 僅供教學與示範

此處的 orchestrator 與 preset 都是**示範範例**——用來建構你自己策略的範本，並非可直接上線的交易系統。

- 邏輯經過簡化，沒有投資組合層級的風險控管，也未整合經濟日曆。
- **僅限模擬帳戶。** 先研讀程式碼、在模擬帳戶測試，並在考慮任何實盤之前加入你自己的風險管理。
- 交易涉及重大虧損風險；你須對自己的決策負責。

它們位於儲存庫的 `Strategy/orchestrator/` 與 `Strategy/presets/`，並由 [`MT4Service`](../MT4Service/MT4Service.Overview.md) / [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) 驅動。編號 `11`–`16` 的範例會執行它們。

---

## 🚦 Orchestrator

每個 orchestrator 都是單一的 `async def run_*(service, strategy, risk, ...)` 協程，
接收 [`StrategyPreset`](./Presets/Presets.md#strategypreset)（交易什麼／在哪裡進場）與
[`RiskPreset`](./Presets/Presets.md#riskpreset)（承擔多少風險／如何保護），並傳回
`dict` 結果。

| Orchestrator | 進入點 | 功能 | 示範 |
|--------------|-------|--------------|------|
| **[市價單一次進場](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | 開立市價訂單，並自動加上 SL/TP bracket。 | `python main.py market`（11） |
| **[Bracket + 移動停損](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | 帶 bracket 進場；價格獲利達到足夠幅度後才啟用移動停損。 | `python main.py trailing`（12） |
| **[Grid DCA（共用 SL）](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | 一組攤平進場的網格，共用同一個停損。 | `python main.py grid`（13） |
| **[OCO 雙向突破](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | 上方 buy-stop + 下方 sell-stop；一方觸發後取消另一方（突破）。 | `python main.py oco`（14） |
| **[掛單 Bracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | 掛出帶自動 bracket 的掛單，並等待成交。 | `python main.py pending`（15） |

---

## 🎛️ Preset

兩個小型 dataclass 用來設定每個 orchestrator（見 **[Preset](./Presets/Presets.md)**）：

* **`StrategyPreset`** — `symbol`、`use_market`、`entry_price`、`lots`、`magic`、`deviation_pips`、`comment`。
* **`RiskPreset`** — `risk_percent`、`sl_pips`、`tp_pips`、`trailing_pips`、`be_trigger_pips`、`be_plus_pips`。

專案也隨附現成 preset 與 factory——`MarketEURUSD`、`LimitEURUSD(price)`、`BreakoutBuy(...)`、`Conservative`、風險設定檔（`ScalperEURUSD()`、`SwingEURUSD()`）、依商品建立的 factory（`strategy_symbols`），以及依 ATR 與交易時段計算的風險。範例 `16`（`python main.py presets`）會全部印出。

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

## 🧭 該選哪個 orchestrator？

* **簡單進場並加上保護** → [市價單一次進場](./Orchestrators_EN/MarketOneShot.md)
* **讓獲利單繼續跑** → [Bracket + 移動停損](./Orchestrators_EN/BracketTrailing.md)
* **在區間內攤平加碼** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **雙向交易突破** → [OCO 雙向突破](./Orchestrators_EN/OcoStraddle.md)
* **在指定價格掛單並加上 bracket** → [掛單 Bracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 相關文件

* [MT4Account — 總覽](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — 概覽](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — 總覽](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPC 串流管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode 沙箱](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*謹慎交易，保持程式碼整潔——並務必平倉你所開立的部位。*
