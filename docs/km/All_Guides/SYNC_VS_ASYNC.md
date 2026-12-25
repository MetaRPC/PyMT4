# method សមកាល និងអសមកាល — ពេលណាប្រើអ្វី (Python)

> យល់ពីគំរូប្រតិបត្តិក្នុង PyMT4៖ វាផ្តល់អាទិភាពដល់ **async** ហើយរបៀបដំណើរការវាពី script notebook និង bot។

---

## 🎯 សង្ខេបខ្លី

**PyMT4 គឺអសមកាលពីដើមដល់ចប់។** method បណ្តាញនីមួយៗលើ `MT4Account`
`MT4Service` និង `MT4Sugar` គឺជា `async def` ហើយត្រូវ `await` ក្នុង
រង្វិលជុំព្រឹត្តិការណ៍ asyncio។ **គ្មាន wrapper បណ្តាញសមកាលដែលរារាំងទេ** — សមាជិក
មិនមែន async តែមួយគត់គឺឧបករណ៍ជំនួយមូលដ្ឋានតូចៗ (អ្នកកំណត់ config ដូចជា `set_defaults`
ការគណនាផ្ទៃក្នុងដូចជា `breakeven_price`)។

ដូច្នេះ «សមកាល ឬអសមកាល» ក្នុង PyMT4 ពិតជាសំណួរអនុវត្តពីរ៖

1. **តើខ្ញុំដំណើរការរង្វិលជុំព្រឹត្តិការណ៍យ៉ាងដូចម្តេច?** — `asyncio.run(...)` ក្នុង script `await`
   ដោយផ្ទាល់ក្នុង notebook (Jupyter/IPython ដំណើរការរង្វិលជុំរួចហើយ)។
2. **តាមលំដាប់ ឬស្របគ្នា?** — ការហៅ `await` ធម្មតាដំណើរការមួយបន្ទាប់ពីមួយ
   `asyncio.gather` និង stream `async for` ដំណើរការការងារស្របគ្នា។

---

## 🧭 ការជ្រើសគំរូ

| ទិដ្ឋភាព | `await` តាមលំដាប់ | ស្របគ្នា (`gather` / streaming) |
|--------|--------------------|-----------------------------------|
| **ការរារាំង thread** | មិនរារាំង (await ប្រគល់ការគ្រប់គ្រងទៅរង្វិលជុំ) | មិនរារាំង |
| **លំហូរការងារ** | ប្រតិបត្តិការមួយក្នុងពេលតែមួយ | ប្រតិបត្តិការ / ព្រឹត្តិការណ៍ជាច្រើនកំពុងដំណើរការ |
| **ទិន្នន័យពេលវេលាពិត** | ⚠️ មិនសមស្របសម្រាប់ stream បន្ត | ✅ សមស្របសម្រាប់ stream tick និងជួញដូរ |
| **ភាពសាមញ្ញ** | សាមញ្ញបំផុត អានតាមលំដាប់ | ត្រូវប្រុងប្រយ័ត្នលំដាប់/ការបោះបង់ |
| **ប្រើសម្រាប់** | script notebook ការងារម្តងៗ | bot ការជួញដូរច្រើន symbol សេវា |

---

## ▶️ ដំណើរការពី script

ប្រើ `asyncio.run()` ដើម្បីចាប់ផ្តើមរង្វិលជុំ បន្ទាប់មក `await` នៅខាងក្នុង៖

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"សមតុល្យ៖ {summary.account_balance}, មូលធនសុទ្ធ៖ {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 ដំណើរការពី notebook (Jupyter / IPython)

notebook ដំណើរការរង្វិលជុំព្រឹត្តិការណ៍រួចហើយ ដូច្នេះអ្នក `await` ដោយផ្ទាល់ — **កុំ** ហៅ
`asyncio.run()` (វានឹងមានកំហុស «event loop is already running»)៖

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 គំរូស្របគ្នា

### 1. ការផ្សាយទិន្នន័យទីផ្សារ

tick មកដល់ជាបន្ត។ ទទួលពួកវាដោយ `async for` ដើម្បីកុំឱ្យរង្វិលជុំរបស់អ្នករារាំង៖

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}៖ តម្លៃ Bid={tick.bid:.5f} តម្លៃ Ask={tick.ask:.5f}")
```

មើល [ការគ្រប់គ្រង stream gRPC](GRPC_STREAM_MANAGEMENT.md) សម្រាប់ការបោះបង់ និងការសម្អាត។

### 2. សំណើស្របគ្នាឆ្លង symbol

ដំណើរការការហៅឯករាជ្យក្នុងពេលតែមួយដោយ `asyncio.gather` ជំនួសឱ្យការរង់ចាំ
ពួកវាម្តងមួយ៖

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 សង្ខេប

- អ្វីៗដែលប៉ះបណ្តាញគឺ `async` — តែងតែ `await` វា។
- ក្នុង **script** ដាក់កូដរបស់អ្នកក្នុង `async def` ហើយបើកដោយ `asyncio.run()`។
- ក្នុង **notebook** `await` ដោយផ្ទាល់ (រង្វិលជុំមានរួចហើយ)។
- ប្រើ `asyncio.gather` និង `async for` នៅពេលអ្នកត្រូវការភាពស្របគ្នា ឬ stream ផ្ទាល់។
