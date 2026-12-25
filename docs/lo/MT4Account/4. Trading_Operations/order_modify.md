# ແກ້ໄຂ order

> ປ່ຽນ SL, TP, ລາຄາ pending ຫຼື ເວລາໝົດອາຍຸຂອງ order ທີ່ມີຢູ່.

**ຂໍ້ມູນ API:**

* **API ລະດັບຕ່ຳ:** `MT4Account.order_modify(...)` (ກຳນົດໃນ `package/MetaRpcMT4/mt4_account.py`)
* **ບໍລິການ gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 ຈຸດສຳຄັນ

* **ຄືຫຍັງ.** ອັບເດດ SL/TP (ແລະ, ສຳລັບ pending order, ລາຄາເຂົ້າ / ເວລາໝົດອາຍຸ) ຂອງ order ທີ່ມີຢູ່ແລ້ວ.
* **ເປັນຫຍັງຕ້ອງໃຊ້.** ເພື່ອຈັດການ order ທີ່ຍັງມີຊີວິດໂດຍບໍ່ປິດ — trailing stop, ຈຸດຄຸ້ມທຶນ, ປັບລາຄາ pending.
* **ໃຊ້ເມື່ອໃດ.** ເມື່ອໃດກໍຕາມທີ່ທ່ານປັບການປົກປ້ອງ ຫຼື ລາຄາ pending. `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` ຂອງ MT4Sugar ຫໍ່ອັນນີ້.

---

## 🎯 ຈຸດປະສົງ

* ປ່ຽນ SL / TP ຂອງ order ທີ່ຍັງມີຊີວິດ
* ປັບລາຄາ pending order
* ອັບເດດເວລາໝົດອາຍຸຂອງ pending order

---

## ລາຍເຊັນ method

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**ຂໍ້ຄວາມ request:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // ລາຄາ pending order
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**ຂໍ້ຄວາມ payload:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 ຂໍ້ມູນເຂົ້າ

| ພາຣາມິເຕີ | ປະເພດ | ຄຳອະທິບາຍ |
|-----------|------|-------------|
| `order_ticket` | `int` | Ticket ທີ່ຈະແກ້ໄຂ. |
| `new_price` | float, ເລືອກໄດ້ | ລາຄາ pending order ໃໝ່ (ບໍ່ສົນໃຈສຳລັບ order ຕະຫຼາດທີ່ fill ແລ້ວ). |
| `new_stop_loss` | float, ເລືອກໄດ້ | ລາຄາ SL ໃໝ່. |
| `new_take_profit` | float, ເລືອກໄດ້ | ລາຄາ TP ໃໝ່. |
| `new_expiration` | datetime, ເລືອກໄດ້ | ເວລາໝົດອາຍຸໃໝ່ (pending order). |
| `deadline` | datetime, ເລືອກໄດ້ | ເວລາສິ້ນສຸດ UTC ແບບສົມບູນສຳລັບການເອີ້ນ gRPC. |
| `cancellation_event` | asyncio.Event, ເລືອກໄດ້ | ຕັ້ງເພື່ອຍົກເລີກ request. |

---

## ⬆️ ຂໍ້ມູນອອກ — `OrderModifyData`

| ຟິວ | ປະເພດ Python | ຄຳອະທິບາຍ |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | True ຖ້າການປ່ຽນແປງຖືກນຳໃຊ້ |

