# সিম্বল

> অ্যাকাউন্টে উপলব্ধ symbol-এর পূর্ণ তালিকা — নাম ও তাদের ইনডেক্স।

**API তথ্য:**

* **লো-লেভেল API:** `MT4Account.symbols(...)` (`package/MetaRpcMT4/mt4_account.py`-এ সংজ্ঞায়িত)
* **gRPC সার্ভিস:** `mt4_term_api.MarketInfo`
* **RPC:** `Symbols(SymbolsRequest) -> SymbolsReply`
* **Payload:** `SymbolsData`

## 💬 শুধু মূল বিষয়

* **এটি কী।** এই অ্যাকাউন্টে ব্রোকার যেসব ইনস্ট্রুমেন্ট দেয়, `(name, index)` জোড়া হিসেবে।
* **কেন দরকার।** রানটাইমে ট্রেডযোগ্য symbol খুঁজে নিতে এবং ব্যবহারকারীর ইনপুট যাচাই করতে।
* **কখন ব্যবহার করবেন।** স্টার্টআপে, symbol পিকার তৈরির সময়, অথবা অজানা নামে কোট নেওয়া/ট্রেড করার আগে।

---

## 🎯 উদ্দেশ্য

* ব্রোকার থেকে পূর্ণ symbol তালিকা
* ব্যবহারের আগে symbol নাম যাচাই
* অন্যান্য কলের জন্য লুকআপ তৈরি (নাম → ইনডেক্স)

---

## মেথড সিগনেচার

```python
async def symbols(
    self,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**রিকোয়েস্ট মেসেজ:**

```protobuf
message SymbolsRequest {
}
```

**Payload মেসেজ:**

```protobuf
message SymbolsData {
  repeated SymbolNameInfo SymbolNameInfos = 1;
}

message SymbolNameInfo {
  string symbol_name = 1;
  int32 symbol_index = 2;
}
```

---

## 🔽 ইনপুট

| প্যারামিটার | টাইপ | বিবরণ |
|-----------|------|-------------|
| `deadline` | datetime, ঐচ্ছিক | gRPC কলের পরম UTC ডেডলাইন। |
| `cancellation_event` | asyncio.Event, ঐচ্ছিক | রিকোয়েস্ট বাতিল করতে সেট করুন। |

---

## ⬆️ আউটপুট — `SymbolsData`

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `SymbolNameInfos` | `list[SymbolNameInfo]` | উপলব্ধ সব symbol |

প্রতিটি `SymbolNameInfo`:

| ফিল্ড | Python টাইপ | বিবরণ |
|-------|-------------|-------------|
| `symbol_name` | `str` | Symbol নাম (যেমন `"EURUSD"`) |
| `symbol_index` | `int` | ব্রোকার-নির্ধারিত ইনডেক্স |

---

## 🧩 নোট ও টিপস

* **ফিল্ডের নাম খেয়াল রাখুন।** পুনরাবৃত্ত ফিল্ডটি `SymbolNameInfos` (PascalCase) — `data.SymbolNameInfos`, `symbol_name_infos` নয়।
* **নামগুলো ব্রোকারের।** Symbol-এ সাফিক্স থাকতে পারে (`EURUSD.m`, `EURUSD-ECN`) — খালি `"EURUSD"` আছে ধরে নেবেন না; তালিকা দেখে নিন।
* **এটি ক্যাটালগ, নিয়ম নয়।** লট সীমা, digits ও ট্রেড মোডের জন্য [symbol_params_many](symbol_params_many.md) ব্যবহার করুন; দামের জন্য [quote](quote.md) ব্যবহার করুন।
* **Market Watch।** কিছু ব্রোকার কোট দেওয়ার আগে symbol নির্বাচিত থাকতে চায় — দেখুন [symbol_select](symbol_select.md)।

---

## 🔗 ব্যবহারের উদাহরণ

### ১) তালিকা ও গণনা

```python
async def list_symbols(account):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    print(f"{len(names)}টি symbol, যেমন {names[:8]}")
    return names
```

### ২) কোনো symbol আছে কি (সাফিক্সসহ)?

কাঙ্ক্ষিত symbol যাচাই করুন, ব্রোকার সাফিক্স সহ্য করে।

```python
async def resolve_symbol(account, wanted: str = "EURUSD"):
    data = await account.symbols()
    names = [s.symbol_name for s in data.SymbolNameInfos]
    if wanted in names:
        return wanted
    # বেস symbol দিয়ে শুরু হওয়া প্রথম নামে ফিরে যান
    matches = [n for n in names if n.startswith(wanted)]
    if matches:
        print(f"'{wanted}' পাওয়া যায়নি; '{matches[0]}' ব্যবহার করা হচ্ছে")
        return matches[0]
    raise ValueError(f"{wanted!r}-এর সাথে মিলে এমন কোনো symbol নেই")
```

### ৩) নাম → ইনডেক্স ম্যাপ

অন্যত্র পুনরায় ব্যবহারযোগ্য একটি লুকআপ তৈরি করুন।

```python
async def symbol_index_map(account) -> dict[str, int]:
    data = await account.symbols()
    return {s.symbol_name: s.symbol_index for s in data.SymbolNameInfos}
```

---

## ⚠️ সাধারণ ভুল

* **ভুল ফিল্ড নাম।** এটি `SymbolNameInfos` (বড় S, বহুবচন) — `AttributeError`-এর একটি সাধারণ উৎস।
* **সাফিক্স।** `"EURUSD"` হার্ড-কোড করবেন না; সাফিক্স ব্যবহার করা ব্রোকারে টিকে থাকতে আসল তালিকার সাথে মিলিয়ে নিন।
* **শুধু ক্যাটালগ।** এখানে দাম বা ট্রেডিং নিয়ম নেই — [quote](quote.md) / [symbol_params_many](symbol_params_many.md)-এর সাথে মিলিয়ে ব্যবহার করুন।

---

## 🧪 পরীক্ষার পরামর্শ

* **খালি নয়।** সংযুক্ত ডেমো অ্যাকাউন্টে `SymbolNameInfos`-এ অনেক এন্ট্রি থাকে এবং নামগুলো অনন্য।
* **রেজোলিউশন।** `resolve_symbol("EURUSD")` তালিকায় থাকা একটি আসল নাম ফেরত দেয়।
* **ম্যাপের অখণ্ডতা।** নাম→ইনডেক্স ম্যাপের দৈর্ঘ্য symbol তালিকার সমান (ডুপ্লিকেট নাম নেই)।

---

## 📚 আরও দেখুন

* [কোট](quote.md)
* [Symbol প্যারামিটার](symbol_params_many.md)
* [Symbol নির্বাচন (Market Watch)](symbol_select.md)

* **ফিরে যান:** [সিম্বল ও কোট — ওভারভিউ](Symbols_Quotes.Overview.md) · [MT4Account — প্রধান ওভারভিউ](../MT4Account.Master.Overview.md)
