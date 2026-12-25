# Preset Strategi & Risiko

> Dua dataclass kecil yang mengonfigurasi setiap orkestrator, plus preset dan factory siap pakai.

* **Sumber:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **Demo:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orkestrator menerima satu `StrategyPreset` (apa/di mana masuk) dan satu `RiskPreset`
(berapa banyak yang dipertaruhkan / dilindungi):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

Apa dan di mana masuk.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = market, False = pending (memerlukan entry_price)
    entry_price: float | None = None    # harga order pending
    lots: float | None = None           # None -> ukuran berdasarkan risiko
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### Siap pakai / factory (`strategy.py`)

| Nama | Deskripsi |
|------|-------------|
| `MarketEURUSD` | Preset market EURUSD (magic 777). |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD pada `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | Preset pending bergaya breakout. |

### Factory per simbol (`strategy_symbols.py`)

Factory limit/breakout untuk banyak instrumen — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … plus dict `REGISTRY` yang memuatnya.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

Berapa banyak yang dipertaruhkan dan bagaimana melindungi.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # pindah ke breakeven setelah N pip
    be_plus_pips: float | None = None      # breakeven + N pip
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### Siap pakai / profil

| Nama | Sumber | Deskripsi |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | Profil risiko scalping yang ketat. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | Profil risiko swing yang lebih lebar. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### Risiko berbasis ATR dan sesi

* **`risk_atr.py`** — membangun `RiskPreset` yang stop-nya menyesuaikan volatilitas terkini (ATR).
* **`risk_session.py`** — menyesuaikan risiko menurut sesi trading (misalnya lebih ketat di luar jam likuid).

---

## Buat sendiri

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="my strategy")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Market One-Shot](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Penentuan Ukuran Risiko](../../MT4Sugar/4.%20Risk_Sizing.md)
