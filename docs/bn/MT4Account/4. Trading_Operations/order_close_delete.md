# অর্ডার বন্ধ / মুছে ফেলা

> মার্কেট অর্ডার (পুরোপুরি বা আংশিক) বন্ধ করুন অথবা পেন্ডিং অর্ডার মুছুন — দুটোর জন্য এক কল।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.order_close_delete(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderCloseDelete(OrderCloseDeleteRequest) -> OrderCloseDeleteReply`
* **Payload:** `OrderCloseDeleteData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** ফিল হওয়া মার্কেট অর্ডার (পুরো বা অংশ) বন্ধ করে, অথবা অপেক্ষমাণ পেন্ডিং অর্ডার সরায় — সার্ভার অর্ডারের ধরন দেখে সঠিক কাজ বেছে নেয়।
* **কেন দরকার।** পজিশন থেকে বেরোতে, আংশিক লাভ নিতে, বা পেন্ডিং বাতিল করতে।
* **কখন ব্যবহার করবেন।** লাভ/ক্ষতি নেওয়া, ধাপে ধাপে বেরোনো, বা পরিষ্কার করা। MT4Sugar-এর `close` / `close_all` / `cancel_pendings` এই মেথডকে মোড়ে।

---

## 🎯 উদ্দেশ্য

* মার্কেট অর্ডার পুরোপুরি বন্ধ করা
* মার্কেট অর্ডার আংশিক বন্ধ করা (`lots` পাঠান)
* পেন্ডিং অর্ডার মুছে ফেলা
* `mode` দিয়ে কোন কাজ হয়েছে তা জানা

---

## মেথড সিগনেচার

```python
async def order_close_delete(
    self,
    order_ticket: int,
    lots: Optional[float] = None,
    closing_price: Optional[float] = None,
    slippage: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OrderCloseDeleteRequest {
  int32 order_ticket = 1;
  double lots = 2;            // আংশিক বন্ধের ভলিউম; পুরো বন্ধে বাদ দিন
  double closing_price = 3;   // মার্কেট বন্ধের দাম (ঐচ্ছিক)
  int32 slippage = 4;
}
```

**Payload মেসেজ:**

```protobuf
message OrderCloseDeleteData {
  OrderCloseDeleteMode mode = 1;        // কোন কাজ হয়েছে
  string history_order_comment = 2;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `order_ticket` | `int` | যে ticket বন্ধ বা মুছতে হবে। |
| `lots` | float, ঐচ্ছিক | বন্ধ করার লট (আংশিক); পুরো বন্ধে বাদ দিন। |
| `closing_price` | float, ঐচ্ছিক | মার্কেট অর্ডারের বন্ধের দাম। |
| `slippage` | int, ঐচ্ছিক | পয়েন্টে সর্বোচ্চ স্লিপেজ। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | সেট করলে রিকোয়েস্ট বাতিল হয়। |

---

## ⬆️ আউটপুট — `OrderCloseDeleteData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `mode` | `OrderCloseDeleteMode` (`int`) | মার্কেট অর্ডার বন্ধ হয়েছে, নাকি পেন্ডিং মুছে গেছে |
| `history_order_comment` | `str` | ফলস্বরূপ হিস্টরি/বন্ধের comment |

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `OrderCloseDeleteMode` — ফিল্ড `mode`

| ধ্রুবক | মান | অর্থ |
|----------|-------|---------|
| `OCD_MARKET_ORDER` | 0 | একটি মার্কেট অর্ডার বন্ধ হয়েছে |
| `OCD_PENDING_ORDER` | 1 | একটি পেন্ডিং অর্ডার মুছে গেছে |

> `trading_helper_pb2.OrderCloseDeleteMode.OCD_MARKET_ORDER` দিয়ে অ্যাক্সেস করুন।

---

## 🧩 নোট ও টিপস

* **এক কল, দুই কাজ।** বন্ধ বনাম মুছে ফেলা আপনি বেছে নেন না — সার্ভার অর্ডারের ধরন দেখে করে এবং `mode`-এ জানায়।
* **আংশিক বন্ধ।** অর্ডারের ভলিউমের চেয়ে ছোট `lots` পাঠান; বাকি অংশ আলাদা ticket হিসেবে খোলা থাকে।
* **পেন্ডিং মুছতে `lots` উপেক্ষা হয়।** পেন্ডিং অর্ডার পুরোটাই সরানো হয়।
* **মার্কেট অর্ডার বন্ধ করতে বাজার খোলা থাকতে হবে** — সপ্তাহান্ত/বন্ধ বাজার `ERR_MARKET_CLOSED` (132) তোলে।
* **একসঙ্গে অনেক অর্ডার বন্ধ।** অনেক অর্ডার বন্ধ করতে হাতে লুপ না চালিয়ে MT4Sugar-এর `close_all` / `cancel_pendings` ব্যবহার করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) অর্ডার পুরোপুরি বন্ধ করা

