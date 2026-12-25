# MT4Sugar — نظرة عامة شاملة

> **واجهة مستوى عالٍ**: عمليات بسطر واحد، وSL/TP بالنقاط، وتحديد الحجم وفق المخاطر، وأوامر الوقف المتحرك، والمراقبون والمنتظرون. أفضل نقطة بداية لمعظم الاستراتيجيات.

`MT4Sugar` هي **الطبقة 3**. تقع فوق [`MT4Service`](../MT4Service/MT4Service.Overview.md) وتحوّل العمليات الخام إلى عمليات بسطر واحد مريحة — تمرّر الرموز واللوتات والنقاط والأسعار، وتتولى هي التطبيع وتعيين التعدادات والتفاصيل الداخلية.

```
MT4Sugar    (HIGH)   عمليات بسطر واحد، الحجم وفق المخاطر، الوقف المتحرك، المراقبون  ← أنت هنا
MT4Service  (MID)    واجهة ودّية فوق MT4Account
MT4Account  (LOW)    gRPC / protobuf الخام
```

احصل على نسخة من خدمة متصلة:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← واجهة مستوى عالٍ

    # عمليات بسطر واحد:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> يدعم `MT4Sugar(service)` أيضًا `async with` للاستخدام ضمن نطاق محدد.

---

## 🚦 مجموعات الطرق

* **[1. الاتصال والقيم الافتراضية](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. الأسعار وعروض الأسعار](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. حسابات الرمز والتطبيع](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. تحديد الحجم وفق المخاطر](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. إدخال الأوامر](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. إدارة الأوامر](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. الوقف المتحرك ونقطة التعادل](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. المراقبون والمنتظرون](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. معلومات الأوامر والتعرض](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 الاصطلاحات

* **النقاط، وليست نقاط السعر.** تكون SL/TP والمسافات بـ**النقاط** (`sl_pips`، `tp_pips`، `distance_pips`)؛ يحوّل Sugar إلى أسعار عبر حجم نقطة الرمز.
* **اللوتات تُمرَّر كوسائط مسماة فقط** في طرق الإدخال (`buy_market("EURUSD", lots=0.01)`).
* **التطبيع تلقائي.** تُقرَّب اللوتات إلى خطوة الحجم، والأسعار إلى خانات الرمز العشرية.
* **القيم الافتراضية.** يضبط `set_defaults(...)` رمزًا/magic/انحرافًا/مخاطر افتراضية تُعاد استخدامها عبر الاستدعاءات؛ و`with_defaults(...)` تجاوز ضمن نطاق محدد.
* **الأخطاء** ترفع أصنافًا فرعية من `MT4Error` (`OrderRejected`، `ModifyRejected`، …) — انظر [مرجع رموز الإرجاع](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## انظر أيضًا

* [MT4Service — نظرة عامة](../MT4Service/MT4Service.Overview.md)
* [MT4Account — نظرة عامة شاملة](../MT4Account/MT4Account.Master.Overview.md)
* [مرجع رموز الإرجاع](../All_Guides/RETURN_CODES_REFERENCE.md)
* [إدارة تدفقات gRPC](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
