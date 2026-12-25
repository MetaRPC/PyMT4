# ১০ মিনিটে আপনার প্রথম প্রজেক্ট (Python)

> **হাতে-কলমে দ্রুত শুরু** — শূন্য থেকে MetaTrader 4 ও PyMT4 দিয়ে একটি কাজ করা ট্রেডিং প্রজেক্ট তৈরি করুন।

---

## ধাপ ০: আপনার API কী নিন

MetaRPC এন্ডপয়েন্টে (`mt4.mrpc.pro:443`) সংযোগ করতে আপনার API কী নিন:
1. [https://mrpc.pro/signup](https://mrpc.pro/signup)-এ বিনামূল্যে নিবন্ধন করুন।
2. [https://mrpc.pro/my](https://mrpc.pro/my)-এ আপনার ড্যাশবোর্ডে API টোকেন তৈরি করুন।
3. আপনার এনভায়রনমেন্ট বা সংযোগ কনফিগে টোকেন সেট করুন।

---

## ধাপ ১: আপনার প্রজেক্ট তৈরি করুন

আপনার ট্রেডিং বটের জন্য একটি নতুন ডিরেক্টরি তৈরি করুন:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

প্যাকেজ ইনস্টল করুন:

```bash
pip install MetaRpcMT4
```

---

## ধাপ ২: আপনার ট্রেডিং কোড লিখুন

`main.py` তৈরি করুন এবং নিচের পূর্ণ প্রোগ্রামটি পেস্ট করুন:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect-এ Session ID তৈরি ও প্রমাণীকরণ স্বয়ংক্রিয়ভাবে হয়
    account = MT4Account(
        user=12345678,            # আপনার MT4 লগইন
        password="your_password",   # আপনার MT4 পাসওয়ার্ড
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # অথবা mrpc.pro/my থেকে আপনার কী
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # আপনার ব্রোকারের MT4 সার্ভারের নাম
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"ব্যালেন্স: {summary.account_balance}, ইকুইটি: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## ধাপ ৩: প্রোগ্রাম চালান

আপনার অ্যাপ্লিকেশন চালান:

```bash
python main.py
```

প্রত্যাশিত আউটপুট (মান আপনার অ্যাকাউন্টের ওপর নির্ভর করে):

```text
ব্যালেন্স: 10000.00, ইকুইটি: 10000.00
```

---

## 🚀 পরবর্তী ধাপ

অভিনন্দন! আপনি MetaTrader 4-এর সঙ্গে সরাসরি gRPC সংযোগ সফলভাবে স্থাপন করেছেন। এরপর:
- লাইভ টিক শুনতে **[gRPC স্ট্রিমিং](GRPC_STREAM_MANAGEMENT.md)** দেখুন।
- ১৮টি মূল টার্মিনাল method-এর জন্য **[API রেফারেন্স](../MT4Account/MT4Account.Master.Overview.md)** দেখুন।
- **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**-এ হাই-লেভেল ঝুঁকি ব্যবস্থাপনা ও স্বয়ংক্রিয় নরমালাইজেশন সম্পর্কে জানুন।
