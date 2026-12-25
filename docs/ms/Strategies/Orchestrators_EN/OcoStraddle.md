# OCO Straddle (breakout)

> Breakout dwiarah: **buy-stop di atas + sell-stop di bawah** harga; apabila satu dicetuskan, yang satu lagi dibatalkan (OCO).

* **Sumber:** `Strategy/orchestrator/oco_straddle.py`
* **Titik masuk:** `run_oco_straddle(service, strategy, risk, ...)`
* **Demo:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## Apa yang dilakukannya

1. Meletakkan **buy stop** `offset_pips` di atas dan **sell stop** `offset_pips` di bawah
   harga semasa, masing-masing dengan bracket sendiri.
2. Menunggu sehingga `timeout_s`. Apabila satu sisi dicetuskan, ia **membatalkan** pesanan pending yang bertentangan.
3. Menentukan saiz setiap kaki mengikut `risk_mode` (`"per_leg_full"` = risiko penuh pada setiap kaki).
4. Memulangkan hasil `dict`.

Gunakan ini untuk menangkap breakout dalam mana-mana arah (contohnya sekitar berita atau konsolidasi).

---

## Tandatangan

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

> Slippage semasa breakout pantas boleh mencetuskan kedua-dua kaki buat seketika — orchestrator membatalkan yang kalah sebaik sahaja satu diisi.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending Bracket](./PendingBracket.md)
