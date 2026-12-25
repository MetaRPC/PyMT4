# Ticket ຂອງ order ທີ່ເປີດຢູ່

> ສະເພາະເລກ ticket ຂອງ order ທີ່ເປີດຢູ່ — ວິທີທີ່ຖືກທີ່ສຸດເພື່ອສຳຫຼວດ "ຕອນນີ້ມີຫຍັງເປີດຢູ່".

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.opened_orders_tickets(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ລາຍການແບບແປຂອງເລກ ticket ທີ່ເປີດຢູ່ — ບໍ່ມີລາຄາ, ບໍ່ມີກຳໄລ, ມີແຕ່ id.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** Payload ນ້ອຍສຸດສຳລັບການກວດຄວາມຖີ່ສູງວ່າ "ມີຫຍັງເປີດຢູ່ / ມັນປ່ຽນແລ້ວບໍ?".
* **ໃຊ້ເມື່ອໃດ.** ວົງຈອນສຳຫຼວດ. ເມື່ອທ່ານຕ້ອງການລາຍລະອຽດຈິງ, ເອີ້ນ [opened_orders](opened_orders.md).

---

## 🎯 ຈຸດປະສົງ

* Payload ນ້ອຍສຸດ — ສະເພາະ ticket id
* ເອີ້ນໄດ້ຖືກໃນວົງຈອນແຄບ
* ຈັບຄູ່ກັບ [opened_orders](opened_orders.md) ເພື່ອດຶງລາຍລະອຽດສະເພາະເມື່ອມີສິ່ງປ່ຽນ

---

## ລາຍເຊັນ method

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // ticket ຂອງ order ທີ່ເປີດຢູ່ (ຕະຫຼາດ + pending)
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OpenedOrdersTicketsData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `tickets` | `list[int]` | ເລກ ticket ຂອງ order ທີ່ເປີດຢູ່ທັງໝົດ (ຕະຫຼາດ + pending) |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ລາຍການແບບແປດຽວ.** ຕ່າງຈາກ stream [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) (ທີ່ແຍກຕຳແໜ່ງອອກຈາກ pending), ອັນນີ້ສົ່ງຄືນລາຍການ `tickets` ດຽວທີ່ຄອບຄຸມທັງສອງ.
* **ການຄິດໄລ່ດ້ວຍ set ຊ່ວຍໄດ້.** ແປງເປັນ `set` ເພື່ອປຽບທຽບກັບການສຳຫຼວດຄັ້ງກ່ອນ ແລະ ເຫັນວ່າອັນໃດເປີດ ຫຼື ປິດ.
* **ດຶງລາຍລະອຽດສະເພາະເມື່ອປ່ຽນ.** ສຳຫຼວດອັນນີ້; ເມື່ອ set ປ່ຽນ, ເອີ້ນ [opened_orders](opened_orders.md) ຄັ້ງດຽວເພື່ອເອົາລາຍລະອຽດໃໝ່ — ຖືກກວ່າການດຶງລາຍລະອຽດເຕັມທຸກ tick ຫຼາຍ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ມີຫຍັງເປີດຢູ່ບໍ?

ການກວດຄວາມມີຊີວິດ/ການຖືຄອງແບບແຖວດຽວ.

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) ກວດຫາອັນທີ່ເປີດ / ປິດ ລະຫວ່າງການສຳຫຼວດ

ປຽບທຽບສອງພາບຖ່າຍ ເພື່ອຕອບສະໜອງສະເພາະເມື່ອຊຸດ order ທີ່ເປີດຢູ່ປ່ຽນ.

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("ເປີດແລ້ວ:", sorted(opened))
        if closed:
            print("ປິດແລ້ວ:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) ສຳຫຼວດແບບຖືກ, ດຶງລາຍລະອຽດເມື່ອປ່ຽນ

ດຶງລາຍລະອຽດ order ເຕັມສະເພາະເມື່ອຊຸດ ticket ປ່ຽນແທ້.

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # ເອີ້ນລາຍລະອຽດຄັ້ງດຽວ, ສະເພາະເມື່ອຈຳເປັນ
        print(f"ຕອນນີ້ມີ {len(details.order_infos)} order ທີ່ເປີດຢູ່")
        return now, details
    return now, None
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ມີແຕ່ id.** ບໍ່ມີລາຄາ, SL/TP ຫຼື ກຳໄລຢູ່ນີ້ — ຢ່າພະຍາຍາມຕັດສິນໃຈດ້ານຄວາມສ່ຽງຈາກການເອີ້ນນີ້ຢ່າງດຽວ.
* **ຕະຫຼາດ + pending ປົນກັນ.** ລາຍການບໍ່ບອກວ່າ ticket ໃດ fill ແລ້ວ ຫຼື ຍັງລໍຖ້າ; ໃຊ້ [opened_orders](opened_orders.md) ສຳລັບສິ່ງນັ້ນ.
* **ວ່າງເມື່ອບໍ່ມີການຖືຄອງ.** ບໍ່ມີ order ເປີດຢູ່ → ລາຍການ `tickets` ວ່າງ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ບັນຊີບໍ່ມີການຖືຄອງ.** `tickets` ວ່າງ.
* **ຫຼັງເປີດ order.** Ticket ໃໝ່ປາກົດໃນ `tickets` ແລະ ກົງກັບ ticket ທີ່ [order_send](../4. Trading_Operations/order_send.md) ສົ່ງຄືນ.
* **ຕັກກະປຽບທຽບ.** ເປີດແລ້ວປິດ order ຂ້າມສອງການສຳຫຼວດ ແລະ ຢືນຢັນວ່າຕົວກວດການປ່ຽນລາຍງານຄັ້ງໜຶ່ງວ່າເປີດ, ຄັ້ງໜຶ່ງວ່າປິດ.

---

## 📚 ເບິ່ງເພີ່ມ

* [Order ທີ່ເປີດຢູ່](opened_orders.md)
* [ປະຫວັດ order](orders_history.md)
* [Stream ticket ຂອງ order ທີ່ເປີດຢູ່](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **ກັບໄປທີ່:** [Order ແລະ ປະຫວັດ — ພາບລວມ](Orders_History.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
