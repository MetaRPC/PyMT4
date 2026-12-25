# পরিসংখ্যান + ইকুইটি + ট্রেড

> পরিসংখ্যান, ইকুইটি কার্ভ **এবং** ট্রেড তালিকা — পারফরম্যান্স রিপোর্টের যা লাগে সব, এক রাউন্ড-ট্রিপে।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.trade_stats_equity_history(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradeStats`
* **RPC:** `TradeStatsEquityHistory(TradeStatsEquityHistoryRequest) -> TradeStatsEquityHistoryReply`
* **Payload:** `StatsWithChartsData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** একটি সম্মিলিত payload: [trade_stats](trade_stats.md)-এর মতোই `StatsData`, ইকুইটি `charts` ([equity_history](equity_history.md)-এর মতোই পয়েন্ট), সঙ্গে বন্ধ ও খোলা ট্রেড তালিকা।
* **কেন দরকার।** তিনটি আলাদা কল ছাড়াই পূর্ণ রিপোর্ট (সংখ্যা + কার্ভ + ট্রেড) তৈরি করুন।
* **কখন ব্যবহার করবেন।** রিপোর্ট/এক্সপোর্ট স্ক্রিনে যেখানে সবকিছু সামঞ্জস্যপূর্ণ ও একবারে চান।

---

## 🎯 উদ্দেশ্য

* প্রধান পরিসংখ্যান (`stats`)
* ইকুইটি-কার্ভ পয়েন্ট (`charts`)
* বন্ধ ট্রেড (`trades`) এবং বর্তমানে খোলা ট্রেড (`open_trades`)
* সম্পূর্ণ রিপোর্টের জন্য এক রাউন্ড-ট্রিপ

---

## মেথড সিগনেচার

```python
async def trade_stats_equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request মেসেজ:**

```protobuf
message TradeStatsEquityHistoryRequest {
  string from = 1;              // ISO-8601 শুরু; খালি = পুরো ইতিহাস
  string from_utc = 2;          // UTC-তে ISO-8601 শুরু
  bool exclude_same_bars = 3;   // পরপর সমান ইকুইটি পয়েন্ট একত্র করুন
}
```

**Payload মেসেজ:**

```protobuf
message StatsWithChartsData {
  StatsData stats = 1;                         // দেখুন trade_stats
  repeated EquityPointData charts = 2;         // দেখুন equity_history
  repeated TradeHistoryItemData trades = 3;    // বন্ধ ট্রেড
  repeated TradeHistoryItemData open_trades = 4;
}

message TradeHistoryItemData {
  int64 ticket = 1;
  string symbol = 2;
  bool is_buy = 3;
  double lots = 4;
  double open_price = 5;
  double close_price = 6;
  Timestamp open_time = 7;
  Timestamp open_time_utc = 8;
  Timestamp close_time = 9;
  Timestamp close_time_utc = 10;
  double profit = 11;
  double commission = 12;
  double swap = 13;
  string comment = 14;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `from_time` | datetime, ঐচ্ছিক | উইন্ডোর শুরু; ISO-8601 স্ট্রিংয়ে সিরিয়ালাইজ হয়। পুরো ইতিহাসের জন্য বাদ দিন। |
| `exclude_same_bars` | bool, ঐচ্ছিক | `charts` ছোট করতে পরপর সমান ইকুইটি পয়েন্ট একত্র করুন। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `StatsWithChartsData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `stats` | `StatsData` | প্রধান পরিসংখ্যান — দেখুন [trade_stats](trade_stats.md) |
| `charts` | `list[EquityPointData]` | ইকুইটি-কার্ভ পয়েন্ট — দেখুন [equity_history](equity_history.md) |
| `trades` | `list[TradeHistoryItemData]` | বন্ধ ট্রেড |
| `open_trades` | `list[TradeHistoryItemData]` | বর্তমানে খোলা ট্রেড |

প্রতিটি `TradeHistoryItemData`:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `ticket` | `int` | ট্রেড টিকেট |
| `symbol` | `str` | সিম্বল |
| `is_buy` | `bool` | True = কেনা, False = বেচা |
| `lots` | `float` | ভলিউম |
| `open_price` / `close_price` | `float` | এন্ট্রি / এক্সিট দাম |
| `open_time` / `close_time` (+ `_utc`) | `datetime` | এন্ট্রি / এক্সিট সময় |
| `profit` | `float` | ট্রেড মুনাফা (কমিশন/সোয়াপ বাদে) |
| `commission` / `swap` | `float` | খরচ |
| `comment` | `str` | অর্ডার কমেন্ট |

---

## 🧩 নোট ও টিপস

* **এক কল, তিন দৃশ্য।** `stats` হলো সারাংশ, `charts` হলো কার্ভ, `trades`/`open_trades` হলো কাঁচা সারি — এক স্ন্যাপশট বলে সব সামঞ্জস্যপূর্ণ থাকে।
* **প্রতি ট্রেডের নিট ফল** হলো `profit + commission + swap` (কমিশন ও সোয়াপ সাধারণত ঋণাত্মক)। মোট করার সময় খরচ ভুলবেন না।
* **`is_buy`ই দিক** — এখানে আলাদা অর্ডার-টাইপ enum নেই; `True` = লং, `False` = শর্ট।
* **বড় হতে পারে।** অ্যাকাউন্টের বয়সের সঙ্গে `charts` ও `trades` বাড়ে — কার্ভের জন্য `from_time` ও `exclude_same_bars=True` দিয়ে সীমিত করুন।
* **তিনটি একসঙ্গে লাগলে তিন কলের চেয়ে এটি পছন্দ করুন**; শুধু একটি লাগলে আলাদা মেথড ব্যবহার করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) এক রাউন্ড-ট্রিপে পূর্ণ রিপোর্ট

সবকিছু টেনে এনে সংক্ষিপ্ত রিপোর্ট হেডার প্রিন্ট করুন।

```python
async def full_report(account):
    r = await account.trade_stats_equity_history(exclude_same_bars=True)
    s = r.stats
    print("── রিপোর্ট ───────────────────────────────────")
    print(f" প্রফিট ফ্যাক্টর : {s.profit_factor:.2f}")
    print(f" ট্রেড          : {s.trades}  (এখন খোলা: {len(r.open_trades)})")
    print(f" বৃদ্ধি         : {s.growth_percent:+.2f}%")
    print(f" ইকুইটি পয়েন্ট  : {len(r.charts)}")
    print(f" বন্ধ ট্রেড     : {len(r.trades)}")
```

### 2) সাম্প্রতিক বন্ধ ট্রেড টেবিল

দিক, সাইজ ও নিট ফলসহ শেষ কয়েকটি বন্ধ ট্রেড দেখান।

```python
async def recent_trades(account, n: int = 10):
    r = await account.trade_stats_equity_history()
    rows = sorted(r.trades, key=lambda t: t.close_time_utc.ToDatetime(), reverse=True)[:n]
    print(f"{'টিকেট':>10} {'সিম্বল':<8} {'দিক':<5} {'লট':>6} {'নিট':>10}")
    for t in rows:
        net = t.profit + t.commission + t.swap
        side = "BUY" if t.is_buy else "SELL"
        print(f"{t.ticket:>10} {t.symbol:<8} {side:<5} {t.lots:>6.2f} {net:>10.2f}")
```

### 3) এখনকার খোলা এক্সপোজার

`open_trades` থেকে সরাসরি বর্তমান খোলা ট্রেডের সারাংশ (সংখ্যা, লট, ফ্লোটিং P/L)।

```python
async def open_exposure(account):
    r = await account.trade_stats_equity_history()
    lots = sum(t.lots for t in r.open_trades)
    floating = sum(t.profit + t.commission + t.swap for t in r.open_trades)
    print(f"খোলা ট্রেড: {len(r.open_trades)} | লট: {lots:.2f} | ফ্লোটিং: {floating:+.2f}")
```

---

## ⚠️ সতর্কতা

* **গ্রুপের সবচেয়ে ভারী কল।** এটি পরিসংখ্যান + কার্ভ + প্রতিটি ট্রেড ফেরত দেয় — সীমিত করুন (`from_time`, `exclude_same_bars`) এবং সব সারি ডাম্প না করে সারাংশ করুন।
* **খরচ আলাদা।** `profit`-এ `commission` ও `swap` নেই; প্রকৃত নিটের জন্য সেগুলো যোগ করুন।
* **খালি অ্যাকাউন্ট।** `trades`, `open_trades` ও `charts` সব খালি হতে পারে — ইনডেক্স করার আগে যাচাই করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (ইতিহাসসহ ডেমো)।** একই উইন্ডোতে `stats.trades` সমান `len(r.trades)`; `charts` খালি নয়।
* **খোলা বনাম বন্ধ।** `len(open_trades)` মিলে যায় [opened_orders](../2. Orders_History/opened_orders.md) যা রিপোর্ট করে তার সঙ্গে।
* **সামঞ্জস্য।** এখানকার `stats` একই `from_time`-এ আলাদা [trade_stats](trade_stats.md) কলের সমান।

---

## 📚 আরও দেখুন

* [অ্যাকাউন্ট সারাংশ](account_summary.md)
* [ট্রেড পরিসংখ্যান](trade_stats.md)
* [অবাস্তবায়িত P/L চরম মান](trade_unrealized_pl.md)
* [ইকুইটি কার্ভ](equity_history.md)

* **ফিরে যান:** [অ্যাকাউন্ট তথ্য — ওভারভিউ](Account_Information.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
