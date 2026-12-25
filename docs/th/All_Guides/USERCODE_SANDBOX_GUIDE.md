# คู่มือ User Code Sandbox

## นี่คืออะไร?

นี่คือ **sandbox ของคุณ** สำหรับเขียนโค้ดเทรด MT4 แบบกำหนดเองใน Python การตั้งค่าการเชื่อมต่อเสร็จแล้ว คุณเพียงแค่เพิ่มตรรกะการเทรด!

## 🏁 เริ่มใช้อย่างรวดเร็ว

1. **เชื่อมเข้ากับ main.py ไว้แล้ว**
   - เปิด `examples/main.py`
   - รายการ **17** ("Your sandbox") พร้อมใช้งาน

2. **เปิด `examples/5_usercode/17_usercode.py`**
   - เขียนโค้ดของคุณ หรือยกเลิกคอมเมนต์ตัวอย่างภายใน `run_user_code(account, service, sugar)`

3. **รัน:**
   ```bash
   cd examples
   python main.py usercode
   ```

เท่านี้ก็เสร็จ! โค้ดของคุณจะรันโดยมีการเชื่อมต่อ MT4 แบบสดอยู่แล้ว

## วิธีใช้งาน

sandbox ส่งมอบออบเจ็กต์ที่พร้อมใช้สามตัวภายใน `run_user_code(account, service, sugar)`:

- `account` - ไคลเอนต์ gRPC ระดับล่าง (`MT4Account`)
- `service` - ชั้นหุ้มที่มีชนิดข้อมูล (`MT4Service`)
- `sugar` - ตัวช่วยระดับสูง (`MT4Sugar`)

### ตัวเลือกที่ 1: ยกเลิกคอมเมนต์ตัวอย่าง

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

เพียงลบ `#` เพื่อเปิดใช้งาน

### ตัวเลือกที่ 2: เขียนโค้ดของคุณเอง

```python
# =================================================================
# เขียนโค้ดของคุณที่นี่
# =================================================================

# กลยุทธ์การเทรดของคุณที่นี่...

# =================================================================
```

## คำสั่งที่ใช้ได้

```bash
# จากไดเรกทอรี examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## สิ่งที่ตั้งค่าไว้แล้ว

+ **การเชื่อมต่อ** - เทอร์มินัล MT4 เชื่อมต่อผ่าน gRPC แล้ว
+ **การตั้งค่า** - โหลดจาก `examples/0_common/settings.json`
+ **account** - ไคลเอนต์ gRPC ระดับล่าง (`MT4Account`)
+ **service** - ชั้นหุ้มที่มีชนิดข้อมูล (`MT4Service`)
+ **sugar** - Sugar API ระดับสูง (`MT4Sugar`)
+ **async/await** - ทุกเมธอดเป็นแบบอะซิงโครนัส

## 🧩 ผสมระดับ API ได้หรือไม่?

**ได้!** ออบเจ็กต์ทั้งสามตัวคุยกับการเชื่อมต่อเดียวกัน:

```python
# ระดับล่าง (gRPC protobuf โดยตรง)
summary = await account.account_summary()
balance_pb = summary.account_balance

# ระดับกลาง (MT4Service) - ออบเจ็กต์ protobuf เดียวกัน ผ่านชั้นหุ้ม
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# ระดับสูง (MT4Sugar) - ตัวช่วยที่ใช้งานสะดวก
q = await sugar.last_quote("EURUSD")
```

- `account` - สำหรับการควบคุมเต็มรูปแบบ (gRPC protobuf)
- `service` - ชั้นหุ้มที่มีชนิดข้อมูลครอบ MT4Account
- `sugar` - สำหรับคำสั่งบรรทัดเดียวที่ง่ายที่สุด

## อ้างอิงด่วน

### ดึงข้อมูลบัญชี

```python
# สถานะบัญชีมาจาก account_summary() (ออบเจ็กต์ protobuf)
summary = await service.account_summary()
print(f"ยอดเงิน: {summary.account_balance:.2f} {summary.account_currency}")
print(f"อิควิตี้:  {summary.account_equity:.2f}")
print(f"มาร์จิ้นคงเหลือ: {summary.account_margin_free:.2f}")
```

### ดึงราคาปัจจุบัน

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### เปิดคำสั่งตลาด

```python
# Sugar API (lots เป็น keyword-only)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"เปิดคำสั่งแล้ว: #{ticket}")
except Exception as e:
    print(f"คำสั่งล้มเหลว: {e}")

