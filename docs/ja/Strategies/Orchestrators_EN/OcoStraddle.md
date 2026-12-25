# OCO straddle（breakout）

> 現在価格の**上にbuy stop、下にsell stop**を置く双方向breakout strategyです。一方が約定すると、もう一方を取り消します（OCO）。

* **実装ファイル：** `Strategy/orchestrator/oco_straddle.py`
* **実行関数：** `run_oco_straddle(service, strategy, risk, ...)`
* **デモ：** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## 動作

1. 現在価格の`offset_pips`上に**buy stop**、同じ幅だけ下側に**sell stop**をbracket付きで置きます。
2. 最大`timeout_s`まで待機します。一方が発動すると、反対側の指値注文を**取り消します**。
3. `risk_mode`に従って各注文のロット数を決めます（`"per_leg_full"`なら各注文に全リスクを割り当てます）。
4. 結果を`dict`で返します。

news発表時や持ち合いの後など、どちらに価格が抜けてもbreakoutを捉えたい場合に使います。

---

## シグネチャ

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # stop注文と現在価格の距離
    timeout_s: int = 1200,              # breakoutを待つ時間
    risk_mode: str = "per_leg_full",    # "per_leg_full"または"split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## 使用例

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

> 急なbreakoutではslippageにより、両方の注文が一時的に約定する場合があります。一方の約定を検知すると、orchestratorはもう一方をすぐに取り消します。

---

## 📚 関連項目

* [Strategy — 全体概要](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [指値注文とbracket](./PendingBracket.md)
