# ส่งคำสั่ง

> ส่งคำสั่งตลาดหรือคำสั่ง pending — จุดเข้า API ระดับล่างสำหรับเปิดการเทรด

**ข้อมูล API:**

* **API ระดับล่าง:** `MT4Account.order_send(...)` (กำหนดใน `package/MetaRpcMT4/mt4_account.py`)
* **บริการ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 สรุปสั้นๆ

* **สิ่งนี้คือ** เปิดคำสั่งตลาดหรือวางคำสั่ง pending พร้อม SL/TP คอมเมนต์ และ magic ได้ตามต้องการ
* **ทำไมจึงต้องใช้** ควบคุมทุกฟิลด์ของคำสั่งได้อย่างเต็มที่ในระดับต่ำสุด
* **เมื่อใดควรใช้** เมื่อต้องการควบคุมแบบดิบ หากต้องการ SL/TP ตาม pips การทำให้ค่าเป็นมาตรฐาน และการคำนวณขนาดตามความเสี่ยง ให้ใช้ MT4Sugar (`buy_market`, `buy_limit`, …) ซึ่งห่อเมธอดนี้ไว้

---

## 🎯 วัตถุประสงค์

* เปิดคำสั่งตลาด (BUY / SELL)
* วางคำสั่ง pending (LIMIT / STOP)
* แนบ SL / TP คอมเมนต์ และ magic number
* ตั้งค่าสลิปเพจและวันหมดอายุของคำสั่ง pending

---

## ลายเซ็นเมธอด

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ข้อความคำขอ:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**ข้อความ Payload:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 อินพุต

| พารามิเตอร์ | ชนิด | คำอธิบาย |
|-----------|------|-------------|
| `symbol` | `str` | ชื่อสัญลักษณ์ |
| `operation_type` | `OrderSendOperationType` | ซื้อ/ขาย ตลาดหรือ pending (ดู enum) |
| `volume` | `float` | ล็อต |
| `price` | float, ไม่บังคับ | ราคาเข้า — **จำเป็นสำหรับคำสั่ง pending**; สำหรับคำสั่งตลาดสามารถละได้ |
| `slippage` | int, ไม่บังคับ | สลิปเพจสูงสุดเป็น points (คำสั่งตลาด) |
| `stoploss` | float, ไม่บังคับ | ราคา stop-loss (0 / ละไว้หากไม่ต้องการ) |
| `takeprofit` | float, ไม่บังคับ | ราคา take-profit (0 / ละไว้หากไม่ต้องการ) |
| `comment` | str, ไม่บังคับ | คอมเมนต์ของคำสั่ง |
| `magic_number` | int, ไม่บังคับ | รหัส Expert/magic สำหรับติดป้ายคำสั่ง |
| `expiration` | datetime, ไม่บังคับ | วันหมดอายุของคำสั่ง pending |
| `deadline` | datetime, ไม่บังคับ | deadline แบบสัมบูรณ์ตาม UTC สำหรับการเรียก gRPC |
| `cancellation_event` | asyncio.Event, ไม่บังคับ | ตั้งค่าเพื่อยกเลิกคำขอ |

---

## ⬆️ เอาต์พุต — `OrderSendData`

| ฟิลด์ | ชนิด Python | คำอธิบาย |
|-------|-------------|-------------|
| `ticket` | `int` | ticket ของคำสั่งใหม่ |
| `volume` | `float` | ปริมาณที่ fill / ที่วาง |
| `price` | `float` | ราคา fill (ตลาด) หรือราคา pending |
| `open_time` / `open_time_utc` | `datetime` | เวลาเปิด/วางคำสั่ง (เซิร์ฟเวอร์ / UTC) |

> เมื่อล้มเหลว การเรียกจะยก `ApiExceptionMT4` — ตรวจ `e.error.mql_error_int_code` / `e.error.mql_error_description` (ดู [อ้างอิงรหัสผลลัพธ์](../../All_Guides/RETURN_CODES_REFERENCE.md))

---

## 🧱 enum ที่เกี่ยวข้อง (จาก proto)

### `OrderSendOperationType` — อินพุต `operation_type`

| ค่าคงที่ | ค่า | ความหมาย |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | ซื้อตลาด |
| `OC_OP_SELL` | 1 | ขายตลาด |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending ต่ำกว่าราคา) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending สูงกว่าราคา) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending สูงกว่าราคา) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending ต่ำกว่าราคา) |

> เข้าถึงผ่าน `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`

---

## 🧩 หมายเหตุและเคล็ดลับ

