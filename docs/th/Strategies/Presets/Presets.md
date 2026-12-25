# Preset กลยุทธ์และความเสี่ยง

> dataclass ขนาดเล็กสองตัวที่ใช้ตั้งค่าทุก orchestrator พร้อม preset และแฟกทอรีสำเร็จรูป

* **แหล่งที่มา:** `Strategy/presets/` (`strategy.py`, `risk.py`, `risk_profiles.py`, `risk_atr.py`, `risk_session.py`, `strategy_symbols.py`)
* **เดโม:** `examples/4_orchestrators/16_presets.py` · `python main.py presets`

orchestrator รับ `StrategyPreset` หนึ่งตัว (จะเข้าอะไร/ที่ไหน) และ `RiskPreset` หนึ่งตัว
(เสี่ยงเท่าไร / ป้องกันอย่างไร):

```python
result = await run_market_one_shot(service, StrategyPreset(...), RiskPreset(...))
```

---

## StrategyPreset

สิ่งที่เข้าและตำแหน่งที่เข้า

```python
@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True             # True = ตลาด, False = pending (ต้องมี entry_price)
    entry_price: float | None = None    # ราคาคำสั่ง pending
    lots: float | None = None           # None -> คำนวณขนาดตามความเสี่ยง
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None
```

```python
from Strategy.presets.strategy import StrategyPreset
sp = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101)
```

### สำเร็จรูป / แฟกทอรี (`strategy.py`)

| ชื่อ | คำอธิบาย |
|------|-------------|
| `MarketEURUSD` | preset ตลาด EURUSD (magic 777) |
| `LimitEURUSD(price)` | BUY/SELL LIMIT EURUSD ที่ `price` |
| `BreakoutBuy(symbol="EURUSD", offset_pips=10)` | preset pending แบบเบรกเอาต์ |

### แฟกทอรีตามสัญลักษณ์ (`strategy_symbols.py`)

แฟกทอรี limit/breakout สำหรับหลายตราสาร — `LimitGBPUSD(price)`, `LimitXAUUSD(price)`,
`BreakoutGBPUSD`, `BreakoutXAUUSD`, … พร้อม dict `REGISTRY` ของรายการเหล่านี้

```python
from Strategy.presets import strategy_symbols
sp = strategy_symbols.LimitGBPUSD(1.2600)
print(list(strategy_symbols.REGISTRY.keys()))
```

---

## RiskPreset

เสี่ยงเท่าไรและป้องกันอย่างไร

```python
@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None   # ย้ายไปจุดคุ้มทุนหลัง N pips
    be_plus_pips: float | None = None      # จุดคุ้มทุน + N pips
```

```python
from Strategy.presets.risk import RiskPreset
rp = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40, trailing_pips=15)
```

### สำเร็จรูป / โปรไฟล์

| ชื่อ | แหล่งที่มา | คำอธิบาย |
|------|--------|-------------|
| `Conservative` | `risk.py` | `risk_percent=0.5, sl_pips=25, tp_pips=50` |
| `ScalperEURUSD()` / `ScalperXAUUSD()` | `risk_profiles.py` | โปรไฟล์ความเสี่ยงสแคลป์แบบแคบ |
| `SwingEURUSD()` / `SwingXAUUSD()` | `risk_profiles.py` | โปรไฟล์ความเสี่ยงสวิงแบบกว้าง |

```python
from Strategy.presets import risk_profiles
rp = risk_profiles.ScalperEURUSD()
```

### ความเสี่ยงตาม ATR และเซสชัน

* **`risk_atr.py`** — สร้าง `RiskPreset` ที่ stop ปรับตามความผันผวนล่าสุด (ATR)
* **`risk_session.py`** — ปรับความเสี่ยงตามเซสชันเทรด (เช่น แคบลงนอกชั่วโมงที่มีสภาพคล่อง)

---

## สร้างของตนเอง

```python
sp = StrategyPreset(symbol="USDJPY", use_market=True, lots=0.02, magic=1234,
                    deviation_pips=4.0, comment="กลยุทธ์ของฉัน")
rp = RiskPreset(risk_percent=1.0, sl_pips=30, tp_pips=60,
                trailing_pips=20, be_trigger_pips=20, be_plus_pips=1)

result = await run_market_one_shot(service, sp, rp)
```

---

## 📚 ดูเพิ่มเติม

* [กลยุทธ์ — ภาพรวมหลัก](../Strategies.Master.Overview.md)
* [Market One-Shot](../Orchestrators_EN/MarketOneShot.md) · [Bracket + Trailing](../Orchestrators_EN/BracketTrailing.md)
* [MT4Sugar — การคำนวณขนาดตามความเสี่ยง](../../MT4Sugar/4.%20Risk_Sizing.md)
