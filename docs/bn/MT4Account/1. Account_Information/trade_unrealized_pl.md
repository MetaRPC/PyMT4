# অবাস্তবায়িত P/L চরম মান

> প্রতিটি খোলা অর্ডারের জন্য, সে যে **সেরা ও সবচেয়ে খারাপ ফ্লোটিং P/L**-এ পৌঁছেছে (টাইমস্ট্যাম্পসহ) — ক্লাসিক MFE / MAE এক্সকারশন ডেটা।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.trade_unrealized_pl(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradeStats`
* **RPC:** `TradeUnrealizedPL(TradeUnrealizedPLRequest) -> TradeUnrealizedPLReply`
* **Payload:** `TradeUnrealizedPLData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** প্রতি খোলা অর্ডারে, খোলার পর থেকে পৌঁছানো সর্বোচ্চ অনুকূল (`max_unrealized_pl`) এবং সর্বোচ্চ প্রতিকূল (`min_unrealized_pl`) ফ্লোটিং P/L, প্রতিটির সঙ্গে টাইমস্ট্যাম্প।
* **কেন দরকার।** MFE/MAE বিশ্লেষণ — বের হওয়ার আগে ট্রেড আপনার অনুকূলে কতদূর যায়, এবং পুনরুদ্ধারের আগে কত গভীরে নামে।
* **কখন ব্যবহার করবেন।** বাস্তব আচরণ থেকে স্টপ-লস / টেক-প্রফিট স্থাপন ও ট্রেইলিং লজিক টিউন করতে।

---

## 🎯 উদ্দেশ্য

* প্রতিটি খোলা অর্ডার যে শীর্ষ মুনাফায় পৌঁছেছে তা দেখা (MFE)
* প্রতিটি খোলা অর্ডার যে গভীরতম ড্রডাউন টিকিয়েছে তা দেখা (MAE)
* দুই চরম মানের টাইমস্ট্যাম্প (সার্ভার ও UTC)
* ডেটাভিত্তিক SL/TP ও ট্রেইলিং সিদ্ধান্ত চালানো

---

## মেথড সিগনেচার

```python
async def trade_unrealized_pl(
    self,
    from_time: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request মেসেজ:**

```protobuf
message TradeUnrealizedPLRequest {
  string from = 1;       // ISO-8601 শুরু; খালি = পুরো ইতিহাস
  string from_utc = 2;   // UTC-তে ISO-8601 শুরু
}
```

**Payload মেসেজ:**

```protobuf
message TradeUnrealizedPLData {
  repeated TradeUnrealizedExtremaData extrema = 1;
}

message TradeUnrealizedExtremaData {
  int64 ticket = 1;
  string symbol = 2;
  Timestamp max_unrealized_time = 3;      // শীর্ষ মুনাফায় পৌঁছানোর সময়
  Timestamp max_unrealized_time_utc = 4;
  double max_unrealized_pl = 5;           // MFE — সেরা ফ্লোটিং P/L
  Timestamp min_unrealized_time = 6;      // গভীরতম ক্ষতিতে পৌঁছানোর সময়
  Timestamp min_unrealized_time_utc = 7;
  double min_unrealized_pl = 8;           // MAE — সবচেয়ে খারাপ ফ্লোটিং P/L
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `from_time` | datetime, ঐচ্ছিক | উইন্ডোর শুরু; ISO-8601 স্ট্রিংয়ে সিরিয়ালাইজ হয়। পুরো ইতিহাসের জন্য বাদ দিন। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `TradeUnrealizedPLData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `extrema` | `list[TradeUnrealizedExtremaData]` | এক্সকারশন ডেটাসহ প্রতি অর্ডারে একটি এন্ট্রি |

প্রতিটি `TradeUnrealizedExtremaData`:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `ticket` | `int` | অর্ডার টিকেট |
| `symbol` | `str` | সিম্বল |
| `max_unrealized_pl` | `float` | **MFE** — পৌঁছানো সর্বোচ্চ ফ্লোটিং P/L |
| `max_unrealized_time` / `_utc` | `datetime` | MFE ঘটার সময় (সার্ভার / UTC) |
| `min_unrealized_pl` | `float` | **MAE** — পৌঁছানো সর্বনিম্ন ফ্লোটিং P/L |
| `min_unrealized_time` / `_utc` | `datetime` | MAE ঘটার সময় (সার্ভার / UTC) |

---

## 🧩 নোট ও টিপস

* **MFE বনাম MAE।** `max_unrealized_pl` হলো ট্রেড কতটা ভালো হয়েছিল (Maximum Favorable Excursion); `min_unrealized_pl` হলো কতটা খারাপ হয়েছিল (Maximum Adverse Excursion)। দুটোই অর্ডার খোলা থাকাকালীন দেখা *ফ্লোটিং* মান, বাস্তবায়িত ফল নয়।
* **স্টপের সাইজ নির্ধারণে ব্যবহার করুন।** জয়ী ট্রেড নিয়মিত −15 পিপে (MAE) নেমে তারপর চললে, −10 পিপের স্টপ খুব আঁটসাঁট ছিল। MFE যদি আপনার আসল এক্সিটের চেয়ে অনেক বেশি হয়, আপনার TP টেবিলে টাকা রেখে যাচ্ছে।
* **চিহ্ন গুরুত্বপূর্ণ।** `max_unrealized_pl` সাধারণত ≥ 0 এবং `min_unrealized_pl` সাধারণত ≤ 0, কিন্তু যে ট্রেড কখনো লাভে ছিল না তার MFE ঋণাত্মক হতে পারে — ধনাত্মক ধরে নেবেন না।
* **টাইমস্ট্যাম্প হলো protobuf Timestamp** — `.ToDatetime()` দিয়ে রূপান্তর করুন।
* **`from_time` সেট সীমিত করে**; সব উপলব্ধ ডেটার জন্য বাদ দিন।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) MFE / MAE টেবিল

প্রতি অর্ডারে দেখান সে আপনার অনুকূলে কতদূর গেছে এবং কত গভীরে নেমেছে।

```python
async def excursion_table(account):
    data = await account.trade_unrealized_pl()
    print(f"{'টিকেট':>10} {'সিম্বল':<8} {'MFE':>10} {'MAE':>10}")
    for e in data.extrema:
        print(f"{e.ticket:>10} {e.symbol:<8} {e.max_unrealized_pl:>10.2f} {e.min_unrealized_pl:>10.2f}")
```

### 2) আমার স্টপ কি খুব আঁটসাঁট ছিল?

যে জয়ী ট্রেড প্রথমে পানির নিচে গিয়েছিল সেগুলো খুঁজুন — তাদের MAE বলে দেয় আসলে কত স্টপ দূরত্ব লাগত।

```python
async def stop_pressure(account, threshold: float = -10.0):
    data = await account.trade_unrealized_pl()
    deep = [e for e in data.extrema if e.min_unrealized_pl <= threshold]
    deep.sort(key=lambda e: e.min_unrealized_pl)  # গভীরতম আগে
    print(f"{len(deep)}টি অর্ডার এখনকার আগে {threshold:.2f}-এর নিচে নেমেছিল:")
    for e in deep[:10]:
        when = e.min_unrealized_time.ToDatetime()
        print(f"  #{e.ticket} {e.symbol}: MAE {e.min_unrealized_pl:.2f} সময়ে {when:%Y-%m-%d %H:%M}")
```

### 3) মুনাফা ফেরত-দেওয়া শনাক্তকারী

যে অর্ডারগুলো শক্ত শীর্ষে পৌঁছেছিল সেগুলো হাইলাইট করুন — যেখানে ট্রেইলিং স্টপ বা আগে TP আরও বেশি লক করতে পারত।

```python
async def giveback(account, min_peak: float = 20.0):
    data = await account.trade_unrealized_pl()
    for e in data.extrema:
        if e.max_unrealized_pl >= min_peak:
            print(f"#{e.ticket} {e.symbol}: শীর্ষ {e.max_unrealized_pl:.2f} "
                  f"(সবচেয়ে খারাপ {e.min_unrealized_pl:.2f}) — এক্সিট/ট্রেইলিং পর্যালোচনা করুন")
```

---

## ⚠️ সতর্কতা

* **শুধু খোলা অর্ডার।** এই চরম মানগুলো বর্তমানে খোলা অর্ডারের এখন পর্যন্ত যাত্রা বর্ণনা করে; বন্ধ-ট্রেড ফলের জন্য [orders_history](../2. Orders_History/orders_history.md) বা [trade_stats](trade_stats.md) ব্যবহার করুন।
* **ফ্লোটিং, বাস্তবায়িত নয়।** উচ্চ MFE মানে আপনি তা ধরেছেন এমন নয় — ফেরত-দেওয়া যাচাইয়ের পুরো উদ্দেশ্যই সেটা।
* **ফ্ল্যাট হলে খালি।** খোলা অর্ডার না থাকলে `extrema` খালি — শূন্য কেস সামলান।

---

## 🧪 পরীক্ষার পরামর্শ

* **খোলা অর্ডারসহ।** `extrema` খালি নয়; প্রতিটি এন্ট্রিতে `max_unrealized_pl >= min_unrealized_pl`।
* **ফ্ল্যাট অ্যাকাউন্ট।** ত্রুটি ছাড়াই খালি `extrema` তালিকা ফেরত দেয়।
* **টাইমস্ট্যাম্প যাচাই।** `min_unrealized_time` / `max_unrealized_time` এমন datetime-এ রূপান্তরিত হয় যা অর্ডারের খোলার সময়ের পরে পড়ে।

---

## 📚 আরও দেখুন

* [অ্যাকাউন্ট সারাংশ](account_summary.md)
* [ট্রেড পরিসংখ্যান](trade_stats.md)
* [ইকুইটি কার্ভ](equity_history.md)
* [পরিসংখ্যান + ইকুইটি + ট্রেড](trade_stats_equity_history.md)

* **ফিরে যান:** [অ্যাকাউন্ট তথ্য — ওভারভিউ](Account_Information.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
