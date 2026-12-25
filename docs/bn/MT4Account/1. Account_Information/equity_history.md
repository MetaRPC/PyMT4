# ইকুইটি কার্ভ

> চলমান ড্রডাউনসহ ব্যালেন্স/ইকুইটি পয়েন্টের সময়সিরিজ — আপনার ইকুইটি কার্ভ, চার্ট বা এক্সপোর্টের জন্য প্রস্তুত।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.equity_history(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.TradeStats`
* **RPC:** `EquityHistory(EquityHistoryRequest) -> EquityHistoryReply`
* **Payload:** `EquityHistoryData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** কালানুক্রমিক পয়েন্টের তালিকা, প্রতিটিতে ব্যালেন্স, ইকুইটি, চলমান ড্রডাউন এবং সেই মুহূর্তের নগদ প্রবাহ।
* **কেন দরকার।** ইকুইটি কার্ভ আঁকতে, সর্বোচ্চ ড্রডাউন মাপতে, বা পারফরম্যান্স স্প্রেডশিটে এক্সপোর্ট করতে।
* **কখন ব্যবহার করবেন।** রিপোর্টিং, চার্টিং, ড্রডাউন বিশ্লেষণ।

---

## 🎯 উদ্দেশ্য

* সময়ের সঙ্গে ব্যালেন্স ও ইকুইটি (কার্ভ)
* চলমান ব্যালেন্স/ইকুইটি ড্রডাউন (টাকা ও %)
* প্রতি পয়েন্টে বাস্তবায়িত / অবাস্তবায়িত P/L ও নগদ প্রবাহ
* চার্ট, CSV এক্সপোর্ট ও ঝুঁকি রিপোর্টে ডেটা সরবরাহ

---

## মেথড সিগনেচার

```python
async def equity_history(
    self,
    from_time: Optional[datetime] = None,
    exclude_same_bars: Optional[bool] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request মেসেজ:**

```protobuf
message EquityHistoryRequest {
  string from = 1;              // ISO-8601 শুরু; খালি = পুরো ইতিহাস
  string from_utc = 2;          // UTC-তে ISO-8601 শুরু
  bool exclude_same_bars = 3;   // পরপর সমান পয়েন্ট একত্র করুন
}
```

**Payload মেসেজ:**

```protobuf
message EquityHistoryData {
  repeated EquityPointData points = 1;
}

message EquityPointData {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double balance = 3;
  double equity = 4;
  double balance_drawdown_raw = 5;
  double balance_drawdown_relative = 6;   // শতাংশ
  double equity_drawdown_raw = 7;
  double equity_drawdown_relative = 8;     // শতাংশ
  double realized_pl = 9;
  double unrealized_pl = 10;
  double cash_flow = 11;                   // এই পয়েন্টে জমা/উত্তোলন
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `from_time` | datetime, ঐচ্ছিক | উইন্ডোর শুরু; ISO-8601 স্ট্রিংয়ে সিরিয়ালাইজ হয়। পুরো ইতিহাসের জন্য বাদ দিন। |
| `exclude_same_bars` | bool, ঐচ্ছিক | payload ছোট করতে পরপর সমান পয়েন্ট একত্র করুন। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `EquityHistoryData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `points` | `list[EquityPointData]` | সময়ক্রমে ইকুইটি-কার্ভ পয়েন্ট |

প্রতিটি `EquityPointData`:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `time` / `time_utc` | `datetime` | পয়েন্টের টাইমস্ট্যাম্প (সার্ভার / UTC) |
| `balance` | `float` | এই পয়েন্টে ব্যালেন্স |
| `equity` | `float` | এই পয়েন্টে ইকুইটি |
| `balance_drawdown_raw` / `_relative` | `float` | ব্যালেন্স ড্রডাউন (টাকা / %) |
| `equity_drawdown_raw` / `_relative` | `float` | ইকুইটি ড্রডাউন (টাকা / %) |
| `realized_pl` | `float` | এই পয়েন্ট পর্যন্ত বাস্তবায়িত P/L |
| `unrealized_pl` | `float` | এই পয়েন্টে ফ্লোটিং P/L |
| `cash_flow` | `float` | এই পয়েন্টে প্রয়োগকৃত জমা/উত্তোলন |

---

## 🧩 নোট ও টিপস

* **ড্রডাউন আগে থেকে গণনা করা।** চলমান পিক নিজে বের করতে হয় না — প্রতিটি পয়েন্টে `equity_drawdown_relative` ইতিমধ্যে হাই-ওয়াটার মার্কের নিচের %।
* **`cash_flow` জমাকে ট্রেডিং থেকে আলাদা করে।** মিলিয়ে `cash_flow`সহ `balance`-এর লাফ জমা/উত্তোলন, ট্রেড নয় — ট্রেডিং পারফরম্যান্স মাপার সময় তা বাদ দিন।
* **এই payload বড় হতে পারে।** দীর্ঘজীবী অ্যাকাউন্টে অনেক পয়েন্ট থাকে; উইন্ডো সীমিত করতে `from_time` এবং/অথবা সমতল অংশ বাদ দিতে `exclude_same_bars=True` পাঠান।
* **টাইমস্ট্যাম্প হলো protobuf Timestamp** — `.ToDatetime()` দিয়ে রূপান্তর করুন।
* **[trade_stats](trade_stats.md)-এর সঙ্গে জোড়া।** প্রধান অনুপাতের জন্য `trade_stats` এবং কার্ভের জন্য `equity_history` ব্যবহার করুন, অথবা একসঙ্গে দুটো আনতে [trade_stats_equity_history](trade_stats_equity_history.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) কার্ভ CSV-তে এক্সপোর্ট করুন

ইকুইটি কার্ভ ডাম্প করুন যাতে স্প্রেডশিট বা নোটবুকে চার্ট করতে পারেন।

```python
import csv

async def export_equity_csv(account, path: str = "equity.csv"):
    data = await account.equity_history(exclude_same_bars=True)
    with open(path, "w", newline="") as f:
        w = csv.writer(f)
        w.writerow(["time_utc", "balance", "equity", "equity_dd_%"])
        for p in data.points:
            w.writerow([p.time_utc.ToDatetime().isoformat(),
                        f"{p.balance:.2f}", f"{p.equity:.2f}",
                        f"{p.equity_drawdown_relative:.2f}"])
    print(f"{len(data.points)}টি পয়েন্ট লেখা হয়েছে -> {path}")
```

### 2) কার্ভ থেকে সর্বোচ্চ ড্রডাউন

গভীরতম ইকুইটি ড্রডাউন এবং তা কখন ঘটেছিল খুঁজুন।

```python
async def max_drawdown(account):
    data = await account.equity_history()
    if not data.points:
        print("ইকুইটি ইতিহাস নেই")
        return
    worst = max(data.points, key=lambda p: p.equity_drawdown_relative)
    when = worst.time_utc.ToDatetime()
    print(f"সর্বোচ্চ ইকুইটি ড্রডাউন: {worst.equity_drawdown_relative:.2f}% "
          f"({worst.equity_drawdown_raw:,.2f}) সময়ে {when:%Y-%m-%d %H:%M} UTC")
```

### 3) শুধু ট্রেডিং ফল (জমা বাদ)

`cash_flow` দিয়ে ট্রেডিং পারফরম্যান্সকে জমা/উত্তোলন থেকে আলাদা করুন।

```python
async def trading_pnl(account):
    data = await account.equity_history()
    if not data.points:
        return 0.0
    net_cash = sum(p.cash_flow for p in data.points)
    start, end = data.points[0].balance, data.points[-1].balance
    trading = (end - start) - net_cash
    print(f"ব্যালেন্স {start:,.2f} -> {end:,.2f} | জমা/উত্তোলন {net_cash:+,.2f} "
          f"| ট্রেডিং P/L {trading:+,.2f}")
    return trading
```

---

## ⚠️ সতর্কতা

* **বড় payload।** পুরো ইতিহাস বড় হতে পারে — `from_time` এবং/অথবা `exclude_same_bars=True` দিয়ে সীমিত করুন; প্রতিটি পয়েন্টের বদলে সংখ্যা প্রিন্ট করুন।
* **জমা কাঁচা ব্যালেন্স পার্থক্যকে বিকৃত করে।** অ্যাকাউন্ট ফান্ডিং থেকে ট্রেডিং P/L আলাদা করতে `cash_flow` ব্যবহার করুন।
* **খালি ইতিহাস।** নতুন অ্যাকাউন্ট খালি `points` তালিকা ফেরত দেয় — `points[0]` / `points[-1]` ইনডেক্স করার আগে যাচাই করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (ইতিহাসসহ ডেমো)।** `points` খালি নয় এবং সময় অনুসারে সাজানো; প্রতিটি পয়েন্টে `equity_drawdown_relative >= 0`।
* **`exclude_same_bars`।** একত্র করা কল পুরো কলের চেয়ে বেশি পয়েন্ট ফেরত দেয় না।
* **উইন্ডোয়িং।** সাম্প্রতিক `from_time` পুরো ইতিহাসের চেয়ে কম পয়েন্ট ফেরত দেয়।

---

## 📚 আরও দেখুন

* [অ্যাকাউন্ট সারাংশ](account_summary.md)
* [ট্রেড পরিসংখ্যান](trade_stats.md)
* [অবাস্তবায়িত P/L চরম মান](trade_unrealized_pl.md)
* [পরিসংখ্যান + ইকুইটি + ট্রেড](trade_stats_equity_history.md)

* **ফিরে যান:** [অ্যাকাউন্ট তথ্য — ওভারভিউ](Account_Information.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
