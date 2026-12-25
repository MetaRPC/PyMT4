# টিক ভ্যালু ও সাইজ

> প্রতি symbol-এ টিক ভ্যালু, টিক সাইজ ও কন্ট্রাক্ট সাইজ — P/L ও ঝুঁকিভিত্তিক পজিশন সাইজিংয়ের ইনপুট।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.tick_value_with_size(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.AccountHelper`
* **RPC:** `TickValueWithSize(TickValueWithSizeRequest) -> TickValueWithSizeReply`
* **Payload:** `TickValueWithSizeData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** অনুরোধ করা প্রতিটি symbol-এর জন্য: এক টিকের টাকার মান, এক টিকের দামের সাইজ, এবং কন্ট্রাক্ট সাইজ (প্রতি লটে ইউনিট)।
* **কেন দরকার।** পিপকে টাকায় রূপান্তর করতে — প্রতি পিপে টাকা, P/L অনুমান, এবং ঝুঁকিভিত্তিক লট সাইজিং।
* **কখন ব্যবহার করবেন।** ডলার/শতাংশ ঝুঁকি থেকে পজিশন সাইজ হিসাব করার সময়, অথবা কোনো মুভের মূল্য নির্ধারণের সময়।

---

## 🎯 উদ্দেশ্য

* টিক ভ্যালু (১ লটের জন্য প্রতি টিকে টাকা)
* টিক সাইজ (এক টিকের দাম পরিবর্তন)
* কন্ট্রাক্ট সাইজ (প্রতি লটে ইউনিট)
* হালকা — সাইজিংয়ের জন্য শুধু যে সংখ্যাগুলো লাগে

---

## মেথড সিগনেচার

```python
async def tick_value_with_size(
    self,
    symbol_names: list[str],
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message TickValueWithSizeRequest {
  repeated string symbol_names = 1;
}
```

**Payload মেসেজ:**

```protobuf
message TickValueWithSizeData {
  repeated SymbolTickValueWithSizeInfo infos = 1;
}

message SymbolTickValueWithSizeInfo {
  int32 index = 1;
  string symbolName = 2;
  double TradeTickValue = 3;      // প্রতি টিকে টাকা, ১ লট
  double TradeTickSize = 4;       // প্রতি টিকে দাম পরিবর্তন
  double TradeContractSize = 5;   // প্রতি লটে ইউনিট
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbol_names` | `list[str]` | যেসব symbol জিজ্ঞাসা করবেন, যেমন `["EURUSD", "XAUUSD"]`। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `TickValueWithSizeData`

`infos` — `SymbolTickValueWithSizeInfo`-এর একটি তালিকা:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `symbolName` | `str` | Symbol (camelCase খেয়াল রাখুন) |
| `TradeTickValue` | `float` | এক টিকের টাকার মান, ১ লটের জন্য (ডিপোজিট মুদ্রায়) |
| `TradeTickSize` | `float` | এক টিকের দাম পরিবর্তন |
| `TradeContractSize` | `float` | প্রতি লটে ইউনিট |
| `index` | `int` | রিকোয়েস্টে অবস্থান |

---

## 🧩 নোট ও টিপস

* **এটি [symbol_params_many](symbol_params_many.md)-এর সাবসেট** যা সাইজিংয়ের জন্য লাগে — একসাথে কয়েকটি symbol-এর শুধু টিক/কন্ট্রাক্ট সংখ্যা লাগলে এটি ব্যবহার করুন।
* **প্রতি পিপে টাকা** = `TradeTickValue × (pip_size / TradeTickSize)`, যেখানে ৫/৩-ডিজিট FX-এ `pip_size` হলো ১০ × পয়েন্ট (`Point`/`Digits` নিন [symbol_params_many](symbol_params_many.md) থেকে)।
* **ফিল্ড নাম মিশ্র কেস।** `symbolName` camelCase; `TradeTickValue` / `TradeTickSize` / `TradeContractSize` PascalCase।
* **মান ১ লট প্রতি** অ্যাকাউন্টের ডিপোজিট মুদ্রায় — আপনার লট সাইজ দিয়ে গুণ করুন।
* **MT4Sugar এর ওপর তৈরি** `calc_lot_by_risk` / `calc_cash_risk`-এর জন্য।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) একটি বাস্কেটের টিক ভ্যালু

