# Synchronous နှင့် Asynchronous Method များ - မည်သည့်အချိန်တွင် မည်သည်ကို သုံးမည်နည်း (Python)

> PyMT4 ၏ execution model ကို နားလည်ခြင်း: ၎င်းသည် **async-first** ဖြစ်ပြီး script၊ notebook နှင့် bot များမှ မည်သို့ မောင်းနှင်ရမည်။

---

## 🎯 အတိုချုပ်

**PyMT4 သည် အစမှအဆုံး asynchronous ဖြစ်သည်။** `MT4Account`၊
`MT4Service` နှင့် `MT4Sugar` ပေါ်ရှိ network method တိုင်းသည် `async def` ဖြစ်ပြီး
asyncio event loop အတွင်း `await` လုပ်ရမည်။ **blocking synchronous network wrapper မရှိပါ** — async မဟုတ်သော
အဖွဲ့ဝင်များမှာ သေးငယ်သော local helper များသာ ဖြစ်သည် (`set_defaults` ကဲ့သို့ config setter များ၊
`breakeven_price` ကဲ့သို့ အတွင်းပိုင်း တွက်ချက်မှုများ)။

ထို့ကြောင့် PyMT4 တွင် "sync vs async" သည် လက်တွေ့မေးခွန်း နှစ်ခုသာ ဖြစ်သည်:

1. **event loop ကို မည်သို့ run မည်နည်း။** — script တွင် `asyncio.run(...)`၊ notebook တွင် တိုက်ရိုက် `await`
   (Jupyter/IPython သည် loop ကို ရှိပြီးသား run နေသည်)။
2. **အစဉ်လိုက် သို့မဟုတ် တစ်ပြိုင်နက်။** — ရိုးရိုး `await` ခေါ်ဆိုမှုများသည် တစ်ခုပြီးတစ်ခု run သည်။
   `asyncio.gather` နှင့် `async for` stream များသည် အလုပ်ကို တစ်ပြိုင်နက် run သည်။

---

## 🧭 ပုံစံ ရွေးချယ်ခြင်း

| အချက် | အစဉ်လိုက် `await` | တစ်ပြိုင်နက် (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **Thread ပိတ်ဆို့မှု** | မပိတ်ဆို့ (await များက loop ကို လွှတ်ပေးသည်) | မပိတ်ဆို့ |
| **Throughput** | တစ်ကြိမ်လျှင် လုပ်ဆောင်မှု တစ်ခု | လုပ်ဆောင်မှု / event အများအပြား တစ်ပြိုင်နက် |
| **Real-time data** | ⚠️ စဉ်ဆက်မပြတ် stream များအတွက် မသင့်တော် | ✅ tick နှင့် trade stream များအတွက် အကောင်းဆုံး |
| **ရိုးရှင်းမှု** | အရိုးရှင်းဆုံး၊ တန်းစီဖတ်ရလွယ် | အစဉ်/ပယ်ဖျက်မှုကို ဂရုစိုက်ရမည် |
| **အသုံးပြုရန်** | Script၊ notebook၊ တစ်ကြိမ်သုံး | Bot၊ symbol အများအပြား trading၊ service များ |

---

## ▶️ Script မှ Run ခြင်း

loop ကို စတင်ရန် `asyncio.run()` ကို သုံးပြီး အတွင်းတွင် `await` လုပ်ပါ:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"balance: {summary.account_balance}, Equity: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 Notebook မှ Run ခြင်း (Jupyter / IPython)

notebook သည် event loop ကို ရှိပြီးသား run နေသောကြောင့် တိုက်ရိုက် `await` လုပ်ပါ — `asyncio.run()` ကို
**မခေါ်ပါနှင့်** ("event loop is already running" ဟူသော error ဖြစ်မည်):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 တစ်ပြိုင်နက် လုပ်ဆောင်မှု ပုံစံများ

### 1. Market data streaming

tick များသည် စဉ်ဆက်မပြတ် ရောက်လာသည်။ သင့် loop မပိတ်ဆို့စေရန် `async for` ဖြင့် လက်ခံပါ:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

ပယ်ဖျက်ခြင်းနှင့် သန့်ရှင်းရေးအတွက် [gRPC Stream စီမံခန့်ခွဲမှု](GRPC_STREAM_MANAGEMENT.md) ကို ကြည့်ပါ။

### 2. Symbol များအကြား တစ်ပြိုင်နက် request များ

တစ်ခုပြီးတစ်ခု await လုပ်မည့်အစား `asyncio.gather` ဖြင့် လွတ်လပ်သော ခေါ်ဆိုမှုများကို တစ်ချိန်တည်း run ပါ:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 အကျဉ်းချုပ်

- network ကို ထိသော အရာအားလုံးသည် `async` ဖြစ်သည် — အမြဲ `await` လုပ်ပါ။
- **script** တွင် သင့် code ကို `async def` ဖြင့် ထုပ်ပြီး `asyncio.run()` ဖြင့် စတင်ပါ။
- **notebook** တွင် တိုက်ရိုက် `await` လုပ်ပါ (loop ရှိပြီးသား ဖြစ်သည်)။
- တစ်ပြိုင်နက် လုပ်ဆောင်မှု သို့မဟုတ် live stream လိုအပ်သောအခါ `asyncio.gather` နှင့် `async for` ကို သုံးပါ။
