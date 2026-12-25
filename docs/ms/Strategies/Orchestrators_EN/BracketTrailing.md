# Bracket + Pengaktifan Trailing

> Masuk dengan bracket SL/TP; **trailing stop dihidupkan** hanya apabila dagangan cukup jauh dalam keuntungan.

* **Sumber:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **Titik masuk:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## Apa yang dilakukannya

1. Membuka pesanan (pasaran atau pending mengikut `StrategyPreset`) dengan bracket.
2. Meninjau keuntungan posisi dalam pips.
3. Apabila keuntungan mencapai `activate_trailing_at_pips`, ia **mengaktifkan** trailing stop pada
   `trailing_distance_pips` (kembali kepada `risk.trailing_pips` jika tiada), yang dijejak dalam
   langkah `trailing_step_pips`.
4. Memulangkan hasil `dict`.

Gunakan ini untuk melindungi keuntungan terbuka dan membiarkan yang untung terus berjalan tanpa menjejak dari pip pertama.

---

## Tandatangan

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" atau "sell"
    activate_trailing_at_pips: float = 12.0,        # keuntungan yang diperlukan sebelum trailing dihidupkan
    trailing_distance_pips: float | None = None,    # jarak trail; kembali kepada rp.trailing_pips
    trailing_step_pips: float = 1.0,                # langkah trail
    wait_fill_timeout_s: int = 1200,                # tamat masa pengisian pending
    max_spread_pips: float | None = None,           # pengawal spread pilihan
    poll_interval_s: float = 1.0,                   # kitaran tinjauan keuntungan
) -> dict
```

---

## Contoh

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # mula trailing selepas +12 pips
    trailing_step_pips=1,
)
```

> Trailing menggunakan [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) MT4Sugar; SL/TP bracket datang daripada `RiskPreset`.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [Pending Bracket](./PendingBracket.md)
