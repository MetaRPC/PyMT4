# สถิติการเทรด

> สถิติการเทรดแบบรวม — ปัจจัยกำไร ชนะ/แพ้ ดรอว์ดาวน์ ความคาดหวัง และการแยกตามตลาด ในการเรียกครั้งเดียว

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.trade_stats(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStats(TradeStatsRequest) -> TradeStatsReply`
* **เพย์โหลด:** `StatsData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** สรุปผลการเทรดของคุณ: อัตราส่วนหลัก ดรอว์ดาวน์ และการแยกตามตลาด
* **ทำไมต้องใช้** ตัวเลขที่แดชบอร์ดหรือการทบทวนรายสัปดาห์ต้องการ — โดยไม่ต้องคำนวณเองจากประวัติดิบ
* **เมื่อใดควรใช้** การรายงาน การตรวจผลการดำเนินงานเป็นระยะ หน้าจอ "ผลเป็นอย่างไร?"

---

## 🎯 วัตถุประสงค์

* ปัจจัยกำไร ความคาดหวัง อัตราส่วนชาร์ป GHPR คะแนน Z
* จำนวนและเปอร์เซ็นต์ชนะ/แพ้
* ดรอว์ดาวน์ของยอดเงินและอิควิตี้ (ค่าสัมบูรณ์และสัมพัทธ์)
* การแยกตามตลาด (จำนวนเทรด ล็อต กำไร อัตราชนะ)
* ยอดรวมบัญชี: เงินฝาก เงินถอน การเติบโต %

---

## ลายเซ็นเมธอด

```python
async def trade_stats(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message TradeStatsRequest {
  string from = 1;       // จุดเริ่ม ISO-8601; ว่าง = ประวัติทั้งหมด
  string from_utc = 2;   // จุดเริ่ม ISO-8601 ใน UTC
}
```

**ข้อความเพย์โหลด (ระดับบน):**

```protobuf
message StatsData {
  TradeSummaryData summary = 1;              // กำไรของคำสั่งเปิด/วัน/สัปดาห์/เดือน/รวม
  double max_balance_drawdown_raw = 2;
  double max_balance_drawdown_relative = 3;  // เปอร์เซ็นต์
  double max_equity_drawdown_raw = 4;
  double max_equity_drawdown_relative = 5;   // เปอร์เซ็นต์
  repeated MarketTradeCountData markets = 6; // การแยกตามสัญลักษณ์
  ProfitabilityData profitability = 7;       // จำนวนและเปอร์เซ็นต์ชนะ/แพ้
  double pips = 8;
  double lots = 9;
  double comissions = 10;
  AveragePipsUsdData average_win = 11;
  AveragePipsUsdData average_lost = 12;
  WonData longs_won = 13;
  WonData shorts_won = 14;
  ProfitData best_trade = 15;
  ProfitData worst_trade = 16;
  ProfitData best_trade_pips = 17;
  ProfitData worst_trade_pips = 18;
  string average_trade_length = 19;
  double profit_factor = 20;
  double standard_deviation = 21;
  double sharpe_ratio = 22;
  ZScoreData z_score = 23;
  ExpectancyData expectancy = 24;            // pips และดอลลาร์
  double ghpr = 25;                          // ผลตอบแทนช่วงถือครองแบบเรขาคณิต
  int64 trades = 26;
  double growth_percent = 27;
  double deposits = 28;
  double withdrawals = 29;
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

## ⬆️ เอาต์พุต — `StatsData`

**สเกลาร์** หลัก:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `profit_factor` | `float` | กำไรรวม ÷ ขาดทุนรวม (> 1 คือมีกำไร) |
| `expectancy` | `ExpectancyData` | ผลที่คาดต่อหนึ่งการเทรด (`.pips`, `.dollar`) |
| `sharpe_ratio` | `float` | ผลตอบแทนที่ปรับตามความเสี่ยง |
| `ghpr` | `float` | ผลตอบแทนช่วงถือครองแบบเรขาคณิต |
| `standard_deviation` | `float` | ส่วนเบี่ยงเบนมาตรฐานของผลการเทรด |
| `pips` / `lots` / `comissions` | `float` | pips รวม ล็อตที่เทรด ค่าคอมมิชชัน |
| `trades` | `int` | จำนวนการเทรดทั้งหมด |
| `growth_percent` | `float` | การเติบโตของบัญชี, % |
| `deposits` / `withdrawals` | `float` | ยอดรวมในสกุลเงินฝาก |
| `max_balance_drawdown_raw` | `float` | ดรอว์ดาวน์ยอดเงินที่แย่ที่สุด (จำนวนเงิน) |
| `max_balance_drawdown_relative` | `float` | ดรอว์ดาวน์ยอดเงินที่แย่ที่สุด (%) |
| `max_equity_drawdown_raw` | `float` | ดรอว์ดาวน์อิควิตี้ที่แย่ที่สุด (จำนวนเงิน) |
| `max_equity_drawdown_relative` | `float` | ดรอว์ดาวน์อิควิตี้ที่แย่ที่สุด (%) |
| `average_trade_length` | `str` | เวลาถือครองเฉลี่ย |

**ข้อความย่อย** ที่ซ้อนอยู่:

| ฟิลด์ | ข้อความ | ฟิลด์หลัก |
|-------|---------|-----------|
| `summary` | `TradeSummaryData` | `open_trades`, `open_profit`, `day_profit`, `week_profit`, `month_profit`, `total_profit` |
| `profitability` | `ProfitabilityData` | `won_trades`, `won_trades_percent`, `lost_trades`, `lost_trades_percent` |
| `markets` (ซ้ำได้) | `MarketTradeCountData` | `market_name`, `count`, `lots`, `profit`, `win_rate`, `won_count`, `lost_count` |
| `average_win` / `average_lost` | `AveragePipsUsdData` | `average_pips`, `average_usd` |
| `longs_won` / `shorts_won` | `WonData` | `won_count`, `all`, `won_persent` |
| `best_trade` / `worst_trade` | `ProfitData` | `tiket`, `date`, `profit` |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **`summary` คือบล็อก "วันนี้/สัปดาห์นี้/เดือนนี้"** — เหมาะกับวิดเจ็ตกำไร/ขาดทุนแบบกะทัดรัด แยกจากอัตราส่วนตลอดอายุบัญชี
* **ดรอว์ดาวน์มีสองแบบ:** ยอดเงินกับอิควิตี้ แต่ละแบบเป็นจำนวนเงินดิบและ % สัมพัทธ์ ดรอว์ดาวน์อิควิตี้มักเป็นค่าที่สำคัญต่อความเสี่ยง
* **`markets` คือการระบุผลตามสัญลักษณ์** — วนดูเพื่อเห็นว่าตราสารใดทำกำไรหรือขาดทุนจริง
* **ระวังการสะกดใน proto** ชื่อฟิลด์ใช้การสะกดของเซิร์ฟเวอร์: `comissions`, `tiket`, `won_persent` — ใช้ตามนั้น
* **`from_time` ตัดช่วงเวลา** ละไว้เพื่อใช้ประวัติบัญชีทั้งหมด; ส่งค่าเพื่อจำกัดสถิติตามช่วง (เช่น เดือนนี้) — ส่งเป็นสตริง ISO-8601
* **ใช้คู่กับ [equity_history](equity_history.md)** ใช้ `trade_stats` สำหรับตัวเลข และ `equity_history` สำหรับเส้นโค้ง หรือ [trade_stats_equity_history](trade_stats_equity_history.md) เพื่อได้ทั้งสองอย่างในการเรียกครั้งเดียว

---

## 🔗 ตัวอย่างการใช้งาน

### 1) รายงานผลการดำเนินงานรายสัปดาห์

แปลงสถิติเป็นบรรทัดรายงานที่อ่านได้ — แบบที่คุณบันทึกล็อกหรือโพสต์ไปยังช่อง

```python
async def performance_report(account):
    s = await account.trade_stats()
    p = s.profitability
    win_rate = p.won_trades_percent
    print("── ผลการดำเนินงาน ──────────────────────────────")
    print(f" การเทรด        : {s.trades}  (ชนะ {win_rate:.1f}%)")
    print(f" ปัจจัยกำไร : {s.profit_factor:.2f}")
    print(f" ความคาดหวัง    : {s.expectancy.dollar:+.2f} / การเทรด")
    print(f" การเติบโต        : {s.growth_percent:+.2f}%")
    print(f" ดรอว์ดาวน์สูงสุด (อิควิตี้)   : {s.max_equity_drawdown_relative:.1f}%"
          f"  ({s.max_equity_drawdown_raw:,.2f})")
    print(f" สัปดาห์นี้     : {s.summary.week_profit:+,.2f}")
```

### 2) ตลาดใดทำกำไร?

จัดอันดับการแยกตามตลาด เพื่อตัดตัวที่ขาดทุนและเพิ่มขนาดตัวที่กำไร

```python
async def markets_by_profit(account, top: int = 5):
    s = await account.trade_stats()
    rows = sorted(s.markets, key=lambda m: m.profit, reverse=True)
    print(f"{'สัญลักษณ์':<10}{'การเทรด':>7}{'ชนะ%':>7}{'กำไร':>12}")
    for m in rows[:top]:
        print(f"{m.market_name:<10}{m.count:>7}{m.win_rate:>6.1f}%{m.profit:>12,.2f}")
    worst = rows[-1] if rows else None
    if worst and worst.profit < 0:
        print(f"แย่ที่สุด: {worst.market_name} ({worst.profit:,.2f}) — ทบทวนหรือปิดใช้งาน")
```

### 3) ตรวจผลเทรดตั้งแต่ต้นเดือน

จำกัดสถิติเป็นเดือนปัจจุบัน และทำเครื่องหมายเมื่อปัจจัยกำไรอ่อน

```python
from datetime import datetime, timezone

async def month_health(account, min_profit_factor: float = 1.2) -> bool:
    start = datetime.now(timezone.utc).replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    s = await account.trade_stats(from_time=start)
    ok = s.profit_factor >= min_profit_factor
    print(f"ตั้งแต่ต้นเดือน: การเทรด={s.trades} PF={s.profit_factor:.2f} "
          f"ผล={s.summary.month_profit:+,.2f} -> {'ผ่าน' if ok else 'อ่อน'}")
    return ok
```

---

## ⚠️ ข้อควรระวัง

* **ประวัติว่าง** บัญชีใหม่ที่ยังไม่มีการเทรดที่ปิดแล้วส่งกลับสถิติเป็นศูนย์ — กันการหาร (เช่น อย่าเชื่อ `profit_factor` เมื่อ `trades == 0`)
* **อาจหนัก** รายการ `markets` โตตามจำนวนสัญลักษณ์ที่เทรด; สรุปแทนการพิมพ์ทุกอย่างได้
* **การสะกดที่ผิดปกติ** `comissions`, `tiket`, `won_persent` คือชื่อฟิลด์จริง — การเข้าถึงแอตทริบิวต์ที่ดูเหมือนพิมพ์ผิดนั้นถูกต้อง
* **ตระหนักถึงช่วงเวลา** ตัวเลขสะท้อนช่วง `from_time` (หรือประวัติทั้งหมดหากละไว้) — อย่าเทียบการเรียกที่จำกัดเดือนกับการเรียกตลอดอายุบัญชี

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (เดโมที่มีประวัติ)** `trades > 0`, `profit_factor` เป็นค่าจำกัด, `len(markets) >= 1`
* **บัญชีใหม่** เมื่อยังไม่มีการเทรดที่ปิดแล้ว ยืนยันว่าการเรียกยังสำเร็จ และรายงานจัดการค่าศูนย์โดยไม่หารด้วยศูนย์
* **การจำกัดช่วง** `from_time` ของวันนี้เทียบกับเมื่อปีก่อนส่งกลับจำนวน `trades` ต่างกัน; ยืนยันว่าจำนวนที่จำกัด ≤ จำนวนเต็ม

---

## 📚 ดูเพิ่มเติม

* [สรุปบัญชี](account_summary.md)
* [ค่าสุดขีดของกำไร/ขาดทุนที่ยังไม่รับรู้](trade_unrealized_pl.md)
* [เส้นโค้งอิควิตี้](equity_history.md)
* [สถิติ + อิควิตี้ + การเทรด](trade_stats_equity_history.md)

* **กลับไปที่:** [ข้อมูลบัญชี — ภาพรวม](Account_Information.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
