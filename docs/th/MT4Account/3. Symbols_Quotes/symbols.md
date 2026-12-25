# สัญลักษณ์

> รายการสัญลักษณ์ทั้งหมดที่มีในบัญชี — ชื่อและดัชนีของแต่ละรายการ

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.symbols(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **เพย์โหลด:** `SymbolsData`

## 💬 สรุปสั้นๆ

* **คืออะไร** ทุกตราสารที่โบรกเกอร์เปิดให้บัญชีนี้ เป็นคู่ `(name, index)`
* **ทำไมจึงต้องใช้** เพื่อค้นหาสัญลักษณ์ที่เทรดได้ขณะรันไทม์ และตรวจอินพุตของผู้ใช้
* **ใช้เมื่อใด** ตอนเริ่มต้น เมื่อสร้างตัวเลือกสัญลักษณ์ หรือก่อนเสนอราคา/เทรดชื่อที่ไม่รู้จัก

---

## 🎯 วัตถุประสงค์

* รายการสัญลักษณ์ทั้งหมดจากโบรกเกอร์
* ตรวจชื่อสัญลักษณ์ก่อนนำไปใช้
* สร้างตารางค้นหา (ชื่อ → ดัชนี) สำหรับการเรียกอื่น

---

## ลายเซ็นเมธอด

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message SymbolsRequest {
}
```

**ข้อความเพย์โหลด:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `SymbolsData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | สัญลักษณ์ทั้งหมดที่มี |

แต่ละ `SymbolNameInfo`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `symbol_name` | `str` | ชื่อสัญลักษณ์ (เช่น `"EURUSD"`) |
| `symbol_index` | `int` | ดัชนีที่โบรกเกอร์กำหนด |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ระวังชื่อฟิลด์** ฟิลด์แบบ repeated คือ `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos` ไม่ใช่ `symbol_name_infos`
* **ชื่อเป็นของโบรกเกอร์** สัญลักษณ์อาจมีคำต่อท้าย (`EURUSD.m`, `EURUSD-ECN`) — อย่าสมมติว่า `"EURUSD"` เปล่ามีอยู่; ให้ตรวจรายการ
* **นี่คือแค็ตตาล็อก ไม่ใช่กฎ** สำหรับขีดจำกัดล็อต จำนวนทศนิยม และโหมดเทรด ให้ใช้ [symbol_params_many](symbol_params_many.md); สำหรับราคา ให้ใช้ [quote](quote.md)
* **Market Watch** โบรกเกอร์บางรายกำหนดให้เลือกสัญลักษณ์ก่อนเสนอราคา — ดู [symbol_select](symbol_select.md)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) แสดงรายการและนับ

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)} สัญลักษณ์ เช่น {names[:8]}")
    return names
```

### 2) สัญลักษณ์มีอยู่หรือไม่ (ยอมรับคำต่อท้าย)?

ตรวจสัญลักษณ์ที่ต้องการ โดยยอมรับคำต่อท้ายของโบรกเกอร์

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # ถอยไปใช้ชื่อแรกที่ขึ้นต้นด้วยสัญลักษณ์ฐาน
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"ไม่พบ '{wanted}'; ใช้ '{matches[0]}'")
        return matches[0]
    raise ValueError(f"ไม่มีสัญลักษณ์ที่ตรงกับ {wanted!r}")
```

### 3) แผนที่ชื่อ → ดัชนี

สร้างตารางค้นหาที่นำไปใช้ซ้ำที่อื่นได้

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ ข้อควรระวัง

* **ชื่อฟิลด์ผิด** คือ `SymbolNameInfos` (S ตัวใหญ่ พหูพจน์) — เป็นแหล่ง `AttributeError` ที่พบบ่อย
* **คำต่อท้าย** อย่าฝัง `"EURUSD"` ไว้ในโค้ด; ให้ตรวจกับรายการจริง เพื่อรองรับโบรกเกอร์ที่ใช้คำต่อท้าย
* **เป็นเพียงแค็ตตาล็อก** ที่นี่ไม่มีราคาหรือกฎการเทรด — ใช้คู่กับ [quote](quote.md) / [symbol_params_many](symbol_params_many.md)

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **ไม่ว่าง** บนบัญชีเดโมที่เชื่อมต่อแล้ว `SymbolNameInfos` มีหลายรายการ และชื่อไม่ซ้ำกัน
* **การหาชื่อ** `resolve_symbol("EURUSD")` คืนชื่อจริงที่มีในรายการ
* **ความสมบูรณ์ของแผนที่** แผนที่ชื่อ→ดัชนีมีความยาวเท่ากับรายการสัญลักษณ์ (ไม่มีชื่อซ้ำ)

---

## 📚 ดูเพิ่มเติม

* [ราคาเสนอ](quote.md)
* [พารามิเตอร์สัญลักษณ์](symbol_params_many.md)
* [เลือกสัญลักษณ์ (Market Watch)](symbol_select.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
