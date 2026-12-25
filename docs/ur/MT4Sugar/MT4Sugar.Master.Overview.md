# MT4Sugar — مرکزی جائزہ

> **ہائی لیول API**: ایک سطری کالز، پپ پر مبنی SL/TP، رسک سائزنگ، ٹریلنگ اسٹاپس، واچرز اور ویٹرز۔ زیادہ تر حکمتِ عملیوں کے لیے بہترین نقطۂ آغاز۔

`MT4Sugar` **تہہ 3** ہے۔ یہ [`MT4Service`](../MT4Service/MT4Service.Overview.md) کے اوپر بیٹھی ہے اور خام آپریشنز کو آسان ایک سطری کالز میں بدل دیتی ہے — آپ سمبل، لاٹس، پپس اور قیمتیں دیتے ہیں، اور یہ نارملائزیشن، enum میپنگ اور اندرونی رابطہ سنبھالتی ہے۔

```
MT4Sugar    (HIGH)   ایک سطری کالز، رسک سائزنگ، ٹریلنگ، واچرز  ← آپ یہاں ہیں
MT4Service  (MID)    MT4Account پر دوستانہ facade
MT4Account  (LOW)    خام gRPC / protobuf
```

منسلک سروس سے ایک انسٹینس حاصل کریں:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← ہائی لیول API

    # ایک سطری کالز:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` دائرہ کار والے استعمال کے لیے `async with` بھی سپورٹ کرتا ہے۔

---

## 🚦 طریقوں کے گروپس

* **[1. کنکشن اور ڈیفالٹس](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. قیمتیں اور کوٹس](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. سمبل ریاضی اور نارملائزیشن](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. رسک سائزنگ](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. آرڈر انٹری](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. آرڈر مینجمنٹ](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. ٹریلنگ اور بریک ایون](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. واچرز اور ویٹرز](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. آرڈر معلومات اور ایکسپوژر](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 کنونشنز

* **پپس، پوائنٹس نہیں۔** SL/TP اور فاصلے **پپس** میں ہوتے ہیں (`sl_pips`, `tp_pips`, `distance_pips`)؛ Sugar سمبل کے پپ سائز کے ذریعے انہیں قیمتوں میں بدلتا ہے۔
* **انٹری طریقوں پر `lots` صرف کی ورڈ کے طور پر** (`buy_market("EURUSD", lots=0.01)`).
* **نارملائزیشن خودکار ہے۔** لاٹس والیوم اسٹیپ پر اور قیمتیں سمبل کے digits پر سیٹ ہوتی ہیں۔
* **ڈیفالٹس۔** `set_defaults(...)` ایک ڈیفالٹ symbol/magic/deviation/risk سیٹ کرتا ہے جو کالز میں دوبارہ استعمال ہوتا ہے؛ `with_defaults(...)` دائرہ کار والا اوور رائیڈ ہے۔
* **خرابیاں** `MT4Error` ذیلی کلاسیں اٹھاتی ہیں (`OrderRejected`, `ModifyRejected`, …) — دیکھیں [ریٹرن کوڈز کا حوالہ](../All_Guides/RETURN_CODES_REFERENCE.md)۔

---

## یہ بھی دیکھیں

* [MT4Service — جائزہ](../MT4Service/MT4Service.Overview.md)
* [MT4Account — مرکزی جائزہ](../MT4Account/MT4Account.Master.Overview.md)
* [ریٹرن کوڈز کا حوالہ](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC اسٹریم مینجمنٹ](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
