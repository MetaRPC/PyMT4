# พารามิเตอร์สัญลักษณ์

> คู่มือกฎรายสัญลักษณ์: จำนวนทศนิยม ขีดจำกัดล็อต ระดับสต็อป มูลค่าทิก โหมดเทรด และอื่น ๆ — ของสัญลักษณ์เดียวหรือทั้งหมด

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.symbol_params_many(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **เพย์โหลด:** `SymbolParamsManyData`

## 💬 สรุปสั้นๆ

* **คืออะไร** สเปกการเทรดของสัญลักษณ์ — ตัวเลขที่ต้องใช้เพื่อคำนวณขนาด ปัดเศษ และตรวจคำสั่ง
* **ทำไมจึงต้องใช้** เพื่อปรับปริมาณ/ราคาให้เป็นมาตรฐาน เคารพระยะสต็อปขั้นต่ำของโบรกเกอร์ และคำนวณเงินต่อ pip
* **ใช้เมื่อใด** ก่อนคำนวณขนาดหรือส่งคำสั่ง; แคชผลลัพธ์แล้วรีเฟรชเป็นครั้งคราว

---

## 🎯 วัตถุประสงค์

* ปริมาณต่ำสุด / สูงสุด / ขั้น / ขีดจำกัด
* จำนวนทศนิยมและขนาดพอยต์ (ความละเอียด)
* ระดับสต็อปและฟรีซ (ระยะ SL/TP ขั้นต่ำ)
* มูลค่าทิก / ขนาดทิก / ขนาดสัญญา (คำนวณกำไร/ขาดทุน)
* โหมดเทรด โหมดการดำเนินการ โหมดคำนวณมาร์จิ้น
* สวอป มาร์จิ้น สกุลเงินฐาน/กำไร/มาร์จิ้น

---

## ลายเซ็นเมธอด

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // สัญลักษณ์เดียว; ละไว้/ว่างเพื่อดึงทั้งหมด
}
```

**ข้อความเพย์โหลด:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo` มี 67 ฟิลด์; ฟิลด์ที่เกี่ยวข้องกับการเทรดอยู่ด้านล่าง

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbol_name` | str, ไม่บังคับ | จำกัดที่สัญลักษณ์เดียว; ละไว้เพื่อดึงทุกสัญลักษณ์ |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `SymbolParamsManyData`

`symbol_infos` — รายการของ `SymbolParamsManyInfo` ฟิลด์สำคัญ (สังเกตชื่อแบบ PascalCase):

**ตัวตนและความละเอียด**

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `SymbolName` | `str` | ชื่อสัญลักษณ์ |
| `Digits` | `int` | จำนวนทศนิยมของราคา |
| `Point` | `float` | ขนาดพอยต์ (เช่น 0.00001) |
| `SymDescription` | `str` | คำอธิบายที่อ่านได้ |
| `Path` | `str` | พาธ/หมวดใน Market Watch |

**ปริมาณ (ล็อต)**

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | ล็อตต่ำสุด / สูงสุดต่อคำสั่ง |
| `VolumeStep` | `float` | ขั้นของล็อต |
| `VolumeLimit` | `float` | ปริมาณรวมสูงสุดต่อสัญลักษณ์ (0 = ไม่มี) |

**กฎการเทรด**

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | ระยะขั้นต่ำ (พอยต์) ของ SL/TP จากราคา |
| `TradeFreezeLevel` | `int` | ระยะฟรีซ (พอยต์) ใกล้ราคา |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | สิ่งที่อนุญาต (เต็ม / เฉพาะลอง / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | โมเดลการดำเนินการ |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | โหมดคำนวณมาร์จิ้น |

**กำไร/ขาดทุนและต้นทุน**

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | เงินต่อทิกสำหรับ 1 ล็อต |
| `TradeTickSize` | `float` | การเปลี่ยนราคาของหนึ่งทิก |
| `TradeContractSize` | `float` | หน่วยต่อล็อต |
| `SwapLong` / `SwapShort` | `float` | อัตราสวอป |
| `MarginInitial` | `float` | มาร์จิ้นเริ่มต้นต่อล็อต |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | สกุลเงินของสัญลักษณ์ |

**ราคา** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) มีให้ด้วยเพื่อความสะดวก

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `SP_ENUM_SYMBOL_TRADE_MODE` — ฟิลด์ `TradeMode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ปิดการเทรด |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | เฉพาะลอง |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | เฉพาะชอร์ต |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | ปิดได้อย่างเดียว |
| `SYMBOL_TRADE_MODE_FULL` | 4 | เข้าถึงได้เต็มที่ |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — ฟิลด์ `TradeExeMode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | การดำเนินการแบบ Request |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | การดำเนินการแบบ Instant |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | การดำเนินการแบบ Market |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | การดำเนินการแบบ Exchange |

### `SP_ENUM_TRADE_CALC_MODE` — ฟิลด์ `TradeCalcMode`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | คำนวณมาร์จิ้นแบบ Forex |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | คำนวณมาร์จิ้นแบบ Futures |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | คำนวณมาร์จิ้นแบบ CFD |

> เข้าถึงผ่าน `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` เป็นต้น

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ชื่อฟิลด์แบบ PascalCase** ฟิลด์ส่วนใหญ่เป็น `Digits`, `Point`, `VolumeMin`, `TradeMode` — ขึ้นต้นด้วยตัวพิมพ์ใหญ่ ต่างจาก snake_case ในส่วนอื่นของ API
* **ระดับสต็อปเป็นพอยต์ ไม่ใช่ pip** `TradeStopsLevel` คือระยะ SL/TP ขั้นต่ำเป็นพอยต์ — แปลงด้วย `Point` (และจำไว้ว่า 1 pip = 10 พอยต์บนสัญลักษณ์ 5 หลัก)
* **นี่คือแหล่งสำหรับการปรับให้เป็นมาตรฐาน** `VolumeMin/Max/Step` ใช้ปัดล็อต; `Digits`/`Point` ใช้ปัดราคา `normalize_lot` / `normalize_price` ของ MT4Sugar สร้างบนค่าเหล่านี้
* **ขอหนึ่งรายการหรือทั้งหมด** ส่ง `symbol_name` สำหรับสัญลักษณ์เดียว; ละไว้เพื่อดึงทั้งตาราง (อาจมีขนาดใหญ่)
* **แคชไว้** ค่าเหล่านี้แทบไม่เปลี่ยนระหว่างวัน — ดึงครั้งเดียวแล้วใช้ซ้ำ รีเฟรชเป็นครั้งคราว

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ปรับล็อตให้ตรงกฎของโบรกเกอร์

ปัดปริมาณที่ต้องการให้อยู่ในช่วง `[min, max]` ที่อนุญาต ตามขั้นที่ถูกต้อง

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### 2) SL ของฉันห่างจากราคาพอหรือไม่?

ตรวจระยะสต็อปกับ `TradeStopsLevel` ก่อนส่งคำสั่ง

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL ใกล้เกินไป: {sl_distance_price:.5f} < ขั้นต่ำ {min_distance:.5f}")
        return False
    return True
```

