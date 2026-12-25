# MT4Service — 概览

> **中层 facade**：提供与 `MT4Account` 相同的操作，但使用更顺手的 Python 签名，并自动解包结果。

`MT4Service` 是 **第 2 层**。它封装已连接的 [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md)，并且：

* 接受 **字符串 enum**（`timeframe="H1"`、`sort="open_desc"`），无需传 protobuf 常量；
* 将 protobuf 容器**解包**为普通 Python 列表；
* 接受更直观的关键字参数（`side`、`lots`、`sl`、`tp`、`magic`），并将其映射到底层 request；
* 提供**合理的默认值**（例如为 `quote_history` 设置历史时间范围）。

更高层的一行式调用和风险仓位计算由上一层 [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) 提供（可通过 `service.sugar` 访问）。

```
MT4Sugar    (HIGH)   一行式调用、风险仓位计算、监控
MT4Service  (MID)    便捷 facade  ← 当前所在层
MT4Account  (LOW)    原始 gRPC / protobuf 调用
```

---

## 🚦 方法分组

每组内容集中在一个页面中，点击链接查看详情。

* **[1. 账户信息](./1.%20Account_Information.md)** — `account_summary`、`trade_stats`、`trade_unrealized_pl`、`equity_history`、`trade_stats_equity_history`
* **[2. 订单与历史记录](./2.%20Orders_History.md)** — `opened_orders`、`opened_orders_tickets`、`orders_history`
* **[3. 品种与报价](./3.%20Symbols_Quotes.md)** — `symbols`、`quote`、`quote_many`、`quote_history`、`symbol_params_many`、`tick_value_with_size`、`symbol_select`、`server_timezone`
* **[4. 交易操作](./4.%20Trading_Operations.md)** — `order_send`、`order_modify`、`order_close_delete`、`order_close_by`，以及 `MT4ServiceTrade` 辅助方法（`buy_market`、`sell_market`、`buy_limit`/`stop`、`sell_limit`/`stop`、`close`、`close_partial`、`close_by`、`modify_sl_tp`、`set_trade_defaults`、`order_send_with_defaults`）
* **[5. Streaming 方法](./5.%20Streaming_Methods.md)** — `on_symbol_tick`、`on_trade`、`on_opened_orders_tickets`、`on_opened_orders_profit`、`on_connect_state`

---

## 🔌 连接与生命周期管理

`MT4Service` 封装 `MT4Account`；可以通过其中任意一个对象建立连接。

| 方法 | 说明 |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | 通过经纪商服务器名称连接。 |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | 连接到指定终端 host/port。 |
| `reconnect()` | 重新建立会话。 |
| `disconnect(delete=False)` | 释放会话。 |
| `get_headers()` | 获取当前 gRPC metadata headers。 |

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

## 🧩 `sugar` 属性

`service.sugar` 会返回一个已绑定到当前 service 的 [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)，供调用高层 API：

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ 交易辅助方法 — `MT4ServiceTrade`

便捷下单方法位于小型配套类 `MT4ServiceTrade` 中，该类基于 `MT4Service` 构建：

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="我的 bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

相关说明见[4. 交易操作](./4.%20Trading_Operations.md)。

---

## 另请参阅

* [MT4Account — 总览](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar 参考](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [返回码参考](../All_Guides/RETURN_CODES_REFERENCE.md)
