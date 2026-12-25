# OCO 雙向突破

> 雙向突破：在價格**上方掛 buy-stop、下方掛 sell-stop**；一方觸發後，取消另一方（OCO）。

* **原始檔：** `Strategy/orchestrator/oco_straddle.py`
* **進入點：** `run_oco_straddle(service, strategy, risk, ...)`
* **示範：** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## 功能

1. 在目前價格上方 `offset_pips` 掛出 **buy stop**，並在下方 `offset_pips` 掛出
   **sell stop**，各自帶有自己的 bracket。
2. 最多等待 `timeout_s`。任一側觸發後，**取消對側**掛單。
3. 依 `risk_mode` 計算每一腿的手數（`"per_leg_full"` = 每一腿承擔完整風險）。
4. 傳回 `dict` 結果。

用來捕捉任一方向的突破（例如新聞前後或盤整結束時）。

---

## 簽章

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # 兩側 stop 與價格的上下距離
    timeout_s: int = 1200,              # 等待突破的最長時間
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## 範例

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> 快速突破時的滑價可能讓兩腿短暫同時觸發——任一腿成交後，orchestrator 會立刻取消落敗的那一腿。

---

## 📚 另請參閱

* [策略 — 總覽](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [掛單 Bracket](./PendingBracket.md)
