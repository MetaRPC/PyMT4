# Protobuf Inspector - เครื่องมือสำรวจชนิดข้อมูลแบบโต้ตอบ

> **เครื่องมือสำหรับนักพัฒนาแบบโต้ตอบ สำหรับสำรวจชนิด protobuf ฟิลด์ enum และโครงสร้างข้อมูลของ MT4 จาก MT4 gRPC API**

---

## 🏛️ เครื่องมือนี้ทำอะไร

Protobuf Inspector เป็น **เครื่องมือบรรทัดคำสั่งแบบโต้ตอบ** ที่ช่วยให้คุณสำรวจโครงสร้างของ MT4 gRPC API:

- ค้นหาชนิด ฟิลด์ และ enum แบบโต้ตอบ
- ตรวจสอบโครงสร้างข้อความ protobuf
- ค้นพบระดับฟิลด์ - หาว่าชนิดใดมีฟิลด์ที่ระบุ
- ค้นพบชนิดของฟิลด์ - หาฟิลด์ตามชนิดข้อมูล (double, string, enum ฯลฯ)
- สำรวจค่า enum - ดูค่า enum ที่เป็นไปได้ทั้งหมด
- ติดตามการใช้งาน enum - หาว่า enum ที่ระบุถูกใช้ที่ใด
- เรียกดูชนิดพร้อมตัวกรอง
- ส่งออก JSON - ส่งออกโครงสร้างชนิดเพื่อจัดทำเอกสาร
- สถิติ - ชนิดของฟิลด์ จำนวน enum ตัวชี้วัดแบบครบถ้วน

เครื่องมือนี้ทำงาน **แบบออฟไลน์** — อ่าน descriptor protobuf ที่สร้างจาก `MetaRpcMT4` จึงไม่ต้องเชื่อมต่อ MT4

---

## 🏁 เริ่มต้นใช้งาน

### การรัน Inspector

```bash
cd examples
python main.py inspect
```

คุณจะเห็นพรอมต์แบบโต้ตอบ:

```
===========================================================
MT4 PROTOBUF TYPES INSPECTOR
===========================================================

  Discovered 193 protobuf message types
  Discovered 18 enum types

  Type 'help' to see available commands
  Type 'list' to see all types
===========================================================

>
```

---

## 🧰 คำสั่งที่ใช้ได้

| คำสั่ง | คำอธิบาย | ตัวอย่าง |
|---------|-------------|---------|
| `list` หรือ `ls` | แสดงชนิด protobuf ที่มีทั้งหมด | `list` |
| `list --request` | แสดงเฉพาะชนิด Request | `list --request` |
| `list --reply` | แสดงเฉพาะชนิด Reply | `list --reply` |
| `<TypeName>` | ตรวจสอบโครงสร้างของชนิดที่ระบุ | `OpenedOrderInfo` |
| `search <text>` หรือ `find <text>` | ค้นหาชนิดที่มีข้อความนั้น | `search Order` |
| `field <name>` | หาชนิดทั้งหมดที่มีฟิลด์ที่ระบุ | `field ticket` |
| `findtype <type>` | หาฟิลด์ทั้งหมดของชนิดที่ระบุ | `findtype double` |
| `enum <name>` | แสดงค่า enum ทั้งหมด | `enum OrderSendOperationType` |
| `whereenum <name>` | หาว่า enum ถูกใช้ที่ใด | `whereenum OpenedOrderType` |
| `export <TypeName>` | ส่งออกโครงสร้างชนิดเป็น JSON | `export OrderSendData` |
| `stats` | แสดงสถิติโดยละเอียด | `stats` |
| `help` หรือ `?` | แสดงข้อความช่วยเหลือ | `help` |
| `exit` / `quit` / `q` | ออกจาก inspector | `exit` |

---

## ตัวอย่างเชิงปฏิบัติ

### ตัวอย่างที่ 1: ตรวจสอบฟิลด์ของชนิด

**คำสั่ง:**
```
> OpenedOrderInfo
```

