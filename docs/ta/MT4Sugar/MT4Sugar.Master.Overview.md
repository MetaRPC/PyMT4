# MT4Sugar — முதன்மை மேலோட்டம்

> **உயர்நிலை API**: ஒரே வரி செயல்பாடுகள், pip அடிப்படையிலான SL/TP, risk அளவீடு, trailing stop-கள், watcher-களும் waiter-களும். பெரும்பாலான strategy-களுக்கு சிறந்த தொடக்கப் புள்ளி.

`MT4Sugar` என்பது **அடுக்கு 3**. இது [`MT4Service`](../MT4Service/MT4Service.Overview.md) மேல் அமர்ந்து, raw செயல்பாடுகளை எளிதான ஒரே வரி அழைப்புகளாக மாற்றுகிறது — நீங்கள் symbol, lot, pip மற்றும் விலைகளை அனுப்பினால், இயல்பாக்கம், enum mapping மற்றும் அடிப்படை இணைப்பு வேலைகளை இது கையாளும்.

```
MT4Sugar    (HIGH)   ஒரே வரி செயல்பாடுகள், risk அளவீடு, trailing, watcher  ← நீங்கள் இங்கே இருக்கிறீர்கள்
MT4Service  (MID)    MT4Account மேல் எளிய facade
MT4Account  (LOW)    raw gRPC / protobuf
```

இணைக்கப்பட்ட service-இலிருந்து ஒரு instance பெறுங்கள்:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← உயர்நிலை API

    # ஒரே வரி செயல்பாடுகள்:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` வரையறுக்கப்பட்ட பயன்பாட்டிற்கு `async with`-ஐயும் ஆதரிக்கிறது.

---

## 🚦 Method குழுக்கள்

* **[1. இணைப்பு & இயல்புநிலைகள்](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. விலைகள் & Quotes](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Symbol கணக்கீடு & இயல்பாக்கம்](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Risk அளவீடு](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Order நுழைவு](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Order மேலாண்மை](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing மற்றும் Breakeven](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher-கள் & Waiter-கள்](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Order தகவல் & Exposure](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 மரபுகள்

* **pips; points அல்ல.** SL/TP மற்றும் தூரங்கள் **pips**-இல் உள்ளன (`sl_pips`, `tp_pips`, `distance_pips`); Sugar symbol-இன் pip அளவைப் பயன்படுத்தி விலைகளாக மாற்றும்.
* **நுழைவு method-களில் lots keyword-only** (`buy_market("EURUSD", lots=0.01)`).
* **இயல்பாக்கம் தானியங்கி.** Lots volume step-க்குச் சரிசெய்யப்படும்; விலைகள் symbol-இன் digits-க்குச் சரிசெய்யப்படும்.
* **இயல்புநிலைகள்.** `set_defaults(...)` அழைப்புகள் முழுவதும் மீண்டும் பயன்படும் இயல்பு symbol/magic/deviation/risk-ஐ அமைக்கும்; `with_defaults(...)` வரையறுக்கப்பட்ட மேலெழுதல்.
* **பிழைகள்** `MT4Error` துணைவகுப்புகளை எழுப்பும் (`OrderRejected`, `ModifyRejected`, …) — [Return code-கள் குறிப்பு](../All_Guides/RETURN_CODES_REFERENCE.md) பார்க்கவும்.

---

## மேலும் பார்க்க

* [MT4Service — மேலோட்டம்](../MT4Service/MT4Service.Overview.md)
* [MT4Account — முதன்மை மேலோட்டம்](../MT4Account/MT4Account.Master.Overview.md)
* [Return code-கள் குறிப்பு](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC Stream மேலாண்மை](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
