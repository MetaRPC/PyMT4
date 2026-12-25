# MT4Service — अवलोकन

> **मिड-लेवल फ़साड**: `MT4Account` जैसी ही ऑपरेशन, लेकिन अधिक परिचित Python सिग्नेचर और अनपैक किए गए परिणामों के साथ।

`MT4Service` **Layer 2** है। यह कनेक्टेड [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md) का wrapper है और:

* protobuf स्थिरांकों के बजाय **स्ट्रिंग enum** स्वीकार करता है (`timeframe="H1"`, `sort="open_desc"`),
* protobuf कंटेनरों को सादी Python सूचियों में **अनपैक** करता है,
* **परिचित कीवर्ड नाम** (`side`, `lots`, `sl`, `tp`, `magic`) लेता है और उन्हें कच्चे request पर मैप करता है,
* **उचित डिफ़ॉल्ट** भरता है (जैसे `quote_history` के लिए इतिहास विंडो)।

हाई-लेवल एक-पंक्ति ऑपरेशन और जोखिम आधारित आकार एक लेयर ऊपर [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) में हैं (`service.sugar` से पहुँचा जा सकता है)।

```
MT4Sugar    (HIGH)   एक-पंक्ति ऑपरेशन, जोखिम आधारित आकार, वॉचर
MT4Service  (MID)    परिचित फ़साड  ← आप यहाँ हैं
MT4Account  (LOW)    कच्चा gRPC / protobuf
```

---

## 🚦 मेथड समूह

हर समूह एक ही पेज पर दस्तावेज़ित है; लिंक का अनुसरण करें।

* **[1. अकाउंट जानकारी](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[2. ऑर्डर और इतिहास](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[3. सिंबल और भाव](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[4. ट्रेडिंग ऑपरेशन](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` हेल्पर (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[5. स्ट्रीमिंग मेथड](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 कनेक्शन और जीवनचक्र

`MT4Service` एक `MT4Account` का wrapper है; दोनों में से किसी से भी कनेक्ट करें।

| मेथड | विवरण |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | ब्रोकर सर्वर नाम से कनेक्ट करें। |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | टर्मिनल host/port से कनेक्ट करें। |
| `reconnect()` | सेशन फिर से स्थापित करें। |
| `disconnect(delete=False)` | सेशन छोड़ें। |
| `get_headers()` | वर्तमान gRPC मेटाडेटा हेडर। |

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

## 🧩 `sugar` प्रॉपर्टी

`service.sugar` इस सर्विस से बँधा तैयार [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) लौटाता है — हाई-लेवल API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ ट्रेड हेल्पर — `MT4ServiceTrade`

सुविधाजनक ऑर्डर हेल्पर एक छोटी साथी क्लास `MT4ServiceTrade` में हैं, जो `MT4Service` पर बनी है:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="मेरा बॉट")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

ये [4. ट्रेडिंग ऑपरेशन](./4.%20Trading_Operations.md) में दस्तावेज़ित हैं।

---

## यह भी देखें

* [MT4Account — मुख्य अवलोकन](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar संदर्भ](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [रिटर्न कोड संदर्भ](../All_Guides/RETURN_CODES_REFERENCE.md)
