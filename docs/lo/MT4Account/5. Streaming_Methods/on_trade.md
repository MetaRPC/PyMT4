# stream ເຫດການເທຣດ

> stream async ສົດຂອງເຫດການເທຣດ — order ຖືກເປີດ, ອັບເດດ ແລະຖືກລຶບ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.on_trade(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** async generator ທີ່ສົ່ງເຫດການທຸກຄັ້ງທີ່ວົງຈອນຊີວິດຂອງ order ປ່ຽນ — ໃໝ່, ຖືກແກ້, ປິດ/ຖືກລຶບ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອຕອບສະໜອງທັນທີຕໍ່ກິດຈະກຳ order (ຕົວຕິດຕາມ, ຕົວຄັດລອກ, ແຜງຄວບຄຸມ) ແທນການສຳຫຼວດ.
* **ໃຊ້ເມື່ອໃດ.** ຕັກກະທີ່ຂັບດ້ວຍເຫດການຮອບ order. ຂັບມັນດ້ວຍ `cancellation_event`.

---

## 🎯 ຈຸດປະສົງ

* ເຫດການ order ໃໝ່ / ອັບເດດ / ຖືກລຶບ
* ປະເພດການດຳເນີນການຕໍ່ order (`SUB_OP_*`)
* ປະເພດກຸ່ມເຫດການ (ກຳໄລ ຫຼື ອັບເດດ)
* ພາບລວມບັນຊີຄຽງຄູ່ກັບແຕ່ລະເຫດການ

---

## ລາຍເຊັນ method

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OnTradeRequest {}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // ແຕ່ລະລາຍການມີ previous / current
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຢຸດ stream. |

---

## ⬆️ ຂໍ້ມູນອອກ — async generator ຂອງ `OnTradeData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ກຸ່ມເຫດການ (ກຳໄລ ຫຼື ອັບເດດ) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | order ທີ່ເປີດ/ວາງໃໝ່ |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | order ທີ່ປ່ຽນ (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | order ທີ່ປິດ / ຖືກລຶບ |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | order ທີ່ຍ້າຍໄປປະຫວັດ |

ແຕ່ລະ `OnTradeOrderInfo` ມີ `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, ແລະ `type` (`SUB_ORDER_OPERATION_TYPE`).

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ສີ່ກຸ່ມຕໍ່ເຫດການ.** `event_data` ແຍກການປ່ຽນເປັນ `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders` — ວົນສະເພາະກຸ່ມທີ່ທ່ານສົນໃຈ.
* **ອັບເດດມີກ່ອນ/ຫຼັງ.** ແຕ່ລະລາຍການໃນ `updated_orders` ມີ `.previous` ແລະ `.current` (ທັງສອງເປັນ `OnTradeOrderInfo`) — ປຽບພວກມັນເພື່ອເຫັນວ່າຫຍັງປ່ຽນແທ້ (ເຊັ່ນ SL/TP).
* **enum ການດຳເນີນການ order ຕ່າງຈາກການເທຣດ.** Streaming ໃຊ້ `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`), ບໍ່ແມ່ນ `OC_OP_*` ທີ່ [order_send](../4. Trading_Operations/order_send.md) ໃຊ້ — ການດຳເນີນການດຽວກັນ, enum ຕ່າງກັນ.
* **ສົ່ງ `cancellation_event` ສະເໝີ** ແລະເອີ້ນ `.set()` ເພື່ອຢຸດ — ເບິ່ງ [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **ບໍ່ມີເຫດການຖ້າບໍ່ມີກິດຈະກຳ.** ຖ້າບໍ່ມີການເທຣດ, ຈະບໍ່ມີຫຍັງຖືກສົ່ງ — ໃຊ້ timeout ເມື່ອຄາດວ່າຈະງຽບ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ບັນທຶກ order ໃໝ່

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[NEW] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} ທີ່ລາຄາ {o.open_price:.5f}")
```

### 2) ຕິດຕາມການປ່ຽນ SL/TP

ໃຊ້ຄູ່ `previous`/`current` ເພື່ອລາຍງານວ່າຫຍັງປ່ຽນແທ້.

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[MOD] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### 3) ເອີ້ນ callback ເມື່ອມີການປິດໃດກໍຕາມ

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ ຈຸດທີ່ຄວນລະວັງ

* **enum ຜິດ.** ການດຳເນີນການ order ຢູ່ນີ້ແມ່ນ `SUB_OP_*`, ບໍ່ແມ່ນ `OC_OP_*` — ການປະສົມພວກມັນຈະບໍ່ກົງກັນແບບງຽບ.
* **ບໍ່ຍົກເລີກ = ຮົ່ວໄຫຼຊັບພະຍາກອນ.** ຢຸດ stream ດ້ວຍ `cancellation_event` ທີ່ທ່ານເອີ້ນ `.set()` ສະເໝີ.
* **ຊ່ວງງຽບ.** ບໍ່ມີກິດຈະກຳເທຣດ → ບໍ່ມີເຫດການ; ຢ່າບລັອກຕະຫຼອດ, ໃຊ້ timeout.
* **ອັບເດດຕ້ອງປຽບກ່ອນ/ຫຼັງ.** ປຽບ `previous` ກັບ `current` ແທນການສົມມຸດວ່າຫຍັງປ່ຽນ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ຕະຫຼາດເປີດ.** ເປີດແລ້ວປິດ order 0.01 ຂະນະສະໝັກຮັບ — ຈະເຫັນໃນ `new_orders` ແລ້ວໃນ `removed_orders`.
* **ການແກ້.** ປ່ຽນ SL ຂອງ order ແລະຢືນຢັນວ່າມັນປາກົດໃນ `updated_orders` ພ້ອມ `previous`/`current` ຕ່າງກັນ.
* **ຢຸດຢ່າງສະອາດ.** `cancellation_event.set()` ຈົບ `async for` ໂດຍບໍ່ປະ task ຄ້າງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [stream tick ຂອງ symbol](on_symbol_tick.md)
* [stream ກຳໄລ order ທີ່ເປີດຢູ່](on_opened_orders_profit.md)
* [ສົ່ງ order](../4. Trading_Operations/order_send.md)
* [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ກັບໄປທີ່:** [method Streaming — ພາບລວມ](Streaming_Methods.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
