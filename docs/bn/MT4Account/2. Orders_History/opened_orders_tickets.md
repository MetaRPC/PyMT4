# খোলা অর্ডারের ticket

> শুধু বর্তমানে খোলা অর্ডারের ticket নম্বর — "এখন কী খোলা আছে" পোল করার সবচেয়ে সস্তা উপায়।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.opened_orders_tickets(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrdersTickets(OpenedOrdersTicketsRequest) -> OpenedOrdersTicketsReply`
* **Payload:** `OpenedOrdersTicketsData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** খোলা ticket নম্বরের একটি সমতল তালিকা — দাম নেই, লাভ নেই, শুধু আইডি।
* **কেন দরকার।** উচ্চ-ফ্রিকোয়েন্সির "কিছু খোলা আছে / বদলেছে?" যাচাইয়ের জন্য ন্যূনতম payload।
* **কখন ব্যবহার করবেন।** পোলিং লুপ। আসল বিবরণ লাগলে [opened_orders](opened_orders.md) কল করুন।

---

## 🎯 উদ্দেশ্য

* ন্যূনতম payload — শুধু ticket আইডি
* ঘন লুপে কল করা সস্তা
* কিছু বদলালেই বিবরণ আনতে [opened_orders](opened_orders.md)-এর সঙ্গে জোড়া দিন

---

## মেথড সিগনেচার

```python
async def opened_orders_tickets(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OpenedOrdersTicketsRequest {
}
```

**Payload মেসেজ:**

```protobuf
message OpenedOrdersTicketsData {
  repeated int32 tickets = 1;   // খোলা অর্ডারের ticket (মার্কেট + পেন্ডিং)
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `OpenedOrdersTicketsData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `tickets` | `list[int]` | সব খোলা অর্ডারের ticket নম্বর (মার্কেট + পেন্ডিং) |

---

## 🧩 নোট ও টিপস

* **একটি সমতল তালিকা।** স্ট্রিমিং [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) পজিশন ও পেন্ডিং আলাদা করে; এটি দুটোই কভার করা একটিমাত্র `tickets` তালিকা ফেরত দেয়।
* **সেট গণিত কাজে লাগে।** আগের পোলের সঙ্গে পার্থক্য দেখতে এবং কী খুলেছে বা বন্ধ হয়েছে তা ধরতে একটি `set`-এ রূপান্তর করুন।
* **শুধু পরিবর্তনে বিবরণ আনুন।** এটি পোল করুন; সেট বদলালে নতুন বিবরণ পেতে একবার [opened_orders](opened_orders.md) কল করুন — প্রতি tick-এ পূর্ণ বিবরণ টানার চেয়ে অনেক সস্তা।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) কিছু খোলা আছে?

এক লাইনের লাইভনেস/এক্সপোজার যাচাই।

```python
async def has_open_orders(account) -> bool:
    data = await account.opened_orders_tickets()
    return len(data.tickets) > 0
```

### 2) পোলের মধ্যে খোলা / বন্ধ শনাক্ত করুন

খোলা অর্ডারের সেট বদলালেই সাড়া দিতে দুটি স্ন্যাপশটের পার্থক্য নিন।

```python
import asyncio

async def watch_changes(account, interval: float = 1.0):
    prev = set()
    while True:
        now = set((await account.opened_orders_tickets()).tickets)
        opened, closed = now - prev, prev - now
        if opened:
            print("খোলা:", sorted(opened))
        if closed:
            print("বন্ধ:", sorted(closed))
        prev = now
        await asyncio.sleep(interval)
```

### 3) সস্তায় পোল করুন, পরিবর্তনে বিবরণ আনুন

ticket সেট সত্যিই বদলালেই পূর্ণ অর্ডার বিবরণ টানুন।

```python
async def refresh_on_change(account, prev_tickets: set[int]):
    now = set((await account.opened_orders_tickets()).tickets)
    if now != prev_tickets:
        details = await account.opened_orders()     # শুধু প্রয়োজনে একটি বিস্তারিত কল
        print(f"এখন {len(details.order_infos)}টি খোলা অর্ডার")
        return now, details
    return now, None
```

---

## ⚠️ সাধারণ সমস্যা

* **শুধু আইডি।** এখানে দাম, SL/TP বা লাভ নেই — শুধু এই কল থেকে ঝুঁকির সিদ্ধান্ত নেওয়ার চেষ্টা করবেন না।
* **মার্কেট + পেন্ডিং মিশ্র।** কোন ticket ফিল হয়েছে আর কোনটি অপেক্ষমাণ, তালিকা তা বলে না; সেজন্য [opened_orders](opened_orders.md) ব্যবহার করুন।
* **ফ্ল্যাট হলে খালি।** খোলা অর্ডার নেই → খালি `tickets` তালিকা।

---

## 🧪 পরীক্ষার পরামর্শ

* **ফ্ল্যাট অ্যাকাউন্ট।** `tickets` খালি।
* **একটি অর্ডার খোলার পর।** নতুন ticket `tickets`-এ দেখা যায় এবং [order_send](../4. Trading_Operations/order_send.md) যে ticket ফেরত দেয় তার সঙ্গে মেলে।
* **পার্থক্য লজিক।** দুই পোলের মধ্যে একটি অর্ডার খুলুন তারপর বন্ধ করুন, এবং নিশ্চিত করুন পরিবর্তন-শনাক্তকারী একবার খোলা ও একবার বন্ধ হিসেবে জানায়।

---

## 📚 আরও দেখুন

* [খোলা অর্ডার](opened_orders.md)
* [অর্ডার হিস্টরি](orders_history.md)
* [খোলা অর্ডারের ticket (স্ট্রিম)](../5. Streaming_Methods/on_opened_orders_tickets.md)

* **ফিরে যান:** [অর্ডার ও হিস্টরি — ওভারভিউ](Orders_History.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
