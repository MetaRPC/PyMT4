# MT4Sugar — نمای کلی اصلی

> **API سطح بالا**: عملیات تک‌خطی، حد ضرر/حد سود بر پایه پیپ، اندازه‌گذاری ریسک، حد ضرر متحرک، ناظرها و منتظرها. بهترین نقطه شروع برای بیشتر استراتژی‌ها.

`MT4Sugar` **لایه 3** است. روی [`MT4Service`](../MT4Service/MT4Service.Overview.md) قرار می‌گیرد و عملیات خام را به عملیات تک‌خطی روان تبدیل می‌کند — نماد، لات، پیپ و قیمت را می‌دهید و نرمال‌سازی، نگاشت enum و کارهای زیرساختی را خودش انجام می‌دهد.

```
MT4Sugar    (HIGH)   عملیات تک‌خطی، اندازه‌گذاری ریسک، حد ضرر متحرک، ناظرها  ← شما اینجا هستید
MT4Service  (MID)    نمای دوستانه روی MT4Account
MT4Account  (LOW)    gRPC / protobuf خام
```

یک نمونه از سرویس متصل‌شده بگیرید:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← API سطح بالا

    # عملیات تک‌خطی:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` همچنین از `async with` برای استفاده محدود به یک محدوده پشتیبانی می‌کند.

---

## 🚦 گروه‌های متد

* **[1. اتصال و پیش‌فرض‌ها](./1.%20Connection_Defaults.md)** — `ensure_connected`، `ping`، `set_defaults`، `with_defaults`، `ensure_symbol`، `diag_snapshot`، `disconnect`
* **[2. قیمت‌ها و مظنه‌ها](./2.%20Prices_Quotes.md)** — `last_quote`، `mid_price`، `quotes`، `spread_pips`، `ticks`، `bars`، `wait_price`
* **[3. محاسبات نماد و نرمال‌سازی](./3.%20Symbol_Math.md)** — `point`، `digits`، `pip_size`، `pips_to_price`، `price_to_pips`، `normalize_price`، `normalize_lot`، `tick_value`
* **[4. اندازه‌گذاری ریسک](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`، `calc_cash_risk`، `breakeven_price`
* **[5. ورود سفارش](./5.%20Order_Entry.md)** — `buy_market`، `sell_market`، `buy_limit`، `sell_limit`، `buy_stop`، `sell_stop`، `place_order`
* **[6. مدیریت سفارش](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`، `modify_sl_tp_by_price`، `close`، `close_partial`، `close_by`، `close_by_tickets`، `close_all`، `cancel_pendings`
* **[7. حد ضرر متحرک و نقطه سربه‌سر](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`، `unset_trailing_stop`، `auto_breakeven`، `close_by_breakeven`
* **[8. ناظرها و منتظرها](./8.%20Watchers_Waiters.md)** — `watch_ticks`، `watch_trades`، `watch_opened_orders`، `watch_profit`، `watch_tickets`، `unwatch`، `wait_filled`، `wait_closed`
* **[9. اطلاعات سفارش و مواجهه](./9.%20Order_Info.md)** — `find_orders`، `orders_for_symbol`، `positions_value`، `exposure_summary`

---

## 🧩 قراردادها

* **پیپ، نه پوینت.** حد ضرر/حد سود و فاصله‌ها بر حسب **پیپ** هستند (`sl_pips`، `tp_pips`، `distance_pips`)؛ Sugar با اندازه پیپ نماد آن‌ها را به قیمت تبدیل می‌کند.
* **`lots` فقط کلیدواژه‌ای است** در متدهای ورود (`buy_market("EURUSD", lots=0.01)`).
* **نرمال‌سازی خودکار است.** لات‌ها به گام حجم و قیمت‌ها به رقم‌های نماد گرد می‌شوند.
* **پیش‌فرض‌ها.** `set_defaults(...)` نماد/magic/انحراف/ریسک پیش‌فرض را تنظیم می‌کند که در فراخوانی‌ها دوباره استفاده می‌شود؛ `with_defaults(...)` بازنویسی محدود به یک محدوده است.
* **خطاها** زیرکلاس‌های `MT4Error` را ایجاد می‌کنند (`OrderRejected`، `ModifyRejected`، …) — [مرجع کدهای بازگشتی](../All_Guides/RETURN_CODES_REFERENCE.md) را ببینید.

---

## همچنین ببینید

* [MT4Service — نمای کلی](../MT4Service/MT4Service.Overview.md)
* [MT4Account — نمای کلی اصلی](../MT4Account/MT4Account.Master.Overview.md)
* [مرجع کدهای بازگشتی](../All_Guides/RETURN_CODES_REFERENCE.md)
* [مدیریت جریان gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
