# সার্ভার টাইমজোন

> ট্রেড সার্ভারের টাইমজোন / UTC অফসেট — টাইমস্ট্যাম্প ও সেশন ব্রোকার সময়ের সাথে মিলিয়ে নিন।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.server_timezone(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.ServerTimezone`
* **RPC:** `ServerTimezone(ServerTimezoneRequest) -> ServerTimezoneReply`
* **Payload:** `ServerTimezoneData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** ব্রোকার সার্ভারের UTC অফসেট (এবং তার একটি লেবেল/উৎস)।
* **কেন দরকার।** সার্ভার টাইমস্ট্যাম্প ব্রোকার সময়ে থাকে; এটি UTC-তে/থেকে রূপান্তর করতে এবং ট্রেডিং সেশন বুঝতে সাহায্য করে।
* **কখন ব্যবহার করবেন।** সময় দেখানোর সময়, সেশন ঘিরে সময়সূচি করার সময়, অথবা সার্ভার সময় UTC-এর সাথে তুলনার সময়।

---

## 🎯 উদ্দেশ্য

* সার্ভার UTC অফসেট (সেকেন্ড)
* সার্ভার/টাইমজোন লেবেল
* অফসেটের উৎস ও যাচাই তথ্য

---

## মেথড সিগনেচার

```python
async def server_timezone(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message ServerTimezoneRequest {
}
```

**Payload মেসেজ:**

```protobuf
message ServerTimezoneData {
  string server = 1;                  // সার্ভার / টাইমজোন লেবেল
  int32 utc_offset_seconds = 2;       // UTC থেকে অফসেট, সেকেন্ডে
  SERVER_TIMEZONE_SOURCE source = 3;  // enum: অফসেট কীভাবে নির্ধারিত হয়েছে
  Timestamp validated_utc = 4;        // অফসেট শেষবার কখন যাচাই হয়েছে (UTC)
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `ServerTimezoneData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `server` | `str` | সার্ভার / টাইমজোন লেবেল |
| `utc_offset_seconds` | `int` | UTC থেকে অফসেট, সেকেন্ডে (যেমন 3600 = UTC+1) |
| `source` | `SERVER_TIMEZONE_SOURCE` (`int`) | অফসেট কীভাবে নির্ধারিত হয়েছে (enum, নিচে দেখুন) |
| `validated_utc` | `datetime` | অফসেট শেষবার কখন যাচাই হয়েছে (protobuf Timestamp — `.ToDatetime()` ব্যবহার করুন) |

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `SERVER_TIMEZONE_SOURCE` — ফিল্ড `source`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `SERVER_TIMEZONE_SOURCE_UNKNOWN` | 0 | উৎস অজানা |
| `SERVER_TIMEZONE_SOURCE_LIVE` | 1 | সার্ভার থেকে লাইভ পড়া অফসেট |
| `SERVER_TIMEZONE_SOURCE_LAST_VALIDATED` | 2 | শেষ যাচাইকৃত অফসেট (ক্যাশ করা) |

> অ্যাক্সেস করুন `server_timezone_pb2.SERVER_TIMEZONE_SOURCE.SERVER_TIMEZONE_SOURCE_LIVE` দিয়ে।

---

## 🧩 নোট ও টিপস

* **অফসেট সেকেন্ডে।** ঘণ্টার জন্য ৩৬০০ দিয়ে ভাগ করুন (যেমন `3600 → UTC+1`, `10800 → UTC+3`)।
* **সার্ভার সময় বনাম UTC।** `account_summary` `server_time` ও `server_time_utc` দুটোই ফেরত দেয়; এই কল যেকোনো সার্ভার টাইমস্ট্যাম্প নিজে রূপান্তর করার অফসেট দেয়।
* **DST।** অনেক FX সার্ভার ডেলাইট সেভিংয়ের সাথে সরে — অফসেট হার্ড-কোড না করে সেশন শুরুতে এটি পড়ুন।
* **এক সেশনে খুব কম বদলায়** — একবার এনে ক্যাশ করুন; প্রতিদিন বা পুনঃসংযোগে রিফ্রেশ করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) সার্ভার অফসেট প্রিন্ট করুন

```python
async def show_timezone(account):
    tz = await account.server_timezone()
    hours = tz.utc_offset_seconds / 3600
    print(f"{tz.server}: UTC{hours:+.0f} ({tz.utc_offset_seconds}s)  source={tz.source}")
    return tz
```

### ২) সার্ভার সময় ↔ UTC রূপান্তর

একটি সার্ভার টাইমস্ট্যাম্পকে UTC-তে (এবং উল্টো) নিতে অফসেট ব্যবহার করুন।

```python
from datetime import timedelta

async def server_to_utc(account, server_dt):
    tz = await account.server_timezone()
    return server_dt - timedelta(seconds=tz.utc_offset_seconds)

async def utc_to_server(account, utc_dt):
    tz = await account.server_timezone()
    return utc_dt + timedelta(seconds=tz.utc_offset_seconds)
```

### ৩) এখন কি সপ্তাহান্ত (সার্ভার সময়)?

সার্ভার-লোকাল সময় ব্যবহার করে ব্রোকারের সপ্তাহ অনুযায়ী ট্রেডিং চালু বা বন্ধ করুন।

```python
from datetime import datetime, timedelta, timezone

async def is_weekend_server(account) -> bool:
    tz = await account.server_timezone()
    server_now = datetime.now(timezone.utc) + timedelta(seconds=tz.utc_offset_seconds)
    return server_now.weekday() >= 5   # সার্ভার সময়ে শনি/রবি
```

---

## ⚠️ সাধারণ ভুল

* **সেকেন্ড, ঘণ্টা নয়।** `utc_offset_seconds` সেকেন্ডে — ফরম্যাট করার আগে রূপান্তর করুন।
* **DST ড্রিফট।** দিন পেরিয়ে অফসেট ক্যাশ করবেন না; ব্রোকাররা ডেলাইট সেভিংয়ের সাথে সরে।
* **সেশন হিসাব।** ট্রেডিং সেশন ও রোলওভার সার্ভার সময়ে সংজ্ঞায়িত — UTC সময়সূচির সাথে তুলনার আগে রূপান্তর করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ।** `utc_offset_seconds` একটি যুক্তিসঙ্গত মান (সাধারণত ১৮০০-এর গুণিতক) এবং `server` খালি নয়।
* **সামঞ্জস্য।** `account_summary().server_time` থেকে `server_time_utc` বিয়োগ করলে মোটামুটি `utc_offset_seconds`-এর সমান হয়।
* **রূপান্তর রাউন্ড-ট্রিপ।** `utc_to_server(server_to_utc(dt))` মূল datetime ফেরত দেয়।

---

## 📚 আরও দেখুন

* [অ্যাকাউন্ট সারাংশ](../1. Account_Information/account_summary.md)
* [কোট ইতিহাস (OHLC)](quote_history.md)
* [সিম্বল](symbols.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
