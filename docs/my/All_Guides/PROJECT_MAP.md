# 🗺️ PyMT4 Project မြေပုံ

> project တစ်ခုလုံးကို မှတ်ချက်ပါသော tree တစ်ခုအဖြစ် လင့်ခ်များနှင့် ဖော်ပြထားသည်။ **လင့်ခ်များသည် အပိုင်း *အကျဉ်းချုပ်* များသို့သာ ညွှန်ပြီး method စာမျက်နှာ တစ်ခုချင်းသို့ မညွှန်ပါ** — method များကို ဆက်လက်ကြည့်ရန် အကျဉ်းချုပ်ကို ဖွင့်ပါ။

---

## 🧱 အလွှာသုံးခု

PyMT4 ကို တစ်ခုနှင့်တစ်ခု ခွဲထားသော အလွှာသုံးခုဖြင့် တည်ဆောက်ထားသည်။ သင့် code သည် မည်သည့်အဆင့်မှမဆို ဝင်ရောက်နိုင်သည်။

| အလွှာ | မူရင်း | လုပ်ဆောင်ချက် | အကျဉ်းချုပ် |
| ----- | ------ | ------------ | -------- |
| **3 · MT4Sugar** | `app/MT4Sugar.py` | Service အပေါ်ရှိ အဆင်ပြေမှု: pip အခြေခံ SL/TP၊ risk အခြေခံ sizing၊ ဈေးနှုန်း/volume normalization၊ trailing/breakeven၊ အစုလိုက် close/cancel၊ watcher များ။ | [MT4Sugar အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) |
| **2 · MT4Service** | `app/MT4Service.py` | Type ပါသော facade: ရင်းနှီးသော signature များ (string timeframe၊ mask၊ sort)၊ unpack လုပ်ပြီးသော Python data (raw proto မရှိ)။ code အများစုက ဤအလွှာကို သုံးသည်။ | [MT4Service အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) |
| **1 · MT4Account** | `package/MetaRpcMT4/mt4_account.py` | အောက်ခြေအလွှာ gRPC: proto request/reply၊ ချိတ်ဆက်/session၊ auto-reconnect၊ streaming။ အခြားအားလုံးသည် ဤအလွှာပေါ်တွင် တည်ဆောက်သည်။ | [MT4Account အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) |

```
သင့် code  →  MT4Sugar  →  MT4Service  →  MT4Account  →  gRPC  →  MetaRPC gateway → MT4 terminal
```

---

## 🌳 Repository tree

