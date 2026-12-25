# 10 منٹ میں آپ کا پہلا پروجیکٹ (Python)

> **عملی فوری آغاز** — ابتدا سے MetaTrader 4 اور PyMT4 کے ساتھ ایک کام کرنے والا ٹریڈنگ پروجیکٹ بنائیں۔

---

## مرحلہ 0: اپنی API کلید حاصل کریں

MetaRPC اینڈ پوائنٹس (`mt4.mrpc.pro:443`) سے جڑنے کے لیے اپنی API کلید حاصل کریں:
1. [https://mrpc.pro/signup](https://mrpc.pro/signup) پر مفت رجسٹر ہوں۔
2. اپنے ڈیش بورڈ [https://mrpc.pro/my](https://mrpc.pro/my) میں اپنی API ٹوکن بنائیں۔
3. اپنی ٹوکن کو ماحول یا کنکشن کنفیگ میں سیٹ کریں۔

---

## مرحلہ 1: اپنا پروجیکٹ بنائیں

اپنے ٹریڈنگ بوٹ کے لیے نئی ڈائریکٹری بنائیں:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

پیکج انسٹال کریں:

```bash
pip install MetaRpcMT4
```

---

## مرحلہ 2: اپنا ٹریڈنگ کوڈ لکھیں

`main.py` بنائیں اور درج ذیل مکمل پروگرام پیسٹ کریں:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # Connect پر Session ID بنانا اور تصدیق خودکار طور پر سنبھالی جاتی ہے
    account = MT4Account(
        user=12345678,            # آپ کا MT4 لاگ اِن
        password="your_password",   # آپ کا MT4 پاس ورڈ
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # یا mrpc.pro/my سے آپ کی کلید
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # آپ کے بروکر کا MT4 سرور نام
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"بیلنس: {summary.account_balance}, ایکویٹی: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## مرحلہ 3: پروگرام چلائیں

اپنی ایپلیکیشن چلائیں:

```bash
python main.py
```

متوقع آؤٹ پٹ (قدریں آپ کے اکاؤنٹ پر منحصر ہیں):

```text
بیلنس: 10000.00, ایکویٹی: 10000.00
```

---

## 🚀 اگلے مراحل

مبارک ہو! آپ نے MetaTrader 4 سے براہِ راست gRPC کنکشن کامیابی سے قائم کر لیا ہے۔ آگے:
- لائیو ٹکس سننے کے لیے **[gRPC سٹریمنگ](GRPC_STREAM_MANAGEMENT.md)** دیکھیں۔
- تمام 18 بنیادی ٹرمینل طریقوں کے لیے **[API حوالہ](../MT4Account/MT4Account.Master.Overview.md)** چیک کریں۔
- **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** میں ہائی لیول رسک مینجمنٹ اور خودکار نارملائزیشن کے بارے میں جانیں۔
