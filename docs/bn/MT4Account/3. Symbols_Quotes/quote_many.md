# একাধিক কোট

> এক রাউন্ড-ট্রিপে কয়েকটি symbol-এর সর্বশেষ কোট।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.quote_many(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.MarketInfo`
* **RPC:** `QuoteMany(QuoteManyRequest) -> QuoteManyReply`
* **Payload:** `QuoteManyData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** ব্যাচ দাম পড়া — এক কলে অনুরোধ করা প্রতিটি symbol-এর জন্য একটি `QuoteData` ফেরত আসে।
* **কেন দরকার।** Nটি আলাদা [quote](quote.md) কলের বদলে একটি বাস্কেটের জন্য এক রাউন্ড-ট্রিপ।
* **কখন ব্যবহার করবেন।** ড্যাশবোর্ড, মাল্টি-symbol স্ট্র্যাটেজি, কোরিলেশন/স্প্রেড স্ক্যান।

---

## 🎯 উদ্দেশ্য

* একসাথে symbol তালিকার কোট
* লুপে [quote](quote.md) চালানোর চেয়ে কম রাউন্ড-ট্রিপ
* একক কোটের মতোই প্রতি-symbol ফিল্ড

---

## মেথড সিগনেচার

```python
async def quote_many(
    self,
    symbols: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message QuoteManyRequest {
  repeated string symbols = 1;
}
```

**Payload মেসেজ:**

```protobuf
message QuoteManyData {
  repeated QuoteData quotes = 1;   // প্রতি symbol-এ একটি QuoteData
}

message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;
  double low = 6;
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbols` | `list[str]` | Symbol নাম, যেমন `["EURUSD", "GBPUSD"]`। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `QuoteManyData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `quotes` | `list[QuoteData]` | অনুরোধ করা প্রতি symbol-এ একটি কোট |

প্রতিটি `QuoteData`-এ `symbol`, `bid`, `ask`, `high`, `low`, `date_time` / `date_time_utc` থাকে — ফিল্ডের বিবরণের জন্য [quote](quote.md) দেখুন।

---

## 🧩 নোট ও টিপস

* **লুপের চেয়ে এটি পছন্দ করুন।** কয়েকটি symbol-এর জন্য একটি `quote_many` Nটি `quote` কলের চেয়ে ভালো — কম রাউন্ড-ট্রিপ এবং সামঞ্জস্যপূর্ণ স্ন্যাপশট।
* **`symbol` দিয়ে মিলান, অবস্থান দিয়ে নয়।** রেসপন্সের ক্রম আপনার রিকোয়েস্টের ক্রমের সাথে মিলবে ধরে না নিয়ে `q.symbol` দিয়ে ফলাফল ইনডেক্স করুন।
* **একক কোটের মতোই আকৃতি** — স্প্রেড হলো `ask − bid`, সময়গুলো protobuf Timestamp।
* **বড় বাস্কেট।** অনেক symbol অনুরোধ করা ঠিক আছে, তবে তালিকা শুধু যা সত্যিই ব্যবহার করেন তাতে রাখুন।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) একটি বাস্কেট dict-এ কোট করুন

symbol দিয়ে ইনডেক্স করুন যাতে লুকআপ ক্রম-নিরপেক্ষ হয়।

```python
async def quote_basket(account, symbols: list[str]) -> dict[str, tuple[float, float]]:
    data = await account.quote_many(symbols)
    by_symbol = {q.symbol: (q.bid, q.ask) for q in data.quotes}
    for sym in symbols:
        bid, ask = by_symbol.get(sym, (None, None))
        print(f"{sym:<8} bid={bid} ask={ask}")
    return by_symbol
```

### ২) স্প্রেড অনুযায়ী symbol র‍্যাঙ্ক করুন

এখন কোন ইনস্ট্রুমেন্টে এন্ট্রি সবচেয়ে সস্তা/দামি তা খুঁজুন।

```python
async def spreads(account, symbols: list[str]):
    data = await account.quote_many(symbols)
    rows = sorted(((q.symbol, q.ask - q.bid) for q in data.quotes), key=lambda x: x[1])
    for sym, sp in rows:
        print(f"{sym:<8} স্প্রেড={sp:.5f}")
    return rows
```

### ৩) ওয়াচলিস্ট স্ন্যাপশট রিফ্রেশ করুন

ড্যাশবোর্ড টিকের জন্য পুরো ওয়াচলিস্ট একসাথে টানুন।

```python
WATCH = ["EURUSD", "GBPUSD", "USDJPY", "XAUUSD"]

async def watchlist(account):
    data = await account.quote_many(WATCH)
    for q in data.quotes:
        mid = (q.bid + q.ask) / 2
        print(f"{q.symbol:<8} {mid:.5f}  (bid {q.bid:.5f} / ask {q.ask:.5f})")
```

---

## ⚠️ সাধারণ ভুল

* **ক্রম ধরে নেবেন না।** `q.symbol` দিয়ে ফলাফল ম্যাপ করুন; রেসপন্স তালিকা রিকোয়েস্টের ক্রম প্রতিফলিত নাও করতে পারে, এবং অজানা symbol বাদ পড়তে পারে।
* **স্ন্যাপশট, স্ট্রিম নয়।** ধারাবাহিক আপডেটের জন্য symbol তালিকাসহ [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ব্যবহার করুন।
* **স্প্রেড symbolভেদে আলাদা।** ভিন্ন পিপ সাইজের ইনস্ট্রুমেন্ট জুড়ে র‍্যাঙ্ক করার সময় পিপে তুলনা করুন ([symbol_params_many](symbol_params_many.md) দিয়ে)।

---

## 🧪 পরীক্ষার পরামর্শ

* **কভারেজ।** ৩টি বৈধ symbol অনুরোধ করলে সর্বোচ্চ ৩টি কোট ফেরত আসে; প্রতিটি `symbol` অনুরোধ করাগুলোর একটি।
* **ক্রম-নিরপেক্ষতা।** dict তৈরি করুন এবং রেসপন্সের ক্রম যাই হোক নাম দিয়ে লুকআপ সফল হয় কিনা যাচাই করুন।
* **একক কোটের সাথে মিল।** একই মুহূর্তে নেওয়া আলাদা [quote](quote.md) কলের সাথে একটি symbol-এর `quote_many` এন্ট্রি মেলে (টিক নয়েজের মধ্যে)।

---

## 📚 আরও দেখুন

* [কোট](quote.md)
* [কোট ইতিহাস (OHLC)](quote_history.md)
* [Symbol টিক (স্ট্রিম)](../5. Streaming_Methods/on_symbol_tick.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