* **ตลาดเทียบกับ pending** `OC_OP_BUY`/`OC_OP_SELL` fill ทันที (ราคาไม่บังคับ); ตัวแปร `*LIMIT`/`*STOP` เป็น pending และ **ต้องมี** `price`
* **ราคา SL/TP แบบสัมบูรณ์** `stoploss`/`takeprofit` เป็นราคา ไม่ใช่ระยะเป็น pips ต้องเคารพ `TradeStopsLevel` ของสัญลักษณ์ ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) มิฉะนั้นจะได้ `ERR_INVALID_STOPS` (130)
* **ทำให้ค่าเป็นมาตรฐานก่อน** ปัด `volume` ให้ตรง `VolumeStep` และปัดราคาให้ตรง `Digits`; MT4Sugar ทำให้อัตโนมัติ
* **ติดป้ายด้วย `magic_number`** นี่คือวิธีระบุคำสั่ง "ของฉัน" ในภายหลังที่ [opened_orders](../2. Orders_History/opened_orders.md)
* **ส่งกลับ ticket** เมื่อสำเร็จ — ไม่มี `returned_code` แบบตัวเลข (นั่นเป็นของ MT5); ข้อผิดพลาดเป็น exception

---

## 🔗 ตัวอย่างการใช้งาน

> ⚠️ ตัวอย่างเหล่านี้วาง **คำสั่งจริงบนบัญชี (เดโม) ที่เชื่อมต่ออยู่** ใช้ 0.01 ล็อต และเก็บกวาดหลังเสร็จ

### 1) เปิด BUY ตลาด

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"เปิดแล้ว #{res.ticket} {res.volume} ล็อต @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL ตลาดพร้อม SL/TP คอมเมนต์ และ magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # สูงกว่า 20 pips สำหรับฝั่งขาย
    tp = round(q.bid - 0.0030, 5)   # ต่ำกว่า 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="demo sell", magic_number=777,
    )
    print(f"เปิดแล้ว #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) วาง BUY LIMIT ใต้ตลาด

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # ต่ำกว่า ask ปัจจุบัน 30 pips
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"วาง BUY LIMIT แล้ว #{res.ticket} @ {price}")
    return res.ticket
```

### 4) ส่งคำสั่งแบบทนทานพร้อมจัดการข้อผิดพลาด

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("เงินไม่พอ")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP ใกล้ราคาเกินไป")
        else:
            print(f"ถูกปฏิเสธ: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ ข้อควรระวัง

* **คำสั่ง pending ต้องมี `price`** การละไว้สำหรับคำสั่ง `*LIMIT`/`*STOP` จะล้มเหลว
* **SL/TP เป็นราคา** และต้องเคารพ `TradeStopsLevel` — สต็อปที่ใกล้เกินไปจะยก `ERR_INVALID_STOPS` (130)
* **volume/price ที่ยังไม่ทำให้เป็นมาตรฐาน** ค่าที่ไม่ตรง step/digits ของโบรกเกอร์จะถูกปฏิเสธ (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129)
* **การถูกปฏิเสธเป็น exception** ไม่ใช่รหัสส่งกลับ — ห่อการเรียกเทรดด้วย `try/except ApiExceptionMT4` เสมอ
* **เก็บกวาดเดโม** ปิดสิ่งที่เปิดด้วย [order_close_delete](order_close_delete.md)

---

## 🧪 ข้อเสนอแนะในการทดสอบ

* **เส้นทางปกติ (เดโม)** BUY ตลาด 0.01 ส่งกลับ `ticket` ที่เป็นบวก; ticket ปรากฏใน [opened_orders](../2. Orders_History/opened_orders.md)
* **เปิดแล้วปิด.** เปิดคำสั่ง แล้วปิดด้วย [order_close_delete](order_close_delete.md); ticket จะออกจาก `opened_orders`
* **เส้นทางล้มเหลว** ส่ง volume ที่ใหญ่เกิน แล้วยืนยันว่าได้ `ApiExceptionMT4` พร้อม `mql_error_int_code` ที่สมเหตุสมผล

---

## 📚 ดูเพิ่มเติม

* [แก้ไขคำสั่ง](order_modify.md)
* [ปิด / ลบคำสั่ง](order_close_delete.md)
* [ปิดคำสั่งด้วยคำสั่งตรงข้าม](order_close_by.md)
* [คำสั่งที่เปิดอยู่](../2. Orders_History/opened_orders.md)

* **กลับไปที่:** [การดำเนินการเทรด — ภาพรวม](Trading_Operations.Overview.md) · [MT4Account — ภาพรวมหลัก](../MT4Account.Master.Overview.md)
