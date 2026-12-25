# ປະຫວັດ order

> Order ທີ່ປິດແລ້ວ (ປະຫວັດ) ຕາມຊ່ວງເວລາ, ພ້ອມການແບ່ງໜ້າ ແລະ ໂໝດຈັດຮຽງ — ບັນທຶກການເທຣດຂອງທ່ານ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.orders_history(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ລາຍການ order ທີ່ປິດແລ້ວໃນຊ່ວງເວລາ, ແຕ່ລະລາຍການມີລາຄາ/ເວລາເປີດ-ປິດ ແລະ ກຳໄລທີ່ເກີດຂຶ້ນຈິງ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ການລາຍງານ, ການວິເຄາະ P/L, ສະຖິຕິອັດຕາຊະນະ, ການຢືນຢັນຍຸດທະສາດ.
* **ໃຊ້ເມື່ອໃດ.** ຫຼັງຊ່ວງເທຣດ, ຫຼື ເມື່ອໃດກໍຕາມທີ່ທ່ານກວດສອບສິ່ງທີ່ເກີດຂຶ້ນຈິງ.

---

## 🎯 ຈຸດປະສົງ

* Order ທີ່ປິດແລ້ວຕາມຊ່ວງວັນທີ
* ລາຄາເປີດ/ປິດ, ເວລາເປີດ/ປິດ, ກຳໄລທີ່ເກີດຂຶ້ນຈິງຕໍ່ order
* ການແບ່ງໜ້າສຳລັບປະຫວັດຂະໜາດໃຫຍ່ (`total_count`, `next_page_token`)
* ເລືອກລຳດັບການຈັດຮຽງ

---

## ລາຍເຊັນ method

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request (ຟິວຫຼັກ):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // ຈຸດເລີ່ມຂອງຊ່ວງ
  Timestamp input_to = 3;          // ຈຸດສິ້ນສຸດຂອງຊ່ວງ
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // ການສະກົດໃນ proto (s ດຽວ)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | ລຳດັບການຈັດຮຽງ; ຄ່າເລີ່ມຕົ້ນ `HISTORY_SORT_BY_CLOSE_TIME_DESC`. |
| `from_time` | datetime, ເລືອກໄດ້ | ຈຸດເລີ່ມຂອງຊ່ວງ (UTC). |
| `to_time` | datetime, ເລືອກໄດ້ | ຈຸດສິ້ນສຸດຂອງຊ່ວງ (UTC). |
| `page_number` | int, ເລືອກໄດ້ | ດັດຊະນີໜ້າເລີ່ມຈາກສູນ. |
| `items_per_page` | int, ເລືອກໄດ້ | ຂະໜາດໜ້າ. |
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OrdersHistoryData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | Order ທີ່ປິດແລ້ວຂອງໜ້ານີ້ |
| `total_count` | `int` | ຈຳນວນ order ທັງໝົດທີ່ກົງກັບຄຳຖາມ (ທຸກໜ້າ) |
| `next_page_token` | `str` | Token/cursor ສຳລັບໜ້າຕໍ່ໄປ (ຖ້າແບ່ງໜ້າດ້ວຍ token) |

ແຕ່ລະ `HistoryOrderInfo` (ເພີ່ມຟິວປິດໃສ່ໂຄງສ້າງ order ທີ່ເປີດຢູ່):

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `ticket` | `int` | Ticket ຂອງ order |
| `symbol` | `str` | ສັນຍາລັກ |
| `order_type` | `OpenedOrderType` (`int`) | ການດຳເນີນການ (`OO_OP_*`) |
| `lots` | `float` | ປະລິມານ |
| `open_price` / `close_price` | `float` | ລາຄາເຂົ້າ / ອອກ |
| `stop_loss` / `take_profit` | `float` | ລາຄາ SL / TP (0 ຖ້າຍັງບໍ່ໄດ້ຕັ້ງ) |
| `profit` | `float` | ກຳໄລທີ່ເກີດຂຶ້ນຈິງ (ບໍ່ລວມ swap/ຄ່າທຳນຽມ) |
| `swap` / `commision` | `float` | ຕົ້ນທຶນ (ສັງເກດການສະກົດໃນ proto ວ່າ `commision`) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | ເວລາເຂົ້າ / ອອກ |
| `magic_number` | `int` | ລະຫັດ Expert/magic |
| `comment` | `str` | Comment ຂອງ order |

---

## 🧱 Enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `EnumOrderHistorySortType` — ຂໍ້ມູນເຂົ້າ `sort_mode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | ຕາມເວລາເປີດ, ຈາກນ້ອຍໄປຫາໃຫຍ່ |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | ຕາມເວລາເປີດ, ຈາກໃຫຍ່ໄປຫານ້ອຍ |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | ຕາມເວລາປິດ, ຈາກນ້ອຍໄປຫາໃຫຍ່ |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | ຕາມເວລາປິດ, ຈາກໃຫຍ່ໄປຫານ້ອຍ (ຄ່າເລີ່ມຕົ້ນ) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | ຕາມ ticket id, ຈາກນ້ອຍໄປຫາໃຫຍ່ |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | ຕາມ ticket id, ຈາກໃຫຍ່ໄປຫານ້ອຍ |

> `order_type` ໃຊ້ enum `OpenedOrderType` (`OO_OP_*`) ດຽວກັນກັບ [opened_orders](opened_orders.md).

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ກຳນົດຊ່ວງ.** ສົ່ງທັງ `from_time` ແລະ `to_time`; ຖ້າບໍ່ສົ່ງ ຈະໄດ້ໜ້າເລີ່ມຕົ້ນຂອງປະຫວັດທັງໝົດ.
* **`total_count` ຂັບເຄື່ອນການແບ່ງໜ້າ.** ມັນແມ່ນຈຳນວນທີ່ກົງທັງໝົດ — ວົນຕາມໜ້າໃນຂະນະທີ່ `page_number * items_per_page < total_count`.
* **ຜົນສຸດທິຕໍ່ການເທຣດ** ແມ່ນ `profit + swap + commision` (ຕົ້ນທຶນມັກເປັນຄ່າລົບ).
* **ແຖວຍອດເງິນ/credit.** ເຊັ່ນດຽວກັບ order ທີ່ເປີດຢູ່, `OO_OP_BALANCE`/`OO_OP_CREDIT` ອາດປາກົດ — ຂ້າມພວກມັນສຳລັບສະຖິຕິການເທຣດ.
* **ໃຊ້ [trade_stats](../1. Account_Information/trade_stats.md) ສຳລັບອັດຕາສ່ວນ.** ມັນຄຳນວນ profit factor, ອັດຕາຊະນະ, drawdown ໃຫ້; ໃຊ້ `orders_history` ເມື່ອທ່ານຕ້ອງການແຖວດິບ.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) 30 ມື້ຫຼ້າສຸດ — ຕາຕະລາງການເທຣດທີ່ປິດແລ້ວ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{hist.total_count} order ທີ່ປິດແລ້ວໃນ {days} ມື້")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  ສຸດທິ={net:+.2f}")
```

### 2) P/L ທີ່ເກີດຂຶ້ນຈິງ ແລະ ອັດຕາຊະນະສຳລັບຊ່ວງ

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)} ການເທຣດ | ທີ່ເກີດຂຶ້ນຈິງ {realized:+.2f} | ອັດຕາຊະນະ {wr:.1f}%")
    return realized
```

