# MT4Sugar — Pangkalahatang-ideya

> Ang **high-level API**: mga one-liner, SL/TP na nakabatay sa pip, risk sizing, trailing stop, mga watcher at waiter. Pinakamagandang panimulang punto para sa karamihan ng strategy.

Ang `MT4Sugar` ay **Layer 3**. Nasa ibabaw ito ng [`MT4Service`](../MT4Service/MT4Service.Overview.md) at ginagawang maginhawang one-liner ang mga raw operation — ipinapasa mo ang mga symbol, lot, pip at presyo, at ito ang humahawak sa normalization, enum mapping at plumbing.

```
MT4Sugar    (HIGH)   one-liners, risk sizing, trailing, watchers  ← nandito ka
MT4Service  (MID)    maginhawang facade sa ibabaw ng MT4Account
MT4Account  (LOW)    raw gRPC / protobuf
```

Kumuha ng instance mula sa nakakonektang service:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← ang high-level API

    # one-liners:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> Sinusuportahan din ng `MT4Sugar(service)` ang `async with` para sa scoped na paggamit.

---

## 🚦 Mga grupo ng method

* **[1. Koneksyon at mga Default](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. Mga Presyo at Quote](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Symbol Math at Normalization](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Pagkalkula ng Laki ayon sa Risk](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Pagpasok ng Order](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Pamamahala ng Order](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing at Breakeven](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Mga Watcher at Waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Impormasyon ng Order at Exposure](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 Mga convention

* **Pips ang yunit ng distansya.** Ang SL/TP at mga distansya ay nasa **pips** (`sl_pips`, `tp_pips`, `distance_pips`); kino-convert ng Sugar ang mga ito sa presyo gamit ang pip size ng symbol.
* **Keyword-only ang `lots`** sa mga entry method (`buy_market("EURUSD", lots=0.01)`).
* **Awtomatiko ang normalization.** Inaayos ang lots sa volume step at ang mga presyo sa digits ng symbol.
* **Mga default.** Itinatakda ng `set_defaults(...)` ang default na symbol/magic/deviation/risk na muling ginagamit sa mga tawag; ang `with_defaults(...)` ay scoped na override.
* **Mga error** ay nagtataas ng mga subclass ng `MT4Error` (`OrderRejected`, `ModifyRejected`, …) — tingnan ang [Sanggunian ng Return Code](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## Tingnan din

* [MT4Service — Pangkalahatang-ideya](../MT4Service/MT4Service.Overview.md)
* [MT4Account — Pangkalahatang-ideya](../MT4Account/MT4Account.Master.Overview.md)
* [Sanggunian ng Return Code](../All_Guides/RETURN_CODES_REFERENCE.md)
* [Pamamahala ng gRPC Stream](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
