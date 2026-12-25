# เลือกสัญลักษณ์ (Market Watch)

> เพิ่มสัญลักษณ์เข้า Market Watch หรือนำออกจาก Market Watch

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.symbol_select(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **เพย์โหลด:** `SymbolSelectData`

## 💬 สรุปสั้นๆ

* **คืออะไร** สลับสถานะสัญลักษณ์ใน Market Watch ของเทอร์มินัล (เลือก = เพิ่ม, ยกเลิกการเลือก = นำออก)
* **ทำไมจึงต้องใช้** โบรกเกอร์บางรายจะไม่เสนอราคาหรือให้เทรดสัญลักษณ์ จนกว่าจะถูกเลือก
* **ใช้เมื่อใด** ก่อนเสนอราคา/เทรดสัญลักษณ์ที่อาจยังไม่อยู่ใน Market Watch

---

## 🎯 วัตถุประสงค์

* เพิ่มสัญลักษณ์เข้า Market Watch
* นำสัญลักษณ์ออกจาก Market Watch
* ยืนยันการดำเนินการผ่าน `success`

---

## ลายเซ็นเมธอด

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = เพิ่มเข้า Market Watch, False = นำออก
}
```

**ข้อความเพย์โหลด:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbol` | `str` | ชื่อสัญลักษณ์ |
| `select` | `bool` | `True` เพื่อเพิ่มเข้า Market Watch, `False` เพื่อนำออก ค่าเริ่มต้น `True` |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `SymbolSelectData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `success` | `bool` | True หากการเลือก/ยกเลิกการเลือกถูกนำไปใช้ |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **เลือกก่อนเสนอราคา/เทรด** สัญลักษณ์ที่ยังไม่อยู่ใน Market Watch — โบรกเกอร์บางรายปฏิเสธข้อมูล/คำสั่งของสัญลักษณ์ที่ยังไม่ได้เลือก
* **ยกเลิกการเลือกเพื่อจัดระเบียบ** (`select=False`) แต่อย่านำสัญลักษณ์ที่ยังมีคำสั่งเปิดหรือการสมัครรับข้อมูลที่ใช้งานอยู่ออก
* **เกือบเป็น idempotent** การเลือกสัญลักษณ์ที่เลือกไว้แล้วจะคืนเพียง `success=True`
* **ตรวจชื่อก่อน** ด้วย [symbols](symbols.md) — การเลือกสัญลักษณ์ที่ไม่มีอยู่จะล้มเหลว

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ให้แน่ใจว่าสัญลักษณ์พร้อมใช้

ตัวช่วยที่เรียกก่อนเสนอราคา/เทรดสัญลักษณ์ที่ไม่คุ้นเคย

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"เลือก {symbol} ไม่ได้")
    return res.success

# การใช้งาน:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### 2) เพิ่มแล้วจึงนำออก

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # จัดระเบียบ
```

### 3) เตรียมรายการเฝ้าดู

เลือกทุกอย่างที่กลยุทธ์ต้องใช้ไว้ล่วงหน้า

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("เลือกไม่สำเร็จ:", missing)
    return ok
```

---

## ⚠️ ข้อควรระวัง

* **สัญลักษณ์ไม่ถูกต้อง** การเลือกชื่อที่ไม่มีในบัญชีจะล้มเหลว (หรือ raise) — ตรวจกับ [symbols](symbols.md) ก่อน
* **อย่ายกเลิกการเลือกสัญลักษณ์ที่ใช้งานอยู่** การนำสัญลักษณ์ที่มีคำสั่งเปิดหรือสตรีมแบบเรียลไทม์ออกอาจรบกวนการทำงานเหล่านั้น
* **การเลือกไม่ได้การันตีข้อมูล** `success=True` หมายความว่าอยู่ใน Market Watch แล้ว; ราคาเสนอแรกอาจยังหน่วงเล็กน้อยระหว่างที่ข้อมูลถูกเติม

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เลือกสัญลักษณ์ที่ถูกต้อง** คืน `success=True`; การเรียก [quote](quote.md) ต่อจากนั้นใช้งานได้
* **ยกเลิกการเลือก** `select=False` คืน `success=True` สำหรับสัญลักษณ์ที่เลือกไว้
* **ชื่อไม่ถูกต้อง** สัญลักษณ์สมมติคืน `success=False` หรือ raise `ApiExceptionMT4`

---

## 📚 ดูเพิ่มเติม

* [สัญลักษณ์](symbols.md)
* [ราคาเสนอ](quote.md)
* [พารามิเตอร์สัญลักษณ์](symbol_params_many.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