# พร้อม SL/TP เป็น pips
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# ขนาดล็อตตามความเสี่ยง (2% พร้อม SL 50 pips)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### วางคำสั่ง pending

```python
# Buy Limit ด้วยราคาแบบสัมบูรณ์ และ SL/TP เป็น pips
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop ด้วยราคาแบบสัมบูรณ์
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit ด้วยราคา SL/TP แบบสัมบูรณ์
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### แสดงรายการคำสั่งที่เปิดอยู่

```python
# Sugar API - ส่งกลับรายการของ dict
orders = await sugar.find_orders(symbol="EURUSD")
print(f"คำสั่งที่เปิดอยู่: {len(orders)}")
for o in orders:
    print(o)

# Service API - protobuf ระดับล่าง
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} lot, กำไร: {o.profit:.2f}")
```

### ปิดคำสั่ง

```python
# ปิดคำสั่งที่ระบุ (ตลาด) หรือลบคำสั่ง pending
await sugar.close(ticket)

# ปิดคำสั่งทั้งหมดของสัญลักษณ์หนึ่ง
await sugar.close_all(symbol="EURUSD")

# ปิดคำสั่งทั้งหมด (ทุกสัญลักษณ์)
await sugar.close_all()

# ยกเลิกเฉพาะคำสั่ง pending
await sugar.cancel_pendings(symbol="EURUSD")
```

### แก้ไขคำสั่ง

```python
# แก้ไข SL/TP ด้วยราคาแบบสัมบูรณ์
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# แก้ไข SL/TP เป็น pips สัมพันธ์กับราคาเข้า
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### คำนวณขนาดล็อต

```python
# ขนาดล็อตตามความเสี่ยง
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"ล็อตสำหรับความเสี่ยง 2% พร้อม SL 20 pips: {lots:.2f}")

# จากนั้นนำไปใช้
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ การจัดการข้อผิดพลาด

PyMT4 รายงานความล้มเหลวเป็น **ข้อยกเว้นของ Python** (ไม่มีแบบ MT5
`returned_code` ให้โพล) ตัวช่วยคำสั่งจะส่งกลับ **หมายเลข ticket** เมื่อสำเร็จ

- `MT4Account` จะ raise `ApiExceptionMT4` เมื่อเซิร์ฟเวอร์ผิดพลาด และ `ConnectExceptionMT4`
  หากคุณเรียกเมธอดก่อนเชื่อมต่อ
- `MT4Sugar` จะ raise คลาสย่อยของ `MT4Error` (`OrderRejected`, `ModifyRejected`,
  `ConnectivityError`, `RateLimitExceeded`)

### รูปแบบที่แนะนำ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] เปิดคำสั่งแล้ว: #{ticket}")
except OrderRejected as e:
    print(f"[X] คำสั่งถูกปฏิเสธ: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] ข้อผิดพลาด: {e}")
```

## 📝 เอกสารประกอบ

