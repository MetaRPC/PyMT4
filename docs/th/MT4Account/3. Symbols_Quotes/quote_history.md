# ประวัติราคา (OHLC)

> ประวัติแท่ง OHLC ของสัญลักษณ์และไทม์เฟรมในช่วงเวลาที่กำหนด — แท่งเทียนสำหรับกราฟ อินดิเคเตอร์ และการแบ็กเทสต์

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.quote_history(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **เพย์โหลด:** `QuoteHistoryData`

## 💬 สรุปสั้นๆ

* **คืออะไร** รายการแท่ง OHLC ของสัญลักษณ์หนึ่งรายการที่ไทม์เฟรมที่เลือก ระหว่าง `from_time` และ `to_time`
* **ทำไมจึงต้องใช้** การวาดกราฟ อินดิเคเตอร์ (SMA/ATR/…) และการแบ็กเทสต์
* **ใช้เมื่อใด** การวิเคราะห์ใดที่ต้องการแท่งเทียน แทนราคาแบบเรียลไทม์ค่าเดียว

---

## 🎯 วัตถุประสงค์

* แท่ง OHLC ตามไทม์เฟรม (M1 … MN1)
* จำกัดด้วยช่วงเวลาเริ่ม/สิ้นสุด
* ปริมาณทิกและสเปรดต่อแท่ง
* ป้อนอินดิเคเตอร์ กราฟ และการแบ็กเทสต์

---

## ลายเซ็นเมธอด

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // สังเกต camelCase
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**ข้อความเพย์โหลด:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbol` | `str` | ชื่อสัญลักษณ์ |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | ไทม์เฟรมของแท่ง (`QH_PERIOD_*`) |
| `from_time` | datetime | จุดเริ่มของช่วง (UTC) |
| `to_time` | datetime | จุดสิ้นสุดของช่วง (UTC) |
| `deadline` | datetime, ไม่บังคับ | กำหนดเวลาสิ้นสุดแบบสัมบูรณ์ตาม UTC ของการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `QuoteHistoryData`

`historical_quotes` — รายการแท่ง `HistoryQuote`:

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | เวลาเปิดแท่ง (เซิร์ฟเวอร์ / UTC) |
| `open` / `high` / `low` / `close` | `float` | ราคา OHLC |
| `tick_volume` | `int` | จำนวนทิกในแท่ง |
| `real_volume` | `int` | ปริมาณจริง (0 หากโบรกเกอร์ไม่ให้ค่านี้) |
| `spread` | `int` | สเปรดของแท่ง เป็นพอยต์ |
| `symbol` | `str` | สัญลักษณ์ |
| `index` | `int` | ดัชนีแท่งในชุดข้อมูล |

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — อินพุต `timeframe`

| ค่าคงที่ | ความหมาย |
|----------|---------|
| `QH_PERIOD_M1` | 1 นาที |
| `QH_PERIOD_M5` | 5 นาที |
| `QH_PERIOD_M15` | 15 นาที |
| `QH_PERIOD_M30` | 30 นาที |
| `QH_PERIOD_H1` | 1 ชั่วโมง |
| `QH_PERIOD_H4` | 4 ชั่วโมง |
| `QH_PERIOD_D1` | 1 วัน |
| `QH_PERIOD_W1` | 1 สัปดาห์ |
| `QH_PERIOD_MN1` | 1 เดือน |

> เข้าถึงผ่าน `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` (หมายเหตุ: นี่คือ
> enum ของ `market_info` ที่เมธอดนี้ต้องการ — ไม่ใช่ `QHB_PERIOD_*` ที่ชื่อคล้ายกันจาก
> โมดูล `quote_history` แบบแยกต่างหาก)

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ใช้ enum ให้ถูก** เมธอดนี้ต้องการ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) การส่งค่าจากโมดูลอื่นจะไม่ตรงกัน
* **`from_time` / `to_time` เป็นค่าที่ต้องระบุ** และเป็น datetime (UTC) — ช่วงนี้จำกัดจำนวนแท่งที่ได้รับกลับมา
* **`tick_volume` เทียบกับ `real_volume`** ใน FX โบรกเกอร์ส่วนใหญ่รายงานปริมาณทิก; `real_volume` มักเป็น 0
* **แท่งเรียงตามเวลา** ด้วย `time`; `index` คือตำแหน่งในชุดข้อมูล
* **สำหรับราคาแบบเรียลไทม์ค่าเดียว** ใช้ [quote](quote.md); สำหรับสตรีมแบบเรียลไทม์ ใช้ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md)

---

## 🔗 ตัวอย่างการใช้งาน

### 1) ดึงแท่งรายชั่วโมง N แท่งล่าสุด

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"{len(bars)} แท่ง H1")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### 2) ค่าเฉลี่ยเคลื่อนที่อย่างง่ายของราคาปิด

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### 3) ช่วงราคารายวันเฉลี่ย (14 วันล่าสุด)

การอ่านความผันผวนแบบ ATR อย่างรวดเร็วจากแท่งรายวัน

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ ข้อควรระวัง

* **enum ไทม์เฟรมผิด** ใช้ `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` — ไม่ใช่ `QHB_PERIOD_*` จากโมดูลอื่น
* **ช่วงกว้างเกินไป** ไทม์เฟรมละเอียดในช่วงยาวจะคืนแท่งจำนวนมาก — จำกัดหน้าต่างให้พอดีกับที่ต้องการ
* **แท่งสุดท้ายยังไม่สมบูรณ์** แท่งล่าสุดอาจยังก่อตัวอยู่ ให้ถือเป็นค่าชั่วคราว
* **ผลลัพธ์ว่าง** วันหยุดสุดสัปดาห์/วันหยุดนักขัตฤกษ์ หรือช่วงนอกเซสชัน อาจได้แท่งน้อยหรือไม่มีเลย — ตรวจก่อนจัดทำดัชนี

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ** H1 ใน 48 ชั่วโมงล่าสุดคืนจำนวนแท่งที่สมเหตุสมผล โดย `high >= low` และ `low <= close <= high`
* **ลำดับ** แท่งเรียง `time` จากน้อยไปมาก; เวลาของแท่งสุดท้ายใกล้กับเวลาปัจจุบัน
* **การขยายตามไทม์เฟรม** D1 ใน 14 วันคืนประมาณ 10–14 แท่ง (วันทำการ) น้อยกว่า H1 มาก

---

## 📚 ดูเพิ่มเติม

* [ราคาเสนอ](quote.md)
* [ราคาเสนอหลายรายการ](quote_many.md)
* [ทิกสัญลักษณ์ (สตรีม)](../5. Streaming_Methods/on_symbol_tick.md)

* **กลับไปที่:** [สัญลักษณ์และราคาเสนอ — ภาพรวม](Symbols_Quotes.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
