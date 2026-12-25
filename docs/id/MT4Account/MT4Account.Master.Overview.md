# MT4Account — Gambaran Utama

> Satu halaman untuk orientasi cepat: klien gRPC low-level untuk MetaTrader 4. Lompat ke gambaran kelompok atau spesifikasi metode mana pun dari sini.

`MT4Account` adalah **Lapisan 1** — panggilan gRPC/protobuf langsung ke gateway terminal MT4. `MT4Service` (pembungkus bertipe) dan `MT4Sugar` (helper high-level) dibangun di atasnya.

Lapisan ini mengekspos **25 metode fitur** dalam 5 kelompok (plus helper koneksi & stream). MT4 memiliki satu daftar order — tanpa pemisahan posisi/deal, Depth-of-Market, `order_check` atau `order_calc_*` (itu hanya ada di MT5).

---

## 🚦 Mulai di sini — Gambaran Bagian

* **[1. Informasi Akun — Gambaran Umum](./1.%20Account_Information/Account_Information.Overview.md)**  
  Snapshot akun plus kinerja: saldo/ekuitas/margin, statistik trading, kurva ekuitas, dan ekstrem P/L belum terealisasi.
* **[2. Order & Riwayat — Gambaran Umum](./2.%20Orders_History/Orders_History.Overview.md)**  
  Order yang sedang terbuka (market + pending), daftar tiketnya, dan riwayat order tertutup.
* **[3. Simbol & Kuotasi — Gambaran Umum](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  Daftar simbol, kuotasi langsung, riwayat bar OHLC, parameter per simbol, nilai tick, pilihan Market Watch, dan zona waktu server.
* **[4. Operasi Trading — Gambaran Umum](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  Kirim order market/pending, ubah SL/TP/harga, tutup atau hapus, dan close-by.
* **[5. Metode Streaming — Gambaran Umum](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  Generator async real-time: tick, peristiwa trading, daftar tiket, dan profit order terbuka.

---

## 🧭 Kelompok metode

| Kelompok | Metode |
|-------|---------|
| Informasi Akun | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Order & Riwayat | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Simbol & Kuotasi | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| Operasi Trading | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Metode Streaming | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 Pola penggunaan (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="kata_sandi_anda",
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

> Setiap metode bersifat `async` dan harus di-await. Kesalahan muncul sebagai exception
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — lihat
> [Referensi Kode Hasil](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Lihat Juga

* [Referensi Penggunaan ENUMS](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [Manajemen Stream gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service — Gambaran Umum](../MT4Service/MT4Service.Overview.md) · [Referensi MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
