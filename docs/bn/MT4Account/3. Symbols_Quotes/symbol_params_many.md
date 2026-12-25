# Symbol প্যারামিটার

> প্রতি-symbol নিয়মপুস্তক: digits, লট সীমা, স্টপস লেভেল, টিক ভ্যালু, ট্রেড মোড ও আরও অনেক কিছু — একটি symbol বা সবগুলোর জন্য।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.symbol_params_many(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.AccountHelper`
* **RPC:** `SymbolParamsMany(SymbolParamsManyRequest) -> SymbolParamsManyReply`
* **Payload:** `SymbolParamsManyData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** symbol-এর ট্রেডিং স্পেসিফিকেশন — অর্ডার সাইজ, রাউন্ড ও যাচাই করতে যে সংখ্যাগুলো লাগে।
* **কেন দরকার।** ভলিউম/দাম নর্মালাইজ করতে, ব্রোকারের ন্যূনতম স্টপ দূরত্ব মানতে, এবং প্রতি পিপের টাকা হিসাব করতে।
* **কখন ব্যবহার করবেন।** অর্ডার সাইজ করা বা পাঠানোর আগে; ফলাফল ক্যাশ করুন এবং মাঝে মাঝে রিফ্রেশ করুন।

---

## 🎯 উদ্দেশ্য

* ভলিউম min / max / step / limit
* Digits ও পয়েন্ট সাইজ (নির্ভুলতা)
* স্টপস ও ফ্রিজ লেভেল (ন্যূনতম SL/TP দূরত্ব)
* টিক ভ্যালু / টিক সাইজ / কন্ট্রাক্ট সাইজ (P/L হিসাব)
* ট্রেড মোড, এক্সিকিউশন মোড, মার্জিন ক্যাল্ক মোড
* সোয়াপ, মার্জিন, বেস/প্রফিট/মার্জিন মুদ্রা

---

## মেথড সিগনেচার

```python
async def symbol_params_many(
    self,
    symbol_name: Optional[str] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message SymbolParamsManyRequest {
  string symbol_name = 1;   // একটি symbol; সবগুলোর জন্য বাদ দিন/খালি রাখুন
}
```

**Payload মেসেজ:**

```protobuf
message SymbolParamsManyData {
  repeated SymbolParamsManyInfo symbol_infos = 1;
}
```

`SymbolParamsManyInfo`-এ ৬৭টি ফিল্ড আছে; ট্রেডিং-সম্পর্কিতগুলো নিচে।

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbol_name` | str, ঐচ্ছিক | একটি symbol-এ সীমাবদ্ধ করুন; সব symbol-এর জন্য বাদ দিন। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `SymbolParamsManyData`

`symbol_infos` — `SymbolParamsManyInfo`-এর একটি তালিকা। মূল ফিল্ড (PascalCase নাম খেয়াল রাখুন):

**পরিচয় ও নির্ভুলতা**

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `SymbolName` | `str` | Symbol নাম |
| `Digits` | `int` | দামের দশমিক স্থান |
| `Point` | `float` | পয়েন্ট সাইজ (যেমন 0.00001) |
| `SymDescription` | `str` | মানুষের পড়ার মতো বিবরণ |
| `Path` | `str` | Market Watch পাথ/ক্যাটাগরি |

**ভলিউম (লট)**

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `VolumeMin` / `VolumeMax` | `float` | প্রতি অর্ডারে ন্যূনতম / সর্বোচ্চ লট |
| `VolumeStep` | `float` | লট বৃদ্ধির ধাপ |
| `VolumeLimit` | `float` | প্রতি symbol-এ সর্বোচ্চ মোট ভলিউম (0 = কোনো সীমা নেই) |

**ট্রেড নিয়ম**

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `TradeStopsLevel` | `int` | দাম থেকে SL/TP-এর ন্যূনতম দূরত্ব (পয়েন্ট) |
| `TradeFreezeLevel` | `int` | দামের কাছে ফ্রিজ দূরত্ব (পয়েন্ট) |
| `TradeMode` | `SP_ENUM_SYMBOL_TRADE_MODE` | কী অনুমোদিত (পূর্ণ / শুধু লং / …) |
| `TradeExeMode` | `SP_ENUM_SYMBOL_TRADE_EXECUTION` | এক্সিকিউশন মডেল |
| `TradeCalcMode` | `SP_ENUM_TRADE_CALC_MODE` | মার্জিন হিসাবের মোড |

**P/L ও খরচের হিসাব**

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `TradeTickValue` | `float` | ১ লটের জন্য প্রতি টিকে টাকা |
| `TradeTickSize` | `float` | এক টিকের দাম পরিবর্তন |
| `TradeContractSize` | `float` | প্রতি লটে ইউনিট |
| `SwapLong` / `SwapShort` | `float` | সোয়াপ রেট |
| `MarginInitial` | `float` | প্রতি লটে প্রাথমিক মার্জিন |
| `CurrencyBase` / `CurrencyProfit` / `CurrencyMargin` | `str` | Symbol-এর মুদ্রা |

**দাম** (`Bid`, `BidHigh`, `BidLow`, `AskHigh`, `AskLow`, `SessionOpen`, `SessionClose`, …) সুবিধার জন্যও উপস্থিত।

---

## 🧱 সম্পর্কিত enum (proto থেকে)

### `SP_ENUM_SYMBOL_TRADE_MODE` — ফিল্ড `TradeMode`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `SYMBOL_TRADE_MODE_DISABLED` | 0 | ট্রেডিং নিষ্ক্রিয় |
| `SYMBOL_TRADE_MODE_LONGONLY` | 1 | শুধু লং |
| `SYMBOL_TRADE_MODE_SHORTONLY` | 2 | শুধু শর্ট |
| `SYMBOL_TRADE_MODE_CLOSEONLY` | 3 | শুধু ক্লোজ |
| `SYMBOL_TRADE_MODE_FULL` | 4 | পূর্ণ অ্যাক্সেস |

### `SP_ENUM_SYMBOL_TRADE_EXECUTION` — ফিল্ড `TradeExeMode`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `SYMBOL_TRADE_EXECUTION_REQUEST` | 0 | রিকোয়েস্ট এক্সিকিউশন |
| `SYMBOL_TRADE_EXECUTION_INSTANT` | 1 | ইনস্ট্যান্ট এক্সিকিউশন |
| `SYMBOL_TRADE_EXECUTION_MARKET` | 2 | মার্কেট এক্সিকিউশন |
| `SYMBOL_TRADE_EXECUTION_EXCHANGE` | 3 | এক্সচেঞ্জ এক্সিকিউশন |

### `SP_ENUM_TRADE_CALC_MODE` — ফিল্ড `TradeCalcMode`

| কনস্ট্যান্ট | মান | অর্থ |
|----------|-------|---------|
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FOREX` | 0 | Forex মার্জিন হিসাব |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_FUTURES` | 1 | Futures মার্জিন হিসাব |
| `SYMBOL_TRADE_MARGINE_CALC_MODE_CFD` | 2 | CFD মার্জিন হিসাব |

> অ্যাক্সেস করুন `account_helper_pb2.SP_ENUM_SYMBOL_TRADE_MODE.SYMBOL_TRADE_MODE_FULL` ইত্যাদি দিয়ে।

---

## 🧩 নোট ও টিপস

* **PascalCase ফিল্ড নাম।** বেশিরভাগ ফিল্ড `Digits`, `Point`, `VolumeMin`, `TradeMode` — বড় হাতের অক্ষরে, API-এর অন্যত্র snake_case-এর থেকে আলাদা।
* **স্টপস লেভেল পয়েন্টে, পিপে নয়।** `TradeStopsLevel` হলো পয়েন্টে ন্যূনতম SL/TP দূরত্ব — `Point` দিয়ে রূপান্তর করুন (এবং মনে রাখুন ৫-ডিজিট symbol-এ ১ পিপ = ১০ পয়েন্ট)।
* **নর্মালাইজেশনের উৎস এটি।** `VolumeMin/Max/Step` লট রাউন্ড করে; `Digits`/`Point` দাম রাউন্ড করে। MT4Sugar-এর `normalize_lot` / `normalize_price` এগুলোর ওপর তৈরি।
* **একটি বা সব অনুরোধ করুন।** একটি symbol-এর জন্য `symbol_name` পাস করুন; পুরো টেবিল আনতে এটি বাদ দিন (বড় হতে পারে)।
* **ক্যাশ করুন।** এগুলো ইন্ট্রাডেতে খুব কম বদলায় — একবার এনে পুনরায় ব্যবহার করুন, মাঝে মাঝে রিফ্রেশ করুন।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) ব্রোকারের নিয়মে একটি লট নর্মালাইজ করুন

যেকোনো কাঙ্ক্ষিত ভলিউম সঠিক ধাপে অনুমোদিত `[min, max]` রেঞ্জে রাউন্ড করুন।

```python
async def normalize_lot(account, symbol: str, lots: float) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    step, lo, hi = info.VolumeStep, info.VolumeMin, info.VolumeMax
    lots = max(lo, min(hi, lots))
    steps = round(lots / step)
    return round(steps * step, 8)

# normalize_lot(account, "EURUSD", 0.0234) -> 0.02
```

### ২) আমার SL কি দাম থেকে যথেষ্ট দূরে?

অর্ডার পাঠানোর আগে `TradeStopsLevel`-এর বিপরীতে স্টপ দূরত্ব যাচাই করুন।

```python
async def sl_distance_ok(account, symbol: str, sl_distance_price: float) -> bool:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    min_distance = info.TradeStopsLevel * info.Point
    if sl_distance_price < min_distance:
        print(f"SL খুব কাছে: {sl_distance_price:.5f} < ন্যূনতম {min_distance:.5f}")
        return False
    return True
```

### ৩) এক লটের জন্য প্রতি পিপে টাকা

ঝুঁকি অনুযায়ী সাইজ করতে এক পিপের P/L মান হিসাব করুন।

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    info = (await account.symbol_params_many(symbol)).symbol_infos[0]
    # ৫/৩-ডিজিট symbol-এ পিপ = ১০ পয়েন্ট, অন্যথায় ১ পয়েন্ট
    pip_points = 10 if info.Digits in (3, 5) else 1
    value = info.TradeTickValue * (pip_points * info.Point / info.TradeTickSize) * lots
    print(f"{symbol}: {lots} লটের জন্য প্রতি পিপে ~{value:.2f} {info.CurrencyProfit}")
    return value
```

---

## ⚠️ সাধারণ ভুল

* **PascalCase, snake_case নয়।** `info.VolumeMin`, `info.volume_min` নয় — সহজেই `AttributeError`।
* **পয়েন্ট বনাম পিপ।** `TradeStopsLevel`, `TradeFreezeLevel` ও `Point` পয়েন্টে; পিপ-ভিত্তিক SL/TP-এর সাথে তুলনার আগে পিপে রূপান্তর করুন।
* **`TradeStopsLevel` ০ হতে পারে।** কিছু ব্রোকার ০ রিপোর্ট করে (কোনো ন্যূনতম নেই) — তখন SL/TP যেকোনো জায়গায় থাকতে পারে, তবু `Digits`-এ নর্মালাইজ করুন।
* **"সব"-এর জন্য বড় payload।** `symbol_name` বাদ দিলে প্রতিটি symbol ফেরত আসে — শুধু একটি লাগলে একটিই অনুরোধ করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **একটি symbol।** `symbol_params_many("EURUSD").symbol_infos`-এ `SymbolName == "EURUSD"` সহ একটি এন্ট্রি থাকে।
* **নর্মালাইজেশন।** `normalize_lot(..., 0.0234)` `[VolumeMin, VolumeMax]`-এর মধ্যে `VolumeStep`-এর গুণিতক ফেরত দেয়।
* **সব symbol।** `symbol_name` বাদ দিলে অনেক এন্ট্রি ফেরত আসে; প্রতিটিতে ধনাত্মক `Digits` ও `VolumeStep` থাকে।

---

## 📚 আরও দেখুন

* [টিক ভ্যালু ও সাইজ](tick_value_with_size.md)
* [সিম্বল](symbols.md)
* [কোট](quote.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
