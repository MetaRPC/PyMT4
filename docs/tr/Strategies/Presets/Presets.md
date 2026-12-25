# Strateji ve Risk Preset'leri

> Her orkestratörü yapılandıran iki küçük dataclass, ayrıca hazır preset'ler ve fabrikalar.

* **Kaynak:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **Demo:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

Orkestratörler bir `StrategyPreset` (neye/nerede girileceği) ve bir `RiskPreset`
(ne kadar risk alınacağı / nasıl korunacağı) alır:

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

Neye ve nerede girileceği.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = piyasa, False = bekleyen (entry_price gerekir)
    entry_price: float | None = None    # bekleyen emir fiyatı
    lots: float | None = None           # None -> riske göre boyutlandır
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### Hazır / fabrikalar (`strategy.py`)

| Ad | Açıklama |
|------|-------------|
| `MarketEURUSD` | Piyasa EURUSD preset'i (magic 777). |
| `LimitEURUSD(price)` | `price` konumunda bir BUY/SELL LIMIT EURUSD. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | Kırılım tarzı bekleyen preset. |

### Sembol başına fabrikalar (`strategy_symbols.py`)

Birçok enstrüman için limit/kırılım fabrikaları — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … ayrıca bunların bir `REGISTRY` dict'i.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

Ne kadar risk alınacağı ve nasıl korunacağı.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # N pip kâr sonrası başabaşa taşı
    be_plus_pips: float | None = None      # başabaş + N pip
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### Hazır / profiller

| Ad | Kaynak | Açıklama |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | Sıkı scalping risk profilleri. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | Daha geniş swing risk profilleri. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ATR ve seans tabanlı risk

* **`risk_atr.py`** — stop'ları son oynaklığa (ATR) göre ölçeklenen bir `RiskPreset` oluşturur.
* **`risk_session.py`** — riski işlem seansına göre ayarlar (ör. likit saatler dışında daha sıkı).

---

## Kendinizinkini oluşturun

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="stratejim")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 Ayrıca bakınız

* [Stratejiler — Ana Genel Bakış](../Strategies.Master.Overview.md)
* [Piyasa Tek Atış](../Orchestrators_EN/MarketOneShot.md) · [Bracket + İzleyen Stop](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — Risk Boyutlandırma](../../MT4Sugar/4.%20Risk_Sizing.md)
