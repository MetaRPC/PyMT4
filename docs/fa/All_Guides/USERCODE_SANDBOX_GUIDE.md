# راهنمای سندباکس کد کاربر

## این چیست؟

این **سندباکس شما** برای نوشتن کد معاملاتی سفارشی MT4 به زبان Python است. راه‌اندازی اتصال از قبل انجام شده است — فقط باید منطق معاملاتی خود را اضافه کنید!

## 🏁 شروع سریع

1. **از قبل به main.py وصل شده است**
   - فایل `examples/main.py` را باز کنید
   - مورد **17** («سندباکس شما») آماده استفاده است

2. **فایل `examples/5_usercode/17_usercode.py` را باز کنید**
   - کد خود را بنویسید یا نمونه‌های داخل `run_user_code(account, service, sugar)` را از حالت توضیح خارج کنید

3. **اجرا کنید:**
   ```bash
   cd examples
   python main.py usercode
   ```

همین! کد شما با اتصال زنده MT4 که از قبل برقرار شده اجرا می‌شود.

## نحوه استفاده

سندباکس سه شیء آماده را داخل `run_user_code(account, service, sugar)` در اختیار شما می‌گذارد:

- `account` - کلاینت gRPC سطح پایین (`MT4Account`)
- `service` - نمای نوع‌دار (`MT4Service`)
- `sugar` - کمک‌کننده‌های سطح بالا (`MT4Sugar`)

### گزینه ۱: یک نمونه را از حالت توضیح خارج کنید

```python
# q = await sugar.last_quote("EURUSD")
# print(f"EURUSD: Bid={q['bid']:.5f} Ask={q['ask']:.5f}")
```

فقط `#` را بردارید تا فعال شود.

### گزینه ۲: کد خودتان را بنویسید

```python
# =================================================================
# کد خود را اینجا بنویسید
# =================================================================

# استراتژی معاملاتی شما اینجا...

# =================================================================
```

## فرمان‌های موجود

```bash
# از پوشه examples
python main.py usercode
python main.py 17
python main.py user
python main.py sandbox
```

## چه چیزهایی از قبل پیکربندی شده است

+ **اتصال** - ترمینال MT4 از طریق gRPC متصل است
+ **پیکربندی** - از `examples/0_common/settings.json` بارگذاری شده است
+ **account** - کلاینت gRPC سطح پایین (`MT4Account`)
+ **service** - نمای نوع‌دار (`MT4Service`)
+ **sugar** - API سطح بالای Sugar (`MT4Sugar`)
+ **async/await** - همه متدها ناهمگام هستند

## 🧩 آیا می‌توانم سطوح API را ترکیب کنم؟

**بله!** هر سه شیء با همان اتصال کار می‌کنند:

```python
# سطح پایین (protobuf مستقیم gRPC)
summary = await account.account_summary()
balance_pb = summary.account_balance

# سطح میانی (MT4Service) - همان شیء protobuf، از طریق نما
summary_svc = await service.account_summary()
balance_svc = summary_svc.account_balance

# سطح بالا (MT4Sugar) - کمک‌کننده‌های کاربردی
q = await sugar.last_quote("EURUSD")
```

- `account` - برای کنترل کامل (protobuf مربوط به gRPC)
- `service` - نمای نوع‌دار روی MT4Account
- `sugar` - برای ساده‌ترین فراخوانی‌های تک‌خطی

## مرجع سریع

### دریافت اطلاعات حساب

```python
# وضعیت حساب از account_summary() می‌آید (شیء protobuf)
summary = await service.account_summary()
print(f"موجودی: {summary.account_balance:.2f} {summary.account_currency}")
print(f"ارزش خالص:  {summary.account_equity:.2f}")
print(f"مارجین در دسترس: {summary.account_margin_free:.2f}")
```

### دریافت قیمت جاری

```python
# Sugar API
q = await sugar.last_quote("EURUSD")          # {"bid": ..., "ask": ..., "time": ...}
print(f"EURUSD: Bid={q['bid']:.5f}, Ask={q['ask']:.5f}")
mid = await sugar.mid_price("EURUSD")

# Service API
tick = await service.quote("EURUSD")
print(f"EURUSD Bid: {tick.bid:.5f}, Ask: {tick.ask:.5f}")
```

### باز کردن سفارش بازار

