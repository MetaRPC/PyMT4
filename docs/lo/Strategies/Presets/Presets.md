# ຄ່າຕັ້ງຍຸດທະສາດ ແລະ ຄວາມສ່ຽງ

> dataclass ຂະໜາດນ້ອຍສອງຕົວທີ່ໃຊ້ຕັ້ງຄ່າ orchestrator ທຸກຕົວ, ພ້ອມ preset ແລະ factory ສຳເລັດຮູບ.

* **ແຫຼ່ງ:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **ສາທິດ:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

orchestrator ຮັບ `StrategyPreset` ໜຶ່ງຕົວ (ຈະເທຣດຫຍັງ/ເຂົ້າຢູ່ໃສ) ແລະ `RiskPreset` ໜຶ່ງຕົວ
(ຈະສ່ຽງເທົ່າໃດ / ປົກປ້ອງແນວໃດ):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

ຈະເທຣດຫຍັງ ແລະ ເຂົ້າຢູ່ໃສ.

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = ຕະຫຼາດ, False = ລໍຖ້າ (ຕ້ອງມີ entry_price)
    entry_price: float | None = None    # ລາຄາ pending order
    lots: float | None = None           # None -> ຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### ສຳເລັດຮູບ / factory (`strategy.py`)

| ຊື່ | ຄຳອະທິບາຍ |
|------|-------------|
| `MarketEURUSD` | preset EURUSD ແບບຕະຫຼາດ (magic 777). |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD ທີ່ `price`. |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | preset pending ແບບ breakout. |

### factory ຕາມສັນຍາລັກ (`strategy_symbols.py`)

factory ແບບ limit/breakout ສຳລັບຫຼາຍສັນຍາລັກ — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … ພ້ອມ `REGISTRY` dict ຂອງພວກມັນ.

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

ຈະສ່ຽງເທົ່າໃດ ແລະ ປົກປ້ອງແນວໃດ.

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # ຍ້າຍໄປຈຸດຄຸ້ມທຶນຫຼັງຈາກ N pips
    be_plus_pips: float | None = None      # ຈຸດຄຸ້ມທຶນ + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### ສຳເລັດຮູບ / ໂປຣໄຟລ໌

| ຊື່ | ແຫຼ່ງ | ຄຳອະທິບາຍ |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50`. |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | ໂປຣໄຟລ໌ຄວາມສ່ຽງ scalping ແບບແຄບ. |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | ໂປຣໄຟລ໌ຄວາມສ່ຽງ swing ແບບກວ້າງ. |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ຄວາມສ່ຽງອີງ ATR ແລະ session

* **`risk_atr.py`** — ສ້າງ `RiskPreset` ທີ່ stop ປັບຕາມຄວາມຜັນຜວນຫຼ້າສຸດ (ATR).
* **`risk_session.py`** — ປັບຄວາມສ່ຽງຕາມ session ການເທຣດ (ເຊັ່ນ ແຄບລົງນອກຊົ່ວໂມງທີ່ສະພາບຄ່ອງສູງ).

---

## ສ້າງຂອງທ່ານເອງ

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="ຍຸດທະສາດຂອງຂ້ອຍ")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 ເບິ່ງເພີ່ມ

* [ຍຸດທະສາດ — ພາບລວມຫຼັກ](../Strategies.Master.Overview.md)
* [ເປີດ order ຕະຫຼາດຄັ້ງດຽວ](../Orchestrators_EN/MarketOneShot.md) · [Bracket + ເປີດໃຊ້ Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — ການຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ](../../MT4Sugar/4.%20Risk_Sizing.md)
