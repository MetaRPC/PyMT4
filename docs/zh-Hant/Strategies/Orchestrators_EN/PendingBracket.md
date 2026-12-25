# 掛單 Bracket

> 在指定價格掛出帶自動 SL/TP bracket 的掛單，然後等待成交。

* **原始檔：** `Strategy/orchestrator/pending_bracket.py`
* **進入點：** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **示範：** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## 功能

1. 在 `strategy.entry_price` 掛出一筆**掛單**（limit/stop），並依風險 preset
   加上 bracket。
2. 最多等待 `timeout_s`，直到訂單成交。
3. 傳回 `dict` 結果（已成交／仍為掛單／已逾時）。

適合「先設好價格，等市場走到你這裡」的進場方式。

---

## 簽章

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # 等待成交的最長時間
) -> dict
```

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `svc` | `MT4Service` | 已連線的 service。 |
| `strategy` | `StrategyPreset` | `use_market=False`，並設定 `entry_price`（掛單價格）、`lots`、`magic`。 |
| `risk` | `RiskPreset` | bracket 使用的 `sl_pips` / `tp_pips`。 |
| `timeout_s` | `int` | 經過這麼多秒後取消／停止等待。 |

---

## 範例

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # 在市價下方約 30 pip 掛 BUY LIMIT

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("結果鍵：", list(result.keys()))
```

> 短時間示範中，limit 通常不會成交——請使用較短的 `timeout_s`，並在結束後用 [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md) 清理掛單。

---

## 📚 另請參閱

* [策略 — 總覽](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [市價單一次進場](./MarketOneShot.md) · [OCO 雙向突破](./OcoStraddle.md)
