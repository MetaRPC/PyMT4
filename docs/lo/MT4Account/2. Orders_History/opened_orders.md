# Order ທີ່ເປີດຢູ່

> Order ທີ່ເປີດຢູ່ທຸກລາຍການ (ຕະຫຼາດ **ແລະ** pending) ພ້ອມລາຍລະອຽດເຕັມ, ຕາມລຳດັບການຈັດຮຽງທີ່ທ່ານເລືອກ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.opened_orders(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ລາຍການເຕັມຂອງ order ທີ່ຍັງມີຊີວິດໃນບັນຊີ — ຕຳແໜ່ງຕະຫຼາດ ແລະ pending order ທີ່ຍັງລໍຖ້າ — ແຕ່ລະລາຍການມີລາຄາ, SL/TP, ກຳໄລ, magic ແລະ ເວລາ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອກວດ, ຈັດການ ຫຼື ປິດການຖືຄອງປັດຈຸບັນ.
* **ໃຊ້ເມື່ອໃດ.** ເມື່ອທ່ານຕ້ອງການລາຍລະອຽດ order. ຖ້າຕ້ອງການສະເພາະເລກ ticket, ໃຊ້ [opened_orders_tickets](opened_orders_tickets.md) (ເບົາກວ່າ).

---

## 🎯 ຈຸດປະສົງ

* Order ຕະຫຼາດ ແລະ pending ທີ່ເປີດຢູ່ທັງໝົດໃນການເອີ້ນຄັ້ງດຽວ
* ລາຍລະອຽດເຕັມຕໍ່ order (ລາຄາ, SL/TP, ກຳໄລ, swap, magic)
* ເລືອກລຳດັບການຈັດຮຽງ
* ກັ່ນຕອງໃນ code ຕາມ symbol / magic / ດ້ານ

---

## ລາຍເຊັນ method

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | ລຳດັບການຈັດຮຽງ; ຄ່າເລີ່ມຕົ້ນ `SORT_BY_OPEN_TIME_ASC`. |
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OpenedOrdersData`

`order_infos` — ລາຍການຂອງ `OpenedOrderInfo`:

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ຂອງ order |
| `symbol` | `str` | ສັນຍາລັກ |
| `order_type` | `OpenedOrderType` (`int`) | ການດຳເນີນການ (`OO_OP_*`) |
| `lots` | `float` | ປະລິມານ |
| `open_price` | `float` | ລາຄາເປີດ / ລາຄາ pending |
| `stop_loss` / `take_profit` | `float` | ລາຄາ SL / TP (0 ຖ້າຍັງບໍ່ໄດ້ຕັ້ງ) |
| `profit` | `float` | ກຳໄລລອຍຕົວປັດຈຸບັນ |
| `swap` / `commision` | `float` | Swap / ຄ່າທຳນຽມ (ສັງເກດການສະກົດໃນ proto ວ່າ `commision`) |
| `magic_number` | `int` | ລະຫັດ Expert/magic |
| `comment` | `str` | Comment ຂອງ order |
| `open_time` / `_utc` | `datetime` | ເວລາເປີດ (ເຊີບເວີ / UTC) |
| `expiration_time` / `_utc` | `datetime` | ເວລາໝົດອາຍຸຂອງ pending order |

---

## 🧱 Enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `EnumOpenedOrderSortType` — ຂໍ້ມູນເຂົ້າ `sort_mode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | ຕາມເວລາເປີດ, ຈາກນ້ອຍໄປຫາໃຫຍ່ |
| `SORT_BY_OPEN_TIME_DESC` | 1 | ຕາມເວລາເປີດ, ຈາກໃຫຍ່ໄປຫານ້ອຍ |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | ຕາມ ticket id, ຈາກນ້ອຍໄປຫາໃຫຍ່ |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | ຕາມ ticket id, ຈາກໃຫຍ່ໄປຫານ້ອຍ |

### `OpenedOrderType` — ຟິວ `order_type`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | ຊື້ຕະຫຼາດ |
| `OO_OP_SELL` | 1 | ຂາຍຕະຫຼາດ |
| `OO_OP_BUYLIMIT` | 2 | Buy limit (pending) |
| `OO_OP_SELLLIMIT` | 3 | Sell limit (pending) |
| `OO_OP_BUYSTOP` | 4 | Buy stop (pending) |
| `OO_OP_SELLSTOP` | 5 | Sell stop (pending) |
| `OO_OP_BALANCE` | 6 | ບັນທຶກຍອດເງິນ (ເທຣດບໍ່ໄດ້) |
| `OO_OP_CREDIT` | 7 | ບັນທຶກ credit (ເທຣດບໍ່ໄດ້) |

> ໃນ Python, ເຂົ້າເຖິງຄ່າຜ່ານ `account_helper_pb2.OpenedOrderType.OO_OP_BUY`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ຕະຫຼາດ ແລະ pending ຢູ່ໃນລາຍການດຽວ.** `order_type` ແຍກພວກມັນ: `OO_OP_BUY`/`OO_OP_SELL` ແມ່ນ order ຕະຫຼາດທີ່ fill ແລ້ວ; ຮູບແບບ `*LIMIT`/`*STOP` ແມ່ນ pending order ທີ່ຍັງລໍຖ້າ.
* **ດ້ານຊື້ ກັບ ດ້ານຂາຍ.** ດ້ານຊື້ = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; ຄ່າຄີກ (1,3,5) ແມ່ນດ້ານຂາຍ.
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** ແມ່ນບັນທຶກບັນຊີ, ບໍ່ແມ່ນ order ທີ່ເທຣດໄດ້ — ຂ້າມພວກມັນເມື່ອລວມການຖືຄອງ.
* **`profit` ເປັນກຳໄລລອຍຕົວ** ແລະ ບໍ່ລວມ `swap`/`commision`; ບວກພວກມັນເພື່ອໄດ້ຕົ້ນທຶນຖືຄອງທີ່ແທ້ຈິງ.
* **ການສະກົດໃນ proto:** ຟິວຄ່າທຳນຽມແມ່ນ `commision` (s ດຽວ) — ໃຊ້ຕາມນີ້.
* **ທາງເລືອກແບບເບົາ:** [opened_orders_tickets](opened_orders_tickets.md) ສົ່ງຄືນສະເພາະເລກ ticket ສຳລັບການສຳຫຼວດໄວ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ຕາຕະລາງ order ທີ່ເປີດຢູ່

ພິມພາບຖ່າຍທີ່ອ່ານງ່າຍຂອງທຸກສິ່ງທີ່ເປີດຢູ່ປັດຈຸບັນ.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'ສັນຍາລັກ':<8} {'Type':<10} {'Lots':>6} {'Price':>10} {'Profit':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"ກຳໄລລອຍຕົວລວມ: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) ສະເພາະ order ຂອງ bot ຂອງຂ້ອຍ

ກັ່ນຕອງຕາມ `magic_number` ເພື່ອແຍກ order ທີ່ຍຸດທະສາດໃດໜຶ່ງເປີດ.

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)} order, ສຸດທິ {floating:+.2f}")
    return mine
