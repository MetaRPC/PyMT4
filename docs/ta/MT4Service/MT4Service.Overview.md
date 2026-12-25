# MT4Service — மேலோட்டம்

> **நடுநிலை facade**: `MT4Account` போன்ற அதே செயல்பாடுகள், ஆனால் எளிதான Python signature-களும் unpack செய்யப்பட்ட முடிவுகளும்.

`MT4Service` என்பது **அடுக்கு 2**. இது இணைக்கப்பட்ட [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md)-ஐ wrap செய்து:

* protobuf constant-களுக்குப் பதிலாக **string enum**-களை ஏற்கும் (`timeframe="H1"`, `sort="open_desc"`),
* protobuf container-களை எளிய Python list-களாக **unpack** செய்யும்,
* **எளிய keyword பெயர்களை** (`side`, `lots`, `sl`, `tp`, `magic`) ஏற்று raw request-க்கு மேப்பிங் செய்யும்,
* **நியாயமான default**-களை நிரப்பும் (எ.கா. `quote_history`-க்கான வரலாற்று சாளரம்).

உயர்நிலை ஒரே வரி செயல்பாடுகளும் risk அளவீடும் ஒரு அடுக்கு மேலே [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)-இல் உள்ளன (`service.sugar` வழியாக அணுகலாம்).

```
MT4Sugar    (HIGH)   ஒரே வரி செயல்பாடுகள், risk அளவீடு, watchers
MT4Service  (MID)    எளிய facade  ← நீங்கள் இங்கே
MT4Account  (LOW)    raw gRPC / protobuf
```

---

## 🚦 Method குழுக்கள்

ஒவ்வொரு குழுவும் ஒரே பக்கத்தில் ஆவணப்படுத்தப்பட்டுள்ளது; இணைப்புகளைப் பின்தொடருங்கள்.

* **[1. கணக்குத் தகவல்](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Order-கள் மற்றும் வரலாறு](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Symbol-கள் மற்றும் Quote-கள்](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. வர்த்தக செயல்பாடுகள்](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` helper-கள் (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Streaming முறைகள்](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 இணைப்பு மற்றும் வாழ்க்கைச் சுழற்சி

`MT4Service` ஒரு `MT4Account`-ஐ wrap செய்கிறது; இரண்டில் எதன் வழியாகவும் இணைக்கலாம்.

| Method | விளக்கம் |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | Broker server பெயர் வழியாக இணைக்கவும். |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | Terminal host/port-க்கு இணைக்கவும். |
| `reconnect()` | Session-ஐ மீண்டும் நிறுவவும். |
| `disconnect(delete=False)` | Session-ஐ விடுவிக்கவும். |
| `get_headers()` | தற்போதைய gRPC metadata header-கள். |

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

## 🧩 `sugar` பண்பு

`service.sugar` இந்த service-க்கு பிணைக்கப்பட்ட தயார் [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)-ஐத் திருப்பி அளிக்கும் — உயர்நிலை API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ வர்த்தக helper-கள் — `MT4ServiceTrade`

வசதியான order helper-கள் சிறிய துணை class ஆன `MT4ServiceTrade`-இல் உள்ளன; இது `MT4Service`-ஐ அடிப்படையாகக் கொண்டது:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="என் bot")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

அவை [4. வர்த்தக செயல்பாடுகள்](./4.%20Trading_Operations.md)-இல் ஆவணப்படுத்தப்பட்டுள்ளன.

---

## மேலும் பார்க்க

* [MT4Account — முதன்மை மேலோட்டம்](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar குறிப்பகம்](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Return Code குறிப்பகம்](../All_Guides/RETURN_CODES_REFERENCE.md)
