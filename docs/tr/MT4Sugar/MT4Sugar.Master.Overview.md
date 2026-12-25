# MT4Sugar — Ana Genel Bakış

> **Yüksek seviye API**: tek satırlık işlemler, pip tabanlı SL/TP, risk boyutlandırma, izleyen stoplar, izleyiciler ve bekleyiciler. Çoğu strateji için en iyi başlangıç noktası.

`MT4Sugar` **Katman 3**'tür. [`MT4Service`](../MT4Service/MT4Service.Overview.md) üzerinde oturur ve ham işlemleri kullanışlı tek satırlık çağrılara dönüştürür — sembol, lot, pip ve fiyat verirsiniz; normalleştirme, enum eşlemesi ve altyapı işlerini o üstlenir.

```
MT4Sugar    (HIGH)   tek satırlık işlemler, risk boyutlandırma, izleyen stop, izleyiciler  ← buradasınız
MT4Service  (MID)    MT4Account üzerinde kullanışlı facade
MT4Account  (LOW)    ham gRPC / protobuf
```

Bağlı bir servisten bir örnek alın:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← yüksek seviye API

    # tek satırlık işlemler:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` kapsamlı kullanım için `async with` desteği de sunar.

---

## 🚦 Metot grupları

* **[1. Bağlantı ve Varsayılanlar](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. Fiyatlar ve Kotasyonlar](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Sembol Matematiği ve Normalleştirme](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Risk Boyutlandırma](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Emir Girişi](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Emir Yönetimi](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. İzleyen Stop ve Başa Baş](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. İzleyiciler ve Bekleyiciler](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Emir Bilgisi ve Maruziyet](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 Kurallar

* **Pip, point değil.** SL/TP ve mesafeler **pip** cinsindendir (`sl_pips`, `tp_pips`, `distance_pips`); Sugar bunları sembolün pip boyutuna göre fiyata çevirir.
* **Giriş metotlarında lot yalnızca anahtar sözcükle verilir** (`buy_market("EURUSD", lots=0.01)`).
* **Normalleştirme otomatiktir.** Lotlar hacim adımına, fiyatlar sembolün ondalık basamaklarına yuvarlanır.
* **Varsayılanlar.** `set_defaults(...)` çağrılar arasında yeniden kullanılan varsayılan sembol/magic/sapma/risk ayarlar; `with_defaults(...)` kapsamlı bir geçici geçersiz kılmadır.
* **Hatalar** `MT4Error` alt sınıflarını fırlatır (`OrderRejected`, `ModifyRejected`, …) — bkz. [Dönüş Kodları Referansı](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Ayrıca bakınız

* [MT4Service — Genel Bakış](../MT4Service/MT4Service.Overview.md)
* [MT4Account — Ana Genel Bakış](../MT4Account/MT4Account.Master.Overview.md)
* [Dönüş Kodları Referansı](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC Akış Yönetimi](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
