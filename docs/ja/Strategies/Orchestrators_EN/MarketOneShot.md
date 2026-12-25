# 成行注文を一括発注

> SL／TPのbracketを自動設定して成行注文を発注する、最もシンプルなorchestratorです。

* **実装ファイル：** `Strategy/orchestrator/market_one_shot.py`
* **実行関数：** `run_market_one_shot(service, strategy, risk) -> dict`
* **デモ：** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## 動作

1. `StrategyPreset`（symbol、lots、magic）と`RiskPreset`（pip単位のSL／TP）を読み込みます。
2. MT4Sugarを使って**成行注文**を発注します。
3. risk presetのpip値に基づくstop-lossとtake-profitをbracketとして設定します。
4. 発注した注文の情報を含む結果を`dict`で返します。

SL／TPを設定した成行注文を1回のcallで発注したい場合に使います。

---

## シグネチャ

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 接続済みのservice（内部では`service.sugar`を使います）。 |
| `strategy` | `StrategyPreset` | `symbol`、`lots`、`magic`、`deviation_pips`、`comment`。`use_market=True`を指定します。 |
| `risk` | `RiskPreset` | `risk_percent`、`sl_pips`、`tp_pips`（ロット計算とbracket用）。 |

**戻り値：** orchestratorが返すticketなどを含む`dict`です。

---

## 使用例

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("結果のkey:", list(result.keys()))
```

> `StrategyPreset`で`lots`を省略すると、MT4Sugarの`calc_lot_by_risk`が`risk_percent`と`sl_pips`からロット数を計算します。

---

## 📚 関連項目

* [Strategy — 全体概要](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Bracketとtrailing stop](./BracketTrailing.md) · [指値注文とbracket](./PendingBracket.md)
