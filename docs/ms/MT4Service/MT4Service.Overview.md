# MT4Service — Gambaran

> **Wrapper mid-level**: operasi yang sama seperti `MT4Account`, tetapi dengan tandatangan Python yang lebih mesra dan hasil yang dinyahbungkus.

`MT4Service` ialah **Layer 2**. Ia membungkus [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) yang telah bersambung dan:

* menerima **enum rentetan** (`timeframe="H1"`, `sort="open_desc"`) dan bukan pemalar protobuf,
* **menyahbungkus** bekas protobuf kepada senarai Python biasa,
* mengambil **nama kata kunci yang mesra** (`side`, `lots`, `sl`, `tp`, `magic`) dan memetakannya kepada permintaan mentah,
* mengisi **nilai lalai yang munasabah** (contohnya tetingkap sejarah untuk `quote_history`).

Operasi satu baris high-level dan penentuan saiz risiko berada satu lapisan di atas dalam [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (boleh dicapai sebagai `service.sugar`).

```
MT4Sugar    (HIGH)   operasi satu baris, penentuan saiz risiko, watcher
MT4Service  (MID)    wrapper mesra  ← anda di sini
MT4Account  (LOW)    gRPC / protobuf mentah
```

---

## 🚦 Kumpulan kaedah

Setiap kumpulan didokumentasikan dalam satu halaman; ikuti pautan.

* **[1. Maklumat Akaun](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Pesanan & Sejarah](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Simbol & Sebut Harga](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. Operasi Dagangan](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** pembantu `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Kaedah Penstriman](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 Sambungan & kitaran hayat

`MT4Service` membungkus sebuah `MT4Account`; sambung melalui salah satu daripadanya.

| Kaedah | Penerangan |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | Sambung melalui nama pelayan broker. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | Sambung kepada hos/port terminal. |
| `reconnect()` | Wujudkan semula sesi. |
| `disconnect(delete=False)` | Lepaskan sesi. |
| `get_headers()` | Pengepala metadata gRPC semasa. |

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

## 🧩 Sifat `sugar`

`service.sugar` memulangkan [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) yang sedia dan terikat kepada perkhidmatan ini — API high-level:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ Pembantu dagangan — `MT4ServiceTrade`

Pembantu pesanan yang memudahkan berada dalam kelas pendamping kecil, `MT4ServiceTrade`, yang dibina di atas `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="bot saya")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

Ia didokumentasikan dalam [4. Operasi Dagangan](./4.%20Trading_Operations.md).

---

## Lihat Juga

* [MT4Account — Gambaran Utama](../MT4Account/MT4Account.Master.Overview.md)
* [Rujukan MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Rujukan Kod Pulangan](../All_Guides/RETURN_CODES_REFERENCE.md)
