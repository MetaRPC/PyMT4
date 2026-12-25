# مرجع خطا / کدهای بازگشتی MT4 - Python

## 🛡️ MT4 چگونه خطاها را گزارش می‌کند

برخلاف MT5 (که در هر نتیجهٔ معامله یک `returned_code` عددی / `TRADE_RETCODE_*` برمی‌گرداند)، **MT4 شکست‌ها را به‌صورت استثناهای Python گزارش می‌کند**. یک فراخوانی معاملاتی یا:

- **موفق می‌شود** — و داده‌اش را برمی‌گرداند (مثلاً `order_send` یک تیکت برمی‌گرداند)، یا
- **شکست می‌خورد** — و استثنایی حاوی خطای ساخت‌یافته پرتاب می‌کند.

> در PyMT4 **هیچ** فیلد `returned_code` و **هیچ** ثابت `TRADE_RETCODE_*` وجود ندارد. کدهای خطای کلاسیک MQL4 در enum `MqlErrorCode` قرار دارند (پایین‌تر را ببینید).

### مثال سریع

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"✓ سفارش باز شد: #{ticket}")
except ApiExceptionMT4 as e:
    # e.error همان Error ساخت‌یافتهٔ protobuf است
    print(f"✗ معامله ناموفق بود: {e.error.mql_error_description} "
          f"(کد {e.error.mql_error_int_code})")
