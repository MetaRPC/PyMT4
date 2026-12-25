# เขตเวลาเซิร์ฟเวอร์

> เขตเวลา / ออฟเซ็ต UTC ของเซิร์ฟเวอร์เทรด — จัดเวลาและเซสชันให้ตรงกับเวลาโบรกเกอร์

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.server_timezone(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **เพย์โหลด:** `ServerTimezoneData`

## 💬 สรุปสั้นๆ

* **คืออะไร** ออฟเซ็ต UTC ของเซิร์ฟเวอร์โบรกเกอร์ (พร้อมป้าย/แหล่งที่มาของค่านั้น)
* **ทำไมจึงต้องใช้** เวลาของเซิร์ฟเวอร์อยู่ในเวลาโบรกเกอร์; ค่านี้ช่วยแปลงไปกลับกับ UTC และคิดเรื่องเซสชันเทรดได้
* **ใช้เมื่อใด** เมื่อแสดงเวลา ตั้งเวลาตามเซสชัน หรือเทียบเวลาเซิร์ฟเวอร์กับ UTC

---

## 🎯 วัตถุประสงค์

* ออฟเซ็ต UTC ของเซิร์ฟเวอร์ (วินาที)
* ป้ายเซิร์ฟเวอร์/เขตเวลา
* แหล่งที่มาและข้อมูลการตรวจสอบของออฟเซ็ต

---

## ลายเซ็นเมธอด

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message ServerTimezoneRequest {
}
```

**ข้อความเพย์โหลด:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // ป้ายเซิร์ฟเวอร์ / เขตเวลา
  int32 utc_offset_seconds = 2;       // ออฟเซ็ตจาก UTC เป็นวินาที
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: วิธีที่ได้ออฟเซ็ตมา
  Timestamp validated_utc = 4;        // เวลาที่ตรวจสอบออฟเซ็ตครั้งล่าสุด (UTC)
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `ServerTimezoneData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `server` | `str` | ป้ายเซิร์ฟเวอร์ / เขตเวลา |
| `utc_offset_seconds` | `int` | ออฟเซ็ตจาก UTC เป็นวินาที (เช่น 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | วิธีที่ได้ออฟเซ็ตมา (enum ดูด้านล่าง) |
| `validated_utc` | `datetime` | เวลาที่ตรวจสอบออฟเซ็ตครั้งล่าสุด (protobuf Timestamp — ใช้ `.ToDatetime()`) |

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `SERVER_TIMEZONE_SOURCE` — ฟิลด์ `source`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | ไม่ทราบแหล่งที่มา |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | อ่านออฟเซ็ตจากเซิร์ฟเวอร์แบบเรียลไทม์ |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | ออฟเซ็ตที่ตรวจสอบล่าสุด (แคชไว้) |

> เข้าถึงผ่าน `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ออฟเซ็ตเป็นวินาที** หารด้วย 3600 เพื่อได้ชั่วโมง (เช่น `3600 → UTC+1`, `10800 → UTC+3`)
* **เวลาเซิร์ฟเวอร์กับ UTC** `account_summary` คืนทั้ง `server_time` และ `server_time_utc`; การเรียกนี้ให้ออฟเซ็ตเพื่อแปลงเวลาเซิร์ฟเวอร์ใด ๆ ได้เอง
* **DST** เซิร์ฟเวอร์ FX หลายแห่งเลื่อนตามเวลาออมแสง — อ่านค่านี้ตอนเริ่มเซสชัน แทนการฝังออฟเซ็ตไว้ในโค้ด
* **แทบไม่เปลี่ยนภายในเซสชัน** — ดึงครั้งเดียวแล้วแคช; รีเฟรชรายวันหรือเมื่อเชื่อมต่อใหม่

---

## 🔗 ตัวอย่างการใช้งาน

### 1) พิมพ์ออฟเซ็ตของเซิร์ฟเวอร์

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds} วินาที)  แหล่งที่มา={tz.source}")
    return tz
```

### 2) แปลงเวลาเซิร์ฟเวอร์ ↔ UTC

ใช้ออฟเซ็ตเพื่อแปลงเวลาเซิร์ฟเวอร์เป็น UTC (และแปลงกลับ)

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### 3) เป็นวันหยุดสุดสัปดาห์หรือไม่ (เวลาเซิร์ฟเวอร์)?

กันการเทรดรอบสัปดาห์ของโบรกเกอร์ด้วยเวลาท้องถิ่นของเซิร์ฟเวอร์

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # เสาร์/อาทิตย์ตามเวลาเซิร์ฟเวอร์
```

---

## ⚠️ ข้อควรระวัง

* **เป็นวินาที ไม่ใช่ชั่วโมง** `utc_offset_seconds` เป็นวินาที — แปลงก่อนจัดรูปแบบ
* **การเลื่อนของ DST** อย่าแคชออฟเซ็ตข้ามวัน; โบรกเกอร์เลื่อนตามเวลาออมแสง
* **การคำนวณเซสชัน** เซสชันเทรดและโรลโอเวอร์กำหนดตามเวลาเซิร์ฟเวอร์ — แปลงก่อนเทียบกับตาราง UTC

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ** `utc_offset_seconds` เป็นค่าที่สมเหตุสมผล (โดยทั่วไปเป็นพหุคูณของ 1800) และ `server` ไม่ว่าง
* **ความสอดคล้อง** `account_summary().server_time` ลบ `server_time_utc` ประมาณเท่ากับ `utc_offset_seconds`
* **แปลงไปกลับ** `utc_to_server(server_to_utc(dt))` คืน datetime เดิม

---

## 📚 ดูเพิ่มเติม

* [สรุปบัญชี](../1. Account_Information/account_summary.md)
* [ประวัติราคา (OHLC)](quote_history.md)
* [สัญลักษณ์](symbols.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
