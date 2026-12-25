# Grid DCA (SL ร่วม)

> กริดของจุดเข้าแบบเฉลี่ยต้นทุน (DCA) ที่ใช้ **stop-loss ร่วมกันหนึ่งจุด**

* **แหล่งที่มา:** `Strategy/orchestrator/grid_dca_common_sl.py`
* **จุดเข้า:** `run_grid_dca_common_sl(service, strategy, risk, ...)`
* **เดโม:** `examples/4_orchestrators/13_grid_dca.py` · `python main.py grid`

---

## สิ่งที่ทำ

1. วางบันไดคำสั่ง pending จำนวน `steps` ห่างกัน `step_pips` จาก `base_price`
   (ราคากลางหากเป็น `None`) ในทิศทาง `side`
2. เมื่อขา fill (อย่างน้อย `arm_when_filled_at_least`) จะจัดการ **stop-loss ร่วมกันหนึ่งจุด**
   ที่ยึดตาม `sl_anchor`
3. แบ่งความเสี่ยงทั่วทั้งกริด (`risk_mode="split_total"`) หรือเสี่ยงเต็มในแต่ละขา
   (`"per_leg_full"`)
4. ส่งกลับผลลัพธ์เป็น `dict`

ใช้เพื่อเฉลี่ยต้นทุนเข้าสู่การเคลื่อนไหวด้วยกรอบความเสี่ยงเดียวที่ควบคุมได้ — เหมาะกับช่วงราคา / การกลับสู่ค่าเฉลี่ย

---

## ลายเซ็นเมธอด

```python
async def run_grid_dca_common_sl(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",
    steps: int = 5,
    step_pips: float = 10.0,
    base_price: float | None = None,         # None -> ราคากลาง
    arm_when_filled_at_least: int = 1,       # จัดการ SL ร่วมหลัง fill ครบ N ขา
    sl_anchor: str = "lowest_leg",           # "lowest_leg" (BUY) / "highest_leg" (SELL)
    risk_mode: str = "split_total",          # "split_total" | "per_leg_full"
    risk_total_percent: float | None = None, # ความเสี่ยงรวมเมื่อแบ่ง
    # ... ตัวปรับเพิ่มเติม
) -> dict
```

---

## ตัวอย่าง

```python
from Strategy.orchestrator import run_grid_dca_common_sl
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=103)
risk = RiskPreset(risk_percent=2.0, sl_pips=60, tp_pips=40)

result = await run_grid_dca_common_sl(
    service, strategy, risk,
    side="buy", steps=5, step_pips=10,
    risk_mode="split_total", risk_total_percent=2.0,
)
```

> ⚠️ กริดเพิ่มความเสี่ยงเมื่อมีขามากขึ้นที่ fill — ใช้ `steps` พอประมาณ และตั้ง SL ร่วมให้แคบ

---

## 📚 ดูเพิ่มเติม

* [กลยุทธ์ — ภาพรวมหลัก](../Strategies.Master.Overview.md)
* [พรีเซ็ต](../Presets/Presets.md)
* [OCO Straddle](./OcoStraddle.md) · [Pending Bracket](./PendingBracket.md)
