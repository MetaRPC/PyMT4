# MT4Service — جائزہ

> **مڈ لیول facade**: `MT4Account` جیسے ہی آپریشنز، مگر آسان Python دستخط اور کھولے گئے نتائج کے ساتھ۔

`MT4Service` **تہہ 2** ہے۔ یہ ایک منسلک [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) کو لپیٹتا ہے اور:

* protobuf مستقلات کی بجائے **سٹرنگ enums** قبول کرتا ہے (`timeframe="H1"`, `sort="open_desc"`)،
* protobuf کنٹینرز کو عام Python فہرستوں میں **کھولتا** ہے،
* **آسان کلیدی الفاظ کے نام** (`side`, `lots`, `sl`, `tp`, `magic`) لیتا ہے اور انہیں خام درخواست سے میپ کرتا ہے،
* **معقول ڈیفالٹس** بھرتا ہے (مثلاً `quote_history` کے لیے ہسٹری ونڈو)۔

ہائی لیول ایک سطری آپریشنز اور رسک کی بنیاد پر سائز ایک تہہ اوپر [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) میں ہیں (`service.sugar` کے طور پر دستیاب)۔

```
MT4Sugar    (HIGH)   ایک سطری آپریشنز، رسک سائز، واچرز
MT4Service  (MID)    آسان facade  ← آپ یہاں ہیں
MT4Account  (LOW)    خام gRPC / protobuf
```

---

## 🚦 طریقوں کے گروپس

ہر گروپ ایک صفحے میں دستاویزی ہے؛ لنکس پر جائیں۔

* **[1. اکاؤنٹ کی معلومات](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. آرڈرز اور تاریخ](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. سمبلز اور کوٹس](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. ٹریڈنگ آپریشنز](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` ہیلپرز (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. اسٹریمنگ طریقے](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 کنکشن اور لائف سائیکل

`MT4Service` ایک `MT4Account` کو لپیٹتا ہے؛ کسی ایک کے ذریعے کنیکٹ کریں۔

| طریقہ | تفصیل |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | بروکر سرور کے نام سے کنیکٹ کریں۔ |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | ٹرمینل host/port سے کنیکٹ کریں۔ |
| `reconnect()` | سیشن دوبارہ قائم کریں۔ |
| `disconnect(delete=False)` | سیشن چھوڑ دیں۔ |
| `get_headers()` | موجودہ gRPC میٹا ڈیٹا ہیڈرز۔ |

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

## 🧩 `sugar` پراپرٹی

`service.sugar` اس سروس سے بندھا تیار [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) واپس کرتا ہے — ہائی لیول API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ ٹریڈ ہیلپرز — `MT4ServiceTrade`

سہولت والے آرڈر ہیلپرز ایک چھوٹی ساتھی کلاس `MT4ServiceTrade` میں ہیں، جو `MT4Service` پر بنی ہے:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="میرا بوٹ")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

ان کی تفصیل [4. ٹریڈنگ آپریشنز](./4.%20Trading_Operations.md) میں ہے۔

---

## یہ بھی دیکھیں

* [MT4Account — مرکزی جائزہ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar حوالہ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [واپسی کے کوڈز کا حوالہ](../All_Guides/RETURN_CODES_REFERENCE.md)
