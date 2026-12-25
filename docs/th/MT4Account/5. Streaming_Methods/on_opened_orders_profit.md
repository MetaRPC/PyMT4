# สตรีมกำไรคำสั่งที่เปิดอยู่

> ตัวแสดง P/L แบบสดของคำสั่งที่เปิดอยู่ ซึ่งส่งออกตามตัวจับเวลา — พร้อมสแนปช็อตบัญชี

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.on_opened_orders_profit(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **เพย์โหลด:** `OnOpenedOrdersProfitData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** ทุก `timer_period_milliseconds` จะส่งคืน P/L ลอยตัวปัจจุบันของแต่ละคำสั่งที่เปิดอยู่
* **ทำไมจึงต้องใช้** P/L ลอยตัวแบบเรียลไทม์โดยไม่ต้องโพล — แดชบอร์ดความเสี่ยง ตรรกะ trailing/ออกจากตลาด
* **เมื่อใดควรใช้** การติดตาม P/L แบบสดและการทำงานอัตโนมัติตามเป้ากำไร ขับเคลื่อนด้วย `cancellation_event`

---

## 🎯 วัตถุประสงค์

* กำไรแบบสดรายคำสั่ง
* ควบคุมช่วงเวลาการส่งออก
* สแนปช็อตบัญชีคู่กับการอัปเดตแต่ละครั้ง

---

## ลายเซ็นเมธอด

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | ความถี่ในการส่งการอัปเดต ค่าเริ่มต้น 1000 |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อหยุดสตรีม |

---

## ⬆️ เอาต์พุต — เจนเนอเรเตอร์ async ของ `OnOpenedOrdersProfitData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | กลุ่มเหตุการณ์ |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | คำสั่งที่เปิดอยู่พร้อม P/L แบบสด |

แต่ละ `OnOpenedOrdersProfitOrderInfo` มี `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit` และ `type` (`SUB_ORDER_OPERATION_TYPE`)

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ฟิลด์กำไรคือ `order_profit`** (ไม่ใช่ `profit`) บนรายการเหล่านี้
* **ขับเคลื่อนด้วยตัวจับเวลา** การอัปเดตมาตาม `timer_period_milliseconds` โดยไม่ขึ้นกับทิก — จึงได้การอัปเดต P/L แม้ระหว่างการเปลี่ยนราคา
* **enum การดำเนินการเดียวกับ [on_trade](on_trade.md)** `type` ของคำสั่งคือ `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`)
* **ทำงานได้เมื่อตลาดปิด** (ประเมินมูลค่าคำสั่งปัจจุบันใหม่ตามตัวจับเวลา) แม้ P/L จะไม่ขยับหากราคาไม่เปลี่ยน
* **ส่ง `cancellation_event` เสมอ** และ `.set()` เพื่อหยุด — ดู [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) P/L แบบสดรายคำสั่ง

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) แจ้งเตือนเมื่อขาดทุนลอยตัวรวม

หยุดและแจ้งเตือนเมื่อ P/L ลอยตัวรวมทะลุขีดจำกัด

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"ลอยตัว: {total:+.2f}")
        if total <= max_loss:
            print(f"[แจ้งเตือน] ลอยตัว {total:.2f} <= {max_loss} — ลดความเสี่ยง!")
            cancel.set()
            break
```

### 3) ปิดคำสั่งเมื่อถึงเป้ากำไร

เฝ้าดูสตรีมและปิดทิกเก็ตเมื่อกำไรถึงเป้า

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} ถึง {target:.2f} -> ปิดแล้ว")
                cancel.set()
                return
```

---

## ⚠️ ข้อควรระวัง

* **ฟิลด์คือ `order_profit`** ไม่ใช่ `profit` — `AttributeError` ที่พบบ่อย
* **ไม่มีการยกเลิก = รั่ว** หยุดด้วย `cancellation_event` ที่คุณ `.set()`
* **การกระทำภายในลูป** การปิด/แก้ไขจากภายในสตรีมทำได้ แต่ให้งานต่อทิกเบา
* **บัญชีว่าง** เมื่อไม่มีอะไรเปิดอยู่ `opened_orders_with_profit_updated` จะว่าง

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **มีคำสั่งเปิดอยู่** แต่ละการอัปเดตแสดงทิกเก็ตที่เปิดอยู่ของคุณ; `order_profit` ขยับตามราคา
* **ยอดรวม** `order_profit` ที่รวมแล้วใกล้เคียง `equity − balance` จาก [account_summary](../1. Account_Information/account_summary.md)
* **หยุดอย่างสะอาด** `cancellation_event.set()` จบลูปโดยไม่ทิ้งทาสก์ค้าง

---

## 📚 ดูเพิ่มเติม

* [สตรีมทิกเก็ตคำสั่งที่เปิดอยู่](on_opened_orders_tickets.md)
* [สตรีมเหตุการณ์เทรด](on_trade.md)
* [สรุปบัญชี](../1. Account_Information/account_summary.md)
* [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **กลับไปที่:** [เมธอดสตรีม — ภาพรวม](Streaming_Methods.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
