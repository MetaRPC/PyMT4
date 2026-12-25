# MT4Account — 总览

> 快速了解 MetaTrader 4 的底层 gRPC 客户端。可从此处跳转到各组概览或方法说明。

`MT4Account` 是 **第 1 层**——直接通过 gRPC/protobuf 调用 MT4 终端 gateway。`MT4Service`（typed facade）和 `MT4Sugar`（高级辅助方法）都构建在它之上。

它在 5 个分组中提供 **25 个主要方法**（另有连接和 stream 辅助方法）。MT4 使用单一订单列表——没有持仓/成交拆分，也没有 Depth-of-Market、`order_check` 或 `order_calc_*`（这些仅适用于 MT5）。

---

## 🚦 从这里开始 — 分组概览

* **[1. 账户信息 — 概览](./1.%20Account_Information/Account_Information.Overview.md)**  
  账户快照与表现数据：余额/净值/保证金、交易统计、净值曲线和未实现 P/L 极值。
* **[2. 订单与历史记录 — 概览](./2.%20Orders_History/Orders_History.Overview.md)**  
  当前未结订单（市价单 + 挂单）、对应的 ticket 列表，以及已平仓订单历史。
* **[3. 品种与报价 — 概览](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  品种列表、实时报价、OHLC 柱线历史、品种参数、Tick 价值、Market Watch 选择和服务器时区。
* **[4. 交易操作 — 概览](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  发送市价单/挂单，修改 SL/TP/价格，平仓或删除订单，以及对冲平仓。
* **[5. Streaming 方法 — 概览](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  实时 async generator：Tick、交易事件、ticket 列表和未结订单盈亏。

---

## 🧭 方法分组

| 分组 | 方法 |
|-------|---------|
| 账户信息 | `account_summary`、`trade_stats`、`trade_unrealized_pl`、`equity_history`、`trade_stats_equity_history` |
| 订单与历史记录 | `opened_orders`、`opened_orders_tickets`、`orders_history` |
| 品种与报价 | `symbols`、`quote`、`quote_many`、`quote_history`、`symbol_params_many`、`tick_value_with_size`、`symbol_select`、`server_timezone` |
| 交易操作 | `order_send`、`order_modify`、`order_close_delete`、`order_close_by` |
| Streaming 方法 | `on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`、`on_connect_state` |

---

## 🔌 使用方式（Python async/await）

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

> 所有方法都是 `async`，调用时必须使用 `await`。错误会以异常形式抛出（`ApiExceptionMT4` / `ConnectExceptionMT4`）；参见[返回码参考](../All_Guides/RETURN_CODES_REFERENCE.md)。

---

## 另请参阅

* [ENUM 使用参考](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC Stream 管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service 概览](../MT4Service/MT4Service.Overview.md) · [MT4Sugar 参考](../MT4Sugar/MT4Sugar.Master.Overview.md)
