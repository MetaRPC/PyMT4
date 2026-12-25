# stream ກຳໄລ order ທີ່ເປີດຢູ່

> ticker P/L ສົດສຳລັບ order ທີ່ເປີດຢູ່, ສົ່ງຕາມ timer — ພ້ອມພາບລວມບັນຊີ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.on_opened_orders_profit(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** ທຸກ `timer_period_milliseconds` ມັນສົ່ງ P/L ລອຍປັດຈຸບັນຂອງແຕ່ລະ order ທີ່ເປີດຢູ່.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** P/L ລອຍແບບເວລາຈິງໂດຍບໍ່ຕ້ອງສຳຫຼວດ — ແຜງຄວາມສ່ຽງ, ຕັກກະ trailing/ອອກ.
* **ໃຊ້ເມື່ອໃດ.** ຕິດຕາມ P/L ສົດ ແລະອັດຕະໂນມັດເປົ້າໝາຍກຳໄລ. ຂັບມັນດ້ວຍ `cancellation_event`.

---

## 🎯 ຈຸດປະສົງ

* ກຳໄລສົດຕໍ່ order
* ຄວບຄຸມໄລຍະການສົ່ງ
* ພາບລວມບັນຊີຄຽງຄູ່ກັບແຕ່ລະອັບເດດ

---

## ລາຍເຊັນ method

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | ຄວາມຖີ່ທີ່ສົ່ງອັບເດດ. ຄ່າເລີ່ມຕົ້ນ 1000. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຢຸດ stream. |

---

## ⬆️ ຂໍ້ມູນອອກ — async generator ຂອງ `OnOpenedOrdersProfitData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ກຸ່ມເຫດການ |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | order ທີ່ເປີດຢູ່ພ້ອມ P/L ສົດ |

ແຕ່ລະ `OnOpenedOrdersProfitOrderInfo` ມີ `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, ແລະ `type` (`SUB_ORDER_OPERATION_TYPE`).

---

## 🧱 enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — ຟິວ `type`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `OrderProfit` | 0 | ກຸ່ມອັບເດດກຳໄລ |
| `OrderUpdate` | 1 | ການປ່ຽນແປງວົງຈອນຊີວິດຂອງ order |

### `SUB_ORDER_OPERATION_TYPE` — `type` ຂອງ order

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | ຊື້ຕະຫຼາດ |
| `SUB_OP_SELL` | 1 | ຂາຍຕະຫຼາດ |
| `SUB_OP_BUYLIMIT` | 2 | ຊື້ limit |
| `SUB_OP_SELLLIMIT` | 3 | ຂາຍ limit |
| `SUB_OP_BUYSTOP` | 4 | ຊື້ stop |
| `SUB_OP_SELLSTOP` | 5 | ຂາຍ stop |

> ເຂົ້າເຖິງຜ່ານ `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` ແລະ
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ຟິວກຳໄລແມ່ນ `order_profit`** (ບໍ່ແມ່ນ `profit`) ໃນລາຍການເຫຼົ່ານີ້.
* **ຂັບດ້ວຍ timer.** ອັບເດດມາຕາມ `timer_period_milliseconds`, ບໍ່ຂຶ້ນກັບ tick — ຈຶ່ງໄດ້ອັບເດດ P/L ແມ່ນແຕ່ລະຫວ່າງການປ່ຽນລາຄາ.
* **enum ການດຳເນີນການດຽວກັນກັບ [on_trade](on_trade.md).** `type` ຂອງ order ແມ່ນ `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`).
* **ເຮັດວຽກເມື່ອຕະຫຼາດປິດ** (ມັນປະເມີນຄ່າ order ປັດຈຸບັນຕາມ timer), ແຕ່ P/L ຈະບໍ່ປ່ຽນຖ້າບໍ່ມີການປ່ຽນລາຄາ.
* **ສົ່ງ `cancellation_event` ສະເໝີ** ແລະເອີ້ນ `.set()` ເພື່ອຢຸດ — ເບິ່ງ [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) P/L ສົດຕໍ່ order

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### 2) ແຈ້ງເຕືອນເມື່ອຂາດທຶນລອຍລວມ

ຢຸດ ແລະແຈ້ງເຕືອນເມື່ອ P/L ລອຍລວມຂ້າມຂີດຈຳກັດ.

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"ລອຍ: {total:+.2f}")
        if total <= max_loss:
            print(f"[ALERT] ລອຍ {total:.2f} <= {max_loss} — ຫຼຸດຄວາມສ່ຽງ!")
            cancel.set()
            break
```

### 3) ປິດ order ເມື່ອຮອດເປົ້າໝາຍກຳໄລ

ຕິດຕາມ stream ແລະປິດ ticket ເມື່ອກຳໄລຮອດເປົ້າໝາຍ.

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} ຮອດ {target:.2f} -> ປິດແລ້ວ")
                cancel.set()
                return
```

---

## ⚠️ ຈຸດທີ່ຄວນລະວັງ

* **ຟິວແມ່ນ `order_profit`.** ບໍ່ແມ່ນ `profit` — `AttributeError` ທີ່ພົບເລື້ອຍ.
* **ບໍ່ຍົກເລີກ = ຮົ່ວໄຫຼຊັບພະຍາກອນ.** ຢຸດດ້ວຍ `cancellation_event` ທີ່ທ່ານເອີ້ນ `.set()`.
* **ເຮັດວຽກໃນວົງຈອນ.** ການປິດ/ແກ້ຈາກໃນ stream ເຮັດໄດ້, ແຕ່ໃຫ້ວຽກຕໍ່ tick ເບົາ.
* **ບັນຊີບໍ່ມີ order ເປີດ.** ເມື່ອບໍ່ມີຫຍັງເປີດ, `opened_orders_with_profit_updated` ຈະວ່າງ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ມີ order ເປີດຢູ່.** ແຕ່ລະອັບເດດລະບຸ ticket ທີ່ເປີດຢູ່; `order_profit` ປ່ຽນຕາມລາຄາ.
* **ຍອດລວມ.** ຜົນບວກ `order_profit` ປະມານເທົ່າກັບ `equity − balance` ຈາກ [account_summary](../1. Account_Information/account_summary.md).
* **ຢຸດຢ່າງສະອາດ.** `cancellation_event.set()` ຈົບວົງຈອນໂດຍບໍ່ປະ task ຄ້າງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [stream ticket ຂອງ order ທີ່ເປີດຢູ່](on_opened_orders_tickets.md)
* [stream ເຫດການເທຣດ](on_trade.md)
* [ສະຫຼຸບບັນຊີ](../1. Account_Information/account_summary.md)
* [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ກັບໄປທີ່:** [method Streaming — ພາບລວມ](Streaming_Methods.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
