# ราคาเสนอ

> ราคาเสนอของสัญลักษณ์เดียว — bid, ask, สูงสุด/ต่ำสุดของวัน และเวลา

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.quote(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **เพย์โหลด:** `QuoteData`

## 💬 สรุปสั้นๆ

* **คืออะไร** การอ่านราคาครั้งเดียวของสัญลักษณ์หนึ่งรายการ: `bid`/`ask` ปัจจุบัน, `high`/`low` ของเซสชัน และเวลาราคาเสนอ
* **ทำไมจึงต้องใช้** เพื่ออ่านตลาดก่อนส่งหรือจัดการคำสั่ง
* **ใช้เมื่อใด** เมื่อต้องการอ่านครั้งเดียว หากต้องการฟีดต่อเนื่อง ให้ใช้ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)

---

## 🎯 วัตถุประสงค์

* bid / ask ปัจจุบันของสัญลักษณ์
* สูงสุด / ต่ำสุดของเซสชัน
* เวลาของราคาเสนอ (เซิร์ฟเวอร์ / UTC)
* คำนวณสเปรดและตรวจว่าเทรดได้หรือไม่

---

## ลายเซ็นเมธอด

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // สูงสุดของเซสชัน
  double low = 6;       // ต่ำสุดของเซสชัน
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbol` | `str` | ชื่อสัญลักษณ์ เช่น `"EURUSD"` |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `QuoteData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `symbol` | `str` | สัญลักษณ์ |
| `bid` | `float` | bid ปัจจุบัน (ขายที่ bid) |
| `ask` | `float` | ask ปัจจุบัน (ซื้อที่ ask) |
| `high` / `low` | `float` | สูงสุด / ต่ำสุดของเซสชัน |
| `date_time` / `date_time_utc` | `datetime` | เวลาราคาเสนอ (เซิร์ฟเวอร์ / UTC) |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **สเปรด = `ask − bid`** เป็นหน่วยราคา หากต้องการแสดงเป็น pip ให้หารด้วยขนาด pip ของสัญลักษณ์
* **ซื้อที่ ask ขายที่ bid** คำสั่งซื้อตลาดจะ fill ใกล้ `ask` คำสั่งขายตลาดจะ fill ใกล้ `bid` — สเปรดคือต้นทุนทันทีของการเข้า
* **ฟิลด์เวลาคือ `date_time`** (ไม่ใช่ `time`) เป็น protobuf Timestamp — แปลงด้วย `.ToDatetime()`
* **หนึ่งสัญลักษณ์ต่อการเรียก** หากมีหลายสัญลักษณ์ ให้ใช้ [quote_many](quote_many.md) หากต้องการสตรีมแบบเรียลไทม์ ให้ใช้ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)
* **Market Watch** หากโบรกเกอร์ไม่ส่งราคา อาจต้องเลือกสัญลักษณ์ก่อน — ดู [symbol_select](symbol_select.md)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) Bid / ask / สเปรด

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} สเปรด={spread:.5f}")
    return q
```

### 2) เทรดเฉพาะเมื่อสเปรดแคบ

ตัวกันที่เรียกก่อนเข้า — ข้ามการเข้าเมื่อสเปรดกว้างผิดปกติ (ข่าว ช่วงสภาพคล่องต่ำ)

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: สเปรด {spread:.5f} > {max_spread:.5f} — ข้ามการเข้า")
        return False
    return True

# การใช้งาน: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### 3) ราคาอยู่ตำแหน่งใดในช่วงของวันนี้?

วางราคากลางปัจจุบันภายในสูงสุด/ต่ำสุดของเซสชัน (0% = ต่ำสุด, 100% = สูงสุด)

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: ราคากลาง={mid:.5f} ใน [{q.low:.5f}, {q.high:.5f}] -> {pct:.0f}% ของช่วง")
    return pct
```

---

## ⚠️ ข้อควรระวัง

* **เป็นสแนปช็อต ไม่ใช่สตรีม** ราคาเสนอคือราคา ณ เวลาที่เรียก อย่าโพลในลูปถี่ ๆ — ใช้ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) สำหรับอัปเดตแบบเรียลไทม์
* **สเปรดอยู่ในหน่วยราคา** แปลงเป็น pip ด้วยขนาด pip ของสัญลักษณ์ (ดู [symbol_params_many](symbol_params_many.md)) ก่อนเปรียบเทียบข้ามสัญลักษณ์
* **สัญลักษณ์ที่ยังไม่ได้เลือก** โบรกเกอร์บางรายส่งข้อผิดพลาดหรือราคาเปล่า จนกว่าสัญลักษณ์จะอยู่ใน Market Watch

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ** `ask >= bid` ทั้งคู่เป็นบวก; โดยประมาณ `low <= bid <= high` ระหว่างเซสชัน
* **สัญลักษณ์ที่ไม่รู้จัก** ชื่อสมมติจะทำให้เกิด `ApiExceptionMT4` ไม่ใช่ค่าศูนย์แบบเงียบ
* **ตัวกันสเปรด** `spread_ok()` คืน False เมื่อ `max_spread` เล็กมาก และคืน True เมื่อค่ากว้างพอ

---

## 📚 ดูเพิ่มเติม

* [ราคาเสนอหลายรายการ](quote_many.md)
* [ประวัติราคา (OHLC)](quote_history.md)
* [ทิกสัญลักษณ์ (สตรีม)](../5. Streaming_Methods/on_symbol_tick.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
