# MT4Service — نظرة عامة

> **واجهة المستوى المتوسط**: العمليات نفسها التي يوفّرها `MT4Account`، لكن بتوقيعات Python أوضح ونتائج مفكوكة.

`MT4Service` هو **Layer 2**. يغلّف [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) متصلًا، و:

* يقبل **تعدادات نصية** (`timeframe="H1"`، `sort="open_desc"`) بدل ثوابت protobuf،
* **يفك** حاويات protobuf إلى قوائم Python عادية،
* يأخذ **أسماء وسائط مألوفة** (`side`، `lots`، `sl`، `tp`، `magic`) ويعيّنها إلى الطلب الخام،
* يملأ **قيمًا افتراضية معقولة** (مثل نافذة سجل لـ `quote_history`).

العمليات عالية المستوى بسطر واحد وحساب حجم الصفقة وفق المخاطر تقع طبقةً أعلى في [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) (يمكن الوصول إليها عبر `service.sugar`).

```
MT4Sugar    (عالٍ)     عمليات بسطر واحد، حساب حجم الصفقة وفق المخاطر، المراقبون
MT4Service  (متوسط)   واجهة مألوفة  ← أنت هنا
MT4Account  (منخفض)   gRPC / protobuf خام
```

---

## 🚦 مجموعات الطرق

كل مجموعة موثّقة في صفحة واحدة؛ اتبع الروابط.

* **[1. معلومات الحساب](./1.%20Account_Information.md)** — `account_summary`، `trade_stats`، `trade_unrealized_pl`، `equity_history`، `trade_stats_equity_history`
* **[2. الأوامر والسجل](./2.%20Orders_History.md)** — `opened_orders`، `opened_orders_tickets`، `orders_history`
* **[3. الرموز والأسعار المباشرة](./3.%20Symbols_Quotes.md)** — `symbols`، `quote`، `quote_many`، `quote_history`، `symbol_params_many`، `tick_value_with_size`، `symbol_select`، `server_timezone`
* **[4. عمليات التداول](./4.%20Trading_Operations.md)** — `order_send`، `order_modify`، `order_close_delete`، `order_close_by` **+** مساعدات `MT4ServiceTrade` (`buy_market`، `sell_market`، `buy_limit`/`stop`، `sell_limit`/`stop`، `close`، `close_partial`، `close_by`، `modify_sl_tp`، `set_trade_defaults`، `order_send_with_defaults`)
* **[5. طرق التدفق](./5.%20Streaming_Methods.md)** — `on_symbol_tick`، `on_trade`، `on_opened_orders_tickets`، `on_opened_orders_profit`، `on_connect_state`

---

## 🔌 الاتصال ودورة الحياة

`MT4Service` يغلّف `MT4Account`؛ يمكن الاتصال عبر أيٍّ منهما.

| الطريقة | الوصف |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | الاتصال عبر اسم خادم الوسيط. |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | الاتصال بمضيف/منفذ الطرفية. |
| `reconnect()` | إعادة إنشاء الجلسة. |
| `disconnect(delete=False)` | تحرير الجلسة. |
| `get_headers()` | ترويسات بيانات gRPC الوصفية الحالية. |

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

## 🧩 خاصية `sugar`

`service.sugar` يعيد [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) جاهزًا ومرتبطًا بهذه الخدمة — واجهة المستوى العالي:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ مساعدات التداول — `MT4ServiceTrade`

مساعدات الأوامر المريحة موجودة في صنف مرافق صغير، `MT4ServiceTrade`، مبني على `MT4Service`:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="البوت الخاص بي")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

وهي موثّقة في [4. عمليات التداول](./4.%20Trading_Operations.md).

---

## انظر أيضًا

* [MT4Account — نظرة عامة شاملة](../MT4Account/MT4Account.Master.Overview.md)
* [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [مرجع رموز الإرجاع](../All_Guides/RETURN_CODES_REFERENCE.md)
