# ປິດ order ດ້ວຍ order ກົງກັນຂ້າມ

> ປິດ order ດ້ວຍ order ທິດທາງກົງກັນຂ້າມໃນສັນຍາລັກດຽວກັນ — ຫັກລ້າງ hedge ໃນການດຳເນີນການດຽວ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.order_close_by(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ປິດ order ໜຶ່ງໂດຍໃຊ້ order ທິດທາງກົງກັນຂ້າມໃນສັນຍາລັກດຽວກັນ, ຫັກລ້າງພວກມັນຕໍ່ກັນ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອປົດ hedge (ຊື້ ແລະ ຂາຍໃນສັນຍາລັກດຽວກັນ) ໃນການດຳເນີນການດຽວ ແທນການປິດແຕ່ລະຂາ.
* **ໃຊ້ເມື່ອໃດ.** ເມື່ອທ່ານຖື order ກົງກັນຂ້າມໃນສັນຍາລັກໜຶ່ງ ແລະ ຕ້ອງການຫັກລ້າງພວກມັນ.

---

## 🎯 ຈຸດປະສົງ

* ປິດດ້ວຍກັນລະຫວ່າງສອງ ticket ທີ່ກົງກັນຂ້າມ
* ຫັກລ້າງ hedge ໃນການເອີ້ນຄັ້ງດຽວ
* ເອົາລາຄາປິດ / ກຳໄລທີ່ໄດ້ຮັບ

---

## ລາຍເຊັນ method

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `ticket_to_close` | `int` | Ticket ທີ່ຈະຖືກປິດ. |
| `opposite_ticket_closing_by` | `int` | Ticket ທິດທາງກົງກັນຂ້າມທີ່ໃຊ້ປິດມັນ. |
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OrderCloseByData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `close_price` | `float` | ລາຄາທີ່ການປິດດ້ວຍກັນສະຫຼຸບ |
| `profit` | `float` | ກຳໄລທີ່ເກີດຂຶ້ນຈິງຈາກການດຳເນີນການ |
| `close_time` / `close_time_utc` | `datetime` | ເວລາປິດ (ເຊີບເວີ / UTC) |

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ທັງສອງຂາຕ້ອງກົງກັນຂ້າມ ແລະ ສັນຍາລັກດຽວກັນ.** BUY ແລະ SELL ໃນເຄື່ອງມືດຽວກັນ; ການປິດດ້ວຍກັນຫັກລ້າງພວກມັນ.
* **ລຳດັບ ticket ສຳຄັນ.** `ticket_to_close` ແມ່ນອັນທີ່ຖືກປິດ; `opposite_ticket_closing_by` ແມ່ນ order ຄູ່ກັນ.
* **ການສະໜັບສະໜູນຂອງ broker ຕ່າງກັນ.** ບໍ່ແມ່ນທຸກ broker ອະນຸຍາດການປິດດ້ວຍກັນ (ແລະ ຕ້ອງອະນຸຍາດ hedging); ການຕັ້ງຄ່າທີ່ບໍ່ຮອງຮັບ raise `ApiExceptionMT4`.
* **ທາງເລືອກ:** ປິດແຕ່ລະຂາແຍກກັນດ້ວຍ [order_close_delete](order_close_delete.md) ຖ້າການປິດດ້ວຍກັນບໍ່ມີ.
* **ຕະຫຼາດຕ້ອງເປີດ** — ຊ່ວງທີ່ປິດ raise `ERR_MARKET_CLOSED` (132).

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ປິດ order ໜຶ່ງດ້ວຍອີກອັນ

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"ປິດ #{ticket} ດ້ວຍ #{opposite}: ກຳໄລ={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) ຫັກລ້າງ hedge ໃນສັນຍາລັກ

ຫາ buy ແລະ sell ໃນສັນຍາລັກດຽວກັນ ແລ້ວປິດພວກມັນຕໍ່ກັນ.

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"ຫັກລ້າງ {symbol} ແລ້ວ: ກຳໄລ={res.profit:+.2f}")
        return res
    print(f"ບໍ່ມີຄູ່ກົງກັນຂ້າມໃນ {symbol}")
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ຕ້ອງເປັນຄູ່ກົງກັນຂ້າມແທ້.** ສັນຍາລັກດຽວກັນ, ທິດທາງກົງກັນຂ້າມ — ບໍ່ດັ່ງນັ້ນການເອີ້ນຈະຖືກປະຕິເສດ.
* **Hedging ອາດຖືກປິດ.** Broker ທີ່ຫ້າມ hedging (ຫຼື ການປິດດ້ວຍກັນ) raise `ApiExceptionMT4`; ກັບໄປໃຊ້ [order_close_delete](order_close_delete.md).
* **ຕະຫຼາດປິດ.** Raise `ERR_MARKET_CLOSED` (132) ໃນຊ່ວງທີ່ປິດ.
* **Exception, ບໍ່ແມ່ນ code.** ຫໍ່ດ້ວຍ `try/except`.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງສຳເລັດ (ຕະຫຼາດເປີດ, ອະນຸຍາດ hedging).** ເປີດ BUY ແລະ SELL 0.01 ໃນສັນຍາລັກໜຶ່ງ, ແລ້ວ `order_close_by` → ທັງສອງອອກຈາກ [opened_orders](../2. Orders_History/opened_orders.md).
* **ບໍ່ຮອງຮັບ.** ໃນ broker ທີ່ບໍ່ hedging, ຢືນຢັນວ່າການເອີ້ນ raise ແທນທີ່ຈະບໍ່ເຮັດຫຍັງແບບງຽບ.
* **ຟິວຜົນ.** `close_price` ແລະ `close_time` ຖືກຕື່ມເມື່ອສຳເລັດ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສົ່ງ order](order_send.md)
* [ປິດ / ລຶບ order](order_close_delete.md)
* [ແກ້ໄຂ order](order_modify.md)

* **ກັບໄປທີ່:** [ການດຳເນີນການເທຣດ — ພາບລວມ](Trading_Operations.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
