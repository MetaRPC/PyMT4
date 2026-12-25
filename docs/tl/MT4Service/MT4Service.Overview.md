# MT4Service — Pangkalahatang-ideya

> Ang **mid-level wrapper**: parehong mga operasyon ng `MT4Account`, pero may mas maginhawang Python signature at naka-unpack na resulta.

Ang `MT4Service` ay **Layer 2**. Bina-wrap nito ang nakakonektang [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) at:

* tumatanggap ng **string enum** (`timeframe="H1"`, `sort="open_desc"`) sa halip na protobuf constant,
* **ina-unpack** ang mga protobuf container tungo sa ordinaryong Python list,
* tumatanggap ng **maginhawang keyword name** (`side`, `lots`, `sl`, `tp`, `magic`) at minamapa ang mga ito sa raw request,
* naglalagay ng **makatwirang default** (hal. history window para sa `quote_history`).

Ang high-level na one-liner at risk sizing ay nasa susunod na layer sa [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (maaabot bilang `service.sugar`).

```
MT4Sugar    (HIGH)   one-liners, risk sizing, watchers
MT4Service  (MID)    maginhawang wrapper  ← nandito ka
MT4Account  (LOW)    raw gRPC / protobuf
```

---

## 🚦 Mga grupo ng method

Nakadokumento ang bawat grupo sa iisang page; sundan ang mga link.

* **[1. Impormasyon ng Account](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Mga Order at History](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Mga Symbol at Quote](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. Mga Operasyon sa Trading](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** ang mga helper ng `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Mga Streaming Method](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 Koneksyon at lifecycle

Bina-wrap ng `MT4Service` ang isang `MT4Account`; maaari kang kumonekta sa alinman sa dalawa.

| Method | Paglalarawan |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | Kumonekta gamit ang pangalan ng broker server. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | Kumonekta sa host/port ng terminal. |
| `reconnect()` | Muling itatag ang session. |
| `disconnect(delete=False)` | Palayain ang session. |
| `get_headers()` | Kasalukuyang gRPC metadata headers. |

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

## 🧩 Ang property na `sugar`

Ibinabalik ng `service.sugar` ang handang [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) na naka-bind sa service na ito — ang high-level API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ Mga helper sa trade — `MT4ServiceTrade`

Nasa maliit na kasamang class, ang `MT4ServiceTrade`, ang mga convenience helper sa order; binuo ito sa ibabaw ng isang `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="aking bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

Nakadokumento ang mga ito sa [4. Mga Operasyon sa Trading](./4.%20Trading_Operations.md).

---

## Tingnan din

* [MT4Account — Pangkalahatang-ideya](../MT4Account/MT4Account.Master.Overview.md)
* [Sanggunian ng MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Sanggunian ng Return Code](../All_Guides/RETURN_CODES_REFERENCE.md)
