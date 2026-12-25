# MT4Service — Gambaran Umum

> **Pembungkus tingkat menengah**: operasi yang sama seperti `MT4Account`, tetapi dengan tanda tangan Python yang lebih ramah dan hasil yang sudah diurai.

`MT4Service` adalah **Lapisan 2**. Ia membungkus [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) yang sudah terhubung dan:

* menerima **enum string** (`timeframe="H1"`, `sort="open_desc"`) menggantikan konstanta protobuf,
* **mengurai** kontainer protobuf menjadi list Python biasa,
* menerima **nama kata kunci yang ramah** (`side`, `lots`, `sl`, `tp`, `magic`) dan memetakannya ke request mentah,
* mengisi **default yang masuk akal** (misalnya jendela riwayat untuk `quote_history`).

Operasi satu baris tingkat tinggi dan penentuan ukuran risiko berada satu lapisan di atas, di [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (dapat dijangkau sebagai `service.sugar`).

```
MT4Sugar    (TINGGI) operasi satu baris, ukuran risiko, watcher
MT4Service  (TENGAH) pembungkus ramah  ← Anda di sini
MT4Account  (RENDAH) gRPC / protobuf mentah
```

---

## 🚦 Kelompok metode

Setiap kelompok didokumentasikan dalam satu halaman; ikuti tautannya.

* **[1. Informasi Akun](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. Order & Riwayat](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. Simbol & Kuotasi](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. Operasi Trading](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** helper `MT4ServiceTrade` (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. Metode Streaming](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 Koneksi & siklus hidup

`MT4Service` membungkus sebuah `MT4Account`; hubungkan melalui salah satunya.

| Metode | Deskripsi |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | Terhubung melalui nama server broker. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | Terhubung ke host/port terminal. |
| `reconnect()` | Membangun ulang sesi. |
| `disconnect(delete=False)` | Melepaskan sesi. |
| `get_headers()` | Header metadata gRPC saat ini. |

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

## 🧩 Properti `sugar`

`service.sugar` mengembalikan [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) yang siap digunakan dan terikat ke layanan ini — API tingkat tinggi:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ Helper trading — `MT4ServiceTrade`

Helper order yang praktis berada di kelas pendamping kecil, `MT4ServiceTrade`, yang dibangun di atas sebuah `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="bot saya")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

Mereka didokumentasikan di [4. Operasi Trading](./4.%20Trading_Operations.md).

---

## Lihat Juga

* [MT4Account — Gambaran Utama](../MT4Account/MT4Account.Master.Overview.md)
* [Referensi MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [Referensi Kode Hasil](../All_Guides/RETURN_CODES_REFERENCE.md)
