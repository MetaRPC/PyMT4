# অর্ডার হিস্টরি

> সময়সীমা, পেজিং ও সাজানোর মোডসহ বন্ধ (ঐতিহাসিক) অর্ডার — আপনার ট্রেড লগ।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.orders_history(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.AccountHelper`
* **RPC:** `OrdersHistory(OrdersHistoryRequest) -> OrdersHistoryReply`
* **Payload:** `OrdersHistoryData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি সময় উইন্ডোতে বন্ধ অর্ডারের তালিকা, প্রতিটিতে খোলা/বন্ধ দাম ও সময় এবং রিয়ালাইজড লাভ।
* **কেন দরকার।** রিপোর্টিং, P/L বিশ্লেষণ, জয়ের হারের পরিসংখ্যান, স্ট্র্যাটেজি যাচাই।
* **কখন ব্যবহার করবেন।** সেশনের পর, বা আসলে কী ঘটেছে তা অডিট করতে চাইলে।

---

## 🎯 উদ্দেশ্য

* তারিখসীমায় বন্ধ অর্ডার
* প্রতি অর্ডারে খোলা/বন্ধ দাম, খোলা/বন্ধ সময়, রিয়ালাইজড লাভ
* বড় হিস্টরির জন্য পেজিনেশন (`total_count`, `next_page_token`)
* সাজানোর ক্রম বেছে নিন

---

## মেথড সিগনেচার

```python
async def orders_history(
    self,
    sort_mode: EnumOrderHistorySortType = EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time: Optional[datetime] = None,
    to_time: Optional[datetime] = None,
    page_number: Optional[int] = None,
    items_per_page: Optional[int] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ (মূল ফিল্ড):**

```protobuf
message OrdersHistoryRequest {
  EnumOrderHistorySortType input_sort_mode = 1;
  Timestamp input_from = 2;        // উইন্ডোর শুরু
  Timestamp input_to = 3;          // উইন্ডোর শেষ
  int32 page_number = 4;
  int32 items_per_page = 5;
  string page_token = 6;
  int32 page_size = 7;
  Timestamp input_from_utc = 8;
  Timestamp input_to_utc = 9;
}
```

**Payload মেসেজ:**

```protobuf
message OrdersHistoryData {
  repeated HistoryOrderInfo orders_info = 1;
  int32 total_count = 2;
  string next_page_token = 3;
}

message HistoryOrderInfo {
  string comment = 1;
  double commision = 2;            // proto বানান (একটি s)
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
  Timestamp close_time = 17;
  double close_price = 18;
  int64 account_login = 19;
  Timestamp expiration_time_utc = 20;
  Timestamp open_time_utc = 21;
  Timestamp close_time_utc = 22;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `sort_mode` | `EnumOrderHistorySortType` | সাজানোর ক্রম; ডিফল্ট `HISTORY_SORT_BY_CLOSE_TIME_DESC`। |
| `from_time` | datetime, ঐচ্ছিক | উইন্ডোর শুরু (UTC)। |
| `to_time` | datetime, ঐচ্ছিক | উইন্ডোর শেষ (UTC)। |
| `page_number` | int, ঐচ্ছিক | শূন্য-ভিত্তিক পেজ সূচক। |
| `items_per_page` | int, ঐচ্ছিক | পেজের আকার। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `OrdersHistoryData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `orders_info` | `list[HistoryOrderInfo]` | এই পেজের বন্ধ অর্ডার |
| `total_count` | `int` | কোয়েরির সঙ্গে মিলে যাওয়া মোট অর্ডার (সব পেজ মিলিয়ে) |
| `next_page_token` | `str` | পরের পেজের token/cursor (token দিয়ে পেজিং হলে) |

প্রতিটি `HistoryOrderInfo` (খোলা-অর্ডারের গঠনে বন্ধের ফিল্ড যোগ করে):

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `ticket` | `int` | অর্ডার ticket |
| `symbol` | `str` | symbol |
| `order_type` | `OpenedOrderType` (`int`) | অপারেশন (`OO_OP_*`) |
| `lots` | `float` | ভলিউম |
| `open_price` / `close_price` | `float` | এন্ট্রি / এক্সিট দাম |
| `stop_loss` / `take_profit` | `float` | SL / TP দাম (সেট না থাকলে 0) |
| `profit` | `float` | রিয়ালাইজড লাভ (swap/কমিশন বাদে) |
| `swap` / `commision` | `float` | খরচ (proto বানান `commision` লক্ষ্য করুন) |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | এন্ট্রি / এক্সিট সময় |
| `magic_number` | `int` | Expert/magic আইডি |
| `comment` | `str` | অর্ডার কমেন্ট |

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `EnumOrderHistorySortType` — ইনপুট `sort_mode`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `HISTORY_SORT_BY_OPEN_TIME_ASC` | 0 | খোলার সময় অনুসারে, আরোহী |
| `HISTORY_SORT_BY_OPEN_TIME_DESC` | 1 | খোলার সময় অনুসারে, অবরোহী |
| `HISTORY_SORT_BY_CLOSE_TIME_ASC` | 2 | বন্ধের সময় অনুসারে, আরোহী |
| `HISTORY_SORT_BY_CLOSE_TIME_DESC` | 3 | বন্ধের সময় অনুসারে, অবরোহী (ডিফল্ট) |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_ASC` | 4 | ticket আইডি অনুসারে, আরোহী |
| `HISTORY_SORT_BY_ORDER_TICKET_ID_DESC` | 5 | ticket আইডি অনুসারে, অবরোহী |

> `order_type` [opened_orders](opened_orders.md)-এর মতোই একই `OpenedOrderType` (`OO_OP_*`) enum ব্যবহার করে।

---

## 🧩 নোট ও টিপস

* **উইন্ডো সীমিত করুন।** `from_time` ও `to_time` দুটোই দিন; বাদ দিলে সব হিস্টরির ডিফল্ট পেজ ফেরত আসে।
* **`total_count` পেজিং চালায়।** এটি পূর্ণ মিলের সংখ্যা — যতক্ষণ `page_number * items_per_page < total_count` পেজ ঘুরতে থাকুন।
* **প্রতি ট্রেডের নিট ফল** হলো `profit + swap + commision` (খরচ সাধারণত ঋণাত্মক)।
* **ব্যালেন্স/ক্রেডিট সারি।** খোলা অর্ডারের মতো, `OO_OP_BALANCE`/`OO_OP_CREDIT` দেখা যেতে পারে — ট্রেড পরিসংখ্যানের জন্য এগুলো বাদ দিন।
* **অনুপাতের জন্য [trade_stats](../1. Account_Information/trade_stats.md) পছন্দ করুন।** এটি প্রফিট ফ্যাক্টর, জয়ের হার, ড্রডাউন হিসাব করে দেয়; কাঁচা সারি লাগলে `orders_history` ব্যবহার করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) গত ৩০ দিন — বন্ধ ট্রেডের টেবিল

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

async def recent_history(account, days: int = 30):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    print(f"{days} দিনে {hist.total_count}টি বন্ধ অর্ডার")
    for o in hist.orders_info[:20]:
        side = "BUY" if o.order_type == ah.OpenedOrderType.OO_OP_BUY else "SELL"
        net = o.profit + o.swap + o.commision
        print(f"  #{o.ticket} {o.symbol:<8} {side:<4} {o.lots:.2f} "
              f"{o.open_price:.5f}->{o.close_price:.5f}  নিট={net:+.2f}")
```

### 2) একটি উইন্ডোর রিয়ালাইজড P/L ও জয়ের হার

```python
from datetime import datetime, timedelta, timezone

async def window_pnl(account, days: int = 7):
    end = datetime.now(timezone.utc)
    hist = await account.orders_history(from_time=end - timedelta(days=days), to_time=end)
    trades = [o for o in hist.orders_info]
    realized = sum(o.profit + o.swap + o.commision for o in trades)
    wins = sum(1 for o in trades if (o.profit + o.swap + o.commision) > 0)
    wr = wins / len(trades) * 100 if trades else 0.0
    print(f"{len(trades)}টি ট্রেড | রিয়ালাইজড {realized:+.2f} | জয়ের হার {wr:.1f}%")
    return realized
```

### 3) দীর্ঘ হিস্টরি পেজ ধরে দেখুন

প্রতিটি পেজ হাঁটতে `total_count` + `items_per_page` ব্যবহার করুন।

```python
from datetime import datetime, timedelta, timezone

async def all_history(account, days: int = 365, page_size: int = 100):
    end = datetime.now(timezone.utc)
    start = end - timedelta(days=days)
    out, page = [], 0
    while True:
        res = await account.orders_history(
            from_time=start, to_time=end,
            page_number=page, items_per_page=page_size,
        )
        out.extend(res.orders_info)
        if (page + 1) * page_size >= res.total_count or not res.orders_info:
            break
        page += 1
    print(f"সংগ্রহ করা হয়েছে {len(out)} / {res.total_count} অর্ডার")
    return out
```

---

## ⚠️ সাধারণ সমস্যা

* **খরচ আলাদা।** `profit`-এ `swap`/`commision` থাকে না — প্রকৃত নিটের জন্য সেগুলো যোগ করুন।
* **অর্থপূর্ণ ফলের জন্য উইন্ডো লাগে।** `from_time`/`to_time` ছাড়া আপনি ডিফল্ট পেজ পান, "সবকিছু" নয়।
* **পেজের সীমা।** `total_count` সংগ্রহ হয়ে গেলে (বা কোনো পেজ খালি এলে) থামুন, যাতে অসীম লুপ না হয়।
* **Proto বানান:** `commision` (একটি s)।

---

## 🧪 পরীক্ষার পরামর্শ

* **জানা উইন্ডো।** হিস্টরি আছে এমন ডেমো অ্যাকাউন্টে `len(orders_info) <= total_count` এবং টাইমস্ট্যাম্প `[from_time, to_time]`-এর মধ্যে পড়ে।
* **রাউন্ড-ট্রিপ।** একটি অর্ডার খুলুন তারপর বন্ধ করুন, তারপর এখনকে কভার করা উইন্ডো কোয়েরি করুন — ticket একটি `close_time` ও রিয়ালাইজড `profit` নিয়ে দেখা যায়।
* **পেজিং।** `items_per_page` `total_count`-এর চেয়ে ছোট হলে, জোড়া লাগানো পেজগুলো ডুপ্লিকেট ছাড়া পূর্ণ সেটের সমান।

---

## 📚 আরও দেখুন

* [খোলা অর্ডার](opened_orders.md)
* [খোলা অর্ডারের ticket](opened_orders_tickets.md)
* [ট্রেড পরিসংখ্যান](../1. Account_Information/trade_stats.md)

* **ফিরে যান:** [অর্ডার ও হিস্টরি — ওভারভিউ](Orders_History.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
