# MT4Account — Semboller ve Fiyatlar — Genel bakış

> Sembol listesi, canlı fiyatlar, OHLC çubuk geçmişi, sembol başına parametreler, tick değeri, Market Watch seçimi ve sunucu saat dilimi.

## 📁 Burada neler var

* **[Semboller](symbols.md)** — Hesapta kullanılabilir tüm sembolleri listeler.
* **[Fiyat](quote.md)** — Tek bir sembol için en son fiyatı (bid/ask) alır.
* **[Birden fazla fiyat](quote_many.md)** — Birkaç sembolün en son fiyatlarını tek çağrıda alır.
* **[Fiyat geçmişi (OHLC)](quote_history.md)** — Bir sembol ve zaman dilimi için belirli bir aralıktaki OHLC çubuk geçmişini alır.
* **[Sembol parametreleri](symbol_params_many.md)** — Bir veya birden fazla sembol için ayrıntılı işlem parametrelerini alır.
* **[Tick değeri ve boyutu](tick_value_with_size.md)** — Semboller için tick değeri, tick boyutu ve sözleşme boyutunu alır (P/L ve risk hesabı için).
* **[Sembol seç (Market Watch)](symbol_select.md)** — Bir sembolü Market Watch’a ekler veya oradan çıkarır.
* **[Sunucu saat dilimi](server_timezone.md)** — İşlem sunucusunun saat dilimini ve UTC farkını alır.

---

## Hızlı seçim

| Metot | Ne yapar |
|--------|--------------|
| `symbols` | Hesapta kullanılabilir tüm sembolleri listeler. |
| `quote` | Tek bir sembol için en son fiyatı (bid/ask) alır. |
| `quote_many` | Birkaç sembolün en son fiyatlarını tek çağrıda alır. |
| `quote_history` | Bir sembol ve zaman dilimi için belirli bir aralıktaki OHLC çubuk geçmişini alır. |
| `symbol_params_many` | Bir veya birden fazla sembol için ayrıntılı işlem parametrelerini alır. |
| `tick_value_with_size` | Semboller için tick değeri, tick boyutu ve sözleşme boyutunu alır (P/L ve risk hesabı için). |
| `symbol_select` | Bir sembolü Market Watch’a ekler veya oradan çıkarır. |
| `server_timezone` | İşlem sunucusunun saat dilimini ve UTC farkını alır. |

---

* **Geri dön:** [MT4Account — Ana genel bakış](../MT4Account.Master.Overview.md)
