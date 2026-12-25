# คำสั่งที่เปิดอยู่

> คำสั่งที่เปิดอยู่ในขณะนี้ทุกรายการ (ตลาด **และ** pending) พร้อมรายละเอียดครบ ตามลำดับการเรียงที่คุณเลือก

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.opened_orders(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 สรุปสั้นๆ

* **คืออะไร** รายการคำสั่งที่ยังมีผลบนบัญชีแบบครบ — ทั้งโพซิชันตลาดและคำสั่ง pending ที่รออยู่ — แต่ละรายการมีราคา, SL/TP, กำไร, magic และเวลา
* **ทำไมจึงต้องใช้** เพื่อตรวจสอบ จัดการ หรือปิดสถานะที่เปิดอยู่ในขณะนี้
* **เมื่อไรควรใช้** เมื่อต้องการรายละเอียดคำสั่ง หากต้องการเพียงหมายเลขทิกเก็ต ให้ใช้ [opened_orders_tickets](opened_orders_tickets.md) (ถูกกว่า)

---

## 🎯 วัตถุประสงค์

* คำสั่งตลาดและ pending ที่เปิดอยู่ทั้งหมดในการเรียกครั้งเดียว
* รายละเอียดครบต่อคำสั่ง (ราคา, SL/TP, กำไร, swap, magic)
* เลือกได้ว่าจะเรียงลำดับอย่างไร
* กรองในโค้ดของคุณตามสัญลักษณ์ / magic / ฝั่ง

---

## ลายเซ็นเมธอด

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**ข้อความ Payload:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | ลำดับการเรียง; ค่าเริ่มต้นคือ `SORT_BY_OPEN_TIME_ASC` |
| `deadline` | datetime, ไม่บังคับ | เดดไลน์ UTC แบบสัมบูรณ์ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OpenedOrdersData`

`order_infos` — รายการของ `OpenedOrderInfo`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `ticket` | `int` | ทิกเก็ตคำสั่ง |
| `symbol` | `str` | สัญลักษณ์ |
| `order_type` | `OpenedOrderType` (`int`) | การดำเนินการ (`OO_OP_*`) |
| `lots` | `float` | ปริมาณ |
| `open_price` | `float` | ราคาเปิด / ราคา pending |
| `stop_loss` / `take_profit` | `float` | ราคา SL / TP (เป็น 0 หากยังไม่ได้ตั้ง) |
| `profit` | `float` | กำไรลอยตัวปัจจุบัน |
| `swap` / `commision` | `float` | Swap / ค่าคอมมิชชัน (สังเกตการสะกดใน proto ว่า `commision`) |
| `magic_number` | `int` | รหัส Expert/magic |
| `comment` | `str` | คอมเมนต์ของคำสั่ง |
| `open_time` / `_utc` | `datetime` | เวลาเปิด (เซิร์ฟเวอร์ / UTC) |
| `expiration_time` / `_utc` | `datetime` | เวลาหมดอายุของคำสั่ง pending |

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `EnumOpenedOrderSortType` — อินพุต `sort_mode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | ตามเวลาเปิด จากน้อยไปมาก |
| `SORT_BY_OPEN_TIME_DESC` | 1 | ตามเวลาเปิด จากมากไปน้อย |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | ตามรหัสทิกเก็ต จากน้อยไปมาก |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | ตามรหัสทิกเก็ต จากมากไปน้อย |

### `OpenedOrderType` — ฟิลด์ `order_type`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | ซื้อตลาด |
| `OO_OP_SELL` | 1 | ขายตลาด |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | รายการยอดคงเหลือ (เทรดไม่ได้) |
| `OO_OP_CREDIT` | 7 | รายการเครดิต (เทรดไม่ได้) |

> ใน Python เข้าถึงค่าผ่าน `account_helper_pb2.OpenedOrderType.OO_OP_BUY`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ตลาดและ pending อยู่ในรายการเดียวกัน** `order_type` ใช้แยกประเภท: `OO_OP_BUY`/`OO_OP_SELL` คือคำสั่งตลาดที่ fill แล้ว; แบบ `*LIMIT`/`*STOP` คือคำสั่ง pending ที่รออยู่
* **ฝั่งซื้อกับฝั่งขาย** ฝั่งซื้อ = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; ค่าคี่ (1,3,5) คือฝั่งขาย
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** เป็นรายการบัญชี ไม่ใช่คำสั่งที่เทรดได้ — ข้ามเมื่อรวมสถานะที่เปิดอยู่
* **`profit` เป็นกำไรลอยตัว** และไม่รวม `swap`/`commision`; บวกเข้าไปเพื่อได้ต้นทุนถือครองที่แท้จริง
* **การสะกดใน proto:** ฟิลด์ค่าคอมมิชชันคือ `commision` (s ตัวเดียว) — ใช้ตามนั้น
* **ทางเลือกแบบเบา:** [opened_orders_tickets](opened_orders_tickets.md) ส่งกลับเฉพาะหมายเลขทิกเก็ต สำหรับการสำรวจแบบเร็ว

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ตารางคำสั่งที่เปิดอยู่

พิมพ์ภาพรวมที่อ่านง่ายของทุกคำสั่งที่เปิดอยู่ในขณะนี้

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "ซื้อ",   ah.OpenedOrderType.OO_OP_SELL: "ขาย",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "ซื้อ LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "ขาย LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "ซื้อ STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "ขาย STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'ทิกเก็ต':>10} {'สัญลักษณ์':<8} {'ประเภท':<10} {'ล็อต':>6} {'ราคา':>10} {'กำไร':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"กำไรลอยตัวรวม: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) เฉพาะคำสั่งของบอทฉัน

กรองด้วย `magic_number` เพื่อแยกคำสั่งที่กลยุทธ์หนึ่งเปิดไว้

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} คำสั่ง, สุทธิ {floating:+.2f}")
    return mine
