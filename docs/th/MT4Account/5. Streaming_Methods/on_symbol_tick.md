# สตรีมทิกสัญลักษณ์

> สตรีม async แบบสดของการอัปเดตทิก (bid/ask) สำหรับหนึ่งหรือหลายสัญลักษณ์

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.on_symbol_tick(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **เพย์โหลด:** `OnSymbolTickData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คืออะไร** เจนเนอเรเตอร์ async ที่ส่งคืนทิกทุกครั้งที่ราคาของสัญลักษณ์ที่สมัครรับเปลี่ยน
* **ทำไมจึงต้องใช้** เพื่อตอบสนองต่อราคาแบบเรียลไทม์แทนการโพล [quote](../3. Symbols_Quotes/quote.md)
* **เมื่อใดควรใช้** กลยุทธ์แบบสด แดชบอร์ด ตัวติดตามสเปรด/ราคา ขับเคลื่อนด้วย `cancellation_event` เสมอ

---

## 🎯 วัตถุประสงค์

* bid/ask แบบสดต่อสัญลักษณ์
* สมัครรับหลายสัญลักษณ์ในสตรีมเดียว
* หยุดอย่างสะอาดผ่านอีเวนต์ยกเลิก

---

## ลายเซ็นเมธอด

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbols` | `list[str]` | สัญลักษณ์ที่จะสมัครรับ |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อหยุดสตรีม |

---

## ⬆️ เอาต์พุต — เจนเนอเรเตอร์ async ของ `OnSymbolTickData`

แต่ละรายการมี `symbol_tick` (`OnSymbolMqlTickInfo`):

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `symbol` | `str` | สัญลักษณ์ |
| `bid` / `ask` | `float` | bid / ask ปัจจุบัน |
| `last` | `float` | ราคาล่าสุด (หากมีให้) |
| `volume` | `int` | ปริมาณทิก |
| `time` / `time_utc` | `datetime` | เวลาทิก (เซิร์ฟเวอร์ / UTC) |

---

## 🧩 หมายเหตุและเคล็ดลับ

* **บริโภคด้วย `async for`** แต่ละรอบคือหนึ่งทิกของหนึ่งในสัญลักษณ์ที่สมัครรับ — ตรวจ `tick.symbol` เพื่อแยกแยะ
* **ส่ง `cancellation_event` เสมอ** และ `.set()` เพื่อหยุดอย่างสะอาด มิฉะนั้นสตรีม (และลูปเชื่อมต่อใหม่) จะทำงานต่อ — ดู [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* **เชื่อมต่อใหม่อัตโนมัติ** การหลุดของ gRPC ชั่วคราวจะถูกลองใหม่ภายใน; `async for` ของคุณยังส่งค่าต่อได้ข้ามการเชื่อมต่อใหม่
* **ไม่มีทิกเมื่อตลาดปิด** ในวันหยุดสุดสัปดาห์/วันหยุด สตรีมยังเปิดอยู่แต่ไม่ส่งค่า — ใช้การหมดเวลาเพื่อไม่ให้บล็อกตลอดไป
* **สำหรับราคาครั้งเดียว** ใช้ [quote](../3. Symbols_Quotes/quote.md); สำหรับหลายสัญลักษณ์พร้อมกันใช้ [quote_many](../3. Symbols_Quotes/quote_many.md)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) สตรีม N ทิกแล้วหยุด

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) เก็บราคาล่าสุดต่อสัญลักษณ์

รักษา dict สแนปช็อตแบบสดที่อ่านจากที่อื่นได้

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # รันจนกว่าผู้เรียกจะส่งสัญญาณหยุด
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) แจ้งเตือนเมื่อถึงระดับราคา

หยุดสตรีมทันทีที่ถึงเป้า

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} ถึง {target} (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ ข้อควรระวัง

* **ไม่มีการยกเลิก = รั่ว** หากไม่มี `cancellation_event` ที่คุณตั้งค่า สตรีมและลูปเชื่อมต่อใหม่จะทำงานตลอดไป
* **บล็อกเมื่อตลาดเงียบ** เซสชันที่ปิดแล้วไม่ส่งทิก — ห่อการบริโภคด้วย `asyncio.wait_for`/`asyncio.timeout`
* **งานต่อทิกต้องเร็ว** การประมวลผลหนักภายในลูปจะทำให้สตรีมค้าง — ส่งต่อไปยังคิว/ทาสก์
* **แยกแยะสัญลักษณ์** เมื่อมีหลายสัญลักษณ์ ให้แยกตาม `tick.symbol` เสมอ

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **ตลาดเปิด** การสมัครรับสัญลักษณ์ที่มีสภาพคล่องจะได้ทิกภายในหนึ่งวินาที; `ask >= bid`
* **หยุดอย่างสะอาด** หลัง `cancellation_event.set()` แล้ว `async for` จะออกทันทีโดยไม่ทิ้งทาสก์ค้าง
* **เส้นทางหมดเวลา** เมื่อตลาดปิด `wait_for(..., timeout=5)` จะส่งคืน/โยนข้อผิดพลาดแทนการค้าง

---

## 📚 ดูเพิ่มเติม

* [ราคาเสนอ](../3. Symbols_Quotes/quote.md)
* [สตรีมเหตุการณ์เทรด](on_trade.md)
* [การจัดการสตรีม gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **กลับไปที่:** [เมธอดสตรีม — ภาพรวม](Streaming_Methods.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
