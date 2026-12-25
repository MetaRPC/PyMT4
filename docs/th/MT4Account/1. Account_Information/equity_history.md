# เส้นโค้งอิควิตี้

> อนุกรมเวลาของจุดยอดเงิน/อิควิตี้พร้อมดรอว์ดาวน์สะสม — เส้นโค้งอิควิตี้ พร้อมนำไปวาดกราฟหรือส่งออก

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.equity_history(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **เพย์โหลด:** `EquityHistoryData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** รายการจุดตามลำดับเวลา แต่ละจุดมียอดเงิน อิควิตี้ ดรอว์ดาวน์สะสม และกระแสเงินสด ณ ขณะนั้น
* **ทำไมต้องใช้** เพื่อวาดเส้นโค้งอิควิตี้ วัดดรอว์ดาวน์สูงสุด หรือส่งออกผลการดำเนินงานไปยังสเปรดชีต
* **เมื่อใดควรใช้** การรายงาน การวาดกราฟ การวิเคราะห์ดรอว์ดาวน์

---

## 🎯 วัตถุประสงค์

* ยอดเงินและอิควิตี้ตามเวลา (เส้นโค้ง)
* ดรอว์ดาวน์สะสมของยอดเงิน/อิควิตี้ (จำนวนเงินและ %)
* กำไร/ขาดทุนที่รับรู้แล้ว / ที่ยังไม่รับรู้ และกระแสเงินสดต่อจุด
* ป้อนกราฟ การส่งออก CSV และรายงานความเสี่ยง

---

## ลายเซ็นเมธอด

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // จุดเริ่ม ISO-8601; ว่าง = ประวัติทั้งหมด
  string from_utc = 2;          // จุดเริ่ม ISO-8601 ใน UTC
  bool exclude_same_bars = 3;   // ยุบจุดที่เท่ากันติดกัน
}
```

**ข้อความเพย์โหลด:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // เปอร์เซ็นต์
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // เปอร์เซ็นต์
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // ฝาก/ถอน ณ จุดนี้
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `from_time` | datetime, ไม่บังคับ | จุดเริ่มของช่วงเวลา; แปลงเป็นสตริง ISO-8601 ละไว้เพื่อใช้ประวัติทั้งหมด |
| `exclude_same_bars` | bool, ไม่บังคับ | ยุบจุดที่เท่ากันติดกันเพื่อลดขนาดเพย์โหลด |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `EquityHistoryData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | จุดของเส้นโค้งอิควิตี้ เรียงตามเวลา |

แต่ละ `EquityPointData`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | เวลาของจุด (เซิร์ฟเวอร์ / UTC) |
| `balance` | `float` | ยอดเงิน ณ จุดนี้ |
| `equity` | `float` | อิควิตี้ ณ จุดนี้ |
| `balance_drawdown_raw` / `_relative` | `float` | ดรอว์ดาวน์ของยอดเงิน (จำนวนเงิน / %) |
| `equity_drawdown_raw` / `_relative` | `float` | ดรอว์ดาวน์ของอิควิตี้ (จำนวนเงิน / %) |
| `realized_pl` | `float` | กำไร/ขาดทุนที่รับรู้แล้วถึงจุดนี้ |
| `unrealized_pl` | `float` | กำไร/ขาดทุนลอยตัว ณ จุดนี้ |
| `cash_flow` | `float` | การฝาก/ถอนที่ใช้ ณ จุดนี้ |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ดรอว์ดาวน์ถูกคำนวณไว้แล้ว** คุณไม่ต้องหาจุดสูงสุดสะสมเอง — `equity_drawdown_relative` คือ % ที่ต่ำกว่าจุดสูงสุดสะสม ณ แต่ละจุดอยู่แล้ว
* **`cash_flow` แยกการฝากออกจากการเทรด** การกระโดดของ `balance` พร้อม `cash_flow` ที่ตรงกันคือการฝาก/ถอน ไม่ใช่การเทรด — ตัดออกเมื่อวัดผลการเทรด
* **เพย์โหลดนี้อาจมีขนาดใหญ่** บัญชีที่ใช้งานมานานมีจุดจำนวนมาก; ส่ง `from_time` เพื่อจำกัดช่วง และ/หรือ `exclude_same_bars=True` เพื่อตัดช่วงที่นิ่ง
* **เวลาเป็น Timestamp ของ protobuf** — แปลงด้วย `.ToDatetime()`
* **ใช้คู่กับ [trade_stats](trade_stats.md)** ใช้ `trade_stats` สำหรับอัตราส่วนหลัก และ `equity_history` สำหรับเส้นโค้ง หรือ [trade_stats_equity_history](trade_stats_equity_history.md) เพื่อดึงทั้งสองอย่างพร้อมกัน

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ส่งออกเส้นโค้งเป็น CSV

ดึงเส้นโค้งอิควิตี้เพื่อวาดกราฟในสเปรดชีตหรือโน้ตบุ๊ก

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"เขียน {len(data.points)} จุด -> {path}")
```

### 2) ดรอว์ดาวน์สูงสุดจากเส้นโค้ง

หาดรอว์ดาวน์อิควิตี้ที่ลึกที่สุดและเวลาที่เกิดขึ้น

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("ไม่มีประวัติอิควิตี้")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"ดรอว์ดาวน์อิควิตี้สูงสุด: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) เมื่อ {when:%Y-%m-%d %H:%M} UTC")
```

### 3) ผลเฉพาะการเทรด (ตัดเงินฝากออก)

แยกผลการเทรดออกจากการฝาก/ถอนโดยใช้ `cash_flow`

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"ยอดเงิน {start:,.2f} -> {end:,.2f} | ฝาก/ถอน {net_cash:+,.2f} "
          f"| กำไร/ขาดทุนจากการเทรด {trading:+,.2f}")
    return trading
```

---

## ⚠️ ข้อควรระวัง

* **เพย์โหลดขนาดใหญ่** ประวัติทั้งหมดอาจใหญ่ — จำกัดด้วย `from_time` และ/หรือ `exclude_same_bars=True`; พิมพ์จำนวนแทนการพิมพ์ทุกจุด
* **การฝากทำให้ส่วนต่างยอดเงินดิบเพี้ยน** ใช้ `cash_flow` เพื่อแยกกำไร/ขาดทุนจากการเทรดออกจากการเติมเงินบัญชี
* **ประวัติว่าง** บัญชีใหม่ส่งกลับรายการ `points` ว่าง — ตรวจก่อนเข้าถึง `points[0]` / `points[-1]`

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (เดโมที่มีประวัติ)** `points` ไม่ว่างและเรียงตามเวลา; `equity_drawdown_relative >= 0` ทุกจุด
* **`exclude_same_bars`** การเรียกแบบยุบจุดส่งกลับจุดไม่มากกว่าการเรียกแบบเต็ม
* **การจำกัดช่วง** `from_time` ที่เพิ่งผ่านมาส่งกลับจุดน้อยกว่าประวัติทั้งหมด

---

## 📚 ดูเพิ่มเติม

* [สรุปบัญชี](account_summary.md)
* [สถิติการเทรด](trade_stats.md)
* [ค่าสุดขีดของกำไร/ขาดทุนที่ยังไม่รับรู้](trade_unrealized_pl.md)
* [สถิติ + อิควิตี้ + การเทรด](trade_stats_equity_history.md)

* **กลับไปที่:** [ข้อมูลบัญชี — ภาพรวม](Account_Information.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
