# Strategy — 全体概要

> PyMT4に含まれる**orchestrator**と**preset**の概要、選び方、各仕様へのリンクをまとめています。

---

## ⚠️ 学習・デモ専用

ここで紹介するorchestratorとpresetは**デモ用の例**です。独自のstrategyを作るためのtemplateであり、本番環境で使う取引systemではありません。

- ロジックは簡略化されており、portfolio全体のリスク管理や経済calendarとの連携はありません。
- **demo口座専用です。** コードを確認し、demo口座で試してください。live環境での利用を検討する前に、独自のリスク管理を加えてください。
- 取引には大きな損失のリスクがあります。判断と結果は利用者の責任です。

実装はrepositoryの`Strategy/orchestrator/`と`Strategy/presets/`にあり、[`MT4Service`](../MT4Service/MT4Service.Overview.md)／[`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)を使って実行します。番号付きexample `11`～`16`で試せます。

---

## 🚦 Orchestrator

各orchestratorは`async def run_*(service, strategy, risk, ...)`形式のcoroutineです。
[`StrategyPreset`](./Presets/Presets.md#strategypreset)（何をどこで発注するか）と
[`RiskPreset`](./Presets/Presets.md#riskpreset)（どの程度のリスクを取り、どう保護するか）を受け取り、
結果を`dict`で返します。

| Orchestrator | entry method | 内容 | 実行例 |
|--------------|-------|--------------|------|
| **[成行注文の一括発注](./Orchestrators_EN/MarketOneShot.md)** | `run_market_one_shot` | SL／TPを自動設定して成行注文を発注します。 | `python main.py market` (11) |
| **[Bracket + trailing stop](./Orchestrators_EN/BracketTrailing.md)** | `run_bracket_with_trailing_activation` | bracket付きで発注し、利益が一定幅に達するとtrailing stopを開始します。 | `python main.py trailing` (12) |
| **[Grid DCA（共通SL）](./Orchestrators_EN/GridDCA.md)** | `run_grid_dca_common_sl` | 複数の平均化注文に1つの共通stop-lossを適用します。 | `python main.py grid` (13) |
| **[OCO両建てブレイクアウト](./Orchestrators_EN/OcoStraddle.md)** | `run_oco_straddle` | 上にBuy stop、下にSell stopを置き、一方が発動したらもう一方を取り消します。 | `python main.py oco` (14) |
| **[指値注文とbracket](./Orchestrators_EN/PendingBracket.md)** | `run_pending_bracket` | bracket付きの指値注文を置き、約定を待ちます。 | `python main.py pending` (15) |

---

## 🎛️ Preset

2つの小さなdataclassで各orchestratorを設定します（**[Preset](./Presets/Presets.md)**を参照）。

* **`StrategyPreset`** — `symbol`、`use_market`、`entry_price`、`lots`、`magic`、`deviation_pips`、`comment`。
* **`RiskPreset`** — `risk_percent`、`sl_pips`、`tp_pips`、`trailing_pips`、`be_trigger_pips`、`be_plus_pips`。

すぐ使えるpresetとfactoryも用意されています。`MarketEURUSD`、`LimitEURUSD(price)`、`BreakoutBuy(...)`、`Conservative`、リスクprofile（`ScalperEURUSD()`、`SwingEURUSD()`）、シンボル別factory（`strategy_symbols`）、ATR／sessionに基づくリスク設定があります。example `16`（`python main.py presets`）ですべて表示できます。

---

## 🔌 使用例（Python async／await）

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

## 🧭 Orchestratorの選び方

* **保護設定付きで簡単に発注する** → [成行注文の一括発注](./Orchestrators_EN/MarketOneShot.md)
* **利益が伸びる間は保有を続ける** → [Bracketとtrailing stop](./Orchestrators_EN/BracketTrailing.md)
* **レンジ内で段階的に建てる** → [Grid DCA](./Orchestrators_EN/GridDCA.md)
* **どちらの方向へのbreakoutも捉える** → [OCO straddle](./Orchestrators_EN/OcoStraddle.md)
* **指定価格でbracket付き注文を待機させる** → [指値注文とbracket](./Orchestrators_EN/PendingBracket.md)

---

## 📖 関連ドキュメント

* [MT4Account — 全体概要](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Service — 概要](../MT4Service/MT4Service.Overview.md)
* [MT4Sugar — 全体概要](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [gRPCストリーム管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md) · [UserCode sandbox](../All_Guides/USERCODE_SANDBOX_GUIDE.md)

---

*安全に取引し、読みやすいコードを書き、発注した注文は必ず後片付けしてください。*