> ເມື່ອລົ້ມເຫຼວ ການເອີ້ນຈະ raise `ApiExceptionMT4` — ເຊັ່ນ `ERR_INVALID_STOPS` (130) ເມື່ອ SL/TP ໃກ້ເກີນໄປ, ຫຼື `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145) ເມື່ອບໍ່ມີສິ່ງປ່ຽນ ຫຼື order ໃກ້ຕະຫຼາດເກີນໄປ.

---

## 🧩 ໝາຍເຫດ ແລະ ຄຳແນະນຳ

* **ລາຄາ, ບໍ່ແມ່ນ pips.** `new_stop_loss` / `new_take_profit` ແມ່ນລາຄາແບບສົມບູນ — ແປງຈາກ pips ເອງ (ຫຼື ໃຊ້ `modify_sl_tp_by_pips` ຂອງ MT4Sugar).
* **ສົ່ງສະເພາະສິ່ງທີ່ປ່ຽນ.** ສົ່ງສະເພາະຟິວທີ່ທ່ານຕ້ອງການອັບເດດ; ປ່ອຍສ່ວນທີ່ເຫຼືອເປັນ `None`.
* **ປະຕິບັດຕາມລະດັບ stops.** SL/TP ໃໝ່ຕ້ອງຫ່າງຈາກລາຄາຢ່າງນ້ອຍ `TradeStopsLevel` points ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)).
* **Pending ກັບ ຕະຫຼາດ.** `new_price`/`new_expiration` ມີຄວາມໝາຍສະເພາະສຳລັບ pending order; ສຳລັບ order ຕະຫຼາດທີ່ fill ແລ້ວ, ແກ້ໄຂ SL/TP.
* **ການເອີ້ນທີ່ບໍ່ປ່ຽນຫຍັງເປັນຂໍ້ຜິດພາດໃນບາງ broker.** ການສົ່ງຄ່າທີ່ບໍ່ປ່ຽນອາດ raise ແທນທີ່ຈະສຳເລັດແບບງຽບ — ເອີ້ນສະເພາະເມື່ອມີສິ່ງປ່ຽນແທ້.

---

## 🔗 ຕົວຢ່າງການໃຊ້

### 1) ຕັ້ງ SL ແລະ TP ໃຫ້ order

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("ແກ້ໄຂແລ້ວ" if res.order_was_modified else "ບໍ່ມີການປ່ຽນແປງ")
    return res.order_was_modified
```

### 2) ຕິດຕາມ stop (ຍ້າຍສະເພາະ SL)

ຍົກ stop ຂອງຕຳແໜ່ງຊື້ເມື່ອລາຄາເດີນໜ້າ — ຂັ້ນຕອນ trailing ໜຶ່ງຄັ້ງ.

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # ສຳລັບ BUY
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) ປັບລາຄາ pending order

ຍ້າຍ BUY LIMIT ທີ່ຍັງລໍຖ້າໄປລະດັບໃໝ່.

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ ຂໍ້ຜິດພາດທີ່ພົບເລື້ອຍ

* **ລາຄາແບບສົມບູນ.** SL/TP/price ແມ່ນລາຄາ, ບໍ່ແມ່ນໄລຍະ — ຄຳນວນພວກມັນກ່ອນເອີ້ນ.
* **Stop ໃກ້ເກີນໄປ.** ການລະເມີດ `TradeStopsLevel` raise `ERR_INVALID_STOPS` (130).
* **ການເອີ້ນທີ່ບໍ່ປ່ຽນ.** ການສົ່ງຄ່າດຽວກັນອີກອາດ raise (`ERR_TRADE_MODIFY_DENIED` 145 / ບໍ່ມີຜົນ) — ກັນສິ່ງນີ້.
* **Exception, ບໍ່ແມ່ນ code.** ຄວາມລົ້ມເຫຼວ raise `ApiExceptionMT4`; ຫໍ່ດ້ວຍ `try/except`.

---

## 🧪 ຄຳແນະນຳການທົດສອບ

* **ເສັ້ນທາງສຳເລັດ (ຕະຫຼາດເປີດ).** ການແກ້ໄຂ SL/TP ຂອງ order ທີ່ເປີດຢູ່ສົ່ງຄືນ `order_was_modified == True` ແລະ ຄ່າໃໝ່ປາກົດໃນ [opened_orders](../2. Orders_History/opened_orders.md).
* **SL ໃກ້ເກີນໄປ.** Stop ທີ່ຢູ່ໃນ `TradeStopsLevel` raise `ERR_INVALID_STOPS` (130).
* **ບໍ່ປ່ຽນ.** ການນຳ SL/TP ດຽວກັນອີກຈະສົ່ງຄືນ False ຫຼື raise — ຢືນຢັນວ່າ code ຂອງທ່ານຮອງຮັບທັງສອງ.

---

## 📚 ເບິ່ງເພີ່ມ

* [ສົ່ງ order](order_send.md)
* [ປິດ / ລຶບ order](order_close_delete.md)
* [Order ທີ່ເປີດຢູ່](../2. Orders_History/opened_orders.md)

* **ກັບໄປທີ່:** [ການດຳເນີນການເທຣດ — ພາບລວມ](Trading_Operations.Overview.md) · [MT4Account — ພາບລວມຫຼັກ](../MT4Account.Master.Overview.md)