```

### 3) ການຖືຄອງສຸດທິຕໍ່ສັນຍາລັກ

ລວມ lots ທີ່ມີເຄື່ອງໝາຍຕໍ່ສັນຍາລັກ ເພື່ອເຫັນການຖືຄອງຕາມທິດທາງທີ່ແທ້ຈິງ (ສະເພາະ order ຕະຫຼາດ).

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "ຊື້" if lots > 0 else "ຂາຍ" if lots < 0 else "ບໍ່ມີ"
        print(f"{sym:<8} {lots:+.2f} lots ({side})")
    return dict(net)
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **Pending order ຍັງບໍ່ມີກຳໄລ.** Order `*LIMIT`/`*STOP` ຍັງບໍ່ fill — `profit` ຂອງມັນເປັນ 0; ຢ່ານັບມັນເປັນການຖືຄອງ.
* **ຂ້າມແຖວຍອດເງິນ/credit.** `OO_OP_BALANCE` / `OO_OP_CREDIT` ປາກົດຢູ່ນີ້ ແຕ່ບໍ່ແມ່ນການເທຣດ — ຍົກເວັ້ນພວກມັນອອກຈາກການຄິດໄລ່ lots/ການຖືຄອງ.
* **SL/TP ເປັນ 0 ໝາຍເຖິງ "ຍັງບໍ່ໄດ້ຕັ້ງ"**, ບໍ່ແມ່ນລາຄາສູນ.
* **ພາບຖ່າຍ.** ລາຍການສະທ້ອນຊ່ວງເວລາຂອງການເອີ້ນ; ໃຊ້ [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) ເພື່ອຕອບສະໜອງການປ່ຽນແປງແບບສົດ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ບັນຊີບໍ່ມີການຖືຄອງ.** `order_infos` ວ່າງ; ຕາຕະລາງພິມຍອດສູນໂດຍບໍ່ມີຂໍ້ຜິດພາດ.
* **ມີ order ຕະຫຼາດເປີດຢູ່.** Ticket ໃໝ່ປາກົດພ້ອມ `order_type == OO_OP_BUY`/`OO_OP_SELL` ແລະ `open_price` ທີ່ສົມເຫດສົມຜົນ.
* **ການກັ່ນຕອງ magic.** ເປີດສອງ order ດ້ວຍ magic ຕ່າງກັນ ແລະ ຢືນຢັນວ່າ `my_orders()` ສົ່ງຄືນສະເພາະອັນທີ່ກົງກັນ.

---

## 📚 ເບິ່ງເພີ່ມ

* [Ticket ຂອງ order ທີ່ເປີດຢູ່](opened_orders_tickets.md)
* [ປະຫວັດ order](orders_history.md)
* [ສົ່ງ order](../4. Trading_Operations/order_send.md)

* **ກັບໄປທີ່:** [Order ແລະ ປະຫວັດ — ພາບລວມ](Orders_History.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
