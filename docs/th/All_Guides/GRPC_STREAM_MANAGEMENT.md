# คู่มือการสตรีม gRPC และการจัดการการสมัครรับข้อมูล

> **คู่มือฉบับสมบูรณ์** สำหรับการทำงานกับการสมัครรับข้อมูลแบบเรียลไทม์ใน PyMT4

เอกสารนี้ครอบคลุม:

- ✅ **วิธีสมัครรับข้อมูลอย่างถูกต้อง** จากสตรีมข้อมูลตลาด
- ✅ **วิธีหยุดการสมัครรับข้อมูล** โดยไม่ให้ทรัพยากรรั่ว
- ✅ **รูปแบบที่ใช้บ่อย** ตั้งแต่แบบง่ายไปจนถึงขั้นสูง
- ✅ **สถาปัตยกรรม** และกลไกความปลอดภัยที่มีมาในตัว
- ✅ **การแก้ปัญหา** และแนวปฏิบัติที่ดี

---

## สารบัญ

1. [เริ่มต้นอย่างรวดเร็ว - การสมัครรับข้อมูลแบบง่าย](#เริ่มต้นอย่างรวดเร็ว-การสมัครรับข้อมูลแบบง่าย)
2. [เมธอดสตรีมที่มีให้ใช้](#เมธอดสตรีมที่มีให้ใช้)
3. [รูปแบบครบชุด (ง่าย → ขั้นสูง)](#รูปแบบครบชุด-ง่าย-ขั้นสูง)
4. [ปัญหา: เหตุใดสตรีมจึงต้องมีการจัดการ](#ปัญหา-เหตุใดสตรีมจึงต้องมีการจัดการ)
5. [วิธีแก้และแนวปฏิบัติที่ดี](#วิธีแก้และแนวปฏิบัติที่ดี)
6. [ตัวอย่างขั้นสูงพร้อม Enum](#ตัวอย่างขั้นสูงพร้อม-enum)
7. [สตรีมพร้อมกันหลายรายการ](#สตรีมพร้อมกันหลายรายการ)
8. [สถาปัตยกรรมและความปลอดภัย](#บันทึกสถาปัตยกรรม)
9. [การแก้ปัญหา](#การแก้ปัญหาและการรั่วของงาน-async)

---

## เริ่มต้นอย่างรวดเร็ว - การสมัครรับข้อมูลแบบง่าย {#เริ่มต้นอย่างรวดเร็ว-การสมัครรับข้อมูลแบบง่าย}

### 1️⃣ รูปแบบที่ง่ายที่สุด (หมดเวลาอัตโนมัติ)

**ใช้ asyncio.wait_for** - หยุดอัตโนมัติเมื่อครบเวลา:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ตั้งค่าการเชื่อมต่อ
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ สตรีม 10 วินาที - หยุดอัตโนมัติ!
    try:
        async def process_ticks():
            tick_count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD", "GBPUSD"]):
                tick_count += 1
                tick = tick_data.symbol_tick
                print(f"[{tick_count}] {tick.symbol}: Bid={tick.bid:.5f}, Ask={tick.ask:.5f}")

                if tick_count >= 10:
                    break

        await asyncio.wait_for(process_ticks(), timeout=10.0)
        print("สตรีมเสร็จสิ้น")

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(main())
```

**เมื่อใดควรใช้:** ตัวอย่างสั้น ๆ การทดสอบ ช่วงติดตามราคาแบบสั้น

---

### 2️⃣ รูปแบบควบคุมด้วยตนเอง

**เพื่อการควบคุมเต็มที่** - คุณเป็นผู้ตัดสินใจว่าจะหยุดเมื่อใด:

```python
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    # ✅ สร้างอีเวนต์ยกเลิก
    cancel_event = asyncio.Event()

    async def monitor_prices():
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"ราคา: {tick.bid:.5f}")

    # เริ่มติดตามในพื้นหลัง
    monitor_task = asyncio.create_task(monitor_prices())

    # ... ทำงานอื่น ...

    # หยุดเมื่อต้องการ
    await asyncio.sleep(5)
    cancel_event.set()  # ส่งสัญญาณให้สตรีมหยุด
    await asyncio.sleep(0.5)  # ให้เวลาสตรีมเก็บกวาดทรัพยากร

    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(main())
```

**เมื่อใดควรใช้:** การติดตามระยะยาว บริการพื้นหลัง แอปพลิเคชันใช้งานจริง

---

## เมธอดสตรีมที่มีให้ใช้ {#เมธอดสตรีมที่มีให้ใช้}

### MT4Account (สตรีมระดับล่าง)

เมธอดสตรีมทั้งหมดส่งกลับ **async generator** ที่ yield ออบเจ็กต์ข้อมูล

| เมธอด | คำอธิบาย | ส่งกลับ (async generator) |
|--------|-------------|---------------------------|
| `on_symbol_tick(symbols)` | ทิกราคาแบบเรียลไทม์ของสัญลักษณ์ | `OnSymbolTickData` |
| `on_trade()` | เหตุการณ์การเทรด (คำสั่งถูกเปิด อัปเดต ลบ) | `OnTradeData` |
| `on_opened_orders_tickets(pull_interval_milliseconds)` | รายการ ticket ของคำสั่งที่เปิดอยู่และคำสั่ง pending แบบสด | `OnOpenedOrdersTicketsData` |
| `on_opened_orders_profit(timer_period_milliseconds)` | อัปเดตกำไร/ขาดทุนของคำสั่งที่เปิดอยู่ (+ สแนปช็อตบัญชี) | `OnOpenedOrdersProfitData` |

**ทุกเมธอดรองรับพารามิเตอร์ `cancellation_event` เพื่อหยุดอย่างเป็นระเบียบ**

> MT4 มีเมธอดสตรีมสี่ตัว ไม่มี `on_trade_transaction` /
> `on_position_profit` / การสตรีม DOM — สิ่งเหล่านั้นมีเฉพาะใน MT5

**เอกสาร:**
- [ภาพรวมเมธอดสตรีม](../MT4Account/MT4Account.Master.Overview.md)

**ตัวอย่าง:**

- `examples/1_lowlevel/03_streaming_methods.py` - ตัวอย่างการสตรีมระดับล่าง
- `examples/main.py streaming` - รันชุดเดียวกันผ่านจุดเข้าเดียว

---

## รูปแบบครบชุด (ง่าย → ขั้นสูง) {#รูปแบบครบชุด-ง่าย-ขั้นสูง}

### รูปแบบที่ 1: ตัวอย่างสั้น (5-10 วินาที)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def quick_stream_example():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    try:
        # ✅ หมดเวลาอัตโนมัติ - เหมาะสำหรับการทดสอบ
        async def process():
            count = 0
            async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
                tick = tick_data.symbol_tick
                count += 1
                print(f"ทิก #{count}: {tick.bid:.5f}")

                if count >= 5:
                    break

        await asyncio.wait_for(process(), timeout=10.0)

    finally:
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(quick_stream_example())
# หยุดหลัง 5 ทิก หรือ 10 วินาทีโดยอัตโนมัติ ✅
```

---

### รูปแบบที่ 2: สตรีมจำกัดจำนวนเหตุการณ์

```python
async def event_limited_streaming():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()
    max_events = 100
    count = 0

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            tick = tick_data.symbol_tick
            print(f"[{count}] {tick.symbol}: {tick.bid:.5f}")

            if count >= max_events:
                print(f"ถึงจำนวนเหตุการณ์สูงสุด ({max_events}) แล้ว - กำลังหยุด")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # รอให้เก็บกวาดทรัพยากรอย่างเป็นระเบียบ
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(event_limited_streaming())
```

---

### รูปแบบที่ 3: หยุดตามเงื่อนไข

```python
async def condition_based_stop():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    cancel_event = asyncio.Event()

    try:
        # ✅ หยุดเมื่อเงื่อนไขที่กำหนดเป็นจริง
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick
            print(f"ราคา: {tick.bid:.5f}")

            # หยุดถ้าราคาข้ามเกณฑ์
            if tick.bid > 1.10000:
                print("ถึงราคาเป้าหมายแล้ว!")
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(condition_based_stop())
```

---

### รูปแบบที่ 4: บริการพื้นหลังพร้อมการควบคุมด้วยตนเอง

```python
class PriceMonitor:
    def __init__(self, account: MT4Account):
        self.account = account
        self.cancel_event = asyncio.Event()
        self.task = None

    async def start(self, symbols: list[str]):
        """เริ่มติดตามในพื้นหลัง"""
        self.task = asyncio.create_task(self._monitor_prices(symbols))

    async def _monitor_prices(self, symbols: list[str]):
        """ลูปติดตามภายใน"""
        async for tick_data in self.account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=self.cancel_event
        ):
            tick = tick_data.symbol_tick
            self._process_tick(tick)

    def _process_tick(self, tick):
        """ประมวลผลแต่ละทิก"""
        print(f"{tick.symbol}: {tick.bid:.5f} / {tick.ask:.5f}")
        # ตรรกะของคุณอยู่ที่นี่...

    async def stop(self):
        """หยุดการติดตามอย่างเป็นระเบียบ"""
        self.cancel_event.set()

        if self.task:
            await asyncio.sleep(0.5)  # ให้เวลาเก็บกวาดทรัพยากร
            await self.task

# การใช้งาน:
async def main():
    account = MT4Account(
        user=12345,
        password="password",
        grpc_server="mt4.mrpc.pro:443"
    )
    await account.connect_by_server_name(
        server_name="YourBroker-Demo",
        base_chart_symbol="EURUSD"
    )

    monitor = PriceMonitor(account)
    await monitor.start(["EURUSD", "GBPUSD"])

    print("กำลังติดตาม... กด Ctrl+C เพื่อหยุด")
    await asyncio.sleep(30)  # ติดตาม 30 วินาที

    await monitor.stop()
    try:
        await account.channel.close()
    except Exception as e:
        print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(main())
```

---

## ปัญหา: เหตุใดสตรีมจึงต้องมีการจัดการ {#ปัญหา-เหตุใดสตรีมจึงต้องมีการจัดการ}

เมื่อทำงานกับการสตรีม gRPC ใน PyMT4 การเข้าใจวงจรชีวิตของสตรีมเป็นสิ่งสำคัญ:

**การสมัครรับสตรีม** (`on_symbol_tick`, `on_trade` ฯลฯ) เป็น **งาน async ที่ทำงานอยู่พร้อมการเชื่อมต่อเครือข่าย** ซึ่งจะทำงานต่อไปจนกว่าจะถูกหยุดอย่างชัดเจน

---

## คำอธิบายปัญหา {#วิธีแก้และแนวปฏิบัติที่ดี}

### สิ่งที่เกิดขึ้นเมื่อไม่เก็บกวาดทรัพยากรอย่างถูกต้อง

```python
# ❌ ไม่ดี: สตรีมทำงานต่อไปไม่มีที่สิ้นสุด
async def bad_example():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    count = 0
    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        count += 1
        print(f"ทิก: {tick_data.symbol_tick.bid:.5f}")

        if count >= 10:
            break  # ❌ ปัญหา: สตรีมยังทำงานอยู่ในพื้นหลัง!
                   # ❌ ปัญหา: การเชื่อมต่อ gRPC ยังไม่ถูกปิด!

    # ❌ สตรีมยังใช้ทรัพยากรต่อไป
    # ❌ การเชื่อมต่อเครือข่ายยังเปิดอยู่
    # ❌ หน่วยความจำสะสมทีละน้อย
```

**ผลลัพธ์:**

- งาน async ในพื้นหลังยังใช้ทรัพยากรต่อไป
- เทอร์มินัล MT4 ยังส่งอัปเดตต่อไป
- **งาน async รั่ว** - งานสะสมใน event loop
- การเชื่อมต่อเครือข่ายยังเปิดอยู่
- สตรีมที่ถูกทิ้งหลายรายการ = **ทรัพยากรรั่วอย่างรุนแรง**

---

## วิธีแก้และแนวปฏิบัติที่ดี {#ตัวอย่างขั้นสูงพร้อม-enum}

## วิธีแก้ที่ 1: ใช้ cancellation_event เสมอ ✅ {#สตรีมพร้อมกันหลายรายการ}

### รูปแบบที่ 1: สร้าง cancellation_event ตั้งแต่ต้น

```python
async def proper_cancellation():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ สำคัญมาก: สร้างอีเวนต์ยกเลิก
    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event  # ✅ ส่งให้สตรีม
        ):
            tick = tick_data.symbol_tick
            print(f"ราคา: {tick.bid:.5f}")

            if some_condition:
                cancel_event.set()  # ✅ ถูกต้อง: ส่งสัญญาณให้หยุด
                break

    finally:
        # ✅ สำคัญมาก: ให้เวลาสตรีมเก็บกวาดทรัพยากร
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(proper_cancellation())
```

### รูปแบบที่ 2: หมดเวลาด้วย asyncio.wait_for

```python
async def timeout_pattern():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async def stream_with_limit():
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                print(f"ราคา: {tick_data.symbol_tick.bid:.5f}")

        # ✅ หยุดอัตโนมัติหลัง 30 วินาที
        await asyncio.wait_for(stream_with_limit(), timeout=30.0)

    except asyncio.TimeoutError:
        print("สตรีมถึงเวลาหมดแล้ว")
        cancel_event.set()

    finally:
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(timeout_pattern())
```

---

## วิธีแก้ที่ 2: เก็บกวาดทรัพยากรในบล็อก finally เสมอ ✅ {#บันทึกสถาปัตยกรรม}

**สำคัญมาก:** ปิดแชนเนลและรอให้สตรีมเก็บกวาดทรัพยากรเสมอ

### ✅ ถูกต้อง - เก็บกวาดทรัพยากรอย่างเหมาะสม

```python
async def proper_cleanup():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # ประมวลผลข้อมูล...
            pass

    finally:
        # ✅ สำคัญมาก: ลำดับการเก็บกวาดทรัพยากรที่ถูกต้อง
        # ขั้นตอนที่ 1: ส่งสัญญาณให้สตรีมทั้งหมดหยุด
        cancel_event.set()

        # ขั้นตอนที่ 2: รอให้เก็บกวาดอย่างเป็นระเบียบ (0.5-1.0 วินาที)
        await asyncio.sleep(0.5)

        # ขั้นตอนที่ 3: ปิดแชนเนล gRPC
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(proper_cleanup())
```

---

## ข้อผิดพลาดที่พบบ่อยในการสตรีม {#การแก้ปัญหาและการรั่วของงาน-async}

### ❌ ข้อผิดพลาดที่ 1: ไม่มีอีเวนต์ยกเลิก

```python
# ❌ ผิด: ไม่มีทางหยุดสตรีมอย่างเป็นระเบียบ
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        print(tick_data.symbol_tick.bid)
        # ถ้าต้องการหยุด - คุณหยุดอย่างเป็นระเบียบไม่ได้!
```

**วิธีแก้:**
```python
# ✅ ถูกต้อง: หยุดอย่างเป็นระเบียบได้ทุกเมื่อ
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        print(tick_data.symbol_tick.bid)
        # ตอนนี้เรียก cancel_event.set() เพื่อหยุดได้
```

---

### ❌ ข้อผิดพลาดที่ 2: Break โดยไม่เก็บกวาดทรัพยากร

```python
# ❌ ผิด: Break ไม่ได้เก็บกวาดทรัพยากร
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    async for tick_data in account.on_symbol_tick(symbols=["EURUSD"]):
        if some_condition:
            break  # ❌ สตรีมยังทำงานอยู่!

    # ❌ ไม่มีการเก็บกวาด - ทรัพยากรรั่ว!
```

**วิธีแก้:**
```python
# ✅ ถูกต้อง: เก็บกวาดทรัพยากรอย่างเหมาะสมใน finally
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            if some_condition:
                cancel_event.set()
                break

    finally:
        await asyncio.sleep(0.5)  # ✅ เวลาสำหรับเก็บกวาดทรัพยากร
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")
```

---

### ❌ ข้อผิดพลาดที่ 3: ไม่ปิดแชนเนล

```python
# ❌ ผิด: แชนเนลไม่เคยถูกปิด
async def bad():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    async for tick_data in account.on_symbol_tick(
        symbols=["EURUSD"],
        cancellation_event=cancel_event
    ):
        # ประมวลผล...
        pass

    # ❌ ลืมปิดแชนเนล - การเชื่อมต่อรั่ว!
```

**วิธีแก้:**
```python
# ✅ ถูกต้อง: ปิดใน finally เสมอ
async def good():
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            # ประมวลผล...
            pass

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        await account.channel.close()  # ✅ สำคัญมาก: ปิดเสมอ
```

---

## ตัวอย่างขั้นสูงพร้อม Enum

### ตัวอย่างที่ 1: ติดตามเหตุการณ์การเทรด

`on_trade` yield `OnTradeData` พร้อม `type` (`MT4_SUB_ENUM_EVENT_GROUP_TYPE`) และ
payload `event_data` (`OnTadeEventData`) ที่เก็บรายการสี่ชุด: `new_orders`,
`updated_orders`, `removed_orders` และ `new_history_orders` แต่ละคำสั่งมีฟิลด์
`type` (`SUB_ORDER_OPERATION_TYPE`: `SUB_OP_BUY`, `SUB_OP_SELL`, …)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def monitor_trade_events():
    """ติดตามเหตุการณ์การเทรดและติดป้ายการดำเนินการของคำสั่งด้วย enum ของ protobuf"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ค่า enum ของประเภทการดำเนินการ (SUB_ORDER_OPERATION_TYPE)
    BUY  = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY
    SELL = sub_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL

    try:
        print("กำลังติดตามเหตุการณ์การเทรด...")

        async for ev in account.on_trade(cancellation_event=cancel_event):
            data = ev.event_data

            for o in data.new_orders:
                side = "ซื้อ" if o.type == BUY else ("ขาย" if o.type == SELL else str(o.type))
                print(f"[ใหม่] #{o.ticket} {side} {o.symbol} @ {o.open_price:.5f} "
                      f"lots={o.lots:.2f} SL={o.stop_loss:.5f} TP={o.take_profit:.5f}")

            for upd in data.updated_orders:
                cur = upd.current
                print(f"[อัปเดต] #{cur.ticket} {cur.symbol} SL={cur.stop_loss:.5f} "
                      f"TP={cur.take_profit:.5f} กำไร={cur.order_profit:.2f}")

            for o in data.removed_orders:
                print(f"[ลบ] #{o.ticket} {o.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(monitor_trade_events())
```

---

### ตัวอย่างที่ 2: เรียงคำสั่งที่เปิดอยู่ตามกำไร

`on_opened_orders_profit` yield `OnOpenedOrdersProfitData`; คำสั่งที่อัปเดตอยู่ใน
`opened_orders_with_profit_updated` และแต่ละรายการเปิดเผย `ticket`, `symbol`,
`order_profit`, `lots`, `type` ฯลฯ

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def sort_orders_by_profit():
    """ติดตามกำไร/ขาดทุนของคำสั่งที่เปิดอยู่และเรียงตามกำไร"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        print("กำลังติดตามคำสั่งที่เปิดอยู่ (เรียงตามกำไร)...")
        print("-" * 60)

        async for profit_data in account.on_opened_orders_profit(
            timer_period_milliseconds=1000,
            cancellation_event=cancel_event
        ):
            # ✅ รวบรวมคำสั่งที่อัปเดตทั้งหมด
            orders = list(profit_data.opened_orders_with_profit_updated)

            if not orders:
                continue

            # ✅ เรียงตามกำไร (จากมากไปน้อย - ผู้ชนะก่อน)
            orders_sorted = sorted(orders, key=lambda o: o.order_profit, reverse=True)

            print(f"\n[อัปเดต] คำสั่งที่เปิดอยู่ทั้งหมด: {len(orders_sorted)}")
            print(f"{'สัญลักษณ์':<10} {'Ticket':<10} {'กำไร':<12} {'สถานะ':<10}")
            print("-" * 60)

            # ✅ แสดงผู้ชนะ 5 อันดับแรกและผู้แพ้ 5 อันดับแรก
            for o in orders_sorted[:5]:  # ผู้ชนะ 5 อันดับแรก
                status = "✅ กำไร" if o.order_profit > 0 else "❌ ขาดทุน"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            if len(orders_sorted) > 10:
                print("   ... ละคำสั่งตรงกลาง ...")

            for o in orders_sorted[-5:]:  # ผู้แพ้ 5 อันดับแรก
                status = "✅ กำไร" if o.order_profit > 0 else "❌ ขาดทุน"
                print(f"{o.symbol:<10} {o.ticket:<10} {o.order_profit:>10.2f}  {status:<10}")

            # ✅ คำนวณสถิติ
            total_profit = sum(o.order_profit for o in orders_sorted)
            winners = sum(1 for o in orders_sorted if o.order_profit > 0)
            losers = sum(1 for o in orders_sorted if o.order_profit < 0)

            print("-" * 60)
            print(f"กำไร/ขาดทุนรวม: {total_profit:+.2f} | ผู้ชนะ: {winners} | ผู้แพ้: {losers}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(sort_orders_by_profit())
```

---

### ตัวอย่างที่ 3: กรองคำสั่ง pending ตามประเภทการดำเนินการ

คำสั่ง MT4 มี **ประเภท** การดำเนินการ (`SUB_ORDER_OPERATION_TYPE`) ไม่ใช่ *สถานะ*
คำสั่งแบบ MT5 ใช้ค่า `SUB_OP_*LIMIT` / `SUB_OP_*STOP` เพื่อคัดคำสั่ง pending
และอ่าน `updated_orders` (แต่ละรายการมี `previous` / `current`) สำหรับการเปลี่ยน SL/TP

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub_pb2

async def filter_pending_orders():
    """ติดตามเหตุการณ์การเทรดและคัดคำสั่ง pending (limit/stop)"""
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ค่า enum ของประเภทการดำเนินการแบบ pending
    OP = sub_pb2.SUB_ORDER_OPERATION_TYPE
    PENDING = {
        OP.SUB_OP_BUYLIMIT:  "ซื้อ LIMIT",
        OP.SUB_OP_SELLLIMIT: "ขาย LIMIT",
        OP.SUB_OP_BUYSTOP:   "ซื้อ STOP",
        OP.SUB_OP_SELLSTOP:  "ขาย STOP",
    }

    try:
        print("กำลังติดตามคำสั่ง pending...")
        print("-" * 70)

        async for trade_data in account.on_trade(cancellation_event=cancel_event):
            event = trade_data.event_data

            # ✅ คำสั่งใหม่ - เก็บเฉพาะรายการ pending
            for order in event.new_orders:
                label = PENDING.get(order.type)
                if label:
                    print(f"[PENDING ใหม่] {label} #{order.ticket}: "
                          f"{order.symbol} @ {order.open_price:.5f} "
                          f"lots={order.lots:.2f} SL={order.stop_loss:.5f}")

            # ✅ คำสั่งที่อัปเดต - รายงานการเปลี่ยน SL/TP
            for upd in event.updated_orders:
                cur, prev = upd.current, upd.previous
                if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                    print(f"[แก้ไข] #{cur.ticket} {cur.symbol}: "
                          f"SL {prev.stop_loss:.5f} -> {cur.stop_loss:.5f}, "
                          f"TP {prev.take_profit:.5f} -> {cur.take_profit:.5f}")

            # ✅ คำสั่งที่ถูกลบ (ถูก fill หรือยกเลิก)
            for order in event.removed_orders:
                print(f"[ลบ] #{order.ticket} {order.symbol}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(filter_pending_orders())
```

---

### ตัวอย่างที่ 4: รวมทิกหลายสัญลักษณ์พร้อมการเรียงลำดับ

```python
import asyncio
from collections import defaultdict
from datetime import datetime
from MetaRpcMT4.mt4_account import MT4Account

async def aggregate_and_sort_ticks():
    """
    รวมทิกจากหลายสัญลักษณ์และเรียงตามสเปรด
    แสดงการประมวลผลข้อมูลขั้นสูงด้วยหลายสัญลักษณ์
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    # ✅ ติดตามทิกล่าสุดของแต่ละสัญลักษณ์
    latest_ticks = {}
    tick_counts = defaultdict(int)

    symbols = ["EURUSD", "GBPUSD", "USDJPY", "AUDUSD", "USDCAD"]

    try:
        print(f"กำลังติดตาม {len(symbols)} สัญลักษณ์ เรียงตามสเปรด...")
        print("-" * 80)

        update_interval = 5  # พิมพ์ผลที่เรียงแล้วทุก 5 ทิก
        total_ticks = 0

        async for tick_data in account.on_symbol_tick(
            symbols=symbols,
            cancellation_event=cancel_event
        ):
            tick = tick_data.symbol_tick

            # ✅ อัปเดตทิกล่าสุดของสัญลักษณ์
            latest_ticks[tick.symbol] = tick
            tick_counts[tick.symbol] += 1
            total_ticks += 1

            # ✅ ทุก N ทิก แสดงสรุปที่เรียงแล้ว
            if total_ticks % update_interval == 0:
                print(f"\n[{datetime.now().strftime('%H:%M:%S')}] สรุปทิก (เรียงตามสเปรด):")
                print("-" * 80)
                print(f"{'อันดับ':<6} {'สัญลักษณ์':<10} {'Bid':<12} {'Ask':<12} {'สเปรด':<10} {'ทิก':<8}")
                print("-" * 80)

                # ✅ คำนวณสเปรดและเรียงลำดับ
                symbol_spreads = []
                for symbol, tick in latest_ticks.items():
                    spread = tick.ask - tick.bid
                    symbol_spreads.append((symbol, tick, spread))

                # เรียงตามสเปรด (จากน้อยไปมาก - แคบที่สุดก่อน)
                symbol_spreads.sort(key=lambda x: x[2])

                # ✅ แสดงผลที่เรียงแล้ว
                for rank, (symbol, tick, spread) in enumerate(symbol_spreads, 1):
                    spread_pips = spread * 10000  # สำหรับคู่เงิน 4 หลัก
                    print(f"{rank:<6} {symbol:<10} {tick.bid:<12.5f} {tick.ask:<12.5f} "
                          f"{spread_pips:<10.1f} {tick_counts[symbol]:<8}")

                print("-" * 80)
                print(f"ทิกที่ได้รับทั้งหมด: {total_ticks}")

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(aggregate_and_sort_ticks())
```

---

## สตรีมพร้อมกันหลายรายการ

### ตัวอย่าง: รันสตรีมหลายรายการพร้อมกัน

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def multiple_concurrent_streams():
    """
    รันเมธอดสตรีมหลายตัวพร้อมกัน
    แสดงการจัดการสตรีมหลายรายการอย่างถูกต้อง
    """
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    # ✅ อีเวนต์ยกเลิกเดียวสำหรับสตรีมทั้งหมด
    cancel_event = asyncio.Event()

    async def stream_ticks():
        """ติดตามข้อมูลทิก"""
        try:
            async for tick_data in account.on_symbol_tick(
                symbols=["EURUSD"],
                cancellation_event=cancel_event
            ):
                tick = tick_data.symbol_tick
                print(f"[ทิก] {tick.symbol}: {tick.bid:.5f}")
        except Exception as e:
            print(f"[ข้อผิดพลาดทิก] {e}")

    async def stream_trades():
        """ติดตามเหตุการณ์การเทรด"""
        try:
            async for trade_data in account.on_trade(cancellation_event=cancel_event):
                print(f"[เทรด] ได้รับเหตุการณ์: {trade_data.type}")
        except Exception as e:
            print(f"[ข้อผิดพลาดเทรด] {e}")

    async def stream_profits():
        """ติดตามกำไรของคำสั่งที่เปิดอยู่"""
        try:
            async for profit_data in account.on_opened_orders_profit(
                timer_period_milliseconds=2000,
                cancellation_event=cancel_event
            ):
                total_orders = len(profit_data.opened_orders_with_profit_updated)
                print(f"[กำไร] อัปเดตคำสั่ง {total_orders} รายการ")
        except Exception as e:
            print(f"[ข้อผิดพลาดกำไร] {e}")

    async def auto_stop(duration: float):
        """หยุดอัตโนมัติหลังครบระยะเวลา"""
        await asyncio.sleep(duration)
        print(f"\n[หยุด] กำลังหยุดอัตโนมัติหลัง {duration} วินาที...")
        cancel_event.set()

    try:
        print("กำลังเริ่มสตรีมพร้อมกันหลายรายการ...")
        print("-" * 60)

        # ✅ รันสตรีมทั้งหมดพร้อมกัน
        await asyncio.gather(
            stream_ticks(),
            stream_trades(),
            stream_profits(),
            auto_stop(30.0)  # หยุดทั้งหมดหลัง 30 วินาที
        )

    finally:
        # ✅ ให้แน่ใจว่าอีเวนต์ยกเลิกถูกตั้งค่าแล้ว
        cancel_event.set()

        # ✅ รอให้สตรีมทั้งหมดเก็บกวาดทรัพยากร
        await asyncio.sleep(0.5)

        # ✅ ปิดแชนเนล
        try:
            await account.channel.close()
            print("[เสร็จ] สตรีมทั้งหมดหยุดอย่างเป็นระเบียบแล้ว")
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

asyncio.run(multiple_concurrent_streams())
```

---

## บันทึกสถาปัตยกรรม

### การสตรีมของ Python ทำงานอย่างไรใน MT4Account

**🔑 ความเข้าใจที่สำคัญ:**

**เมธอดสตรีมทั้งหมด** (`on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`) ใช้ **กลไกที่ซ่อนอยู่ชุดเดียวกัน** ภายใน: `execute_stream_with_reconnect`

นี่คือเหตุผลที่:
- พฤติกรรมของลูป while ใช้กับ **การสตรีมทั้งหมด**
- กลไก `cancellation_event` จำเป็นสำหรับ **เมธอดสตรีมทั้งหมด**
- กฎการเก็บกวาดทรัพยากร **เหมือนกัน** สำหรับการสตรีมทุกรายการ

**ผู้ใช้ไม่เห็นสิ่งนี้โดยตรง** - เมื่อคุณเรียก `account.on_symbol_tick()` ภายในจะเรียก `execute_stream_with_reconnect` ซึ่งมีลูปเชื่อมต่อใหม่แบบไม่มีที่สิ้นสุด

**การไหลของข้อมูล:**

```
โค้ดผู้ใช้ (ลูป async for)
    ↓
async generator (yield ข้อมูล)
    ↓
execute_stream_with_reconnect (งาน async ในพื้นหลัง)
    ↓
gRPC ClientStream
    ↓
เครือข่าย (ไปยังเทอร์มินัล MT4)
```

**การส่งต่อการยกเลิก:**
```
โค้ดผู้ใช้ → cancellation_event → async generator → การเรียก gRPC → เครือข่าย
```

**เมื่อคุณตั้งค่า cancellation_event:**

1. ผู้ใช้เรียก `cancel_event.set()` ในโค้ดของตน
2. ลูป while ตรวจเงื่อนไขในรอบถัดไป:
   ```python
   while cancellation_event is None or not cancellation_event.is_set():
   # หลัง .set() → ทั้งสองเงื่อนไขเป็น False → ลูปหยุด
   ```
3. รอบปัจจุบันเสร็จสิ้น (async for yield ข้อมูลชุดสุดท้าย)
4. บล็อก `finally` ทำงาน → `stream.cancel()` ปิดสตรีม gRPC ✅
5. ลูปออก (ไม่สร้างสตรีมใหม่)
6. การเชื่อมต่อเครือข่ายปิด
7. ทรัพยากรถูกปล่อย ✅

**ประเด็นสำคัญ:** ลูป while ตรวจ `cancellation_event.is_set()` **ในทุกรอบ** การเรียก `.set()` ทำให้ลูปออกหลังจากสตรีมปัจจุบันเสร็จสิ้น

### กลไกเก็บกวาดทรัพยากรของ MT4Account

⚠️ **สำคัญ:** กลไกนี้เป็น **ส่วนภายในของเมธอดสตรีมทั้งหมด** เมื่อคุณเรียกเมธอดสตรีมใดก็ตาม (`on_symbol_tick`, `on_trade` ฯลฯ) คุณกำลังใช้ `execute_stream_with_reconnect` อยู่เบื้องหลัง

เมธอด `execute_stream_with_reconnect` มีตรรกะเชื่อมต่อใหม่ในตัว พร้อมการเก็บกวาดสตรีมอัตโนมัติ:

```python
# ใน MT4Account (โครงสร้างจริง)
async def execute_stream_with_reconnect(..., cancellation_event):
    # ⚠️ สำคัญมาก: ลูปเชื่อมต่อใหม่แบบไม่มีที่สิ้นสุด
    while cancellation_event is None or not cancellation_event.is_set():
        reconnect_required = False
        stream = None

        try:
            stream = stream_invoker(request, headers)
            async for response in stream:
                # yield ข้อมูลให้ผู้ใช้
                yield data

        except grpc.aio.AioRpcError as ex:
            if ex.code() == grpc.StatusCode.UNAVAILABLE:
                reconnect_required = True  # ข้อผิดพลาดเครือข่าย → ลองเชื่อมต่อใหม่
            else:
                raise

        finally:
            if stream:
                stream.cancel()  # ✅ ปิดสตรีม gRPC ปัจจุบันเสมอ

        # ตรรกะการเชื่อมต่อใหม่
        if reconnect_required:
            await asyncio.sleep(0.5)
            await self.reconnect()
            # ⚠️ ลูปดำเนินต่อ → สร้างสตรีมใหม่
        else:
            break  # ออกได้เฉพาะที่นี่
```

**ความหมายของสิ่งนี้:**

✅ **สิ่งที่ทำได้:**
- ปิดสตรีม gRPC ปัจจุบันโดยอัตโนมัติ (ในบล็อก `finally`)
- จัดการข้อผิดพลาดเครือข่ายด้วยการเชื่อมต่อใหม่อัตโนมัติ
- เก็บกวาดทรัพยากรของแต่ละสตรีม

⚠️ **สิ่งที่ทำไม่ได้:**
- **หยุดลูปเชื่อมต่อใหม่** โดยไม่มี `cancellation_event`
- **ป้องกันไม่ให้สร้างสตรีมใหม่**

**ความเข้าใจที่สำคัญ:**

```python
# ❌ โดยไม่มี cancellation_event:
async for tick in account.on_symbol_tick(["EURUSD"]):  # ไม่มี cancellation_event!
    if count >= 10:
        break  # ผู้ใช้ break → สตรีมปัจจุบันปิด ✅
                # แต่ลูป while ยังทำงานต่อ → สร้างสตรีมใหม่ ❌
                # → รั่ว: สตรีมที่ไม่มีเจ้าของยังทำงานต่อ

# ✅ เมื่อมี cancellation_event:
cancel_event = asyncio.Event()
async for tick in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel_event):
    if count >= 10:
        cancel_event.set()  # หยุดลูป while ✅
        break               # สตรีมปัจจุบันปิด ✅
                            # → สะอาด: ไม่สร้างสตรีมใหม่
```

**สรุป:**
- ✅ `stream.cancel()` เก็บกวาดสตรีม**ปัจจุบัน**
- ❌ **มีเพียง** `cancellation_event.set()` ที่หยุด**ลูป while ของการเชื่อมต่อใหม่**
- 🔑 **วิธีทำงาน**: `while cancellation_event is None or not cancellation_event.is_set()` ตรวจในทุกรอบ
- 🔴 **ไม่มี cancellation_event** → เงื่อนไข while เป็น True เสมอ → ลูปทำงานไม่มีที่สิ้นสุด → **รั่ว**
- 🔴 **มี cancellation_event แต่ไม่เรียก .set()** → เงื่อนไข while ยังเป็น True → ลูปทำงานไม่มีที่สิ้นสุด → **รั่ว**
- ✅ **มี cancellation_event.set()** → เงื่อนไข while กลายเป็น False → ลูปหยุด → **สะอาด**
- ✅ **คุณต้องปิดแชนเนล** เพื่อปล่อยการเชื่อมต่อ gRPC

---

## คำแนะนำ

### ✅ ควรทำ:

1. **ใช้ `cancellation_event` เสมอ** กับเมธอดสตรีม
2. **เรียก `cancel_event.set()` เสมอ** ก่อนออก
3. **ใช้บล็อก `try/finally` เสมอ** สำหรับการเก็บกวาดทรัพยากร
4. **รอ 0.5-1.0 วินาทีเสมอ** หลังตั้งค่า cancellation_event
5. **ปิดแชนเนลเสมอ** ในบล็อก finally: `await account.channel.close()`
6. **ใช้ `asyncio.wait_for()`** สำหรับการหมดเวลาอัตโนมัติ
7. **ใช้ `asyncio.gather()`** เพื่อรันสตรีมหลายรายการพร้อมกัน

### ❌ ไม่ควรทำ:

1. **ห้ามเริ่มสตรีมโดยไม่มี cancellation_event**
2. **ห้าม break จากลูปโดยไม่ตั้งค่า cancellation_event**
3. **ห้ามลืมบล็อก finally** ที่มีโค้ดเก็บกวาดทรัพยากร
4. **ห้ามข้ามช่วงรอ** หลังการยกเลิก
5. **ห้ามทิ้งแชนเนลให้เปิดอยู่** หลังการสตรีม
6. **ห้ามเพิกเฉยต่อข้อยกเว้น** จากสตรีม

---

## การแก้ปัญหาและการรั่วของงาน async

### การตรวจหางานที่รั่ว

```python
import asyncio

async def check_task_leaks():
    # ก่อนการสตรีม
    before = len(asyncio.all_tasks())
    print(f"งานก่อนเริ่ม: {before}")

    # โค้ดสตรีมของคุณอยู่ที่นี่...
    account = MT4Account(user=12345, password="password", grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="YourBroker-Demo", base_chart_symbol="EURUSD")

    cancel_event = asyncio.Event()

    try:
        count = 0
        async for tick_data in account.on_symbol_tick(
            symbols=["EURUSD"],
            cancellation_event=cancel_event
        ):
            count += 1
            if count >= 5:
                break

    finally:
        cancel_event.set()
        await asyncio.sleep(0.5)
        try:
            await account.channel.close()
        except Exception as e:
            print(f"⚠️  คำเตือนการตัดการเชื่อมต่อ: {e}")

    # หลังการสตรีม (รอสักครู่ให้เก็บกวาดทรัพยากร)
    await asyncio.sleep(1.0)
    after = len(asyncio.all_tasks())
    print(f"งานหลังจบ: {after}")
    print(f"งานที่รั่ว: {after - before}")
    # ควรเป็น 0-1 หากเก็บกวาดอย่างถูกต้อง

asyncio.run(check_task_leaks())
```

### การดีบักงานที่ค้างอยู่

```python
import asyncio

async def debug_pending_tasks():
    # ดึงงานทั้งหมด
    tasks = asyncio.all_tasks()

    print(f"งานที่ค้างอยู่ทั้งหมด: {len(tasks)}")
    print("-" * 60)

    for i, task in enumerate(tasks, 1):
        print(f"งาน {i}: {task.get_name()}")
        print(f"  Coro: {task.get_coro()}")
        print(f"  เสร็จแล้ว: {task.done()}")
        if not task.done():
            print(f"  ⚠️  ยังทำงานอยู่!")
        print()
```

### รูปแบบการรั่วที่พบบ่อย

1. **ไม่ใช้ cancellation_event:**
   ```python
   # ❌ รั่ว: สตรีมไม่เคยหยุด
   async for data in account.on_symbol_tick(symbols=["EURUSD"]):
       # ลืมพารามิเตอร์ cancellation_event
       pass
   ```

2. **ไม่ตั้งค่า cancellation_event:**
   ```python
   # ❌ รั่ว: สตรีมยังทำงานต่อหลัง break
   cancel_event = asyncio.Event()
   async for data in account.on_symbol_tick(symbols=["EURUSD"], cancellation_event=cancel_event):
       if condition:
           break  # ลืม cancel_event.set()
   ```

3. **ไม่ปิดแชนเนล:**
   ```python
   # ❌ รั่ว: การเชื่อมต่อยังเปิดอยู่
   cancel_event.set()
   await asyncio.sleep(0.5)
   # ลืม await account.channel.close()
   ```

---

## ดูเพิ่มเติม

* **[ภาพรวมเมธอดสตรีม](../MT4Account/MT4Account.Master.Overview.md)** - เอกสารเมธอดสตรีมฉบับสมบูรณ์
* **[on_symbol_tick](../MT4Account/MT4Account.Master.Overview.md)** - อ้างอิงการสตรีมทิก
* **[on_trade](../MT4Account/MT4Account.Master.Overview.md)** - อ้างอิงเหตุการณ์การเทรด
* **[เอกสาร Python asyncio](https://docs.python.org/3/library/asyncio.html)** - คู่มือ asyncio อย่างเป็นทางการ
* **[gRPC Python](https://grpc.io/docs/languages/python/)** - คู่มือ gRPC Python อย่างเป็นทางการ

---

**จำไว้:** สตรีมเป็นเครื่องมือที่ทรงพลังสำหรับข้อมูลตลาดแบบเรียลไทม์ แต่ต้องมีการจัดการวงจรชีวิตอย่างถูกต้อง ใช้ cancellation_event ให้คล่อง เก็บกวาดทรัพยากรในบล็อก finally เสมอ แล้วโค้ดสตรีมของคุณจะทนทานและไม่รั่ว ขอให้สตรีมอย่างราบรื่น! 🚀