```

### 3) สถานะสุทธิต่อสัญลักษณ์

รวมล็อตที่มีเครื่องหมายต่อสัญลักษณ์ เพื่อดูสถานะตามทิศทางจริง (เฉพาะคำสั่งตลาด)

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "ซื้อสุทธิ" if lots > 0 else "ขายสุทธิ" if lots < 0 else "ไม่มีสถานะ"
        print(f"{sym:<8} {lots:+.2f} ล็อต ({side})")
    return dict(net)
```

---

## ⚠️ ข้อควรระวัง

* **คำสั่ง pending ยังไม่มีกำไร** คำสั่ง `*LIMIT`/`*STOP` ยังไม่ fill — `profit` เป็น 0; อย่านับเป็นสถานะที่เปิดอยู่
* **ข้ามแถวยอดคงเหลือ/เครดิต** `OO_OP_BALANCE` / `OO_OP_CREDIT` ปรากฏที่นี่แต่ไม่ใช่การเทรด — ตัดออกจากการคำนวณล็อต/สถานะ
* **SL/TP เป็น 0 หมายถึง "ยังไม่ได้ตั้ง"** ไม่ใช่ราคาเป็นศูนย์
* **ภาพนิ่ง** รายการสะท้อนช่วงเวลาที่เรียก; ใช้ [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) เพื่อตอบสนองต่อการเปลี่ยนแปลงแบบสด

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **บัญชีที่ไม่มีสถานะ** `order_infos` ว่าง; ตารางพิมพ์ยอดรวมเป็นศูนย์โดยไม่มีข้อผิดพลาด
* **เมื่อมีคำสั่งตลาดเปิดอยู่** ทิกเก็ตใหม่ปรากฏพร้อม `order_type == OO_OP_BUY`/`OO_OP_SELL` และ `open_price` ที่สมเหตุสมผล
* **ตัวกรอง magic** เปิดสองคำสั่งด้วย magic ต่างกัน แล้วยืนยันว่า `my_orders()` ส่งกลับเฉพาะรายการที่ตรงกัน

---

## 📚 ดูเพิ่มเติม

* [ทิกเก็ตคำสั่งที่เปิดอยู่](opened_orders_tickets.md)
* [ประวัติคำสั่ง](orders_history.md)
* [ส่งคำสั่ง](../4. Trading_Operations/order_send.md)

* **กลับไปที่:** [คำสั่งและประวัติ — ภาพรวม](Orders_History.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
