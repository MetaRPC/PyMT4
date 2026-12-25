# อภิธานศัพท์ PyMT4

> คำศัพท์และแนวคิดเฉพาะของโปรเจกต์ อภิธานศัพท์นี้ครอบคลุมสถาปัตยกรรม ส่วนประกอบ และคำศัพท์ระบบเทรดอัตโนมัติของ PyMT4 ที่ใช้ทั่วทั้ง codebase

---

## 🏗️ คำศัพท์ด้านสถาปัตยกรรม

### สถาปัตยกรรมสามชั้น

รูปแบบการออกแบบหลักของ PyMT4 ที่มีสามระดับของ abstraction:

- **ชั้นที่ 1 (MT4Account):** การสื่อสาร gRPC ระดับล่างกับเทอร์มินัล MT4
- **ชั้นที่ 2 (MT4Service):** ชั้นหุ้มแบบมีชนิดข้อมูลบน MT4Account พร้อมตัวช่วยเทรดที่ใช้งานสะดวก
- **ชั้นที่ 3 (MT4Sugar):** API ระดับสูงแบบบรรทัดเดียว พร้อมรูปแบบที่พร้อมใช้

---

### MT4Account

**🔹 ชั้นที่ 1 - API ระดับล่าง**

ชั้นฐานที่ให้เข้าถึงเทอร์มินัล MT4 โดยตรงผ่านโปรโตคอล gRPC

**ลักษณะสำคัญ:**

- เรียก gRPC ดิบไปยังเทอร์มินัล MT4
- มีความทนทานของการเชื่อมต่อในตัว พร้อมเชื่อมต่อใหม่อัตโนมัติ (`execute_with_reconnect`)
- ทำงานกับออบเจ็กต์ Request/Response ของ protobuf
- ควบคุมได้เต็มที่ แต่ซับซ้อนก็สูงสุด
- **เมธอด API หลัก 18 รายการ** (บัญชี คำสั่ง ประวัติ สัญลักษณ์/ราคา สตรีมมิ่ง) รวมถึงตัวช่วยการเชื่อมต่อและสตรีม
- ส่งกลับออบเจ็กต์ Data ของ protobuf
- จัดการเซสชันผ่าน GUID ของเซสชันเทอร์มินัล (`terminalInstanceGuid`)

**เมื่อใดควรใช้:** ผู้ใช้ขั้นสูงที่ต้องการควบคุมอย่างละเอียด การเชื่อมต่อแบบกำหนดเอง และการสร้างตัวห่อของตนเอง

**ตำแหน่ง:** `package/MetaRpcMT4/mt4_account.py` (~1200 บรรทัด)

