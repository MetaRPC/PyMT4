# MT4Account — نظرة عامة شاملة

> صفحة واحدة للتوجّه بسرعة: عميل gRPC بمستوى منخفض لـ MetaTrader 4. انتقل من هنا إلى نظرة أي مجموعة أو مواصفات أي طريقة.

`MT4Account` هي **الطبقة 1** — استدعاءات gRPC/protobuf مباشرة إلى بوابة طرفية MT4. تُبنى فوقها `MT4Service` (واجهة ذات أنواع) و`MT4Sugar` (مساعدات بمستوى عالٍ).

تكشف **25 طريقة وظيفية** عبر 5 مجموعات (إضافة إلى مساعدات الاتصال والبث). لدى MT4 قائمة أوامر واحدة — بلا فصل بين المراكز والصفقات، وبلا عمق السوق، وبلا `order_check` أو `order_calc_*` (تلك خاصة بـ MT5 فقط).

---

## 🚦 ابدأ هنا — نظرات عامة على الأقسام

* **[1. معلومات الحساب — نظرة عامة](./1.%20Account_Information/Account_Information.Overview.md)**  
  لقطة الحساب مع الأداء: الرصيد/حقوق الملكية/الهامش، وإحصاءات التداول، ومنحنى حقوق الملكية، والقيم القصوى للربح/الخسارة غير المحققة.
* **[2. الأوامر والسجل — نظرة عامة](./2.%20Orders_History/Orders_History.Overview.md)**  
  الأوامر المفتوحة حاليًا (سوق + معلّقة)، وقوائم تذاكرها، وسجل الأوامر المغلقة.
* **[3. الرموز والأسعار — نظرة عامة](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  قائمة الرموز، والأسعار المباشرة، وسجل شموع OHLC، ومعاملات كل رمز، وقيمة التيك، واختيار مراقبة السوق، والمنطقة الزمنية للخادم.
* **[4. عمليات التداول — نظرة عامة](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  إرسال أوامر السوق/المعلّقة، وتعديل SL/TP/السعر، والإغلاق أو الحذف، والإغلاق بأمر مقابل.
* **[5. طرق البث — نظرة عامة](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  مولّدات async في الوقت الفعلي: التيكات، وأحداث التداول، وقوائم التذاكر، وربح الأوامر المفتوحة.

---

## 🧭 مجموعات الطرق

| المجموعة | الطرق |
|-------|---------|
| معلومات الحساب | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| الأوامر والسجل | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| الرموز والأسعار | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| عمليات التداول | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| طرق البث | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 نمط الاستخدام (Python async/await)

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(
        user=12345678,
        password="your_password",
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

> كل طريقة هي `async` ويجب انتظارها بـ await. تظهر الأخطاء كاستثناءات
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — انظر
> [مرجع رموز الإرجاع](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## انظر أيضًا

* [مرجع استخدام ENUMS](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [إدارة بث gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [نظرة عامة على MT4Service](../MT4Service/MT4Service.Overview.md) · [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
