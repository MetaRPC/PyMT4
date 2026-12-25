# สตรีมเหตุการณ์เทรด

> สตรีม async แบบสดของเหตุการณ์เทรด — คำสั่งถูกเปิด อัปเดต และถูกลบ

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.on_trade(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **เพย์โหลด:** `OnTradeData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** เจนเนอเรเตอร์ async ที่ทำงานทุกครั้งที่วงจรชีวิตของคำสั่งเปลี่ยน — ใหม่ ถูกแก้ไข ปิด/ถูกลบ
* **ทำไมจึงต้องใช้** เพื่อตอบสนองทันทีต่อกิจกรรมของคำสั่ง (ตัวติดตาม ตัวคัดลอก แดชบอร์ด) แทนการโพล
* **เมื่อใดควรใช้** ตรรกะที่ขับเคลื่อนด้วยเหตุการณ์รอบคำสั่งใด ๆ ขับเคลื่อนด้วย `cancellation_event`

---

## 🎯 วัตถุประสงค์

* เหตุการณ์คำสั่งใหม่ / อัปเดต / ถูกลบ
* ประเภทการดำเนินการรายคำสั่ง (`SUB_OP_*`)
* ประเภทกลุ่มเหตุการณ์ (กำไรเทียบกับอัปเดต)
* สแนปช็อตบัญชีคู่กับแต่ละเหตุการณ์

---

## ลายเซ็นเมธอด

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OnTradeRequest {}
```

**ข้อความเพย์โหลด:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // แต่ละรายการมี previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อหยุดสตรีม |

---

## ⬆️ เอาต์พุต — เจนเนอเรเตอร์ async ของ `OnTradeData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | กลุ่มเหตุการณ์ (กำไรเทียบกับอัปเดต) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | คำสั่งที่เพิ่งเปิด/วาง |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | คำสั่งที่เปลี่ยน (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | คำสั่งที่ปิด / ลบ |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | คำสั่งที่ย้ายไปประวัติ |

แต่ละ `OnTradeOrderInfo` มี `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit` และ `type` (`SUB_ORDER_OPERATION_TYPE`)

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — ฟิลด์ `type`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `OrderProfit` | 0 | กลุ่มอัปเดตกำไร |
| `OrderUpdate` | 1 | การเปลี่ยนแปลงวงจรชีวิตของคำสั่ง |

### `SUB_ORDER_OPERATION_TYPE` — `type` ของคำสั่ง

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | ซื้อตลาด |
| `SUB_OP_SELL` | 1 | ขายตลาด |
| `SUB_OP_BUYLIMIT` | 2 | ซื้อแบบลิมิต |
| `SUB_OP_SELLLIMIT` | 3 | ขายแบบลิมิต |
| `SUB_OP_BUYSTOP` | 4 | ซื้อแบบสต็อป |
| `SUB_OP_SELLSTOP` | 5 | ขายแบบสต็อป |

> เข้าถึงผ่าน `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` และ
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **สี่ถังต่อเหตุการณ์** `event_data` แยกการเปลี่ยนแปลงเป็น `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — วนรายการที่คุณสนใจ
* **การอัปเดตมีก่อน/หลัง** แต่ละรายการใน `updated_orders` มี `.previous` และ `.current` (ทั้งคู่เป็น `OnTradeOrderInfo`) — หาผลต่างเพื่อดูว่าอะไรเปลี่ยนจริง (เช่น SL/TP)
* **enum การดำเนินการของคำสั่งต่างจากการเทรด** สตรีมใช้ `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`) ไม่ใช่ `OC_OP_*` ที่ [order_send](../4. Trading_Operations/order_send.md) ใช้ — การดำเนินการเดียวกัน แต่คนละ enum
* **ส่ง `cancellation_event` เสมอ** และ `.set()` เพื่อหยุด — ดู [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* **ไม่มีเหตุการณ์หากไม่มีกิจกรรม** หากไม่มีการเทรด จะไม่มีค่าถูกส่ง — ใช้การหมดเวลาเมื่อคาดว่าจะเงียบ

---

## 🔗 ตัวอย่างการใช้งาน

### 1) บันทึกคำสั่งใหม่

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "ซื้อ",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "ขาย",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "ซื้อลิมิต",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "ขายลิมิต",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "ซื้อสต็อป",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "ขายสต็อป",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[ใหม่] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### 2) เฝ้าดูการเปลี่ยน SL/TP

ใช้คู่ `previous`/`current` เพื่อรายงานว่าอะไรขยับจริง

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[แก้ไข] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) เรียกคอลแบ็กเมื่อมีการปิดใด ๆ

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ ข้อควรระวัง

* **enum ผิด** การดำเนินการของคำสั่งที่นี่คือ `SUB_OP_*` ไม่ใช่ `OC_OP_*` — การผสมกันจะไม่ตรงกันอย่างเงียบ ๆ
* **ไม่มีการยกเลิก = รั่ว** หยุดสตรีมด้วย `cancellation_event` ที่คุณ `.set()` เสมอ
* **ช่วงเงียบ** ไม่มีกิจกรรมการเทรด → ไม่มีเหตุการณ์; อย่าบล็อกตลอดไป ใช้การหมดเวลา
* **การอัปเดตต้องดูก่อน/หลัง** เปรียบเทียบ `previous` กับ `current` แทนการสมมติว่าอะไรเปลี่ยน

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **ตลาดเปิด** เปิดแล้วปิดคำสั่ง 0.01 ขณะสมัครรับ — จะเห็นใน `new_orders` แล้วตามด้วย `removed_orders`
* **การแก้ไข** เปลี่ยน SL ของคำสั่งและยืนยันว่าปรากฏใน `updated_orders` โดย `previous`/`current` ต่างกัน
* **หยุดอย่างสะอาด** `cancellation_event.set()` จบ `async for` โดยไม่ทิ้งทาสก์ค้าง

---

## 📚 ดูเพิ่มเติม

* [สตรีมทิกสัญลักษณ์](on_symbol_tick.md)
* [สตรีมกำไรคำสั่งที่เปิดอยู่](on_opened_orders_profit.md)
* [ส่งคำสั่ง](../4. Trading_Operations/order_send.md)
* [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **กลับไปที่:** [เมธอดสตรีม — ภาพรวม](Streaming_Methods.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
