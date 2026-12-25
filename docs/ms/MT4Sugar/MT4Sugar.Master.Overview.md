# MT4Sugar — Gambaran Utama

> **API high-level**: operasi satu baris, SL/TP berasaskan pip, penentuan saiz risiko, trailing stop, pemerhati dan penunggu. Titik permulaan terbaik untuk kebanyakan strategi.

`MT4Sugar` ialah **Lapisan 3**. Ia berada di atas [`MT4Service`](../MT4Service/MT4Service.Overview.md) dan menukar operasi mentah kepada operasi satu baris yang kemas — anda menghantar simbol, lot, pip dan harga, dan ia mengendalikan normalisasi, pemetaan enum serta kerja dalaman.

```
MT4Sugar    (HIGH)   operasi satu baris, saiz risiko, trailing, pemerhati  ← anda di sini
MT4Service  (MID)    facade mesra di atas MT4Account
MT4Account  (LOW)    gRPC / protobuf mentah
```

Dapatkan instance daripada service yang telah bersambung:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← API high-level

    # operasi satu baris:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` juga menyokong `async with` untuk penggunaan berskop.

---

## 🚦 Kumpulan kaedah

* **[1. Sambungan & Nilai Lalai](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. Harga & Sebut Harga](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Matematik Simbol & Normalisasi](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Penentuan Saiz Risiko](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Kemasukan Pesanan](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Pengurusan Pesanan](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing & Titik Pulang Modal](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Pemerhati & Penunggu](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Maklumat Pesanan & Pendedahan](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 Konvensyen

* **Pip, bukan point.** SL/TP dan jarak adalah dalam **pip** (`sl_pips`, `tp_pips`, `distance_pips`); Sugar menukar kepada harga melalui saiz pip simbol.
* **Lot hanya sebagai kata kunci** pada kaedah kemasukan (`buy_market("EURUSD", lots=0.01)`).
* **Normalisasi adalah automatik.** Lot diselaraskan kepada langkah volum dan harga kepada digit simbol.
* **Nilai lalai.** `set_defaults(...)` menetapkan simbol/magic/deviation/risiko lalai yang digunakan semula merentas panggilan; `with_defaults(...)` ialah ganti berskop.
* **Ralat** menaikkan subkelas `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — lihat [Rujukan Kod Pulangan](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Lihat juga

* [MT4Service — Gambaran](../MT4Service/MT4Service.Overview.md)
* [MT4Account — Gambaran Utama](../MT4Account/MT4Account.Master.Overview.md)
* [Rujukan Kod Pulangan](../All_Guides/RETURN_CODES_REFERENCE.md)
* [Pengurusan Stream gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