**ผลลัพธ์:**
```
TYPE: OpenedOrderInfo
===========================================================
FIELDS (19):
-----------------------------------------------------------
  #  1 comment                        : string
  #  2 commision                      : double
  #  3 expiration_time                : Timestamp
  #  4 lots                           : double
  #  5 magic_number                   : int32
  #  6 open_price                     : double
  #  7 profit                         : double
  #  8 stop_loss                      : double
  #  9 swap                           : double
  # 10 symbol                         : string
  # 11 take_profit                    : double
  # 12 ticket                         : int32
  # 13 position_index                 : int32
  # 14 order_type                     : OpenedOrderType
  # 15 sort_index                     : int32
  # 16 open_time                      : Timestamp
  # 17 account_login                  : int64
  # 18 expiration_time_utc            : Timestamp
  # 19 open_time_utc                  : Timestamp
```

---

### ตัวอย่างที่ 2: หาว่าชนิดใดมีฟิลด์ "ticket"

**คำสั่ง:**
```
> field ticket
```

**ผลลัพธ์:**
```
EXACT MATCH: field 'ticket' found in:
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitOrderInfo
    3. OnTradeOrderInfo
    4. OpenedOrderInfo
    5. OrderSendData
    6. TradeHistoryItemData
    7. TradeUnrealizedExtremaData
```

---

### ตัวอย่างที่ 3: ดูค่า enum ของการดำเนินการคำสั่ง

MT4 มี enum การดำเนินการคำสั่งแยกกันตามบริบท ตัวที่ใช้เพื่อ
**ส่ง** คำสั่ง:

**คำสั่ง:**
```
> enum OrderSendOperationType
```

**ผลลัพธ์:**
```
ENUM: OrderSendOperationType
===========================================================
  OC_OP_BUY                                = 0
  OC_OP_SELL                               = 1
  OC_OP_BUYLIMIT                           = 2
  OC_OP_SELLLIMIT                          = 3
  OC_OP_BUYSTOP                            = 4
  OC_OP_SELLSTOP                           = 5
```

ตัวที่รายงานกลับบนคำสั่ง **ที่เปิดอยู่ / ประวัติ**:

**คำสั่ง:**
```
> enum OpenedOrderType
```

**ผลลัพธ์:**
```
ENUM: OpenedOrderType
===========================================================
  OO_OP_BUY                                = 0
  OO_OP_SELL                               = 1
  OO_OP_BUYLIMIT                           = 2
  OO_OP_SELLLIMIT                          = 3
  OO_OP_BUYSTOP                            = 4
  OO_OP_SELLSTOP                           = 5
  OO_OP_BALANCE                            = 6
  OO_OP_CREDIT                             = 7
```

**หมายเหตุ:** ยังมี `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`) ที่ใช้ภายในเหตุการณ์สตรีม
ดู [เอกสารอ้างอิงการใช้งาน ENUM](ENUMS_USAGE_REFERENCE.md)

---

### ตัวอย่างที่ 4: หาชนิดทั้งหมดที่เกี่ยวข้องกับ "Order"

**คำสั่ง:**
```
> search Order
```

**ผลลัพธ์:**
```
FOUND 32 TYPES MATCHING 'Order':
-----------------------------------------------------------
    1. HistoryOrderInfo
    2. OnOpenedOrdersProfitData
    3. OnOpenedOrdersProfitOrderInfo
    ...
   11. OpenedOrderInfo
   12. OpenedOrdersData
   ...
   27. OrderSendData
   28. OrderSendReply
   29. OrderSendRequest
   30. OrdersHistoryData
   31. OrdersHistoryReply
   32. OrdersHistoryRequest
```

---

### ตัวอย่างที่ 5: แสดงชนิดที่มีทั้งหมด

**คำสั่ง:**
```
> list
```

**ผลลัพธ์ (จัดกลุ่มตามหมวด):**
```
AVAILABLE PROTOBUF TYPES (193)
-----------------------------------------------------------

[Request] (55 types):
    1. AccountSummaryRequest
    2. ConnectExRequest
    ...
   38. OrderSendRequest
   39. OrdersHistoryRequest
   ...

[Reply] (59 types):
    ...

[Data] (53 types):
    ...

[Info] (12 types):
    ...

[Other] (14 types):
    ...
```

