# سنکرونس بمقابلہ ایسنکرونس طریقے — کب کیا استعمال کریں (Python)

> PyMT4 میں ایگزیکیوشن ماڈل سمجھنا: یہ **async-first** ہے، اور اسے اسکرپٹس، نوٹ بکس اور بوٹس سے کیسے چلائیں۔

---

## 🎯 مختصر بات

**PyMT4 شروع سے آخر تک ایسنکرونس ہے۔** `MT4Account`،
`MT4Service` اور `MT4Sugar` پر ہر نیٹ ورک طریقہ `async def` ہے اور اسے
asyncio ایونٹ لوپ کے اندر `await` کرنا لازم ہے۔ یہاں **کوئی بلاکنگ سنکرونس نیٹ ورک wrappers نہیں** — واحد
غیر async اراکین چھوٹے مقامی ہیلپرز ہیں (کنفیگ سیٹرز جیسے `set_defaults`،
اندرونی حسابات جیسے `breakeven_price`)۔

اس لیے PyMT4 میں "sync بمقابلہ async" دراصل دو عملی سوال ہیں:

1. **ایونٹ لوپ کیسے چلاؤں؟** — اسکرپٹ میں `asyncio.run(...)`، نوٹ بک میں براہِ راست `await`
   (Jupyter/IPython پہلے ہی لوپ چلا رہا ہوتا ہے)۔
2. **ترتیب وار یا متوازی؟** — سادہ `await` کالز ایک کے بعد ایک چلتی ہیں؛
   `asyncio.gather` اور `async for` سٹریمز کام متوازی چلاتے ہیں۔

---

## 🧭 پیٹرن کا انتخاب

| پہلو | ترتیب وار `await` | متوازی (`gather` / سٹریمنگ) |
|--------|--------------------|-----------------------------------|
| **تھریڈ بلاکنگ** | غیر بلاکنگ (await لوپ کو چلنے دیتے ہیں) | غیر بلاکنگ |
| **تھرو پٹ** | ایک وقت میں ایک آپریشن | کئی آپریشنز / ایونٹس جاری |
| **ریئل ٹائم ڈیٹا** | ⚠️ مسلسل سٹریمز کے لیے موزوں نہیں | ✅ ٹک اور ٹریڈ سٹریمز کے لیے بہترین |
| **سادگی** | سب سے آسان، لکیری پڑھنے کے لیے | ترتیب/منسوخی میں احتیاط درکار |
| **استعمال** | اسکرپٹس، نوٹ بکس، ایک بار کے کام | بوٹس، کثیر علامت ٹریڈنگ، سروسز |

---

## ▶️ اسکرپٹ سے چلانا

لوپ شروع کرنے کے لیے `asyncio.run()` استعمال کریں، پھر اندر `await` کریں:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"بیلنس: {summary.account_balance}, ایکویٹی: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 نوٹ بک سے چلانا (Jupyter / IPython)

نوٹ بک پہلے ہی ایونٹ لوپ چلا رہی ہوتی ہے، اس لیے آپ براہِ راست `await` کرتے ہیں — `asyncio.run()` **نہ** کال کریں
(یہ "event loop is already running" کی خرابی دے گا):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 متوازی پیٹرنز

### 1. مارکیٹ ڈیٹا سٹریمنگ

ٹکس مسلسل آتے ہیں۔ انہیں `async for` سے استعمال کریں تاکہ آپ کا لوپ کبھی بلاک نہ ہو:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

منسوخی اور صفائی کے لیے [gRPC سٹریم مینجمنٹ](GRPC_STREAM_MANAGEMENT.md) دیکھیں۔

### 2. علامات پر متوازی درخواستیں

آزاد کالز کو `asyncio.gather` سے ایک ساتھ چلائیں، ایک ایک کر کے await کیے بغیر:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 خلاصہ

- جو کچھ نیٹ ورک کو چھوتا ہے وہ `async` ہے — ہمیشہ اسے `await` کریں۔
- **اسکرپٹ** میں اپنے کوڈ کو `async def` میں لپیٹیں اور `asyncio.run()` سے شروع کریں۔
- **نوٹ بک** میں براہِ راست `await` کریں (لوپ پہلے سے موجود ہے)۔
- جب متوازی عمل یا لائیو سٹریمز درکار ہوں تو `asyncio.gather` اور `async for` استعمال کریں۔
