# คู่มืออ้างอิงการใช้ ENUM - MT4Account (Python)

> ตารางค้นหาว่าเมธอดระดับล่างของ MT4Account แต่ละตัวมี ENUM หรือไม่
> ชื่อเมธอด ชื่อ enum และจำนวนค่าด้านล่างทั้งหมดนำมาจากนิยาม protobuf
> ของ `MetaRpcMT4` โดยตรง

---

## ✅ สถิติสรุป

| กลุ่มเมธอด | มี ENUM | รวม | ร้อยละ |
|--------------|------------|-------|------------|
| **ข้อมูลบัญชี** | 1 | 1 | 100% |
| **คำสั่งและประวัติ** | 2 | 3 | 67% |
| **สัญลักษณ์และราคา** | 2 | 6 | 33% |
| **การดำเนินการเทรด** | 2 | 4 | 50% |
| **เมธอดสตรีมมิง** | 2 | 4 | 50% |
| **รวมทั้งหมด** | **9** | **18** | **50%** |

> MT4 มีรายการคำสั่งชุดเดียว (ไม่มีการแยก positions/deals แบบใน MT5) และ
> ไม่มี Depth-of-Market, `order_check` หรือเมธอด `order_calc_*` — สิ่งเหล่านั้นมีเฉพาะใน MT5

---

## 👤 1. ข้อมูลบัญชี (1 เมธอด)

### 1/1 เมธอดใช้ ENUM (100%)

| เมธอด | จำนวน ENUM | คำอธิบาย | ENUM ขาเข้า | ENUM ขาออก |
|--------|-------------|-------------|-------------|--------------|
| **account_summary** | **[In: 0, Out: 2]**<br>รวม: 2 ENUM | ดึงข้อมูลบัญชีทั้งหมดในการเรียกครั้งเดียว (แนะนำ) | - | `EnumAccountTradeMode` (3 ค่า) - ประเภทบัญชี: DEMO, CONTEST, REAL<br>`EnumAccountMarginMode` (3 ค่า) - โหมดคำนวณมาร์จิ้น |

---

## 📋 2. คำสั่งและประวัติ (3 เมธอด)

### 2/3 เมธอดใช้ ENUM (67%)

| เมธอด | จำนวน ENUM | คำอธิบาย | ENUM ขาเข้า | ENUM ขาออก |
|--------|-------------|-------------|-------------|--------------|
| **opened_orders** | **[In: 1, Out: 1]**<br>รวม: 2 ENUM | ดึงคำสั่งที่เปิดอยู่ทั้งหมด (ตลาด + pending) | `EnumOpenedOrderSortType` (4 ค่า) - โหมดเรียงลำดับ | `OpenedOrderType` (8 ค่า) - การดำเนินการของคำสั่ง: BUY, SELL, BUYLIMIT, SELLLIMIT, BUYSTOP, SELLSTOP, BALANCE, CREDIT |
| **opened_orders_tickets** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | ดึงเฉพาะหมายเลข ticket (น้ำหนักเบา) | - | - |
| **orders_history** | **[In: 1, Out: 1]**<br>รวม: 2 ENUM | ดึงคำสั่งในประวัติ (ที่ปิดแล้ว) พร้อมการแบ่งหน้า | `EnumOrderHistorySortType` (6 ค่า) - โหมดเรียงลำดับ | `OpenedOrderType` (8 ค่า) - ประเภทการดำเนินการของคำสั่ง |

---

## 📊 3. สัญลักษณ์และราคา (6 เมธอด)

### 2/6 เมธอดใช้ ENUM (33%)

| เมธอด | จำนวน ENUM | คำอธิบาย | ENUM ขาเข้า | ENUM ขาออก |
|--------|-------------|-------------|-------------|--------------|
| **symbols** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | แสดงสัญลักษณ์ทั้งหมดที่มีในบัญชี | - | - |
| **quote** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | ดึงราคาของสัญลักษณ์เดียว (Bid/Ask) | - | - |
| **quote_many** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | ดึงราคาของหลายสัญลักษณ์พร้อมกัน | - | - |
| **quote_history** | **[In: 1, Out: 0]**<br>รวม: 1 ENUM (9 ค่า) | ดึงประวัติแท่ง OHLC ของสัญลักษณ์ | `ENUM_QUOTE_HISTORY_TIMEFRAME` (9 ค่า) - กรอบเวลา: QH_PERIOD_M1…MN1 | - |
| **symbol_params_many** | **[In: 0, Out: 3]**<br>รวม: 3 ENUM | ดึงพารามิเตอร์โดยละเอียดของหลายสัญลักษณ์ | - | **3 ENUM ใน SymbolParamsManyInfo:**<br>`SP_ENUM_TRADE_CALC_MODE` (3 ค่า) - โหมดคำนวณมาร์จิ้น<br>`SP_ENUM_SYMBOL_TRADE_MODE` (5 ค่า) - สิทธิ์การเทรด<br>`SP_ENUM_SYMBOL_TRADE_EXECUTION` (4 ค่า) - โหมดการดำเนินการ |
| **tick_value_with_size** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | ดึงมูลค่า tick / ขนาด tick / ขนาดสัญญา | - | - |

---

## 💰 4. การดำเนินการเทรด (4 เมธอด)

### 2/4 เมธอดใช้ ENUM (50%)

