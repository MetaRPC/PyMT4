# ສົ່ງ order

> ສົ່ງ order ຕະຫຼາດ ຫຼື pending — ຈຸດເຂົ້າລະດັບຕ່ຳສຳລັບການເປີດການເທຣດ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.order_send(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ເປີດ order ຕະຫຼາດ ຫຼື ວາງ pending order, ພ້ອມ SL/TP, comment ແລະ magic ແບບເລືອກໄດ້.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ຄວບຄຸມທຸກຟິວຂອງ order ໄດ້ເຕັມທີ່ໃນລະດັບຕ່ຳສຸດ.
* **ໃຊ້ເມື່ອໃດ.** ເມື່ອທ່ານຕ້ອງການຄວບຄຸມແບບດິບ. ສຳລັບ SL/TP ຕາມ pips, ການປັບຄ່າໃຫ້ຖືກຕ້ອງ ແລະ ການຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ, ໃຊ້ MT4Sugar (`buy_market`, `buy_limit`, …) ທີ່ຫໍ່ອັນນີ້.

---

## 🎯 ຈຸດປະສົງ

* ເປີດ order ຕະຫຼາດ (BUY / SELL)
* ວາງ pending order (LIMIT / STOP)
* ຕິດ SL / TP, comment ແລະ magic number
* ຕັ້ງ slippage ແລະ ເວລາໝົດອາຍຸຂອງ pending order

---

## ລາຍເຊັນ method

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

**ຂໍ້ຄວາມ request:**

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

**ຂໍ້ຄວາມ payload:**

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

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `symbol` | `str` | ຊື່ສັນຍາລັກ. |
| `operation_type` | `OrderSendOperationType` | ຊື້/ຂາຍ, ຕະຫຼາດ ຫຼື pending (ເບິ່ງ enum). |
| `volume` | `float` | Lots. |
| `price` | float, ເລືອກໄດ້ | ລາຄາເຂົ້າ — **ຈຳເປັນສຳລັບ pending order**; ສຳລັບ order ຕະຫຼາດ ສາມາດບໍ່ສົ່ງໄດ້. |
| `slippage` | int, ເລືອກໄດ້ | Slippage ສູງສຸດເປັນ points (order ຕະຫຼາດ). |
| `stoploss` | float, ເລືອກໄດ້ | ລາຄາ stop-loss (0 / ບໍ່ສົ່ງ ເພື່ອບໍ່ຕັ້ງ). |
| `takeprofit` | float, ເລືອກໄດ້ | ລາຄາ take-profit (0 / ບໍ່ສົ່ງ ເພື່ອບໍ່ຕັ້ງ). |
| `comment` | str, ເລືອກໄດ້ | Comment ຂອງ order. |
| `magic_number` | int, ເລືອກໄດ້ | ລະຫັດ Expert/magic ເພື່ອຕິດປ້າຍ order. |
| `expiration` | datetime, ເລືອກໄດ້ | ເວລາໝົດອາຍຸສຳລັບ pending order. |
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OrderSendData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ຂອງ order ໃໝ່ |
| `volume` | `float` | ປະລິມານທີ່ fill/ວາງແລ້ວ |
| `price` | `float` | ລາຄາ fill (ຕະຫຼາດ) ຫຼື ລາຄາ pending |
| `open_time` / `open_time_utc` | `datetime` | ເວລາເປີດ/ວາງ (ເຊີບເວີ / UTC) |

> ເມື່ອລົ້ມເຫຼວ ການເອີ້ນຈະ raise `ApiExceptionMT4` — ກວດ `e.error.mql_error_int_code` / `e.error.mql_error_description` (ເບິ່ງ [ເອກະສານອ້າງອີງ return code](../../All_Guides/RETURN_CODES_REFERENCE.md)).

---

## 🧱 Enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `OrderSendOperationType` — ຂໍ້ມູນເຂົ້າ `operation_type`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | ຊື້ຕະຫຼາດ |
| `OC_OP_SELL` | 1 | ຂາຍຕະຫຼາດ |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (pending, ຕ່ຳກວ່າລາຄາ) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (pending, ສູງກວ່າລາຄາ) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (pending, ສູງກວ່າລາຄາ) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (pending, ຕ່ຳກວ່າລາຄາ) |

> ເຂົ້າເຖິງຜ່ານ `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ຕະຫຼາດ ກັບ pending.** `OC_OP_BUY`/`OC_OP_SELL` fill ທັນທີ (`price` ເລືອກໄດ້); ຮູບແບບ `*LIMIT`/`*STOP` ແມ່ນ pending ແລະ **ຕ້ອງມີ** `price`.
* **ລາຄາ SL/TP ແບບສົມບູນ.** `stoploss`/`takeprofit` ແມ່ນລາຄາ, ບໍ່ແມ່ນໄລຍະ pip. ປະຕິບັດຕາມ `TradeStopsLevel` ຂອງສັນຍາລັກ ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) ບໍ່ດັ່ງນັ້ນຈະໄດ້ `ERR_INVALID_STOPS` (130).
* **ປັບຄ່າກ່ອນ.** ປັດ `volume` ຕາມ `VolumeStep` ແລະ ລາຄາຕາມ `Digits`; MT4Sugar ເຮັດອັດຕະໂນມັດ.
* **ຕິດປ້າຍດ້ວຍ `magic_number`.** ນີ້ແມ່ນວິທີທີ່ທ່ານລະບຸ order "ຂອງຂ້ອຍ" ໃນ [opened_orders](../2. Orders_History/opened_orders.md) ພາຍຫຼັງ.
* **ສົ່ງຄືນ ticket** ເມື່ອສຳເລັດ — ບໍ່ມີ `returned_code` ແບບຕົວເລກ (ນັ້ນແມ່ນ MT5); ຂໍ້ຜິດພາດແມ່ນ exception.

---

## 🔗 ຕົວຢ່າງການໃຊ້

> ⚠️ ຕົວຢ່າງເຫຼົ່ານີ້ວາງ **order ຈິງໃນບັນຊີທີ່ເຊື່ອມຕໍ່ (ສາທິດ)**. ໃຊ້ 0.01 lots ແລະ ລ້າງອອກ.

### 1) ເປີດ BUY ຕະຫຼາດ

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"ເປີດແລ້ວ #{res.ticket} {res.volume} lot @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL ຕະຫຼາດ ພ້ອມ SL/TP, comment ແລະ magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # 20 pips ເທິງສຳລັບຂາຍ
    tp = round(q.bid - 0.0030, 5)   # 30 pips ລຸ່ມ
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="ຂາຍສາທິດ", magic_number=777,
    )
    print(f"ເປີດແລ້ວ #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) ວາງ BUY LIMIT ຕ່ຳກວ່າຕະຫຼາດ

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # 30 pips ຕ່ຳກວ່າ ask ປັດຈຸບັນ
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"ວາງ BUY LIMIT ແລ້ວ #{res.ticket} @ {price}")
    return res.ticket
```

### 4) ສົ່ງແບບທົນທານ ພ້ອມຈັດການຂໍ້ຜິດພາດ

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
            print("ເງິນບໍ່ພຽງພໍ")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP ໃກ້ລາຄາເກີນໄປ")
        else:
            print(f"ຖືກປະຕິເສດ: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **Pending order ຕ້ອງມີ `price`.** ຖ້າບໍ່ສົ່ງສຳລັບ order `*LIMIT`/`*STOP` ຈະລົ້ມເຫຼວ.
* **SL/TP ແມ່ນລາຄາ.** ແລະ ຕ້ອງປະຕິບັດຕາມ `TradeStopsLevel` — stop ທີ່ໃກ້ເກີນໄປ raise `ERR_INVALID_STOPS` (130).
* **Volume/ລາຄາຍັງບໍ່ໄດ້ປັບ.** ຄ່າທີ່ບໍ່ຕາມ step/digits ຂອງ broker ຈະຖືກປະຕິເສດ (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **ການປະຕິເສດແມ່ນ exception**, ບໍ່ແມ່ນ return code — ຫໍ່ການເອີ້ນເທຣດດ້ວຍ `try/except ApiExceptionMT4` ສະເໝີ.
* **ລ້າງບັນຊີສາທິດ.** ປິດສິ່ງທີ່ທ່ານເປີດດ້ວຍ [order_close_delete](order_close_delete.md).

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງສຳເລັດ (ສາທິດ).** BUY ຕະຫຼາດ 0.01 ສົ່ງຄືນ `ticket` ເປັນບວກ; ticket ປາກົດໃນ [opened_orders](../2. Orders_History/opened_orders.md).
* **ວົງຈອນເຕັມ.** ເປີດແລ້ວ [order_close_delete](order_close_delete.md) ticket; ມັນອອກຈາກ `opened_orders`.
* **ເສັ້ນທາງລົ້ມເຫຼວ.** ສົ່ງ volume ໃຫຍ່ເກີນ ແລະ ຢືນຢັນ `ApiExceptionMT4` ພ້ອມ `mql_error_int_code` ທີ່ສົມເຫດສົມຜົນ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ແກ້ໄຂ order](order_modify.md)
* [ປິດ / ລຶບ order](order_close_delete.md)
* [ປິດ order ດ້ວຍ order ກົງກັນຂ້າມ](order_close_by.md)
* [Order ທີ່ເປີດຢູ່](../2. Orders_History/opened_orders.md)

* **ກັບໄປທີ່:** [ການດຳເນີນການເທຣດ — ພາບລວມ](Trading_Operations.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
