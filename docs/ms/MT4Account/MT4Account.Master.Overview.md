# MT4Account — Gambaran Utama

> Satu halaman untuk orientasi pantas: klien gRPC low-level untuk MetaTrader 4. Lompat kepada mana-mana gambaran kumpulan atau spesifikasi kaedah dari sini.

`MT4Account` ialah **Lapisan 1** — panggilan gRPC/protobuf langsung kepada get laluan terminal MT4. `MT4Service` (fasad bertaip) dan `MT4Sugar` (pembantu high-level) dibina di atasnya.

Ia mendedahkan **25 kaedah ciri** merentas 5 kumpulan (serta pembantu sambungan dan strim). MT4 mempunyai satu senarai pesanan — tiada pecahan positions/deals, Depth-of-Market, `order_check` atau `order_calc_*` (itu hanya untuk MT5).

---

## 🚦 Mula di sini — Gambaran Seksyen

* **[1. Maklumat Akaun — Gambaran](./1.%20Account_Information/Account_Information.Overview.md)**  
  Gambaran akaun serta prestasi: baki/ekuiti/margin, statistik dagangan, lengkung ekuiti dan ekstrem P/L tidak terealisasi.
* **[2. Pesanan & Sejarah — Gambaran](./2.%20Orders_History/Orders_History.Overview.md)**  
  Pesanan yang sedang dibuka (pasaran + pending), senarai tiketnya, dan sejarah pesanan tertutup.
* **[3. Simbol & Sebut Harga — Gambaran](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  Senarai simbol, sebut harga langsung, sejarah bar OHLC, parameter setiap simbol, nilai tick, pilihan Market Watch dan zon masa pelayan.
* **[4. Operasi Dagangan — Gambaran](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  Hantar pesanan pasaran/pending, ubah SL/TP/harga, tutup atau padam, dan close-by.
* **[5. Kaedah Strim — Gambaran](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  Penjana async masa nyata: tick, peristiwa dagangan, senarai tiket dan keuntungan pesanan terbuka.

---

## 🧭 Kumpulan kaedah

| Kumpulan | Kaedah |
|-------|---------|
| Maklumat Akaun | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Pesanan & Sejarah | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Simbol & Sebut Harga | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| Operasi Dagangan | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Kaedah Strim | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 Corak penggunaan (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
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

> Setiap kaedah ialah `async` dan mesti di-await. Ralat muncul sebagai exception
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — lihat
> [Rujukan Kod Pulangan](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Lihat juga

* [Rujukan Penggunaan ENUMS](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [Pengurusan Stream gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service — Gambaran](../MT4Service/MT4Service.Overview.md) · [MT4Sugar — Gambaran Utama](../MT4Sugar/MT4Sugar.Master.Overview.md)
