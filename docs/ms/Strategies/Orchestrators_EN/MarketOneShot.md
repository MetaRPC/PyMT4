# Market One-Shot

> Buka pesanan pasaran dengan bracket SL/TP automatik — orchestrator yang paling ringkas.

* **Sumber:** `Strategy/orchestrator/market_one_shot.py`
* **Titik masuk:** `run_market_one_shot(service, strategy, risk) -> dict`
* **Demo:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## Apa yang dilakukannya

1. Membaca `StrategyPreset` (symbol, lots, magic) dan `RiskPreset` (sl/tp dalam pips).
2. Membuka pesanan **pasaran** melalui MT4Sugar.
3. Melampirkan bracket — stop-loss dan take-profit yang diterbitkan daripada pips preset risiko.
4. Memulangkan `dict` yang menerangkan pesanan yang dibuka / hasil.

Gunakan ini apabila anda hanya mahu kemasukan pasaran yang dilindungi dalam satu panggilan, kerana SL/TP dipasang secara automatik.

---

## Tandatangan

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| Parameter | Jenis | Penerangan |
|-----------|------|-------------|
| `svc` | `MT4Service` | Service yang telah bersambung (atau `service.sugar` digunakan secara dalaman). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — penentuan saiz dan bracket. |

**Pulangan:** satu `dict` dengan hasil (ticket dan kunci yang dilaporkan oleh orchestrator).

---

## Contoh

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("kunci hasil:", list(result.keys()))
```

> Jika `lots` ditinggalkan dalam `StrategyPreset`, saiz boleh datang daripada `risk_percent` + `sl_pips` melalui `calc_lot_by_risk` MT4Sugar.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending Bracket](./PendingBracket.md)
