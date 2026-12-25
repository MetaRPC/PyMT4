# MT4Account — مرکزی جائزہ

> تیز واقفیت کے لیے ایک صفحہ: MetaTrader 4 کا لو لیول gRPC کلائنٹ۔ یہاں سے کسی بھی گروپ کے جائزے یا طریقے کی تفصیل پر جائیں۔

`MT4Account` **تہہ 1** ہے — MT4 ٹرمینل گیٹ وے پر براہِ راست gRPC/protobuf کالز۔ `MT4Service` (ٹائپ شدہ facade) اور `MT4Sugar` (ہائی لیول ہیلپرز) اس کے اوپر بنتے ہیں۔

یہ 5 گروپس میں **25 فیچر طریقے** فراہم کرتا ہے (ساتھ کنکشن اور stream ہیلپرز)۔ MT4 میں ایک ہی آرڈر فہرست ہے — positions/deals کی تقسیم، Depth-of-Market، `order_check` یا `order_calc_*` نہیں (وہ صرف MT5 میں ہیں)۔

---

## 🚦 یہاں سے شروع کریں — سیکشن جائزے

* **[1. اکاؤنٹ کی معلومات — جائزہ](./1.%20Account_Information/Account_Information.Overview.md)**  
  اکاؤنٹ اسنیپ شاٹ اور کارکردگی: بیلنس/ایکویٹی/مارجن، ٹریڈ اعدادوشمار، ایکویٹی کرو اور غیر حقیقی P/L کی انتہائیں۔
* **[2. آرڈرز اور تاریخ — جائزہ](./2.%20Orders_History/Orders_History.Overview.md)**  
  اس وقت کھلے آرڈرز (مارکیٹ + پینڈنگ)، ان کی ticket فہرستیں، اور بند آرڈرز کی تاریخ۔
* **[3. سمبلز اور کوٹس — جائزہ](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  سمبل فہرست، لائیو کوٹس، OHLC بار تاریخ، فی سمبل پیرامیٹرز، tick قدر، Market Watch انتخاب اور سرور ٹائم زون۔
* **[4. ٹریڈنگ آپریشنز — جائزہ](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  مارکیٹ/پینڈنگ آرڈرز بھیجیں، SL/TP/قیمت تبدیل کریں، بند یا حذف کریں، اور close-by۔
* **[5. اسٹریمنگ طریقے — جائزہ](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  ریئل ٹائم async generators: ticks، ٹریڈ ایونٹس، ticket فہرستیں اور کھلے آرڈر کا منافع۔

---

## 🧭 طریقوں کے گروپس

| گروپ | طریقے |
|-------|---------|
| اکاؤنٹ کی معلومات | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| آرڈرز اور تاریخ | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| سمبلز اور کوٹس | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| ٹریڈنگ آپریشنز | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| اسٹریمنگ طریقے | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 استعمال کا طریقہ (Python async/await)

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

> ہر طریقہ `async` ہے اور اسے await کرنا ضروری ہے۔ غلطیاں exceptions کی صورت میں سامنے آتی ہیں
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — دیکھیں
> [واپسی کوڈز کا حوالہ](../All_Guides/RETURN_CODES_REFERENCE.md)۔

---

## یہ بھی دیکھیں

* [ENUMS استعمال کا حوالہ](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC Stream کا انتظام](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service جائزہ](../MT4Service/MT4Service.Overview.md) · [MT4Sugar حوالہ](../MT4Sugar/MT4Sugar.Master.Overview.md)
