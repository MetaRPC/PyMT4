# অর্ডার পাঠানো

> মার্কেট বা পেন্ডিং অর্ডার পাঠান — ট্রেড খোলার লো-লেভেল এন্ট্রি পয়েন্ট।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.order_send(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** ঐচ্ছিক SL/TP, comment ও magicসহ মার্কেট অর্ডার খোলে বা পেন্ডিং অর্ডার রাখে।
* **কেন দরকার।** সবচেয়ে নিচের স্তরে অর্ডারের প্রতিটি ফিল্ডের ওপর পূর্ণ নিয়ন্ত্রণ।
* **কখন ব্যবহার করবেন।** যখন কাঁচা নিয়ন্ত্রণ লাগে। পিপভিত্তিক SL/TP, নরমালাইজেশন ও ঝুঁকিভিত্তিক সাইজিংয়ের জন্য MT4Sugar (`buy_market`, `buy_limit`, …) ব্যবহার করুন, যা এই মেথডকে মোড়ে।

---

## 🎯 উদ্দেশ্য

* মার্কেট অর্ডার খোলা (BUY / SELL)
* পেন্ডিং অর্ডার রাখা (LIMIT / STOP)
* SL / TP, comment ও magic number যোগ করা
* স্লিপেজ ও পেন্ডিং-অর্ডারের মেয়াদ সেট করা

---

## মেথড সিগনেচার

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (+ expiration_utc)
}
```

**Payload মেসেজ:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbol` | `str` | symbol-এর নাম। |
| `operation_type` | `OrderSendOperationType` | ক্রয়/বিক্রয়, মার্কেট বা পেন্ডিং (enum দেখুন)। |
| `volume` | `float` | লট। |
| `price` | float, ঐচ্ছিক | এন্ট্রি দাম — **পেন্ডিং অর্ডারের জন্য আবশ্যক**; মার্কেট অর্ডারে বাদ দেওয়া যায়। |
| `slippage` | int, ঐচ্ছিক | পয়েন্টে সর্বোচ্চ স্লিপেজ (মার্কেট অর্ডার)। |
| `stoploss` | float, ঐচ্ছিক | স্টপ-লস দাম (না থাকলে 0 / বাদ দিন)। |
| `takeprofit` | float, ঐচ্ছিক | টেক-প্রফিট দাম (না থাকলে 0 / বাদ দিন)। |
| `comment` | str, ঐচ্ছিক | অর্ডারের comment। |
| `magic_number` | int, ঐচ্ছিক | অর্ডার চিহ্নিত করার Expert/magic id। |
| `expiration` | datetime, ঐচ্ছিক | পেন্ডিং অর্ডারের মেয়াদ। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | সেট করলে রিকোয়েস্ট বাতিল হয়। |

---

## ⬆️ আউটপুট — `OrderSendData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `ticket` | `int` | নতুন অর্ডারের ticket |
| `volume` | `float` | ফিল/রাখা ভলিউম |
| `price` | `float` | ফিল দাম (মার্কেট) বা পেন্ডিং দাম |
| `open_time` / `open_time_utc` | `datetime` | খোলা/রাখার সময় (সার্ভার / UTC) |

> ব্যর্থ হলে কল `ApiExceptionMT4` তোলে — `e.error.mql_error_int_code` / `e.error.mql_error_description` দেখুন ([রিটার্ন কোড রেফারেন্স](../../All_Guides/RETURN_CODES_REFERENCE.md))।

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `OrderSendOperationType` — ইনপুট `operation_type`

| ধ্রুবক | মান | অর্থ |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | মার্কেট ক্রয় |
| `OC_OP_SELL` | 1 | মার্কেট বিক্রয় |
| `OC_OP_BUYLIMIT` | 2 | Buy limit (পেন্ডিং, দামের নিচে) |
| `OC_OP_SELLLIMIT` | 3 | Sell limit (পেন্ডিং, দামের উপরে) |
| `OC_OP_BUYSTOP` | 4 | Buy stop (পেন্ডিং, দামের উপরে) |
| `OC_OP_SELLSTOP` | 5 | Sell stop (পেন্ডিং, দামের নিচে) |

> `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY` দিয়ে অ্যাক্সেস করুন।

---

## 🧩 নোট ও টিপস