```python
async def tick_values(account, symbols: list[str]):
    data = await account.tick_value_with_size(symbols)
    for i in data.infos:
        print(f"{i.symbolName:<8} tick_value={i.TradeTickValue:.5f} "
              f"tick_size={i.TradeTickSize:.5f} contract={i.TradeContractSize:.0f}")
    return {i.symbolName: i for i in data.infos}
```

### ২) প্রতি পিপে টাকা

টিক ভ্যালুকে প্রতি-পিপ মানে রূপান্তর করুন (symbol-এর পিপ সাইজ লাগে)।

```python
async def money_per_pip(account, symbol: str, lots: float = 1.0) -> float:
    tv = (await account.tick_value_with_size([symbol])).infos[0]
    p  = (await account.symbol_params_many(symbol)).symbol_infos[0]
    pip_size = p.Point * (10 if p.Digits in (3, 5) else 1)
    value = tv.TradeTickValue * (pip_size / tv.TradeTickSize) * lots
    print(f"{symbol}: {lots} লটের জন্য প্রতি পিপে {value:.2f}")
    return value
```

### ৩) ঝুঁকিভিত্তিক লট সাইজ

পজিশন এমনভাবে সাইজ করুন যাতে স্টপ-লস হিট হলে নির্দিষ্ট পরিমাণ খরচ হয়।

```python
async def lot_for_risk(account, symbol: str, risk_amount: float, sl_pips: float) -> float:
    mpp = await money_per_pip(account, symbol, lots=1.0)   # ১ লটের প্রতি-পিপ
    if mpp <= 0 or sl_pips <= 0:
        return 0.0
    raw = risk_amount / (sl_pips * mpp)
    # ব্রোকারের ভলিউম ধাপে রাউন্ড করুন
    p = (await account.symbol_params_many(symbol)).symbol_infos[0]
    lots = max(p.VolumeMin, min(p.VolumeMax, round(raw / p.VolumeStep) * p.VolumeStep))
    print(f"ঝুঁকি {risk_amount:.2f} @ {sl_pips} পিপ SL -> {lots:.2f} লট")
    return round(lots, 2)
```

---

## ⚠️ সাধারণ ভুল

* **মিশ্র-কেস ফিল্ড।** `symbolName` (camelCase) কিন্তু `TradeTickValue` (PascalCase) — হুবহু মিলিয়ে নিন।
* **১ লট প্রতি।** লট সাইজ দিয়ে স্কেল করতে ভুলবেন না; কাঁচা মান এক লট ধরে নেয়।
* **পিপ বনাম টিক।** টিক ≠ পিপ। symbol-এর পিপ সাইজ দিয়ে রূপান্তর করুন ([symbol_params_many](symbol_params_many.md) থেকে `Point`/`Digits`)।
* **ডিপোজিট মুদ্রা।** `TradeTickValue` ইতিমধ্যে আপনার অ্যাকাউন্ট মুদ্রায় — FX রূপান্তর লাগে না।

---

## 🧪 পরীক্ষার পরামর্শ

* **পরিচিত symbol।** USD অ্যাকাউন্টে EURUSD-এর জন্য, 0.00001 টিক সাইজে ১ লটে `TradeTickValue` ≈ 1.0।
* **ব্যাচ।** ৩টি symbol অনুরোধ করলে সর্বোচ্চ ৩টি `infos` ফেরত আসে; `symbolName` দিয়ে মিলান।
* **সাইজিং যাচাই।** EURUSD-এ `lot_for_risk(risk=50, sl_pips=50)` প্রায় ০.১০ লট ফেরত দেয় (≈ $1/পিপ) — আসল টিক ভ্যালু অনুযায়ী সমন্বয় করুন।

---

## 📚 আরও দেখুন

* [Symbol প্যারামিটার](symbol_params_many.md)
* [সিম্বল](symbols.md)
* [অ্যাকাউন্ট সারাংশ](../1. Account_Information/account_summary.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
