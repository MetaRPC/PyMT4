# MT4Sugar — ទិដ្ឋភាពទូទៅ

> **API កម្រិតខ្ពស់**៖ ការហៅមួយបន្ទាត់, SL/TP តាម pip, ការគណនាទំហំតាមហានិភ័យ, trailing stop, watcher និង waiter។ ចំណុចចាប់ផ្តើមល្អបំផុតសម្រាប់ strategy ភាគច្រើន។

`MT4Sugar` គឺជា **ស្រទាប់ទី ៣**។ វាស្ថិតនៅលើ [`MT4Service`](../MT4Service/MT4Service.Overview.md) ហើយបម្លែងប្រតិបត្តិការដើមទៅជាការហៅមួយបន្ទាត់ងាយស្រួល — អ្នកបញ្ជូន symbol, lots, pip និងតម្លៃ ហើយវាគ្រប់គ្រងការធ្វើឱ្យស្តង់ដារ ការផ្គូផ្គង enum និងការងារខាងក្រោយ។

```
MT4Sugar    (HIGH)   ការហៅមួយបន្ទាត់, ទំហំតាមហានិភ័យ, trailing, watcher  ← អ្នកនៅទីនេះ
MT4Service  (MID)    facade ងាយប្រើលើ MT4Account
MT4Account  (LOW)    gRPC / protobuf ផ្ទាល់
```

ទទួល instance ពី service ដែលបានភ្ជាប់៖

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← API កម្រិតខ្ពស់

    # ការហៅមួយបន្ទាត់៖
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` ក៏គាំទ្រ `async with` សម្រាប់ការប្រើក្នុង scope ផងដែរ។

---

## 🚦 ក្រុម method

* **[1. ការភ្ជាប់ និងតម្លៃលំនាំដើម](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. តម្លៃ និងសម្រង់តម្លៃ](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. គណិតវិទ្យា symbol និងការធ្វើឱ្យស្តង់ដារ](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. ការគណនាទំហំតាមហានិភ័យ](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. ការដាក់ order](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. ការគ្រប់គ្រង order](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing និង Breakeven](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher និង Waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. ព័ត៌មាន order និង exposure](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 កិច្ចព្រមព្រៀង

* **ប្រើ pip មិនមែន point។** SL/TP និងចម្ងាយគិតជា **pip** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar បម្លែងទៅជាតម្លៃតាមទំហំ pip របស់ symbol។
* **`lots` ត្រូវបញ្ជូនតាម keyword តែប៉ុណ្ណោះ** នៅលើ method ដាក់ order (`buy_market("EURUSD", lots=0.01)`)។
* **ការធ្វើឱ្យស្តង់ដារធ្វើដោយស្វ័យប្រវត្តិ។** lots ត្រូវបានកែឱ្យស្របនឹងជំហាន volume ហើយតម្លៃត្រូវបានកែតាមខ្ទង់ទសភាគរបស់ symbol។
* **តម្លៃលំនាំដើម។** `set_defaults(...)` កំណត់ symbol/magic/deviation/risk លំនាំដើមដែលប្រើឡើងវិញក្នុងការហៅបន្ទាប់; `with_defaults(...)` គឺជាការជំនួសក្នុង scope។
* **កំហុស** បោះ subclass របស់ `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — មើល [ឯកសារយោង Return Code](../All_Guides/RETURN_CODES_REFERENCE.md)។

---

## មើលផងដែរ

* [MT4Service — ទិដ្ឋភាពទូទៅ](../MT4Service/MT4Service.Overview.md)
* [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account/MT4Account.Master.Overview.md)
* [ឯកសារយោង Return Code](../All_Guides/RETURN_CODES_REFERENCE.md)
* [ការគ្រប់គ្រង gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
