# MT4Service — ພາບລວມ

> **facade ລະດັບກາງ**: ການດຳເນີນງານດຽວກັນກັບ `MT4Account` ແຕ່ໃຊ້ລາຍເຊັນ Python ທີ່ໃຊ້ງ່າຍກວ່າ ແລະຜົນທີ່ຖອດອອກແລ້ວ.

`MT4Service` ແມ່ນ **ຊັ້ນທີ 2**. ມັນຫໍ່ [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) ທີ່ເຊື່ອມຕໍ່ແລ້ວ ແລະ:

* ຮັບ **enum ແບບສະຕຣິງ** (`timeframe="H1"`, `sort="open_desc"`) ແທນຄ່າຄົງທີ່ protobuf,
* **ຖອດ** container ຂອງ protobuf ອອກເປັນ list ທຳມະດາຂອງ Python,
* ຮັບ **ຊື່ keyword ທີ່ໃຊ້ງ່າຍ** (`side`, `lots`, `sl`, `tp`, `magic`) ແລະແມັບໄປຫາ request ດິບ,
* ໃສ່ **ຄ່າ default ທີ່ເໝາະສົມ** (ເຊັ່ນ ຊ່ວງປະຫວັດສຳລັບ `quote_history`).

ຄຳສັ່ງແຖວດຽວລະດັບສູງ ແລະການຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງຢູ່ຊັ້ນຖັດໄປໃນ [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (ເຂົ້າເຖິງໄດ້ຜ່ານ `service.sugar`).

```
MT4Sugar    (HIGH)   ຄຳສັ່ງແຖວດຽວ, ຄຳນວນຂະໜາດຕາມຄວາມສ່ຽງ, watcher
MT4Service  (MID)    facade ທີ່ໃຊ້ງ່າຍ  ← ທ່ານຢູ່ທີ່ນີ້
MT4Account  (LOW)    gRPC / protobuf ດິບ
```

---

## 🚦 ກຸ່ມ method

ແຕ່ລະກຸ່ມຖືກອະທິບາຍໃນໜ້າດຽວ; ຕິດຕາມລິ້ງ.

* **[1. ຂໍ້ມູນບັນຊີ](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Order ແລະ ປະຫວັດ](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. ສັນຍາລັກ ແລະ ລາຄາ](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. ການດຳເນີນການເທຣດ](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** method ຊ່ວຍຂອງ `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. method ແບບ Streaming](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 ການເຊື່ອມຕໍ່ ແລະ ວົງຈອນຊີວິດ

`MT4Service` ຫໍ່ `MT4Account`; ເຊື່ອມຕໍ່ຜ່ານອັນໃດອັນໜຶ່ງກໍໄດ້.

| method | ຄຳອະທິບາຍ |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | ເຊື່ອມຕໍ່ຜ່ານຊື່ເຊີບເວີຂອງໂບຣກເກີ. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | ເຊື່ອມຕໍ່ຫາ host/port ຂອງ terminal. |
| `reconnect()` | ສ້າງ session ຄືນໃໝ່. |
| `disconnect(delete=False)` | ປ່ອຍ session. |
| `get_headers()` | header metadata ຂອງ gRPC ປັດຈຸບັນ. |

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)

    s = await service.account_summary()
    print(s.account_balance, s.account_equity)

    await account.channel.close()

asyncio.run(main())
```

---

## 🧩 ຄຸນສົມບັດ `sugar`

`service.sugar` ສົ່ງຄືນ [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ທີ່ພ້ອມໃຊ້ ແລະຜູກກັບ service ນີ້ — API ລະດັບສູງ:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ method ຊ່ວຍເທຣດ — `MT4ServiceTrade`

method ຊ່ວຍສົ່ງ order ທີ່ສະດວກຢູ່ໃນ class ຄູ່ຂະໜາດນ້ອຍ `MT4ServiceTrade` ທີ່ສ້າງເທິງ `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="bot ຂອງຂ້ອຍ")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

ພວກມັນຖືກອະທິບາຍໃນ [4. ການດຳເນີນການເທຣດ](./4.%20Trading_Operations.md).

---

## ເບິ່ງເພີ່ມ

* [MT4Account — ພາບລວມຫຼັກ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar — ເອກະສານອ້າງອີງ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [ເອກະສານອ້າງອີງ Return Code](../All_Guides/RETURN_CODES_REFERENCE.md)
