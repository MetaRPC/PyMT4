# ค่าสุดขีดของกำไร/ขาดทุนที่ยังไม่รับรู้

> สำหรับแต่ละคำสั่งที่เปิดอยู่ **กำไร/ขาดทุนลอยตัวที่ดีที่สุดและแย่ที่สุด** ที่เคยถึง (พร้อมเวลา) — ข้อมูลการเคลื่อนที่แบบ MFE / MAE แบบคลาสสิก

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.trade_unrealized_pl(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **เพย์โหลด:** `TradeUnrealizedPLData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** ต่อคำสั่งที่เปิดอยู่ กำไร/ขาดทุนลอยตัวที่เป็นคุณสูงสุด (`max_unrealized_pl`) และที่เป็นโทษสูงสุด (`min_unrealized_pl`) นับตั้งแต่เปิด แต่ละค่ามีเวลา
* **ทำไมต้องใช้** การวิเคราะห์ MFE/MAE — การเทรดวิ่งไปทางที่เป็นคุณไกลแค่ไหนก่อนออก และย่อลงลึกแค่ไหนก่อนฟื้น
* **เมื่อใดควรใช้** ปรับตำแหน่ง stop-loss / take-profit และตรรกะ trailing จากพฤติกรรมจริง

---

## 🎯 วัตถุประสงค์

* ดูจุดสูงสุดของกำไรที่แต่ละคำสั่งเปิดอยู่เคยถึง (MFE)
* ดูดรอว์ดาวน์ที่ลึกที่สุดที่แต่ละคำสั่งเปิดอยู่รอดมาได้ (MAE)
* เวลาของค่าสุดขีดทั้งสอง (เซิร์ฟเวอร์และ UTC)
* ขับการตัดสินใจ SL/TP และ trailing จากข้อมูล

---

## ลายเซ็นเมธอด

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // จุดเริ่ม ISO-8601; ว่าง = ประวัติทั้งหมด
  string from_utc = 2;   // จุดเริ่ม ISO-8601 ใน UTC
}
```

**ข้อความเพย์โหลด:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // เมื่อถึงกำไรสูงสุด
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — กำไร/ขาดทุนลอยตัวที่ดีที่สุด
  Timestamp min_unrealized_time = 6;      // เมื่อถึงขาดทุนที่ลึกที่สุด
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — กำไร/ขาดทุนลอยตัวที่แย่ที่สุด
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `from_time` | datetime, ไม่บังคับ | จุดเริ่มของช่วงเวลา; แปลงเป็นสตริง ISO-8601 ละไว้เพื่อใช้ประวัติทั้งหมด |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `TradeUnrealizedPLData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | หนึ่งรายการต่อคำสั่งที่มีข้อมูลการเคลื่อนที่ |

แต่ละ `TradeUnrealizedExtremaData`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `ticket` | `int` | ทิกเก็ตของคำสั่ง |
| `symbol` | `str` | สัญลักษณ์ |
| `max_unrealized_pl` | `float` | **MFE** — กำไร/ขาดทุนลอยตัวสูงสุดที่เคยถึง |
| `max_unrealized_time` / `_utc` | `datetime` | เมื่อเกิด MFE (เซิร์ฟเวอร์ / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — กำไร/ขาดทุนลอยตัวต่ำสุดที่เคยถึง |
| `min_unrealized_time` / `_utc` | `datetime` | เมื่อเกิด MAE (เซิร์ฟเวอร์ / UTC) |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **MFE กับ MAE** `max_unrealized_pl` คือการเทรดดีแค่ไหน (Maximum Favorable Excursion); `min_unrealized_pl` คือแย่แค่ไหน (Maximum Adverse Excursion) ทั้งสองเป็นค่า*ลอยตัว*ที่เห็นขณะคำสั่งเปิดอยู่ ไม่ใช่ผลที่รับรู้แล้ว
* **ใช้เพื่อกำหนดขนาดสต็อป** หากไม้ที่ชนะมักย่อลงไปที่ −15 pips (MAE) ก่อนวิ่ง สต็อป −10 pip แน่นเกินไป หาก MFE สูงกว่าจุดออกจริงมาก แปลว่า TP ของคุณยังเก็บกำไรได้ไม่ครบ
* **เครื่องหมายสำคัญ** `max_unrealized_pl` มัก ≥ 0 และ `min_unrealized_pl` มัก ≤ 0 แต่การเทรดที่ไม่เคยอยู่ในกำไรอาจมี MFE เป็นลบ — อย่าสมมติว่าเป็นบวก
* **เวลาเป็น Timestamp ของ protobuf** — แปลงด้วย `.ToDatetime()`
* **`from_time` จำกัดชุดข้อมูล**; ละไว้เพื่อใช้ทุกอย่างที่มี

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ตาราง MFE / MAE

แสดงต่อคำสั่งว่าวิ่งไปทางที่เป็นคุณไกลแค่ไหน และย่อลงลึกแค่ไหน

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'ทิกเก็ต':>10} {'สัญลักษณ์':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) สต็อปของฉันแน่นเกินไปหรือไม่?

หาไม้ที่ชนะซึ่งเคยติดลบก่อน — MAE ของมันบอกระยะสต็อปที่ต้องการจริง

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # ลึกที่สุดก่อน
    print(f"{len(deep)} คำสั่งย่อลงต่ำกว่า {threshold:.2f} ก่อนถึงตอนนี้:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} เมื่อ {when:%Y-%m-%d %H:%M}")
```

### 3) ตัวตรวจการคืนกำไร

เน้นคำสั่งที่เคยถึงจุดสูงสุดที่มั่นคง — ตัวเลือกที่ trailing stop หรือ TP ที่เร็วกว่าจะล็อกกำไรได้มากกว่า

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: จุดสูงสุดที่ {e.max_unrealized_pl:.2f} "
                  f"(แย่สุด {e.min_unrealized_pl:.2f}) — ทบทวนการออก/trailing")
