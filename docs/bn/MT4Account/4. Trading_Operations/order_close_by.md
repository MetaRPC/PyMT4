# বিপরীত অর্ডার দিয়ে বন্ধ

> একই symbol-এর বিপরীত অর্ডার দিয়ে একটি অর্ডার বন্ধ করুন — এক অপারেশনে হেজ নেট করুন।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.order_close_by(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseBy(OrderCloseByRequest) -> OrderCloseByReply`
* **Payload:** `OrderCloseByData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একই symbol-এর বিপরীত দিকের অর্ডার ব্যবহার করে একটি অর্ডার বন্ধ করে, দুটোকে একে অপরের বিপরীতে নেট করে।
* **কেন দরকার।** প্রতিটি পা আলাদা করে বন্ধ না করে এক অপারেশনে হেজ নিষ্পত্তি করতে (একই symbol-এ একটি ক্রয় ও একটি বিক্রয়)।
* **কখন ব্যবহার করবেন।** যখন এক symbol-এ বিপরীত অর্ডার ধরে রাখেন এবং সেগুলো নেট করতে চান।

---

## 🎯 উদ্দেশ্য

* দুটি বিপরীত ticket-এর মধ্যে close-by
* এক কলে হেজ নেট করা
* ফলস্বরূপ বন্ধের দাম / লাভ পাওয়া

---

## মেথড সিগনেচার

```python
async def order_close_by(
    self,
    ticket_to_close: int,
    opposite_ticket_closing_by: int,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OrderCloseByRequest {
  int32 ticket_to_close = 1;
  int32 opposite_ticket_closing_by = 2;
}
```

**Payload মেসেজ:**

```protobuf
message OrderCloseByData {
  double close_price = 1;
  double profit = 2;
  Timestamp close_time = 3;
  Timestamp close_time_utc = 4;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `ticket_to_close` | `int` | যে ticket বন্ধ করা হবে। |
| `opposite_ticket_closing_by` | `int` | বন্ধ করতে ব্যবহৃত বিপরীত দিকের ticket। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | সেট করলে রিকোয়েস্ট বাতিল হয়। |

---

## ⬆️ আউটপুট — `OrderCloseByData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `close_price` | `float` | যে দামে close-by নিষ্পত্তি হয়েছে |
| `profit` | `float` | অপারেশন থেকে বাস্তবায়িত লাভ |
| `close_time` / `close_time_utc` | `datetime` | বন্ধের সময় (সার্ভার / UTC) |

---

## 🧩 নোট ও টিপস

* **দুই পা বিপরীত এবং একই symbol হতে হবে।** একই ইনস্ট্রুমেন্টে একটি BUY ও একটি SELL; close-by সেগুলো নেট করে।
* **ticket-এর ক্রম গুরুত্বপূর্ণ।** `ticket_to_close` হলো যেটি বন্ধ হচ্ছে; `opposite_ticket_closing_by` হলো পাল্টা অর্ডার।
* **ব্রোকার সমর্থন ভিন্ন।** সব ব্রোকার close-by অনুমতি দেয় না (এবং হেজিং অনুমোদিত থাকতে হয়); অসমর্থিত সেটআপ `ApiExceptionMT4` তোলে।
* **বিকল্প:** close-by না থাকলে প্রতিটি পা আলাদা করে [order_close_delete](order_close_delete.md) দিয়ে বন্ধ করুন।
* **বাজার খোলা থাকতে হবে** — বন্ধ সেশন `ERR_MARKET_CLOSED` (132) তোলে।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) একটি অর্ডার অন্যটি দিয়ে বন্ধ করা

```python
async def close_by(account, ticket: int, opposite: int):
    res = await account.order_close_by(ticket_to_close=ticket,
                                       opposite_ticket_closing_by=opposite)
    print(f"#{ticket} বন্ধ #{opposite} দিয়ে: লাভ={res.profit:+.2f} @ {res.close_price:.5f}")
    return res
```

### 2) একটি symbol-এ হেজ নেট করা

একই symbol-এ একটি ক্রয় ও একটি বিক্রয় খুঁজে একে অপরের বিপরীতে বন্ধ করুন।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def net_hedge(account, symbol: str):
    data = await account.opened_orders()
    buys  = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_BUY]
    sells = [o for o in data.order_infos if o.symbol == symbol and o.order_type == ah.OpenedOrderType.OO_OP_SELL]
    if buys and sells:
        res = await account.order_close_by(ticket_to_close=buys[0].ticket,
                                            opposite_ticket_closing_by=sells[0].ticket)
        print(f"{symbol} নেট হয়েছে: লাভ={res.profit:+.2f}")
        return res
    print(f"{symbol}-এ কোনো বিপরীত জোড়া নেই")
```

---

## ⚠️ সাধারণ ভুল

* **সত্যিকারের বিপরীত জোড়া হতে হবে।** একই symbol, বিপরীত দিক — নাহলে কল প্রত্যাখ্যাত হয়।
* **হেজিং বন্ধ থাকতে পারে।** যে ব্রোকার হেজিং (বা close-by) নিষেধ করে তারা `ApiExceptionMT4` তোলে; [order_close_delete](order_close_delete.md)-এ ফিরে যান।
* **বাজার বন্ধ।** বন্ধ সেশনে `ERR_MARKET_CLOSED` (132) ওঠে।
* **exception, কোড নয়।** `try/except`-এ মুড়ুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (মার্কেট খোলা, হেজিং অনুমোদিত)।** এক symbol-এ 0.01 BUY ও SELL খুলুন, তারপর `order_close_by` → দুটোই [opened_orders](../2. Orders_History/opened_orders.md) থেকে চলে যায়।
* **অসমর্থিত।** হেজিং না করা ব্রোকারে নিশ্চিত করুন কল নীরবে কিছু না করে exception তোলে।
* **ফলাফল ফিল্ড।** সফল হলে `close_price` ও `close_time` পূরণ হয়।

---

## 📚 আরও দেখুন

* [অর্ডার পাঠানো](order_send.md)
* [অর্ডার বন্ধ / মুছে ফেলা](order_close_delete.md)
* [অর্ডার পরিবর্তন](order_modify.md)

* **ফিরে যান:** [ট্রেডিং অপারেশন — ওভারভিউ](Trading_Operations.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
