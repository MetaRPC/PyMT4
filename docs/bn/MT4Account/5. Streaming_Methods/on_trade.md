# ট্রেড ইভেন্ট Stream

> ট্রেড ইভেন্টের একটি লাইভ async stream — অর্ডার খোলা, আপডেট ও সরানো।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.on_trade(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnTrade(OnTradeRequest) -> stream of OnTradeReply`
* **Payload:** `OnTradeData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি async generator যা অর্ডারের লাইফসাইকেল বদলালেই চলে — নতুন, পরিবর্তিত, বন্ধ/সরানো।
* **কেন দরকার।** পোল করার বদলে অর্ডার কার্যকলাপে তাৎক্ষণিক সাড়া দিতে (মনিটর, কপি বট, ড্যাশবোর্ড)।
* **কখন ব্যবহার করবেন।** অর্ডার ঘিরে যেকোনো ইভেন্ট-চালিত লজিক। `cancellation_event` দিয়ে চালান।

---

## 🎯 উদ্দেশ্য

* নতুন / আপডেট / সরানো অর্ডার ইভেন্ট
* প্রতি অর্ডারের অপারেশন টাইপ (`SUB_OP_*`)
* ইভেন্ট গ্রুপ টাইপ (লাভ বনাম আপডেট)
* প্রতিটি ইভেন্টের সঙ্গে অ্যাকাউন্ট স্ন্যাপশট

---

## মেথড সিগনেচার

```python
async def on_trade(
    self,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OnTradeRequest {}
```

**Payload মেসেজ:**

```protobuf
message OnTradeData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  OnTadeEventData event_data = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnTadeEventData {
  repeated OnTradeOrderInfo new_orders = 1;
  repeated OnTradeUpdatedOrderInfo updated_orders = 2;   // প্রতিটিতে previous / current আছে
  repeated OnTradeOrderInfo removed_orders = 3;
  repeated OnTradeOrderInfo new_history_orders = 4;
}

message OnTradeOrderInfo {
  int32 ticket = 2;
  double lots = 7;
  double open_price = 9;
  double order_profit = 11;
  double stop_loss = 12;
  string symbol = 14;
  double take_profit = 15;
  SUB_ORDER_OPERATION_TYPE type = 16;
  // ... index, is_history, comment, commission, magic_number, open_time, swap, close_price, close_time, account_login
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | stream থামাতে সেট করুন। |

---

## ⬆️ আউটপুট — `OnTradeData`-এর async generator

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ইভেন্ট গ্রুপ (লাভ বনাম আপডেট) |
| `event_data.new_orders` | `list[OnTradeOrderInfo]` | নতুন খোলা/রাখা অর্ডার |
| `event_data.updated_orders` | `list[OnTradeUpdatedOrderInfo]` | পরিবর্তিত অর্ডার (`.previous` / `.current`) |
| `event_data.removed_orders` | `list[OnTradeOrderInfo]` | বন্ধ / মুছে ফেলা অর্ডার |
| `event_data.new_history_orders` | `list[OnTradeOrderInfo]` | ইতিহাসে চলে যাওয়া অর্ডার |

প্রতিটি `OnTradeOrderInfo`-এ থাকে `ticket`, `symbol`, `lots`, `open_price`, `stop_loss`, `take_profit`, `order_profit`, এবং `type` (`SUB_ORDER_OPERATION_TYPE`)।

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `MT4_SUB_ENUM_EVENT_GROUP_TYPE` — ফিল্ড `type`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `OrderProfit` | 0 | লাভ-আপডেট গ্রুপ |
| `OrderUpdate` | 1 | অর্ডার লাইফসাইকেল পরিবর্তন |

### `SUB_ORDER_OPERATION_TYPE` — অর্ডার `type`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `SUB_OP_BUY` | 0 | মার্কেট buy |
| `SUB_OP_SELL` | 1 | মার্কেট sell |
| `SUB_OP_BUYLIMIT` | 2 | Buy limit |
| `SUB_OP_SELLLIMIT` | 3 | Sell limit |
| `SUB_OP_BUYSTOP` | 4 | Buy stop |
| `SUB_OP_SELLSTOP` | 5 | Sell stop |

> অ্যাক্সেস করুন `subscriptions_pb2.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY` এবং
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderUpdate` দিয়ে।

---

## 🧩 নোট ও টিপস

* **প্রতি ইভেন্টে চারটি বাকেট।** `event_data` পরিবর্তন ভাগ করে `new_orders`, `updated_orders`, `removed_orders`, `new_history_orders`-এ — যেগুলো দরকার সেগুলো ঘুরে দেখুন।
* **আপডেটে আগে/পরে থাকে।** প্রতিটি `updated_orders` আইটেমে `.previous` ও `.current` আছে (দুটোই `OnTradeOrderInfo`) — ঠিক কী বদলেছে দেখতে তুলনা করুন (যেমন SL/TP)।
* **অর্ডার অপারেশন enum ট্রেডিং থেকে আলাদা।** Streaming ব্যবহার করে `SUB_OP_*` (`SUB_ORDER_OPERATION_TYPE`), [order_send](../4. Trading_Operations/order_send.md)-এর `OC_OP_*` নয় — একই অপারেশন, ভিন্ন enum।
* **সবসময় একটি `cancellation_event` দিন** এবং থামাতে `.set()` করুন — দেখুন [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।
* **কার্যকলাপ ছাড়া ইভেন্ট নেই।** কিছু ট্রেড না হলে কিছু আসে না — শান্ত থাকার প্রত্যাশা থাকলে timeout ব্যবহার করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) নতুন অর্ডার লগ করুন

```python
import MetaRpcMT4.mt4_term_api_subscriptions_pb2 as sub

LABEL = {
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUY: "BUY",   sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELL: "SELL",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYLIMIT: "BUY LIMIT",  sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLLIMIT: "SELL LIMIT",
    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_BUYSTOP: "BUY STOP",    sub.SUB_ORDER_OPERATION_TYPE.SUB_OP_SELLSTOP: "SELL STOP",
}

async def log_new_orders(account):
    async for ev in account.on_trade():
        for o in ev.event_data.new_orders:
            print(f"[নতুন] {LABEL.get(o.type,'?')} #{o.ticket} {o.symbol} @ {o.open_price:.5f}")
```

### ২) SL/TP পরিবর্তন দেখুন

ঠিক কী সরেছে জানাতে `previous`/`current` জোড়া ব্যবহার করুন।

```python
async def watch_modifications(account):
    async for ev in account.on_trade():
        for upd in ev.event_data.updated_orders:
            cur, prev = upd.current, upd.previous
            if (cur.stop_loss, cur.take_profit) != (prev.stop_loss, prev.take_profit):
                print(f"[পরিবর্তন] #{cur.ticket} {cur.symbol} "
                      f"SL {prev.stop_loss:.5f}->{cur.stop_loss:.5f} "
                      f"TP {prev.take_profit:.5f}->{cur.take_profit:.5f}")
```

### ৩) যেকোনো বন্ধে callback চালান

```python
import asyncio

async def on_close(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_trade(cancellation_event=cancel):
            for o in ev.event_data.removed_orders:
                callback(o)
    task = asyncio.create_task(pump())
    await stop.wait()
    cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ সাধারণ সমস্যা

* **ভুল enum।** এখানে অর্ডার অপারেশন `SUB_OP_*`, `OC_OP_*` নয় — মিশিয়ে ফেললে নীরবে মিলবে না।
* **বাতিল না করলে লিক হয়।** সবসময় আপনার `.set()` করা একটি `cancellation_event` দিয়ে stream থামান।
* **শান্ত সময়।** ট্রেডিং কার্যকলাপ নেই → ইভেন্ট নেই; চিরকাল ব্লক করবেন না, timeout ব্যবহার করুন।
* **আপডেটে আগে/পরে লাগে।** কী বদলেছে ধরে না নিয়ে `previous` বনাম `current` তুলনা করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **মার্কেট খোলা।** সাবস্ক্রাইব থাকা অবস্থায় 0.01 অর্ডার খুলুন তারপর বন্ধ করুন — আগে `new_orders`-এ, তারপর `removed_orders`-এ দেখবেন।
* **পরিবর্তন।** একটি অর্ডারের SL বদলান এবং নিশ্চিত করুন এটি `updated_orders`-এ আসে এবং `previous`/`current` আলাদা।
* **পরিষ্কারভাবে থামা।** `cancellation_event.set()` task লিক না করে `async for` শেষ করে।

---

## 📚 আরও দেখুন

* [Symbol Tick Stream](on_symbol_tick.md)
* [খোলা-অর্ডার লাভ Stream](on_opened_orders_profit.md)
* [অর্ডার পাঠানো](../4. Trading_Operations/order_send.md)
* [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ফিরে যান:** [Streaming মেথড — ওভারভিউ](Streaming_Methods.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
