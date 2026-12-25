# MT4Account — প্রধান ওভারভিউ

> দ্রুত পরিচিতির জন্য এক পাতা: MetaTrader 4-এর লো-লেভেল gRPC ক্লায়েন্ট। এখান থেকে যেকোনো গ্রুপ ওভারভিউ বা মেথড স্পেকে যান।

`MT4Account` হলো **স্তর ১** — MT4 টার্মিনাল গেটওয়েতে সরাসরি gRPC/protobuf কল। `MT4Service` (টাইপযুক্ত facade) এবং `MT4Sugar` (হাই-লেভেল হেল্পার) এর ওপর নির্মিত।

এটি ৫টি গ্রুপে **২৫টি ফিচার মেথড** দেয় (এছাড়া সংযোগ ও stream হেল্পার)। MT4-এ একটিমাত্র অর্ডার তালিকা আছে — positions/deals বিভাজন, Depth-of-Market, `order_check` বা `order_calc_*` নেই (সেগুলো শুধু MT5-এ)।

---

## 🚦 এখান থেকে শুরু করুন — বিভাগ ওভারভিউ

* **[১. অ্যাকাউন্ট তথ্য — ওভারভিউ](./1.%20Account_Information/Account_Information.Overview.md)**  
  অ্যাকাউন্ট স্ন্যাপশট ও পারফরম্যান্স: ব্যালেন্স/ইকুইটি/মার্জিন, ট্রেড পরিসংখ্যান, ইকুইটি কার্ভ এবং অবাস্তবায়িত P/L-এর চরম মান।
* **[২. অর্ডার ও ইতিহাস — ওভারভিউ](./2.%20Orders_History/Orders_History.Overview.md)**  
  বর্তমানে খোলা অর্ডার (মার্কেট + পেন্ডিং), তাদের ticket তালিকা, এবং বন্ধ অর্ডারের ইতিহাস।
* **[৩. সিম্বল ও কোট — ওভারভিউ](./3.%20Symbols_Quotes/Symbols_Quotes.Overview.md)**  
  symbol তালিকা, লাইভ কোট, OHLC বার ইতিহাস, প্রতি-symbol প্যারামিটার, tick মান, Market Watch নির্বাচন এবং সার্ভার টাইমজোন।
* **[৪. ট্রেডিং অপারেশন — ওভারভিউ](./4.%20Trading_Operations/Trading_Operations.Overview.md)**  
  মার্কেট/পেন্ডিং অর্ডার পাঠানো, SL/TP/দাম পরিবর্তন, বন্ধ বা মুছে ফেলা, এবং close-by।
* **[৫. Streaming মেথড — ওভারভিউ](./5.%20Streaming_Methods/Streaming_Methods.Overview.md)**  
  রিয়েল-টাইম async generator: tick, ট্রেড ইভেন্ট, ticket তালিকা এবং খোলা অর্ডারের লাভ।

---

## 🧭 মেথড গ্রুপ

| গ্রুপ | মেথড |
|-------|---------|
| অ্যাকাউন্ট তথ্য | `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history` |
| অর্ডার ও ইতিহাস | `opened_orders`, `opened_orders_tickets`, `orders_history` |
| Symbol ও কোট | `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone` |
| ট্রেডিং অপারেশন | `order_send`, `order_modify`, `order_close_delete`, `order_close_by` |
| Streaming মেথড | `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state` |

---

## 🔌 ব্যবহারের ধরন (Python async/await)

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

> প্রতিটি মেথড `async` এবং অবশ্যই await করতে হবে। ত্রুটি exception হিসেবে দেখা যায়
> (`ApiExceptionMT4` / `ConnectExceptionMT4`) — দেখুন
> [রিটার্ন কোড রেফারেন্স](../All_Guides/RETURN_CODES_REFERENCE.md)।

---

## আরও দেখুন

* [ENUMS ব্যবহার রেফারেন্স](../All_Guides/ENUMS_USAGE_REFERENCE.md)
* [gRPC Stream ব্যবস্থাপনা](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
* [MT4Service ওভারভিউ](../MT4Service/MT4Service.Overview.md) · [MT4Sugar রেফারেন্স](../MT4Sugar/MT4Sugar.Master.Overview.md)
