# มูลค่าและขนาดทิก

> มูลค่าทิก ขนาดทิก และขนาดสัญญาต่อสัญลักษณ์ — อินพุตสำหรับคำนวณกำไร/ขาดทุนและขนาดสถานะตามความเสี่ยง

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.tick_value_with_size(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **เพย์โหลด:** `TickValueWithSizeData`

## 💬 สรุปสั้นๆ

* **คืออะไร** สำหรับแต่ละสัญลักษณ์ที่ขอ: มูลค่าเงินของหนึ่งทิก ขนาดราคาของหนึ่งทิก และขนาดสัญญา (หน่วยต่อล็อต)
* **ทำไมจึงต้องใช้** เพื่อแปลง pip เป็นเงิน — เงินต่อ pip การประมาณกำไร/ขาดทุน และการกำหนดล็อตตามความเสี่ยง
* **ใช้เมื่อใด** เมื่อคำนวณขนาดสถานะจากความเสี่ยงเป็นเงิน/เปอร์เซ็นต์ หรือประเมินมูลค่าของการเคลื่อนไหว

---

## 🎯 วัตถุประสงค์

* มูลค่าทิก (เงินต่อทิกสำหรับ 1 ล็อต)
* ขนาดทิก (การเปลี่ยนราคาของหนึ่งทิก)
* ขนาดสัญญา (หน่วยต่อล็อต)
* น้ำหนักเบา — มีเฉพาะตัวเลขที่ต้องใช้กำหนดขนาด

---

## ลายเซ็นเมธอด

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // เงินต่อทิก, 1 ล็อต
  double TradeTickSize = 4;       // การเปลี่ยนราคาต่อทิก
  double TradeContractSize = 5;   // หน่วยต่อล็อต
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | สัญลักษณ์ที่ต้องการสอบถาม เช่น `["EURUSD", "XAUUSD"]` |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `TickValueWithSizeData`

`infos` — รายการของ `SymbolTickValueWithSizeInfo`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `symbolName` | `str` | สัญลักษณ์ (สังเกต camelCase) |
| `TradeTickValue` | `float` | มูลค่าเงินของหนึ่งทิก สำหรับ 1 ล็อต (ในสกุลเงินฝาก) |
| `TradeTickSize` | `float` | การเปลี่ยนราคาของหนึ่งทิก |
| `TradeContractSize` | `float` | หน่วยต่อล็อต |
| `index` | `int` | ตำแหน่งในคำขอ |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **นี่คือชุดย่อยของ [symbol_params_many](symbol_params_many.md)** ที่ต้องใช้กำหนดขนาด — ใช้เมื่อต้องการเฉพาะตัวเลขทิก/สัญญาของหลายสัญลักษณ์พร้อมกัน
* **เงินต่อ pip** = `TradeTickValue × (pip_size / TradeTickSize)` โดย `pip_size` คือ 10 × พอยต์บน FX 5/3 หลัก (ดึง `Point`/`Digits` จาก [symbol_params_many](symbol_params_many.md))
* **ชื่อฟิลด์ผสมตัวพิมพ์** `symbolName` เป็น camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` เป็น PascalCase
* **ค่าเป็นต่อ 1 ล็อต** ในสกุลเงินฝากของบัญชี — คูณด้วยขนาดล็อตของคุณ
* **MT4Sugar สร้างบนค่านี้** สำหรับ `calc_lot_by_risk` / `calc_cash_risk`

---

## 🔗 ตัวอย่างการใช้งาน

### 1) มูลค่าทิกของตะกร้า

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### 2) เงินต่อ pip

แปลงมูลค่าทิกเป็นมูลค่าต่อ pip (ต้องใช้ขนาด pip ของสัญลักษณ์)

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {value:.2f} ต่อ pip สำหรับ {lots} ล็อต")
    return value
```

### 3) ขนาดล็อตตามความเสี่ยง

กำหนดขนาดสถานะให้การโดน stop-loss มีต้นทุนคงที่

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # ต่อ pip สำหรับ 1 ล็อต
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # ปัดตามขั้นปริมาณของโบรกเกอร์
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"ความเสี่ยง {risk_amount:.2f} @ SL {sl_pips} pip -> {lots:.2f} ล็อต")
    return round(lots, 2)
```

---

## ⚠️ ข้อควรระวัง

* **ฟิลด์ผสมตัวพิมพ์** `symbolName` (camelCase) แต่ `TradeTickValue` (PascalCase) — ต้องตรงทุกตัวอักษร
* **ต่อ 1 ล็อต** อย่าลืมคูณด้วยขนาดล็อต; ค่าดิบสมมติว่าเป็นหนึ่งล็อต
* **pip กับทิก** ทิก ≠ pip แปลงผ่านขนาด pip ของสัญลักษณ์ (`Point`/`Digits` จาก [symbol_params_many](symbol_params_many.md))
* **สกุลเงินฝาก** `TradeTickValue` อยู่ในสกุลเงินบัญชีอยู่แล้ว — ไม่ต้องแปลง FX

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **สัญลักษณ์ที่รู้จัก** สำหรับ EURUSD บนบัญชี USD ค่า `TradeTickValue` ≈ 1.0 สำหรับ 1 ล็อตที่ขนาดทิก 0.00001
* **ชุด** การขอ 3 สัญลักษณ์คืน `infos` ได้สูงสุด 3 รายการ; จับคู่ด้วย `symbolName`
* **ความสมเหตุสมผลของการกำหนดขนาด** `lot_for_risk(risk=50, sl_pips=50)` บน EURUSD คืนประมาณ 0.10 ล็อต (≈ $1/pip) — ปรับตามมูลค่าทิกจริง

---

## 📚 ดูเพิ่มเติม

* [พารามิเตอร์สัญลักษณ์](symbol_params_many.md)
* [สัญลักษณ์](symbols.md)
* [สรุปบัญชี](../1. Account_Information/account_summary.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