### 3) เงินต่อ pip สำหรับหนึ่งล็อต

คำนวณมูลค่ากำไร/ขาดทุนของหนึ่ง pip เพื่อกำหนดขนาดตามความเสี่ยง

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # pip = 10 พอยต์บนสัญลักษณ์ 5/3 หลัก มิฉะนั้น 1 พอยต์
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: ~{value:.2f} {info.CurrencyProfit} ต่อ pip สำหรับ {lots} ล็อต")
    return value
```

---

## ⚠️ ข้อควรระวัง

* **PascalCase ไม่ใช่ snake_case** `info.VolumeMin` ไม่ใช่ `info.volume_min` — เป็น `AttributeError` ที่เกิดได้ง่าย
* **พอยต์กับ pip** `TradeStopsLevel`, `TradeFreezeLevel` และ `Point` เป็นพอยต์; แปลงเป็น pip ก่อนเทียบกับ SL/TP ที่อิง pip
* **`TradeStopsLevel` อาจเป็น 0** โบรกเกอร์บางรายรายงาน 0 (ไม่มีขั้นต่ำ) — SL/TP จึงวางได้ทุกที่ แต่ยังต้องปรับให้ตรง `Digits`
* **เพย์โหลดใหญ่เมื่อขอ "ทั้งหมด"** การละ `symbol_name` คืนทุกสัญลักษณ์ — ขอทีละรายการเมื่อต้องการเพียงรายการเดียว

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **สัญลักษณ์เดียว** `symbol_params_many("EURUSD").symbol_infos` มีหนึ่งรายการ โดย `SymbolName == "EURUSD"`
* **การปรับให้เป็นมาตรฐาน** `normalize_lot(..., 0.0234)` คืนพหุคูณของ `VolumeStep` ภายใน `[VolumeMin, VolumeMax]`
* **ทุกสัญลักษณ์** การละ `symbol_name` คืนหลายรายการ; แต่ละรายการมี `Digits` และ `VolumeStep` เป็นบวก

---

## 📚 ดูเพิ่มเติม

* [มูลค่าและขนาดทิก](tick_value_with_size.md)
* [สัญลักษณ์](symbols.md)
* [ราคาเสนอ](quote.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
