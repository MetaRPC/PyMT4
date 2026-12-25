# MT4Sugar — အဓိက အကျဉ်းချုပ်

> **အပေါ်အလွှာ API**: တစ်ကြောင်းတည်းဖြင့် လုပ်ဆောင်မှုများ၊ pip အခြေခံ SL/TP၊ risk sizing၊ trailing stop များ၊ watcher နှင့် waiter များ။ strategy အများစုအတွက် အကောင်းဆုံး စတင်ရာနေရာ ဖြစ်သည်။

`MT4Sugar` သည် **အလွှာ ၃** ဖြစ်သည်။ ၎င်းသည် [`MT4Service`](../MT4Service/MT4Service.Overview.md) အပေါ်တွင် တည်ရှိပြီး raw လုပ်ဆောင်ချက်များကို အသုံးပြုရလွယ်သော တစ်ကြောင်းလုပ်ဆောင်မှုများအဖြစ် ပြောင်းပေးသည် — သင်သည် symbol၊ lot၊ pip နှင့် ဈေးနှုန်းများကို ပေးလိုက်ရုံဖြင့် normalization၊ enum mapping နှင့် အောက်ခြေဆက်သွယ်မှုများကို ၎င်းက ဆောင်ရွက်ပေးသည်။

```
MT4Sugar    (HIGH)   တစ်ကြောင်းလုပ်ဆောင်မှု၊ risk sizing၊ trailing၊ watcher  ← သင် ဤနေရာတွင် ရှိသည်
MT4Service  (MID)    MT4Account အပေါ်ရှိ အသုံးပြုရလွယ်သော facade
MT4Account  (LOW)    raw gRPC / protobuf
```

ချိတ်ဆက်ပြီးသော service မှ instance တစ်ခု ရယူပါ:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← အပေါ်အလွှာ API

    # တစ်ကြောင်းလုပ်ဆောင်မှုများ:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` သည် scope အတွင်း အသုံးပြုရန် `async with` ကိုလည်း ပံ့ပိုးသည်။

---

## 🚦 Method အုပ်စုများ

* **[1. ချိတ်ဆက်မှုနှင့် Default များ](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. ဈေးနှုန်းနှင့် Quote များ](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. Symbol တွက်ချက်မှုနှင့် Normalization](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. Risk အလိုက် အရွယ်အစား သတ်မှတ်ခြင်း](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. Order ထည့်သွင်းခြင်း](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. Order စီမံခန့်ခွဲမှု](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. Trailing နှင့် Breakeven](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher နှင့် Waiter များ](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. Order အချက်အလက်နှင့် Exposure](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 စည်းမျဉ်းများ

* **Point မဟုတ်ဘဲ pip။** SL/TP နှင့် အကွာအဝေးများကို **pip** ဖြင့် ဖော်ပြသည် (`sl_pips`, `tp_pips`, `distance_pips`)။ Sugar သည် symbol ၏ pip အရွယ်အစားမှတစ်ဆင့် ဈေးနှုန်းသို့ ပြောင်းပေးသည်။
* **Entry method များတွင် lot များကို keyword-only အဖြစ် ပေးရသည်** (`buy_market("EURUSD", lots=0.01)`)။
* **Normalization သည် အလိုအလျောက် ဖြစ်သည်။** Lot များကို volume step သို့ ညှိပြီး ဈေးနှုန်းများကို symbol ၏ ဒဿမနေရာသို့ ညှိသည်။
* **Default များ။** `set_defaults(...)` သည် ခေါ်ဆိုမှုများတွင် ပြန်သုံးမည့် default symbol/magic/deviation/risk ကို သတ်မှတ်သည်။ `with_defaults(...)` သည် scope အတွင်း ယာယီ override ဖြစ်သည်။
* **Error များ** သည် `MT4Error` subclass များကို raise လုပ်သည် (`OrderRejected`, `ModifyRejected`, …) — [Return Code ကိုးကားချက်](../All_Guides/RETURN_CODES_REFERENCE.md) ကို ကြည့်ပါ။

---

## ဆက်လက်ကြည့်ရန်

* [MT4Service — အကျဉ်းချုပ်](../MT4Service/MT4Service.Overview.md)
* [MT4Account — အဓိက အကျဉ်းချုပ်](../MT4Account/MT4Account.Master.Overview.md)
* [Return Code ကိုးကားချက်](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC Stream စီမံခန့်ခွဲမှု](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
