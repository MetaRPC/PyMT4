# MT4Account — Mga Streaming Method — Pangkalahatang-ideya

> Real-time async generator: ticks, trade events, ticket lists at kita ng open order.

## 📁 Ano ang nandito

* **[Stream ng Symbol Tick](on_symbol_tick.md)** — Mag-subscribe sa real-time tick (bid/ask) updates para sa isa o higit pang symbol.
* **[Stream ng Trade Event](on_trade.md)** — Mag-subscribe sa trade events (mga order na nabuksan, na-update, naalis).
* **[Stream ng Ticket ng Bukas na Order](on_opened_orders_tickets.md)** — Poll-stream ang live lists ng ticket ng open position at pending order.
* **[Stream ng Kita ng Bukas na Order](on_opened_orders_profit.md)** — I-stream ang mga update ng kita/pagkalugi ng open order (plus snapshot ng account).
* **[Stream ng Estado ng Koneksyon](on_connect_state.md)** — Mag-subscribe sa mga pagbabago ng connection state ng terminal.

---

## Mabilisang pagpili

| Method | Ano ang ginagawa nito |
|--------|--------------|
| `on_symbol_tick` | Mag-subscribe sa real-time tick (bid/ask) updates para sa isa o higit pang symbol. |
| `on_trade` | Mag-subscribe sa trade events (mga order na nabuksan, na-update, naalis). |
| `on_opened_orders_tickets` | Poll-stream ang live lists ng ticket ng open position at pending order. |
| `on_opened_orders_profit` | I-stream ang mga update ng kita/pagkalugi ng open order (plus snapshot ng account). |
| `on_connect_state` | Mag-subscribe sa mga pagbabago ng connection state ng terminal. |

---

* **Bumalik sa:** [MT4Account — Pangkalahatang-ideya](../MT4Account.Master.Overview.md)
