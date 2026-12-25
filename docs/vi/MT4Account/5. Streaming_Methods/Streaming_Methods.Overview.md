# MT4Account — Phương thức streaming — Tổng quan

> Real-time async generators: ticks, trade events, ticket lists and open-order profit.

## 📁 What lives here

* **[Symbol Tick Streaming](on_symbol_tick.md)** — Subscribe to real-time tick (bid/ask) updates for one or more symbols.
* **[Trade Events Streaming](on_trade.md)** — Subscribe to trade events (orders opened, updated, removed).
* **[Opened Order Tickets Streaming](on_opened_orders_tickets.md)** — Poll-stream the live lists of open position & pending-order tickets.
* **[Open-Order Profit Streaming](on_opened_orders_profit.md)** — Streaming open-order profit/loss updates (plus an account snapshot).
* **[Connection State Streaming](on_connect_state.md)** — Subscribe to terminal trạng thái kết nối changes.

---

## Quick choose

| Method | What it does |
|--------|--------------|
| `on_symbol_tick` | Subscribe to real-time tick (bid/ask) updates for one or more symbols. |
| `on_trade` | Subscribe to trade events (orders opened, updated, removed). |
| `on_opened_orders_tickets` | Poll-stream the live lists of open position & pending-order tickets. |
| `on_opened_orders_profit` | Streaming open-order profit/loss updates (plus an account snapshot). |
| `on_connect_state` | Subscribe to terminal trạng thái kết nối changes. |

---

* **Quay lại:** [MT4Account — Tổng quan chính](../MT4Account.Master.Overview.md)
