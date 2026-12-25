# ประวัติคำสั่ง

> คำสั่งที่ปิดแล้ว (ประวัติ) ในช่วงเวลา พร้อมการแบ่งหน้าและโหมดเรียงลำดับ — บันทึกการเทรดของคุณ

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.orders_history(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 สรุปสั้นๆ

* **คืออะไร** รายการคำสั่งที่ปิดแล้วในช่วงเวลา แต่ละรายการมีราคา/เวลาเปิด-ปิด และกำไรที่รับรู้แล้ว
* **ทำไมจึงต้องใช้** รายงาน, วิเคราะห์ P/L, สถิติอัตราชนะ, ตรวจสอบกลยุทธ์
* **เมื่อไรควรใช้** หลังจบเซสชัน หรือเมื่อใดก็ตามที่คุณตรวจทานสิ่งที่เกิดขึ้นจริง

---

## 🎯 วัตถุประสงค์

* คำสั่งที่ปิดแล้วในช่วงวันที่
* ราคาเปิด/ปิด, เวลาเปิด/ปิด, กำไรที่รับรู้แล้วต่อคำสั่ง
* การแบ่งหน้าสำหรับประวัติขนาดใหญ่ (`total_count`, `next_page_token`)
* เลือกได้ว่าจะเรียงลำดับอย่างไร

---

## ลายเซ็นเมธอด

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ (ฟิลด์หลัก):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // จุดเริ่มของช่วงเวลา
  Timestamp input_to = 3;          // จุดสิ้นสุดของช่วงเวลา
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**ข้อความ Payload:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // การสะกดใน proto (s ตัวเดียว)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | ลำดับการเรียง; ค่าเริ่มต้นคือ `HISTORY_SORT_BY_CLOSE_TIME_DESC` |
| `from_time` | datetime, ไม่บังคับ | จุดเริ่มของช่วงเวลา (UTC) |
| `to_time` | datetime, ไม่บังคับ | จุดสิ้นสุดของช่วงเวลา (UTC) |
| `page_number` | int, ไม่บังคับ | ดัชนีหน้าแบบเริ่มจากศูนย์ |
| `items_per_page` | int, ไม่บังคับ | ขนาดหน้า |
| `deadline` | datetime, ไม่บังคับ | เดดไลน์ UTC แบบสัมบูรณ์ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OrdersHistoryData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | คำสั่งที่ปิดแล้วของหน้านี้ |
| `total_count` | `int` | จำนวนคำสั่งทั้งหมดที่ตรงกับคำค้น (ข้ามทุกหน้า) |
| `next_page_token` | `str` | โทเคน/เคอร์เซอร์ของหน้าถัดไป (หากแบ่งหน้าด้วยโทเคน) |

แต่ละ `HistoryOrderInfo` (เพิ่มฟิลด์การปิดเข้ากับโครงของคำสั่งที่เปิดอยู่):

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `ticket` | `int` | ทิกเก็ตคำสั่ง |
| `symbol` | `str` | สัญลักษณ์ |
| `order_type` | `OpenedOrderType` (`int`) | การดำเนินการ (`OO_OP_*`) |
| `lots` | `float` | ปริมาณ |
| `open_price` / `close_price` | `float` | ราคาเข้า / ราคาออก |
| `stop_loss` / `take_profit` | `float` | ราคา SL / TP (เป็น 0 หากยังไม่ได้ตั้ง) |
| `profit` | `float` | กำไรที่รับรู้แล้ว (ไม่รวม swap/ค่าคอมมิชชัน) |
| `swap` / `commision` | `float` | ต้นทุน (สังเกตการสะกดใน proto ว่า `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | เวลาเข้า / เวลาออก |
| `magic_number` | `int` | รหัส Expert/magic |
| `comment` | `str` | คอมเมนต์ของคำสั่ง |

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `EnumOrderHistorySortType` — อินพุต `sort_mode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | ตามเวลาเปิด จากน้อยไปมาก |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | ตามเวลาเปิด จากมากไปน้อย |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | ตามเวลาปิด จากน้อยไปมาก |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | ตามเวลาปิด จากมากไปน้อย (ค่าเริ่มต้น) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | ตามรหัสทิกเก็ต จากน้อยไปมาก |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | ตามรหัสทิกเก็ต จากมากไปน้อย |

> `order_type` ใช้ enum `OpenedOrderType` (`OO_OP_*`) ชุดเดียวกับ [opened_orders](opened_orders.md)

---

## 🧩 หมายเหตุและเคล็ดลับ

* **จำกัดช่วงเวลา** ส่งทั้ง `from_time` และ `to_time`; หากละไว้จะได้หน้าเริ่มต้นของประวัติทั้งหมด
* **`total_count` ใช้ขับการแบ่งหน้า** เป็นจำนวนที่ตรงทั้งหมด — วนหน้าขณะที่ `page_number * items_per_page < total_count`
* **ผลสุทธิต่อไม้** คือ `profit + swap + commision` (ต้นทุนมักเป็นค่าลบ)
* **แถวยอดคงเหลือ/เครดิต** เช่นเดียวกับคำสั่งที่เปิดอยู่ อาจมี `OO_OP_BALANCE`/`OO_OP_CREDIT` — ข้ามเมื่อทำสถิติการเทรด
* **ใช้อัตราส่วนจาก [trade_stats](../1. Account_Information/trade_stats.md) เป็นหลัก** เมธอดนั้นคำนวณ profit factor, อัตราชนะ และ drawdown ให้; ใช้ `orders_history` เมื่อต้องการแถวดิบ

---

## 🔗 ตัวอย่างการใช้งาน

### 1) 30 วันล่าสุด — ตารางไม้ที่ปิดแล้ว

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"มีคำสั่งที่ปิดแล้ว {hist.total_count} รายการใน {days} วัน")
    for o in hist.orders_info[:20]:
        side = "ซื้อ" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "ขาย"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  สุทธิ={net:+.2f}")
```

### 2) P/L ที่รับรู้แล้วและอัตราชนะในช่วงเวลา

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} ไม้ | รับรู้แล้ว {realized:+.2f} | อัตราชนะ {wr:.1f}%")
    return realized
```

### 3) ไล่หน้าประวัติที่ยาว

ใช้ `total_count` + `items_per_page` เพื่อเดินทุกหน้า

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"รวบรวมได้ {len(out)} / {res.total_count} คำสั่ง")
    return out
