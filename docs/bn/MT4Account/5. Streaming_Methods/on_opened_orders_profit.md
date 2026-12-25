# খোলা-অর্ডার লাভ Stream

> খোলা অর্ডারের একটি লাইভ P/L টিকার, টাইমারে পাঠানো হয় — সঙ্গে অ্যাকাউন্ট স্ন্যাপশট।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.on_opened_orders_profit(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersProfit(OnOpenedOrdersProfitRequest) -> stream of OnOpenedOrdersProfitReply`
* **Payload:** `OnOpenedOrdersProfitData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** প্রতি `timer_period_milliseconds`-এ প্রতিটি খোলা অর্ডারের বর্তমান ভাসমান P/L দেয়।
* **কেন দরকার।** পোল না করে রিয়েল-টাইম ভাসমান P/L — ঝুঁকি ড্যাশবোর্ড, ট্রেইলিং/এক্সিট লজিক।
* **কখন ব্যবহার করবেন।** লাইভ P/L পর্যবেক্ষণ ও লাভ-লক্ষ্য স্বয়ংক্রিয়করণ। `cancellation_event` দিয়ে চালান।

---

## 🎯 উদ্দেশ্য

* প্রতি অর্ডারের লাইভ লাভ
* পাঠানোর ব্যবধান নিয়ন্ত্রণ
* প্রতিটি আপডেটের সঙ্গে অ্যাকাউন্ট স্ন্যাপশট

---

## মেথড সিগনেচার

```python
async def on_opened_orders_profit(
    self,
    timer_period_milliseconds: int = 1000,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OnOpenedOrdersProfitRequest {
  int32 timer_period_milliseconds = 1;
}
```

**Payload মেসেজ:**

```protobuf
message OnOpenedOrdersProfitData {
  MT4_SUB_ENUM_EVENT_GROUP_TYPE type = 1;
  repeated OnOpenedOrdersProfitOrderInfo opened_orders_with_profit_updated = 2;
  OnEventAccountInfo account_info = 3;
  string terminal_instance_guid_id = 4;
}

message OnOpenedOrdersProfitOrderInfo {
  int32 ticket = 2;
  double lots = 6;
  double open_price = 8;
  double order_profit = 10;
  double stop_loss = 11;
  string symbol = 13;
  double take_profit = 14;
  SUB_ORDER_OPERATION_TYPE type = 15;
  // ... index, comment, commission, expiration, magic_number, open_time, swap
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `timer_period_milliseconds` | `int` | কত ঘন ঘন আপডেট পাঠানো হয়। ডিফল্ট 1000। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | stream থামাতে সেট করুন। |

---

## ⬆️ আউটপুট — `OnOpenedOrdersProfitData`-এর async generator

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `type` | `MT4_SUB_ENUM_EVENT_GROUP_TYPE` | ইভেন্ট গ্রুপ |
| `opened_orders_with_profit_updated` | `list[OnOpenedOrdersProfitOrderInfo]` | লাইভ P/Lসহ খোলা অর্ডার |

প্রতিটি `OnOpenedOrdersProfitOrderInfo`-এ থাকে `ticket`, `symbol`, `order_profit`, `lots`, `open_price`, `stop_loss`, `take_profit`, এবং `type` (`SUB_ORDER_OPERATION_TYPE`)।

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
> `subscriptions_pb2.MT4_SUB_ENUM_EVENT_GROUP_TYPE.OrderProfit` দিয়ে।

---

## 🧩 নোট ও টিপস

* **লাভের ফিল্ড `order_profit`** (এই আইটেমগুলোতে `profit` নয়)।
* **টাইমার-চালিত।** আপডেট আসে `timer_period_milliseconds`-এ, tick থেকে স্বাধীন — তাই দাম না বদলালেও P/L আপডেট পাবেন।
* **[on_trade](on_trade.md)-এর মতোই অপারেশন enum।** অর্ডার `type` হলো `SUB_ORDER_OPERATION_TYPE` (`SUB_OP_*`)।
* **বন্ধ মার্কেটেও কাজ করে** (টাইমারে বর্তমান অর্ডার পুনর্মূল্যায়ন করে), যদিও দাম না বদলালে P/L নড়বে না।
* **সবসময় একটি `cancellation_event` দিন** এবং থামাতে `.set()` করুন — দেখুন [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) প্রতি অর্ডারের লাইভ P/L

```python
async def live_pnl(account):
    async for ev in account.on_opened_orders_profit():
        for o in ev.opened_orders_with_profit_updated:
            print(f"#{o.ticket} {o.symbol} {o.order_profit:+.2f}")
```

### ২) মোট ভাসমান ক্ষতিতে সতর্কতা

সমষ্টিগত ভাসমান P/L সীমা ভাঙলে থামুন ও সতর্ক করুন।

```python
import asyncio

async def floating_guard(account, max_loss: float = -100.0):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(timer_period_milliseconds=2000,
                                                    cancellation_event=cancel):
        total = sum(o.order_profit for o in ev.opened_orders_with_profit_updated)
        print(f"ভাসমান: {total:+.2f}")
        if total <= max_loss:
            print(f"[সতর্কতা] ভাসমান {total:.2f} <= {max_loss} — ঝুঁকি কমান!")
            cancel.set()
            break
```

### ৩) লাভের লক্ষ্যে পৌঁছালে অর্ডার বন্ধ করুন

stream দেখুন এবং লাভ লক্ষ্যে পৌঁছালে ticket বন্ধ করুন।

```python
import asyncio

async def take_profit_at(account, ticket: int, target: float):
    cancel = asyncio.Event()
    async for ev in account.on_opened_orders_profit(cancellation_event=cancel):
        for o in ev.opened_orders_with_profit_updated:
            if o.ticket == ticket and o.order_profit >= target:
                await account.order_close_delete(order_ticket=ticket)
                print(f"#{ticket} লক্ষ্য {target:.2f} পৌঁছেছে -> বন্ধ")
                cancel.set()
                return
```

---

## ⚠️ সাধারণ সমস্যা

* **ফিল্ড হলো `order_profit`।** `profit` নয় — একটি সাধারণ `AttributeError`।
* **বাতিল না করলে লিক হয়।** আপনার `.set()` করা একটি `cancellation_event` দিয়ে থামান।
* **লুপের ভিতরে কাজ করা।** stream-এর ভিতর থেকে বন্ধ/পরিবর্তন করা ঠিক আছে, তবে প্রতি-tick কাজ হালকা রাখুন।
* **ফাঁকা অ্যাকাউন্ট।** কিছু খোলা না থাকলে `opened_orders_with_profit_updated` খালি।

---

## 🧪 পরীক্ষার পরামর্শ

* **খোলা অর্ডার থাকলে।** প্রতিটি আপডেট আপনার খোলা ticket তালিকাভুক্ত করে; `order_profit` দামের সঙ্গে নড়ে।
* **মোট।** যোগ করা `order_profit` মোটামুটি [account_summary](../1. Account_Information/account_summary.md) থেকে `equity − balance`-এর সঙ্গে মেলে।
* **পরিষ্কারভাবে থামা।** `cancellation_event.set()` task লিক না করে লুপ শেষ করে।

---

## 📚 আরও দেখুন

* [খোলা অর্ডার Tickets Stream](on_opened_orders_tickets.md)
* [ট্রেড ইভেন্ট Stream](on_trade.md)
* [অ্যাকাউন্ট সারাংশ](../1. Account_Information/account_summary.md)
* [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ফিরে যান:** [Streaming মেথড — ওভারভিউ](Streaming_Methods.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
