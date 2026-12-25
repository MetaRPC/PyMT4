# PyMT4 ဖြင့် စတင်အသုံးပြုခြင်း

> **အမြန် setup နှင့် အကျဉ်းချုပ်** - မိနစ်အနည်းငယ်အတွင်း PyMT4 (MetaTrader 4 အတွက် Python) ဖြင့် သင့် trading ကို အလိုအလျောက်လုပ်ဆောင်ခြင်း စတင်ပါ။

---

## 🎯 PyMT4 ဆိုသည်မှာ အဘယ်နည်း။

**PyMT4** သည် **MetaTrader 4** terminal များနှင့် စွမ်းဆောင်ရည်မြင့် **gRPC** မှတစ်ဆင့် ချိတ်ဆက်ရန် အမှန်တကယ် အသုံးပြုနိုင်သော type-safe Python client library တစ်ခုဖြစ်သည်။ ရှုပ်ထွေးသော C++ DLL wrapper များကို ဖယ်ရှားပြီး တိုက်ရိုက်၊ ယုံကြည်စိတ်ချရသော programmatic trading ကို ပေးသည်။

### 🌟 အဓိက အားသာချက်များ
-  **Throughput မြင့်မားခြင်း**: millisecond အောက် ဈေးနှုန်း tick များနှင့် trade execution အတွက် native gRPC streaming။
-  **အလွှာသုံးခု Architecture**: အောက်ခြေအလွှာ gRPC (`MT4Account`)၊ type ပါသော wrapper method များ (`MT4Service`) နှင့် အပေါ်အလွှာ အဆင်ပြေမှု (`MT4Sugar`)။
-  **ခံနိုင်ရည်ရှိသော ချိတ်ဆက်မှု**: အလိုအလျောက် ပြန်ချိတ်ဆက်ခြင်း၊ exponential backoff နှင့် ပွင့်လင်းမြင်သာသော channel ပြန်လည်ကုစားခြင်း။
-  **Production အသင့်**: အဖွဲ့အစည်း account များ၊ hedge fund စနစ်များနှင့် အလိုအလျောက် retail bot များတွင် အပြည့်အဝ အတည်ပြုပြီးဖြစ်သည်။

---

## 📦 တပ်ဆင်ခြင်း

သင့်ပုံမှန် Python package manager မှတစ်ဆင့် PyMT4 ကို တပ်ဆင်ပါ:

```bash
pip install MetaRpcMT4
```

---

## 🔑 API Key နှင့် Authentication

MetaRPC production endpoint များ (`mt4.mrpc.pro:443`) သို့ ချိတ်ဆက်ရန် API key လိုအပ်သည်:

1. **အကောင့်ဖွင့်ခြင်း**: [https://mrpc.pro/signup](https://mrpc.pro/signup) တွင် အခမဲ့ အကောင့်ဖန်တီးပါ။
2. **API Key ထုတ်ခြင်း**: MetaRPC Portal dashboard [https://mrpc.pro/my](https://mrpc.pro/my) တွင် **API Keys** သို့သွားပြီး သင့်ကိုယ်ပိုင် API token ကို ထုတ်ကာ ကူးယူပါ။
3. **ချိတ်ဆက်မှု ပြင်ဆင်ခြင်း**: ချိတ်ဆက်မှု setting များတွင် server လိပ်စာ (`mt4.mrpc.pro:443`) နှင့်အတူ သင့် API key / token ကို ပေးပို့ပါ။

---

## 🆔 အလိုအလျောက် Account ID နှင့် Authentication

MetaRPC endpoint များသည် authentication နှင့် session စီမံခန့်ခွဲမှု လိုအပ်သည်:
1. **`APIKey`**: [https://mrpc.pro/my](https://mrpc.pro/my) မှ သင့်ကိုယ်ပိုင် authentication token ([https://mrpc.pro/signup](https://mrpc.pro/signup) တွင် မှတ်ပုံတင်၍ ရရှိသည်)။ `APIKey` header တွင် ပေးပို့သည်။
2. **`id`**: `Connect` / `ConnectEx` က ပြန်ပေးသော terminal session GUID (`terminalInstanceGuid`)။

> 💡 **ချောမွေ့သော အလိုအလျောက်လုပ်ဆောင်မှု**: ချိတ်ဆက်သည့်အခါ `GetId` ကို ခေါ်ရန် သို့မဟုတ် `id` header ပေးရန် မလိုပါ။ server သည် ချိတ်ဆက်ပြီးသည်နှင့် session GUID ကို အလိုအလျောက် ဖန်တီးပြီး ခေါ်သူထံ ပြန်ပေးသည်။ SDK သည် ဤ session ID ကို အလိုအလျောက် ဖမ်းယူပြီး နောက်ဆက်တွဲ request များနှင့် streaming subscription အားလုံးတွင် သင့် `APIKey` နှင့်အတူ ပူးတွဲပေးပို့သည်။

## 🔌 အနည်းဆုံး ချိတ်ဆက်မှု ဥပမာ

`MT4Account` ကို initialize လုပ်ခြင်း၊ သင့် MetaTrader terminal သို့ ချိတ်ဆက်ခြင်းနှင့် account balance ရယူခြင်းသည် ဤမျှ လွယ်ကူသည်:

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(f"balance: {summary.account_balance}, Equity: {summary.account_equity}")
```

---

## 🗺️ စာရွက်စာတမ်း ဖတ်ရှုလမ်းကြောင်း

PyMT4 ကို အကောင်းဆုံး အသုံးချရန် အကြံပြုထားသော ဖတ်ရှုအစဉ်ကို လိုက်နာပါ:

1.  **[သင့်ပထမဆုံး Project](Your_First_Project.md)** - 10 မိနစ်အတွင်း အလုပ်လုပ်သော project ကို တည်ဆောက်ပြီး run ပါ။
2.  **[Project မြေပုံ](PROJECT_MAP.md)** - architecture အလွှာ ၃ ခုနှင့် အပြန်အလှန်ဆက်သွယ်မှု စီးဆင်းပုံကို နားလည်ပါ။
3.  **[ဝေါဟာရစာရင်း](GLOSSARY.md)** - MetaTrader 4 နှင့် algorithmic trading အတွက် မရှိမဖြစ် ဝေါဟာရများ။
4.  **[အစပြုသူများအတွက် MT4](MT4_For_Beginners.md)** - terminal setup နှင့် demo account အတွက် အဆင့်ဆင့် လမ်းညွှန်။
5.  **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** - tick များ၊ trade event များနှင့် order ticket / အမြတ်အရှုံး အပ်ဒိတ်များကို subscribe လုပ်ပါ။
6.  **[Return Code များ](RETURN_CODES_REFERENCE.md)** - broker နှင့် gateway return code များ၏ ပြည့်စုံသော ကိုးကားချက်။
