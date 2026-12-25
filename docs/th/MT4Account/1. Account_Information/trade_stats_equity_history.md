# สถิติ + อิควิตี้ + การเทรด

> สถิติ เส้นโค้งอิควิตี้ **และ** รายการเทรด — ทุกอย่างที่รายงานผลการดำเนินงานต้องการ ในการเรียกครั้งเดียว

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.trade_stats_equity_history(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **เพย์โหลด:** `StatsWithChartsData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** เพย์โหลดรวม: `StatsData` ชุดเดียวกับ [trade_stats](trade_stats.md), `charts` ของอิควิตี้ (จุดเดียวกับ [equity_history](equity_history.md)) พร้อมรายการเทรดที่ปิดแล้วและที่เปิดอยู่
* **ทำไมต้องใช้** สร้างรายงานครบ (ตัวเลข + เส้นโค้ง + การเทรด) โดยไม่ต้องเรียกแยกสามครั้ง
* **เมื่อใดควรใช้** หน้าจอรายงาน/ส่งออกที่ต้องการให้ทุกอย่างสอดคล้องกันและได้ในครั้งเดียว

---

## 🎯 วัตถุประสงค์

* สถิติหลัก (`stats`)
* จุดของเส้นโค้งอิควิตี้ (`charts`)
* การเทรดที่ปิดแล้ว (`trades`) และการเทรดที่เปิดอยู่ในขณะนี้ (`open_trades`)
* การเรียกครั้งเดียวสำหรับรายงานครบชุด

---

## ลายเซ็นเมธอด

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // จุดเริ่ม ISO-8601; ว่าง = ประวัติทั้งหมด
  string from_utc = 2;          // จุดเริ่ม ISO-8601 ใน UTC
  bool exclude_same_bars = 3;   // ยุบจุดอิควิตี้ที่เท่ากันติดกัน
}
```

**ข้อความเพย์โหลด:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // ดู trade_stats
  repeated EquityPointData charts = 2;         // ดู equity_history
  repeated TradeHistoryItemData trades = 3;    // การเทรดที่ปิดแล้ว
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `from_time` | datetime, ไม่บังคับ | จุดเริ่มของช่วงเวลา; แปลงเป็นสตริง ISO-8601 ละไว้เพื่อใช้ประวัติทั้งหมด |
| `exclude_same_bars` | bool, ไม่บังคับ | ยุบจุดอิควิตี้ที่เท่ากันติดกันเพื่อลดขนาด `charts` |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `StatsWithChartsData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `stats` | `StatsData` | สถิติหลัก — ดู [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | จุดของเส้นโค้งอิควิตี้ — ดู [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | การเทรดที่ปิดแล้ว |
| `open_trades` | `list[TradeHistoryItemData]` | การเทรดที่เปิดอยู่ในขณะนี้ |

แต่ละ `TradeHistoryItemData`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `ticket` | `int` | ทิกเก็ตของการเทรด |
| `symbol` | `str` | สัญลักษณ์ |
| `is_buy` | `bool` | True = ซื้อ, False = ขาย |
| `lots` | `float` | ปริมาณ |
| `open_price` / `close_price` | `float` | ราคาเข้า / ราคาออก |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | เวลาเข้า / เวลาออก |
| `profit` | `float` | กำไรของการเทรด (ไม่รวมค่าคอมมิชชัน/สวอป) |
| `commission` / `swap` | `float` | ต้นทุน |
| `comment` | `str` | ความเห็นของคำสั่ง |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **การเรียกครั้งเดียว สามมุมมอง** `stats` คือสรุป, `charts` คือเส้นโค้ง, `trades`/`open_trades` คือแถวดิบ — ทุกอย่างสอดคล้องกันเพราะเป็นภาพสถานะชุดเดียว
* **ผลสุทธิต่อการเทรด** คือ `profit + commission + swap` (ค่าคอมมิชชันและสวอปมักเป็นค่าลบ) อย่าลืมต้นทุนเมื่อรวมยอด
* **`is_buy` คือฝั่ง** — ที่นี่ไม่มี enum ประเภทคำสั่งแยก; `True` = ลอง, `False` = ชอร์ต
* **อาจมีขนาดใหญ่** `charts` และ `trades` โตตามอายุบัญชี — จำกัดด้วย `from_time` และ `exclude_same_bars=True` สำหรับเส้นโค้ง
* **เลือกใช้เมธอดนี้แทนการเรียกสามครั้ง** เมื่อต้องการทั้งสามอย่างพร้อมกัน; ใช้เมธอดเดี่ยวเมื่อต้องการเพียงอย่างเดียว

---

## 🔗 ตัวอย่างการใช้งาน

### 1) รายงานครบในการเรียกครั้งเดียว

ดึงทุกอย่างแล้วพิมพ์หัวรายงานแบบกะทัดรัด

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── รายงาน ───────────────────────────────────")
    print(f" ปัจจัยกำไร : {s.profit_factor:.2f}")
    print(f" การเทรด        : {s.trades}  (เปิดอยู่ตอนนี้: {len(r.open_trades)})")
    print(f" การเติบโต        : {s.growth_percent:+.2f}%")
    print(f" จุดอิควิตี้ : {len(r.charts)}")
    print(f" การเทรดที่ปิดแล้ว : {len(r.trades)}")
```

### 2) ตารางการเทรดที่ปิดล่าสุด

แสดงการเทรดที่ปิดล่าสุดไม่กี่รายการ พร้อมฝั่ง ขนาด และผลสุทธิ

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'ทิกเก็ต':>10} {'สัญลักษณ์':<8} {'ฝั่ง':<5} {'ล็อต':>6} {'สุทธิ':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "ซื้อ" if t.is_buy else "ขาย"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) ความเสี่ยงที่เปิดอยู่ในขณะนี้

