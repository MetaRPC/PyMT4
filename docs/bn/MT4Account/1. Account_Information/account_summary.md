# অ্যাকাউন্ট সারাংশ (সুপারিশকৃত)

> এক কলে সম্পূর্ণ অ্যাকাউন্ট স্ন্যাপশট (ব্যালেন্স, ইকুইটি, মার্জিন, লিভারেজ, মুদ্রা, সার্ভার সময়)।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.account_summary(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.AccountHelper`
* **RPC:** `AccountSummary(AccountSummaryRequest) -> AccountSummaryReply`
* **Payload:** `AccountSummaryData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** এক কলে অ্যাকাউন্টের সব প্রয়োজনীয় বৈশিষ্ট্য ফেরত দেয়।
* **কেন দরকার।** ব্যালেন্স/ইকুইটি/মার্জিন একসঙ্গে পড়ার সবচেয়ে দক্ষ উপায় — অনেক একক-ফিল্ড কলের বদলে একটি রাউন্ড-ট্রিপ।
* **কখন ব্যবহার করবেন।** সেশন শুরুতে (ব্যানার / যাচাই), এবং যেকোনো ঝুঁকি সিদ্ধান্ত বা অর্ডারের ঠিক আগে।

---

## 🎯 উদ্দেশ্য

* অ্যাকাউন্টের অবস্থা পড়ার সুপারিশকৃত উপায়
* এক রাউন্ড-ট্রিপে ব্যালেন্স, ইকুইটি, ক্রেডিট
* লগইন, নাম, সার্ভার, কোম্পানি
* লিভারেজ ও ট্রেড মোড (DEMO/REAL)
* মুদ্রা ও সার্ভার সময়

---

## মেথড সিগনেচার

```python
async def account_summary(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**Request মেসেজ:**

```protobuf
message AccountSummaryRequest {
}
```

**Payload মেসেজ:**

```protobuf
message AccountSummaryData {
  int64 account_login = 1;
  double account_balance = 2;
  double account_equity = 3;
  string account_user_name = 4;
  int64 account_leverage = 5;
  EnumAccountTradeMode account_trade_mode = 6;
  string account_company_name = 7;
  string account_currency = 8;
  Timestamp server_time = 9;
  Timestamp server_time_utc = 15;
  double account_credit = 10;
  bool is_investor = 11;
  int32 utc_server_time_shift_minutes = 12;
  int32 server_utc_offset_seconds = 14;
  double account_margin = 13;
  double account_margin_free = 16;
  double account_margin_level = 17;
  EnumAccountMarginMode account_margin_mode = 18;
  bool account_trade_allowed = 19;
  bool account_trade_expert = 20;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC সময়সীমা। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `AccountSummaryData`

| ফিল্ড | Proto টাইপ | Python টাইপ | বিবরণ |
|-------|-----------|-------------|-------------|
| `account_login` | int64 | `int` | অ্যাকাউন্ট নম্বর |
| `account_balance` | double | `float` | জমার মুদ্রায় ব্যালেন্স (ফ্লোটিং P/L বাদে) |
| `account_equity` | double | `float` | ইকুইটি = ব্যালেন্স + খোলা অর্ডারের ফ্লোটিং P/L |
| `account_user_name` | string | `str` | অ্যাকাউন্টের মালিক |
| `account_leverage` | int64 | `int` | লিভারেজ (যেমন 100 = 1:100) |
| `account_trade_mode` | EnumAccountTradeMode | `int` | DEMO / CONTEST / REAL |
| `account_company_name` | string | `str` | ব্রোকারের নাম |
| `account_currency` | string | `str` | জমার মুদ্রা (যেমন USD) |
| `server_time` | Timestamp | `datetime` | বর্তমান সার্ভার সময় |
| `server_time_utc` | Timestamp | `datetime` | UTC-তে বর্তমান সার্ভার সময় |
| `account_credit` | double | `float` | জমার মুদ্রায় ক্রেডিট |
| `is_investor` | bool | `bool` | ইনভেস্টর (শুধু-পঠন) পাসওয়ার্ডে সংযুক্ত হলে True |
| `utc_server_time_shift_minutes` | int32 | `int` | UTC থেকে সার্ভার সময়ের শিফট, মিনিট |
| `server_utc_offset_seconds` | int32 | `int` | সার্ভারের UTC অফসেট, সেকেন্ড |
| `account_margin` | double | `float` | খোলা অর্ডারে বর্তমানে ব্যবহৃত মার্জিন |
| `account_margin_free` | double | `float` | নতুন অর্ডারের জন্য উপলব্ধ মার্জিন |
| `account_margin_level` | double | `float` | মার্জিন লেভেল % = ইকুইটি / মার্জিন × 100 |
| `account_margin_mode` | EnumAccountMarginMode | `int` | মার্জিন গণনার মোড |
| `account_trade_allowed` | bool | `bool` | অ্যাকাউন্টে ট্রেডিং অনুমোদিত |
| `account_trade_expert` | bool | `bool` | Expert/স্বয়ংক্রিয় ট্রেডিং অনুমোদিত |

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `EnumAccountTradeMode`

| ধ্রুবক | মান | অর্থ |
|----------|-------|---------|
| `ACCOUNT_TRADE_MODE_DEMO` | 0 | ডেমো / অনুশীলন অ্যাকাউন্ট |
| `ACCOUNT_TRADE_MODE_CONTEST` | 1 | প্রতিযোগিতার অ্যাকাউন্ট |
| `ACCOUNT_TRADE_MODE_REAL` | 2 | রিয়েল (লাইভ) অ্যাকাউন্ট |

### `EnumAccountMarginMode`

| ধ্রুবক | মান | অর্থ |
|----------|-------|---------|
| `ACCOUNT_MARGIN_MODE_RETAIL_NETTING` | 0 | রিটেইল, নেটিং |
| `ACCOUNT_MARGIN_MODE_EXCHANGE` | 1 | এক্সচেঞ্জ মার্জিন মডেল |
| `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` | 2 | রিটেইল, হেজিং (সাধারণ MT4) |

> Python-এ pb2 মডিউল দিয়ে মান নিন, যেমন `account_helper_pb2.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL`।

---

## 🧩 নোট ও টিপস

* **এক কল অনেক কলের চেয়ে ভালো।** `account_summary()` একসঙ্গে ব্যালেন্স, ইকুইটি, মার্জিন, উপলব্ধ মার্জিন ও মার্জিন লেভেল ফেরত দেয় — এগুলোর জন্য একাধিক কলে ছড়িয়ে পড়বেন না।
* **`balance` বনাম `equity`।** ব্যালেন্স খোলা অর্ডার উপেক্ষা করে; ইকুইটিতে তাদের ফ্লোটিং P/L থাকে। ফ্ল্যাট অ্যাকাউন্টে দুটো সমান; খোলা অর্ডার থাকলে `equity − balance`ই আপনার বর্তমান ফ্লোটিং P/L।
* **টাকা জমার মুদ্রায়।** প্রতিটি আর্থিক ফিল্ড `account_currency`-তে। রূপান্তর ছাড়া কোনো ইনস্ট্রুমেন্টের কোট মুদ্রার সঙ্গে মেশাবেন না।
* **খোলা অর্ডার না থাকলে `margin_level` হয় 0** (শূন্য মার্জিনে ভাগ 0 হিসেবে রিপোর্ট হয়), তাই স্টপ-আউট থ্রেশহোল্ডের সঙ্গে তুলনার আগে যাচাই করুন।
* **সার্ভার সময়।** `server_time` / `server_time_utc` হলো protobuf Timestamp — `.ToDatetime()` ব্যবহার করুন; `server_utc_offset_seconds` ব্রোকারের অফসেট জানায়।
* **শুধু-পঠন সেশন।** `is_investor` true হলে (ইনভেস্টর পাসওয়ার্ড) বা `account_trade_allowed` false হলে ট্রেডিং কল প্রত্যাখ্যাত হবে — অর্ডার দেওয়ার আগে এগুলো দেখে নিন।

---

## 🔗 ব্যবহারের উদাহরণ

### 1) সেশন-শুরুর ব্যানার

বট সংযুক্ত হলে একটি পরিষ্কার অ্যাকাউন্ট ব্যানার প্রিন্ট করুন — লগ ও যাচাইয়ের জন্য সুবিধাজনক।

```python
import MetaRpcMT4.mt4_term_api_account_helper_pb2 as ah

MODE = {
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_DEMO: "DEMO",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_CONTEST: "CONTEST",
    ah.EnumAccountTradeMode.ACCOUNT_TRADE_MODE_REAL: "REAL",
}

async def print_banner(account):
    s = await account.account_summary()
    floating = s.account_equity - s.account_balance
    print("=" * 52)
    print(f" অ্যাকাউন্ট #{s.account_login}  ({MODE.get(s.account_trade_mode, '?')})")
    print(f" ব্রোকার : {s.account_company_name}")
    print(f" ব্যালেন্স: {s.account_balance:,.2f} {s.account_currency}")
    print(f" ইকুইটি : {s.account_equity:,.2f}  (ফ্লোটিং {floating:+,.2f})")
    print(f" মার্জিন : ব্যবহৃত {s.account_margin:,.2f} / ফ্রি {s.account_margin_free:,.2f}")
    print(f" লিভারেজ 1:{s.account_leverage}")
    print("=" * 52)
```

### 2) ট্রেডের আগে ঝুঁকি পরীক্ষা

অ্যাকাউন্ট আসলে নিতে পারলে তবেই নতুন অর্ডার খুলুন — প্রতিটি এন্ট্রির আগে যে গার্ড কল করবেন।

```python
async def can_open(account, *, min_free_margin: float, min_margin_level: float = 200.0) -> bool:
    s = await account.account_summary()

    if not s.account_trade_allowed or s.is_investor:
        print("এই অ্যাকাউন্টে ট্রেডিং অনুমোদিত নয় (শুধু-পঠন / নিষ্ক্রিয়)।")
        return False

    if s.account_margin_free < min_free_margin:
        print(f"উপলব্ধ মার্জিন খুব কম: {s.account_margin_free:.2f} < {min_free_margin:.2f}")
        return False

    # কিছু খোলা না থাকলে margin_level হয় 0 — মার্জিন ব্যবহারে থাকলে তবেই এটি প্রয়োগ করুন
    if s.account_margin > 0 and s.account_margin_level < min_margin_level:
        print(f"মার্জিন লেভেল খুব কম: {s.account_margin_level:.1f}% < {min_margin_level:.1f}%")
        return False

    return True

# ব্যবহার:
# if await can_open(account, min_free_margin=500):
#     await sugar.buy_market("EURUSD", lots=0.10)
```

### 3) ইকুইটি / ড্রডাউন মনিটর

নির্দিষ্ট বিরতিতে ইকুইটি পোল করুন এবং সেশন পিক থেকে ড্রডাউন সীমা পেরোলে সতর্ক করুন।

```python
import asyncio

async def watch_drawdown(account, *, max_dd_percent: float = 10.0, interval: float = 5.0):
    peak = None
    while True:
        s = await account.account_summary()
        eq = s.account_equity
        peak = eq if peak is None else max(peak, eq)
        dd = (peak - eq) / peak * 100 if peak > 0 else 0.0
        print(f"ইকুইটি={eq:,.2f} পিক={peak:,.2f} ড্রডাউন={dd:.2f}%")
        if dd >= max_dd_percent:
            print(f"[ALERT] ড্রডাউন {dd:.2f}% ≥ {max_dd_percent}% — ঝুঁকি কমানোর কথা ভাবুন")
            break
        await asyncio.sleep(interval)
```

---

## ⚠️ সতর্কতা

* **স্ন্যাপশট, স্ট্রিম নয়।** ইকুইটি/মার্জিন একটি নির্দিষ্ট মুহূর্তের পাঠ — ঝুঁকি যাচাই বা অর্ডারের ঠিক আগে আবার জিজ্ঞাসা করুন, সময়জুড়ে ক্যাশ করবেন না।
* **কিছু খোলা না থাকলে `margin_level` == 0।** লেভেলকে স্টপ-আউট/এন্ট্রি থ্রেশহোল্ডের সঙ্গে তুলনার আগে `account_margin > 0` যাচাই করুন।
* **মুদ্রার অমিল।** সব টাকার ফিল্ড `account_currency`-তে; ইনস্ট্রুমেন্টের P/L অ্যাকাউন্ট মুদ্রায় রূপান্তর আপনার দায়িত্ব।
* **শুধু-পঠন / নিষ্ক্রিয় অ্যাকাউন্ট।** `is_investor` বা `account_trade_allowed == False` মানে এই কল সফল হলেও অর্ডার প্রত্যাখ্যাত হবে।

---

## 🧪 পরীক্ষার পরামর্শ

* **স্বাভাবিক পথ (ডেমো)।** ফিল্ড পূরণ থাকে; `account_currency` খালি নয়; ফ্ল্যাট অ্যাকাউন্টে `equity == balance` এবং `account_margin == 0`।
* **খোলা অর্ডারসহ।** `equity != balance`, `account_margin > 0`, এবং `account_margin_level` একটি যুক্তিসঙ্গত শতাংশ।
* **ঝুঁকি পরীক্ষা।** সিন্থেটিক সারাংশ (কম উপলব্ধ মার্জিন, ইনভেস্টর সেশন, ট্রেডিং নিষ্ক্রিয়) দিয়ে `can_open()` ইউনিট-টেস্ট করুন এবং নিশ্চিত করুন এটি প্রত্যাখ্যান করে।

---

## 📚 আরও দেখুন

* [ট্রেড পরিসংখ্যান](trade_stats.md)
* [অবাস্তবায়িত P/L চরম মান](trade_unrealized_pl.md)
* [ইকুইটি কার্ভ](equity_history.md)
* [পরিসংখ্যান + ইকুইটি + ট্রেড](trade_stats_equity_history.md)

* **ফিরে যান:** [অ্যাকাউন্ট তথ্য — ওভারভিউ](Account_Information.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