```python
# Sugar API (پارامتر lots فقط به‌صورت کلیدواژه‌ای است)
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"سفارش باز شد: #{ticket}")
except Exception as e:
    print(f"سفارش ناموفق بود: {e}")

# با SL/TP بر حسب پیپ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)

# اندازه لات بر اساس ریسک (۲٪ با حد ضرر ۵۰ پیپ)
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

### گذاشتن سفارش معلق

```python
# Buy Limit با قیمت مطلق و SL/TP بر حسب پیپ
ticket = await sugar.buy_limit("EURUSD", price=1.0850, lots=0.01, sl_pips=20, tp_pips=30)

# Buy Stop با قیمت مطلق
ticket = await sugar.buy_stop("EURUSD", price=1.0950, lots=0.01)

# Sell Limit با قیمت‌های مطلق SL/TP
ticket = await sugar.sell_limit("EURUSD", price=1.1050, lots=0.01,
                                sl_price=1.1070, tp_price=1.1030)
```

### فهرست سفارش‌های باز

```python
# Sugar API - فهرستی از dict برمی‌گرداند
orders = await sugar.find_orders(symbol="EURUSD")
print(f"سفارش‌های باز: {len(orders)}")
for o in orders:
    print(o)

# Service API - protobuf سطح پایین
data = await service.opened_orders()
for o in data.order_infos:
    print(f"  #{o.ticket} {o.symbol} {o.lots:.2f} لات، سود: {o.profit:.2f}")
```

### بستن سفارش‌ها

```python
# بستن یک سفارش مشخص (بازار) یا حذف یک سفارش معلق
await sugar.close(ticket)

# بستن همه سفارش‌های یک نماد
await sugar.close_all(symbol="EURUSD")

# بستن همه سفارش‌ها (همه نمادها)
await sugar.close_all()

# فقط لغو سفارش‌های معلق
await sugar.cancel_pendings(symbol="EURUSD")
```

### تغییر سفارش

```python
# تغییر SL/TP با قیمت‌های مطلق
await sugar.modify_sl_tp_by_price(ticket, sl_price=1.0850, tp_price=1.0950)

# تغییر SL/TP بر حسب پیپ نسبت به قیمت ورود
await sugar.modify_sl_tp_by_pips(ticket, sl_pips=20, tp_pips=40)
```

### محاسبه اندازه لات

```python
# اندازه لات بر اساس ریسک
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=20)
print(f"لات برای ریسک ۲٪ با حد ضرر ۲۰ پیپ: {lots:.2f}")

# سپس از آن استفاده کنید
ticket = await sugar.buy_market("EURUSD", lots=lots)
```

## ℹ️ مدیریت خطا

PyMT4 شکست‌ها را به‌صورت **استثناهای Python** نشان می‌دهد (کد بازگشتی به سبک MT5 یعنی
`returned_code` برای نظرسنجی وجود ندارد). کمک‌کننده‌های سفارش در صورت موفقیت **شماره تیکت** را برمی‌گردانند.

- `MT4Account` در خطاهای سرور استثنای `ApiExceptionMT4` را پرتاب می‌کند، و
  اگر پیش از اتصال متدی را فراخوانی کنید استثنای `ConnectExceptionMT4` را پرتاب می‌کند.
- `MT4Sugar` زیرکلاس‌های `MT4Error` را پرتاب می‌کند (`OrderRejected`، `ModifyRejected`،
  `ConnectivityError`، `RateLimitExceeded`).

### الگوی پیشنهادی

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"[OK] سفارش باز شد: #{ticket}")
except OrderRejected as e:
    print(f"[X] سفارش رد شد: {e}")
except (ApiExceptionMT4, MT4Error) as e:
    print(f"[X] خطا: {e}")
```

## 📝 مستندات