```

**نکتهٔ کلیدی:** نبود استثنا یعنی معامله انجام شده است؛ استثنا به شما می‌گوید معامله *چرا* انجام نشده است.

---

## کدها از کجا می‌آیند؟

کدهای خطا همان **کدهای خطای استاندارد MQL4** هستند که در enum مربوط به protobuf با نام
`MqlErrorCode` داخل `package/MetaRpcMT4/mrpc_mt4_error_pb2.py` تعریف شده‌اند. این کدها را
سرور معاملاتی برمی‌گرداند و با کدهایی که `GetLastError()` داخل یک EA مربوط به MQL4 برمی‌گرداند یکسان‌اند.

---

## خطاها چگونه در API ظاهر می‌شوند

### سطح پایین — `MT4Account`

`MT4Account` دو نوع استثنا پرتاب می‌کند (تعریف‌شده در `MetaRpcMT4.mt4_account`):

| استثنا | زمان |
|-----------|------|
| `ConnectExceptionMT4` | متدی پیش از `connect_by_server_name` / `connect_by_host_port` فراخوانی شده باشد |
| `ApiExceptionMT4` | سرور برای درخواست خطا برگردانده باشد |

`ApiExceptionMT4.error` یک پیام protobuf از نوع `Error` با این فیلدها است:

| فیلد | نوع | معنا |
|-------|------|---------|
| `type` | `ErrorType` | دستهٔ سطح بالا: `MRPC`، `MRPC_VALIDATION`، `MRPC_TIMEOUT`، `TERMINAL_API_TIMEOUT`، … |
| `error_code` | `string` | کد خطای درگاه (مثلاً `GETTING_CONNECTION_EX_DATA_FROM_INCOMING_REQUEST_ERROR`) |
| `error_message` | `string` | پیام درگاه به‌صورت خوانا برای انسان |
| `mql_error_code` | `MqlErrorCode` | خطای نمادین MQL4 (مثلاً `ERR_NOT_ENOUGH_MONEY`) |
| `mql_error_int_code` | `int` | خطای عددی MQL4 (مثلاً `134`) |
| `mql_error_description` | `string` | توضیح خطای MQL4 |
| `stack_trace` | `string` | رد پشته در سمت سرور (عیب‌یابی) |
| `command_type_name` | `string` | اینکه کدام RPC خطا را تولید کرده است |

### سطح بالا — `MT4Service` / `MT4Sugar`

لایهٔ Sugar خطاهای سمت سرور را به استثناهای دامنه از
`app/Helper/errors.py` ترجمه می‌کند:

| استثنا | پرتاب‌شده برای (بر اساس زمینه) |
|-----------|-------------------------|
| `OrderRejected` | شکست‌های `order_send` / `place_order` |
| `ModifyRejected` | شکست‌های `order_modify` / `order_close_delete` / `order_close_by` |
| `ConnectivityError` | مشکلات اتصال مجدد / نشست / دست‌دهی |
| `RateLimitExceeded` | فعال شدن محافظ محدودیت نرخ در سمت کلاینت |
| `MT4Error` | کلاس پایه / هر مورد دیگر |

هر `MT4Error` ویژگی‌های اختیاری `.code` و `.details` دارد و پیام آن
خطای اصلی سطح پایین را دربر می‌گیرد.

---

## کدهای خطای MQL4 (`MqlErrorCode`)

### سرور معاملاتی و کدهای رایج

| کد | ثابت | معنا |
|------|----------|---------|
| **0** | `ERR_NO_ERROR` | بدون خطا (موفقیت) |
| **1** | `ERR_NO_RESULT` | بدون خطا، اما نتیجه نامشخص |
| **2** | `ERR_COMMON_ERROR` | خطای عمومی |
| **3** | `ERR_INVALID_TRADE_PARAMETERS` | پارامترهای معامله نامعتبر |
| **4** | `ERR_SERVER_BUSY` | سرور معاملاتی مشغول است |
| **5** | `ERR_OLD_VERSION` | نسخهٔ قدیمی ترمینال |
| **6** | `ERR_NO_CONNECTION` | اتصال به سرور معاملاتی برقرار نیست |
| **7** | `ERR_NOT_ENOUGH_RIGHTS` | مجوز کافی نیست |
| **8** | `ERR_TOO_FREQUENT_REQUESTS` | درخواست‌ها بیش از حد پرتکرارند |
| **9** | `ERR_MALFUNCTIONAL_TRADE` | عملیات معاملاتی معیوب |
| **64** | `ERR_ACCOUNT_DISABLED` | حساب غیرفعال است |
| **65** | `ERR_INVALID_ACCOUNT` | حساب نامعتبر |
| **128** | `ERR_TRADE_TIMEOUT` | مهلت معامله به پایان رسید |
| **129** | `ERR_INVALID_PRICE` | قیمت نامعتبر |
| **130** | `ERR_INVALID_STOPS` | حدهای نامعتبر (SL/TP خیلی نزدیک به قیمت) |
| **131** | `ERR_INVALID_TRADE_VOLUME` | حجم معامله نامعتبر |
| **132** | `ERR_MARKET_CLOSED` | بازار بسته است |
| **133** | `ERR_TRADE_DISABLED` | معامله غیرفعال است |
| **134** | `ERR_NOT_ENOUGH_MONEY` | موجودی کافی نیست |
| **135** | `ERR_PRICE_CHANGED` | قیمت تغییر کرد |
| **136** | `ERR_OFF_QUOTES` | بدون قیمت (قیمتی در دسترس نیست) |
| **137** | `ERR_BROKER_BUSY` | کارگزار مشغول است |
| **138** | `ERR_REQUOTE` | قیمت‌گذاری مجدد |
| **139** | `ERR_ORDER_LOCKED` | سفارش قفل شده است |
| **140** | `ERR_LONG_POSITIONS_ONLY_ALLOWED` | فقط موقعیت‌های خرید مجاز است |
| **141** | `ERR_TOO_MANY_REQUESTS` | درخواست‌های بیش از حد |
| **145** | `ERR_TRADE_MODIFY_DENIED` | تغییر رد شد (سفارش خیلی نزدیک به بازار است) |
| **146** | `ERR_TRADE_CONTEXT_BUSY` | زمینهٔ معامله مشغول است |
| **147** | `ERR_TRADE_EXPIRATION_DENIED` | تنظیم انقضا توسط کارگزار رد شد |
| **148** | `ERR_TRADE_TOO_MANY_ORDERS` | سفارش‌های باز / معلق بیش از حد |
| **149** | `ERR_TRADE_HEDGE_PROHIBITED` | پوشش ریسک ممنوع است |
| **150** | `ERR_TRADE_PROHIBITED_BY_FIFO` | ممنوع به‌خاطر قاعدهٔ FIFO |

> کدهای **4000+** (`ERR_NO_MQLERROR`، `ERR_ZERO_DIVIDE`، …) خطاهای *زمان اجرای* MQL4 هستند
> و به‌ندرت در معامله از طریق API ظاهر می‌شوند. enum کامل 112 ورودی دارد — برای فهرست کامل،
> `MqlErrorCode` را در `mrpc_mt4_error_pb2` بررسی کنید.

---

## بررسی خطاها

### سطح پایین (`MT4Account`)

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

try:
    result = await account.order_send(request)
    print(f"✓ سفارش #{result.ticket} @ {result.price:.5f}")
except ApiExceptionMT4 as e:
    code = e.error.mql_error_int_code
    if code == err_pb2.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:   # 134
        print("موجودی کافی نیست — حجم را کم کنید یا مارجین اضافه کنید")
    elif code == err_pb2.MqlErrorCode.ERR_MARKET_CLOSED:    # 132
        print("بازار بسته است — در ساعات معاملاتی دوباره تلاش کنید")
    else:
        print(f"معامله ناموفق بود: {e.error.mql_error_description} (کد {code})")
```

### سطح بالا (`MT4Sugar`)

```python
from app.Helper.errors import OrderRejected, MT4Error

try:
    ticket = await sugar.buy_market("GBPUSD", lots=0.5)
    print(f"✓ سفارش #{ticket} باز شد")
except OrderRejected as e:
    print(f"سفارش رد شد: {e}")      # پیام خطای سرور را دربر می‌گیرد
    print(f"جزئیات: {e.details}")     # بار داده (نماد، لات، …)
except MT4Error as e:
    print(f"خطای SDK: {e}")
```