| เมธอด | จำนวน ENUM | คำอธิบาย | ENUM ขาเข้า | ENUM ขาออก |
|--------|-------------|-------------|-------------|--------------|
| **order_send** | **[In: 1, Out: 0]**<br>รวม: 1 ENUM (6 ค่า) | ส่งคำสั่งตลาดหรือคำสั่ง pending | `OrderSendOperationType` (6 ค่า) - การดำเนินการ: OC_OP_BUY, OC_OP_SELL, OC_OP_BUYLIMIT, OC_OP_SELLLIMIT, OC_OP_BUYSTOP, OC_OP_SELLSTOP | - |
| **order_modify** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | แก้ไข SL/TP/ราคาของคำสั่งที่มีอยู่ | - | - |
| **order_close_delete** | **[In: 0, Out: 1]**<br>รวม: 1 ENUM (2 ค่า) | ปิดคำสั่งตลาดหรือลบคำสั่ง pending | - | `OrderCloseDeleteMode` (2 ค่า): OCD_MARKET_ORDER, OCD_PENDING_ORDER |
| **order_close_by** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | ปิดคำสั่งด้วยคำสั่งฝั่งตรงข้าม | - | - |

---

## 📡 5. เมธอดสตรีมมิง (4 เมธอด)

### 2/4 เมธอดใช้ ENUM (50%)

| เมธอด | จำนวน ENUM | คำอธิบาย | ENUM ขาเข้า | ENUM ขาออก |
|--------|-------------|-------------|-------------|--------------|
| **on_symbol_tick** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | สตรีมข้อมูล tick (การอัปเดต Bid/Ask) | - | - |
| **on_trade** | **[In: 0, Out: 2]**<br>รวม: 2 ENUM | สตรีมเหตุการณ์การเทรด (คำสั่งใหม่/ที่อัปเดต) | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 ค่า) - กลุ่มเหตุการณ์: OrderProfit, OrderUpdate<br>`SUB_ORDER_OPERATION_TYPE` (6 ค่า) - การดำเนินการของคำสั่งใน payload ของเหตุการณ์ |
| **on_opened_orders_tickets** | **[In: 0, Out: 0]**<br>รวม: 0 ENUM | สตรีมการเปลี่ยนแปลงรายการ ticket | - | - |
| **on_opened_orders_profit** | **[In: 0, Out: 2]**<br>รวม: 2 ENUM | สตรีมการอัปเดตกำไร/ขาดทุนของคำสั่งที่เปิดอยู่ | - | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` (2 ค่า) - กลุ่มเหตุการณ์<br>`SUB_ORDER_OPERATION_TYPE` (6 ค่า) - การดำเนินการของคำสั่งใน payload |

---

## 🗂 ประเภท ENUM ทั้งหมดโดยสังเขป

| ENUM | ค่า | โมดูล | ใช้โดย |
|------|--------|--------|---------|
| `EnumAccountTradeMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumAccountMarginMode` | 3 | `account_helper_pb2` | account_summary (out) |
| `EnumOpenedOrderSortType` | 4 | `account_helper_pb2` | opened_orders (in) |
| `EnumOrderHistorySortType` | 6 | `account_helper_pb2` | orders_history (in) |
| `OpenedOrderType` | 8 | `account_helper_pb2` | opened_orders, orders_history (out) |
| `SP_ENUM_TRADE_CALC_MODE` | 3 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_MODE` | 5 | `account_helper_pb2` | symbol_params_many (out) |
| `SP_ENUM_SYMBOL_TRADE_EXECUTION` | 4 | `account_helper_pb2` | symbol_params_many (out) |
| `OrderSendOperationType` | 6 | `trading_helper_pb2` | order_send (in) |
| `OrderCloseDeleteMode` | 2 | `trading_helper_pb2` | order_close_delete (out) |
| `ENUM_QUOTE_HISTORY_TIMEFRAME` | 9 | `market_info_pb2` | quote_history (in) |
| `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | 2 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |
| `SUB_ORDER_OPERATION_TYPE` | 6 | `subscriptions_pb2` | on_trade, on_opened_orders_profit (out) |

---

## หมายเหตุสำคัญ

### การเข้าถึง ENUM ใน Python

Python เข้าถึง ENUM ผ่านโมดูล protobuf `mt4_term_api_*`:

**ถูกต้อง:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# ใช้ค่า ENUM
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2
sort = account_helper_pb2.EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC
```

**ไม่ถูกต้อง:**
```python
OC_OP_BUY  # NameError: name 'OC_OP_BUY' is not defined
```

### กรณีพิเศษ

**1. enum การดำเนินการของคำสั่งมีสามแบบ**
`OrderSendOperationType` (`OC_OP_*` ใช้เพื่อ *ส่ง* คำสั่ง), `OpenedOrderType`
(`OO_OP_*` ประเภทที่รายงานกลับบนคำสั่งที่เปิดอยู่/ในประวัติ) และ
`SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*` ใช้ภายในเหตุการณ์สตรีมมิง) อธิบาย
การดำเนินการหกแบบเดียวกัน แต่เป็นประเภท enum คนละชุด — อย่าผสมชื่อค่าระหว่างกัน
`OpenedOrderType` มีรายการเพิ่มอีกสองรายการที่ไม่ใช่การเทรด คือ `OO_OP_BALANCE` และ
`OO_OP_CREDIT` ใช้กับบันทึกประวัติยอดคงเหลือ/เครดิต

**2. รหัสที่ส่งกลับไม่ใช่ ENUM**
รหัสผลลัพธ์/ข้อผิดพลาดของการดำเนินการเทรดเป็นจำนวนเต็มธรรมดา ไม่ใช่ enum ที่มีชนิด ดู
[คู่มืออ้างอิงรหัสผลลัพธ์](RETURN_CODES_REFERENCE.md)

---

## ดูเพิ่มเติม

- [MT4Account — คู่มืออ้างอิง API](../MT4Account/MT4Account.Master.Overview.md)
- [คู่มืออ้างอิงรหัสผลลัพธ์](RETURN_CODES_REFERENCE.md)
- [เริ่มต้นใช้งาน](GETTING_STARTED.md)
