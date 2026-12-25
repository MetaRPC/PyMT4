# Bracket + 移動停損啟用

> 進場時加上 SL/TP bracket；只有在交易獲利達到足夠幅度後，**移動停損才會啟用**。

* **原始檔：** `Strategy/orchestrator/bracket_trailing_activation.py`
* **進入點：** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **示範：** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## 功能

1. 依 `StrategyPreset` 開立訂單（市價或掛單），並加上 bracket。
2. 輪詢部位以 pip 計的獲利。
3. 當獲利達到 `activate_trailing_at_pips` 時，以
   `trailing_distance_pips` **啟用**移動停損（未指定時改用 `risk.trailing_pips`），並依
   `trailing_step_pips` 的步長移動。
4. 傳回 `dict` 結果。

用它來保護已有獲利，並讓獲利單繼續跑，而不必從第一個 pip 就開始移動停損。

---

## 簽章

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" 或 "sell"
    activate_trailing_at_pips: float = 12.0,        # 啟用移動停損前所需的獲利
    trailing_distance_pips: float | None = None,    # 移動距離；未指定時改用 rp.trailing_pips
    trailing_step_pips: float = 1.0,                # 移動步長
    wait_fill_timeout_s: int = 1200,                # 等待掛單成交的逾時
    max_spread_pips: float | None = None,           # 可選的點差防護
    poll_interval_s: float = 1.0,                   # 獲利輪詢週期
) -> dict
```

---

## 範例

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # 獲利達 +12 pip 後開始移動停損
    trailing_step_pips=1,
)
```

> 移動停損使用 MT4Sugar 的 [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md)；bracket 的 SL/TP 來自 `RiskPreset`。

---

## 📚 另請參閱

* [策略 — 總覽](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [市價單一次進場](./MarketOneShot.md) · [掛單 Bracket](./PendingBracket.md)
