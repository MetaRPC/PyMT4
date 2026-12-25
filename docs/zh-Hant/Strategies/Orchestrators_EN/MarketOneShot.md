# 市價單一次進場

> 開立市價訂單並自動加上 SL/TP bracket——最簡單的 orchestrator。

* **原始檔：** `Strategy/orchestrator/market_one_shot.py`
* **進入點：** `run_market_one_shot(service, strategy, risk) -> dict`
* **示範：** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## 功能

1. 讀取 `StrategyPreset`（商品、手數、magic）與 `RiskPreset`（以 pip 表示的 sl/tp）。
2. 透過 MT4Sugar 開立**市價**訂單。
3. 加上 bracket——依風險 preset 的 pip 距離計算停損與停利。
4. 傳回描述已開立訂單／結果的 `dict`。

當你只想用一次呼叫完成帶保護的市價進場時，可使用此方法。

---

## 簽章

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 已連線的 service（內部也會使用 `service.sugar`）。 |
| `strategy` | `StrategyPreset` | `symbol`、`lots`、`magic`、`deviation_pips`、`comment`。`use_market=True`。 |
| `risk` | `RiskPreset` | `risk_percent`、`sl_pips`、`tp_pips`——手數計算與 bracket。 |

**傳回：** 含結果的 `dict`（ticket 以及 orchestrator 回報的鍵）。

---

## 範例

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("結果鍵：", list(result.keys()))
```

> 若 `StrategyPreset` 省略 `lots`，可透過 MT4Sugar 的 `calc_lot_by_risk`，依 `risk_percent` + `sl_pips` 計算手數。

---

## 📚 另請參閱

* [策略 — 總覽](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Bracket + 移動停損](./BracketTrailing.md) · [掛單 Bracket](./PendingBracket.md)