```

---

## ⚠️ ข้อควรระวัง

* **ต้นทุนแยกต่างหาก** `profit` ไม่รวม `swap`/`commision` — บวกเข้าไปเพื่อได้ยอดสุทธิที่แท้จริง
* **ต้องระบุช่วงเวลาเพื่อได้ผลที่มีความหมาย** หากไม่มี `from_time`/`to_time` จะได้หน้าเริ่มต้น ไม่ใช่ "ทั้งหมด"
* **ขอบเขตหน้า** หยุดเมื่อรวบรวมครบ `total_count` (หรือหน้าหนึ่งกลับมาว่าง) เพื่อไม่ให้วนไม่รู้จบ
* **การสะกดใน proto:** `commision` (s ตัวเดียว)

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **ช่วงเวลาที่รู้ค่า** บนบัญชีเดโมที่มีประวัติ, `len(orders_info) <= total_count` และเวลาอยู่ใน `[from_time, to_time]`
* **เปิดแล้วปิด.** เปิดคำสั่งแล้วปิด จากนั้นค้นช่วงเวลาที่ครอบคลุมปัจจุบัน — ทิกเก็ตปรากฏพร้อม `close_time` และ `profit` ที่รับรู้แล้ว
* **การแบ่งหน้า** เมื่อ `items_per_page` น้อยกว่า `total_count` หน้าต่อกันแล้วเท่ากับชุดเต็มโดยไม่มีรายการซ้ำ

---

## 📚 ดูเพิ่มเติม

* [คำสั่งที่เปิดอยู่](opened_orders.md)
* [ทิกเก็ตคำสั่งที่เปิดอยู่](opened_orders_tickets.md)
* [สถิติการเทรด](../1. Account_Information/trade_stats.md)

* **กลับไปที่:** [คำสั่งและประวัติ — ภาพรวม](Orders_History.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