```

---

## ⚠️ ข้อควรระวัง

* **เฉพาะคำสั่งที่เปิดอยู่** ค่าสุดขีดเหล่านี้อธิบายเส้นทางของคำสั่งที่เปิดอยู่ในขณะนี้จนถึงตอนนี้; สำหรับผลการเทรดที่ปิดแล้วใช้ [orders_history](../2. Orders_History/orders_history.md) หรือ [trade_stats](trade_stats.md)
* **ลอยตัว ไม่ใช่รับรู้แล้ว** MFE สูงไม่ได้หมายความว่าคุณเก็บกำไรนั้นได้ — นั่นคือจุดประสงค์ของการตรวจการคืนกำไร
* **ว่างเมื่อไม่มีคำสั่งเปิด** เมื่อไม่มีคำสั่งเปิด `extrema` ว่าง — จัดการกรณีศูนย์

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เมื่อมีคำสั่งเปิด** `extrema` ไม่ว่าง; แต่ละรายการ `max_unrealized_pl >= min_unrealized_pl`
* **บัญชีไม่มีคำสั่งเปิด** ส่งกลับรายการ `extrema` ว่างโดยไม่มีข้อผิดพลาด
* **ความสมเหตุสมผลของเวลา** `min_unrealized_time` / `max_unrealized_time` แปลงเป็น datetime ที่อยู่หลังเวลาเปิดของคำสั่ง

---

## 📚 ดูเพิ่มเติม

* [สรุปบัญชี](account_summary.md)
* [สถิติการเทรด](trade_stats.md)
* [เส้นโค้งอิควิตี้](equity_history.md)
* [สถิติ + อิควิตี้ + การเทรด](trade_stats_equity_history.md)

* **กลับไปที่:** [ข้อมูลบัญชี — ภาพรวม](Account_Information.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
