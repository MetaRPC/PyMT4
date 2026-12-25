# اولین پروژه شما در ۱۰ دقیقه (پایتون)

> **شروع سریع عملی** — از صفر یک پروژه معاملاتی کارکرده با MetaTrader 4 و PyMT4 بسازید.

---

## گام ۰: کلید API خود را بگیرید

برای اتصال به نقاط پایانی MetaRPC (`mt4.mrpc.pro:443`)، کلید API خود را بگیرید:
1. در [https://mrpc.pro/signup](https://mrpc.pro/signup) به‌صورت رایگان ثبت‌نام کنید.
2. توکن API خود را در داشبورد [https://mrpc.pro/my](https://mrpc.pro/my) بسازید.
3. توکن را در محیط اجرا یا پیکربندی اتصال قرار دهید.

---

## گام ۱: پروژه را بسازید

یک پوشه تازه برای ربات معاملاتی خود بسازید:

```bash
mkdir my_pymt4_bot
cd my_pymt4_bot
```

بسته را نصب کنید:

```bash
pip install MetaRpcMT4
```

---

## گام ۲: کد معاملاتی را بنویسید

فایل `main.py` را بسازید و برنامه کامل زیر را در آن بچسبانید:

```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # تولید Session ID هنگام Connect و احراز هویت به‌صورت خودکار انجام می‌شود
    account = MT4Account(
        user=12345678,            # ورود MT4 شما
        password="your_password",   # رمز عبور MT4 شما
        grpc_server="mt4.mrpc.pro:443",
        api_key="TRIAL",            # یا کلید شما از mrpc.pro/my
    )
    await account.connect_by_server_name(
        server_name="MetaQuotes-Demo",   # نام سرور MT4 کارگزار شما
        base_chart_symbol="EURUSD",
        timeout_seconds=30,
    )

    summary = await account.account_summary()
    print(f"موجودی: {summary.account_balance}، ارزش ویژه: {summary.account_equity}")

    await account.channel.close()

asyncio.run(main())
```

---

## گام ۳: برنامه را اجرا کنید

برنامه خود را اجرا کنید:

```bash
python main.py
```

خروجی مورد انتظار (مقادیر به حساب شما بستگی دارد):

```text
موجودی: 10000.00، ارزش ویژه: 10000.00
```

---

## 🚀 گام‌های بعدی

تبریک! اتصال مستقیم gRPC به MetaTrader 4 را با موفقیت برقرار کردید. در ادامه:
- **[استریم gRPC](GRPC_STREAM_MANAGEMENT.md)** را ببینید تا به تیک‌های زنده گوش دهید.
- **[مرجع API](../MT4Account/MT4Account.Master.Overview.md)** را برای هر ۱۸ متد اصلی ترمینال بررسی کنید.
- مدیریت ریسک سطح بالا و نرمال‌سازی خودکار را در **[MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** بیاموزید.
