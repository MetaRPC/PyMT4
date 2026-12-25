# Grid DCA (SL bersama)

> Grid entri averaging (DCA) yang semuanya berbagi **satu stop-loss bersama**.

* **Sumber:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **Titik masuk:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## Apa yang dilakukannya

1. Menempatkan tangga `steps` order pending, berjarak `step_pips`, dari `base_price`
   (harga mid jika `None`), ke arah `side`.
2. Saat kaki terisi (setidaknya `arm_when_filled_at_least`), orkestrator mengelola **satu stop-loss bersama**
   yang dijangkar sesuai `sl_anchor`.
3. Membagi risiko di seluruh grid (`risk_mode="split_total"`) atau mempertaruhkan setiap kaki secara penuh
   (`"per_leg_full"`).
4. Mengembalikan hasil `dict`.

Gunakan ini untuk merata-rata masuk ke suatu pergerakan dengan satu batas risiko yang terkendali — paling cocok di rentang / mean-reversion.

---

## Tanda Tangan

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> harga mid
    arm_when_filled_at_least: int = 1,       # kelola SL bersama setelah N pengisian
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # risiko total saat membagi
    # ... parameter penyetelan lainnya
) -> dict
```

---

## Contoh

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ Grid meningkatkan eksposur saat lebih banyak kaki terisi — batasi `steps` dan jaga SL bersama tetap ketat.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending Bracket](./PendingBracket.md)
