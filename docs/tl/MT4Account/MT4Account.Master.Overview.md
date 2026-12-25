# MT4Account — Pangkalahatang-ideya

> Isang page para mabilis kang maka-orient: ang low-level gRPC client para sa MetaTrader 4. Tumalon mula rito sa pangkalahatang-ideya ng anumang grupo o sa spec ng method.

Ang `MT4Account` ay **Layer 1** — direktang gRPC/protobuf na tawag sa MT4 terminal gateway. Nakapatong dito ang `MT4Service` (typed facade) at `MT4Sugar` (high-level helpers).

Naglalabas ito ng **25 feature method** sa 5 grupo (plus connection at stream helpers). May iisang order list ang MT4 — walang hati ng positions/deals, Depth-of-Market, `order_check` o `order_calc_*` (MT5-only ang mga iyon).

---

## 🚦 Magsimula rito — Mga Pangkalahatang-ideya ng Seksyon

* **[1. Impormasyon ng Account — Pangkalahatang-ideya](./1.%20Account_Information/Account_Information.Overview.md)**  
  Snapshot ng account plus performance: balance/equity/margin, trade statistics, equity curve at unrealized-P/L extrema.
* **[2. Mga Order at History — Pangkalahatang-ideya](./2.%20Orders_History/Orders_History.Overview.md)**  
  Kasalukuyang bukas na mga order (market + pending), ang kanilang mga ticket list, at history ng mga closed order.
* **[3. Mga Symbol at Quote — Pangkalahatang-ideya](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  Listahan ng symbol, live quotes, OHLC bar history, mga parameter bawat symbol, tick value, pagpili sa Market Watch at timezone ng server.
* **[4. Mga Trading Operation — Pangkalahatang-ideya](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  Magpadala ng market/pending order, baguhin ang SL/TP/presyo, isara o burahin, at close-by.
* **[5. Mga Streaming Method — Pangkalahatang-ideya](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  Real-time async generator: ticks, trade events, ticket lists at kita ng open order.

---

## 🧭 Mga grupo ng method

| Grupo | Mga Method |
|-------|---------|
| Impormasyon ng Account | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Mga Order at History | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Mga Symbol at Quote | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| Mga Trading Operation | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Mga Streaming Method | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 Pattern ng paggamit (Python async/await)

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

> Bawat method ay `async` at kailangang i-await. Lumalabas ang mga error bilang exception
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — tingnan ang
> [Sanggunian ng Return Code](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Tingnan din

* [Sanggunian sa Paggamit ng ENUMS](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [Pamamahala ng gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service — Pangkalahatang-ideya](../MT4Service/MT4Service.Overview.md) · [Sanggunian ng MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
