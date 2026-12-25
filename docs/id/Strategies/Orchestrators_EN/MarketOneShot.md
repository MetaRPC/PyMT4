# Market One-Shot

> Buka order market dengan bracket SL/TP otomatis — orkestrator paling sederhana.

* **Sumber:** `Strategy/orchestrator/market_one_shot.py`
* **Titik masuk:** `run_market_one_shot(service, strategy, risk) -> dict`
* **Demo:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## Apa yang dilakukannya

1. Membaca `StrategyPreset` (symbol, lots, magic) dan `RiskPreset` (sl/tp dalam pip).
2. Membuka order **market** melalui MT4Sugar.
3. Melampirkan bracket — stop-loss dan take-profit yang diturunkan dari pip pada preset risiko.
4. Mengembalikan `dict` yang menjelaskan order yang dibuka / hasilnya.

Gunakan ini jika Anda hanya ingin entri market yang dilindungi dalam satu panggilan.

---

## Tanda Tangan

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `svc` | `MT4Service` | Layanan yang terhubung (atau `service.sugar` digunakan secara internal). |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment`. `use_market=True`. |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — penentuan ukuran & bracket. |

**Mengembalikan:** `dict` berisi hasil (ticket dan kunci yang dilaporkan orkestrator).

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

> Jika `lots` dihilangkan di `StrategyPreset`, ukuran dapat berasal dari `risk_percent` + `sl_pips` melalui `calc_lot_by_risk` milik MT4Sugar.

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Preset](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending Bracket](./PendingBracket.md)
