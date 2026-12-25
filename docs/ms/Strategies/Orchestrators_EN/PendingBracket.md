# Pending Bracket

> Letakkan pesanan pending pada harga yang dipilih dengan bracket SL/TP automatik, kemudian tunggu sehingga ia diisi.

* **Sumber:** `Strategy/orchestrator/pending_bracket.py`
* **Titik masuk:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **Demo:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## Apa yang dilakukannya

1. Meletakkan pesanan **pending** (limit/stop) pada `strategy.entry_price` dengan bracket daripada
   preset risiko.
2. Menunggu sehingga `timeout_s` supaya pesanan diisi.
3. Memulangkan hasil `dict` (diisi / masih pending / tamat masa).

Gunakan ini untuk kemasukan "tetapkan harga anda dan tunggu pasaran datang kepada anda".

---

## Tandatangan

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # berapa lama menunggu pengisian
) -> dict
```

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `svc` | `MT4Service` | Service yang telah bersambung. |
| `strategy` | `StrategyPreset` | `use_market=False`, `entry_price` ditetapkan (harga pending), `lots`, `magic`. |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` untuk bracket. |
| `timeout_s` | `int` | Batalkan/hentikan menunggu selepas bilangan saat ini. |

---

## Contoh

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT ~30 pips di bawah pasaran

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("kunci hasil:", list(result.keys()))
```

> Dalam demo yang singkat, limit biasanya tidak akan diisi kerana harga mungkin tidak sampai ke paras pending — gunakan `timeout_s` yang singkat dan bersihkan pesanan pending selepas itu dengan [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md).

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
