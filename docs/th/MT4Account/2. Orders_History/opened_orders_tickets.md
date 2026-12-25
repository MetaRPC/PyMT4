# ทิกเก็ตคำสั่งที่เปิดอยู่

> เฉพาะหมายเลขทิกเก็ตของคำสั่งที่เปิดอยู่ในขณะนี้ — วิธีสำรวจที่ถูกที่สุดว่า "ตอนนี้มีอะไรเปิดอยู่"

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.opened_orders_tickets(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 สรุปสั้นๆ

* **คืออะไร** รายการหมายเลขทิกเก็ตที่เปิดอยู่แบบไม่แยกกลุ่ม — ไม่มีราคา ไม่มีกำไร มีเพียงรหัส
* **ทำไมจึงต้องใช้** Payload ขั้นต่ำสำหรับการตรวจความถี่สูงว่า "มีอะไรเปิดอยู่ / มีการเปลี่ยนแปลงหรือไม่"
* **เมื่อไรควรใช้** ลูปสำรวจ เมื่อต้องการรายละเอียดจริง ให้เรียก [opened_orders](opened_orders.md)

---

## 🎯 วัตถุประสงค์

* Payload ขั้นต่ำ — เฉพาะรหัสทิกเก็ต
* เรียกได้ถูกในลูปที่ถี่
* จับคู่กับ [opened_orders](opened_orders.md) เพื่อดึงรายละเอียดเฉพาะเมื่อมีบางอย่างเปลี่ยน

---

## ลายเซ็นเมธอด

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**ข้อความ Payload:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // ทิกเก็ตคำสั่งที่เปิดอยู่ (ตลาด + pending)
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `deadline` | datetime, ไม่บังคับ | เดดไลน์ UTC แบบสัมบูรณ์ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OpenedOrdersTicketsData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `tickets` | `list[int]` | หมายเลขทิกเก็ตของคำสั่งที่เปิดอยู่ทั้งหมด (ตลาด + pending) |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **รายการชุดเดียวแบบไม่แยกกลุ่ม** ต่างจากสตรีม [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (ซึ่งแยกโพซิชันออกจาก pending) เมธอดนี้ส่งกลับรายการ `tickets` ชุดเดียวที่ครอบคลุมทั้งสองแบบ
* **การคำนวณด้วย set ช่วยได้มาก** แปลงเป็น `set` เพื่อเทียบกับการสำรวจครั้งก่อน แล้วเห็นว่าอะไรเปิดหรือปิด
* **ดึงรายละเอียดเฉพาะเมื่อมีการเปลี่ยน** สำรวจเมธอดนี้; เมื่อ set เปลี่ยน ให้เรียก [opened_orders](opened_orders.md) ครั้งเดียวเพื่อได้รายละเอียดใหม่ — ถูกกว่าการดึงรายละเอียดเต็มทุก tick มาก

---

## 🔗 ตัวอย่างการใช้งาน

### 1) มีอะไรเปิดอยู่หรือไม่?

การตรวจแบบบรรทัดเดียวว่ามีคำสั่งเปิดอยู่หรือมีสถานะหรือไม่

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) ตรวจจับการเปิด / ปิดระหว่างการสำรวจ

เทียบภาพนิ่งสองชุด เพื่อตอบสนองเฉพาะเมื่อชุดคำสั่งที่เปิดอยู่เปลี่ยน

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("เปิด:", sorted(opened))
        if closed:
            print("ปิด:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) สำรวจแบบถูก ดึงรายละเอียดเมื่อมีการเปลี่ยน

ดึงรายละเอียดคำสั่งเต็มเฉพาะเมื่อชุดทิกเก็ตเปลี่ยนจริง

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # เรียกรายละเอียดครั้งเดียว เฉพาะเมื่อจำเป็น
        print(f"ตอนนี้มีคำสั่งเปิดอยู่ {len(details.order_infos)} รายการ")
        return now, details
    return now, None
```

---

## ⚠️ ข้อควรระวัง

* **มีเฉพาะรหัส** ที่นี่ไม่มีราคา, SL/TP หรือกำไร — อย่าตัดสินใจเรื่องความเสี่ยงจากการเรียกนี้เพียงอย่างเดียว
* **ตลาด + pending ปนกัน** รายการไม่ได้บอกว่าทิกเก็ตใด fill แล้วหรือยังรออยู่; ใช้ [opened_orders](opened_orders.md) สำหรับเรื่องนั้น
* **ว่างเมื่อไม่มีสถานะ** ไม่มีคำสั่งเปิดอยู่ → รายการ `tickets` ว่าง

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **บัญชีที่ไม่มีสถานะ** `tickets` ว่าง
* **หลังเปิดคำสั่ง** ทิกเก็ตใหม่ปรากฏใน `tickets` และตรงกับทิกเก็ตที่ [order_send](../4. Trading_Operations/order_send.md) ส่งกลับ
* **ตรรกะการเทียบ** เปิดแล้วปิดคำสั่งข้ามการสำรวจสองครั้ง แล้วยืนยันว่าตัวตรวจจับการเปลี่ยนแปลงรายงานครั้งหนึ่งว่าเปิด และครั้งหนึ่งว่าปิด

---

## 📚 ดูเพิ่มเติม

* [คำสั่งที่เปิดอยู่](opened_orders.md)
* [ประวัติคำสั่ง](orders_history.md)
* [สตรีมทิกเก็ตคำสั่งที่เปิดอยู่](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **กลับไปที่:** [คำสั่งและประวัติ — ภาพรวม](Orders_History.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