---

### ตัวอย่างที่ 6: หาว่า enum ถูกใช้ที่ใด

**คำสั่ง:**
```
> whereenum OpenedOrderType
```

**ผลลัพธ์:**
```
ENUM 'OpenedOrderType' USED IN (2 fields):
===========================================================

  HistoryOrderInfo:
    - order_type

  OpenedOrderInfo:
    - order_type
```

---

### ตัวอย่างที่ 7: ส่งออกชนิดเป็น JSON

**คำสั่ง:**
```
> export OrderSendData
```

**ผลลัพธ์:**
```json
{
  "type_name": "OrderSendData",
  "full_name": "mt4_term_api.OrderSendData",
  "fields": [
    { "number": 1, "name": "ticket",        "type": "int32",     "label": "optional" },
    { "number": 2, "name": "volume",        "type": "double",    "label": "optional" },
    { "number": 3, "name": "price",         "type": "double",    "label": "optional" },
    { "number": 4, "name": "open_time",     "type": "Timestamp", "label": "optional" },
    { "number": 5, "name": "open_time_utc", "type": "Timestamp", "label": "optional" }
  ]
}
```

---

### ตัวอย่างที่ 8: แสดงสถิติ

**คำสั่ง:**
```
> stats
```

**ผลลัพธ์:**
```
PROTOBUF INSPECTOR STATISTICS
===========================================================

Message Types: 193 total
-----------------------------------------------------------
  Request         :  55 types
  Reply           :  59 types
  Data            :  53 types
  Info            :  12 types
  Other           :  14 types

Enum Types: 18 total
-----------------------------------------------------------
  Total enum values  : 99

  Top 5 largest enums:
    EnumOpenTerminalChartWithEaChatPeriod    :  22 values
    ENUM_QUOTE_HISTORY_TIMEFRAME             :   9 values
    OpenedOrderType                          :   8 values
    EnumOrderHistorySortType                 :   6 values
    OrderSendOperationType                   :   6 values

Field Types: 108 distinct types
-----------------------------------------------------------
  Top 10 most common field types:
    string               : 217 fields
    double               : 173 fields
    timestamp            :  73 fields
    int32                :  65 fields
    error                :  45 fields
    bool                 :  42 fields
    int64                :  38 fields
    uint64               :  16 fields
    uint32               :  13 fields
    ontradeorderinfo     :   5 fields

Total Fields: 816
===========================================================
```

---

## ℹ️ ความครอบคลุม

เมื่อคุณรัน inspector จะครอบคลุม:

- **ชนิดข้อความ:** 193 (ชนิดข้อความ gRPC ของ MetaRpcMT4 ทั้งหมด)
- **Enum:** 18 (ค่า enum รวม 99 ค่า)
- **ฟิลด์:** 816 ข้ามทุกชนิด
- **ชนิดของฟิลด์:** 108 ชนิด protobuf ที่แตกต่างกัน

---

## Enum ที่ใช้บ่อย

| ชื่อ Enum | คำอธิบาย | ค่า |
|-----------|-------------|--------|
| `OrderSendOperationType` | การดำเนินการสำหรับ `order_send` (`OC_OP_*`) | 6 |
| `OpenedOrderType` | การดำเนินการบนคำสั่งที่เปิดอยู่ / ประวัติ (`OO_OP_*` รวม BALANCE/CREDIT) | 8 |
| `SUB_ORDER_OPERATION_TYPE` | การดำเนินการภายในเหตุการณ์สตรีม (`SUB_OP_*`) | 6 |
| `OrderCloseDeleteMode` | ปิดคำสั่งตลาด หรือลบคำสั่ง pending (`OCD_*`) | 2 |
| `EnumOpenedOrderSortType` | โหมดเรียงลำดับสำหรับ `opened_orders` | 4 |
| `EnumOrderHistorySortType` | โหมดเรียงลำดับสำหรับ `orders_history` | 6 |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | กรอบเวลาสำหรับ `quote_history` | 9 |
| `EnumAccountTradeMode` | ประเภทบัญชี: DEMO / CONTEST / REAL | 3 |
| `EnumAccountMarginMode` | โหมดคำนวณมาร์จิ้น | 3 |
| `SP_ENUM_SYMBOL_TRADE_MODE` | สิทธิ์เทรดของสัญลักษณ์ (จาก `symbol_params_many`) | 5 |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | กลุ่มเหตุการณ์สตรีม (OrderProfit / OrderUpdate) | 2 |

