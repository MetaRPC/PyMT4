# MT4Sugar — 总览

> **高层 API**：一行式调用、按 pip 设置 SL/TP、风险仓位计算、移动止损、watcher 和 waiter。大多数策略都可以从这里开始。

`MT4Sugar` 是 **第 3 层**。它构建在 [`MT4Service`](../MT4Service/MT4Service.Overview.md) 之上，将底层操作封装成方便调用的方法——传入品种、手数、pip 和价格后，它会处理规范化、enum 映射及底层调用。

```
MT4Sugar    (HIGH)   一行式调用、风险仓位、移动止损、watcher  ← 当前所在层
MT4Service  (MID)    MT4Account 的便捷 facade
MT4Account  (LOW)    原始 gRPC / protobuf 调用
```

从已连接的 service 获取实例：

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← 高层 API

    # 便捷调用：
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` 也支持使用 `async with` 管理作用域内的生命周期。

---

## 🚦 方法分组

* **[1. 连接与默认值](./1.%20Connection_Defaults.md)** — `ensure_connected`、`ping`、`set_defaults`、`with_defaults`、`ensure_symbol`、`diag_snapshot`、`disconnect`
* **[2. 价格与报价](./2.%20Prices_Quotes.md)** — `last_quote`、`mid_price`、`quotes`、`spread_pips`、`ticks`、`bars`、`wait_price`
* **[3. 品种计算与规范化](./3.%20Symbol_Math.md)** — `point`、`digits`、`pip_size`、`pips_to_price`、`price_to_pips`、`normalize_price`、`normalize_lot`、`tick_value`
* **[4. 风险仓位计算](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`、`calc_cash_risk`、`breakeven_price`
* **[5. 下单](./5.%20Order_Entry.md)** — `buy_market`、`sell_market`、`buy_limit`、`sell_limit`、`buy_stop`、`sell_stop`、`place_order`
* **[6. 订单管理](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`、`modify_sl_tp_by_price`、`close`、`close_partial`、`close_by`、`close_by_tickets`、`close_all`、`cancel_pendings`
* **[7. 移动止损与保本](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`、`unset_trailing_stop`、`auto_breakeven`、`close_by_breakeven`
* **[8. Watcher 与 Waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`、`watch_trades`、`watch_opened_orders`、`watch_profit`、`watch_tickets`、`unwatch`、`wait_filled`、`wait_closed`
* **[9. 订单信息与敞口](./9.%20Order_Info.md)** — `find_orders`、`orders_for_symbol`、`positions_value`、`exposure_summary`

---

## 🧩 约定

* **使用 pip，而不是 points。**SL/TP 和距离均以 **pip** 表示（`sl_pips`、`tp_pips`、`distance_pips`）；Sugar 会根据品种的 pip 大小换算成价格。
* **下单方法中的 `lots` 只能按关键字传入**（`buy_market("EURUSD", lots=0.01)`）。
* **自动规范化参数。**手数会按交易量步长调整，价格会按品种的小数位数取整。
* **默认值。**`set_defaults(...)` 可设置后续调用复用的默认品种/magic/deviation/risk；`with_defaults(...)` 用于设置作用域内的临时默认值。
* **错误**会抛出 `MT4Error` 子类（`OrderRejected`、`ModifyRejected` 等）；参见[返回码参考](../All_Guides/RETURN_CODES_REFERENCE.md)。

---

## 另请参阅

* [MT4Service — 概览](../MT4Service/MT4Service.Overview.md)
* [MT4Account — 总览](../MT4Account/MT4Account.Master.Overview.md)
* [返回码参考](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC Stream 管理](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