**เอกสาร:** [เอกสารอ้างอิง API ของ MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 ชั้นที่ 2 - ชั้นหุ้มแบบมีชนิดข้อมูล**

ชั้นกลางที่ให้ลายเซ็นเมธอดที่เรียบง่าย โดยไม่ต้องเขียนโค้ดสำเร็จรูปของ proto

**ลักษณะสำคัญ:**

- ห่อหุ้ม **การทำงานทั้ง 18 รายการของ MT4Account** แบบหนึ่งต่อหนึ่ง (ชื่อเดียวกัน: `account_summary`, `opened_orders`, `orders_history`, `order_send`, `quote`, …)
- เพิ่ม **ตัวช่วยเทรด** ที่ใช้งานสะดวก: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`, `close`, `close_by`, `close_partial`, `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` สำหรับค่าเริ่มต้นของคำสั่งที่ใช้ร่วมกัน
- เปิดชั้นระดับสูงผ่านคุณสมบัติ `service.sugar`
- จุดประสงค์หลัก: ชั้น middleware ทางสถาปัตยกรรมที่ MT4Sugar สร้างอยู่บนนั้น

**เมื่อใดควรใช้:** สร้างกลยุทธ์แบบกำหนดเองที่ต้องการการควบคุมมากกว่า Sugar แต่ต้องการโค้ดสำเร็จรูปน้อยกว่า MT4Account

**ตำแหน่ง:** `app/MT4Service.py` (~985 บรรทัด)

**เอกสาร:** [ภาพรวม MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 ชั้นที่ 3 - API ที่ใช้งานสะดวก**

API ระดับสูงสำหรับการเทรดที่ใช้บ่อย

**ลักษณะสำคัญ:**

- รองรับ async context manager (`async with MT4Sugar(service) as sugar`)
- ตัวช่วยที่เน้น pip เป็นหลัก (`sl_pips` / `tp_pips`, `pips_to_price`, `price_to_pips`)
- จุดเข้าคำสั่งแบบรวม (`place_order`) พร้อมค่าเริ่มต้นที่เหมาะสม (`set_defaults` / `with_defaults`)
- การทำงานแบบบรรทัดเดียวและตัวเฝ้าดูพื้นหลัง
- มี type hint ทุกที่
- **เมธอดระดับสูงประมาณ 60 รายการ**
- **จุดเริ่มต้นที่ดีที่สุด** สำหรับกรณีใช้งานส่วนใหญ่

**คุณสมบัติสำคัญ:**

- `buy_market(symbol, lots=...)` - เปิดคำสั่งตลาดได้ในบรรทัดเดียว
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - คำนวณขนาดล็อตตามความเสี่ยงโดยอัตโนมัติ
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - เปิดพร้อม SL/TP เป็น pip
- `set_trailing_stop(ticket, distance_pips=...)` - trailing แบบฝั่งเซิร์ฟเวอร์
- `close_all(symbol=...)` - ปิดเป็นชุด / ออกฉุกเฉิน

**เมื่อใดควรใช้:** พัฒนาอย่างรวดเร็ว ทำต้นแบบ กลยุทธ์แบบง่าย และสคริปต์สั้น ๆ

**ตำแหน่ง:** `app/MT4Sugar.py` (~2230 บรรทัด)

**เอกสาร:** [เอกสารอ้างอิง MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 แนวคิดเฉพาะของ Python

### รูปแบบ Async/Await
โมเดลการเขียนโปรแกรมแบบอะซิงโครนัสที่มีในตัวของ Python

**เมธอดทั้งหมดใน PyMT4 เป็น async:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # สร้างและเชื่อมต่อ
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # ต้องใช้ 'await' กับการทำงานแบบ async ทั้งหมด
    summary = await account.account_summary()
    print(f"ยอดเงิน: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# รันฟังก์ชัน async
asyncio.run(main())
```

**ทำไมต้องใช้ async?**

- I/O แบบไม่บล็อกสำหรับการเรียก gRPC
- ประสิทธิภาพดีกว่าเมื่อมีการทำงานหลายรายการ
- จัดการข้อมูลสตรีมได้อย่างมีประสิทธิภาพ
- รูปแบบมาตรฐานของ Python สำหรับการทำงานผ่านเครือข่าย

**เอกสาร:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclass
ภาชนะข้อมูลแบบมีโครงสร้างของ Python

**ชั้น Strategy ใช้ preset แบบ `@dataclass`** เพื่อการตั้งค่าที่สะอาดและมีชนิดข้อมูล:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> ข้อมูลบัญชี (`account_summary`) ส่งกลับมาเป็น **ออบเจ็กต์ protobuf** ไม่ใช่ dataclass
> เข้าถึงฟิลด์ที่มีชนิดข้อมูลได้โดยตรง:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**ประโยชน์ของ dataclass:**

- Type hint สำหรับการเติมข้อความอัตโนมัติใน IDE
- เข้าถึงแอตทริบิวต์ได้สะอาด (ไม่ต้องใช้คีย์ของ dict)
- มี `__repr__` และ `__eq__` ให้อัตโนมัติ

---

### Async Generator
วิธีของ Python ในการสตรีมข้อมูลแบบอะซิงโครนัส

**เมธอดสตรีมมิ่งระดับล่างส่งกลับ async generator:**
```python
# การสตรีมส่งกลับ async generator
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # ออกจากลูปได้ทุกเมื่อ
    if some_condition:
        break

# ทำความสะอาดอัตโนมัติเมื่อออกจากลูป
```

**กฎสำคัญ:**

- ใช้ `async for` เพื่อรับข้อมูล
- Generator หยุดเองเมื่อคุณ break
- ไม่ต้องทำความสะอาดด้วยมือ

**ตัวอย่างพร้อม timeout:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("หมดเวลาการประมวลผล")
```

---

### การอ่านสถานะบัญชี
MT4Sugar **ไม่ได้** เปิดยอดเงิน/อิควิตี้เป็นคุณสมบัติ สถานะบัญชีมาจาก
`account_summary()` (ผ่าน Service หรือ Account) ซึ่งส่งกลับออบเจ็กต์ protobuf:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

สำหรับราคาแบบสด ให้ใช้ตัวช่วยราคาของ Sugar:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # สเปรดเป็น pip
```

---

### Context Manager
รูปแบบของ Python สำหรับทำความสะอาดทรัพยากรโดยอัตโนมัติ

**MT4Sugar รองรับ `async with`:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# ใช้ sugar กับ context manager
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# ยังแนะนำให้ปิด channel ด้วยมือ
await account.channel.close()
```

**ทำไมต้องใช้ context manager?**

- โครงสร้างโค้ดสะอาดขึ้น
- รูปแบบมาตรฐานของ Python
- ใช้ทรัพยากรภายในขอบเขตที่กำหนด

**สำคัญ: การปิด channel ด้วยมือ**

`account.channel` คือการเชื่อมต่อ gRPC ไปยังเทอร์มินัล MT4 เรียก `await account.channel.close()` เพื่อ:

- ปิดการเชื่อมต่อ gRPC ที่คงอยู่
- ปล่อยทรัพยากรเครือข่าย
- ป้องกันการรั่วของการเชื่อมต่อ

**รูปแบบที่แนะนำพร้อมการทำความสะอาดที่ถูกต้อง:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # ทำงานที่นี่
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # ทำความสะอาดเสมอ
```

---

## 📦 แนวคิดทางเทคนิค

### การปรับค่าให้เป็นมาตรฐาน
การปรับพารามิเตอร์การเทรดให้ตรงตามข้อกำหนดของโบรกเกอร์

**สิ่งที่ถูกปรับค่า:**

- **ปริมาณ (ล็อต):** ปัดตามขั้นปริมาณของโบรกเกอร์ (เช่น 0.01)
- **ราคา:** ปัดตามจำนวนหลัก/ขนาด tick ของสัญลักษณ์ (เช่น ทศนิยม 5 ตำแหน่งสำหรับ EURUSD)

**ใน PyMT4:** MT4Sugar มีตัวช่วยที่ชัดเจน จึงไม่ต้องเดาเอง:

```python
# ปัดขนาดล็อตตามขั้นปริมาณของโบรกเกอร์
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# ปัดราคาตามจำนวนหลักของสัญลักษณ์
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# ขนาด point / pip ของสัญลักษณ์
point = await sugar.point("EURUSD")       # เช่น 0.00001 (โบรกเกอร์ 5 หลัก)
pip   = await sugar.pip_size("EURUSD")    # เช่น 0.0001
```

> `buy_market` / `buy_limit` / … ปรับล็อตและราคาภายในให้อยู่แล้ว จึงต้องปรับค่าด้วยมือ
> เฉพาะเมื่อคำนวณเอง

---

### การคำนวณล็อตตามความเสี่ยง
คำนวณขนาดโพซิชันตามความเสี่ยงของบัญชี แทนการใช้ขนาดล็อตคงที่

**เมธอด (MT4Sugar):**

```python
# ขนาดล็อตสำหรับความเสี่ยงเป็น % และระยะ SL เป็น pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# เปิดโดยใช้ล็อตที่คำนวณตามความเสี่ยง
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# ความเสี่ยงเป็นเงินสำหรับล็อต + ระยะ SL ที่กำหนด
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**กรณีใช้งาน:** บริหารความเสี่ยงให้สม่ำเสมอในทุกการเทรด

---

### Point กับ Pip
**Point:** การเคลื่อนไหวของราคาที่เล็กที่สุดของสัญลักษณ์ (1 tick)

**Pip:** หน่วยดั้งเดิมของฟอเร็กซ์ (0.0001 สำหรับคู่เงินส่วนใหญ่)

**ความสัมพันธ์:**

- **โบรกเกอร์ 5 หลัก:** 1 pip = 10 points (EURUSD: 1.10000 → 1.10010 = 1 pip)
- **โบรกเกอร์ 3 หลัก:** 1 pip = 10 points (USDJPY: 110.000 → 110.010 = 1 pip)

**ใน PyMT4:** MT4Sugar **เน้น pip เป็นหลัก** — แปลงด้วยตัวช่วยแทนการคำนวณด้วยมือ:

```python
# ขนาด pip / ขนาด point
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# แปลง pip <-> ส่วนต่างราคาแบบสัมบูรณ์
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### การเปิดคำสั่งแบบอิง Pip
เปิดคำสั่งโดยระบุ SL/TP เป็น pip (คุ้นเคยสำหรับเทรดเดอร์ฟอเร็กซ์)

**เมธอด (MT4Sugar):**

```python
# คำสั่งตลาดพร้อม SL/TP เป็น pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# คำสั่ง pending: ราคาแบบสัมบูรณ์ + SL/TP เป็น pip
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> คุณยังส่ง `sl_price=` / `tp_price=` แบบสัมบูรณ์แทนตัวแปรแบบ pip ได้

---

### Trailing Stop
Stop Loss แบบไดนามิกที่ไล่ตามราคาในทิศทางที่ได้กำไร

**ใน PyMT4:** MT4Sugar รัน worker trailing พื้นหลังให้คุณ:

```python
# เริ่ม trailing: คง SL ห่างราคาประมาณ 20 pip อัปเดตทีละ 5 pip
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# หยุด trailing ของ ticket นั้น
await sugar.unset_trailing_stop(ticket)
```

**กรณีใช้งาน:** ล็อกกำไรในตลาดที่มีแนวโน้ม

---

### จุดคุ้มทุน
การย้าย Stop Loss ไปที่ (หรือเลย) ราคาเข้า เพื่อตัดความเสี่ยง

**เมธอด (MT4Sugar):**
```python
# คำนวณราคาจุดคุ้มทุนจากราคาเข้า (ตัวช่วยแบบ sync — ไม่ต้อง await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# ย้าย SL ไปจุดคุ้มทุนอัตโนมัติเมื่อคำสั่งมีกำไรไกลพอ
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# หรือย้าย SL ไปราคาแบบสัมบูรณ์ด้วยมือ
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### การเฮดจ์
การเปิดคำสั่งฝั่งตรงข้ามเพื่อล็อกระดับกำไร/ขาดทุนปัจจุบัน

**การนำไปใช้:**
```python
# คำสั่งหลัก
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... ราคาเคลื่อนสวนทางคุณ ...

# เฮดจ์
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**คำเตือน:** โบรกเกอร์/กฎระเบียบบางรายไม่อนุญาตการเฮดจ์ โบรกเกอร์ในสหรัฐฯ โดยทั่วไปไม่รองรับ

---

### คำสั่ง Pending
คำสั่งที่ทำงานอัตโนมัติเมื่อราคาถึงระดับที่กำหนด

**ประเภท:**

- **BUY LIMIT:** ซื้อที่ราคา **ต่ำกว่า** ราคาปัจจุบัน (คาดว่าราคาจะย่อ แล้วขึ้น)
- **SELL LIMIT:** ขายที่ราคา **สูงกว่า** ราคาปัจจุบัน (คาดว่าราคาจะขึ้น แล้วลง)
- **BUY STOP:** ซื้อที่ราคา **สูงกว่า** ราคาปัจจุบัน (เบรกเอาต์ขาขึ้น)
- **SELL STOP:** ขายที่ราคา **ต่ำกว่า** ราคาปัจจุบัน (เบรกเอาต์ขาลง)

**เมธอด (MT4Sugar):**
```python
# Buy limit โดยไม่มี SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# Buy limit พร้อม SL/TP เป็น pip
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# Sell stop พร้อม SL/TP แบบสัมบูรณ์
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# ยกเลิกคำสั่ง pending (กรองตามสัญลักษณ์/magic ได้)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 คำศัพท์ gRPC และโปรโตคอล

### gRPC
เฟรมเวิร์ก RPC (Remote Procedure Call) ประสิทธิภาพสูงที่ใช้ HTTP/2

**ใน PyMT4:**

- ชั้น MT4Account ส่งคำขอ gRPC ไปยังเกตเวย์ MetaRPC
- รูปแบบ Request/Response สำหรับทุกการทำงาน
- Async/await สำหรับการเรียกแบบไม่บล็อก

**การตั้งค่าการเชื่อมต่อ:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**เอกสาร:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - รูปแบบซีเรียลไลซ์ข้อมูลที่เป็นกลางต่อภาษาของ Google

**ใน PyMT4:**

- เมธอด MT4Account ทั้งหมดใช้ข้อความ Request/Response ของ protobuf
- สร้างลงในโมดูล `MetaRpcMT4.mt4_term_api_*_pb2`
- ซีเรียลไลซ์แบบไบนารีที่มีประสิทธิภาพ โครงสร้างข้อความที่ปลอดภัยต่อชนิดข้อมูล

**ตัวอย่าง:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ค่า ENUM อยู่บนโมดูล pb2 ที่ถูกสร้างขึ้น
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account ส่งกลับออบเจ็กต์ Data ของ protobuf ส่วน MT4Service และ MT4Sugar แกะส่วน
> ที่คุณมักต้องใช้ออกมาเป็นชนิดข้อมูล Python ธรรมดา (float, int, dict, ticket แบบ int)

---

### รหัสผลลัพธ์และข้อผิดพลาด
วิธีที่ความล้มเหลวของการเทรดปรากฏใน PyMT4

- **MT4Account** ยก `ApiExceptionMT4` เมื่อเซิร์ฟเวอร์ส่งข้อผิดพลาดกลับมา และ
  `ConnectExceptionMT4` หากคุณเรียกเมธอดก่อนเชื่อมต่อ
- **MT4Sugar** ยกคลาสย่อยของ `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`) พร้อมรายละเอียดแบบมีโครงสร้าง
- ตัวช่วยคำสั่งส่งกลับ **หมายเลข ticket** (`int`) เมื่อสำเร็จ

