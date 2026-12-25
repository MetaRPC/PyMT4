# Pending Bracket

> วางคำสั่ง pending ที่ราคาที่เลือกพร้อมแบรกเก็ต SL/TP อัตโนมัติ แล้วรอให้ fill

* **แหล่งที่มา:** `Strategy/orchestrator/pending_bracket.py`
* **จุดเข้า:** `run_pending_bracket(service, strategy, risk, *, timeout_s=900) -> dict`
* **เดโม:** `examples/4_orchestrators/15_pending_bracket.py` · `python main.py pending`

---

## สิ่งที่ทำ

1. วางคำสั่ง **pending** (limit/stop) ที่ `strategy.entry_price` พร้อมแบรกเก็ตจาก
   risk preset
2. รอให้คำสั่ง fill ได้สูงสุด `timeout_s`
3. ส่งกลับผลลัพธ์เป็น `dict` (fill แล้ว / ยัง pending / หมดเวลา)

ใช้สำหรับการเข้าแบบ "ตั้งราคาแล้วรอให้ตลาดมาหาคุณ"

---

## ลายเซ็นเมธอด

```python
async def run_pending_bracket(
    svc,
    strategy: StrategyPreset,
    risk: RiskPreset,
    *,
    timeout_s: int = 900,   # ระยะเวลารอ fill
) -> dict
```

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `svc` | `MT4Service` | บริการที่เชื่อมต่อแล้ว |
| `strategy` | `StrategyPreset` | `use_market=False`, ตั้ง `entry_price` (ราคา pending), `lots`, `magic` |
| `risk` | `RiskPreset` | `sl_pips` / `tp_pips` สำหรับแบรกเก็ต |
| `timeout_s` | `int` | ยกเลิก/หยุดรอหลังผ่านไปกี่วินาทีนี้ |

---

## ตัวอย่าง

```python
from Strategy.orchestrator import run_pending_bracket
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

mid = await service.sugar.mid_price("EURUSD")
entry = round(mid - 0.0030, 5)   # BUY LIMIT ประมาณ 30 pips ใต้ตลาด

strategy = StrategyPreset(symbol="EURUSD", use_market=False, entry_price=entry,
                          lots=0.01, magic=105, comment="pymt4 pending_bracket")
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=50)

result = await run_pending_bracket(service, strategy, risk, timeout_s=300)
print("คีย์ผลลัพธ์:", list(result.keys()))
```

> ในเดโมสั้น ๆ limit มักจะไม่ fill — ใช้ `timeout_s` สั้น ๆ แล้วเคลียร์คำสั่ง pending ภายหลังด้วย [`cancel_pendings`](../../MT4Sugar/6.%20Order_Management.md)

---

## 📚 ดูเพิ่มเติม

* [กลยุทธ์ — ภาพรวมหลัก](../Strategies.Master.Overview.md)
* [พรีเซ็ต](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [OCO Straddle](./OcoStraddle.md)
