# คู่มืออ้างอิงข้อผิดพลาด / รหัสผลลัพธ์ MT4 - Python

## 🛡️ MT4 รายงานข้อผิดพลาดอย่างไร

ต่างจาก MT5 (ซึ่งส่งกลับ `returned_code` แบบตัวเลข / `TRADE_RETCODE_*` ในทุกผลลัพธ์การเทรด)
**MT4 รายงานความล้มเหลวเป็นข้อยกเว้นของ Python** การเรียกเทรดจะเป็นอย่างใดอย่างหนึ่ง:

- **สำเร็จ** — และส่งกลับข้อมูล (เช่น `order_send` ส่งกลับ ticket) หรือ
- **ล้มเหลว** — และโยนข้อยกเว้นที่พกข้อผิดพลาดแบบมีโครงสร้างมาด้วย

> ใน PyMT4 **ไม่มี** ฟิลด์ `returned_code` และ **ไม่มี** ค่าคงที่ `TRADE_RETCODE_*`
> รหัสข้อผิดพลาด MQL4 แบบคลาสสิกอยู่ใน enum `MqlErrorCode` (ดูด้านล่าง)

### ตัวอย่างสั้น ๆ

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ เปิดคำสั่งแล้ว: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error คือ Error ของ protobuf แบบมีโครงสร้าง
    print(f"✗ การเทรดล้มเหลว: {e.error.mql_error_description} "
          f"(รหัส {e.error.mql_error_int_code})")
