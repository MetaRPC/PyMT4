# সিঙ্ক্রোনাস বনাম অ্যাসিঙ্ক্রোনাস Method — কখন কোনটি ব্যবহার করবেন (Python)

> PyMT4-এর এক্সিকিউশন মডেল বোঝা: এটি **async-first**, এবং স্ক্রিপ্ট, নোটবুক ও বট থেকে কীভাবে চালাবেন।

---

## 🎯 সংক্ষেপে

**PyMT4 শুরু থেকে শেষ পর্যন্ত অ্যাসিঙ্ক্রোনাস।** `MT4Account`,
`MT4Service` এবং `MT4Sugar`-এর প্রতিটি নেটওয়ার্ক method একটি `async def` এবং
asyncio ইভেন্ট লুপের ভিতরে `await` করতে হয়। এখানে **ব্লকিং সিঙ্ক্রোনাস নেটওয়ার্ক wrapper নেই** — একমাত্র
নন-async সদস্যগুলো ছোট লোকাল হেল্পার (কনফিগ সেটার যেমন `set_defaults`,
অভ্যন্তরীণ হিসাব যেমন `breakeven_price`)।

তাই PyMT4-এ "sync বনাম async" আসলে দুটি ব্যবহারিক প্রশ্ন:

1. **ইভেন্ট লুপ কীভাবে চালাব?** — স্ক্রিপ্টে `asyncio.run(...)`, নোটবুকে সরাসরি `await`
   (Jupyter/IPython ইতিমধ্যে একটি লুপ চালায়)।
2. **ক্রমিক নাকি সমবর্তী?** — সাধারণ `await` কল একটার পর একটা চলে;
   `asyncio.gather` এবং `async for` স্ট্রিম কাজ সমবর্তীভাবে চালায়।

---

## 🧭 একটি প্যাটার্ন বেছে নেওয়া

| দিক | ক্রমিক `await` | সমবর্তী (`gather` / স্ট্রিমিং) |
|--------|--------------------|-----------------------------------|
| **থ্রেড ব্লকিং** | নন-ব্লকিং (await লুপ ছেড়ে দেয়) | নন-ব্লকিং |
| **থ্রুপুট** | একবারে একটি অপারেশন | অনেক অপারেশন / ইভেন্ট চলমান |
| **রিয়েল-টাইম ডেটা** | ⚠️ ধারাবাহিক স্ট্রিমের জন্য আদর্শ নয় | ✅ টিক ও ট্রেড স্ট্রিমের জন্য উপযুক্ত |
| **সরলতা** | সবচেয়ে সহজ, রৈখিকভাবে পড়া যায় | ক্রম/বাতিল নিয়ে সতর্কতা লাগে |
| **ব্যবহার** | স্ক্রিপ্ট, নোটবুক, এককালীন কাজ | বট, মাল্টি-সিম্বল ট্রেডিং, সার্ভিস |

---

## ▶️ স্ক্রিপ্ট থেকে চালানো

লুপ শুরু করতে `asyncio.run()` ব্যবহার করুন, তারপর ভিতরে `await` করুন:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"ব্যালেন্স: {summary.account_balance}, ইকুইটি: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 নোটবুক থেকে চালানো (Jupyter / IPython)

নোটবুক ইতিমধ্যে একটি ইভেন্ট লুপ চালায়, তাই আপনি সরাসরি `await` করেন — `asyncio.run()`
কল **করবেন না** (এতে "event loop is already running" ত্রুটি হবে):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 সমবর্তিতার প্যাটার্ন

### 1. মার্কেট ডেটা স্ট্রিমিং

টিক ক্রমাগত আসে। `async for` দিয়ে সেগুলো গ্রহণ করুন যাতে আপনার লুপ কখনো ব্লক না হয়:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

বাতিল ও ক্লিনআপের জন্য [gRPC স্ট্রিম ব্যবস্থাপনা](GRPC_STREAM_MANAGEMENT.md) দেখুন।

### 2. সিম্বল জুড়ে সমবর্তী রিকোয়েস্ট

স্বাধীন কলগুলো একটার পর একটা await না করে `asyncio.gather` দিয়ে একই সময়ে চালান:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 সারাংশ

- নেটওয়ার্ক স্পর্শ করে এমন সবকিছু `async` — সবসময় `await` করুন।
- **স্ক্রিপ্টে**, কোড `async def`-এ মুড়ে `asyncio.run()` দিয়ে চালু করুন।
- **নোটবুকে**, সরাসরি `await` করুন (লুপ ইতিমধ্যে আছে)।
- সমবর্তিতা বা লাইভ স্ট্রিম লাগলে `asyncio.gather` এবং `async for` ব্যবহার করুন।
