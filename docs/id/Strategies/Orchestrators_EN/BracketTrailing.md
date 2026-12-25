# Bracket + Aktivasi Trailing

> Masuk dengan bracket SL/TP; **trailing stop baru aktif** setelah trade cukup jauh dalam profit.

* **Sumber:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **Titik masuk:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## Apa yang dilakukannya

1. Membuka order (market atau pending sesuai `StrategyPreset`) dengan bracket.
2. Memeriksa profit posisi dalam pip secara berkala.
3. Saat profit mencapai `activate_trailing_at_pips`, orkestrator **mengaktifkan** trailing stop pada
   `trailing_distance_pips` (jika kosong, memakai `risk.trailing_pips`), dengan langkah
   `trailing_step_pips`.
4. Mengembalikan hasil `dict`.

Gunakan ini untuk melindungi profit terbuka dan membiarkan pemenang berjalan tanpa trailing sejak pip pertama.

---

## Tanda Tangan

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" atau "sell"
    activate_trailing_at_pips: float = 12.0,        # profit yang diperlukan sebelum trailing aktif
    trailing_distance_pips: float | None = None,    # jarak trail; jika kosong memakai rp.trailing_pips
    trailing_step_pips: float = 1.0,                # langkah trail
    wait_fill_timeout_s: int = 1200,                # batas waktu pengisian order pending
    max_spread_pips: float | None = None,           # perlindungan spread opsional
    poll_interval_s: float = 1.0,                   # siklus pemeriksaan profit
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
    activate_trailing_at_pips=12,   # mulai trailing setelah +12 pip
    trailing_step_pips=1,
)
```

> Trailing memakai [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) milik MT4Sugar; SL/TP bracket berasal dari `RiskPreset`.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [Pending Bracket](./PendingBracket.md)