ดู [เอกสารอ้างอิงการใช้งาน ENUM](ENUMS_USAGE_REFERENCE.md) ว่าเมธอดใดใช้ enum ใด

---

## คุณสมบัติ

| คุณสมบัติ | คำอธิบาย |
|---------|-------------|
| **ค้นหาโดยไม่สนตัวพิมพ์เล็กใหญ่** | `search Order` = `search order` |
| **จับคู่ฟิลด์แบบบางส่วน** | `field profit` หา `profit` และ `take_profit` |
| **จัดหมวดชนิด** | แสดงแท็ก `[Request]`, `[Reply]`, `[Data]`, `[Info]`, `[Other]` |
| **กรองตามหมวด** | `list --request`, `list --reply` |
| **ค้นหาตามชนิดของฟิลด์** | `findtype double` หาฟิลด์ double ทั้งหมด |
| **ติดตามการใช้งาน enum** | `whereenum <name>` แสดงว่า enum ถูกใช้ที่ใด |
| **ส่งออก JSON** | `export <TypeName>` ส่งออก JSON ที่มีโครงสร้าง |
| **สถิติโดยละเอียด** | `stats` แสดงตัวชี้วัดแบบครบถ้วน |
| **หมายเลขฟิลด์ protobuf** | แสดงฟิลด์ `#N` ของแต่ละฟิลด์ |
| **ข้อความข้อผิดพลาดอัจฉริยะ** | แนะนำทางเลือกเมื่อไม่พบชนิด |

---

## รายละเอียดการนำไปใช้

Protobuf Inspector ใช้ Python reflection เพื่อ:

1. ลงทะเบียนชนิด protobuf ทั้งหมดตอนเริ่มต้น
2. สร้างดัชนีในหน่วยความจำ (ชื่อฟิลด์ → ชนิด, ชนิดของฟิลด์ → ฟิลด์, enum → การใช้งาน)
3. ให้การค้นหาและค้นคืนทันที
4. ส่งออกเป็น JSON พร้อมเมทาดาทาครบถ้วน

**ไฟล์ต้นทาง:** `examples/0_common/16_protobuf_inspector.py`

**โมดูลที่สแกน:**

- `mt4_term_api_account_helper_pb2`
- `mt4_term_api_trade_stats_pb2`
- `mt4_term_api_market_info_pb2`
- `mt4_term_api_admin_pb2`
- `mt4_term_api_trading_helper_pb2`
- `mt4_term_api_subscriptions_pb2` (เหตุการณ์สตรีม)
- `mt4_term_api_connection_pb2` (การจัดการการเชื่อมต่อ)

---

## หมายเหตุทางเทคนิค

- **ไม่ต้องเชื่อมต่อ MT4** — ทำงานออฟไลน์ล้วน ๆ ตรวจสอบนิยามชนิด
- **ค้นหาทันที** — ดัชนีในหน่วยความจำเพื่อค้นคืนได้เร็ว
- **สำหรับพัฒนาเท่านั้น** — ไม่ได้ตั้งใจให้ใช้ในโปรดักชัน
- **Python reflection** — ใช้ API `DESCRIPTOR` ของ protobuf เพื่อ introspect
- **ส่งออก JSON** — เข้ากันได้กับเครื่องมือเอกสารภายนอก

---

## เมื่อใดควรใช้เครื่องมือนี้

**ใช้ inspector เมื่อ:**