---

## تلاش مجدد برای خطاهای گذرا

برخی کدها **موقت** هستند و تلاش مجدد برای آن‌ها امن است (ترجیحاً با تأخیر کوتاه):

`ERR_SERVER_BUSY` (4)، `ERR_NO_CONNECTION` (6)، `ERR_TOO_FREQUENT_REQUESTS` (8)،
`ERR_TRADE_TIMEOUT` (128)، `ERR_PRICE_CHANGED` (135)، `ERR_OFF_QUOTES` (136)،
`ERR_BROKER_BUSY` (137)، `ERR_REQUOTE` (138)، `ERR_TRADE_CONTEXT_BUSY` (146)،
`ERR_TOO_MANY_REQUESTS` (141).

```python
import asyncio
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err_pb2

RETRYABLE = {
    err_pb2.MqlErrorCode.ERR_SERVER_BUSY,
    err_pb2.MqlErrorCode.ERR_NO_CONNECTION,
    err_pb2.MqlErrorCode.ERR_TOO_FREQUENT_REQUESTS,
    err_pb2.MqlErrorCode.ERR_TRADE_TIMEOUT,
    err_pb2.MqlErrorCode.ERR_PRICE_CHANGED,
    err_pb2.MqlErrorCode.ERR_OFF_QUOTES,
    err_pb2.MqlErrorCode.ERR_BROKER_BUSY,
    err_pb2.MqlErrorCode.ERR_REQUOTE,
    err_pb2.MqlErrorCode.ERR_TRADE_CONTEXT_BUSY,
}

async def buy_with_retry(sugar, symbol, lots, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return await sugar.buy_market(symbol, lots=lots)
        except ApiExceptionMT4 as e:
            if e.error.mql_error_int_code in RETRYABLE and attempt < max_retries:
                await asyncio.sleep(attempt)   # 1s, 2s, …
                continue
            raise
    raise RuntimeError(f"پس از {max_retries} تلاش ناموفق بود")
```

خطاهای **دائمی** (تلاش مجدد نکنید): `ERR_NOT_ENOUGH_MONEY` (134)،
`ERR_INVALID_STOPS` (130)، `ERR_INVALID_TRADE_VOLUME` (131)،
`ERR_MARKET_CLOSED` (132)، `ERR_TRADE_DISABLED` (133). درخواست یا شرایط را اصلاح کنید.

---

## بهترین روش‌ها

### ✅ انجام دهید

1. **فراخوانی‌های معاملاتی را در `try/except` بپیچید** — MT4 شکست‌ها را این‌گونه گزارش می‌کند.
2. **`e.error.mql_error_int_code` را بررسی کنید** تا بر اساس دلیل دقیق شاخه‌بندی کنید.
3. **از enum `MqlErrorCode` استفاده کنید** به‌جای اعداد جادویی (`ERR_NOT_ENOUGH_MONEY`، نه `134`).
4. **فقط کدهای گذرا را با تأخیر کوتاه دوباره امتحان کنید.**

### ❌ انجام ندهید

1. **`returned_code` را پایش نکنید** — MT4 چنین فیلدی ندارد؛ تیکت برگشتی خودش به‌معنای موفقیت است.
2. **خطاهای دائمی را دوباره امتحان نکنید** (موجودی ناکافی، حدهای نامعتبر، بازار بسته).
3. **استثناها را بی‌صدا نادیده نگیرید** — `e.error.mql_error_description` را ثبت کنید.

---

## جدول مرجع سریع

| دسته | کدها | اقدام |
|----------|-------|--------|
| **موفقیت** | 0 (`ERR_NO_ERROR`) + تیکت برگشتی | ادامه دهید |
| **گذرا** | 4، 6، 8، 128، 135، 136، 137، 138، 141، 146 | با تأخیر دوباره امتحان کنید |
| **درخواست نامعتبر** | 3، 129، 130، 131 | پارامترها را اصلاح کنید |
| **محدودیت‌ها** | 132، 133، 140، 149، 150 | شرایط معاملاتی را بررسی کنید |
| **سقف‌ها** | 134، 148 | حجم را کم کنید / سفارش‌ها را ببندید |
| **حساب / مجوزها** | 7، 64، 65 | حساب و مجوزها را بررسی کنید |

---

## همچنین ببینید

- [مرجع استفاده از ENUMها](ENUMS_USAGE_REFERENCE.md) - همهٔ enumهای protobuf
- [مرجع API مربوط به MT4Account](../MT4Account/MT4Account.Master.Overview.md) - API سطح پایین
- [راهنمای سندباکس کد کاربر](USERCODE_SANDBOX_GUIDE.md) - الگوهای مدیریت خطا در عمل
