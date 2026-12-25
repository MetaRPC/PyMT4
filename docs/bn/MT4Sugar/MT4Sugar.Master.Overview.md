# MT4Sugar — প্রধান ওভারভিউ

> **হাই-লেভেল API**: এক লাইনের অপারেশন, পিপ-ভিত্তিক SL/TP, ঝুঁকিভিত্তিক সাইজিং, ট্রেইলিং স্টপ, watcher ও waiter। বেশিরভাগ স্ট্র্যাটেজির জন্য সেরা শুরুর জায়গা।

`MT4Sugar` হলো **স্তর ৩**। এটি [`MT4Service`](../MT4Service/MT4Service.Overview.md)-এর ওপর বসে raw অপারেশনগুলোকে সহজ এক লাইনের কলে রূপ দেয় — আপনি সিম্বল, লট, পিপ ও দাম দেন, আর এটি নরমালাইজেশন, enum ম্যাপিং ও অভ্যন্তরীণ সংযোগ সামলায়।

```
MT4Sugar    (HIGH)   এক লাইনের কল, ঝুঁকি সাইজিং, ট্রেইলিং, watcher  ← আপনি এখানে আছেন
MT4Service  (MID)    MT4Account-এর ওপর সহজ facade
MT4Account  (LOW)    raw gRPC / protobuf
```

সংযুক্ত সার্ভিস থেকে একটি ইনস্ট্যান্স নিন:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account
from app.MT4Service import MT4Service

async def main():
    account = MT4Account(user=..., password=..., grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name="MetaQuotes-Demo",
                                         base_chart_symbol="EURUSD", timeout_seconds=30)
    service = MT4Service(account)
    sugar = service.sugar                 # ← হাই-লেভেল API

    # এক লাইনের কল:
    q = await sugar.last_quote("EURUSD")
    lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

    await account.channel.close()

asyncio.run(main())
```

> সীমিত পরিসরের ব্যবহারের জন্য `MT4Sugar(service)` `async with`-ও সমর্থন করে।

---

## 🚦 মেথড গ্রুপ

* **[1. সংযোগ ও ডিফল্ট](./1.%20Connection_Defaults.md)** — `ensure_connected`, `ping`, `set_defaults`, `with_defaults`, `ensure_symbol`, `diag_snapshot`, `disconnect`
* **[2. দাম ও কোট](./2.%20Prices_Quotes.md)** — `last_quote`, `mid_price`, `quotes`, `spread_pips`, `ticks`, `bars`, `wait_price`
* **[3. সিম্বল গণিত ও নরমালাইজেশন](./3.%20Symbol_Math.md)** — `point`, `digits`, `pip_size`, `pips_to_price`, `price_to_pips`, `normalize_price`, `normalize_lot`, `tick_value`
* **[4. ঝুঁকি সাইজিং](./4.%20Risk_Sizing.md)** — `calc_lot_by_risk`, `calc_cash_risk`, `breakeven_price`
* **[5. অর্ডার এন্ট্রি](./5.%20Order_Entry.md)** — `buy_market`, `sell_market`, `buy_limit`, `sell_limit`, `buy_stop`, `sell_stop`, `place_order`
* **[6. অর্ডার ব্যবস্থাপনা](./6.%20Order_Management.md)** — `modify_sl_tp_by_pips`, `modify_sl_tp_by_price`, `close`, `close_partial`, `close_by`, `close_by_tickets`, `close_all`, `cancel_pendings`
* **[7. ট্রেইলিং ও ব্রেকইভেন](./7.%20Trailing_Breakeven.md)** — `set_trailing_stop`, `unset_trailing_stop`, `auto_breakeven`, `close_by_breakeven`
* **[8. Watcher ও Waiter](./8.%20Watchers_Waiters.md)** — `watch_ticks`, `watch_trades`, `watch_opened_orders`, `watch_profit`, `watch_tickets`, `unwatch`, `wait_filled`, `wait_closed`
* **[9. অর্ডার তথ্য ও এক্সপোজার](./9.%20Order_Info.md)** — `find_orders`, `orders_for_symbol`, `positions_value`, `exposure_summary`

---

## 🧩 নিয়মাবলি

* **পিপ, পয়েন্ট নয়।** SL/TP ও দূরত্ব **পিপে** থাকে (`sl_pips`, `tp_pips`, `distance_pips`); Sugar সিম্বলের পিপ সাইজ দিয়ে সেগুলোকে দামে রূপান্তর করে।
* **এন্ট্রি মেথডে `lots` শুধু কীওয়ার্ড হিসেবে** দিতে হয় (`buy_market("EURUSD", lots=0.01)`)।
* **নরমালাইজেশন স্বয়ংক্রিয়।** লট ভলিউম স্টেপে মেলানো হয়, আর দাম সিম্বলের digits অনুযায়ী গোল করা হয়।
* **ডিফল্ট।** `set_defaults(...)` কলগুলোতে পুনরায় ব্যবহৃত ডিফল্ট সিম্বল/magic/deviation/ঝুঁকি সেট করে; `with_defaults(...)` সীমিত পরিসরের ওভাররাইড।
* **ত্রুটি** `MT4Error`-এর সাবক্লাস তোলে (`OrderRejected`, `ModifyRejected`, …) — দেখুন [রিটার্ন কোড রেফারেন্স](../All_Guides/RETURN_CODES_REFERENCE.md)।

---

## আরও দেখুন

* [MT4Service — ওভারভিউ](../MT4Service/MT4Service.Overview.md)
* [MT4Account — প্রধান ওভারভিউ](../MT4Account/MT4Account.Master.Overview.md)
* [রিটার্ন কোড রেফারেন্স](../All_Guides/RETURN_CODES_REFERENCE.md)
* [gRPC স্ট্রিম ব্যবস্থাপনা](../All_Guides/GRPC_STREAM_MANAGEMENT.md)
