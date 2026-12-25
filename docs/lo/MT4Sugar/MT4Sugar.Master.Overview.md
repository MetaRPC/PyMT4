# MT4Sugar — ພາບລວມຫຼັກ

> **API ລະດັບສູງ**: ຄຳສັ່ງແຖວດຽວ, SL/TP ອີງ pip, ການຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ, trailing stop, watcher ແລະ waiter. ຈຸດເລີ່ມຕົ້ນທີ່ດີທີ່ສຸດສຳລັບ strategy ສ່ວນໃຫຍ່.

`MT4Sugar` ແມ່ນ **ຊັ້ນທີ 3**. ມັນຢູ່ເທິງ [`MT4Service`](../MT4Service/MT4Service.Overview.md) ແລະປ່ຽນການດຳເນີນງານລະດັບຕ່ຳໃຫ້ເປັນຄຳສັ່ງແຖວດຽວທີ່ໃຊ້ງ່າຍ — ທ່ານສົ່ງ symbol, lots, pips ແລະລາຄາ ແລ້ວມັນຈະຈັດການການປັບຄ່າໃຫ້ຖືກຕ້ອງ, ການແມັບ enum ແລະລາຍລະອຽດພາຍໃນ.

```
MT4Sugar    (HIGH)   ຄຳສັ່ງແຖວດຽວ, ຂະໜາດຕາມຄວາມສ່ຽງ, trailing, watcher  ← ທ່ານຢູ່ທີ່ນີ້
MT4Service  (MID)    facade ທີ່ໃຊ້ງ່າຍເທິງ MT4Account
MT4Account  (LOW)    gRPC / protobuf ແບບດິບ
```

ເອົາ instance ຈາກ service ທີ່ເຊື່ອມຕໍ່ແລ້ວ:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← API ລະດັບສູງ

    # ຄຳສັ່ງແຖວດຽວ:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` ຍັງຮອງຮັບ `async with` ສຳລັບການໃຊ້ແບບມີຂອບເຂດ.

---

## 🚦 ກຸ່ມ method

* **[1. ການເຊື່ອມຕໍ່ ແລະ ຄ່າເລີ່ມຕົ້ນ](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. ລາຄາ ແລະ ລາຄາສະເໜີ](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. ການຄຳນວນສັນຍາລັກ ແລະ ການປັບຄ່າ](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. ການຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. ການສົ່ງ order](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. ການຈັດການ order](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing ແລະ Breakeven](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher ແລະ Waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. ຂໍ້ມູນ order ແລະ exposure](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 ຂໍ້ຕົກລົງ

* **ໃຊ້ pips, ບໍ່ແມ່ນ points.** SL/TP ແລະໄລຍະຫ່າງເປັນ **pips** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar ປ່ຽນເປັນລາຄາຜ່ານຂະໜາດ pip ຂອງ symbol.
* **lots ເປັນ keyword-only** ໃນ method ສົ່ງ order (`buy_market("EURUSD", lots=0.01)`).
* **ການປັບຄ່າເປັນອັດຕະໂນມັດ.** lots ຖືກປັບຕາມ volume step ແລະລາຄາຖືກປັບຕາມ digits ຂອງ symbol.
* **ຄ່າເລີ່ມຕົ້ນ.** `set_defaults(...)` ຕັ້ງ symbol/magic/deviation/risk ເລີ່ມຕົ້ນທີ່ນຳໃຊ້ຊ້ຳໃນການເອີ້ນຕໍ່ໄປ; `with_defaults(...)` ແມ່ນການທັບຄ່າແບບມີຂອບເຂດ.
* **ຂໍ້ຜິດພາດ** ຈະ raise subclass ຂອງ `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — ເບິ່ງ [ເອກະສານອ້າງອີງ return code](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## ເບິ່ງເພີ່ມເຕີມ

* [MT4Service — ພາບລວມ](../MT4Service/MT4Service.Overview.md)
* [MT4Account — ພາບລວມຫຼັກ](../MT4Account/MT4Account.Master.Overview.md)
* [ເອກະສານອ້າງອີງ return code](../All_Guides/RETURN_CODES_REFERENCE.md)
* [ການຈັດການ gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
