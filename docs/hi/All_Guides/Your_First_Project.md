# 10 मिनट में आपका पहला प्रोजेक्ट (Python)

> **हाथों-हाथ त्वरित शुरुआत** — MetaTrader 4 और PyMT4 के साथ शुरुआत से काम करने वाला ट्रेडिंग प्रोजेक्ट बनाएं।

---

## चरण 0: अपनी API कुंजी लें

MetaRPC एंडपॉइंट (`mt4.mrpc.pro:443`) से कनेक्ट करने के लिए अपनी API कुंजी लें:
1. [https://mrpc.pro/signup](https://mrpc.pro/signup) पर मुफ़्त रजिस्टर करें।
2. [https://mrpc.pro/my](https://mrpc.pro/my) पर अपने पेज में API टोकन बनाएं।
3. टोकन अपने एनवायरनमेंट या कनेक्शन कॉन्फ़िग में सेट करें।

---

## चरण 1: अपना प्रोजेक्ट बनाएं

अपने ट्रेडिंग बॉट के लिए नई डायरेक्टरी बनाएं:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

पैकेज इंस्टॉल करें:

```bash
pip install MetaRpcMT4
```

---

## चरण 2: अपना ट्रेडिंग कोड लिखें

`main.py` बनाएं और नीचे दिया पूरा प्रोग्राम पेस्ट करें:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect पर सेशन ID बनना और प्रमाणीकरण अपने आप संभाले जाते हैं
    account = MT4Account(
        user=12345678,            # आपका MT4 लॉगिन
        password="your_password",   # आपका MT4 पासवर्ड
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # या mrpc.pro/my से आपकी कुंजी
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # आपके ब्रोकर का MT4 सर्वर नाम
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"बैलेंस: {summary.account_balance}, इक्विटी: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## चरण 3: प्रोग्राम चलाएं

अपना ऐप्लिकेशन चलाएं:

```bash
python main.py
```

अपेक्षित आउटपुट (मान आपके अकाउंट पर निर्भर करते हैं):

```text
बैलेंस: 10000.00, इक्विटी: 10000.00
```

---

## 🚀 अगले कदम

बधाई हो! आपने MetaTrader 4 से सीधा gRPC कनेक्शन सफलतापूर्वक बना लिया है। आगे:
- लाइव टिक सुनने के लिए **[gRPC स्ट्रीमिंग](GRPC_STREAM_MANAGEMENT.md)** देखें।
- सभी 18 मुख्य टर्मिनल मेथड के लिए **[API संदर्भ](../MT4Account/MT4Account.Master.Overview.md)** देखें।
- **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** में हाई-लेवल जोखिम प्रबंधन और ऑटो-नॉर्मलाइज़ेशन सीखें।
