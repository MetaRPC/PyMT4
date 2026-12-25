# কোট ইতিহাস (OHLC)

> একটি সময়সীমায় কোনো symbol ও টাইমফ্রেমের OHLC বার ইতিহাস — চার্ট, ইন্ডিকেটর ও ব্যাকটেস্টের জন্য ক্যান্ডেল।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.quote_history(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteHistory(QuoteHistoryRequest) -> QuoteHistoryReply`
* **Payload:** `QuoteHistoryData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** `from_time` ও `to_time`-এর মধ্যে বেছে নেওয়া টাইমফ্রেমে একটি symbol-এর OHLC বারের তালিকা।
* **কেন দরকার।** চার্টিং, ইন্ডিকেটর (SMA/ATR/…), এবং ব্যাকটেস্ট।
* **কখন ব্যবহার করবেন।** যেকোনো বিশ্লেষণ যার একটি লাইভ দামের বদলে ক্যান্ডেল লাগে।

---

## 🎯 উদ্দেশ্য

* একটি টাইমফ্রেমের OHLC বার (M1 … MN1)
* শুরু/শেষ সময়সীমায় সীমাবদ্ধ
* প্রতি বারে টিক ভলিউম ও স্প্রেড
* ইন্ডিকেটর, চার্ট ও ব্যাকটেস্টে ফিড

---

## মেথড সিগনেচার

```python
async def quote_history(
    self,
    symbol: str,
    timeframe: ENUM_QUOTE_HISTORY_TIMEFRAME,
    from_time: datetime,
    to_time: datetime,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message QuoteHistoryRequest {
  string symbol = 1;
  ENUM_QUOTE_HISTORY_TIMEFRAME timeframe = 2;
  Timestamp fromTime = 3;      // camelCase খেয়াল রাখুন
  Timestamp toTime = 4;
  Timestamp fromTimeUtc = 5;
  Timestamp toTimeUtc = 6;
}
```

**Payload মেসেজ:**

```protobuf
message QuoteHistoryData {
  repeated HistoryQuote historical_quotes = 1;
}

message HistoryQuote {
  string symbol = 1;
  int32 index = 2;
  Timestamp time = 3;
  double open = 4;
  double close = 5;
  double high = 6;
  double low = 7;
  int64 real_volume = 8;
  int64 tick_volume = 9;
  int32 spread = 10;
  Timestamp time_utc = 11;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbol` | `str` | Symbol নাম। |
| `timeframe` | `ENUM_QUOTE_HISTORY_TIMEFRAME` | বার টাইমফ্রেম (`QH_PERIOD_*`)। |
| `from_time` | datetime | রেঞ্জের শুরু (UTC)। |
| `to_time` | datetime | রেঞ্জের শেষ (UTC)। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `QuoteHistoryData`

`historical_quotes` — `HistoryQuote` বারের একটি তালিকা:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | বার খোলার সময় (সার্ভার / UTC) |
| `open` / `high` / `low` / `close` | `float` | OHLC দাম |
| `tick_volume` | `int` | বারে টিকের সংখ্যা |
| `real_volume` | `int` | আসল ভলিউম (ব্রোকার না দিলে 0) |
| `spread` | `int` | বারে স্প্রেড, পয়েন্টে |
| `symbol` | `str` | Symbol |
| `index` | `int` | সিরিজে বারের ইনডেক্স |

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `ENUM_QUOTE_HISTORY_TIMEFRAME` — ইনপুট `timeframe`

| কনস্ট্যান্ট | অর্থ |
|----------|---------|
| `QH_PERIOD_M1` | ১ মিনিট |
| `QH_PERIOD_M5` | ৫ মিনিট |
| `QH_PERIOD_M15` | ১৫ মিনিট |
| `QH_PERIOD_M30` | ৩০ মিনিট |
| `QH_PERIOD_H1` | ১ ঘণ্টা |
| `QH_PERIOD_H4` | ৪ ঘণ্টা |
| `QH_PERIOD_D1` | ১ দিন |
| `QH_PERIOD_W1` | ১ সপ্তাহ |
| `QH_PERIOD_MN1` | ১ মাস |

> অ্যাক্সেস করুন `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1` দিয়ে। (খেয়াল রাখুন: মেথড যে
> `market_info` enum চায় সেটি এটি — স্বতন্ত্র `quote_history` মডিউলের একই রকম নামের `QHB_PERIOD_*` নয়।)

---

## 🧩 নোট ও টিপস

* **সঠিক enum ব্যবহার করুন।** মেথড `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME` (`QH_PERIOD_*`) চায়। অন্য মডিউলের মান পাস করলে মিলবে না।
* **`from_time` / `to_time` আবশ্যক** এবং এগুলো datetime (UTC) — রেঞ্জ ফেরত আসা বারের সংখ্যা সীমাবদ্ধ করে।
* **`tick_volume` বনাম `real_volume`।** FX-এ বেশিরভাগ ব্রোকার টিক ভলিউম রিপোর্ট করে; `real_volume` প্রায়ই 0।
* **বারগুলো সময় অনুযায়ী সাজানো** `time` দিয়ে; `index` হলো সিরিজে তাদের অবস্থান।
* **একটি লাইভ দামের জন্য** [quote](quote.md) ব্যবহার করুন; লাইভ স্ট্রিমের জন্য [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ব্যবহার করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) শেষ Nটি ঘণ্টার বার আনুন

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def recent_bars(account, symbol: str = "EURUSD", hours: int = 48):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=hours), end,
    )
    bars = data.historical_quotes
    print(f"{len(bars)}টি H1 বার")
    for b in bars[-3:]:
        print(f"  {b.time.ToDatetime():%m-%d %H:%M}  O={b.open:.5f} H={b.high:.5f} "
              f"L={b.low:.5f} C={b.close:.5f} vol={b.tick_volume}")
    return bars
