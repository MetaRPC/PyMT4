# 10 မိနစ်အတွင်း သင့်ပထမဆုံး Project (Python)

> **လက်တွေ့ အမြန်စတင်ရန်** - MetaTrader 4 နှင့် PyMT4 ဖြင့် အလုပ်လုပ်သော trading project ကို အစမှတည်ဆောက်ပါ။

---

## အဆင့် 0: သင့် API Key ရယူခြင်း

MetaRPC endpoint များ (`mt4.mrpc.pro:443`) သို့ ချိတ်ဆက်ရန် သင့် API key ကို ရယူပါ:
1. [https://mrpc.pro/signup](https://mrpc.pro/signup) တွင် အခမဲ့ မှတ်ပုံတင်ပါ။
2. dashboard [https://mrpc.pro/my](https://mrpc.pro/my) တွင် သင့် API token ကို ထုတ်ပါ။
3. သင့် environment သို့မဟုတ် ချိတ်ဆက်မှု config တွင် token ကို သတ်မှတ်ပါ။

---

## အဆင့် 1: သင့် Project ဖန်တီးခြင်း

သင့် trading bot အတွက် directory အသစ် ဖန်တီးပါ:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

package ကို တပ်ဆင်ပါ:

```bash
pip install MetaRpcMT4
```

---

## အဆင့် 2: သင့် Trading Code ရေးခြင်း

`main.py` ကို ဖန်တီးပြီး အောက်ပါ ပြည့်စုံသော program ကို ကူးထည့်ပါ:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect တွင် Session ID ဖန်တီးခြင်းနှင့် authentication ကို အလိုအလျောက် ကိုင်တွယ်သည်
    account = MT4Account(
        user=12345678,            # သင့် MT4 login
        password="your_password",   # သင့် MT4 password
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # သို့မဟုတ် mrpc.pro/my မှ သင့် key
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # သင့် broker ၏ MT4 server အမည်
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"balance: {summary.account_balance}, Equity: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## အဆင့် 3: Program ကို Run ခြင်း

သင့် application ကို run ပါ:

```bash
python main.py
```

မျှော်မှန်း output (တန်ဖိုးများသည် သင့် account ပေါ် မူတည်သည်):

```text
balance: 10000.00, Equity: 10000.00
```

---

## 🚀 နောက်တစ်ဆင့်များ

ဂုဏ်ယူပါသည်။ MetaTrader 4 သို့ တိုက်ရိုက် gRPC ချိတ်ဆက်မှုကို အောင်မြင်စွာ တည်ဆောက်ပြီးပါပြီ။ နောက်တစ်ဆင့်:
- live tick များကို နားထောင်ရန် **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** ကို လေ့လာပါ။
- အဓိက terminal method ၁၈ ခုအားလုံးအတွက် **[API ကိုးကားချက်](../MT4Account/MT4Account.Master.Overview.md)** ကို ကြည့်ပါ။
- အပေါ်အလွှာ risk management နှင့် auto-normalization အကြောင်း **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** တွင် လေ့လာပါ။
