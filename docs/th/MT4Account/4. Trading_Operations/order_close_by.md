# ปิดคำสั่งด้วยคำสั่งตรงข้าม

> ปิดคำสั่งด้วยคำสั่งทิศตรงข้ามบนสัญลักษณ์เดียวกัน — หักล้าง hedge ในการดำเนินการครั้งเดียว

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.order_close_by(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คือ** ปิดคำสั่งหนึ่งโดยใช้คำสั่งทิศตรงข้ามบนสัญลักษณ์เดียวกัน โดยหักล้างกันเอง
* **ทำไมจึงต้องใช้** เพื่อคลาย hedge ด้วยการปิด (คำสั่งซื้อและคำสั่งขายบนสัญลักษณ์เดียวกัน) ในการดำเนินการครั้งเดียว แทนการปิดทีละขา
* **เมื่อใดควรใช้** เมื่อถือคำสั่งทิศตรงข้ามบนสัญลักษณ์เดียว และต้องการหักล้างกัน

---

## 🎯 วัตถุประสงค์

* ปิดด้วยคำสั่งตรงข้ามระหว่างสอง ticket ที่ทิศตรงข้ามกัน
* หักล้าง hedge ในการเรียกครั้งเดียว
* ได้ราคาปิด / กำไรที่ได้

---

## ลายเซ็นเมธอด

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**ข้อความ Payload:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `ticket_to_close` | `int` | ticket ที่จะถูกปิด |
| `opposite_ticket_closing_by` | `int` | ticket ทิศตรงข้ามที่ใช้ปิด |
| `deadline` | datetime, ไม่บังคับ | deadline แบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OrderCloseByData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `close_price` | `float` | ราคาที่การปิดด้วยคำสั่งตรงข้ามเสร็จสิ้น |
| `profit` | `float` | กำไรที่รับรู้จากการดำเนินการนี้ |
| `close_time` / `close_time_utc` | `datetime` | เวลาปิด (เซิร์ฟเวอร์ / UTC) |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ทั้งสองขาต้องทิศตรงข้ามและเป็นสัญลักษณ์เดียวกัน** BUY และ SELL บนตราสารเดียวกัน; การปิดด้วยคำสั่งตรงข้ามจะหักล้างกัน
* **ลำดับของ ticket สำคัญ** `ticket_to_close` คือตัวที่ถูกปิด; `opposite_ticket_closing_by` คือคำสั่งฝั่งตรงข้าม
* **การรองรับของโบรกเกอร์ต่างกัน** โบรกเกอร์บางรายไม่อนุญาตการปิดด้วยคำสั่งตรงข้าม (และต้องอนุญาต hedging); การตั้งค่าที่ไม่รองรับจะยก `ApiExceptionMT4`
* **ทางเลือก:** ปิดแต่ละขาแยกกันด้วย [order_close_delete](order_close_delete.md) หากใช้การปิดด้วยคำสั่งตรงข้ามไม่ได้
* **ตลาดต้องเปิด** — เซสชันที่ปิดจะยก `ERR_MARKET_CLOSED` (132)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ปิดคำสั่งหนึ่งด้วยอีกคำสั่ง

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"ปิด #{ticket} ด้วย #{opposite}: กำไร={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) หักล้าง hedge บนสัญลักษณ์หนึ่ง

หาคำสั่งซื้อและคำสั่งขายบนสัญลักษณ์เดียวกัน แล้วปิดหักล้างกัน

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"หักล้าง {symbol} แล้ว: กำไร={res.profit:+.2f}")
        return res
    print(f"ไม่มีคู่ทิศตรงข้ามบน {symbol}")
```

---

## ⚠️ ข้อควรระวัง

* **ต้องเป็นคู่ทิศตรงข้ามจริง** สัญลักษณ์เดียวกัน ทิศตรงข้าม — มิฉะนั้นการเรียกจะถูกปฏิเสธ
* **hedging อาจถูกปิดใช้งาน** โบรกเกอร์ที่ห้าม hedging (หรือการปิดด้วยคำสั่งตรงข้าม) จะยก `ApiExceptionMT4`; ให้ใช้ [order_close_delete](order_close_delete.md) แทน
* **ตลาดปิด** ยก `ERR_MARKET_CLOSED` (132) เมื่อเซสชันปิด
* **exception ไม่ใช่รหัส** ห่อด้วย `try/except`

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (ตลาดเปิด อนุญาต hedging)** เปิด BUY และ SELL อย่างละ 0.01 บนสัญลักษณ์เดียว แล้ว `order_close_by` → ทั้งสองออกจาก [opened_orders](../2. Orders_History/opened_orders.md)
* **ไม่รองรับ** บนโบรกเกอร์ที่ไม่รองรับ hedging ให้ยืนยันว่าการเรียกยก exception แทนที่จะไม่ทำอะไรเงียบ ๆ
* **ฟิลด์ผลลัพธ์** `close_price` และ `close_time` ถูกเติมเมื่อสำเร็จ

---

## 📚 ดูเพิ่มเติม

* [ส่งคำสั่ง](order_send.md)
* [ปิด / ลบคำสั่ง](order_close_delete.md)
* [แก้ไขคำสั่ง](order_modify.md)

* **กลับไปที่:** [การดำเนินการเทรด — ภาพรวม](Trading_Operations.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