- [เอกสารอ้างอิง API ของ MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API ระดับล่าง (18 เมธอดหลัก)
- [ภาพรวม MT4Service](../MT4Service/MT4Service.Overview.md) - ชั้นหุ้มที่มีชนิดข้อมูล + ตัวช่วยเทรด
- [เอกสารอ้างอิง MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - Sugar API ระดับสูง (~60 เมธอด)
- [เอกสารอ้างอิงการใช้งาน ENUM](ENUMS_USAGE_REFERENCE.md) - ENUM ทั้งหมดในที่เดียว
- [เอกสารอ้างอิงรหัสผลลัพธ์](RETURN_CODES_REFERENCE.md) - รหัสข้อผิดพลาด / รหัสผลลัพธ์

## 🔑 การตั้งค่า

### settings.json

แก้ไข `examples/0_common/settings.json`:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### การแทนที่ด้วยตัวแปรสภาพแวดล้อม

`examples/0_common/demo_helpers.py` ให้ตัวแปรสภาพแวดล้อมสองตัวแทนที่ค่าในไฟล์
เมื่อถูกตั้งค่า (สะดวกสำหรับ CI หรือการสลับเซิร์ฟเวอร์โดยไม่ต้องแก้ JSON):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## เคล็ดลับ

1. **เริ่มจากของง่าย** - ยกเลิกคอมเมนต์ทีละตัวอย่าง
2. **ใช้ Sugar API** - `buy_market(..., sl_pips=, tp_pips=)` และ `calc_lot_by_risk()` ง่ายกว่าการเรียกระดับล่าง
3. **จัดการข้อยกเว้น** - ห่อการเรียกเทรดด้วย `try/except`
4. **ทดสอบบนเดโม** - ตรวจให้แน่ใจก่อนว่าคุณอยู่บนบัญชีเดโม
5. **อ่านเอกสาร** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) อธิบายรหัสข้อผิดพลาด
6. **ใช้ async/await** - ทุกเมธอดเป็นแบบอะซิงโครนัส
7. **Type hints** - พึ่งการเติมข้อความอัตโนมัติของ IDE
8. **ดูตัวอย่าง** - โฟลเดอร์ `examples/` มีชุดตัวอย่างที่ใช้งานได้ครบ

## ข้อผิดพลาดที่พบบ่อย

[X] **ลืมใช้ await**
```python
q = sugar.last_quote("EURUSD")  # อย่าลืม await!
```

[+] **ใช้ await เสมอ**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **ส่ง lots แบบ positional**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots เป็น keyword-only!
```

[+] **ส่ง lots เป็น keyword**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **ไม่จัดการข้อยกเว้น**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # ไม่มี try/except!
```

[+] **จัดการข้อยกเว้นเสมอ**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"เปิดคำสั่งแล้ว: #{ticket}")
except Exception as e:
    print(f"ข้อผิดพลาด: {e}")
```

## การขอความช่วยเหลือ

- **ชนิด protobuf**: ดูโฟลเดอร์ `package/MetaRpcMT4/` สำหรับนิยาม protobuf ทั้งหมด
- **รหัสข้อผิดพลาด**: ดู [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md)
- **ตัวอย่าง**: ดูโฟลเดอร์ `examples/` สำหรับโค้ดที่ใช้งานได้
- **เอกสาร API**: ดูส่วนเอกสารอ้างอิง API

## ตัวอย่าง: ฟังก์ชัน sandbox แบบสมบูรณ์

ตัวอย่างนี้สะท้อน `run_user_code(account, service, sugar)` จริงใน
`examples/5_usercode/17_usercode.py` — การเชื่อมต่อทำไว้ให้แล้ว คุณจึง
เพียงเพิ่มตรรกะ:

```python
async def run_user_code(account, service, sugar):
    """sandbox ของคุณ `account`, `service`, `sugar` เชื่อมต่อแล้วและพร้อมใช้"""

    # สถานะบัญชี
    try:
        summary = await service.account_summary()
        print(f"ยอดเงิน: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"ข้อผิดพลาดยอดเงิน: {e}")
        return

    # ขนาดล็อตตามความเสี่ยง (1% พร้อม SL 50 pips)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"ข้อผิดพลาดขนาดล็อต: {e}")
        return

    # เปิดคำสั่งตลาดพร้อม SL/TP เป็น pips
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] เปิดคำสั่งแล้ว: #{ticket} ด้วย {lots:.2f} lot")
    except Exception as e:
        print(f"ข้อผิดพลาดคำสั่ง: {e}")
        return

    print("การรันกลยุทธ์เสร็จสมบูรณ์!")
```

**ขอให้เทรดอย่างมีความสุข!**
