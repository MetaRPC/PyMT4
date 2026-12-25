# 🗺️ PyMT4 প্রজেক্ট মানচিত্র

> পুরো প্রজেক্ট একটি টীকাযুক্ত ট্রি হিসেবে, লিংকসহ। **লিংকগুলো সেকশনের *ওভারভিউ*-তে যায়, কখনো আলাদা method পাতায় নয়** — method-এ নামতে একটি ওভারভিউ খুলুন।

---

## 🧱 তিনটি স্তর

PyMT4 তিনটি আলাদা স্তরে তৈরি। আপনার কোড যেকোনো স্তর থেকে ঢুকতে পারে।

| স্তর | সোর্স | এটি কী করে | ওভারভিউ |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service-এর ওপর সুবিধা: পিপ-ভিত্তিক SL/TP, ঝুঁকিভিত্তিক সাইজিং, দাম/ভলিউম নরমালাইজেশন, ট্রেইলিং/ব্রেকইভেন, ব্যাচ ক্লোজ/ক্যানসেল, ওয়াচার। | [MT4Sugar ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | টাইপযুক্ত facade: সহজ সিগনেচার (স্ট্রিং timeframe, mask, sort), আনপ্যাক করা Python ডেটা (raw proto নেই)। বেশিরভাগ কোড এটিই ব্যবহার করে। | [MT4Service ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | লো-লেভেল gRPC: proto request/reply, সংযোগ/সেশন, স্বয়ংক্রিয় পুনঃসংযোগ, স্ট্রিমিং। বাকি সবকিছু এর ওপর তৈরি। | [MT4Account ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
আপনার কোড  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 রিপোজিটরি ট্রি

- **`PyMT4/`** — রিপো রুট (SDK স্তর + চালানো যায় এমন ডেমো প্রজেক্ট)
  - **`app/`** — মিড/হাই-লেভেল স্তর
    - `MT4Service.py` — **স্তর ২** সোর্স → [MT4Service ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **স্তর ৩** সোর্স → [MT4Sugar ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (ডোমেইন এক্সেপশন), `rate_limit.py`
  - **`package/MetaRpcMT4/`** — লো-লেভেল gRPC স্তর (ভেন্ডরড)
    - `mt4_account.py` — **স্তর ১** সোর্স → [MT4Account ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — তৈরি করা gRPC / protobuf stub (raw চুক্তি)
  - **`Strategy/`** — স্ট্র্যাটেজি লাইব্রেরি (অর্কেস্ট্রেটর উদাহরণ ইমপোর্ট করে)
    - **`orchestrator/`** — পাঁচটি অর্কেস্ট্রেটর → [Strategies ওভারভিউ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — স্ট্র্যাটেজি ও ঝুঁকি প্রিসেট
  - **`examples/`** — চালানো যায় এমন ডেমো (নম্বরযুক্ত মেনু), `main.py` থেকে চালু হয়
    - `main.py` — ইন্টারঅ্যাকটিভ মেনু / CLI রানার → [শুরু করার নির্দেশিকা](GETTING_STARTED.md)
    - **`0_common/`** — শেয়ার্ড হেল্পার (`demo_helpers.py`, `progress_bar.py`) + `settings.json` (আপনার MT4 ক্রেডেনশিয়াল) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies ওভারভিউ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [ইউজার কোড স্যান্ডবক্স](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — এই ডকুমেন্টেশন সাইট (নিচের মানচিত্র দেখুন)
  - `mkdocs.yml` — ডকস সাইট কনফিগ · `.github/workflows/` — CI

---

## 📚 ডকুমেন্টেশন ট্রি

- **`docs/`**
  - [হোম](../index.md) — ল্যান্ডিং পেজ
  - **`All_Guides/`** — নির্দেশিকাগুলো (শুরু করার নির্দেশিকা, আপনার প্রথম প্রজেক্ট, শব্দকোষ, Sync বনাম Async, gRPC স্ট্রিমিং, ENUM, রিটার্ন কোড, …); বাম নেভ বা [ডকস সাইট](https://metarpc.github.io/PyMT4/)-এ ব্রাউজ করুন
  - **`MT4Account/`** — লো-লেভেল gRPC ডকস → [ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(ভিতরে প্রতি-method পাতা)*
  - **`MT4Service/`** — টাইপযুক্ত facade ডকস → [ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(ভিতরে প্রতি-গ্রুপ পাতা)*
  - **`MT4Sugar/`** — সুবিধাজনক API ডকস → [ওভারভিউ](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(ভিতরে প্রতি-গ্রুপ পাতা)*
  - **`Strategies/`** — অর্কেস্ট্রেটর → [ওভারভিউ](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(ভিতরে প্রতি-স্ট্র্যাটেজি পাতা)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — অ্যাসেট ও থিম

> `MT4Account/`, `MT4Service/`, `MT4Sugar/` এবং `Strategies/` ফোল্ডারে বিস্তারিত পাতা থাকে। নকশা অনুযায়ী এই মানচিত্র শুধু তাদের **ওভারভিউ**-তে লিংক করে — প্রতিটি ওভারভিউ নিজের পাতাগুলোর সূচি।

---

## 🎯 কোন স্তর ব্যবহার করবেন?

- **বেশিরভাগ ট্রেডিং অ্যাপ → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)।** পিপ-ভিত্তিক SL/TP, ঝুঁকি সাইজিং ও স্বয়ংক্রিয় নরমালাইজেশন আপনাকে অফ-কোট ও অবৈধ-ভলিউম রিজেকশন থেকে রক্ষা করে।
- **কাস্টম এক্সিকিউশন → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)।** নিজের সাইজিং/নরমালাইজেশন নিজে পরিচালনা করলে টাইপযুক্ত কল।
- **প্রোটোকল-স্তরের নিয়ন্ত্রণ → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)।** raw proto স্ট্রাকচার ও স্ট্রিম।
