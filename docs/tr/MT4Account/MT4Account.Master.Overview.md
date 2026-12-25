# MT4Account — Ana Genel Bakış

> Hızlı yön bulmak için tek sayfa: MetaTrader 4 için düşük seviye gRPC istemcisi. Buradan herhangi bir grup genel bakışına veya metot belirtimine geçin.

`MT4Account` **Katman 1**'dir — MT4 terminal ağ geçidine doğrudan gRPC/protobuf çağrıları. `MT4Service` (tipli facade) ve `MT4Sugar` (yüksek seviye yardımcılar) bunun üzerine kurulur.

5 grupta **25 özellik metodu** sunar (artı bağlantı ve akış yardımcıları). MT4 tek bir emir listesine sahiptir — pozisyon/işlem ayrımı, Depth-of-Market, `order_check` veya `order_calc_*` yoktur (bunlar yalnızca MT5'e aittir).

---

## 🚦 Buradan başlayın — Bölüm Genel Bakışları

* **[1. Hesap Bilgisi — Genel Bakış](./1.%20Account_Information/Account_Information.Overview.md)**  
  Hesap anlık görüntüsü artı performans: bakiye/özsermaye/teminat, işlem istatistikleri, özsermaye eğrisi ve gerçekleşmemiş K/Z uç değerleri.
* **[2. Emirler ve Geçmiş — Genel Bakış](./2.%20Orders_History/Orders_History.Overview.md)**  
  Şu anda açık emirler (piyasa + bekleyen), ticket listeleri ve kapanmış emir geçmişi.
* **[3. Semboller ve fiyatlar — Genel Bakış](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  Sembol listesi, canlı fiyatlar, OHLC mum geçmişi, sembol parametreleri, tick değeri, Market Watch seçimi ve sunucu saat dilimi.
* **[4. İşlem Operasyonları — Genel Bakış](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  Piyasa/bekleyen emir gönderin, SL/TP/fiyatı değiştirin, kapatın veya silin ve close-by uygulayın.
* **[5. Akış Metotları — Genel Bakış](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  Gerçek zamanlı async generator'lar: tick'ler, işlem olayları, ticket listeleri ve açık emir kârı.

---

## 🧭 Metot grupları

| Grup | Metotlar |
|-------|---------|
| Hesap Bilgisi | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Emirler ve Geçmiş | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Semboller ve fiyatlar | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| İşlem Operasyonları | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Akış Metotları | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 Kullanım kalıbı (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="sifreniz",
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(summary.account_balance, summary.account_equity)

    await account.channel.close()

asyncio.run(main())
```

> Her metot `async`'tir ve await edilmelidir. Hatalar istisna olarak ortaya çıkar
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — bkz.
> [Dönüş Kodları Başvurusu](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Ayrıca bakınız

* [ENUMS Kullanım Başvurusu](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC Akış Yönetimi](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service Genel Bakış](../MT4Service/MT4Service.Overview.md) · [MT4Sugar Başvurusu](../MT4Sugar/MT4Sugar.Master.Overview.md)
