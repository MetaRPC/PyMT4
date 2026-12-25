# MT4Account — முதன்மை மேலோட்டம்

> விரைவாகத் திசைகாட்ட ஒரு பக்கம்: MetaTrader 4-க்கான கீழ்நிலை gRPC client. இங்கிருந்து எந்தக் குழு மேலோட்டம் அல்லது method விவரக்குறிப்புக்கும் செல்லுங்கள்.

`MT4Account` என்பது **அடுக்கு 1** — MT4 terminal gateway-க்கு நேரடி gRPC/protobuf அழைப்புகள். `MT4Service` (typed facade) மற்றும் `MT4Sugar` (உயர்நிலை helper-கள்) இதன் மேல் கட்டப்படுகின்றன.

இது 5 குழுக்களில் **25 முக்கிய method-களை** வெளிப்படுத்துகிறது (மேலும் இணைப்பு & stream helper-கள்). MT4-இல் ஒரே order பட்டியல் உள்ளது — positions/deals பிரிவு, Depth-of-Market, `order_check` அல்லது `order_calc_*` இல்லை (அவை MT5-க்கு மட்டும்).

---

## 🚦 இங்கிருந்து தொடங்குங்கள் — பிரிவு மேலோட்டங்கள்

* **[1. கணக்குத் தகவல் — மேலோட்டம்](./1.%20Account_Information/Account_Information.Overview.md)**  
  கணக்கு snapshot மற்றும் செயல்திறன்: balance/equity/margin, வர்த்தக புள்ளிவிவரங்கள், equity வளைவு மற்றும் உணரப்படாத P/L உச்ச/அடி மதிப்புகள்.
* **[2. Order-கள் மற்றும் வரலாறு — மேலோட்டம்](./2.%20Orders_History/Orders_History.Overview.md)**  
  தற்போது திறந்த order-கள் (market + pending), அவற்றின் ticket பட்டியல்கள், மற்றும் மூடப்பட்ட order வரலாறு.
* **[3. Symbol-கள் மற்றும் Quote-கள் — மேலோட்டம்](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  Symbol பட்டியல், நேரடி quote-கள், OHLC bar வரலாறு, symbol வாரியான அளவுருக்கள், tick மதிப்பு, Market Watch தேர்வு மற்றும் server நேர மண்டலம்.
* **[4. வர்த்தகச் செயல்பாடுகள் — மேலோட்டம்](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  Market/pending order-களை அனுப்புதல், SL/TP/விலையை மாற்றுதல், மூடுதல் அல்லது நீக்குதல், மற்றும் close-by.
* **[5. Streaming முறைகள் — மேலோட்டம்](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  நேரடி async generator-கள்: tick-கள், வர்த்தக நிகழ்வுகள், ticket பட்டியல்கள் மற்றும் திறந்த order லாபம்.

---

## 🧭 Method குழுக்கள்

| குழு | Method-கள் |
|-------|---------|
| கணக்குத் தகவல் | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| Order-கள் மற்றும் வரலாறு | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Symbol-கள் மற்றும் Quote-கள் | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| வர்த்தகச் செயல்பாடுகள் | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Streaming முறைகள் | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 பயன்பாட்டு முறை (Python async/await)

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

> ஒவ்வொரு method-ம் `async` ஆகும்; அதை await செய்ய வேண்டும். பிழைகள் விதிவிலக்குகளாக வெளிப்படும்
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — பார்க்கவும்
> [Return code-கள் குறிப்பு](../All_Guides/RETURN_CODES_REFERENCE.md).

---

## மேலும் பார்க்க

* [ENUM-கள் பயன்பாட்டுக் குறிப்பு](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC Stream மேலாண்மை](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service மேலோட்டம்](../MT4Service/MT4Service.Overview.md) · [MT4Sugar குறிப்பு](../MT4Sugar/MT4Sugar.Master.Overview.md)
