# MT4Sugar — Gambaran Utama

> **API tingkat tinggi**: operasi satu baris, SL/TP berbasis pip, penentuan ukuran risiko, trailing stop, pemantau, dan penunggu. Titik awal terbaik untuk sebagian besar strategi.

`MT4Sugar` adalah **Lapisan 3**. Lapisan ini berada di atas [`MT4Service`](../MT4Service/MT4Service.Overview.md) dan mengubah operasi mentah menjadi operasi satu baris yang nyaman — Anda meneruskan simbol, lot, pip, dan harga, lalu lapisan ini menangani normalisasi, pemetaan enum, dan pekerjaan penghubung.

```
MT4Sugar    (HIGH)   operasi satu baris, ukuran risiko, trailing, pemantau  ← Anda di sini
MT4Service  (MID)    pembungkus ramah di atas MT4Account
MT4Account  (LOW)    gRPC / protobuf mentah
```

Dapatkan instans dari layanan yang terhubung:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← API tingkat tinggi

    # operasi satu baris:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` juga mendukung `async with` untuk penggunaan terbatas cakupan.

---

## 🚦 Kelompok metode

* **[1. Koneksi & Default](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. Harga & Kuotasi](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Matematika Simbol & Normalisasi](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Penentuan Ukuran Risiko](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Entri Order](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Manajemen Order](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing & Breakeven](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Pemantau & Penunggu](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Info Order & Eksposur](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 Konvensi

* **Pip, bukan point.** SL/TP dan jarak dinyatakan dalam **pip** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar mengonversi ke harga melalui ukuran pip simbol.
* **Lot hanya sebagai kata kunci** pada metode entri (`buy_market("EURUSD", lots=0.01)`).
* **Normalisasi otomatis.** Lot disesuaikan ke langkah volume dan harga ke digit simbol.
* **Default.** `set_defaults(...)` menetapkan simbol/magic/deviasi/risiko default yang digunakan ulang di seluruh panggilan; `with_defaults(...)` adalah penggantian terbatas cakupan.
* **Kesalahan** memunculkan subclass `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — lihat [Referensi Kode Hasil](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Lihat Juga

* [MT4Service — Gambaran Umum](../MT4Service/MT4Service.Overview.md)
* [MT4Account — Gambaran Utama](../MT4Account/MT4Account.Master.Overview.md)
* [Referensi Kode Hasil](../All_Guides/RETURN_CODES_REFERENCE.md)
* [Manajemen Stream gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
