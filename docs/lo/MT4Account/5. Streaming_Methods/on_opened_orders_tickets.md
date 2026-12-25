# stream ticket ຂອງ order ທີ່ເປີດຢູ່

> stream ເປັນໄລຍະຂອງລາຍການ ticket ສົດທີ່ເປີດຢູ່ — position ແລະ pending order.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.on_opened_orders_tickets(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 ຈຸດສຳຄັນ

* **ມັນແມ່ນຫຍັງ.** heartbeat ນ້ຳໜັກເບົາ: ທຸກ `pull_interval_milliseconds` ມັນສົ່ງລາຍການ ticket ປັດຈຸບັນຂອງ position ທີ່ເປີດຢູ່ ແລະ pending order.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ການຕິດຕາມແບບປະຫຍັດວ່າ "ມີຫຍັງເປີດຢູ່ຕອນນີ້?" ໂດຍບໍ່ດຶງລາຍລະອຽດ order ເຕັມ.
* **ໃຊ້ເມື່ອໃດ.** ກວດຈັບການປ່ຽນແປງ ແລະສະຖານະຍັງເຮັດວຽກ. ສຳລັບລາຍລະອຽດເຕັມ ໃຫ້ດຶງ [opened_orders](../2. Orders_History/opened_orders.md) ເມື່ອມີສິ່ງປ່ຽນ.

---

## 🎯 ຈຸດປະສົງ

* ລາຍການ ticket ແຍກລະຫວ່າງ position ແລະ pending
* ໄລຍະສຳຫຼວດຝັ່ງເຊີບເວີ
* payload ນ້ອຍສຳລັບວົງຈອນຕິດຕາມ

---

## ລາຍເຊັນ method

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**ຂໍ້ຄວາມ Payload:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | ຄວາມຖີ່ທີ່ເຊີບເວີສຳຫຼວດລາຍການ ticket. ຄ່າເລີ່ມຕົ້ນ 500. |
| `cancellation_event` | asyncio.Event, ທາງເລືອກ | ຕັ້ງເພື່ອຢຸດ stream. |

---

## ⬆️ ຂໍ້ມູນອອກ — async generator ຂອງ `OnOpenedOrdersTicketsData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | ticket ຂອງ position ທີ່ເປີດຢູ່ (order ຕະຫຼາດ) |
| `pending_order_tickets` | `list[int]` | ticket ຂອງ pending order |
| `server_time` / `server_time_utc` | `datetime` | ເວລາສຳຫຼວດ (ເຊີບເວີ / UTC) |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **position ແລະ pending ຖືກແຍກຢູ່ນີ້** — ຕ່າງຈາກການເອີ້ນຄັ້ງດຽວ [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md) ທີ່ສົ່ງຄືນລາຍການແບນດຽວ.
* **ປັບ `pull_interval_milliseconds`.** 500 ms ຕອບສະໜອງໄວ; ເພີ່ມຂຶ້ນ (ເຊັ່ນ 2000) ເພື່ອຫຼຸດການສົ່ງຖີ່ສຳລັບຍຸດທະສາດຊ້າ.
* **ດຶງລາຍລະອຽດເມື່ອປ່ຽນ.** ເມື່ອຊຸດ ticket ປ່ຽນ, ເອີ້ນ [opened_orders](../2. Orders_History/opened_orders.md) ຄັ້ງດຽວ — ຢ່າ stream ລາຍລະອຽດເຕັມ.
* **ສົ່ງ `cancellation_event` ສະເໝີ** ແລະເອີ້ນ `.set()` ເພື່ອຢຸດ — ເບິ່ງ [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **heartbeat ນີ້ເຮັດວຽກແມ່ນແຕ່ເມື່ອຕະຫຼາດປິດ** (ມັນສຳຫຼວດສະຖານະປັດຈຸບັນ, ບໍ່ແມ່ນ tick).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) heartbeat ຂອງ ticket ທີ່ເປີດຢູ່

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"ຕຳແໜ່ງ={list(ev.position_tickets)} pending={list(ev.pending_order_tickets)}")
```

### 2) ກວດຈັບ position ທີ່ເປີດ / ປິດ

ປຽບຕົວຢ່າງຕໍ່ເນື່ອງ ແລະເຮັດວຽກສະເພາະເມື່ອປ່ຽນ.

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("ເປີດ:", now - prev, "ປິດ:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 3) ຕອບສະໜອງເມື່ອມີ pending order ປາກົດ

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ ຈຸດທີ່ຄວນລະວັງ

* **ມີແຕ່ id.** ບໍ່ມີລາຄາ/ກຳໄລຢູ່ນີ້ — ດຶງ [opened_orders](../2. Orders_History/opened_orders.md) ສຳລັບລາຍລະອຽດ.
* **ບໍ່ຍົກເລີກ = ຮົ່ວໄຫຼຊັບພະຍາກອນ.** ຢຸດດ້ວຍ `cancellation_event` ທີ່ທ່ານເອີ້ນ `.set()`.
* **ການປະນີປະນອມຂອງໄລຍະ.** `pull_interval_milliseconds` ນ້ອຍເກີນໄປຈະສົ່ງຖີ່; ໃຫຍ່ເກີນໄປຈະຊ້າ — ປັບຕາມຄວາມຕ້ອງການ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **order ທີ່ມີຢູ່.** ເມື່ອມີ order ເປີດຢູ່, `position_tickets` ຈະກົງກັບການເອີ້ນຄັ້ງດຽວ [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md).
* **ກວດຈັບການປ່ຽນແປງ.** ເປີດແລ້ວປິດ order ແລະຢືນຢັນວ່າຄວາມຕ່າງລາຍງານຄັ້ງໜຶ່ງເມື່ອເປີດ ແລະຄັ້ງໜຶ່ງເມື່ອປິດ.
* **ຢຸດຢ່າງສະອາດ.** `cancellation_event.set()` ຈົບວົງຈອນໂດຍບໍ່ປະ task ຄ້າງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ticket ຂອງ order ທີ່ເປີດຢູ່](../2. Orders_History/opened_orders_tickets.md)
* [stream ກຳໄລ order ທີ່ເປີດຢູ່](on_opened_orders_profit.md)
* [ການຈັດການ stream gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ກັບໄປທີ່:** [method Streaming — ພາບລວມ](Streaming_Methods.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
