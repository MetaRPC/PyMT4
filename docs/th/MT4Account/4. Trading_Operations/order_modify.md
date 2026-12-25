# แก้ไขคำสั่ง

> เปลี่ยน SL TP ราคา pending หรือวันหมดอายุของคำสั่งที่มีอยู่

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.order_modify(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คือ** อัปเดต SL/TP (และสำหรับคำสั่ง pending คือราคาเข้า / วันหมดอายุ) ของคำสั่งที่มีอยู่แล้ว
* **ทำไมจึงต้องใช้** เพื่อจัดการคำสั่งที่ยังเปิดอยู่โดยไม่ต้องปิด — trailing stop, breakeven, การตั้งราคา pending ใหม่
* **เมื่อใดควรใช้** ทุกครั้งที่ปรับการป้องกันหรือราคา pending เมธอด `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` ของ MT4Sugar ห่อเมธอดนี้ไว้

---

## 🎯 วัตถุประสงค์

* เปลี่ยน SL / TP บนคำสั่งที่ยังเปิดอยู่
* ตั้งราคาคำสั่ง pending ใหม่
* อัปเดตวันหมดอายุของคำสั่ง pending

---

## ลายเซ็นเมธอด

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // ราคาคำสั่ง pending
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**ข้อความ Payload:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `order_ticket` | `int` | ticket ที่จะแก้ไข |
| `new_price` | float, ไม่บังคับ | ราคาใหม่ของคำสั่ง pending (ถูกละเลยสำหรับคำสั่งตลาดที่ fill แล้ว) |
| `new_stop_loss` | float, ไม่บังคับ | ราคา SL ใหม่ |
| `new_take_profit` | float, ไม่บังคับ | ราคา TP ใหม่ |
| `new_expiration` | datetime, ไม่บังคับ | วันหมดอายุใหม่ (คำสั่ง pending) |
| `deadline` | datetime, ไม่บังคับ | deadline แบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OrderModifyData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True หากการเปลี่ยนแปลงถูกนำไปใช้ |

> เมื่อล้มเหลว การเรียกจะยก `ApiExceptionMT4` — เช่น `ERR_INVALID_STOPS` (130) เมื่อ SL/TP ใกล้เกินไป หรือ `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) เมื่อไม่มีอะไรเปลี่ยน หรือคำสั่งอยู่ใกล้ตลาดเกินไป

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ราคา ไม่ใช่ pips** `new_stop_loss` / `new_take_profit` เป็นราคาแบบสัมบูรณ์ — แปลงจาก pips ด้วยตนเอง (หรือใช้ `modify_sl_tp_by_pips` ของ MT4Sugar)
* **ส่งเฉพาะสิ่งที่เปลี่ยน** ส่งเฉพาะฟิลด์ที่ต้องการอัปเดต; ส่วนที่เหลือให้เป็น `None`
* **เคารพ stops level** SL/TP ใหม่ต้องห่างจากราคาอย่างน้อย `TradeStopsLevel` points ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))
* **pending เทียบกับตลาด** `new_price`/`new_expiration` มีความหมายเฉพาะคำสั่ง pending; สำหรับคำสั่งตลาดที่ fill แล้ว ให้แก้ไข SL/TP
* **การไม่เปลี่ยนแปลงถือเป็นข้อผิดพลาดบนโบรกเกอร์บางราย** การส่งค่าเดิมอาจยก exception แทนที่จะสำเร็จเงียบ ๆ — เรียกเฉพาะเมื่อมีสิ่งที่เปลี่ยนจริง

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ตั้ง SL และ TP บนคำสั่ง

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("แก้ไขแล้ว" if res.order_was_modified else "ไม่มีการเปลี่ยนแปลง")
    return res.order_was_modified
```

### 2) ไล่สต็อป (ย้ายเฉพาะ SL)

ยกสต็อปของฝั่งซื้อเมื่อราคาขยับขึ้น — หนึ่งขั้นของ trailing

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # สำหรับ BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) ตั้งราคาคำสั่ง pending ใหม่

ย้าย BUY LIMIT ที่ค้างอยู่ไปยังระดับใหม่

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ ข้อควรระวัง

* **ราคาแบบสัมบูรณ์** SL/TP/ราคา เป็นราคา ไม่ใช่ระยะ — คำนวณก่อนเรียก
* **สต็อปใกล้เกินไป** การละเมิด `TradeStopsLevel` จะยก `ERR_INVALID_STOPS` (130)
* **การเรียกที่ไม่มีการเปลี่ยนแปลง** การส่งค่าเดิมซ้ำอาจยก exception (`ERR_TRADE_MODIFY_DENIED` 145 / ไม่มีผลลัพธ์) — ป้องกันไว้
* **exception ไม่ใช่รหัส** ความล้มเหลวยก `ApiExceptionMT4`; ห่อด้วย `try/except`

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (ตลาดเปิด)** การแก้ไข SL/TP ของคำสั่งที่เปิดอยู่ส่งกลับ `order_was_modified == True` และค่าใหม่ปรากฏใน [opened_orders](../2. Orders_History/opened_orders.md)
* **SL ใกล้เกินไป** สต็อปที่อยู่ใน `TradeStopsLevel` จะยก `ERR_INVALID_STOPS` (130)
* **ไม่มีการเปลี่ยนแปลง** การใช้ SL/TP เดิมซ้ำอาจส่งกลับ False หรือยก exception — ยืนยันว่าโค้ดทนได้ทั้งสองแบบ

---

## 📚 ดูเพิ่มเติม

* [ส่งคำสั่ง](order_send.md)
* [ปิด / ลบคำสั่ง](order_close_delete.md)
* [คำสั่งที่เปิดอยู่](../2. Orders_History/opened_orders.md)

* **กลับไปที่:** [การดำเนินการเทรด — ภาพรวม](Trading_Operations.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
