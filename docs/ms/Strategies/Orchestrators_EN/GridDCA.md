# Grid DCA (SL bersama)

> Grid kemasukan purata (DCA) yang semuanya berkongsi **satu stop-loss bersama**.

* **Sumber:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **Titik masuk:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## Apa yang dilakukannya

1. Meletakkan tangga `steps` pesanan pending, berjarak `step_pips`, daripada `base_price`
   (harga tengah jika `None`), dalam arah `side`.
2. Apabila kaki diisi (sekurang-kurangnya `arm_when_filled_at_least`), ia mengurus **satu stop-loss bersama**
   yang berlabuh mengikut `sl_anchor`.
3. Membahagikan risiko merentas grid (`risk_mode="split_total"`) atau merisikokan setiap kaki sepenuhnya
   (`"per_leg_full"`).
4. Memulangkan hasil `dict`.

Gunakan ini untuk memuratakan ke dalam pergerakan dengan satu sampul risiko yang terkawal — paling sesuai dalam julat / pulangan kepada min.

---

## Tandatangan

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> harga tengah
    arm_when_filled_at_least: int = 1,       # urus SL bersama selepas N pengisian
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # jumlah risiko apabila dibahagikan
    # ... tombol penalaan lanjut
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

> ⚠️ Grid meningkatkan pendedahan apabila lebih banyak kaki diisi, kerana setiap pengisian menambah risiko terbuka — kekalkan `steps` pada tahap sederhana dan SL bersama yang ketat.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending Bracket](./PendingBracket.md)