- เรียนรู้โครงสร้าง MT4 gRPC API
- ดีบักข้อผิดพลาด "field not found"
- สำรวจชนิด protobuf ที่มี
- ค้นค่า enum
- หาชนิด request/response ที่ถูกต้องสำหรับการเรียก API
- ทำความเข้าใจโครงสร้างข้อความก่อนเขียนโค้ด

**อย่าใช้เพื่อ:**

- ตรวจสอบข้อมูลขณะรันไทม์ (ใช้ debugger แทน)
- โค้ดโปรดักชัน (นี่คือเครื่องมือสำหรับพัฒนา)
- ทดสอบการเชื่อมต่อ API (ใช้การเชื่อมต่อเดโมแทน)

---

## ขั้นตอนเริ่มใช้อย่างรวดเร็ว

```bash
# 1. เริ่ม inspector
cd examples
python main.py inspect

# 2. เรียกดูสิ่งที่มี
> list

# 3. ค้นหาสิ่งที่คุณต้องการ
> search Order

# 4. ตรวจสอบชนิด
> OpenedOrderInfo

# 5. ตรวจค่า enum
> enum OrderSendOperationType

# 6. หาว่าชนิดใดมีฟิลด์
> field ticket

# 7. หาฟิลด์ตามชนิด
> findtype double

# 8. ตรวจการใช้งาน enum
> whereenum OpenedOrderType

# 9. ดูสถิติโดยละเอียด
> stats

# 10. ส่งออกเป็น JSON
> export OrderSendData
```

---

## การแก้ปัญหา

**ถาม: ไม่พบชนิด**

```
> PositionInfo
[!] Type 'PositionInfo' not found
```

**ตอบ:** นั่นเป็นชื่อแบบ MT5 ซึ่งไม่มีใน MT4 ใช้ `search` กับชื่อบางส่วน
(เช่น `search Order`) เพื่อหาชนิด MT4 ที่ถูกต้อง

---

**ถาม: ชนิด `*Request`, `*Reply`, `*Data`, `*Info` ต่างกันอย่างไร?**

- `*Request` — อินพุตของเมธอด API (สิ่งที่คุณส่ง)
- `*Reply` — ซองตอบกลับแบบเต็ม (ห่อ `data` หรือ `error`)
- `*Data` — เพย์โหลดภายใน reply (เช่น `OrderSendData`, `AccountSummaryData`)
- `*Info` — เรคคอร์ดที่มีโครงสร้างภายในเพย์โหลด (เช่น `OpenedOrderInfo`, `HistoryOrderInfo`)

---

**ถาม: ฟิลด์ใดเป็น double และฟิลด์ใดเป็น int32?**

```
> findtype double    # ราคา ปริมาณ กำไร
> findtype int32     # ticket, magic number, ดัชนี
> findtype string    # สัญลักษณ์ คอมเมนต์
```

---

## สรุป

Protobuf Inspector เป็นจุดเริ่มต้นที่สะดวกเมื่อทำงานกับ MT4 gRPC API ใช้เพื่อ:

1. **ค้นพบ** ชนิดที่มีและโครงสร้างของชนิดเหล่านั้น
2. **เรียนรู้** ชื่อและชนิดของฟิลด์ในข้อความ
3. **ดีบัก** ปัญหาชื่อฟิลด์และชนิด
4. **ตรวจสอบ** ค่า enum และการใช้งาน
5. **ส่งออก** เอกสาร JSON ให้ทีมของคุณ

**จำไว้:** พิมพ์ `help` ได้ทุกเมื่อเพื่อดูเอกสารอ้างอิงคำสั่ง

---

## ขั้นตอนถัดไป

- รัน `python main.py inspect` แล้วสำรวจ
- ดู [เอกสารอ้างอิง API ของ MT4Account](../MT4Account/MT4Account.Master.Overview.md) สำหรับเอกสาร API
- ดู [เอกสารอ้างอิงการใช้งาน ENUM](ENUMS_USAGE_REFERENCE.md) สำหรับการจับคู่ enum กับเมธอด
- ดู [USERCODE_SANDBOX_GUIDE.md](USERCODE_SANDBOX_GUIDE.md) สำหรับตัวอย่างการเขียนโค้ด
