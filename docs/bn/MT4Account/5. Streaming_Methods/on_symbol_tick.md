# Symbol Tick Stream — লাইভ আপডেট

> এক বা একাধিক symbol-এর tick (bid/ask) আপডেটের একটি লাইভ async stream।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.on_symbol_tick(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি async generator যা সাবস্ক্রাইব করা symbol-এর দাম বদলালেই একটি tick দেয়।
* **কেন দরকার।** [quote](../3. Symbols_Quotes/quote.md) পোল করার বদলে রিয়েল-টাইমে দামে সাড়া দিতে।
* **কখন ব্যবহার করবেন।** লাইভ স্ট্র্যাটেজি, ড্যাশবোর্ড, spread/দাম মনিটর। সবসময় `cancellation_event` দিয়ে চালান।

---

## 🎯 উদ্দেশ্য

* প্রতি symbol-এ লাইভ bid/ask
* একটি stream-এ একাধিক symbol-এ সাবস্ক্রাইব
* cancellation event দিয়ে পরিষ্কারভাবে থামা

---

## মেথড সিগনেচার

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload মেসেজ:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbols` | `list[str]` | যেসব symbol-এ সাবস্ক্রাইব করবেন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | stream থামাতে সেট করুন। |

---

## ⬆️ আউটপুট — `OnSymbolTickData`-এর async generator

প্রতিটি আইটেমে থাকে `symbol_tick` (`OnSymbolMqlTickInfo`):

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` / `ask` | `float` | বর্তমান bid / ask |
| `last` | `float` | শেষ দাম (যদি দেওয়া থাকে) |
| `volume` | `int` | Tick ভলিউম |
| `time` / `time_utc` | `datetime` | Tick সময় (সার্ভার / UTC) |

---

## 🧩 নোট ও টিপস

* **`async for` দিয়ে গ্রহণ করুন।** প্রতিটি পুনরাবৃত্তি সাবস্ক্রাইব করা কোনো একটি symbol-এর একটি tick — আলাদা করতে `tick.symbol` দেখুন।
* **সবসময় একটি `cancellation_event` দিন** এবং পরিষ্কারভাবে থামাতে `.set()` করুন, নইলে stream (এবং এর পুনঃসংযোগ লুপ) চলতেই থাকে — দেখুন [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।
* **স্বয়ংক্রিয় পুনঃসংযোগ।** ক্ষণস্থায়ী gRPC বিচ্ছিন্নতা ভিতরে পুনরায় চেষ্টা হয়; পুনঃসংযোগের পরও আপনার `async for` দিতে থাকে।
* **বন্ধ মার্কেটে tick নেই।** সপ্তাহান্ত/ছুটির দিনে stream খোলা থাকে কিন্তু কিছু দেয় না — চিরকাল ব্লক না হতে timeout ব্যবহার করুন।
* **একবারের দামের জন্য** [quote](../3. Symbols_Quotes/quote.md) ব্যবহার করুন; একসঙ্গে কয়েকটির জন্য [quote_many](../3. Symbols_Quotes/quote_many.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) Nটি tick stream করে থামুন

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### ২) প্রতি symbol-এর সর্বশেষ দাম রাখুন

একটি লাইভ স্ন্যাপশট dict রাখুন যা অন্য জায়গা থেকে পড়া যায়।

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # কলার থামার সংকেত না দেওয়া পর্যন্ত চালান
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### ৩) দামের স্তরে সতর্কতা

লক্ষ্যে পৌঁছানোমাত্র stream থামান।

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} লক্ষ্য {target} পৌঁছেছে (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ সাধারণ সমস্যা

* **বাতিল না করলে লিক হয়।** আপনি যে `cancellation_event` সেট করেন তা ছাড়া stream ও এর পুনঃসংযোগ লুপ চিরকাল চলে।
* **শান্ত মার্কেটে ব্লক হওয়া।** বন্ধ সেশনে tick আসে না — গ্রহণকে `asyncio.wait_for`/`asyncio.timeout` দিয়ে মুড়ে নিন।
* **প্রতি-tick কাজ দ্রুত হতে হবে।** লুপের ভিতরে ভারী প্রসেসিং stream জমিয়ে দেয় — queue/task-এ সরিয়ে দিন।
* **symbol আলাদা করুন।** একাধিক symbol থাকলে সবসময় `tick.symbol` অনুযায়ী শাখা নিন।

---

## 🧪 পরীক্ষার পরামর্শ

* **মার্কেট খোলা।** তরল symbol-এ সাবস্ক্রাইব করলে এক সেকেন্ডের মধ্যে tick আসে; `ask >= bid`।
* **পরিষ্কারভাবে থামা।** `cancellation_event.set()`-এর পর `async for` দ্রুত বের হয় এবং task লিক হয় না।
* **Timeout পথ।** বন্ধ মার্কেটে `wait_for(..., timeout=5)` ঝুলে না থেকে ফেরত দেয় বা exception তোলে।

---

## 📚 আরও দেখুন

* [কোট](../3. Symbols_Quotes/quote.md)
* [ট্রেড ইভেন্ট Stream](on_trade.md)
* [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ফিরে যান:** [Streaming মেথড — ওভারভিউ](Streaming_Methods.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
