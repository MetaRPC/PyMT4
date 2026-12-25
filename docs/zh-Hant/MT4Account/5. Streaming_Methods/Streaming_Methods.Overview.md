# MT4Account — 串流方法 — 總覽

> 即時 async generator：tick、交易事件、ticket 清單與未平倉訂單盈虧。

## 📁 本組內容

* **[商品 Tick 串流](on_symbol_tick.md)** — 訂閱一個或多個商品的即時 tick（bid/ask）更新。
* **[交易事件串流](on_trade.md)** — 訂閱交易事件（訂單開立、更新、移除）。
* **[未平倉訂單 Ticket 串流](on_opened_orders_tickets.md)** — 以輪詢式串流取得未平倉持倉與掛單的即時 ticket 清單。
* **[未平倉訂單盈虧串流](on_opened_orders_profit.md)** — 串流未平倉訂單的盈虧更新（並附帳戶快照）。
* **[連線狀態串流](on_connect_state.md)** — 訂閱終端機連線狀態變化。

---

## 快速選擇

| 方法 | 功能 |
|--------|--------------|
| `on_symbol_tick` | 訂閱一個或多個商品的即時 tick（bid/ask）更新。 |
| `on_trade` | 訂閱交易事件（訂單開立、更新、移除）。 |
| `on_opened_orders_tickets` | 以輪詢式串流取得未平倉持倉與掛單的即時 ticket 清單。 |
| `on_opened_orders_profit` | 串流未平倉訂單的盈虧更新（並附帳戶快照）。 |
| `on_connect_state` | 訂閱終端機連線狀態變化。 |

---

* **回到：** [MT4Account — 總覽](../MT4Account.Master.Overview.md)