### 3) ແບ່ງໜ້າຜ່ານປະຫວັດຍາວ

ໃຊ້ `total_count` + `items_per_page` ເພື່ອຍ່າງທຸກໜ້າ.

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"ເກັບໄດ້ {len(out)} / {res.total_count} order")
    return out
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ຕົ້ນທຶນແຍກກັນ.** `profit` ບໍ່ລວມ `swap`/`commision` — ບວກພວກມັນເພື່ອໄດ້ຄ່າສຸດທິທີ່ແທ້ຈິງ.
* **ຕ້ອງມີຊ່ວງເພື່ອໄດ້ຜົນທີ່ມີຄວາມໝາຍ.** ຖ້າບໍ່ມີ `from_time`/`to_time` ທ່ານໄດ້ໜ້າເລີ່ມຕົ້ນ, ບໍ່ແມ່ນ "ທັງໝົດ".
* **ຂອບເຂດໜ້າ.** ຢຸດເມື່ອເກັບໄດ້ `total_count` (ຫຼື ໜ້າກັບມາວ່າງ) ເພື່ອຫຼີກວົງຈອນບໍ່ສິ້ນສຸດ.
* **ການສະກົດໃນ proto:** `commision` (s ດຽວ).

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ຊ່ວງທີ່ຮູ້ແລ້ວ.** ໃນບັນຊີສາທິດທີ່ມີປະຫວັດ, `len(orders_info) <= total_count` ແລະ timestamp ຢູ່ໃນ `[from_time, to_time]`.
* **ວົງຈອນເຕັມ.** ເປີດແລ້ວປິດ order, ແລ້ວສອບຖາມຊ່ວງທີ່ຄອບຄຸມປັດຈຸບັນ — ticket ປາກົດພ້ອມ `close_time` ແລະ `profit` ທີ່ເກີດຂຶ້ນຈິງ.
* **ການແບ່ງໜ້າ.** ເມື່ອ `items_per_page` ນ້ອຍກວ່າ `total_count`, ໜ້າທີ່ຕໍ່ກັນເທົ່າກັບຊຸດເຕັມໂດຍບໍ່ມີລາຍການຊ້ຳ.

---

## 📚 ເບິ່ງເພີ່ມ

* [Order ທີ່ເປີດຢູ່](opened_orders.md)
* [Ticket ຂອງ order ທີ່ເປີດຢູ່](opened_orders_tickets.md)
* [ສະຖິຕິການເທຣດ](../1. Account_Information/trade_stats.md)

* **ກັບໄປທີ່:** [Order ແລະ ປະຫວັດ — ພາບລວມ](Orders_History.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
