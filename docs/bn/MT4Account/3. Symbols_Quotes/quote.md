# কোট

> একটি symbol-এর সর্বশেষ কোট — bid, ask, দিনের উচ্চ/নিম্ন এবং টাইমস্ট্যাম্প।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.quote(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.MarketInfo`
* **RPC:** `Quote(QuoteRequest) -> QuoteReply`
* **Payload:** `QuoteData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি symbol-এর একবারের দাম পড়া: বর্তমান `bid`/`ask`, সেশনের `high`/`low`, এবং কোটের সময়।
* **কেন দরকার।** অর্ডার রাখা বা পরিচালনার আগে বাজার পড়তে।
* **কখন ব্যবহার করবেন।** একবার পড়ার জন্য। ধারাবাহিক ফিডের জন্য [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ব্যবহার করুন।

---

## 🎯 উদ্দেশ্য

* একটি symbol-এর বর্তমান bid / ask
* সেশনের উচ্চ / নিম্ন
* কোট টাইমস্ট্যাম্প (সার্ভার / UTC)
* স্প্রেড হিসাব ও ট্রেডযোগ্যতা যাচাই

---

## মেথড সিগনেচার

```python
async def quote(
    self,
    symbol: str,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message QuoteRequest {
  string symbol = 1;
}
```

**Payload মেসেজ:**

```protobuf
message QuoteData {
  string symbol = 1;
  double bid = 2;
  double ask = 3;
  Timestamp date_time = 4;
  double high = 5;      // সেশনের উচ্চ
  double low = 6;       // সেশনের নিম্ন
  Timestamp date_time_utc = 7;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbol` | `str` | Symbol নাম, যেমন `"EURUSD"`। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `QuoteData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `symbol` | `str` | Symbol |
| `bid` | `float` | বর্তমান bid (আপনি bid-এ বিক্রি করেন) |
| `ask` | `float` | বর্তমান ask (আপনি ask-এ কেনেন) |
| `high` / `low` | `float` | সেশনের উচ্চ / নিম্ন |
| `date_time` / `date_time_utc` | `datetime` | কোটের সময় (সার্ভার / UTC) |

---

## 🧩 নোট ও টিপস

* **স্প্রেড = `ask − bid`।** দামের এককে; পিপে প্রকাশ করতে symbol-এর পিপ সাইজ দিয়ে ভাগ করুন।
* **ask-এ কিনুন, bid-এ বিক্রি করুন।** মার্কেট বাই `ask`-এর কাছাকাছি ফিল হয়, মার্কেট সেল `bid`-এর কাছাকাছি — স্প্রেড হলো এন্ট্রির তাৎক্ষণিক খরচ।
* **সময়ের ফিল্ড `date_time`** (`time` নয়)। এটি একটি protobuf Timestamp — `.ToDatetime()` দিয়ে রূপান্তর করুন।
* **প্রতি কলে একটি symbol।** কয়েকটি symbol-এর জন্য [quote_many](quote_many.md) ব্যবহার করুন; লাইভ স্ট্রিমের জন্য [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ব্যবহার করুন।
* **Market Watch।** ব্রোকার দাম না দিলে symbol আগে নির্বাচন করতে হতে পারে — দেখুন [symbol_select](symbol_select.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) Bid / ask / স্প্রেড

```python
async def show_quote(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    print(f"{q.symbol}: bid={q.bid:.5f} ask={q.ask:.5f} স্প্রেড={spread:.5f}")
    return q
```

### ২) স্প্রেড টাইট থাকলেই ট্রেড করুন

এন্ট্রির আগে কল করা একটি গার্ড — স্প্রেড অস্বাভাবিক চওড়া হলে (নিউজ, অতরল ঘণ্টা) এন্ট্রি এড়িয়ে যান।

```python
async def spread_ok(account, symbol: str, max_spread: float) -> bool:
    q = await account.quote(symbol)
    spread = q.ask - q.bid
    if spread > max_spread:
        print(f"{symbol}: স্প্রেড {spread:.5f} > {max_spread:.5f} — এন্ট্রি এড়িয়ে যান")
        return False
    return True

# ব্যবহার: if await spread_ok(account, "EURUSD", 0.00020): ...
```

### ৩) আজকের রেঞ্জে দাম কোথায়?

সেশনের উচ্চ/নিম্নের ভিতরে বর্তমান মিড রাখুন (০% = নিম্ন, ১০০% = উচ্চ)।

```python
async def range_position(account, symbol: str = "EURUSD"):
    q = await account.quote(symbol)
    mid = (q.bid + q.ask) / 2
    span = q.high - q.low
    pct = (mid - q.low) / span * 100 if span > 0 else 0.0
    print(f"{symbol}: মিড={mid:.5f} [{q.low:.5f}, {q.high:.5f}]-এ -> রেঞ্জের {pct:.0f}%")
    return pct
```

---

## ⚠️ সাধারণ ভুল

* **স্ন্যাপশট, স্ট্রিম নয়।** কোট হলো কলের সময়ের দাম; টাইট লুপে পোল করবেন না — লাইভ আপডেটের জন্য [on_symbol_tick](../5. Streaming_Methods/on_symbol_tick.md) ব্যবহার করুন।
* **স্প্রেড দামের এককে।** বিভিন্ন symbol-এ তুলনার আগে symbol-এর পিপ সাইজ দিয়ে পিপে রূপান্তর করুন (দেখুন [symbol_params_many](symbol_params_many.md))।
* **অনির্বাচিত symbol।** কিছু ব্রোকার symbol Market Watch-এ না থাকা পর্যন্ত এরর/খালি দাম ফেরত দেয়।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ।** `ask >= bid`, দুটোই ধনাত্মক; সেশনে মোটামুটি `low <= bid <= high`।
* **অজানা symbol।** ভুয়া নাম নীরব শূন্য নয়, `ApiExceptionMT4` তোলে।
* **স্প্রেড পরীক্ষা।** ছোট `max_spread`-এ `spread_ok()` False ফেরত দেয় এবং উদার মানে True।

---

## 📚 আরও দেখুন

* [একাধিক কোট](quote_many.md)
* [কোট ইতিহাস (OHLC)](quote_history.md)
* [Symbol টিক (স্ট্রিম)](../5. Streaming_Methods/on_symbol_tick.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
