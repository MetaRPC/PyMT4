# ปิด / ลบคำสั่ง

> ปิดคำสั่งตลาด (ทั้งหมดหรือบางส่วน) หรือลบคำสั่ง pending — การเรียกครั้งเดียวสำหรับทั้งสองอย่าง

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.order_close_delete(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คือ** ปิดคำสั่งตลาดที่ fill แล้ว (ทั้งก้อนหรือบางส่วน) หรือลบคำสั่ง pending ที่ค้างอยู่ — เซิร์ฟเวอร์เลือกการกระทำที่ถูกต้องตามชนิดคำสั่ง
* **ทำไมจึงต้องใช้** เพื่อออกจากโพซิชัน รับกำไรบางส่วน หรือยกเลิกคำสั่ง pending
* **เมื่อใดควรใช้** การทำกำไร/ตัดขาดทุน การลดขนาดทีละส่วน หรือการเก็บกวาด เมธอด `close` / `close_all` / `cancel_pendings` ของ MT4Sugar ห่อเมธอดนี้ไว้

---

## 🎯 วัตถุประสงค์

* ปิดคำสั่งตลาดทั้งก้อน
* ปิดคำสั่งตลาดบางส่วน (ส่ง `lots`)
* ลบคำสั่ง pending
* ทราบว่าการกระทำใดเกิดขึ้นผ่าน `mode`

---

## ลายเซ็นเมธอด

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // ปริมาณปิดบางส่วน; ละไว้หากปิดทั้งหมด
  double closing_price = 3;   // ราคาปิดตลาด (ไม่บังคับ)
  int32 slippage = 4;
}
```

**ข้อความ Payload:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // การกระทำที่เกิดขึ้น
  string history_order_comment = 2;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `order_ticket` | `int` | ticket ที่จะปิดหรือลบ |
| `lots` | float, ไม่บังคับ | ล็อตที่จะปิด (บางส่วน); ละไว้เพื่อปิดทั้งหมด |
| `closing_price` | float, ไม่บังคับ | ราคาปิดสำหรับคำสั่งตลาด |
| `slippage` | int, ไม่บังคับ | สลิปเพจสูงสุดเป็น points |
| `deadline` | datetime, ไม่บังคับ | deadline แบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OrderCloseDeleteData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | ว่าปิดคำสั่งตลาด หรือลบคำสั่ง pending |
| `history_order_comment` | `str` | คอมเมนต์ประวัติ/การปิดที่ได้ |

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `OrderCloseDeleteMode` — ฟิลด์ `mode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | ปิดคำสั่งตลาดแล้ว |
| `OCD_PENDING_ORDER` | 1 | ลบคำสั่ง pending แล้ว |

> เข้าถึงผ่าน `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **การเรียกครั้งเดียว ทำได้ทั้งสองอย่าง** คุณไม่ต้องเลือกปิดหรือลบ — เซิร์ฟเวอร์ทำตามชนิดคำสั่งและรายงานใน `mode`
* **ปิดบางส่วน** ส่ง `lots` ที่น้อยกว่า volume ของคำสั่ง; ส่วนที่เหลือยังเปิดอยู่เป็น ticket แยก
* **การลบ pending ละเลย `lots`** สำหรับคำสั่ง pending ทั้งก้อนจะถูกลบ
* **ตลาดต้องเปิด** จึงจะปิดคำสั่งตลาดได้ — ตลาดปิดวันหยุด/ปิดเซสชันจะยก `ERR_MARKET_CLOSED` (132)
* **ออกจากหลายคำสั่ง** หากต้องการปิดหลายคำสั่ง ให้ใช้ `close_all` / `cancel_pendings` ของ MT4Sugar แทนการวนลูปเมธอดนี้ด้วยมือ

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ปิดคำสั่งทั้งก้อน

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "ปิดตลาด" if res.mode == 0 else "ลบ pending"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) ปิดบางส่วน (ลดขนาดทีละส่วน)

ปิดครึ่งหนึ่งของโพซิชัน แล้วปล่อยส่วนที่เหลือให้วิ่งต่อ

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: ปิด {half} ล็อต ส่วนที่เหลือยังเปิดอยู่")
```

### 3) ปิดทุกอย่างบนสัญลักษณ์หนึ่ง

ดึงคำสั่งที่เปิดอยู่ แล้วปิดแต่ละ ticket ที่ตรงกัน

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"ปิดแล้ว #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} ล้มเหลว: {e}")
```

---

## ⚠️ ข้อควรระวัง

* **ตลาดปิด** การปิดคำสั่งตลาดเมื่อเซสชันปิดจะยก `ERR_MARKET_CLOSED` (132) — คำสั่ง pending มักยังลบได้
* **ข้อจำกัดการปิดบางส่วน** `lots` ต้องเคารพ volume step ของสัญลักษณ์ และต้อง ≤ volume ของคำสั่ง
* **exception ไม่ใช่รหัส** ความล้มเหลวยก `ApiExceptionMT4`; ห่อด้วย `try/except`
* **ปิดไปแล้ว** การปิด ticket ที่หายไปแล้วจะยก exception — ทนต่อกรณีนี้ในลูปเก็บกวาด

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เปิดแล้วปิด (ตลาดเปิด)** [order_send](order_send.md) แล้ว `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket ออกจาก [opened_orders](../2. Orders_History/opened_orders.md)
* **ลบ pending** วางคำสั่ง pending แล้วลบ → `mode == OCD_PENDING_ORDER`
* **บางส่วน** ปิดบางส่วนของโพซิชัน 0.02 แล้วยืนยันว่าเหลือ 0.01 ยังเปิดอยู่

---

## 📚 ดูเพิ่มเติม

* [ส่งคำสั่ง](order_send.md)
* [แก้ไขคำสั่ง](order_modify.md)
* [ปิดคำสั่งด้วยคำสั่งตรงข้าม](order_close_by.md)

* **กลับไปที่:** [การดำเนินการเทรด — ภาพรวม](Trading_Operations.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
