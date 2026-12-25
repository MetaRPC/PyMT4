# Market One-Shot

> เปิดคำสั่งตลาดพร้อมแบรกเก็ต SL/TP อัตโนมัติ — orchestrator ที่เรียบง่ายที่สุด

* **แหล่งที่มา:** `Strategy/orchestrator/market_one_shot.py`
* **จุดเข้า:** `run_market_one_shot(service, strategy, risk) -> dict`
* **เดโม:** `examples/4_orchestrators/11_market_one_shot.py` · `python main.py market`

---

## สิ่งที่ทำ

1. อ่าน `StrategyPreset` (symbol, lots, magic) และ `RiskPreset` (sl/tp เป็น pips)
2. เปิดคำสั่ง **ตลาด** ผ่าน MT4Sugar
3. แนบแบรกเก็ต — stop-loss และ take-profit ที่คำนวณจาก pips ของ risk preset
4. ส่งกลับ `dict` ที่อธิบายคำสั่งที่เปิด / ผลลัพธ์

ใช้เมื่อต้องการเข้าตลาดแบบมีป้องกันในการเรียกครั้งเดียว

---

## ลายเซ็นเมธอด

```python
async def run_market_one_shot(
    svc: MT4Service,
    strategy: StrategyPreset,
    risk: RiskPreset,
) -> dict
```

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `svc` | `MT4Service` | บริการที่เชื่อมต่อแล้ว (หรือใช้ `service.sugar` ภายใน) |
| `strategy` | `StrategyPreset` | `symbol`, `lots`, `magic`, `deviation_pips`, `comment` `use_market=True` |
| `risk` | `RiskPreset` | `risk_percent`, `sl_pips`, `tp_pips` — การคำนวณขนาดและแบรกเก็ต |

**ส่งกลับ:** `dict` พร้อมผลลัพธ์ (ticket และคีย์ที่ orchestrator รายงาน)

---

## ตัวอย่าง

```python
from Strategy.orchestrator import run_market_one_shot
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=101,
                          deviation_pips=3.0, comment="pymt4 market_one_shot")
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_market_one_shot(service, strategy, risk)
print("คีย์ผลลัพธ์:", list(result.keys()))
```

> หากละ `lots` ใน `StrategyPreset` การคำนวณขนาดอาจมาจาก `risk_percent` + `sl_pips` ผ่าน `calc_lot_by_risk` ของ MT4Sugar

---

## 📚 ดูเพิ่มเติม

* [กลยุทธ์ — ภาพรวมหลัก](../Strategies.Master.Overview.md)
* [พรีเซ็ต](../Presets/Presets.md)
* [Bracket + Trailing](./BracketTrailing.md) · [Pending Bracket](./PendingBracket.md)
