# খোলা অর্ডার Tickets Stream

> লাইভ খোলা ticket তালিকার একটি পর্যায়ক্রমিক stream — পজিশন ও পেন্ডিং অর্ডার।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.on_opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnOpenedOrdersTickets(OnOpenedOrdersTicketsRequest) -> stream of OnOpenedOrdersTicketsReply`
* **Payload:** `OnOpenedOrdersTicketsData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি হালকা heartbeat: প্রতি `pull_interval_milliseconds`-এ খোলা পজিশন ও পেন্ডিং-অর্ডার ticket-এর বর্তমান তালিকা দেয়।
* **কেন দরকার।** পুরো অর্ডার বিবরণ না টেনে সস্তায় “এখন কী খোলা?” পর্যবেক্ষণ।
* **কখন ব্যবহার করবেন।** পরিবর্তন শনাক্তকরণ ও সক্রিয়তা। পূর্ণ বিবরণের জন্য কিছু বদলালে [opened_orders](../2. Orders_History/opened_orders.md) আনুন।

---

## 🎯 উদ্দেশ্য

* পজিশন ও পেন্ডিং ticket তালিকা আলাদা
* সার্ভার-সাইড নমুনা ব্যবধান
* পর্যবেক্ষণ লুপের জন্য ন্যূনতম payload

---

## মেথড সিগনেচার

```python
async def on_opened_orders_tickets(
    self,
    pull_interval_milliseconds: int = 500,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OnOpenedOrdersTicketsRequest {
  int32 pull_interval_milliseconds = 1;
}
```

**Payload মেসেজ:**

```protobuf
message OnOpenedOrdersTicketsData {
  repeated int32 position_tickets = 1;
  repeated int32 pending_order_tickets = 2;
  Timestamp server_time = 3;
  Timestamp server_time_utc = 4;
  string terminal_instance_guid_id = 5;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `pull_interval_milliseconds` | `int` | সার্ভার কত ঘন ঘন ticket তালিকা নমুনা নেয়। ডিফল্ট 500। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | stream থামাতে সেট করুন। |

---

## ⬆️ আউটপুট — `OnOpenedOrdersTicketsData`-এর async generator

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `position_tickets` | `list[int]` | খোলা পজিশন (মার্কেট অর্ডার) ticket |
| `pending_order_tickets` | `list[int]` | পেন্ডিং অর্ডার ticket |
| `server_time` / `server_time_utc` | `datetime` | নমুনার সময় (সার্ভার / UTC) |

---

## 🧩 নোট ও টিপস

* **এখানে পজিশন ও পেন্ডিং আলাদা** — একবারের [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)-এর মতো নয়, যা একটিমাত্র সমতল তালিকা ফেরত দেয়।
* **`pull_interval_milliseconds` টিউন করুন।** 500 ms সাড়া দেয় দ্রুত; ধীর স্ট্র্যাটেজির জন্য বাড়ান (যেমন 2000) যাতে অতিরিক্ত কল কমে।
* **পরিবর্তনে বিবরণ আনুন।** ticket সেট বদলালে একবার [opened_orders](../2. Orders_History/opened_orders.md) কল করুন — পূর্ণ বিবরণ stream করবেন না।
* **সবসময় একটি `cancellation_event` দিন** এবং থামাতে `.set()` করুন — দেখুন [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।
* **বন্ধ মার্কেটেও এই heartbeat কাজ করে** (এটি বর্তমান অবস্থা নমুনা নেয়, tick নয়)।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) খোলা ticket-এর heartbeat

```python
async def heartbeat(account):
    async for ev in account.on_opened_orders_tickets(pull_interval_milliseconds=1000):
        print(f"পজিশন={list(ev.position_tickets)} পেন্ডিং={list(ev.pending_order_tickets)}")
```

### ২) খোলা / বন্ধ পজিশন শনাক্ত করুন

পরপর নমুনা তুলনা করুন এবং শুধু পরিবর্তনে কাজ করুন।

```python
import asyncio

async def watch_positions(account, stop: asyncio.Event):
    prev = set()
    cancel = asyncio.Event()
    async def pump():
        nonlocal prev
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            now = set(ev.position_tickets)
            if now != prev:
                print("খোলা:", now - prev, "বন্ধ:", prev - now)
                prev = now
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### ৩) পেন্ডিং অর্ডার দেখা দিলে সাড়া দিন

```python
import asyncio

async def wait_for_pending(account, timeout=30):
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_opened_orders_tickets(cancellation_event=cancel):
            if ev.pending_order_tickets:
                return list(ev.pending_order_tickets)
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return []
```

---

## ⚠️ সাধারণ সমস্যা

* **শুধু id।** এখানে দাম/লাভ নেই — বিবরণের জন্য [opened_orders](../2. Orders_History/opened_orders.md) আনুন।
* **বাতিল না করলে লিক হয়।** আপনার `.set()` করা একটি `cancellation_event` দিয়ে থামান।
* **ব্যবধানের ভারসাম্য।** খুব ছোট `pull_interval_milliseconds` বেশি কল করে; খুব বড় হলে দেরি হয় — আপনার প্রয়োজন অনুযায়ী টিউন করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **বিদ্যমান অর্ডার।** খোলা অর্ডার থাকলে `position_tickets` একবারের [opened_orders_tickets](../2. Orders_History/opened_orders_tickets.md)-এর সঙ্গে মেলে।
* **পরিবর্তন শনাক্তকরণ।** একটি অর্ডার খুলুন তারপর বন্ধ করুন এবং নিশ্চিত করুন পার্থক্য একবার খোলা, একবার বন্ধ রিপোর্ট করে।
* **পরিষ্কারভাবে থামা।** `cancellation_event.set()` task লিক না করে লুপ শেষ করে।

---

## 📚 আরও দেখুন

* [খোলা অর্ডার Tickets](../2. Orders_History/opened_orders_tickets.md)
* [খোলা-অর্ডার লাভ Stream](on_opened_orders_profit.md)
* [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ফিরে যান:** [Streaming মেথড — ওভারভিউ](Streaming_Methods.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