**ตัวอย่าง:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"เทรดสำเร็จ! Ticket: {ticket}")
except OrderRejected as e:
    print(f"คำสั่งถูกปฏิเสธ: {e}")
except ApiExceptionMT4 as e:
    print(f"ข้อผิดพลาดจากเซิร์ฟเวอร์: {e}")
```

**เอกสาร:** [เอกสารอ้างอิงรหัสผลลัพธ์](RETURN_CODES_REFERENCE.md)

---

### 📡 รูปแบบสตรีมมิ่ง
สตรีมข้อมูลแบบเรียลไทม์

**ระดับล่าง (async generator บน MT4Account):**
```python
# สตรีมข้อมูล tick
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # ทำความสะอาดอัตโนมัติ

# สตรีมเหตุการณ์การเทรด
async for ev in account.on_trade():
    print(f"ประเภท: {ev.type}")

# สตรีมการอัปเดต P&L ของคำสั่งที่เปิดอยู่
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**ระดับสูง (ตัวเฝ้าดูแบบ callback บน MT4Sugar):**
```python
# ลงทะเบียน callback; ส่งกลับ watch id
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... ภายหลัง ...
await sugar.unwatch(watch_id)
```

**พร้อม timeout (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # สูงสุด 60 วินาที
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**เอกสาร:** [การจัดการสตรีม gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ คำศัพท์การเทรด

### คำศัพท์การเทรดพื้นฐาน

แนวคิดการเทรดหลักที่เทรดเดอร์ทุกคนต้องเข้าใจก่อนทำงานกับ MT4

| คำศัพท์ | คำอธิบาย | ตัวอย่าง / รายละเอียด |
|------|-------------|-------------------|
| **Bid** | ราคาที่โบรกเกอร์ **ซื้อ** จากคุณ (คุณ **ขาย** ที่ Bid) | EURUSD Bid: 1.10000 |
| **Ask** | ราคาที่โบรกเกอร์ **ขาย** ให้คุณ (คุณ **ซื้อ** ที่ Ask) | EURUSD Ask: 1.10002 |
| **สเปรด** | ส่วนต่างระหว่าง Ask กับ Bid (ค่าคอมมิชชันของโบรกเกอร์) | Ask 1.10002 − Bid 1.10000 = สเปรด 2 pip |
| **Long / Buy** | การเปิดคำสั่ง BUY (ได้กำไรเมื่อราคาขึ้น) | ซื้อ EURUSD ที่ 1.10000 ปิดที่ 1.10050 = +50 pip |
| **Short / Sell** | การเปิดคำสั่ง SELL (ได้กำไรเมื่อราคาลง) | ขาย EURUSD ที่ 1.10000 ปิดที่ 1.09950 = +50 pip |
| **คำสั่ง** | การเทรดบนบัญชี — ตลาดหรือ pending (MT4 มีรายการคำสั่งชุดเดียว) | BUY 0.1 ล็อต EURUSD ที่ 1.10000 |
| **คำสั่งตลาด** | คำสั่งที่ทำงานทันทีที่ราคาปัจจุบัน | BUY EURUSD ที่ราคา Ask ปัจจุบัน |
| **คำสั่ง Pending** | คำสั่งที่ทริกเกอร์อัตโนมัติเมื่อราคาถึงระดับที่กำหนด | BUY LIMIT ที่ 1.09950 |
| **ล็อต / ปริมาณ** | ขนาดโพซิชัน (1 ล็อต = 100,000 หน่วยของสกุลเงินฐาน) | 0.01 ล็อต = 1,000 หน่วย (ไมโครล็อต) |
| **Stop Loss (SL)** | ระดับราคาสำหรับออกอัตโนมัติเพื่อจำกัดขาดทุน | SL ที่ 1.09950 จำกัดขาดทุนไว้ที่ 50 pip |
| **Take Profit (TP)** | ระดับราคาสำหรับออกอัตโนมัติเพื่อรับกำไร | TP ที่ 1.10050 ล็อกกำไร 50 pip |
| **Pip** | หน่วยมาตรฐานของการเคลื่อนไหวราคา (0.0001 สำหรับฟอเร็กซ์ส่วนใหญ่) | EURUSD: 1.10000 → 1.10010 = 1 pip |
| **Point** | การเคลื่อนไหวของราคาที่เล็กที่สุด (1 tick) | สำหรับโบรกเกอร์ 5 หลัก: 1 pip = 10 points |
| **เลเวอเรจ** | เงินทุนที่ยืมจากโบรกเกอร์ (เช่น 1:100) | ด้วย 1:100 ควบคุม $100,000 ได้ด้วยมาร์จิ้น $1,000 |
| **มาร์จิ้น** | เงินที่ถูกล็อกเป็นหลักประกันสำหรับคำสั่งที่เปิดอยู่ | 1 ล็อต EURUSD ที่ 1:100 ≈ มาร์จิ้น $1,000 |
| **Free Margin** | เงินทุนที่พร้อมใช้สำหรับเปิดคำสั่งใหม่ | Equity − Margin |
| **ยอดเงิน** | เงินในบัญชีโดยไม่นับคำสั่งที่เปิดอยู่ | เงินฝากเริ่มต้น + P/L ของการเทรดที่ปิดแล้ว |
| **อิควิตี้** | มูลค่าบัญชีปัจจุบัน (ยอดเงิน ± P/L ลอยตัว) | ยอดเงิน $10,000 + ลอยตัว $500 = อิควิตี้ $10,500 |
| **P/L ลอยตัว** | กำไร/ขาดทุนที่ยังไม่รับรู้ของคำสั่งที่เปิดอยู่ | คำสั่งอยู่ที่ +$50 ในขณะนี้ (ยังไม่ได้ปิด) |
| **ระดับมาร์จิ้น** | อัตราส่วนของอิควิตี้ต่อมาร์จิ้น (%) | อิควิตี้ $10,500 / มาร์จิ้น $1,000 = 1050% |
| **Margin Call** | คำเตือนเมื่อระดับมาร์จิ้นลดลงต่ำกว่าเกณฑ์ | โบรกเกอร์เตือนที่ระดับมาร์จิ้น 100% |
| **Stop Out** | การปิดบังคับเมื่อระดับมาร์จิ้นต่ำถึงขั้นวิกฤต | โบรกเกอร์ปิดคำสั่งที่ระดับมาร์จิ้นประมาณ 50% |
| **ดรอว์ดาวน์** | การลดลงจากยอดเงิน/อิควิตี้สูงสุด | จุดสูงสุด $11,000 → $10,000 = ดรอว์ดาวน์ $1,000 |
| **สลิปเพจ** | ส่วนต่างระหว่างราคาที่คาดไว้กับราคาที่จับคู่ได้ | ขอที่ 1.10000 จับคู่ได้ที่ 1.10003 = สลิปเพจ 3 pts |

**สำคัญสำหรับการใช้ API:**

```python
# ราคา
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# สถานะบัญชี
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# คำสั่งที่เปิดอยู่
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# ปิดคำสั่ง
await sugar.close(buy_ticket)

# แก้ไข SL/TP (ราคาแบบสัมบูรณ์)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### จำนวนความเสี่ยง
จำนวนเงินในบัญชีที่คุณยอมเสี่ยงหาก Stop Loss ถูกชน

**ใช้ใน:**

```python
# ขนาดล็อตสำหรับความเสี่ยง 2% พร้อม SL 50 pip
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# เปิดด้วยล็อตที่คำนวณตามความเสี่ยง
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### การเทรดแบบกริด
กลยุทธ์ที่วางคำสั่ง pending หลายรายการเป็นช่วงเท่า ๆ กันรอบราคาปัจจุบัน

**วิธีทำงาน:**

1. วางคำสั่ง Buy Limit ต่ำกว่าราคาปัจจุบัน (เช่น ทุก 20 pip)
2. วางคำสั่ง Sell Limit สูงกว่าราคาปัจจุบัน (เช่น ทุก 20 pip)
3. เมื่อราคาแกว่ง คำสั่งจะทริกเกอร์และปิดที่ TP
4. ทำงานได้ดีที่สุดในตลาดที่เคลื่อนไหวในกรอบ

**การนำไปใช้:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit ต่ำกว่า Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit สูงกว่า Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> โปรเจกต์มี orchestrator `grid_dca` ที่พร้อมใช้ — ดูเอกสาร Strategies

**คำเตือน:** ความผันผวนสูงอาจทริกเกอร์คำสั่งจำนวนมาก ทำให้ความเสี่ยงเปิดเพิ่มขึ้น

---

### สแคลปิ้ง
กลยุทธ์เร็วที่เก็บกำไรน้อย (5–25 pip) และใช้สต็อปแคบ (10–20 pip)

**การนำไปใช้:**
```python
# สแคลป์ด้วย SL 10 pip, TP 15 pip
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### การเทรดข่าว (OCO Straddle)
การวางคำสั่ง stop ทั้งสองฝั่งของราคาก่อนเหตุการณ์ข่าวสำคัญ

**การนำไปใช้:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # 30 pip

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... หลังจากฝั่งหนึ่งทริกเกอร์ ให้ลบคำสั่ง pending ที่เหลือ ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> โปรเจกต์มี orchestrator `oco_straddle` ที่พร้อมใช้ — ดูเอกสาร Strategies

**คำเตือน:** สลิปเพจช่วงข่าวอาจทริกเกอร์ทั้งสองคำสั่ง

---

### ข้อจำกัดปริมาณ
ข้อจำกัดของโบรกเกอร์ต่อขนาดคำสั่ง (ต่ำสุด / สูงสุด / ขั้น)

**ใน PyMT4:** `normalize_lot` ปรับค่าใด ๆ ให้อยู่ในช่วงและขั้นที่โบรกเกอร์อนุญาต:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (ขั้น 0.01)
```

ค่าต่ำสุด/สูงสุด/ขั้นแบบดิบมาจาก `symbol_params_many` ที่ระดับ MT4Account หากคุณ
ต้องการใช้อย่างชัดเจน

---

## 🔑 คำศัพท์การตั้งค่า

### ไฟล์การตั้งค่า
ตัวอย่างอ่านการตั้งค่าการเชื่อมต่อจาก `examples/0_common/settings.json`:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` โหลดไฟล์นี้ และยังเคารพตัวแปรสภาพแวดล้อมสองตัว
ที่ทับค่าในไฟล์เมื่อถูกตั้งค่า:

```bash
MRPC_API_KEY=mrpc_live_...        # ทับค่า api_key
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # ทับค่า grpc_server
```

**โหลดใน Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **อย่า commit ข้อมูลรับรองจริง** `settings.json` ที่ commit มาพร้อม
> ค่าตัวแทน `.terminal_id` ถูกใส่ใน git-ignore

---

## คำศัพท์ข้ามส่วนประกอบ

### การทำงานเป็นชุด
การดำเนินการหนึ่งอย่างกับคำสั่งหลายรายการในครั้งเดียว

**เมธอด (MT4Sugar):**
```python
# ปิดคำสั่งที่เปิดอยู่ทั้งหมด (กรองได้)
await sugar.close_all()                    # ทั้งหมด
await sugar.close_all(symbol="EURUSD")     # ตามสัญลักษณ์
await sugar.close_all(only_profit=True)    # เฉพาะที่มีกำไร

# ยกเลิกคำสั่ง pending
await sugar.cancel_pendings(symbol="EURUSD")
```

**กรณีใช้งาน:** ออกฉุกเฉิน เคลียร์เมื่อจบเซสชัน และรีเซ็ตกลยุทธ์

---

### 📝 การค้นประวัติ
ดึงคำสั่งในอดีตเพื่อวิเคราะห์

**ระดับล่าง (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**ระดับสูง (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**กรณีใช้งาน:** วิเคราะห์ผลการดำเนินงาน บันทึกการเทรด และตรวจสอบกลยุทธ์

---

### โปรเจกต์เพื่อการศึกษา

ตัวอย่างและตัวช่วยของ PyMT4 เป็นสื่อการเรียนและสาธิต API **ไม่ใช่** ระบบเทรดสำหรับใช้งานจริง

**นัยยะ:**

- ศึกษาโค้ดและรูปแบบได้ ✅
- แก้ไขตามความต้องการของคุณได้ ✅
- ทดสอบบนบัญชีเดโมได้ ✅
- ใช้เป็นเทมเพลตสำหรับกลยุทธ์ของคุณได้ ✅
- อย่าใช้ตามที่เป็นอยู่กับเงินจริง ❌
- อย่าคาดหวังการบริหารความเสี่ยงระดับใช้งานจริง ❌

**จำไว้:** สิ่งเหล่านี้เป็นตัวอย่างเพื่อการศึกษา ไม่ใช่ระบบใช้งานจริงที่ผ่านการทดสอบในสนามจริง

---

## รูปแบบเฉพาะของ Python

### การจัดการ Exception
กลไกจัดการข้อผิดพลาดของ Python สำหรับข้อผิดพลาดของ API

**Exception ของการเชื่อมต่อ / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"เชื่อมต่อไม่สำเร็จ: {e}")
except ApiExceptionMT4 as e:
    print(f"ข้อผิดพลาด API: {e}")
```

**ข้อผิดพลาดของการเทรด (ชั้น Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"เปิดคำสั่งแล้ว: ticket {ticket}")
except OrderRejected as e:
    print(f"คำสั่งถูกปฏิเสธ: {e}")
except MT4Error as e:
    print(f"ข้อผิดพลาด SDK: {e}")
```

---

### Type Hint
การระบุชนิดข้อมูลแบบคงที่ที่เป็นทางเลือกของ Python เพื่อรองรับ IDE ได้ดีขึ้น

**โค้ด PyMT4 ทั้งหมดใช้ type hint:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """เปิดคำสั่งตลาด BUY ส่งกลับหมายเลข ticket"""
    ...
```

**ประโยชน์:**

- การเติมข้อความอัตโนมัติใน IDE
- การตรวจชนิดข้อมูลแบบคงที่ (mypy)
- จับข้อผิดพลาดก่อนรันไทม์

---

### 🧱 Enum
ค่าคงที่ที่มีชื่อสำหรับค่า protobuf

**Enum ของ PyMT4 อยู่บนโมดูล `mt4_term_api_*_pb2` ที่ถูกสร้างขึ้น:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# การทำงานของคำสั่ง (ใช้โดย order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# โหมดเรียงประวัติ
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> ที่ระดับ Sugar คุณแทบไม่ต้องแตะ enum โดยตรง — ส่ง `"buy"` / `"sell"`,
> ระยะ pip และราคา แล้ว SDK จะแมปไปยังค่า enum ที่ถูกต้อง

**เอกสาร:** [เอกสารอ้างอิงการใช้ Enum](ENUMS_USAGE_REFERENCE.md)

---

## ดูเพิ่มเติม

- **[เอกสารอ้างอิง API ของ MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - เอกสารอ้างอิง API ระดับล่าง
- **[ภาพรวม MT4Service](../MT4Service/MT4Service.Overview.md)** - API แบบ ชั้นหุ้มที่มีชนิดข้อมูล
- **[เอกสารอ้างอิง MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API Sugar ระดับสูง
- **[การจัดการสตรีม gRPC](GRPC_STREAM_MANAGEMENT.md)** - คู่มือการสมัครรับข้อมูลแบบสตรีม
- **[เอกสารอ้างอิงรหัสผลลัพธ์](RETURN_CODES_REFERENCE.md)** - เอกสารอ้างอิงรหัสผลลัพธ์
- **[คู่มือแซนด์บ็อกซ์โค้ดผู้ใช้](USERCODE_SANDBOX_GUIDE.md)** - วิธีเขียนโค้ดแบบกำหนดเอง
- **[โปรเจกต์แรกของคุณ](Your_First_Project.md)** - คู่มือตั้งค่าและเริ่มใช้อย่างรวดเร็ว
- **[เอกสารอ้างอิงการใช้ Enum](ENUMS_USAGE_REFERENCE.md)** - enum ทั้งหมดที่มี
- **[คู่มือ Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)** - สำรวจชนิดข้อมูล protobuf

---

"เทรดอย่างปลอดภัย เขียนโค้ดให้สะอาด และขอให้ฟังก์ชัน async ของคุณ await ได้อย่างราบรื่นเสมอ"
