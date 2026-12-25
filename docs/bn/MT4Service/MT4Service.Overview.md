# MT4Service — ওভারভিউ

> **মিড-লেভেল facade**: `MT4Account`-এর মতোই অপারেশন, তবে আরও সহজ Python সিগনেচার এবং আনপ্যাক করা ফলাফলসহ।

`MT4Service` হলো **স্তর ২**। এটি একটি সংযুক্ত [`MT4Account`](../MT4Account/MT4Account.Master.Overview.md)-কে র‍্যাপ করে এবং:

* protobuf কনস্ট্যান্টের বদলে **স্ট্রিং enum** গ্রহণ করে (`timeframe="H1"`, `sort="open_desc"`),
* protobuf কন্টেইনার **আনপ্যাক** করে সাধারণ Python লিস্টে রূপান্তর করে,
* **সহজ কীওয়ার্ড নাম** (`side`, `lots`, `sl`, `tp`, `magic`) নেয় এবং সেগুলোকে raw রিকোয়েস্টে ম্যাপ করে,
* **যৌক্তিক ডিফল্ট** পূরণ করে (যেমন `quote_history`-এর জন্য একটি হিস্টরি উইন্ডো)।

হাই-লেভেল ওয়ান-লাইনার ও ঝুঁকিভিত্তিক সাইজিং এক স্তর উপরে [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md)-এ থাকে (`service.sugar` দিয়ে পাওয়া যায়)।

```
MT4Sugar    (HIGH)   ওয়ান-লাইনার, ঝুঁকিভিত্তিক সাইজিং, ওয়াচার
MT4Service  (MID)    সহজ facade  ← আপনি এখানে
MT4Account  (LOW)    raw gRPC / protobuf
```

---

## 🚦 মেথড গ্রুপ

প্রতিটি গ্রুপ একটি পাতায় নথিভুক্ত; লিংক অনুসরণ করুন।

* **[১. অ্যাকাউন্ট তথ্য](./1.%20Account_Information.md)** — `account_summary`, `trade_stats`, `trade_unrealized_pl`, `equity_history`, `trade_stats_equity_history`
* **[২. অর্ডার ও ইতিহাস](./2.%20Orders_History.md)** — `opened_orders`, `opened_orders_tickets`, `orders_history`
* **[৩. সিম্বল ও কোট](./3.%20Symbols_Quotes.md)** — `symbols`, `quote`, `quote_many`, `quote_history`, `symbol_params_many`, `tick_value_with_size`, `symbol_select`, `server_timezone`
* **[৪. ট্রেডিং অপারেশন](./4.%20Trading_Operations.md)** — `order_send`, `order_modify`, `order_close_delete`, `order_close_by` **+** `MT4ServiceTrade` হেল্পার (`buy_market`, `sell_market`, `buy_limit`/`stop`, `sell_limit`/`stop`, `close`, `close_partial`, `close_by`, `modify_sl_tp`, `set_trade_defaults`, `order_send_with_defaults`)
* **[৫. স্ট্রিমিং মেথড](./5.%20Streaming_Methods.md)** — `on_symbol_tick`, `on_trade`, `on_opened_orders_tickets`, `on_opened_orders_profit`, `on_connect_state`

---

## 🔌 সংযোগ ও লাইফসাইকেল

`MT4Service` একটি `MT4Account`-কে র‍্যাপ করে; যেকোনো একটির মাধ্যমে সংযোগ করা যায়।

| মেথড | বিবরণ |
|--------|-------------|
| `connect_by_server_name(server_name, base_symbol=None, timeout_s=None)` | ব্রোকার সার্ভারের নাম দিয়ে সংযোগ। |
| `connect_by_host_port(host, port, base_symbol=None, timeout_s=None)` | টার্মিনাল host/port-এ সংযোগ। |
| `reconnect()` | সেশন পুনরায় স্থাপন। |
| `disconnect(delete=False)` | সেশন মুক্ত করা। |
| `get_headers()` | বর্তমান gRPC metadata headers। |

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

## 🧩 `sugar` প্রপার্টি

`service.sugar` এই সার্ভিসের সঙ্গে বাঁধা একটি প্রস্তুত [`MT4Sugar`](../MT4Sugar/MT4Sugar.Master.Overview.md) ফেরত দেয় — হাই-লেভেল API:

```python
sugar = service.sugar
q = await sugar.last_quote("EURUSD")
```

---

## ⚙️ ট্রেড হেল্পার — `MT4ServiceTrade`

সুবিধাজনক অর্ডার হেল্পারগুলো একটি ছোট সহযোগী ক্লাস `MT4ServiceTrade`-এ থাকে, যা `MT4Service`-এর ওপর তৈরি:

```python
from app.MT4Service import MT4Service, MT4ServiceTrade

trade = MT4ServiceTrade(service)
trade.set_trade_defaults(magic=777, deviation_pips=3, comment="আমার বট")
# ticket = await trade.buy_market(symbol="EURUSD", lots=0.01, sl=..., tp=...)
```

এগুলো [৪. ট্রেডিং অপারেশন](./4.%20Trading_Operations.md)-এ নথিভুক্ত।

---

## আরও দেখুন

* [MT4Account — প্রধান ওভারভিউ](../MT4Account/MT4Account.Master.Overview.md)
* [MT4Sugar রেফারেন্স](../MT4Sugar/MT4Sugar.Master.Overview.md)
* [রিটার্ন কোড রেফারেন্স](../All_Guides/RETURN_CODES_REFERENCE.md)