```

### ২) ক্লোজের সরল মুভিং অ্যাভারেজ

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def sma(account, symbol: str, period: int = 20):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_H1,
        end - timedelta(hours=period * 2), end,
    )
    closes = [b.close for b in data.historical_quotes][-period:]
    if len(closes) < period:
        return None
    value = sum(closes) / period
    print(f"SMA({period}) {symbol} = {value:.5f}")
    return value
```

### ৩) গড় দৈনিক রেঞ্জ (শেষ ১৪ দিন)

দৈনিক বার থেকে দ্রুত ATR-ধরনের ভোলাটিলিটি পড়া।

```python
from datetime import datetime, timedelta, timezone
import MetaRpcMT4.mt4_term_api_market_info_pb2 as mi

async def avg_daily_range(account, symbol: str = "EURUSD", days: int = 14):
    end = datetime.now(timezone.utc)
    data = await account.quote_history(
        symbol, mi.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_D1,
        end - timedelta(days=days * 2), end,
    )
    ranges = [b.high - b.low for b in data.historical_quotes][-days:]
    adr = sum(ranges) / len(ranges) if ranges else 0.0
    print(f"ADR({days}) {symbol} = {adr:.5f}")
    return adr
```

---

## ⚠️ সাধারণ ভুল

* **ভুল টাইমফ্রেম enum।** `market_info_pb2.ENUM_QUOTE_HISTORY_TIMEFRAME.QH_PERIOD_*` ব্যবহার করুন — অন্য মডিউলের `QHB_PERIOD_*` নয়।
* **রেঞ্জ খুব চওড়া।** দীর্ঘ রেঞ্জে টাইট টাইমফ্রেম অনেক বার ফেরত দেয় — যে উইন্ডো দরকার তাতে সীমাবদ্ধ করুন।
* **আংশিক শেষ বার।** সবচেয়ে সাম্প্রতিক বার এখনও তৈরি হতে পারে; এটিকে অস্থায়ী ধরুন।
* **খালি ফলাফল।** সপ্তাহান্ত/ছুটি বা সেশনের বাইরের রেঞ্জে কম বা কোনো বার নাও আসতে পারে — ইনডেক্স করার আগে গার্ড রাখুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ।** শেষ ৪৮ ঘণ্টায় H1 যুক্তিসঙ্গত বার সংখ্যা ফেরত দেয়, যেখানে `high >= low` এবং `low <= close <= high`।
* **ক্রম।** বারগুলো `time`-এ আরোহী; শেষ বারের সময় এখনকার কাছাকাছি।
* **টাইমফ্রেম স্কেলিং।** ১৪ দিনে D1 প্রায় ১০–১৪টি বার ফেরত দেয় (ট্রেডিং দিন), H1-এর চেয়ে অনেক কম।

---

## 📚 আরও দেখুন

* [কোট](quote.md)
* [একাধিক কোট](quote_many.md)
* [Symbol টিক (স্ট্রিম)](../5. Streaming_Methods/on_symbol_tick.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
