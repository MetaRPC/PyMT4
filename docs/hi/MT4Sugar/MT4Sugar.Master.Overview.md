# MT4Sugar — मुख्य अवलोकन

> **हाई-लेवल API**: एक-पंक्ति ऑपरेशन, पिप्स-आधारित SL/TP, जोखिम साइज़िंग, ट्रेलिंग स्टॉप, वॉचर और वेटर। अधिकांश रणनीतियों के लिए सबसे अच्छी शुरुआत।

`MT4Sugar` **लेयर 3** है। यह [`MT4Service`](../MT4Service/MT4Service.Overview.md) के ऊपर बैठता है और कच्चे ऑपरेशन को सुविधाजनक एक-पंक्ति ऑपरेशन में बदलता है — आप सिंबल, लॉट, पिप्स और भाव देते हैं, और यह नॉर्मलाइज़ेशन, enum मैपिंग और आंतरिक काम संभालता है।

```
MT4Sugar    (HIGH)   एक-पंक्ति ऑपरेशन, जोखिम साइज़िंग, ट्रेलिंग, वॉचर  ← आप यहाँ हैं
MT4Service  (MID)    MT4Account पर सरल फ़साड
MT4Account  (LOW)    कच्चा gRPC / protobuf
```

कनेक्टेड सर्विस से इंस्टेंस लें:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← हाई-लेवल API

    # एक-पंक्ति ऑपरेशन:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> `MT4Sugar(service)` सीमित दायरे के उपयोग के लिए `async with` भी सपोर्ट करता है।

---

## 🚦 मेथड समूह

* **[1. कनेक्शन और डिफ़ॉल्ट](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. भाव और कोट](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. सिंबल गणित और नॉर्मलाइज़ेशन](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. जोखिम साइज़िंग](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. ऑर्डर एंट्री](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. ऑर्डर प्रबंधन](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. ट्रेलिंग और ब्रेकईवन](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. वॉचर और वेटर](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. ऑर्डर जानकारी और एक्सपोज़र](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 कन्वेंशन

* **पॉइंट नहीं, पिप्स।** SL/TP और दूरियां **पिप्स** में हैं (`sl_pips`, `tp_pips`, `distance_pips`); Sugar सिंबल के पिप आकार से उन्हें भाव में बदलता है।
* **एंट्री मेथड पर लॉट केवल कीवर्ड आर्ग्युमेंट हैं** (`buy_market("EURUSD", lots=0.01)`).
* **नॉर्मलाइज़ेशन अपने आप होता है।** लॉट वॉल्यूम स्टेप पर और भाव सिंबल के digits पर स्नैप होते हैं।
* **डिफ़ॉल्ट।** `set_defaults(...)` कॉलों में दोबारा इस्तेमाल होने वाला डिफ़ॉल्ट सिंबल/magic/deviation/जोखिम सेट करता है; `with_defaults(...)` सीमित दायरे का ओवरराइड है।
* **त्रुटियां** `MT4Error` उपवर्ग उठाती हैं (`OrderRejected`, `ModifyRejected`, …) — देखें [रिटर्न कोड संदर्भ](../All_Guides/RETURN_CODES_REFERENCE.md)।

---

## यह भी देखें

* [MT4Service — अवलोकन](../MT4Service/MT4Service.Overview.md)
* [MT4Account — मुख्य अवलोकन](../MT4Account/MT4Account.Master.Overview.md)
* [रिटर्न कोड संदर्भ](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC स्ट्रीम प्रबंधन](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
