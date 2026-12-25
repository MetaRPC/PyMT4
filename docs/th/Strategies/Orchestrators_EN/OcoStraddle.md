# OCO Straddle (เบรกเอาต์)

> เบรกเอาต์สองทิศทาง: **buy-stop ด้านบน + sell-stop ด้านล่าง** ของราคา เมื่อด้านหนึ่งทริกเกอร์ อีกด้านจะถูกยกเลิก (OCO)

* **แหล่งที่มา:** `Strategy/orchestrator/oco_straddle.py`
* **จุดเข้า:** `run_oco_straddle(service, strategy, risk, ...)`
* **เดโม:** `examples/4_orchestrators/14_oco_straddle.py` · `python main.py oco`

---

## สิ่งที่ทำ

1. วาง **buy stop** ห่าง `offset_pips` ด้านบน และ **sell stop** ห่าง `offset_pips` ด้านล่างของ
   ราคาปัจจุบัน แต่ละด้านมีแบรกเก็ตของตนเอง
2. รอได้สูงสุด `timeout_s` เมื่อด้านหนึ่งทริกเกอร์ จะ **ยกเลิกคำสั่ง pending ฝั่งตรงข้าม**
3. คำนวณขนาดแต่ละขาตาม `risk_mode` (`"per_leg_full"` = ความเสี่ยงเต็มในแต่ละขา)
4. ส่งกลับผลลัพธ์เป็น `dict`

ใช้เพื่อจับเบรกเอาต์ได้ทั้งสองทิศ (เช่น รอบข่าวหรือช่วงสะสมราคา)

---

## ลายเซ็นเมธอด

```python
async def run_oco_straddle(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    offset_pips: float = 10.0,          # ระยะเหนือ/ใต้ราคาสำหรับ stop
    timeout_s: int = 1200,              # ระยะเวลารอเบรกเอาต์
    risk_mode: str = "per_leg_full",    # "per_leg_full" | "split_total"
    max_spread_pips: float | None = None,
) -> dict
```

---

## ตัวอย่าง

```python
from Strategy.orchestrator import run_oco_straddle
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=False, lots=0.01, magic=104)
risk = RiskPreset(risk_percent=1.0, sl_pips=20, tp_pips=40)

result = await run_oco_straddle(
    service, strategy, risk,
    offset_pips=10, timeout_s=300, risk_mode="per_leg_full",
)
```

> Slippage ระหว่างเบรกเอาต์ที่เร็วอาจทริกเกอร์ทั้งสองขาชั่วครู่ — orchestrator จะยกเลิกขาที่แพ้ทันทีที่ขาหนึ่ง fill

---

## 📚 ดูเพิ่มเติม

* [กลยุทธ์ — ภาพรวมหลัก](../Strategies.Master.Overview.md)
* [พรีเซ็ต](../Presets/Presets.md)
* [Grid DCA](./GridDCA.md) · [Pending Bracket](./PendingBracket.md)
