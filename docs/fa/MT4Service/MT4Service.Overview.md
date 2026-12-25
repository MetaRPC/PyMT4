# MT4Service — نمای کلی

> **پوشش سطح میانی**: همان عملیات `MT4Account`، با امضاهای دوستانه‌تر پایتون و نتایج بازشده.

`MT4Service` **لایه 2** است. یک [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) متصل را می‌پوشاند و:

* به‌جای ثابت‌های protobuf، **enumهای رشته‌ای** می‌پذیرد (`timeframe="H1"`، `sort="open_desc"`)،
* ظرف‌های protobuf را به فهرست‌های ساده پایتون **باز می‌کند**،
* **نام‌های کلیدواژه دوستانه** (`side`، `lots`، `sl`، `tp`، `magic`) می‌گیرد و آن‌ها را به درخواست خام نگاشت می‌کند،
* **پیش‌فرض‌های معقول** را پر می‌کند (مثلاً یک بازه تاریخچه برای `quote_history`).

عملیات تک‌خطی سطح بالا و اندازه‌گذاری بر اساس ریسک یک لایه بالاتر در [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) قرار دارند (از طریق `service.sugar` در دسترس است).

```
MT4Sugar    (بالا)   عملیات تک‌خطی، اندازه‌گذاری بر اساس ریسک، ناظرها
MT4Service  (میانی)  پوشش دوستانه  ← شما اینجا هستید
MT4Account  (پایین)  gRPC / protobuf خام
```

---

## 🚦 گروه‌های متد

هر گروه در یک صفحه مستند شده است؛ پیوندها را دنبال کنید.

* **[1. اطلاعات حساب](./1.%20Account_Information.md)** — `account_summary`، `trade_stats`، `trade_unrealized_pl`، `equity_history`، `trade_stats_equity_history`
* **[2. سفارش‌ها و تاریخچه](./2.%20Orders_History.md)** — `opened_orders`، `opened_orders_tickets`، `orders_history`
* **[3. نمادها و قیمت‌ها](./3.%20Symbols_Quotes.md)** — `symbols`، `quote`، `quote_many`، `quote_history`، `symbol_params_many`، `tick_value_with_size`، `symbol_select`، `server_timezone`
* **[4. عملیات معاملاتی](./4.%20Trading_Operations.md)** — `order_send`، `order_modify`، `order_close_delete`، `order_close_by` **+** کمک‌کننده‌های `MT4ServiceTrade` (`buy_market`، `sell_market`، `buy_limit`/`stop`، `sell_limit`/`stop`، `close`، `close_partial`، `close_by`، `modify_sl_tp`، `set_trade_defaults`، `order_send_with_defaults`)
* **[5. متدهای استریم](./5.%20Streaming_Methods.md)** — `on_symbol_tick`، `on_trade`، `on_opened_orders_tickets`، `on_opened_orders_profit`، `on_connect_state`

---

## 🔌 اتصال و چرخه عمر

`MT4Service` یک `MT4Account` را می‌پوشاند؛ از طریق هر یک از آن‌ها متصل شوید.

| متد | توضیح |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | اتصال از طریق نام سرور کارگزار. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | اتصال به میزبان/درگاه ترمینال. |
| `reconnect()` | برقراری دوباره نشست. |
| `disconnect(delete=False)` | آزاد کردن نشست. |
| `get_headers()` | سرآیندهای فراداده gRPC فعلی. |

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

## 🧩 ویژگی `sugar`

`service.sugar` یک [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) آماده و متصل به این سرویس برمی‌گرداند — API سطح بالا:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ کمک‌کننده‌های معامله — `MT4ServiceTrade`

کمک‌کننده‌های راحت سفارش در یک کلاس همراه کوچک به نام `MT4ServiceTrade` قرار دارند که روی یک `MT4Service` ساخته شده است:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="ربات من")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

این‌ها در [4. عملیات معاملاتی](./4.%20Trading_Operations.md) مستند شده‌اند.

---

## همچنین ببینید

* [MT4Account — نمای کلی اصلی](../MT4Account/MT4Account.Master.Overview.md)
* [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [مرجع کدهای بازگشتی](../All_Guides/RETURN_CODES_REFERENCE.md)
