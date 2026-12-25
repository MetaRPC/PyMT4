# สตรีมสถานะการเชื่อมต่อ

> สตรีม async แบบสดของการเปลี่ยนแปลงสถานะการเชื่อมต่อของเทอร์มินัล

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.on_connect_state(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **เพย์โหลด:** `ConnectStateData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** เจนเนอเรเตอร์ async ที่ส่งคืนสถานะการเชื่อมต่อของเทอร์มินัล — ธงเชื่อมต่อ/ยังทำงานอยู่ เซิร์ฟเวอร์และบัญชี พร้อมประทับเวลา
* **ทำไมจึงต้องใช้** เพื่อตอบสนองต่อการเปลี่ยนแปลงของการเชื่อมต่อ (หลุด การกู้คืน) สำหรับการติดตามสถานะการเชื่อมต่อและการกู้คืนอัตโนมัติ
* **เมื่อใดควรใช้** การกำกับดูแลบอทที่รันระยะยาว ขับเคลื่อนด้วย `cancellation_event`

---

## 🎯 วัตถุประสงค์

* ธงเชื่อมต่อ / ยังทำงานอยู่ของเซสชันเทอร์มินัล
* บริบทของเซิร์ฟเวอร์และบัญชี
* ประทับเวลาของเหตุการณ์และข้อความข้อผิดพลาดใด ๆ

---

## ลายเซ็นเมธอด

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // ละเว้นสำหรับเซสชันปัจจุบัน
}
```

**ข้อความเพย์โหลด:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // เช่น "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `terminal_ids` | list[str], ไม่บังคับ | จำกัดเฉพาะรหัสเทอร์มินัลที่ระบุ; ละเว้นสำหรับเซสชันปัจจุบัน |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อหยุดสตรีม |

---

## ⬆️ เอาต์พุต — เจนเนอเรเตอร์ async ของ `ConnectStateData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `state` | `str` | ป้ายสถานะ (เช่น `"Connected"`) |
| `is_connected` | `bool` | เซสชันเชื่อมต่อกับเซิร์ฟเวอร์แล้ว |
| `is_alive` | `bool` | เทอร์มินัลยังทำงานอยู่ |
| `api_is_alive` | `bool` | ชั้น API ยังทำงานอยู่ |
| `server` | `str` | ชื่อเซิร์ฟเวอร์ |
| `account` | `int` | ล็อกอินบัญชี |
| `error_message` | `str` | ข้อความข้อผิดพลาด หากมี |
| `timestamp` | `datetime` | เวลาของเหตุการณ์ |
| `id` | `str` | รหัสเทอร์มินัล/เซสชัน |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **`state` เป็นสตริง** ไม่ใช่ enum — เปรียบเทียบกับป้ายอย่าง `"Connected"` หรืออาศัยค่าบูลีน `is_connected` / `is_alive`
* **ธงความพร้อมใช้งานสามตัว** `is_connected` (ไปยังโบรกเกอร์), `is_alive` (เทอร์มินัล), `api_is_alive` (เกตเวย์) — เซสชันปกติจะมีทั้งสามค่าเป็นจริง
* **ตรวจ `error_message`** เมื่อธงพลิกเป็นเท็จ — ฟิลด์นี้มีเหตุผล
* **ทำงานได้โดยไม่ขึ้นกับเวลาตลาด** — รายงานสถานะการเชื่อมต่อของเซสชัน ไม่ใช่ราคา
* **ส่ง `cancellation_event` เสมอ** และ `.set()` เพื่อหยุด — ดู [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) เฝ้าดูสถานะการเชื่อมต่อ

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} connected={ev.is_connected} alive={ev.is_alive} "
                  f"server={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) รอจนกว่าจะเชื่อมต่อ

บล็อกจนกว่าเซสชันจะรายงานว่าเป็นเซสชันปกติ (พร้อมหมดเวลา)

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) แจ้งเตือนเมื่อหลุดการเชื่อมต่อ

เรียกคอลแบ็กทันทีที่การเชื่อมต่อหลุด

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ ข้อควรระวัง

* **`state` เป็นข้อความอิสระ** ใช้ธงบูลีนแทนการจับคู่สตริงเมื่อทำได้
* **ไม่มีการยกเลิก = รั่ว** หยุดด้วย `cancellation_event` ที่คุณ `.set()`
* **เหตุการณ์มาห่าง ๆ** สถานะถูกรายงานเมื่อมีการเปลี่ยนแปลง/สัญญาณเป็นระยะ — อย่าคาดหวังสตรีมที่สม่ำเสมอ; ใช้การหมดเวลาเมื่อรอ

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เซสชันปกติ** ไม่นานหลังเชื่อมต่อ เหตุการณ์มี `state == "Connected"` พร้อมธงความพร้อมใช้งานทั้งสามเป็นจริง
* **`wait_connected`** ส่งคืน True บนเซสชันเดโมที่ใช้งานได้ภายในเวลาที่กำหนด
* **หยุดอย่างสะอาด** `cancellation_event.set()` จบลูปโดยไม่ทิ้งทาสก์ค้าง

---

## 📚 ดูเพิ่มเติม

* [สตรีมเหตุการณ์เทรด](on_trade.md)
* [สตรีมกำไรคำสั่งที่เปิดอยู่](on_opened_orders_profit.md)
* [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **กลับไปที่:** [เมธอดสตรีม — ภาพรวม](Streaming_Methods.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
