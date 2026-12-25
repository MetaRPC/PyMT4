# খোলা অর্ডার

> আপনার বেছে নেওয়া সাজানোর ক্রমে, পূর্ণ বিবরণসহ বর্তমানে খোলা প্রতিটি অর্ডার (মার্কেট **এবং** পেন্ডিং)।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.opened_orders(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.AccountHelper`
* **RPC:** `OpenedOrders(OpenedOrdersRequest) -> OpenedOrdersReply`
* **Payload:** `OpenedOrdersData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** অ্যাকাউন্টে চালু অর্ডারের পূর্ণ তালিকা — মার্কেট পজিশন ও অপেক্ষমাণ পেন্ডিং অর্ডার — প্রতিটিতে দাম, SL/TP, লাভ, magic ও সময়।
* **কেন দরকার।** বর্তমান এক্সপোজার দেখা, পরিচালনা করা বা বন্ধ করা।
* **কখন ব্যবহার করবেন।** অর্ডারের বিবরণ লাগলে। শুধু ticket নম্বর লাগলে [opened_orders_tickets](opened_orders_tickets.md) ব্যবহার করুন (সস্তা)।

---

## 🎯 উদ্দেশ্য

* এক কলে সব খোলা মার্কেট ও পেন্ডিং অর্ডার
* প্রতি অর্ডারের পূর্ণ বিবরণ (দাম, SL/TP, লাভ, swap, magic)
* সাজানোর ক্রম বেছে নিন
* আপনার কোডে symbol / magic / দিক দিয়ে ফিল্টার করুন

---

## মেথড সিগনেচার

```python
async def opened_orders(
    self,
    sort_mode: EnumOpenedOrderSortType = EnumOpenedOrderSortType.SORT_BY_OPEN_TIME_ASC,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OpenedOrdersRequest {
  EnumOpenedOrderSortType sort_type = 1;
}
```

**Payload মেসেজ:**

```protobuf
message OpenedOrdersData {
  repeated OpenedOrderInfo order_infos = 1;
}

message OpenedOrderInfo {
  string comment = 1;
  double commision = 2;
  Timestamp expiration_time = 3;
  double lots = 4;
  int32 magic_number = 5;
  double open_price = 6;
  double profit = 7;
  double stop_loss = 8;
  double swap = 9;
  string symbol = 10;
  double take_profit = 11;
  int32 ticket = 12;
  int32 position_index = 13;
  OpenedOrderType order_type = 14;
  int32 sort_index = 15;
  Timestamp open_time = 16;
  int64 account_login = 17;
  Timestamp expiration_time_utc = 18;
  Timestamp open_time_utc = 19;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `sort_mode` | `EnumOpenedOrderSortType` | সাজানোর ক্রম; ডিফল্ট `SORT_BY_OPEN_TIME_ASC`। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `OpenedOrdersData`

`order_infos` — `OpenedOrderInfo`-এর একটি তালিকা:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `ticket` | `int` | অর্ডার ticket |
| `symbol` | `str` | symbol |
| `order_type` | `OpenedOrderType` (`int`) | অপারেশন (`OO_OP_*`) |
| `lots` | `float` | ভলিউম |
| `open_price` | `float` | খোলার / পেন্ডিং দাম |
| `stop_loss` / `take_profit` | `float` | SL / TP দাম (সেট না থাকলে 0) |
| `profit` | `float` | বর্তমান ফ্লোটিং লাভ |
| `swap` / `commision` | `float` | Swap / কমিশন (proto বানান `commision` লক্ষ্য করুন) |
| `magic_number` | `int` | Expert/magic আইডি |
| `comment` | `str` | অর্ডার কমেন্ট |
| `open_time` / `_utc` | `datetime` | খোলার সময় (সার্ভার / UTC) |
| `expiration_time` / `_utc` | `datetime` | পেন্ডিং অর্ডারের মেয়াদ |

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `EnumOpenedOrderSortType` — ইনপুট `sort_mode`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `SORT_BY_OPEN_TIME_ASC` | 0 | খোলার সময় অনুসারে, আরোহী |
| `SORT_BY_OPEN_TIME_DESC` | 1 | খোলার সময় অনুসারে, অবরোহী |
| `SORT_BY_ORDER_TICKET_ID_ASC` | 2 | ticket আইডি অনুসারে, আরোহী |
| `SORT_BY_ORDER_TICKET_ID_DESC` | 3 | ticket আইডি অনুসারে, অবরোহী |

### `OpenedOrderType` — ফিল্ড `order_type`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `OO_OP_BUY` | 0 | মার্কেট বাই |
| `OO_OP_SELL` | 1 | মার্কেট সেল |
| `OO_OP_BUYLIMIT` | 2 | বাই লিমিট (পেন্ডিং) |
| `OO_OP_SELLLIMIT` | 3 | সেল লিমিট (পেন্ডিং) |
| `OO_OP_BUYSTOP` | 4 | বাই স্টপ (পেন্ডিং) |
| `OO_OP_SELLSTOP` | 5 | সেল স্টপ (পেন্ডিং) |
| `OO_OP_BALANCE` | 6 | ব্যালেন্স রেকর্ড (ট্রেডযোগ্য নয়) |
| `OO_OP_CREDIT` | 7 | ক্রেডিট রেকর্ড (ট্রেডযোগ্য নয়) |

> Python-এ মান অ্যাক্সেস করুন `account_helper_pb2.OpenedOrderType.OO_OP_BUY` দিয়ে।

---

## 🧩 নোট ও টিপস

* **মার্কেট ও পেন্ডিং একই তালিকায়।** `order_type` এদের আলাদা করে: `OO_OP_BUY`/`OO_OP_SELL` ফিল হওয়া মার্কেট অর্ডার; `*LIMIT`/`*STOP` ধরনগুলো অপেক্ষমাণ পেন্ডিং অর্ডার।
* **বাই বনাম সেল দিক।** বাই দিক = `OO_OP_BUY`, `OO_OP_BUYLIMIT`, `OO_OP_BUYSTOP`; বিজোড় মান (1,3,5) সেল দিক।
* **`OO_OP_BALANCE` / `OO_OP_CREDIT`** হিসাবরক্ষণের রেকর্ড, ট্রেডযোগ্য অর্ডার নয় — এক্সপোজার যোগ করার সময় এগুলো বাদ দিন।
* **`profit` ফ্লোটিং** এবং এতে `swap`/`commision` থাকে না; প্রকৃত ক্যারি খরচের জন্য সেগুলো যোগ করুন।
* **Proto বানান:** কমিশন ফিল্ড `commision` (একটি s) — যেমন আছে তেমনই ব্যবহার করুন।
* **হালকা বিকল্প:** [opened_orders_tickets](opened_orders_tickets.md) দ্রুত পোলিংয়ের জন্য শুধু ticket নম্বর ফেরত দেয়।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) খোলা অর্ডারের টেবিল

বর্তমানে খোলা সবকিছুর পঠনযোগ্য স্ন্যাপশট প্রিন্ট করুন।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

TYPE = {
    ah.OpenedOrderType.OO_OP_BUY: "BUY",   ah.OpenedOrderType.OO_OP_SELL: "SELL",
    ah.OpenedOrderType.OO_OP_BUYLIMIT: "BUY LIMIT",  ah.OpenedOrderType.OO_OP_SELLLIMIT: "SELL LIMIT",
    ah.OpenedOrderType.OO_OP_BUYSTOP: "BUY STOP",    ah.OpenedOrderType.OO_OP_SELLSTOP: "SELL STOP",
}

async def print_open(account):
    data = await account.opened_orders()
    print(f"{'Ticket':>10} {'Symbol':<8} {'ধরন':<10} {'লট':>6} {'দাম':>10} {'লাভ':>10}")
    for o in data.order_infos:
        print(f"{o.ticket:>10} {o.symbol:<8} {TYPE.get(o.order_type,'?'):<10} "
              f"{o.lots:>6.2f} {o.open_price:>10.5f} {o.profit:>10.2f}")
    print(f"মোট ফ্লোটিং: {sum(o.profit for o in data.order_infos):+.2f}")
```

### 2) শুধু আমার বটের অর্ডার

কোনো স্ট্র্যাটেজি যে অর্ডার খুলেছে সেগুলো আলাদা করতে `magic_number` দিয়ে ফিল্টার করুন।

```python
async def my_orders(account, magic: int):
    data = await account.opened_orders()
    mine = [o for o in data.order_infos if o.magic_number == magic]
    floating = sum(o.profit + o.swap + o.commision for o in mine)
    print(f"magic {magic}: {len(mine)}টি অর্ডার, নিট {floating:+.2f}")
    return mine
```

### 3) প্রতি symbol-এ নিট এক্সপোজার

আপনার প্রকৃত দিকনির্দেশক এক্সপোজার দেখতে প্রতি symbol-এ চিহ্নযুক্ত লট যোগ করুন (শুধু মার্কেট অর্ডার)।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah
from collections import defaultdict

BUY  = {ah.OpenedOrderType.OO_OP_BUY}
SELL = {ah.OpenedOrderType.OO_OP_SELL}

async def net_exposure(account):
    data = await account.opened_orders()
    net = defaultdict(float)
    for o in data.order_infos:
        if o.order_type in BUY:
            net[o.symbol] += o.lots
        elif o.order_type in SELL:
            net[o.symbol] -= o.lots
    for sym, lots in sorted(net.items()):
        side = "লং" if lots > 0 else "শর্ট" if lots < 0 else "ফ্ল্যাট"
        print(f"{sym:<8} {lots:+.2f} লট ({side})")
    return dict(net)
```

---

## ⚠️ সাধারণ সমস্যা

* **পেন্ডিং অর্ডারে এখনও লাভ নেই।** একটি `*LIMIT`/`*STOP` অর্ডার ফিল হয়নি — এর `profit` 0; একে এক্সপোজার হিসেবে গণনা করবেন না।
* **ব্যালেন্স/ক্রেডিট সারি বাদ দিন।** `OO_OP_BALANCE` / `OO_OP_CREDIT` এখানে দেখা যায় কিন্তু এগুলো ট্রেড নয় — লট/এক্সপোজার হিসাব থেকে বাদ দিন।
* **SL/TP-এর 0 মানে "সেট করা হয়নি"**, শূন্য দাম নয়।
* **স্ন্যাপশট।** তালিকা কলের মুহূর্তের অবস্থা দেখায়; পরিবর্তনে লাইভ সাড়া দিতে [on_opened_orders_tickets](../5. Streaming_Methods/on_opened_orders_tickets.md) ব্যবহার করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **ফ্ল্যাট অ্যাকাউন্ট।** `order_infos` খালি; টেবিল ত্রুটি ছাড়াই শূন্য মোট প্রিন্ট করে।
* **একটি মার্কেট অর্ডার খোলা থাকলে।** নতুন ticket `order_type == OO_OP_BUY`/`OO_OP_SELL` এবং যুক্তিসঙ্গত `open_price` নিয়ে দেখা যায়।
* **Magic ফিল্টার।** ভিন্ন magic দিয়ে দুটি অর্ডার খুলুন এবং নিশ্চিত করুন `my_orders()` শুধু মিল থাকাটি ফেরত দেয়।

---

## 📚 আরও দেখুন

* [খোলা অর্ডারের ticket](opened_orders_tickets.md)
* [অর্ডার হিস্টরি](orders_history.md)
* [অর্ডার পাঠানো](../4. Trading_Operations/order_send.md)

* **ফিরে যান:** [অর্ডার ও হিস্টরি — ওভারভিউ](Orders_History.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
