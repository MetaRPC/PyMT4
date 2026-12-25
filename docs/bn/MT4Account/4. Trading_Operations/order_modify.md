# অর্ডার পরিবর্তন

> বিদ্যমান অর্ডারের SL, TP, পেন্ডিং দাম বা মেয়াদ পরিবর্তন করুন।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.order_modify(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderModify(OrderModifyRequest) -> OrderModifyReply`
* **Payload:** `OrderModifyData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** যে অর্ডার ইতিমধ্যে আছে তার SL/TP (এবং পেন্ডিং অর্ডারের ক্ষেত্রে এন্ট্রি দাম / মেয়াদ) আপডেট করে।
* **কেন দরকার।** বন্ধ না করে লাইভ অর্ডার পরিচালনা করতে — ট্রেইলিং স্টপ, ব্রেকইভেন, পেন্ডিংয়ের দাম বদলানো।
* **কখন ব্যবহার করবেন।** যখনই সুরক্ষা বা পেন্ডিং দাম সমন্বয় করেন। MT4Sugar-এর `modify_sl_tp_by_price` / `modify_sl_tp_by_pips` এই মেথডকে মোড়ে।

---

## 🎯 উদ্দেশ্য

* লাইভ অর্ডারে SL / TP পরিবর্তন
* পেন্ডিং অর্ডারের দাম বদলানো
* পেন্ডিং অর্ডারের মেয়াদ আপডেট

---

## মেথড সিগনেচার

```python
async def order_modify(
    self,
    order_ticket: int,
    new_price: Optional[float] = None,
    new_stop_loss: Optional[float] = None,
    new_take_profit: Optional[float] = None,
    new_expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OrderModifyRequest {
  int32 order_ticket = 1;
  double new_price = 2;              // পেন্ডিং-অর্ডারের দাম
  double new_stop_loss = 3;
  double new_take_profit = 4;
  Timestamp new_expiration = 5;      // (+ new_expiration_utc)
}
```

**Payload মেসেজ:**

```protobuf
message OrderModifyData {
  bool order_was_modified = 1;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `order_ticket` | `int` | যে ticket পরিবর্তন করতে হবে। |
| `new_price` | float, ঐচ্ছিক | নতুন পেন্ডিং-অর্ডারের দাম (ফিল হওয়া মার্কেট অর্ডারে উপেক্ষিত)। |
| `new_stop_loss` | float, ঐচ্ছিক | নতুন SL দাম। |
| `new_take_profit` | float, ঐচ্ছিক | নতুন TP দাম। |
| `new_expiration` | datetime, ঐচ্ছিক | নতুন মেয়াদ (পেন্ডিং অর্ডার)। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | সেট করলে রিকোয়েস্ট বাতিল হয়। |

---

## ⬆️ আউটপুট — `OrderModifyData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `order_was_modified` | `bool` | পরিবর্তন প্রয়োগ হলে True |

> ব্যর্থ হলে কল `ApiExceptionMT4` তোলে — যেমন SL/TP খুব কাছে হলে `ERR_INVALID_STOPS` (130), অথবা কিছু না বদলালে বা অর্ডার বাজারের খুব কাছে থাকলে `ERR_NO_RESULT`/`ERR_TRADE_MODIFY_DENIED` (145)।

---

## 🧩 নোট ও টিপস

* **দাম, পিপ নয়।** `new_stop_loss` / `new_take_profit` পরম দাম — পিপ থেকে নিজে রূপান্তর করুন (অথবা MT4Sugar-এর `modify_sl_tp_by_pips` ব্যবহার করুন)।
* **শুধু যা বদলায় তা পাঠান।** যে ফিল্ড আপডেট করতে চান শুধু সেগুলো দিন; বাকিগুলো `None` রাখুন।
* **স্টপস লেভেল মানুন।** নতুন SL/TP দাম থেকে কমপক্ষে `TradeStopsLevel` পয়েন্ট দূরে থাকতে হবে ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md))।
* **পেন্ডিং বনাম মার্কেট।** `new_price`/`new_expiration` শুধু পেন্ডিং অর্ডারে অর্থবহ; ফিল হওয়া মার্কেট অর্ডারে SL/TP পরিবর্তন করুন।
* **কিছু ব্রোকারে কোনো পরিবর্তন না হওয়া ত্রুটি।** অপরিবর্তিত মান পাঠালে নীরবে সফল না হয়ে exception উঠতে পারে — কিছু সত্যিই বদলালেই কল করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) অর্ডারে SL ও TP সেট করা

```python
async def set_stops(account, ticket: int, sl: float, tp: float) -> bool:
    res = await account.order_modify(ticket, new_stop_loss=sl, new_take_profit=tp)
    print("পরিবর্তিত" if res.order_was_modified else "কোনো পরিবর্তন নেই")
    return res.order_was_modified
```

### 2) স্টপ ট্রেইল করা (শুধু SL সরানো)

লংয়ে দাম এগোলে স্টপ বাড়ান — একটি ট্রেইলিং ধাপ।

```python
async def trail_stop(account, ticket: int, symbol: str, distance_pips: float = 20):
    q = await account.quote(symbol)
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip = info.Point * (10 if info.Digits in (3, 5) else 1)
    new_sl = round(q.bid - distance_pips * pip, info.Digits)   # BUY-এর জন্য
    await account.order_modify(ticket, new_stop_loss=new_sl)
    print(f"SL -> {new_sl}")
```

### 3) পেন্ডিং অর্ডারের দাম বদলানো

অপেক্ষমাণ BUY LIMIT নতুন স্তরে সরান।

```python
async def reprice_pending(account, ticket: int, new_price: float):
    res = await account.order_modify(ticket, new_price=round(new_price, 5))
    return res.order_was_modified
```

---

## ⚠️ সাধারণ ভুল

* **পরম দাম।** SL/TP/price হলো দাম, দূরত্ব নয় — কলের আগে হিসাব করুন।
* **খুব কাছের স্টপ।** `TradeStopsLevel` লঙ্ঘন করলে `ERR_INVALID_STOPS` (130) ওঠে।
* **কোনো পরিবর্তন ছাড়া কল।** একই মান আবার পাঠালে exception উঠতে পারে (`ERR_TRADE_MODIFY_DENIED` 145 / কোনো ফলাফল নেই) — এর বিরুদ্ধে সতর্ক থাকুন।
* **exception, কোড নয়।** ব্যর্থতা `ApiExceptionMT4` তোলে; `try/except`-এ মুড়ুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (মার্কেট খোলা)।** খোলা অর্ডারের SL/TP পরিবর্তন করলে `order_was_modified == True` ফেরত আসে এবং নতুন মান [opened_orders](../2. Orders_History/opened_orders.md)-এ দেখা যায়।
* **খুব কাছের SL।** `TradeStopsLevel`-এর ভিতরে স্টপ দিলে `ERR_INVALID_STOPS` (130) ওঠে।
* **কোনো পরিবর্তন নেই।** একই SL/TP আবার প্রয়োগ করলে False ফেরত আসে বা exception ওঠে — আপনার কোড দুটোই সহ্য করে কিনা নিশ্চিত করুন।

---

## 📚 আরও দেখুন

* [অর্ডার পাঠানো](order_send.md)
* [অর্ডার বন্ধ / মুছে ফেলা](order_close_delete.md)
* [খোলা অর্ডার](../2. Orders_History/opened_orders.md)

* **ফিরে যান:** [ট্রেডিং অপারেশন — ওভারভিউ](Trading_Operations.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
