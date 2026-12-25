# MT4Account — Streaming 方法 — 概览

> 实时 async generator：Tick、交易事件、订单 ticket 列表和未结订单盈亏。

## 📁 本组内容

* **[品种 Tick 流](on_symbol_tick.md)** — 订阅一个或多个品种的实时 Tick（Bid/Ask）更新。
* **[交易事件流](on_trade.md)** — 订阅交易事件（订单开立、更新和移除）。
* **[未结订单 Ticket 流](on_opened_orders_tickets.md)** — 通过轮询式 stream 实时获取未结持仓和挂单的 ticket 列表。
* **[未结订单盈亏流](on_opened_orders_profit.md)** — 接收未结订单的盈亏更新，以及账户快照。
* **[连接状态流](on_connect_state.md)** — 订阅终端连接状态变化。

---

## 快速选择

| 方法 | 功能 |
|--------|--------------|
| `on_symbol_tick` | 订阅一个或多个品种的实时 Tick（Bid/Ask）更新。 |
| `on_trade` | 订阅交易事件（订单开立、更新和移除）。 |
| `on_opened_orders_tickets` | 通过轮询式 stream 实时获取未结持仓和挂单的 ticket 列表。 |
| `on_opened_orders_profit` | 接收未结订单的盈亏更新，以及账户快照。 |
| `on_connect_state` | 订阅终端连接状态变化。 |

---

* **返回：**[MT4Account 总览](../MT4Account.Master.Overview.md)
