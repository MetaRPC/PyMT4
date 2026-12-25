# MT4Account — Akış Metotları — Genel Bakış

> Gerçek zamanlı async generator'lar: tick'ler, işlem olayları, ticket listeleri ve açık emir kârı.

## 📁 Bu bölümde neler var

* **[Sembol Tick Akışı](on_symbol_tick.md)** — Bir veya daha fazla sembol için gerçek zamanlı tick (bid/ask) güncellemelerine abone olun.
* **[İşlem Olayları Akışı](on_trade.md)** — İşlem olaylarına abone olun (emir açıldı, güncellendi, kaldırıldı).
* **[Açık Emir Ticket Akışı](on_opened_orders_tickets.md)** — Açık pozisyon ve bekleyen emir ticket listelerini canlı olarak yoklama akışıyla alın.
* **[Açık Emir Kâr/Zarar Akışı](on_opened_orders_profit.md)** — Açık emir kâr/zarar güncellemelerini (artı bir hesap anlık görüntüsünü) akış olarak alın.
* **[Bağlantı Durumu Akışı](on_connect_state.md)** — Terminal bağlantı durumu değişikliklerine abone olun.

---

## Hızlı seçim

| Metot | Ne yapar |
|--------|--------------|
| `on_symbol_tick` | Bir veya daha fazla sembol için gerçek zamanlı tick (bid/ask) güncellemelerine abone olur. |
| `on_trade` | İşlem olaylarına abone olur (emir açıldı, güncellendi, kaldırıldı). |
| `on_opened_orders_tickets` | Açık pozisyon ve bekleyen emir ticket listelerini canlı olarak yoklama akışıyla alır. |
| `on_opened_orders_profit` | Açık emir kâr/zarar güncellemelerini (artı bir hesap anlık görüntüsünü) akış olarak alır. |
| `on_connect_state` | Terminal bağlantı durumu değişikliklerine abone olur. |

---

* **Geri dön:** [MT4Account — Ana Genel Bakış](../MT4Account.Master.Overview.md)
