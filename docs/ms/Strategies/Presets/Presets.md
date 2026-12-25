# Preset Strategi dan Risiko

> Dua dataclass kecil yang menetapkan konfigurasi setiap orchestrator, serta preset dan factory sedia ada.

* **Sumber:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **Demo:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orchestrator mengambil satu `StrategyPreset` (apa/di mana untuk masuk) dan satu `RiskPreset`
(berapa banyak untuk dirisiko / dilindungi):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

Apa dan di mana untuk masuk.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = pasaran, False = pending (memerlukan entry_price)
    entry_price: float | None = None    # harga pesanan pending
    lots: float | None = None           # None -> saiz mengikut risiko
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### Sedia ada / factory (`strategy.py`)

| Nama | Penerangan |
|------|-------------|
| `MarketEURUSD` | Preset pasaran EURUSD (magic 777). |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD pada `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | Preset pending bergaya breakout. |

### Factory mengikut simbol (`strategy_symbols.py`)

Factory limit/breakout untuk banyak instrumen — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … serta satu `REGISTRY` dict bagi factory tersebut.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

Berapa banyak untuk dirisiko dan cara melindungi.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # pindah ke breakeven selepas N pips
    be_plus_pips: float | None = None      # breakeven + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### Sedia ada / profil

| Nama | Sumber | Penerangan |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | Profil risiko scalping yang ketat. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | Profil risiko swing yang lebih luas. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### Risiko berasaskan ATR dan sesi

* **`risk_atr.py`** — membina `RiskPreset` yang stopnya berskala dengan volatiliti terkini (ATR).
* **`risk_session.py`** — melaras risiko mengikut sesi dagangan (contohnya lebih ketat di luar waktu cair).

---

## Bina sendiri

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="strategi saya")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 Lihat juga

* [Strategies — Gambaran Utama](../Strategies.Master.Overview.md)
* [Market One-Shot](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Penentuan Saiz Risiko](../../MT4Sugar/4.%20Risk_Sizing.md)
