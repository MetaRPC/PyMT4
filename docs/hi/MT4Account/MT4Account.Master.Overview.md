# MT4Account — मुख्य अवलोकन

> जल्दी समझने के लिए एक पेज: MetaTrader 4 के लिए लो-लेवल gRPC क्लाइंट। यहाँ से किसी भी समूह के अवलोकन या मेथड स्पेक पर जाएँ।

`MT4Account` **लेयर 1** है — MT4 टर्मिनल गेटवे पर सीधे gRPC/protobuf कॉल। `MT4Service` (टाइप्ड फ़साड) और `MT4Sugar` (हाई-लेवल हेल्पर) इसी के ऊपर बनते हैं।

यह 5 समूहों में **25 फ़ीचर मेथड** देता है (साथ में कनेक्शन और स्ट्रीम हेल्पर)। MT4 में एक ही ऑर्डर सूची है — पोज़िशन/डील का विभाजन नहीं, मार्केट डेप्थ नहीं, `order_check` या `order_calc_*` नहीं (वे केवल MT5 में हैं)।

---

## 🚦 यहाँ से शुरू करें — सेक्शन अवलोकन

* **[1. खाता जानकारी — अवलोकन](./1.%20Account_Information/Account_Information.Overview.md)**  
  खाते का स्नैपशॉट और प्रदर्शन: बैलेंस/इक्विटी/मार्जिन, ट्रेड आँकड़े, इक्विटी कर्व और अनरियलाइज़्ड P/L के चरम मान।
* **[2. ऑर्डर और इतिहास — अवलोकन](./2.%20Orders_History/Orders_History.Overview.md)**  
  अभी खुले ऑर्डर (मार्केट + पेंडिंग), उनकी टिकट सूचियाँ, और बंद ऑर्डर का इतिहास।
* **[3. सिंबल और कोट — अवलोकन](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  सिंबल सूची, लाइव कोट, OHLC बार इतिहास, प्रति-सिंबल पैरामीटर, टिक वैल्यू, मार्केट वॉच चयन और सर्वर टाइमज़ोन।
* **[4. ट्रेडिंग ऑपरेशन — अवलोकन](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  मार्केट/पेंडिंग ऑर्डर भेजें, SL/TP/भाव बदलें, बंद या हटाएँ, और विपरीत ऑर्डर से बंद करें।
* **[5. स्ट्रीमिंग मेथड — अवलोकन](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  रियल-टाइम async जनरेटर: टिक, ट्रेड इवेंट, टिकट सूचियाँ और खुले ऑर्डर का लाभ।

---

## 🧭 मेथड समूह

| समूह | मेथड |
|-------|---------|
| खाता जानकारी | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| ऑर्डर और इतिहास | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| सिंबल और कोट | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| ट्रेडिंग ऑपरेशन | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| स्ट्रीमिंग मेथड | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 उपयोग पैटर्न (Python async/await)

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

> हर मेथड `async` है और उसे await करना ज़रूरी है। त्रुटियाँ अपवाद के रूप में आती हैं
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — देखें
> [रिटर्न कोड संदर्भ](../All_Guides/RETURN_CODES_REFERENCE.md)।

---

## यह भी देखें

* [ENUMS उपयोग संदर्भ](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC स्ट्रीम प्रबंधन](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service अवलोकन](../MT4Service/MT4Service.Overview.md) · [MT4Sugar संदर्भ](../MT4Sugar/MT4Sugar.Master.Overview.md)
