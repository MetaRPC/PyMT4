# MT4Account — نمای کلی اصلی

> یک صفحه برای جهت‌گیری سریع: کلاینت gRPC سطح پایین برای MetaTrader 4. از اینجا به نمای کلی هر گروه یا مشخصات هر متد بروید.

`MT4Account` **لایه ۱** است — فراخوانی‌های مستقیم gRPC/protobuf به درگاه ترمینال MT4. `MT4Service` (نمای تایپ‌شده) و `MT4Sugar` (کمک‌کننده‌های سطح بالا) روی آن ساخته می‌شوند.

این لایه **۲۵ متد اصلی** را در ۵ گروه ارائه می‌دهد (به‌علاوه کمک‌کننده‌های اتصال و جریان). MT4 یک فهرست سفارش واحد دارد — بدون تفکیک موقعیت/معامله، بدون Depth-of-Market، `order_check` یا `order_calc_*` (این‌ها فقط در MT5 هستند).

---

## 🚦 از اینجا شروع کنید — نمای کلی بخش‌ها

* **[۱. اطلاعات حساب — نمای کلی](./1.%20Account_Information/Account_Information.Overview.md)**  
  تصویر لحظه‌ای حساب به‌علاوه عملکرد: موجودی/ارزش ویژه/مارجین، آمار معاملات، منحنی ارزش ویژه و حدهای سود/زیان تحقق‌نیافته.
* **[۲. سفارش‌ها و تاریخچه — نمای کلی](./2.%20Orders_History/Orders_History.Overview.md)**  
  سفارش‌های باز فعلی (بازار + معلق)، فهرست تیکت‌های آن‌ها، و تاریخچه سفارش‌های بسته‌شده.
* **[۳. نمادها و قیمت‌ها — نمای کلی](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  فهرست نمادها، قیمت‌های زنده، تاریخچه میله‌های OHLC، پارامترهای هر نماد، ارزش تیک، انتخاب Market Watch و منطقه زمانی سرور.
* **[۴. عملیات معاملاتی — نمای کلی](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  ارسال سفارش بازار/معلق، تغییر SL/TP/قیمت، بستن یا حذف، و بستن متقابل.
* **[۵. روش‌های جریانی — نمای کلی](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  مولدهای async بلادرنگ: تیک‌ها، رویدادهای معامله، فهرست تیکت‌ها و سود سفارش‌های باز.

---

## 🧭 گروه‌های متد

| گروه | متدها |
|-------|---------|
| اطلاعات حساب | `account_summary`، `trade_stats`، `trade_unrealized_pl`، `equity_history`، `trade_stats_equity_history` |
| سفارش‌ها و تاریخچه | `opened_orders`، `opened_orders_tickets`، `orders_history` |
| نمادها و قیمت‌ها | `symbols`، `quote`، `quote_many`، `quote_history`، `symbol_params_many`، `tick_value_with_size`، `symbol_select`، `server_timezone` |
| عملیات معاملاتی | `order_send`، `order_modify`، `order_close_delete`، `order_close_by` |
| روش‌های جریانی | `on_symbol_tick`، `on_trade`، `on_opened_orders_tickets`، `on_opened_orders_profit`، `on_connect_state` |

---

## 🔌 الگوی استفاده (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="رمز_عبور_شما",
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

> هر متد `async` است و باید await شود. خطاها به‌صورت استثنا ظاهر می‌شوند
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — به
> [مرجع کدهای بازگشتی](../All_Guides/RETURN_CODES_REFERENCE.md) مراجعه کنید.

---

## همچنین ببینید

* [مرجع استفاده از ENUMها](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [مدیریت جریان gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [نمای کلی MT4Service](../MT4Service/MT4Service.Overview.md) · [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