- [مرجع API مربوط به MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API سطح پایین (۱۸ متد اصلی)
- [نمای کلی MT4Service](../MT4Service/MT4Service.Overview.md) - نمای نوع‌دار + کمک‌کننده‌های معامله
- [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md) - API سطح بالای Sugar (حدود ۶۰ متد)
- [مرجع کاربرد ENUMها](ENUMS_USAGE_REFERENCE.md) - همه ENUMها در یک جا
- [مرجع کدهای بازگشتی](RETURN_CODES_REFERENCE.md) - کدهای خطا / بازگشتی

## 🔑 پیکربندی

### settings.json

فایل `examples/0_common/settings.json` را ویرایش کنید:

```json
{
  "user": 591129415,
  "password": "YourPassword",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "MetaQuotes-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

### بازنویسی با متغیرهای محیطی

`examples/0_common/demo_helpers.py` اجازه می‌دهد دو متغیر محیطی در صورت تنظیم، فایل را
بازنویسی کنند (برای CI یا تعویض سرور بدون ویرایش JSON مفید است):

```bash
# Linux/Mac
export MRPC_API_KEY=mrpc_live_...
export MRPC_GRPC_SERVER=mt4.mrpc.pro:443

# Windows PowerShell
$env:MRPC_API_KEY="mrpc_live_..."
$env:MRPC_GRPC_SERVER="mt4.mrpc.pro:443"
```

## نکته‌ها

1. **ساده شروع کنید** - هر بار فقط یک نمونه را از حالت توضیح خارج کنید
2. **از Sugar API استفاده کنید** - `buy_market(..., sl_pips=, tp_pips=)` و `calc_lot_by_risk()` از فراخوانی‌های سطح پایین آسان‌ترند
3. **استثناها را مدیریت کنید** - فراخوانی‌های معاملاتی را در `try/except` بپیچید
4. **روی دمو آزمایش کنید** - ابتدا مطمئن شوید روی حساب دمو هستید
5. **مستندات را بخوانید** - [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) کدهای خطا را توضیح می‌دهد
6. **از async/await استفاده کنید** - همه متدها ناهمگام هستند
7. **راهنمای نوع** - به تکمیل خودکار IDE تکیه کنید
8. **نمونه‌ها را بررسی کنید** - پوشه `examples/` مجموعه کاملی از نمونه‌های کارآمد دارد

## اشتباه‌های رایج

[X] **فراموش کردن await**
```python
q = sugar.last_quote("EURUSD")  # await را فراموش نکنید!
```

[+] **همیشه از await استفاده کنید**
```python
q = await sugar.last_quote("EURUSD")
```

[X] **ارسال lots به‌صورت موقعیتی**
```python
ticket = await sugar.buy_market("EURUSD", 0.01)  # lots فقط کلیدواژه‌ای است!
```

[+] **lots را به‌صورت کلیدواژه ارسال کنید**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)
```

[X] **مدیریت نکردن استثناها**
```python
ticket = await sugar.buy_market("EURUSD", lots=0.01)  # بدون try/except!
```

[+] **همیشه استثناها را مدیریت کنید**
```python
try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"سفارش باز شد: #{ticket}")
except Exception as e:
    print(f"خطا: {e}")
```

## دریافت کمک

- **نوع‌های Protobuf**: پوشه `package/MetaRpcMT4/` را برای همه تعریف‌های protobuf بررسی کنید
- **کدهای خطا**: به [RETURN_CODES_REFERENCE.md](RETURN_CODES_REFERENCE.md) مراجعه کنید
- **نمونه‌ها**: پوشه `examples/` را برای کد کارآمد بررسی کنید
- **مستندات API**: بخش مرجع API را ببینید

## مثال: تابع کامل سندباکس

این نمونه، تابع واقعی `run_user_code(account, service, sugar)` را در
`examples/5_usercode/17_usercode.py` بازتاب می‌دهد — اتصال از قبل برای شما انجام شده است، پس
فقط منطق را اضافه کنید:

```python
async def run_user_code(account, service, sugar):
    """سندباکس شما. `account`، `service` و `sugar` متصل و آماده‌اند."""

    # وضعیت حساب
    try:
        summary = await service.account_summary()
        print(f"موجودی: {summary.account_balance:.2f} {summary.account_currency}")
    except Exception as e:
        print(f"خطای موجودی: {e}")
        return

    # اندازه لات بر اساس ریسک (۱٪ با حد ضرر ۵۰ پیپ)
    try:
        lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=1.0, stop_pips=50)
    except Exception as e:
        print(f"خطای اندازه لات: {e}")
        return

    # باز کردن سفارش بازار با SL/TP بر حسب پیپ
    try:
        ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
        print(f"[OK] سفارش باز شد: #{ticket} با {lots:.2f} لات")
    except Exception as e:
        print(f"خطای سفارش: {e}")
        return

    print("اجرای استراتژی تمام شد!")
```

**معاملات خوبی داشته باشید!**