- **`PyMT4/`** — repo root (SDK အလွှာများ + run နိုင်သော demo project)
  - **`app/`** — အလယ်အလွှာ / အပေါ်အလွှာ
    - `MT4Service.py` — **အလွှာ 2** မူရင်း → [MT4Service အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - `MT4Sugar.py` — **အလွှာ 3** မူရင်း → [MT4Sugar အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`Helper/`** — `errors.py` (domain exception များ)၊ `rate_limit.py`
  - **`package/MetaRpcMT4/`** — အောက်ခြေအလွှာ gRPC အလွှာ (vendored)
    - `mt4_account.py` — **အလွှာ 1** မူရင်း → [MT4Account အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - `*_pb2.py` / `*_pb2_grpc.py` — ထုတ်လုပ်ထားသော gRPC / protobuf stub များ (raw contract)
  - **`Strategy/`** — strategy library (orchestrator ဥပမာများက import လုပ်သည်)
    - **`orchestrator/`** — orchestrator ငါးခု → [Strategies အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`presets/`** — strategy နှင့် risk preset များ
  - **`examples/`** — run နိုင်သော demo များ (နံပါတ်တပ် menu)၊ `main.py` မှ စတင်သည်
    - `main.py` — အပြန်အလှန် menu / CLI runner → [စတင်အသုံးပြုခြင်း](GETTING_STARTED.md)
    - **`0_common/`** — မျှသုံး helper များ (`demo_helpers.py`၊ `progress_bar.py`) + `settings.json` (သင့် MT4 credentials) · protobuf inspector (18) → [Protobuf Inspector](PROTOBUF_INSPECTOR_GUIDE.md)
    - **`1_lowlevel/`** — `01`–`03` → [MT4Account အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/)
    - **`2_service/`** — `04` → [MT4Service အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/)
    - **`3_sugar/`** — `06`–`08` → [MT4Sugar အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/)
    - **`4_orchestrators/`** — `11`–`16` → [Strategies အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/)
    - **`5_usercode/`** — `17` → [UserCode Sandbox](USERCODE_SANDBOX_GUIDE.md)
  - **`docs/`** — ဤစာရွက်စာတမ်း site (အောက်ပါ map ကို ကြည့်ပါ)
  - `mkdocs.yml` — docs site config · `.github/workflows/` — CI

---

## 📚 စာရွက်စာတမ်း tree

- **`docs/`**
  - [ပင်မစာမျက်နှာ](../index.md) — landing page
  - **`All_Guides/`** — လမ်းညွှန်များ (စတင်အသုံးပြုခြင်း၊ သင့်ပထမဆုံး Project၊ ဝေါဟာရစာရင်း၊ Sync vs Async၊ gRPC Streaming၊ ENUM များ၊ Return Code များ၊ …)။ ဘယ်ဘက် nav သို့မဟုတ် [docs site](https://metarpc.github.io/PyMT4/) တွင် ကြည့်ရှုပါ
  - **`MT4Account/`** — အောက်ခြေအလွှာ gRPC စာရွက်စာတမ်း → [အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/) *(အတွင်းတွင် method တစ်ခုချင်း စာမျက်နှာများ)*
  - **`MT4Service/`** — type ပါသော facade စာရွက်စာတမ်း → [အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/) *(အတွင်းတွင် အုပ်စုတစ်ခုချင်း စာမျက်နှာများ)*
  - **`MT4Sugar/`** — အဆင်ပြေသော API စာရွက်စာတမ်း → [အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/) *(အတွင်းတွင် အုပ်စုတစ်ခုချင်း စာမျက်နှာများ)*
  - **`Strategies/`** — orchestrator များ → [အကျဉ်းချုပ်](https://metarpc.github.io/PyMT4/Strategies/Strategies.Master.Overview/) *(အတွင်းတွင် strategy တစ်ခုချင်း စာမျက်နှာများ)*
  - `Guide_Images/` · `styles/` · `javascripts/` · `includes/` — asset နှင့် theme

> `MT4Account/`၊ `MT4Service/`၊ `MT4Sugar/` နှင့် `Strategies/` ဖိုလ်ဒါများတွင် အသေးစိတ် စာမျက်နှာများ ရှိသည်။ ဒီဇိုင်းအရ ဤ map သည် ၎င်းတို့၏ **အကျဉ်းချုပ်** များကိုသာ လင့်ခ်ချိတ်သည် — အကျဉ်းချုပ် တစ်ခုချင်းသည် ၎င်း၏ ကိုယ်ပိုင် စာမျက်နှာများသို့ ဝင်ပေါက်ဖြစ်သည်။

---

## 🎯 မည်သည့်အလွှာကို သုံးသင့်သနည်း။

- **trading app အများစု → [MT4Sugar](https://metarpc.github.io/PyMT4/MT4Sugar/MT4Sugar.Master.Overview/).** pip အခြေခံ SL/TP၊ risk sizing နှင့် auto-normalization တို့က off-quote နှင့် invalid-volume ငြင်းပယ်မှုများမှ ကာကွယ်ပေးသည်။
- **စိတ်ကြိုက် execution → [MT4Service](https://metarpc.github.io/PyMT4/MT4Service/MT4Service.Overview/).** သင့်ကိုယ်ပိုင် sizing/normalization ကို စီမံသောအခါ type ပါသော ခေါ်ဆိုမှုများ။
- **Protocol အဆင့် ထိန်းချုပ်မှု → [MT4Account](https://metarpc.github.io/PyMT4/MT4Account/MT4Account.Master.Overview/).** raw proto ဖွဲ့စည်းပုံများနှင့် stream များ။
