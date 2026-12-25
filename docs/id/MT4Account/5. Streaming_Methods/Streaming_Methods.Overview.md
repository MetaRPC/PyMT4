# MT4Account — Metode Streaming — Gambaran Umum

> Generator async real-time: tick, peristiwa trading, daftar tiket, dan profit order terbuka.

## 📁 Apa yang ada di sini

* **[Stream Tick Simbol](on_symbol_tick.md)** — Berlangganan pembaruan tick (bid/ask) real-time untuk satu atau lebih simbol.
* **[Stream Peristiwa Trading](on_trade.md)** — Berlangganan peristiwa trading (order dibuka, diperbarui, dihapus).
* **[Stream Tiket Order Terbuka](on_opened_orders_tickets.md)** — Stream polling daftar tiket posisi terbuka & order pending secara langsung.
* **[Stream Profit Order Terbuka](on_opened_orders_profit.md)** — Stream pembaruan profit/rugi order terbuka (plus snapshot akun).
* **[Stream Status Koneksi](on_connect_state.md)** — Berlangganan perubahan status koneksi terminal.

---

## Pilihan cepat

| Metode | Fungsinya |
|--------|--------------|
| `on_symbol_tick` | Berlangganan pembaruan tick (bid/ask) real-time untuk satu atau lebih simbol. |
| `on_trade` | Berlangganan peristiwa trading (order dibuka, diperbarui, dihapus). |
| `on_opened_orders_tickets` | Stream polling daftar tiket posisi terbuka & order pending secara langsung. |
| `on_opened_orders_profit` | Stream pembaruan profit/rugi order terbuka (plus snapshot akun). |
| `on_connect_state` | Berlangganan perubahan status koneksi terminal. |

---

* **Kembali ke:** [MT4Account — Gambaran Utama](../MT4Account.Master.Overview.md)
