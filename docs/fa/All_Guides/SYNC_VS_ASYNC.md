# متدهای همگام و ناهمگام — چه زمانی از کدام استفاده کنیم (پایتون)

> درک مدل اجرا در PyMT4: این کتابخانه **اول ناهمگام** است، و نحوه به‌کارگیری آن از اسکریپت‌ها، نوت‌بوک‌ها و ربات‌ها.

---

## 🎯 نسخه کوتاه

**PyMT4 از ابتدا تا انتها ناهمگام است.** هر متد شبکه‌ای روی `MT4Account`،
`MT4Service` و `MT4Sugar` یک `async def` است و باید داخل حلقه رویداد
asyncio با `await` فراخوانی شود. **هیچ پوشش شبکه‌ای همگام مسدودکننده‌ای وجود ندارد** — تنها
اعضای غیرناهمگام، کمک‌کننده‌های محلی کوچک هستند (تنظیم‌کننده‌های پیکربندی مانند `set_defaults`،
محاسبات داخلی مانند `breakeven_price`).

پس «همگام در برابر ناهمگام» در PyMT4 در عمل دو پرسش است:

1. **حلقه رویداد را چگونه اجرا کنم؟** — `asyncio.run(...)` در اسکریپت، `await` مستقیم
   در نوت‌بوک (Jupyter/IPython از پیش حلقه را اجرا می‌کند).
2. **ترتیبی یا هم‌زمان؟** — فراخوانی‌های ساده `await` یکی پس از دیگری اجرا می‌شوند؛
   `asyncio.gather` و استریم‌های `async for` کار را هم‌زمان پیش می‌برند.

---

## 🧭 انتخاب الگو

| جنبه | `await` ترتیبی | هم‌زمان (`gather` / استریم) |
|--------|--------------------|-----------------------------------|
| **مسدود شدن نخ** | غیرمسدودکننده (await حلقه را واگذار می‌کند) | غیرمسدودکننده |
| **توان عملیاتی** | یک عملیات در هر زمان | چندین عملیات / رویداد در جریان |
| **داده بلادرنگ** | ⚠️ برای استریم‌های پیوسته ایده‌آل نیست | ✅ برای استریم تیک و معامله عالی است |
| **سادگی** | ساده‌ترین، خواندن خطی | نیاز به دقت در ترتیب / لغو |
| **کاربرد** | اسکریپت‌ها، نوت‌بوک‌ها، کارهای یک‌باره | ربات‌ها، معامله چندنمادی، سرویس‌ها |

---

## ▶️ اجرا از اسکریپت

با `asyncio.run()` حلقه را شروع کنید، سپس داخل آن `await` کنید:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"موجودی: {summary.account_balance}، ارزش ویژه: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 اجرا از نوت‌بوک (Jupyter / IPython)

نوت‌بوک از پیش حلقه رویداد را اجرا می‌کند، پس مستقیم `await` کنید — **`asyncio.run()` را فراخوانی نکنید**
(با خطای "event loop is already running" روبه‌رو می‌شوید):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 الگوهای هم‌زمانی

### ۱. استریم داده بازار

تیک‌ها پیوسته می‌رسند. آن‌ها را با `async for` مصرف کنید تا حلقه شما هرگز مسدود نشود:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

برای لغو و پاک‌سازی، [مدیریت استریم gRPC](GRPC_STREAM_MANAGEMENT.md) را ببینید.

### ۲. درخواست‌های هم‌زمان روی چند نماد

فراخوانی‌های مستقل را با `asyncio.gather` هم‌زمان اجرا کنید، به‌جای آنکه
یکی‌یکی منتظرشان بمانید:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 جمع‌بندی

- هر چیزی که به شبکه دست می‌زند `async` است — همیشه آن را `await` کنید.
- در **اسکریپت**، کد را در `async def` بپیچید و با `asyncio.run()` راه بیندازید.
- در **نوت‌بوک**، مستقیم `await` کنید (حلقه از پیش وجود دارد).
- وقتی به هم‌زمانی یا استریم زنده نیاز دارید، سراغ `asyncio.gather` و `async for` بروید.