* **মার্কেট বনাম পেন্ডিং।** `OC_OP_BUY`/`OC_OP_SELL` সঙ্গে সঙ্গে ফিল হয় (`price` ঐচ্ছিক); `*LIMIT`/`*STOP` ভ্যারিয়েন্ট পেন্ডিং এবং **`price` আবশ্যক**।
* **পরম SL/TP দাম।** `stoploss`/`takeprofit` দাম, পিপ দূরত্ব নয়। symbol-এর `TradeStopsLevel` মানুন ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)), নাহলে `ERR_INVALID_STOPS` (130) পাবেন।
* **আগে নরমালাইজ করুন।** `volume` কে `VolumeStep`-এ এবং দামকে `Digits`-এ রাউন্ড করুন; MT4Sugar এটি স্বয়ংক্রিয়ভাবে করে।
* **`magic_number` দিয়ে চিহ্নিত করুন।** পরে [opened_orders](../2. Orders_History/opened_orders.md)-এ "আমার" অর্ডার চেনার উপায় এটি।
* **সফল হলে ticket ফেরত দেয়** — কোনো সংখ্যাসূচক `returned_code` নেই (সেটি MT5); ত্রুটি exception হিসেবে আসে।

---

## 🔗 ব্যবহারের উদাহরণ

> ⚠️ এগুলো **সংযুক্ত (ডেমো) অ্যাকাউন্টে আসল অর্ডার** রাখে। 0.01 লট ব্যবহার করুন এবং পরিষ্কার করুন।

### 1) মার্কেট BUY খোলা

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"খোলা হয়েছে #{res.ticket} {res.volume} লট @ {res.price:.5f}")
    return res.ticket
```

### 2) SL/TP, comment ও magicসহ মার্কেট SELL

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # শর্টের জন্য ২০ পিপ উপরে
    tp = round(q.bid - 0.0030, 5)   # ৩০ পিপ নিচে
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="ডেমো সেল", magic_number=777,
    )
    print(f"খোলা হয়েছে #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) বাজারের নিচে BUY LIMIT রাখা

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # বর্তমান ask-এর ৩০ পিপ নিচে
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"BUY LIMIT রাখা হয়েছে #{res.ticket} @ {price}")
    return res.ticket
```

### 4) ত্রুটি হ্যান্ডলিংসহ নির্ভরযোগ্য পাঠানো

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("পর্যাপ্ত অর্থ নেই")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP দামের খুব কাছে")
        else:
            print(f"প্রত্যাখ্যাত: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ সাধারণ ভুল

* **পেন্ডিং অর্ডারে `price` লাগে।** `*LIMIT`/`*STOP` অর্ডারে এটি বাদ দিলে ব্যর্থ হয়।
* **SL/TP হলো দাম।** এবং `TradeStopsLevel` মানতে হয় — খুব কাছের স্টপ `ERR_INVALID_STOPS` (130) তোলে।
* **নরমালাইজ না করা ভলিউম/দাম।** ব্রোকারের স্টেপ/ডিজিটের বাইরের মান প্রত্যাখ্যাত হয় (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129)।
* **প্রত্যাখ্যান exception হিসেবে আসে**, রিটার্ন কোড নয় — ট্রেডিং কল সবসময় `try/except ApiExceptionMT4`-এ মুড়ুন।
* **ডেমো পরিষ্কার করুন।** যা খোলেন তা [order_close_delete](order_close_delete.md) দিয়ে বন্ধ করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (ডেমো)।** 0.01 মার্কেট BUY একটি ধনাত্মক `ticket` ফেরত দেয়; ticketটি [opened_orders](../2. Orders_History/opened_orders.md)-এ দেখা যায়।
* **রাউন্ড-ট্রিপ।** খুলুন, তারপর ticketটি [order_close_delete](order_close_delete.md) করুন; এটি `opened_orders` থেকে চলে যায়।
* **ব্যর্থতার পথ।** অতিরিক্ত বড় ভলিউম পাঠান এবং যুক্তিসঙ্গত `mql_error_int_code`সহ `ApiExceptionMT4` নিশ্চিত করুন।

---

## 📚 আরও দেখুন

* [অর্ডার পরিবর্তন](order_modify.md)
* [অর্ডার বন্ধ / মুছে ফেলা](order_close_delete.md)
* [বিপরীত অর্ডার দিয়ে বন্ধ](order_close_by.md)
* [খোলা অর্ডার](../2. Orders_History/opened_orders.md)

* **ফিরে যান:** [ট্রেডিং অপারেশন — ওভারভিউ](Trading_Operations.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