```python
async def close(account, ticket: int):
    res = await account.order_close_delete(order_ticket=ticket)
    kind = "মার্কেট বন্ধ" if res.mode == 0 else "পেন্ডিং মুছে ফেলা"
    print(f"#{ticket}: {kind}")
    return res
```

### 2) আংশিক বন্ধ (ধাপে ধাপে বেরোনো)

পজিশনের অর্ধেক বন্ধ করুন, বাকিটা চলতে দিন।

```python
async def close_half(account, ticket: int, lots: float):
    half = round(lots / 2, 2)
    await account.order_close_delete(order_ticket=ticket, lots=half)
    print(f"#{ticket}: {half} লট বন্ধ, বাকি খোলা রাখা হয়েছে")
```

### 3) একটি symbol-এর সব অর্ডার বন্ধ করা

খোলা অর্ডার নিন, তারপর মিল থাকা প্রতিটি ticket বন্ধ করুন।

```python
async def close_symbol(account, symbol: str):
    data = await account.opened_orders()
    for o in data.order_infos:
        if o.symbol == symbol:
            try:
                await account.order_close_delete(order_ticket=o.ticket)
                print(f"বন্ধ হয়েছে #{o.ticket}")
            except Exception as e:
                print(f"#{o.ticket} ব্যর্থ: {e}")
```

---

## ⚠️ সাধারণ ভুল

* **বাজার বন্ধ।** সেশন বন্ধ থাকলে মার্কেট অর্ডার বন্ধ করলে `ERR_MARKET_CLOSED` (132) ওঠে — পেন্ডিং সাধারণত তখনও মুছা যায়।
* **আংশিক বন্ধের সীমা।** `lots` কে symbol-এর ভলিউম স্টেপ মানতে হবে এবং অর্ডারের ভলিউমের ≤ হতে হবে।
* **exception, কোড নয়।** ব্যর্থতা `ApiExceptionMT4` তোলে; `try/except`-এ মুড়ুন।
* **ইতিমধ্যে বন্ধ।** যে ticket আর নেই সেটি বন্ধ করতে গেলে exception ওঠে — পরিষ্কারের লুপে এটি সহ্য করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **রাউন্ড-ট্রিপ (মার্কেট খোলা)।** [order_send](order_send.md) তারপর `order_close_delete` → `mode == OCD_MARKET_ORDER`; ticketটি [opened_orders](../2. Orders_History/opened_orders.md) থেকে চলে যায়।
* **পেন্ডিং মুছে ফেলা।** একটি পেন্ডিং অর্ডার রাখুন এবং মুছুন → `mode == OCD_PENDING_ORDER`।
* **আংশিক।** 0.02 পজিশনের অংশ বন্ধ করুন এবং নিশ্চিত করুন 0.01 বাকি খোলা থাকে।

---

## 📚 আরও দেখুন

* [অর্ডার পাঠানো](order_send.md)
* [অর্ডার পরিবর্তন](order_modify.md)
* [বিপরীত অর্ডার দিয়ে বন্ধ](order_close_by.md)

* **ফিরে যান:** [ট্রেডিং অপারেশন — ওভারভিউ](Trading_Operations.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
