# MT4Service — Genel Bakış

> **Orta seviye facade**: `MT4Account` ile aynı işlemler; ancak daha kullanışlı Python imzaları ve açılmış sonuçlarla.

`MT4Service` **Katman 2**'dir. Bağlı bir [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) nesnesini sarmalar ve:

* protobuf sabitleri yerine **metin enum** değerleri kabul eder (`timeframe="H1"`, `sort="open_desc"`),
* protobuf kapsayıcılarını düz Python listelerine **açar**,
* **kullanışlı anahtar sözcük adları** alır (`side`, `lots`, `sl`, `tp`, `magic`) ve bunları ham isteğe eşler,
* **makul varsayılanları** doldurur (örneğin `quote_history` için bir geçmiş penceresi).

Üst seviye tek satırlık çağrılar ve risk bazlı boyutlandırma bir katman yukarıda, [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) içinde yer alır (`service.sugar` ile erişilir).

```
MT4Sugar    (YÜKSEK)   tek satırlık çağrılar, risk bazlı boyutlandırma, izleyiciler
MT4Service  (ORTA)     kullanışlı facade  ← buradasınız
MT4Account  (DÜŞÜK)    ham gRPC / protobuf
```

---

## 🚦 Metot grupları

Her grup tek bir sayfada belgelenmiştir; bağlantıları izleyin.

* **[1. Hesap Bilgileri](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Emirler ve Geçmiş](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Semboller ve Fiyatlar](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. İşlem Operasyonları](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` yardımcıları (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Akış Metotları](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 Bağlantı ve yaşam döngüsü

`MT4Service` bir `MT4Account` nesnesini sarmalar; ikisinden biriyle bağlanabilirsiniz.

| Metot | Açıklama |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | Aracı sunucu adıyla bağlanır. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | Bir terminal host/port adresine bağlanır. |
| `reconnect()` | Oturumu yeniden kurar. |
| `disconnect(delete=False)` | Oturumu serbest bırakır. |
| `get_headers()` | Geçerli gRPC metadata başlıkları. |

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

## 🧩 `sugar` özelliği

`service.sugar`, bu service'e bağlı hazır bir [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) döndürür — üst seviye API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ İşlem yardımcıları — `MT4ServiceTrade`

Kullanışlı emir yardımcıları, bir `MT4Service` üzerine kurulu küçük bir eşlikçi sınıf olan `MT4ServiceTrade` içinde yer alır:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="benim botum")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

Bunlar [4. İşlem Operasyonları](./4.%20Trading_Operations.md) sayfasında belgelenmiştir.

---

## Ayrıca bakınız

* [MT4Account — Ana Genel Bakış](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar Başvurusu](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Dönüş Kodları Başvurusu](../All_Guides/RETURN_CODES_REFERENCE.md)
