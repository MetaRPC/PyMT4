# MT4Account — ទិដ្ឋភាពទូទៅ

> ទំព័រមួយសម្រាប់ស្គាល់រហ័ស៖ កម្មវិធីភ្ញៀវ gRPC កម្រិតទាបសម្រាប់ MetaTrader 4។ លោតទៅទិដ្ឋភាពទូទៅនៃក្រុមណាមួយ ឬលក្ខណៈបច្ចេកទេសនៃ method ពីទីនេះ។

`MT4Account` គឺជា **ស្រទាប់ទី ១** — ការហៅ gRPC/protobuf ផ្ទាល់ទៅ gateway របស់ terminal MT4។ `MT4Service` (facade មានប្រភេទ) និង `MT4Sugar` (ជំនួយកម្រិតខ្ពស់) ត្រូវបានសាងសង់ពីលើវា។

វាបង្ហាញ **method មុខងារ ២៥** ក្នុង ៥ ក្រុម (បូកជំនួយការភ្ជាប់ និង stream)។ MT4 មានបញ្ជី order តែមួយ — គ្មានការបំបែក positions/deals, Depth-of-Market, `order_check` ឬ `order_calc_*` (ទាំងនោះមានតែក្នុង MT5)។

---

## 🚦 ចាប់ផ្តើមនៅទីនេះ — ទិដ្ឋភាពទូទៅនៃផ្នែក

* **[1. ព័ត៌មានគណនី — ទិដ្ឋភាពទូទៅ](./1.%20Account_Information/Account_Information.Overview.md)**  
  រូបថតគណនី និងលទ្ធផល៖ balance/equity/margin, ស្ថិតិជួញដូរ, ខ្សែកោង equity និងចំណុចខ្លាំងនៃ P/L មិនទាន់សម្រេច។
* **[2. Order និងប្រវត្តិ — ទិដ្ឋភាពទូទៅ](./2.%20Orders_History/Orders_History.Overview.md)**  
  order ដែលកំពុងបើក (market + pending), បញ្ជី ticket របស់ពួកវា និងប្រវត្តិ order ដែលបានបិទ។
* **[3. Symbol និងតម្លៃ — ទិដ្ឋភាពទូទៅ](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  បញ្ជី symbol, តម្លៃផ្ទាល់, ប្រវត្តិរបារ OHLC, ប៉ារ៉ាម៉ែត្រតាម symbol, តម្លៃ tick, ការជ្រើស Market Watch និងតំបន់ម៉ោងម៉ាស៊ីនមេ។
* **[4. ប្រតិបត្តិការជួញដូរ — ទិដ្ឋភាពទូទៅ](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  ផ្ញើ order market/pending, កែ SL/TP/តម្លៃ, បិទ ឬលុប និង close-by។
* **[5. Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  async generator ពេលវេលាពិត៖ tick, ព្រឹត្តិការណ៍ជួញដូរ, បញ្ជី ticket និងចំណេញនៃ order ដែលបើក។

---

## 🧭 ក្រុម method

| ក្រុម | Method |
|-------|---------|
| ព័ត៌មានគណនី | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Order និងប្រវត្តិ | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Symbol និងតម្លៃ | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| ប្រតិបត្តិការជួញដូរ | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Method ស្ទ្រីម | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 របៀបប្រើ (Python async/await)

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

> method ទាំងអស់ជា `async` ហើយត្រូវ await។ កំហុសបង្ហាញជា exception
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — មើល
> [ឯកសារយោង Return Codes](../All_Guides/RETURN_CODES_REFERENCE.md)។

---

## មើលផងដែរ

* [ឯកសារយោងការប្រើ ENUMS](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [ការគ្រប់គ្រង gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [ទិដ្ឋភាពទូទៅ MT4Service](../MT4Service/MT4Service.Overview.md) · [ឯកសារយោង MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
