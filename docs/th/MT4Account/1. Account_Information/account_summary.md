# สรุปบัญชี (แนะนำ)

> ภาพสถานะบัญชีครบถ้วน (ยอดเงิน อิควิตี้ มาร์จิ้น เลเวอเรจ สกุลเงิน เวลาเซิร์ฟเวอร์) ในการเรียกครั้งเดียว

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.account_summary(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **เพย์โหลด:** `AccountSummaryData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** การเรียกครั้งเดียวที่ส่งกลับคุณสมบัติบัญชีที่จำเป็นทั้งหมด
* **ทำไมต้องใช้** วิธีที่มีประสิทธิภาพที่สุดในการอ่านยอดเงิน/อิควิตี้/มาร์จิ้นพร้อมกัน — การเรียกครั้งเดียวแทนการเรียกทีละฟิลด์หลายครั้ง
* **เมื่อใดควรใช้** ตอนเริ่มเซสชัน (แบนเนอร์ / การตรวจสถานะบัญชี) และทันทีก่อนการตัดสินใจด้านความเสี่ยงหรือการส่งคำสั่ง

---

## 🎯 วัตถุประสงค์

* วิธีที่แนะนำในการอ่านสถานะบัญชี
* ยอดเงิน อิควิตี้ เครดิต ในการเรียกครั้งเดียว
* ล็อกอิน ชื่อ เซิร์ฟเวอร์ บริษัท
* เลเวอเรจและโหมดเทรด (DEMO/REAL)
* สกุลเงินและเวลาเซิร์ฟเวอร์

---

## ลายเซ็นเมธอด

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message AccountSummaryRequest {
}
```

**ข้อความเพย์โหลด:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `AccountSummaryData`

| ฟิลด์ | ชนิด Proto | ชนิด Python | คำอธิบาย |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | หมายเลขบัญชี |
| `account_balance` | double | `float` | ยอดเงินในสกุลเงินฝาก (ไม่รวมกำไร/ขาดทุนลอยตัว) |
| `account_equity` | double | `float` | อิควิตี้ = ยอดเงิน + กำไร/ขาดทุนลอยตัวของคำสั่งที่เปิดอยู่ |
| `account_user_name` | string | `str` | เจ้าของบัญชี |
| `account_leverage` | int64 | `int` | เลเวอเรจ (เช่น 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | ชื่อโบรกเกอร์ |
| `account_currency` | string | `str` | สกุลเงินฝาก (เช่น USD) |
| `server_time` | Timestamp | `datetime` | เวลาเซิร์ฟเวอร์ปัจจุบัน |
| `server_time_utc` | Timestamp | `datetime` | เวลาเซิร์ฟเวอร์ปัจจุบันใน UTC |
| `account_credit` | double | `float` | เครดิตในสกุลเงินฝาก |
| `is_investor` | bool | `bool` | True หากเชื่อมต่อด้วยรหัสผ่านนักลงทุน (อ่านอย่างเดียว) |
| `utc_server_time_shift_minutes` | int32 | `int` | การเลื่อนเวลาเซิร์ฟเวอร์จาก UTC เป็นนาที |
| `server_utc_offset_seconds` | int32 | `int` | ออฟเซ็ต UTC ของเซิร์ฟเวอร์ เป็นวินาที |
| `account_margin` | double | `float` | มาร์จิ้นที่คำสั่งที่เปิดอยู่ใช้อยู่ในขณะนี้ |
| `account_margin_free` | double | `float` | มาร์จิ้นว่างที่ใช้เปิดคำสั่งใหม่ได้ |
| `account_margin_level` | double | `float` | ระดับมาร์จิ้น % = อิควิตี้ / มาร์จิ้น × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | โหมดคำนวณมาร์จิ้น |
| `account_trade_allowed` | bool | `bool` | อนุญาตให้เทรดบนบัญชีนี้ |
| `account_trade_expert` | bool | `bool` | อนุญาตให้เทรดด้วย Expert/อัตโนมัติ |

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `EnumAccountTradeMode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | บัญชีเดโม / ฝึกซ้อม |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | บัญชีประกวด |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | บัญชีจริง (ไลฟ์) |

### `EnumAccountMarginMode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | รายย่อย แบบเน็ตติ้ง |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | โมเดลมาร์จิ้นแบบตลาดหลักทรัพย์ |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | รายย่อย แบบเฮดจิ้ง (แบบทั่วไปของ MT4) |

> ใน Python เข้าถึงค่าผ่านโมดูล pb2 เช่น `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **การเรียกครั้งเดียวดีกว่าหลายครั้ง** `account_summary()` ส่งกลับยอดเงิน อิควิตี้ มาร์จิ้น มาร์จิ้นว่าง และระดับมาร์จิ้นพร้อมกัน — อย่าแยกเรียกหลายครั้งเพื่อค่าเหล่านี้
* **`balance` กับ `equity`** ยอดเงินไม่นับคำสั่งที่เปิดอยู่ อิควิตี้รวมกำไร/ขาดทุนลอยตัวของคำสั่งเหล่านั้น เมื่อบัญชีไม่มีคำสั่งเปิด ค่าทั้งสองเท่ากัน เมื่อมีคำสั่งเปิด `equity − balance` คือกำไร/ขาดทุนลอยตัวปัจจุบัน
* **จำนวนเงินอยู่ในสกุลเงินฝาก** ทุกฟิลด์ที่เป็นเงินอยู่ใน `account_currency` อย่าผสมกับสกุลเงินที่เสนอราคาของตราสารโดยไม่แปลงค่า
* **`margin_level` เป็น 0 เมื่อไม่มีคำสั่งเปิด** (การหารด้วยมาร์จิ้นศูนย์ถูกรายงานเป็น 0) จึงต้องตรวจก่อนเทียบกับเกณฑ์ stop-out
* **เวลาเซิร์ฟเวอร์** `server_time` / `server_time_utc` เป็น Timestamp ของ protobuf — ใช้ `.ToDatetime()`; `server_utc_offset_seconds` บอกออฟเซ็ตของโบรกเกอร์
* **เซสชันอ่านอย่างเดียว** หาก `is_investor` เป็น true (รหัสผ่านนักลงทุน) หรือ `account_trade_allowed` เป็น false การเรียกเทรดจะถูกปฏิเสธ — ตรวจค่าเหล่านี้ก่อนวางคำสั่ง

---

## 🔗 ตัวอย่างการใช้งาน

### 1) แบนเนอร์ตอนเริ่มเซสชัน

พิมพ์แบนเนอร์บัญชีที่อ่านง่ายเมื่อบอทเชื่อมต่อ — สะดวกสำหรับล็อกและการตรวจสถานะบัญชี

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" บัญชี #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" โบรกเกอร์ : {s.account_company_name}")
    print(f" ยอดเงิน: {s.account_balance:,.2f} {s.account_currency}")
    print(f" อิควิตี้ : {s.account_equity:,.2f}  (ลอยตัว {floating:+,.2f})")
    print(f" มาร์จิ้น : ใช้ {s.account_margin:,.2f} / ว่าง {s.account_margin_free:,.2f}")
    print(f" เลเวอเรจ 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) ประตูความเสี่ยงก่อนเทรด

ปฏิเสธการเปิดคำสั่งใหม่ เว้นแต่บัญชีรับได้จริง — ตัวกันที่เรียกก่อนทุกการเข้า

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("บัญชีนี้ไม่อนุญาตให้เทรด (อ่านอย่างเดียว / ถูกปิดใช้งาน)")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"มาร์จิ้นว่างต่ำเกินไป: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # margin_level เป็น 0 เมื่อไม่มีคำสั่งเปิด — บังคับเกณฑ์เมื่อมีมาร์จิ้นที่ใช้อยู่แล้วเท่านั้น
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"ระดับมาร์จิ้นต่ำเกินไป: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# การใช้งาน:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) ตัวติดตามอิควิตี้ / ดรอว์ดาวน์

สำรวจอิควิตี้เป็นช่วง ๆ และแจ้งเตือนเมื่อดรอว์ดาวน์จากจุดสูงสุดของเซสชันข้ามขีดจำกัด

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"อิควิตี้={eq:,.2f} จุดสูงสุด={peak:,.2f} ดรอว์ดาวน์={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[แจ้งเตือน] ดรอว์ดาวน์ {dd:.2f}% ≥ {max_dd_percent}% — พิจารณาลดความเสี่ยง")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ ข้อควรระวัง

* **ภาพสถานะ ไม่ใช่สตรีม** อิควิตี้/มาร์จิ้นเป็นการอ่าน ณ จุดเวลา — สอบถามใหม่ทันทีก่อนตรวจความเสี่ยงหรือส่งคำสั่ง อย่าแคชข้ามเวลา
* **`margin_level` == 0 เมื่อไม่มีคำสั่งเปิด** ตรวจ `account_margin > 0` ก่อนเทียบระดับกับเกณฑ์ stop-out/การเข้า
* **สกุลเงินไม่ตรงกัน** ฟิลด์เงินทั้งหมดอยู่ใน `account_currency`; การแปลงกำไร/ขาดทุนของตราสารเป็นสกุลเงินบัญชีเป็นหน้าที่ของคุณ
* **บัญชีอ่านอย่างเดียว / ถูกปิดใช้งาน** `is_investor` หรือ `account_trade_allowed == False` หมายความว่าคำสั่งจะถูกปฏิเสธ แม้การเรียกนี้จะสำเร็จ

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (เดโม)** ฟิลด์มีค่า; `account_currency` ไม่ว่าง; เมื่อบัญชีไม่มีคำสั่งเปิด `equity == balance` และ `account_margin == 0`
* **เมื่อมีคำสั่งเปิด** `equity != balance`, `account_margin > 0` และ `account_margin_level` เป็นเปอร์เซ็นต์ที่สมเหตุสมผล
* **ประตูความเสี่ยง** ทดสอบหน่วย `can_open()` กับสรุปบัญชีสังเคราะห์ (มาร์จิ้นว่างต่ำ เซสชันนักลงทุน เทรดถูกปิด) และยืนยันว่าปฏิเสธ

---

## 📚 ดูเพิ่มเติม

* [สถิติการเทรด](trade_stats.md)
* [ค่าสุดขีดของกำไร/ขาดทุนที่ยังไม่รับรู้](trade_unrealized_pl.md)
* [เส้นโค้งอิควิตี้](equity_history.md)
* [สถิติ + อิควิตี้ + การเทรด](trade_stats_equity_history.md)

* **กลับไปที่:** [ข้อมูลบัญชี — ภาพรวม](Account_Information.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
