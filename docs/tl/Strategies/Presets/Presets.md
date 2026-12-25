# Mga Preset ng Strategy at Risk

> Ang dalawang maliit na dataclass na nagko-configure sa bawat orchestrator, plus mga handang preset at factory.

* **Pinagmulan:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **Demo:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Tumatanggap ang mga orchestrator ng isang `StrategyPreset` (ano/saan papasok) at isang `RiskPreset`
(gaano karami ang iri-risk / poprotektahan):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

Ano at saan papasok.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = market, False = pending (kailangan ang entry_price)
    entry_price: float | None = None    # presyo ng pending order
    lots: float | None = None           # None -> laki ayon sa risk
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### Handang gawa / mga factory (`strategy.py`)

| Pangalan | Paglalarawan |
|------|-------------|
| `MarketEURUSD` | Market EURUSD preset (magic 777). |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD sa `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | Pending preset na estilo ng breakout. |

### Mga factory bawat symbol (`strategy_symbols.py`)

Mga limit/breakout factory para sa maraming instrument — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … plus isang `REGISTRY` dict ng mga ito.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

Gaano karami ang iri-risk at paano poprotektahan.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # ilipat sa breakeven pagkatapos ng N pips
    be_plus_pips: float | None = None      # breakeven + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### Handang gawa / mga profile

| Pangalan | Pinagmulan | Paglalarawan |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | Masikip na risk profile para sa scalping. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | Mas maluwag na risk profile para sa swing. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### Risk na batay sa ATR at session

* **`risk_atr.py`** — bumubuo ng `RiskPreset` na ang mga stop ay sumusunod sa kamakailang volatility (ATR).
* **`risk_session.py`** — inaayos ang risk ayon sa trading session (hal. mas masikip sa labas ng liquid hours).

---

## Buuin ang sarili mo

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="aking strategy")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 Tingnan din

* [Strategies — Pangkalahatang-ideya](../Strategies.Master.Overview.md)
* [Market One-Shot](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Pagkalkula ng Laki ayon sa Risk](../../MT4Sugar/4.%20Risk_Sizing.md)
