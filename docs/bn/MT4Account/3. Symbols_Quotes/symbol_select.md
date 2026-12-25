# Symbol নির্বাচন (Market Watch)

> Market Watch-এ একটি symbol যোগ করুন, অথবা সেখান থেকে সরান।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.symbol_select(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.MarketInfo`
* **RPC:** `SymbolSelect(SymbolSelectRequest) -> SymbolSelectReply`
* **Payload:** `SymbolSelectData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** টার্মিনালের Market Watch-এ একটি symbol টগল করুন (নির্বাচন = যোগ, নির্বাচন বাতিল = সরানো)।
* **কেন দরকার।** কিছু ব্রোকার symbol নির্বাচিত না হওয়া পর্যন্ত কোট দেয় না বা ট্রেড করতে দেয় না।
* **কখন ব্যবহার করবেন।** এমন symbol-এ কোট নেওয়া/ট্রেড করার আগে যা এখনও Market Watch-এ নাও থাকতে পারে।

---

## 🎯 উদ্দেশ্য

* Market Watch-এ একটি symbol যোগ করা
* Market Watch থেকে একটি symbol সরানো
* `success` দিয়ে অপারেশন নিশ্চিত করা

---

## মেথড সিগনেচার

```python
async def symbol_select(
    self,
    symbol: str,
    select: bool = True,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message SymbolSelectRequest {
  string symbol = 1;
  bool select = 2;     // True = Market Watch-এ যোগ, False = সরানো
}
```

**Payload মেসেজ:**

```protobuf
message SymbolSelectData {
  bool success = 1;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `symbol` | `str` | Symbol নাম। |
| `select` | `bool` | Market Watch-এ যোগ করতে `True`, সরাতে `False`। ডিফল্ট `True`। |
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `SymbolSelectData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `success` | `bool` | নির্বাচন/নির্বাচন বাতিল প্রয়োগ হলে True |

---

## 🧩 নোট ও টিপস

* **কোট/ট্রেডের আগে নির্বাচন করুন** যেসব symbol Market Watch-এ নেই — কিছু ব্রোকার অনির্বাচিত symbol-এর ডেটা/অর্ডার প্রত্যাখ্যান করে।
* **গোছাতে নির্বাচন বাতিল করুন** (`select=False`), তবে যে symbol-এ এখনও খোলা অর্ডার বা সক্রিয় সাবস্ক্রিপশন আছে সেটি সরাবেন না।
* **প্রায় আইডেমপোটেন্ট।** ইতিমধ্যে নির্বাচিত symbol নির্বাচন করলে শুধু `success=True` ফেরত আসে।
* **আগে নাম যাচাই করুন** [symbols](symbols.md) দিয়ে — অস্তিত্বহীন symbol নির্বাচন ব্যর্থ হয়।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) একটি symbol ব্যবহারের জন্য প্রস্তুত কিনা নিশ্চিত করুন

অপরিচিত symbol-এ কোট/ট্রেডের আগে কল করার একটি হেলপার।

```python
async def ensure_selected(account, symbol: str) -> bool:
    res = await account.symbol_select(symbol, True)
    if not res.success:
        print(f"{symbol} নির্বাচন করা যায়নি")
    return res.success

# ব্যবহার:
# if await ensure_selected(account, "XAUUSD"):
#     q = await account.quote("XAUUSD")
```

### ২) যোগ করে তারপর সরান

```python
async def temp_select(account, symbol: str):
    await account.symbol_select(symbol, True)
    q = await account.quote(symbol)
    print(f"{symbol}: bid={q.bid} ask={q.ask}")
    await account.symbol_select(symbol, False)   # গুছিয়ে নিন
```

### ৩) একটি ওয়াচলিস্ট প্রস্তুত করুন

স্ট্র্যাটেজির যা যা দরকার, আগে থেকেই সব নির্বাচন করুন।

```python
async def prepare_watchlist(account, symbols: list[str]):
    ok = {}
    for s in symbols:
        ok[s] = (await account.symbol_select(s, True)).success
    missing = [s for s, good in ok.items() if not good]
    if missing:
        print("নির্বাচন ব্যর্থ:", missing)
    return ok
```

---

## ⚠️ সাধারণ ভুল

* **অবৈধ symbol।** অ্যাকাউন্টে নেই এমন নাম নির্বাচন ব্যর্থ হয় (বা এক্সেপশন তোলে) — আগে [symbols](symbols.md)-এর সাথে মিলিয়ে নিন।
* **সক্রিয় symbol নির্বাচন বাতিল করবেন না।** খোলা অর্ডার বা লাইভ স্ট্রিমসহ symbol সরালে সেগুলো বিঘ্নিত হতে পারে।
* **নির্বাচন ≠ ডেটার নিশ্চয়তা।** `success=True` মানে এটি Market Watch-এ আছে; প্রথম কোট পূরণ হতে এক মুহূর্ত দেরি হতে পারে।

---

## 🧪 পরীক্ষার পরামর্শ

* **বৈধ symbol নির্বাচন।** `success=True` ফেরত দেয়; পরের [quote](quote.md) কাজ করে।
* **নির্বাচন বাতিল।** নির্বাচিত symbol-এর জন্য `select=False` `success=True` ফেরত দেয়।
* **অবৈধ নাম।** ভুয়া symbol `success=False` ফেরত দেয় অথবা `ApiExceptionMT4` তোলে।

---

## 📚 আরও দেখুন

* [সিম্বল](symbols.md)
* [কোট](quote.md)
* [Symbol প্যারামিটার](symbol_params_many.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