สรุปการเทรดที่เปิดอยู่ปัจจุบัน (จำนวน ล็อต กำไร/ขาดทุนลอยตัว) จาก `open_trades` โดยตรง

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"การเทรดที่เปิดอยู่: {len(r.open_trades)} | ล็อต: {lots:.2f} | ลอยตัว: {floating:+.2f}")
```

---

## ⚠️ ข้อควรระวัง

* **การเรียกที่หนักที่สุดในกลุ่ม** ส่งกลับสถิติ + เส้นโค้ง + ทุกการเทรด — จำกัดช่วง (`from_time`, `exclude_same_bars`) และสรุปแทนการทิ้งทุกแถว
* **ต้นทุนแยกต่างหาก** `profit` ไม่รวม `commission` และ `swap`; บวกเข้าไปเพื่อได้ผลสุทธิจริง
* **บัญชีว่าง** `trades`, `open_trades` และ `charts` อาจว่างทั้งหมด — ตรวจก่อนเข้าถึงดัชนี

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (เดโมที่มีประวัติ)** `stats.trades` เท่ากับ `len(r.trades)` ในช่วงเดียวกัน; `charts` ไม่ว่าง
* **เปิดอยู่กับปิดแล้ว** `len(open_trades)` ตรงกับที่ [opened_orders](../2. Orders_History/opened_orders.md) รายงาน
* **ความสอดคล้อง** `stats` ที่นี่เท่ากับการเรียก [trade_stats](trade_stats.md) แยกในช่วง `from_time` เดียวกัน

---

## 📚 ดูเพิ่มเติม

* [สรุปบัญชี](account_summary.md)
* [สถิติการเทรด](trade_stats.md)
* [ค่าสุดขีดของกำไร/ขาดทุนที่ยังไม่รับรู้](trade_unrealized_pl.md)
* [เส้นโค้งอิควิตี้](equity_history.md)

* **กลับไปที่:** [ข้อมูลบัญชี — ภาพรวม](Account_Information.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
