# Strategy மற்றும் Risk Preset-கள்

> ஒவ்வொரு orchestrator-ஐயும் உள்ளமைக்கும் இரண்டு சிறிய dataclass-கள், மேலும் தயார் preset-களும் factory-களும்.

* **மூலம்:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **Demo:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orchestrator-கள் ஒரு `StrategyPreset` (எதை/எங்கே நுழைய வேண்டும்) மற்றும் ஒரு `RiskPreset`
(எவ்வளவு risk எடுக்க / பாதுகாக்க) எடுக்கின்றன:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

எதை, எங்கே நுழைய வேண்டும்.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = market, False = pending (entry_price தேவை)
    entry_price: float | None = None    # pending-order விலை
    lots: float | None = None           # None -> risk அடிப்படையில் அளவு
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### தயார் / factory-கள் (`strategy.py`)

| பெயர் | விளக்கம் |
|------|-------------|
| `MarketEURUSD` | Market EURUSD preset (magic 777). |
| `LimitEURUSD(price)` | `price`-இல் EURUSD BUY/SELL LIMIT. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | breakout பாணி pending preset. |

### ஒவ்வொரு symbol-க்கான factory-கள் (`strategy_symbols.py`)

பல instrument-களுக்கான limit/breakout factory-கள் — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … மேலும் அவற்றின் `REGISTRY` dict.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

எவ்வளவு risk எடுக்க வேண்டும், எப்படிப் பாதுகாக்க வேண்டும்.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N pips பிறகு breakeven-க்கு நகர்த்து
    be_plus_pips: float | None = None      # breakeven + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### தயார் / profile-கள்

| பெயர் | மூலம் | விளக்கம் |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | இறுக்கமான scalping risk profile-கள். |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | அகலமான swing risk profile-கள். |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR மற்றும் session அடிப்படையிலான risk

* **`risk_atr.py`** — சமீபத்திய ஏற்ற இறக்கத்துடன் (ATR) stop-களை அளவிடும் `RiskPreset`-ஐ உருவாக்கும்.
* **`risk_session.py`** — வர்த்தக session-க்கு ஏற்ப risk-ஐச் சரிசெய்யும் (எ.கா. திரவ நேரங்களுக்கு வெளியே இறுக்கமாக).

---

## உங்கள் சொந்ததை உருவாக்குங்கள்

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="என் strategy")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 மேலும் பார்க்க

* [Strategies — முதன்மை மேலோட்டம்](../Strategies.Master.Overview.md)
* [Market One-Shot](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Risk அளவீடு](../../MT4Sugar/4.%20Risk_Sizing.md)
