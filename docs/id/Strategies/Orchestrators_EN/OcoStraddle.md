# OCO Straddle (breakout)

> Breakout dua arah: **buy-stop di atas + sell-stop di bawah** harga; ketika salah satu terpicu, yang lain dibatalkan (OCO).

* **Sumber:** `Strategy/orchestrator/oco_straddle.py`
* **Titik masuk:** `run_oco_straddle(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## Apa yang dilakukannya

1. Menempatkan **buy stop** `offset_pips` di atas dan **sell stop** `offset_pips` di bawah
   harga saat ini, masing-masing dengan bracket sendiri.
2. Menunggu hingga `timeout_s`. Saat salah satu sisi terpicu, orkestrator **membatalkan** order pending yang berlawanan.
3. Menentukan ukuran setiap kaki sesuai `risk_mode` (`"per_leg_full"` = risiko penuh pada setiap kaki).
4. Mengembalikan hasil `dict`.

Gunakan ini untuk menangkap breakout ke arah mana pun (misalnya di sekitar berita atau konsolidasi).

---

## Tanda Tangan

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # jarak di atas/bawah harga untuk stop
    timeout_s: int = 1200,              # berapa lama menunggu breakout
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## Contoh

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

> Slippage saat breakout cepat dapat memicu kedua kaki secara singkat — orkestrator membatalkan yang kalah segera setelah salah satu terisi.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending Bracket](./PendingBracket.md)
