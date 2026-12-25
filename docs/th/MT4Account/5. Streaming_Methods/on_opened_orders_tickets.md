# สตรีมทิกเก็ตคำสั่งที่เปิดอยู่

> สตรีมเป็นระยะของรายการทิกเก็ตที่เปิดอยู่แบบสด — โพซิชันและคำสั่ง pending

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.on_opened_orders_tickets(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **เพย์โหลด:** `OnOpenedOrdersTicketsData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** สัญญาณเป็นระยะน้ำหนักเบา: ทุก `pull_interval_milliseconds` จะส่งคืนรายการทิกเก็ตปัจจุบันของโพซิชันที่เปิดอยู่และคำสั่ง pending
* **ทำไมจึงต้องใช้** การติดตามแบบประหยัดว่า "ตอนนี้มีอะไรเปิดอยู่?" โดยไม่ดึงรายละเอียดคำสั่งเต็ม
* **เมื่อใดควรใช้** การตรวจจับการเปลี่ยนแปลงและความพร้อมใช้งาน สำหรับรายละเอียดเต็ม ให้ดึง [opened_orders](../2. Orders_History/opened_orders.md) เมื่อมีสิ่งเปลี่ยนแปลง

---

## 🎯 วัตถุประสงค์

* รายการทิกเก็ตโพซิชันและ pending แยกกัน
* ช่วงเวลาการสุ่มตัวอย่างฝั่งเซิร์ฟเวอร์
* เพย์โหลดขั้นต่ำสำหรับลูปติดตาม

---

## ลายเซ็นเมธอด

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | ความถี่ที่เซิร์ฟเวอร์สุ่มตัวอย่างรายการทิกเก็ต ค่าเริ่มต้น 500 |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อหยุดสตรีม |

---

## ⬆️ เอาต์พุต — เจนเนอเรเตอร์ async ของ `OnOpenedOrdersTicketsData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | ทิกเก็ตโพซิชันที่เปิดอยู่ (คำสั่งตลาด) |
| `pending_order_tickets` | `list[int]` | ทิกเก็ตคำสั่ง pending |
| `server_time` / `server_time_utc` | `datetime` | เวลาสุ่มตัวอย่าง (เซิร์ฟเวอร์ / UTC) |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **โพซิชันและคำสั่ง pending แยกกันที่นี่** — ต่างจาก [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) แบบครั้งเดียว ซึ่งส่งคืนรายการแบนชุดเดียว
* **ปรับ `pull_interval_milliseconds`** 500 ms ตอบสนองได้ดี; เพิ่มค่า (เช่น 2000) เพื่อลดความถี่สำหรับกลยุทธ์ที่ช้า
* **ดึงรายละเอียดเมื่อมีการเปลี่ยนแปลง** เมื่อชุดทิกเก็ตเปลี่ยน ให้เรียก [opened_orders](../2. Orders_History/opened_orders.md) ครั้งเดียว — อย่าสตรีมรายละเอียดเต็ม
* **ส่ง `cancellation_event` เสมอ** และ `.set()` เพื่อหยุด — ดู [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* **สัญญาณเป็นระยะนี้ทำงานได้แม้ตลาดปิด** (สุ่มตัวอย่างสถานะปัจจุบัน ไม่ใช่ทิก)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) สัญญาณเป็นระยะของทิกเก็ตที่เปิดอยู่

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"positions={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) ตรวจจับโพซิชันที่เปิด / ปิด

หาผลต่างของตัวอย่างต่อเนื่องและดำเนินการเฉพาะเมื่อมีการเปลี่ยนแปลง

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("เปิด:", now - prev, "ปิด:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) ตอบสนองเมื่อมีคำสั่ง pending ปรากฏ

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ ข้อควรระวัง

* **มีเฉพาะรหัส** ไม่มีราคา/กำไรที่นี่ — ดึง [opened_orders](../2. Orders_History/opened_orders.md) สำหรับรายละเอียด
* **ไม่มีการยกเลิก = รั่ว** หยุดด้วย `cancellation_event` ที่คุณ `.set()`
* **การแลกของช่วงเวลา** `pull_interval_milliseconds` ที่เล็กเกินไปจะถี่เกินไป; ที่ใหญ่เกินไปจะหน่วง — ปรับตามความต้องการ

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **มีคำสั่งอยู่แล้ว** เมื่อมีคำสั่งเปิดอยู่ `position_tickets` ตรงกับ [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) แบบครั้งเดียว
* **การตรวจจับการเปลี่ยนแปลง** เปิดแล้วปิดคำสั่ง และยืนยันว่าผลต่างรายงานครั้งหนึ่งเมื่อเปิด ครั้งหนึ่งเมื่อปิด
* **หยุดอย่างสะอาด** `cancellation_event.set()` จบลูปโดยไม่ทิ้งทาสก์ค้าง

---

## 📚 ดูเพิ่มเติม

* [ทิกเก็ตคำสั่งที่เปิดอยู่](../2. Orders_History/opened_orders_tickets.md)
* [สตรีมกำไรคำสั่งที่เปิดอยู่](on_opened_orders_profit.md)
* [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **กลับไปที่:** [เมธอดสตรีม — ภาพรวม](Streaming_Methods.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
