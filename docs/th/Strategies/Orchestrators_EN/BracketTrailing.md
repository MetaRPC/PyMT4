# Bracket + Trailing — การเปิดใช้ Trailing

> เข้าพร้อมแบรกเก็ต SL/TP; **trailing stop จะเปิดใช้** เมื่อการเทรดมีกำไรไกลพอแล้ว

* **แหล่งที่มา:** `Strategy/orchestrator/bracket_trailing_activation.py`
* **จุดเข้า:** `run_bracket_with_trailing_activation(service, strategy, risk, ...)`
* **เดโม:** `examples/4_orchestrators/12_bracket_trailing.py` · `python main.py trailing`

---

## สิ่งที่ทำ

1. เปิดคำสั่ง (ตลาดหรือ pending ตาม `StrategyPreset`) พร้อมแบรกเก็ต
2. สำรวจกำไรของโพซิชันเป็น pips
3. เมื่อกำไรถึง `activate_trailing_at_pips` จะ **เปิดใช้** trailing stop ที่
   `trailing_distance_pips` (หากไม่ได้ระบุจะใช้ `risk.trailing_pips`) โดยไล่ตามเป็นขั้น
   `trailing_step_pips`
4. ส่งกลับผลลัพธ์เป็น `dict`

ใช้เพื่อป้องกันกำไรที่เปิดอยู่ และปล่อยให้ไม้ที่กำไรวิ่งต่อ โดยไม่ต้อง trailing ตั้งแต่ pip แรก

---

## ลายเซ็นเมธอด

```python
async def run_bracket_with_trailing_activation(
    svc,
    sp: StrategyPreset,
    rp: RiskPreset,
    *,
    side: str = "buy",                              # "buy" หรือ "sell"
    activate_trailing_at_pips: float = 12.0,        # กำไรที่ต้องได้ก่อน trailing จะเปิด
    trailing_distance_pips: float | None = None,    # ระยะ trail; หากไม่ได้ระบุจะใช้ rp.trailing_pips
    trailing_step_pips: float = 1.0,                # ขั้นของ trail
    wait_fill_timeout_s: int = 1200,                # หมดเวลารอ fill ของ pending
    max_spread_pips: float | None = None,           # ตัวกันสเปรด (ไม่บังคับ)
    poll_interval_s: float = 1.0,                   # รอบสำรวจกำไร
) -> dict
```

---

## ตัวอย่าง

```python
from Strategy.orchestrator import run_bracket_with_trailing_activation
from Strategy.presets.strategy import StrategyPreset
from Strategy.presets.risk import RiskPreset

strategy = StrategyPreset(symbol="EURUSD", use_market=True, lots=0.01, magic=102)
risk = RiskPreset(risk_percent=1.0, sl_pips=25, tp_pips=80, trailing_pips=15)

result = await run_bracket_with_trailing_activation(
    service, strategy, risk,
    side="buy",
    activate_trailing_at_pips=12,   # เริ่ม trailing หลังกำไร +12 pips
    trailing_step_pips=1,
)
```

> Trailing ใช้ [`set_trailing_stop`](../../MT4Sugar/7.%20Trailing_Breakeven.md) ของ MT4Sugar; SL/TP ของแบรกเก็ตมาจาก `RiskPreset`

---

## 📚 ดูเพิ่มเติม

* [กลยุทธ์ — ภาพรวมหลัก](../Strategies.Master.Overview.md)
* [พรีเซ็ต](../Presets/Presets.md)
* [Market One-Shot](./MarketOneShot.md) · [Pending Bracket](./PendingBracket.md)
