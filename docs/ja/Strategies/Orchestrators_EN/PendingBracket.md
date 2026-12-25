# 指値注文とbracket

> 指定価格にSL／TPのbracket付き指値注文を置き、約定を待ちます。

* **実装ファイル：** `Strategy/orchestrator/pending_bracket.py`
* **実行関数：** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **デモ：** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## 動作

1. `strategy.entry_price`に、risk presetから設定したbracket付きの**指値注文**（limit／stop）を発注します。
2. 注文が約定するまで最大`timeout_s`待機します。
3. 約定済み／待機中／timeoutの結果を`dict`で返します。

価格を指定し、市場価格がその価格に達するまで待つentryに使います。

---

## シグネチャ

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # 約定を待つ時間
) -> dict
```

| 引数 | 型 | 説明 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 接続済みのservice。 |
| `strategy` | `StrategyPreset` | `use_market=False`と`entry_price`（指値価格）、`lots`、`magic`を設定します。 |
| `risk` | `RiskPreset` | bracket用の`sl_pips`／`tp_pips`。 |
| `timeout_s` | `int` | 指定した秒数が経過すると注文を取り消し、待機を終了します。 |

---

## 使用例

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # 現在価格より約30 pips下のBUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("結果のkey:", list(result.keys()))
```

> 短時間のdemoでは、通常limit注文は約定しないことがあります。短めの`timeout_s`を指定し、終了後に[`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md)で指値注文を削除してください。

---

## 📚 関連項目

* [Strategy — 全体概要](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [成行注文の一括発注](./MarketOneShot.md) · [OCO straddle](./OcoStraddle.md)
