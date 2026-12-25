# مشروعك الأول خلال 10 دقائق (Python)

> **بدء سريع تطبيقي** - أنشئ مشروع تداول يعمل مع MetaTrader 4 وPyMT4 من الصفر.

---

## الخطوة 0: احصل على مفتاح API

للاتصال بنقاط نهاية MetaRPC (`mt4.mrpc.pro:443`)، احصل على مفتاح API:
1. سجّل مجانًا على [https://mrpc.pro/signup](https://mrpc.pro/signup).
2. أنشئ رمز API في لوحة التحكم على [https://mrpc.pro/my](https://mrpc.pro/my).
3. عيّن الرمز في بيئتك أو في إعدادات الاتصال.

---

## الخطوة 1: أنشئ مشروعك

أنشئ دليلًا جديدًا لروبوت التداول:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

ثبّت الحزمة:

```bash
pip install MetaRpcMT4
```

---

## الخطوة 2: اكتب شيفرة التداول

أنشئ `main.py` والصق البرنامج الكامل التالي:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # يُنشأ معرّف الجلسة عند Connect وتُعالَج المصادقة تلقائيًا
    account = MT4Account(
        user=12345678,            # رقم تسجيل الدخول إلى MT4
        password="your_password",   # كلمة مرور MT4
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # أو مفتاحك من mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # اسم خادم MT4 لدى الوسيط
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"الرصيد: {summary.account_balance}, حقوق الملكية: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## الخطوة 3: شغّل البرنامج

شغّل تطبيقك:

```bash
python main.py
```

المخرجات المتوقعة (تعتمد القيم على حسابك):

```text
الرصيد: 10000.00, حقوق الملكية: 10000.00
```

---

## 🚀 الخطوات التالية

تهانينا! لقد أنشأت اتصال gRPC مباشرًا مع MetaTrader 4. بعد ذلك:
- استكشف **[بث gRPC](GRPC_STREAM_MANAGEMENT.md)** للاستماع إلى الأسعار المباشرة.
- راجع **[مرجع API](../MT4Account/MT4Account.Master.Overview.md)** لجميع طرق الطرفية الأساسية الـ 18.
- تعرّف على إدارة المخاطر بمستوى عالٍ والتطبيع التلقائي في **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)**.
