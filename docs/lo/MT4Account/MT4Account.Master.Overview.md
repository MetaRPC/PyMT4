# MT4Account — ພາບລວມຫຼັກ

> ໜ້າດຽວເພື່ອເຂົ້າໃຈໄວ: client gRPC ລະດັບຕ່ຳສຳລັບ MetaTrader 4. ຂ້າມໄປຫາພາບລວມຂອງກຸ່ມ ຫຼື ສະເປັກ method ໃດກໍໄດ້ຈາກນີ້.

`MT4Account` ແມ່ນ **ຊັ້ນ 1** — ເອີ້ນ gRPC/protobuf ໂດຍກົງໄປຫາ gateway ຂອງ terminal MT4. `MT4Service` (typed facade) ແລະ `MT4Sugar` (ຕົວຊ່ວຍລະດັບສູງ) ສ້າງຢູ່ເທິງມັນ.

ມັນເປີດ **25 method ຫຼັກ** ໃນ 5 ກຸ່ມ (ບວກຕົວຊ່ວຍການເຊື່ອມຕໍ່ ແລະ stream). MT4 ມີລາຍການ order ດຽວ — ບໍ່ແຍກ position/deal, ບໍ່ມີ Depth-of-Market, `order_check` ຫຼື `order_calc_*` (ສິ່ງເຫຼົ່ານັ້ນມີສະເພາະ MT5).

---

## 🚦 ເລີ່ມທີ່ນີ້ — ພາບລວມຂອງແຕ່ລະພາກ

* **[1. ຂໍ້ມູນບັນຊີ — ພາບລວມ](./1.%20Account_Information/Account_Information.Overview.md)**  
  ພາບລວມບັນຊີພ້ອມຜົນງານ: ຍອດເງິນ/equity/margin, ສະຖິຕິການເທຣດ, ເສັ້ນ equity ແລະຄ່າສູງສຸດ/ຕ່ຳສຸດຂອງ P/L ທີ່ຍັງບໍ່ຮັບຮູ້.
* **[2. order ແລະ ປະຫວັດ — ພາບລວມ](./2.%20Orders_History/Orders_History.Overview.md)**  
  order ທີ່ເປີດຢູ່ປັດຈຸບັນ (ຕະຫຼາດ + pending), ລາຍການ ticket ຂອງພວກມັນ, ແລະປະຫວັດ order ທີ່ປິດແລ້ວ.
* **[3. ສັນຍາລັກ ແລະ ລາຄາ — ພາບລວມ](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  ລາຍການສັນຍາລັກ, ລາຄາສົດ, ປະຫວັດແທ່ງ OHLC, ພາຣາມິເຕີຕໍ່ສັນຍາລັກ, ຄ່າ tick, ການເລືອກ Market Watch ແລະເຂດເວລາຂອງເຊີບເວີ.
* **[4. ການດຳເນີນການເທຣດ — ພາບລວມ](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  ສົ່ງ order ຕະຫຼາດ/pending, ແກ້ SL/TP/ລາຄາ, ປິດ ຫຼື ລຶບ, ແລະ close-by.
* **[5. method Streaming — ພາບລວມ](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  async generator ແບບເວລາຈິງ: tick, ເຫດການເທຣດ, ລາຍການ ticket ແລະກຳໄລຂອງ order ທີ່ເປີດຢູ່.

---

## 🧭 ກຸ່ມ method

| ກຸ່ມ | method |
|-------|---------|
| ຂໍ້ມູນບັນຊີ | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| order ແລະ ປະຫວັດ | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| ສັນຍາລັກ ແລະ ລາຄາ | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| ການດຳເນີນການເທຣດ | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| method Streaming | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 ຮູບແບບການໃຊ້ (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> ທຸກ method ເປັນ `async` ແລະຕ້ອງໃຊ້ `await`. ຂໍ້ຜິດພາດຈະປາກົດເປັນ exception
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — ເບິ່ງ
> [ເອກະສານອ້າງອີງ return code](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## ເບິ່ງເພີ່ມ

* [ເອກະສານອ້າງອີງການໃຊ້ ENUM](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [ການຈັດການ stream gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [ພາບລວມ MT4Service](../MT4Service/MT4Service.Overview.md) · [ເອກະສານອ້າງອີງ MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
