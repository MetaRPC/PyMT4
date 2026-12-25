# সংযোগ অবস্থা Stream

> টার্মিনালের সংযোগ-অবস্থা পরিবর্তনের একটি লাইভ async stream।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.on_connect_state(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **Payload:** `ConnectStateData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি async generator যা টার্মিনালের সংযোগ অবস্থা দেয় — সংযুক্ত/সক্রিয় ফ্ল্যাগ, সার্ভার ও অ্যাকাউন্ট, টাইমস্ট্যাম্পসহ।
* **কেন দরকার।** সংযোগ অবস্থা পর্যবেক্ষণ ও স্বয়ংক্রিয় পুনরুদ্ধারের জন্য সংযোগ পরিবর্তনে (বিচ্ছিন্নতা, পুনরুদ্ধার) সাড়া দিতে।
* **কখন ব্যবহার করবেন।** দীর্ঘ সময় চলা bot তদারকি করতে। `cancellation_event` দিয়ে চালান।

---

## 🎯 উদ্দেশ্য

* টার্মিনাল সেশনের সংযুক্ত / সক্রিয় ফ্ল্যাগ
* সার্ভার ও অ্যাকাউন্ট প্রসঙ্গ
* ইভেন্ট টাইমস্ট্যাম্প এবং যেকোনো ত্রুটি বার্তা

---

## মেথড সিগনেচার

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // বর্তমান সেশনের জন্য বাদ দিন
}
```

**Payload মেসেজ:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // যেমন "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `terminal_ids` | list[str], ঐচ্ছিক | নির্দিষ্ট টার্মিনাল id-তে সীমাবদ্ধ করুন; বর্তমান সেশনের জন্য বাদ দিন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | stream থামাতে সেট করুন। |

---

## ⬆️ আউটপুট — `ConnectStateData`-এর async generator

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `state` | `str` | অবস্থার লেবেল (যেমন `"Connected"`) |
| `is_connected` | `bool` | সেশন সার্ভারে সংযুক্ত |
| `is_alive` | `bool` | টার্মিনাল সক্রিয় |
| `api_is_alive` | `bool` | API স্তর সক্রিয় |
| `server` | `str` | সার্ভারের নাম |
| `account` | `int` | অ্যাকাউন্ট লগইন |
| `error_message` | `str` | ত্রুটির লেখা, থাকলে |
| `timestamp` | `datetime` | ইভেন্টের সময় |
| `id` | `str` | টার্মিনাল/সেশন id |

---

## 🧩 নোট ও টিপস

* **`state` একটি স্ট্রিং**, enum নয় — `"Connected"`-এর মতো লেবেলের সঙ্গে তুলনা করুন, অথবা `is_connected` / `is_alive` বুলিয়ানের ওপর নির্ভর করুন।
* **তিনটি সক্রিয়তা ফ্ল্যাগ।** `is_connected` (ব্রোকারে), `is_alive` (টার্মিনাল), `api_is_alive` (গেটওয়ে) — স্বাভাবিক সেশনে তিনটিই true।
* **কোনো ফ্ল্যাগ false হলে `error_message` দেখুন** — এতে কারণ থাকে।
* **মার্কেটের সময় নির্বিশেষে কাজ করে** — এটি সেশনের অবস্থা জানায়, দাম নয়।
* **সবসময় একটি `cancellation_event` দিন** এবং থামাতে `.set()` করুন — দেখুন [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) সংযোগ অবস্থা দেখুন

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} সংযুক্ত={ev.is_connected} সক্রিয়={ev.is_alive} "
                  f"সার্ভার={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### ২) সংযুক্ত না হওয়া পর্যন্ত অপেক্ষা করুন

সেশন স্বাভাবিক অবস্থা জানানো পর্যন্ত ব্লক করুন (timeoutসহ)।

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### ৩) সংযোগ বিচ্ছিন্ন হলে সতর্ক করুন

সংযোগ নামার মুহূর্তেই একটি callback চালান।

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ সাধারণ সমস্যা

* **`state` মুক্ত-রূপের লেখা।** সম্ভব হলে স্ট্রিং মেলানোর চেয়ে বুলিয়ান ফ্ল্যাগ ব্যবহার করুন।
* **বাতিল না করলে লিক হয়।** আপনার `.set()` করা একটি `cancellation_event` দিয়ে থামান।
* **ইভেন্ট কম আসে।** অবস্থা পরিবর্তন/heartbeat-এ জানানো হয় — স্থির stream আশা করবেন না; অপেক্ষার সময় timeout ব্যবহার করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক সেশন।** সংযোগের কিছুক্ষণ পর একটি ইভেন্টে `state == "Connected"` থাকে এবং তিনটি সক্রিয়তা ফ্ল্যাগই true।
* **`wait_connected`।** লাইভ ডেমো সেশনে timeout-এর মধ্যে True ফেরত দেয়।
* **পরিষ্কারভাবে থামা।** `cancellation_event.set()` task লিক না করে লুপ শেষ করে।

---

## 📚 আরও দেখুন

* [ট্রেড ইভেন্ট Stream](on_trade.md)
* [খোলা-অর্ডার লাভ Stream](on_opened_orders_profit.md)
* [gRPC Stream ব্যবস্থাপনা](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **ফিরে যান:** [Streaming মেথড — ওভারভিউ](Streaming_Methods.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
