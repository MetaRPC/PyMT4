# सिंक्रोनस बनाम एसिंक्रोनस मेथड — कब क्या इस्तेमाल करें (Python)

> PyMT4 में निष्पादन मॉडल समझना: यह **पहले एसिंक** है, और स्क्रिप्ट, नोटबुक तथा बॉट से इसे कैसे चलाएं।

---

## 🎯 संक्षिप्त रूप

**PyMT4 शुरू से अंत तक एसिंक्रोनस है।** `MT4Account`,
`MT4Service` और `MT4Sugar` पर हर नेटवर्क मेथड `async def` है और asyncio इवेंट लूप के अंदर
`await` करना ज़रूरी है। **कोई ब्लॉकिंग सिंक्रोनस नेटवर्क रैपर नहीं हैं** — केवल
गैर-एसिंक सदस्य छोटे स्थानीय हेल्पर हैं (कॉन्फ़िग सेटर जैसे `set_defaults`,
स्थानीय गणनाएं जैसे `breakeven_price`)।

इसलिए PyMT4 में "सिंक बनाम एसिंक" असल में दो व्यावहारिक सवाल हैं:

1. **इवेंट लूप कैसे चलाऊं?** — स्क्रिप्ट में `asyncio.run(...)`, नोटबुक में सीधा `await`
   (Jupyter/IPython पहले से लूप चलाते हैं)।
2. **क्रमिक या समवर्ती?** — सादे `await` कॉल एक के बाद एक चलते हैं;
   `asyncio.gather` और `async for` स्ट्रीम काम समवर्ती चलाते हैं।

---

## 🧭 पैटर्न चुनना

| पहलू | क्रमिक `await` | समवर्ती (`gather` / स्ट्रीमिंग) |
|--------|--------------------|-----------------------------------|
| **थ्रेड ब्लॉकिंग** | नॉन-ब्लॉकिंग (await लूप छोड़ देते हैं) | नॉन-ब्लॉकिंग |
| **थ्रूपुट** | एक समय में एक ऑपरेशन | कई ऑपरेशन / इवेंट एक साथ चल रहे |
| **रीयल-टाइम डेटा** | ⚠️ लगातार स्ट्रीम के लिए आदर्श नहीं | ✅ टिक और ट्रेड स्ट्रीम के लिए उपयुक्त |
| **सरलता** | सबसे सरल, पढ़ने में रैखिक | क्रम/कैंसलेशन पर ध्यान चाहिए |
| **किसके लिए** | स्क्रिप्ट, नोटबुक, एक-बार के काम | बॉट, मल्टी-सिंबल ट्रेडिंग, सर्विस |

---

## ▶️ स्क्रिप्ट से चलाना

लूप शुरू करने के लिए `asyncio.run()` इस्तेमाल करें, फिर अंदर `await` करें:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    account = MT4Account(user=user, password=password, grpc_server=grpc_server)
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
    summary = await account.account_summary()
    print(f"बैलेंस: {summary.account_balance}, इक्विटी: {summary.account_equity}")
    await account.channel.close()

asyncio.run(main())
```

## 📓 नोटबुक से चलाना (Jupyter / IPython)

नोटबुक पहले से इवेंट लूप चलाती है, इसलिए सीधे `await` करें — `asyncio.run()` **न** कॉल करें
(यह "event loop is already running" त्रुटि देगा):

```python
account = MT4Account(user=user, password=password, grpc_server=grpc_server)
await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)
summary = await account.account_summary()
print(summary.account_balance)
```

---

## 🚀 समवर्ती पैटर्न

### 1. मार्केट डेटा स्ट्रीमिंग

टिक लगातार आते रहते हैं। उन्हें `async for` से लें ताकि आपका लूप कभी ब्लॉक न हो:

```python
cancel = asyncio.Event()
async for tick_data in account.on_symbol_tick(["EURUSD"], cancellation_event=cancel):
    tick = tick_data.symbol_tick
    print(f"{tick.symbol}: Bid={tick.bid:.5f} Ask={tick.ask:.5f}")
```

कैंसलेशन और क्लीनअप के लिए [gRPC स्ट्रीम प्रबंधन](GRPC_STREAM_MANAGEMENT.md) देखें।

### 2. सिंबलों पर समवर्ती रिक्वेस्ट

स्वतंत्र कॉल एक-एक करके await करने के बजाय `asyncio.gather` से
एक साथ चलाएं:

```python
eur, gbp, usdjpy = await asyncio.gather(
    sugar.last_quote("EURUSD"),
    sugar.last_quote("GBPUSD"),
    sugar.last_quote("USDJPY"),
)
```

---

## 💡 सारांश

- नेटवर्क छूने वाली हर चीज़ `async` है — हमेशा `await` करें।
- **स्क्रिप्ट** में कोड को `async def` में लपेटें और `asyncio.run()` से चलाएं।
- **नोटबुक** में सीधे `await` करें (लूप पहले से मौजूद है)।
- समवर्ती काम या लाइव स्ट्रीम चाहिए तो `asyncio.gather` और `async for` इस्तेमाल करें।
