# MT4Account — Method ស្ទ្រីម — ទិដ្ឋភាពទូទៅ

> async generator ពេលវេលាពិត៖ tick, ព្រឹត្តិការណ៍ជួញដូរ, បញ្ជី ticket និងចំណេញនៃ order ដែលបើក។

## 📁 អ្វីដែលមាននៅទីនេះ

* **[ស្ទ្រីម Tick នៃ Symbol](on_symbol_tick.md)** — ជាវការអាប់ដេត tick (bid/ask) ពេលវេលាពិតសម្រាប់ symbol មួយ ឬច្រើន។
* **[ស្ទ្រីមព្រឹត្តិការណ៍ជួញដូរ](on_trade.md)** — ជាវព្រឹត្តិការណ៍ជួញដូរ (order បើក, អាប់ដេត, ដកចេញ)។
* **[ស្ទ្រីម Ticket នៃ Order ដែលបើក](on_opened_orders_tickets.md)** — ស្ទ្រីមតាមការស្ទង់មើលបញ្ជី ticket ផ្ទាល់នៃ position បើក និង pending order។
* **[ស្ទ្រីមចំណេញនៃ Order ដែលបើក](on_opened_orders_profit.md)** — ស្ទ្រីមការអាប់ដេតចំណេញ/ខាតនៃ order ដែលបើក (ព្រមទាំងរូបថតគណនី)។
* **[ស្ទ្រីមស្ថានភាពការភ្ជាប់](on_connect_state.md)** — ជាវការផ្លាស់ប្តូរស្ថានភាពការភ្ជាប់របស់ terminal។

---

## ជ្រើសរើសរហ័ស

| Method | អ្វីដែលវាធ្វើ |
|--------|--------------|
| `on_symbol_tick` | ជាវការអាប់ដេត tick (bid/ask) ពេលវេលាពិតសម្រាប់ symbol មួយ ឬច្រើន។ |
| `on_trade` | ជាវព្រឹត្តិការណ៍ជួញដូរ (order បើក, អាប់ដេត, ដកចេញ)។ |
| `on_opened_orders_tickets` | ស្ទ្រីមតាមការស្ទង់មើលបញ្ជី ticket ផ្ទាល់នៃ position បើក និង pending order។ |
| `on_opened_orders_profit` | ស្ទ្រីមការអាប់ដេតចំណេញ/ខាតនៃ order ដែលបើក (ព្រមទាំងរូបថតគណនី)។ |
| `on_connect_state` | ជាវការផ្លាស់ប្តូរស្ថានភាពការភ្ជាប់របស់ terminal។ |

---

* **ត្រឡប់ទៅ៖** [MT4Account — ទិដ្ឋភាពទូទៅ](../MT4Account.Master.Overview.md)
