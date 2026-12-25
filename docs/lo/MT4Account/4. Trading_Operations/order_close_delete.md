# ປິດ / ລຶບ order

> ປິດ order ຕະຫຼາດ (ທັງໝົດ ຫຼື ບາງສ່ວນ) ຫຼື ລຶບ pending order — ການເອີ້ນດຽວສຳລັບທັງສອງ.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.order_close_delete(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ປິດ order ຕະຫຼາດທີ່ fill ແລ້ວ (ທັງໝົດ ຫຼື ບາງສ່ວນ) ຫຼື ລຶບ pending order ທີ່ຍັງລໍຖ້າ — ເຊີບເວີເລືອກການດຳເນີນການທີ່ຖືກຕ້ອງຕາມປະເພດ order.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອອອກຈາກຕຳແໜ່ງ, ຮັບກຳໄລບາງສ່ວນ, ຫຼື ຍົກເລີກ pending.
* **ໃຊ້ເມື່ອໃດ.** ຮັບກຳໄລ/ຂາດທຶນ, ປິດເປັນສ່ວນ, ຫຼື ລ້າງ. `close` / `close_all` / `cancel_pendings` ຂອງ MT4Sugar ຫໍ່ອັນນີ້.

---

## 🎯 ຈຸດປະສົງ

* ປິດ order ຕະຫຼາດທັງໝົດ
* ປິດ order ຕະຫຼາດບາງສ່ວນ (ສົ່ງ `lots`)
* ລຶບ pending order
* ຮູ້ວ່າການດຳເນີນການໃດເກີດຂຶ້ນຜ່ານ `mode`

---

## ລາຍເຊັນ method

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // ປະລິມານປິດບາງສ່ວນ; ບໍ່ສົ່ງເພື່ອປິດທັງໝົດ
  double closing_price = 3;   // ລາຄາປິດຕະຫຼາດ (ເລືອກໄດ້)
  int32 slippage = 4;
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // ການດຳເນີນການໃດເກີດຂຶ້ນ
  string history_order_comment = 2;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket ທີ່ຈະປິດ ຫຼື ລຶບ. |
| `lots` | float, ເລືອກໄດ້ | Lots ທີ່ຈະປິດ (ບາງສ່ວນ); ບໍ່ສົ່ງເພື່ອປິດທັງໝົດ. |
| `closing_price` | float, ເລືອກໄດ້ | ລາຄາປິດສຳລັບ order ຕະຫຼາດ. |
| `slippage` | int, ເລືອກໄດ້ | Slippage ສູງສຸດເປັນ points. |
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OrderCloseDeleteData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | ວ່າ order ຕະຫຼາດຖືກປິດ ຫຼື pending ຖືກລຶບ |
| `history_order_comment` | `str` | Comment ປະຫວັດ/ປິດທີ່ໄດ້ຮັບ |

---

## 🧱 Enum ທີ່ກ່ຽວຂ້ອງ (ຈາກ proto)

### `OrderCloseDeleteMode` — ຟິວ `mode`

| ຄ່າຄົງທີ່ | ຄ່າ | ຄວາມໝາຍ |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | Order ຕະຫຼາດຖືກປິດ |
| `OCD_PENDING_ORDER` | 1 | Pending order ຖືກລຶບ |

> ເຂົ້າເຖິງຜ່ານ `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER`.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ການເອີ້ນດຽວ, ທັງສອງການດຳເນີນການ.** ທ່ານບໍ່ເລືອກປິດ ຫຼື ລຶບ — ເຊີບເວີເຮັດຕາມປະເພດ order ແລະ ລາຍງານໃນ `mode`.
* **ປິດບາງສ່ວນ.** ສົ່ງ `lots` ນ້ອຍກວ່າ volume ຂອງ order; ສ່ວນທີ່ເຫຼືອຍັງເປີດເປັນ ticket ແຍກ.
* **ການລຶບ pending ບໍ່ສົນໃຈ `lots`.** ສຳລັບ pending order ທັງໝົດຈະຖືກລຶບ.
* **ຕະຫຼາດຕ້ອງເປີດ** ເພື່ອປິດ order ຕະຫຼາດ — ຕະຫຼາດວັນສຸດສັບດາ/ປິດ raise `ERR_MARKET_CLOSED` (132).
* **ອອກແບບກຸ່ມ.** ສຳລັບການປິດຫຼາຍ order ໃຊ້ `close_all` / `cancel_pendings` ຂອງ MT4Sugar ແທນການວົນອັນນີ້ດ້ວຍມື.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ປິດ order ທັງໝົດ

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "ປິດຕະຫຼາດແລ້ວ" if res.mode == 0 else "ລຶບ pending ແລ້ວ"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) ປິດບາງສ່ວນ (ອອກເປັນສ່ວນ)

ປິດເຄິ່ງຂອງຕຳແໜ່ງ, ປ່ອຍສ່ວນທີ່ເຫຼືອໃຫ້ເດີນຕໍ່.

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: ປິດ {half} lot, ສ່ວນທີ່ເຫຼືອຍັງເປີດ")
```

### 3) ປິດທຸກຢ່າງໃນສັນຍາລັກ

ດຶງ order ທີ່ເປີດຢູ່, ແລ້ວປິດແຕ່ລະ ticket ທີ່ກົງກັນ.

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"ປິດແລ້ວ #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} ລົ້ມເຫຼວ: {e}")
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ຕະຫຼາດປິດ.** ການປິດ order ຕະຫຼາດເມື່ອຊ່ວງເທຣດປິດ raise `ERR_MARKET_CLOSED` (132) — pending ຍັງລຶບໄດ້ໃນກໍລະນີສ່ວນໃຫຍ່.
* **ຂີດຈຳກັດການປິດບາງສ່ວນ.** `lots` ຕ້ອງປະຕິບັດຕາມ volume step ຂອງສັນຍາລັກ ແລະ ຕ້ອງ ≤ volume ຂອງ order.
* **Exception, ບໍ່ແມ່ນ code.** ຄວາມລົ້ມເຫຼວ raise `ApiExceptionMT4`; ຫໍ່ດ້ວຍ `try/except`.
* **ປິດໄປແລ້ວ.** ການປິດ ticket ທີ່ບໍ່ມີແລ້ວຈະ raise — ຮອງຮັບສິ່ງນີ້ໃນວົງຈອນລ້າງ.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ວົງຈອນເຕັມ (ຕະຫຼາດເປີດ).** [order_send](order_send.md) ແລ້ວ `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticket ອອກຈາກ [opened_orders](../2. Orders_History/opened_orders.md).
* **ລຶບ pending.** ວາງ pending order ແລະ ລຶບມັນ → `mode == OCD_PENDING_ORDER`.
* **ບາງສ່ວນ.** ປິດບາງສ່ວນຂອງຕຳແໜ່ງ 0.02 ແລະ ຢືນຢັນວ່າສ່ວນທີ່ເຫຼືອ 0.01 ຍັງເປີດຢູ່.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສົ່ງ order](order_send.md)
* [ແກ້ໄຂ order](order_modify.md)
* [ປິດ order ດ້ວຍ order ກົງກັນຂ້າມ](order_close_by.md)

* **ກັບໄປທີ່:** [ການດຳເນີນການເທຣດ — ພາບລວມ](Trading_Operations.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