```

**จุดสำคัญ:** ไม่มีข้อยกเว้น = การเทรดผ่านไปแล้ว; ข้อยกเว้นบอกคุณว่า*ทำไม*จึง
ไม่ผ่าน

---

## รหัสเหล่านี้มาจากไหน?

รหัสข้อผิดพลาดคือ **รหัสข้อผิดพลาด MQL4** มาตรฐาน ซึ่งนิยามใน enum ของ protobuf
`MqlErrorCode` ภายใน `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` รหัสเหล่านี้ถูกส่งกลับโดย
เซิร์ฟเวอร์เทรด และสอดคล้องกับรหัสที่ `GetLastError()` ส่งกลับภายใน EA ของ MQL4

---

## ข้อผิดพลาดปรากฏใน API อย่างไร

### ระดับล่าง — `MT4Account`

`MT4Account` โยนข้อยกเว้นสองประเภท (นิยามใน `MetaRpcMT4.mt4_account`):

| ข้อยกเว้น | เมื่อใด |
|-----------|------|
| `ConnectExceptionMT4` | มีการเรียกเมธอดก่อน `connect_by_server_name` / `connect_by_host_port` |
| `ApiExceptionMT4` | เซิร์ฟเวอร์ส่งกลับข้อผิดพลาดสำหรับคำขอ |

`ApiExceptionMT4.error` คือข้อความ protobuf `Error` ที่มีฟิลด์เหล่านี้:

| ฟิลด์ | ประเภท | ความหมาย |
|-------|------|---------|
| `type` | `ErrorType` | หมวดระดับสูง: `MRPC`, `MRPC_VALIDATION`, `MRPC_TIMEOUT`, `TERMINAL_API_TIMEOUT`, … |
| `error_code` | `string` | รหัสข้อผิดพลาดของเกตเวย์ (เช่น `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | ข้อความเกตเวย์ที่มนุษย์อ่านได้ |
| `mql_error_code` | `MqlErrorCode` | ข้อผิดพลาด MQL4 แบบสัญลักษณ์ (เช่น `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | ข้อผิดพลาด MQL4 แบบตัวเลข (เช่น `134`) |
| `mql_error_description` | `string` | คำอธิบายของข้อผิดพลาด MQL4 |
| `stack_trace` | `string` | stack trace ฝั่งเซิร์ฟเวอร์ (สำหรับการวินิจฉัย) |
| `command_type_name` | `string` | RPC ใดเป็นผู้สร้างข้อผิดพลาด |

### ระดับสูง — `MT4Service` / `MT4Sugar`

ชั้น Sugar แปลงข้อผิดพลาดจากแบ็กเอนด์เป็นข้อยกเว้นโดเมนจาก
`app/Helper/errors.py`:

| ข้อยกเว้น | โยนเมื่อ (ตามบริบท) |
|-----------|-------------------------|
| `OrderRejected` | ความล้มเหลวของ `order_send` / `place_order` |
| `ModifyRejected` | ความล้มเหลวของ `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | ปัญหาการเชื่อมต่อใหม่ / เซสชัน / handshake |
| `RateLimitExceeded` | ตัวกันอัตราคำขอฝั่งไคลเอนต์ถูกกระตุ้น |
| `MT4Error` | คลาสฐาน / กรณีอื่น ๆ |

แต่ละ `MT4Error` มีแอตทริบิวต์ `.code` และ `.details` แบบไม่บังคับ และข้อความของมันห่อ
ข้อผิดพลาดระดับล่างต้นฉบับไว้

---

## รหัสข้อผิดพลาด MQL4 (`MqlErrorCode`)

### เซิร์ฟเวอร์เทรดและรหัสทั่วไป

| รหัส | ค่าคงที่ | ความหมาย |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | ไม่มีข้อผิดพลาด (สำเร็จ) |
| **1** | `ERR_NO_RESULT` | ไม่มีข้อผิดพลาด แต่ไม่ทราบผลลัพธ์ |
| **2** | `ERR_COMMON_ERROR` | ข้อผิดพลาดทั่วไป |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | พารามิเตอร์การเทรดไม่ถูกต้อง |
| **4** | `ERR_SERVER_BUSY` | เซิร์ฟเวอร์เทรดไม่ว่าง |
| **5** | `ERR_OLD_VERSION` | เวอร์ชันเทอร์มินัลเก่า |
| **6** | `ERR_NO_CONNECTION` | ไม่มีการเชื่อมต่อกับเซิร์ฟเวอร์เทรด |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | สิทธิ์ไม่เพียงพอ |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | คำขอถี่เกินไป |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | การดำเนินการเทรดทำงานผิดปกติ |
| **64** | `ERR_ACCOUNT_DISABLED` | บัญชีถูกปิดใช้งาน |
| **65** | `ERR_INVALID_ACCOUNT` | บัญชีไม่ถูกต้อง |
| **128** | `ERR_TRADE_TIMEOUT` | หมดเวลาการเทรด |
| **129** | `ERR_INVALID_PRICE` | ราคาไม่ถูกต้อง |
| **130** | `ERR_INVALID_STOPS` | จุดหยุดไม่ถูกต้อง (SL/TP ใกล้ราคาเกินไป) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | ปริมาณการเทรดไม่ถูกต้อง |
| **132** | `ERR_MARKET_CLOSED` | ตลาดปิด |
| **133** | `ERR_TRADE_DISABLED` | การเทรดถูกปิดใช้งาน |
| **134** | `ERR_NOT_ENOUGH_MONEY` | เงินไม่เพียงพอ |
| **135** | `ERR_PRICE_CHANGED` | ราคาเปลี่ยนแปลง |
| **136** | `ERR_OFF_QUOTES` | ไม่มีราคาเสนอ (ไม่มีราคา) |
| **137** | `ERR_BROKER_BUSY` | โบรกเกอร์ไม่ว่าง |
| **138** | `ERR_REQUOTE` | เสนอราคาใหม่ |
| **139** | `ERR_ORDER_LOCKED` | คำสั่งถูกล็อก |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | อนุญาตเฉพาะสถานะซื้อ |
| **141** | `ERR_TOO_MANY_REQUESTS` | คำขอมากเกินไป |
| **145** | `ERR_TRADE_MODIFY_DENIED` | ปฏิเสธการแก้ไข (คำสั่งใกล้ตลาดเกินไป) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | บริบทการเทรดไม่ว่าง |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | โบรกเกอร์ปฏิเสธการตั้งวันหมดอายุ |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | คำสั่งที่เปิดอยู่ / คำสั่ง pending มากเกินไป |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | ห้ามเฮดจ์ |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | ห้ามตามกฎ FIFO |

> รหัส **4000+** (`ERR_NO_MQLERROR`, `ERR_ZERO_DIVIDE`, …) เป็นข้อผิดพลาด *runtime* ของ MQL4
> และแทบไม่ปรากฏในการเทรดผ่าน API enum ทั้งหมดมี 112 รายการ — ตรวจสอบ
> `MqlErrorCode` ใน `mrpc_mt4_error_pb2` เพื่อดูรายการครบ

---

## การตรวจสอบข้อผิดพลาด

### ระดับล่าง (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ คำสั่ง #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("เงินไม่เพียงพอ — ลดปริมาณหรือเพิ่มมาร์จิ้น")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("ตลาดปิด — ลองใหม่ในช่วงเวลาเทรด")
    else:
        print(f"การเทรดล้มเหลว: {e.error.mql_error_description} (รหัส {code})")
```

### ระดับสูง (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ เปิดคำสั่ง #{ticket} แล้ว")
except OrderRejected as e:
    print(f"คำสั่งถูกปฏิเสธ: {e}")      # ข้อความห่อข้อผิดพลาดจากเซิร์ฟเวอร์
    print(f"details: {e.details}")     # payload (symbol, lots, …)
except MT4Error as e:
    print(f"ข้อผิดพลาด SDK: {e}")
```

---

## การลองใหม่เมื่อเกิดข้อผิดพลาดชั่วคราว

รหัสบางตัวเป็นแบบ **ชั่วคราว** และลองใหม่ได้อย่างปลอดภัย (ควรหน่วงสั้น ๆ):

`ERR_SERVER_BUSY` (4), `ERR_NO_CONNECTION` (6), `ERR_TOO_FREQUENT_REQUESTS` (8),
`ERR_TRADE_TIMEOUT` (128), `ERR_PRICE_CHANGED` (135), `ERR_OFF_QUOTES` (136),
`ERR_BROKER_BUSY` (137), `ERR_REQUOTE` (138), `ERR_TRADE_CONTEXT_BUSY` (146),
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1s, 2s, …
                continue
            raise
    raise RuntimeError(f"failed after {max_retries} attempts")
```

ข้อผิดพลาดแบบ **ถาวร** (อย่าลองใหม่): `ERR_NOT_ENOUGH_MONEY` (134),
`ERR_INVALID_STOPS` (130), `ERR_INVALID_TRADE_VOLUME` (131),
`ERR_MARKET_CLOSED` (132), `ERR_TRADE_DISABLED` (133) แก้คำขอหรือเงื่อนไข

---

## แนวปฏิบัติที่ดี

### ✅ ควรทำ

1. **ห่อการเรียกเทรดด้วย `try/except`** — นั่นคือวิธีที่ MT4 รายงานความล้มเหลว
2. **ตรวจสอบ `e.error.mql_error_int_code`** เพื่อแยกสาเหตุที่แท้จริง
3. **ใช้ enum `MqlErrorCode`** แทนตัวเลขวิเศษ (`ERR_NOT_ENOUGH_MONEY` ไม่ใช่ `134`)
4. **ลองใหม่เฉพาะรหัสชั่วคราว** พร้อมหน่วงสั้น ๆ

### ❌ ไม่ควรทำ

1. **อย่าวนตรวจ `returned_code`** — MT4 ไม่มีฟิลด์นี้; ticket ที่ส่งกลับมาแล้วหมายถึงสำเร็จ
2. **อย่าลองใหม่เมื่อเป็นข้อผิดพลาดถาวร** (เงินไม่พอ, จุดหยุดไม่ถูกต้อง, ตลาดปิด)
3. **อย่ากลืนข้อยกเว้นโดยไม่บันทึก** — บันทึก `e.error.mql_error_description`

---

## ตารางอ้างอิงด่วน

| หมวด | รหัส | การดำเนินการ |
|----------|-------|--------|
| **สำเร็จ** | 0 (`ERR_NO_ERROR`) + ticket ที่ส่งกลับ | ดำเนินการต่อ |
| **ชั่วคราว** | 4, 6, 8, 128, 135, 136, 137, 138, 141, 146 | ลองใหม่หลังหน่วง |
| **คำขอไม่ถูกต้อง** | 3, 129, 130, 131 | แก้พารามิเตอร์ |
| **ข้อจำกัด** | 132, 133, 140, 149, 150 | ตรวจเงื่อนไขการเทรด |
| **เพดาน** | 134, 148 | ลดปริมาณ / ปิดคำสั่ง |
| **บัญชี / สิทธิ์** | 7, 64, 65 | ตรวจบัญชีและสิทธิ์ |

---

## ดูเพิ่มเติม

- [คู่มืออ้างอิงการใช้ ENUM](ENUMS_USAGE_REFERENCE.md) - enum ของ protobuf ทั้งหมด
- [คู่มืออ้างอิง API ของ MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API ระดับล่าง
- [คู่มือ User Code Sandbox](USERCODE_SANDBOX_GUIDE.md) - รูปแบบการจัดการข้อผิดพลาดในทางปฏิบัติ
