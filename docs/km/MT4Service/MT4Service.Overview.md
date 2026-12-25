# MT4Service — ទិដ្ឋភាពទូទៅ

> **facade កម្រិតមធ្យម**៖ ប្រតិបត្តិការដូច `MT4Account` ប៉ុន្តែមានទម្រង់ហៅ Python ងាយប្រើជាង និងលទ្ធផលដែលបានបំបែក។

`MT4Service` គឺជា **ស្រទាប់ទី ២**។ វារុំ [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) ដែលបានភ្ជាប់ ហើយ៖

* ទទួល **enum ជា string** (`timeframe="H1"`, `sort="open_desc"`) ជំនួសថេរ protobuf,
* **បំបែក** container protobuf ទៅជា list Python ធម្មតា,
* ទទួល **ឈ្មោះ keyword ងាយប្រើ** (`side`, `lots`, `sl`, `tp`, `magic`) ហើយផ្គូផ្គងទៅ request ដើម,
* បំពេញ **default សមស្រប** (ឧ. ចន្លោះប្រវត្តិសម្រាប់ `quote_history`)។

ប្រតិបត្តិការមួយបន្ទាត់កម្រិតខ្ពស់ និងការគណនាទំហំតាមហានិភ័យ ស្ថិតនៅស្រទាប់ខាងលើក្នុង [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (ចូលបានតាម `service.sugar`)។

```
MT4Sugar    (ខ្ពស់)   ប្រតិបត្តិការមួយបន្ទាត់ ការគណនាទំហំតាមហានិភ័យ watcher
MT4Service  (មធ្យម)   facade ងាយប្រើ  ← អ្នកនៅទីនេះ
MT4Account  (ទាប)    gRPC / protobuf ដើម
```

---

## 🚦 ក្រុម method

ក្រុមនីមួយៗមានឯកសារក្នុងទំព័រតែមួយ; តាមតំណ។

* **[1. ព័ត៌មានគណនី](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Order និងប្រវត្តិ](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Symbol និងតម្លៃ](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. ប្រតិបត្តិការជួញដូរ](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** method ជំនួយ `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Method សម្រាប់ Streaming](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 ការភ្ជាប់ និងវដ្តជីវិត

`MT4Service` រុំ `MT4Account`; ភ្ជាប់តាមវត្ថុណាមួយក៏បាន។

| Method | ការពិពណ៌នា |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | ភ្ជាប់តាមឈ្មោះ server របស់ broker។ |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | ភ្ជាប់ទៅ host/port របស់ terminal។ |
| `reconnect()` | បង្កើត session ឡើងវិញ។ |
| `disconnect(delete=False)` | ដោះលែង session។ |
| `get_headers()` | header metadata gRPC បច្ចុប្បន្ន។ |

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

## 🧩 លក្ខណៈ `sugar`

`service.sugar` ត្រឡប់ [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ដែលរួចរាល់ និងភ្ជាប់នឹង service នេះ — API កម្រិតខ្ពស់៖

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ Method ជំនួយជួញដូរ — `MT4ServiceTrade`

method ជំនួយ order ងាយប្រើ ស្ថិតក្នុងថ្នាក់ដៃគូតូច `MT4ServiceTrade` ដែលសាងលើ `MT4Service`៖

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="bot របស់ខ្ញុំ")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

ពួកវាមានឯកសារក្នុង [4. ប្រតិបត្តិការជួញដូរ](./4.%20Trading_Operations.md)។

---

## មើលផងដែរ

* [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account/MT4Account.Master.Overview.md)
* [ឯកសារយោង MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [ឯកសារយោង Return Code](../All_Guides/RETURN_CODES_REFERENCE.md)
