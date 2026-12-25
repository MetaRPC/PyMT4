# Bracketとtrailing stopの開始

> SL／TPのbracketを設定して発注し、利益が一定幅まで伸びた後に**trailing stopを開始**します。

* **実装ファイル：** `Strategy/orchestrator/bracket_trailing_activation.py`
* **実行関数：** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **デモ：** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## 動作

1. `StrategyPreset`に応じて成行注文または指値注文をbracket付きで発注します。
2. ポジションの利益をpip単位でpollingします。
3. 利益が`activate_trailing_at_pips`に達すると、`trailing_distance_pips`（未指定時は`risk.trailing_pips`）を使って
   trailing stopを**開始**し、`trailing_step_pips`刻みで追従させます。
4. 処理結果を`dict`で返します。

最初からtrailing stopを有効にするのではなく、一定の含み益が出てから利益を追いたい場合に使います。

---

## シグネチャ

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy"または"sell"
    activate_trailing_at_pips: float = 12.0,        # trailing開始までに必要な利益（pip）
    trailing_distance_pips: float | None = None,    # trailing距離。未指定時はrp.trailing_pipsを使用
    trailing_step_pips: float = 1.0,                # trailingの刻み幅
    wait_fill_timeout_s: int = 1200,                # 指値注文の約定待ちtimeout
    max_spread_pips: float | None = None,           # 任意のSpread上限
    poll_interval_s: float = 1.0,                   # 利益を確認する間隔
) -> dict
```

---

## 使用例

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # 利益が+12 pipsに達したらtrailing開始
    trailing_step_pips=1,
)
```

> trailingにはMT4Sugarの[`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md)を使います。bracketのSL／TPは`RiskPreset`から設定されます。

---

## 📚 関連項目

* [Strategy — 全体概要](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [成行注文の一括発注](./MarketOneShot.md) · [指値注文とbracket](./PendingBracket.md)
