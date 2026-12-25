# ราคาเสนอหลายรายการ

> ราคาเสนอของหลายสัญลักษณ์ในการเรียกครั้งเดียว

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.quote_many(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **เพย์โหลด:** `QuoteManyData`

## 💬 สรุปสั้นๆ

* **คืออะไร** การอ่านราคาแบบชุด — การเรียกครั้งเดียวคืน `QuoteData` ของแต่ละสัญลักษณ์ที่ขอ
* **ทำไมจึงต้องใช้** การเรียกครั้งเดียวสำหรับตะกร้า แทนการเรียก [quote](quote.md) แยก N ครั้ง
* **ใช้เมื่อใด** แดชบอร์ด กลยุทธ์หลายสัญลักษณ์ การสแกนสหสัมพันธ์/สเปรด

---

## 🎯 วัตถุประสงค์

* ราคาเสนอของรายการสัญลักษณ์พร้อมกัน
* จำนวนการเรียกน้อยกว่าการวน [quote](quote.md)
* ฟิลด์รายสัญลักษณ์ชุดเดียวกับราคาเสนอเดี่ยว

---

## ลายเซ็นเมธอด

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // QuoteData หนึ่งรายการต่อสัญลักษณ์
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbols` | `list[str]` | ชื่อสัญลักษณ์ เช่น `["EURUSD", "GBPUSD"]` |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `QuoteManyData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | ราคาเสนอหนึ่งรายการต่อสัญลักษณ์ที่ขอ |

แต่ละ `QuoteData` มี `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` — ดูรายละเอียดฟิลด์ที่ [quote](quote.md)

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ใช้เมธอดนี้แทนการวนลูป** สำหรับหลายสัญลักษณ์ `quote_many` ครั้งเดียวดีกว่าการเรียก `quote` N ครั้ง — จำนวนการเรียกน้อยลงและได้สแนปช็อตที่สอดคล้องกัน
* **จับคู่ด้วย `symbol` ไม่ใช่ตำแหน่ง** จัดทำดัชนีผลลัพธ์ด้วย `q.symbol` แทนการสมมติว่าลำดับการตอบกลับตรงกับลำดับคำขอ
* **รูปทรงเดียวกับราคาเสนอเดี่ยว** — สเปรดคือ `ask − bid` เวลาเป็น protobuf Timestamp
* **ตะกร้าขนาดใหญ่** การขอหลายสัญลักษณ์ทำได้ แต่ให้จำกัดรายการไว้เท่าที่ใช้จริง

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ดึงราคาตะกร้าลง dict

จัดทำดัชนีตามสัญลักษณ์ เพื่อให้การค้นหาไม่ขึ้นกับลำดับ

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### 2) จัดอันดับสัญลักษณ์ตามสเปรด

หาว่าตราสารใดเข้าได้ถูกที่สุด/แพงที่สุดในขณะนี้

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} สเปรด={sp:.5f}")
    return rows
```

### 3) รีเฟรชสแนปช็อตของรายการเฝ้าดู

ดึงรายการเฝ้าดูทั้งหมดพร้อมกันสำหรับทิกของแดชบอร์ด

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ ข้อควรระวัง

* **อย่าสมมติลำดับ** จับคู่ผลลัพธ์ด้วย `q.symbol`; รายการตอบกลับอาจไม่ตรงกับลำดับคำขอ และสัญลักษณ์ที่ไม่รู้จักอาจถูกตัดออก
* **เป็นสแนปช็อต ไม่ใช่สตรีม** สำหรับอัปเดตต่อเนื่อง ให้ใช้ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) พร้อมรายการสัญลักษณ์
* **สเปรดต่างกันตามสัญลักษณ์** เมื่อจัดอันดับข้ามตราสารที่ขนาด pip ไม่เท่ากัน ให้เปรียบเทียบเป็น pip (ผ่าน [symbol_params_many](symbol_params_many.md))

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **ความครอบคลุม** การขอ 3 สัญลักษณ์ที่ถูกต้องคืนราคาเสนอได้สูงสุด 3 รายการ; แต่ละ `symbol` เป็นหนึ่งในรายการที่ขอ
* **ไม่ขึ้นกับลำดับ** สร้าง dict แล้วยืนยันว่าค้นหาตามชื่อได้ โดยไม่ขึ้นกับลำดับการตอบกลับ
* **สอดคล้องกับราคาเสนอเดี่ยว** รายการ `quote_many` ของสัญลักษณ์ตรงกับการเรียก [quote](quote.md) แยกในขณะเดียวกัน (ภายในสัญญาณรบกวนของทิก)

---

## 📚 ดูเพิ่มเติม

* [ราคาเสนอ](quote.md)
* [ประวัติราคา (OHLC)](quote_history.md)
* [ทิกสัญลักษณ์ (สตรีม)](../5. Streaming_Methods/on_symbol_tick.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
