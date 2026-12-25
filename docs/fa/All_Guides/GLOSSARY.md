# واژه‌نامه PyMT4

> اصطلاحات و مفاهیم ویژه پروژه. این واژه‌نامه معماری PyMT4، اجزا، و واژگان خودکارسازی معاملات را که در سراسر پایگاه کد به کار رفته‌اند پوشش می‌دهد.

---

## 🏗️ اصطلاحات معماری

### معماری سه‌لایه

الگوی طراحی اصلی PyMT4 با سه سطح انتزاع:

- **لایه ۱ (MT4Account):** ارتباط سطح‌پایین gRPC با ترمینال MT4
- **لایه ۲ (MT4Service):** نمای نوع‌دار روی MT4Account همراه با کمک‌کننده‌های کاربردی معامله
- **لایه ۳ (MT4Sugar):** API سطح‌بالای تک‌خطی با الگوهای آماده

---

### MT4Account

**🔹 لایه ۱ - API سطح‌پایین**

لایه پایه که دسترسی مستقیم به ترمینال MT4 را از طریق پروتکل gRPC فراهم می‌کند.

**ویژگی‌های اصلی:**

- فراخوانی‌های خام gRPC به ترمینال MT4
- پایداری اتصال داخلی با اتصال مجدد خودکار (`execute_with_reconnect`)
- کار با اشیای Request/Response مربوط به protobuf
- کنترل کامل، پیچیدگی حداکثری
- **۱۸ متد اصلی API** (حساب، سفارش‌ها، تاریخچه، نمادها/نقل‌قول‌ها، معامله، جریان‌سازی) به‌علاوه کمک‌کننده‌های اتصال و جریان
- بازگرداندن اشیای Data مربوط به protobuf
- مدیریت نشست از طریق GUID نشست ترمینال (`terminalInstanceGuid`)

**زمان استفاده:** کاربران پیشرفته‌ای که به کنترل دقیق، یکپارچه‌سازی سفارشی، یا ساخت پوشش‌های سفارشی نیاز دارند.

**محل:** `package/MetaRpcMT4/mt4_account.py` (حدود ۱۲۰۰ خط)

**مستندات:** [مرجع API مربوط به MT4Account](../MT4Account/MT4Account.Master.Overview.md)


---

### MT4Service
**🔸 لایه ۲ - نمای نوع‌دار**

لایه میانی که امضاهای ساده‌شده متد را بدون کد تکراری proto فراهم می‌کند.

**ویژگی‌های اصلی:**

- پوشش **هر ۱۸ عملیات MT4Account** به‌صورت یک‌به‌یک (همان نام‌ها: `account_summary`، `opened_orders`، `orders_history`، `order_send`، `quote`، …)
- افزودن **کمک‌کننده‌های معامله** کاربردی: `buy_market` / `sell_market` / `buy_limit` / `sell_limit` / `buy_stop` / `sell_stop`، `close`، `close_by`، `close_partial`، `modify_sl_tp`
- `order_send_with_defaults` / `set_trade_defaults` برای پیش‌فرض‌های مشترک سفارش
- در دسترس قرار دادن لایه سطح‌بالا از طریق ویژگی `service.sugar`
- هدف اصلی: لایه میان‌افزار معماری که MT4Sugar روی آن ساخته شده است

**زمان استفاده:** ساخت استراتژی‌های سفارشی که به کنترل بیشتر از Sugar و کد تکراری کمتر از MT4Account نیاز دارند.

**محل:** `app/MT4Service.py` (حدود ۹۸۵ خط)

**مستندات:** [نمای کلی MT4Service](../MT4Service/MT4Service.Overview.md)


---

### MT4Sugar
**🔺 لایه ۳ - API کاربردی**

API سطح‌بالا برای عملیات رایج معاملاتی.

**ویژگی‌های اصلی:**

- پشتیبانی از مدیر زمینه ناهمگام (`async with MT4Sugar(service) as sugar`)
- کمک‌کننده‌های مبتنی بر پیپ (`sl_pips` / `tp_pips`، `pips_to_price`، `price_to_pips`)
- ورود یکپارچه سفارش (`place_order`) با پیش‌فرض‌های هوشمند (`set_defaults` / `with_defaults`)
- عملیات تک‌خطی و ناظرهای پس‌زمینه
- راهنمای نوع در همه‌جا
- **حدود ۶۰ متد سطح‌بالا**
- **بهترین نقطه شروع** برای بیشتر کاربردها

**قابلیت‌های اصلی:**

- `buy_market(symbol, lots=...)` - یک خط برای باز کردن سفارش بازار
- `calc_lot_by_risk(symbol, risk_percent, stop_pips)` - اندازه‌گذاری خودکار لات بر اساس ریسک
- `buy_market(symbol, lots=..., sl_pips=..., tp_pips=...)` - باز کردن با SL/TP بر حسب پیپ
- `set_trailing_stop(ticket, distance_pips=...)` - دنبال‌کردن به سبک سمت سرور
- `close_all(symbol=...)` - بستن گروهی / خروج اضطراری

**زمان استفاده:** توسعه سریع، نمونه‌سازی، استراتژی‌های ساده، اسکریپت‌های کوتاه.

**محل:** `app/MT4Sugar.py` (حدود ۲۲۳۰ خط)

**مستندات:** [مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)


---

## 🧩 مفاهیم ویژه Python

### الگوی Async/Await
مدل برنامه‌نویسی ناهمگام داخلی Python.

**همه متدهای PyMT4 از نوع async هستند:**
```python
import asyncio
from MetaRpcMT4.mt4_account import MT4Account

async def main():
    # ساخت و اتصال
    account = MT4Account(user=user, password=password, grpc_server="mt4.mrpc.pro:443")
    await account.connect_by_server_name(server_name, base_chart_symbol="EURUSD", timeout_seconds=30)

    # برای همه عملیات ناهمگام باید از 'await' استفاده شود
    summary = await account.account_summary()
    print(f"موجودی: {summary.account_balance}")

    orders = await account.opened_orders()

    await account.channel.close()

# اجرای تابع async
asyncio.run(main())
```

**چرا async؟**

- ورودی/خروجی غیرمسدودکننده برای فراخوانی‌های gRPC
- کارایی بهتر برای چند عملیات
- توانایی مدیریت کارآمد داده‌های جریانی
- الگوی استاندارد Python برای عملیات شبکه

**مستندات:** [Python asyncio](https://docs.python.org/3/library/asyncio.html)

---

### Dataclassها
ظرف‌های داده ساخت‌یافته Python.

**لایه Strategy از پیش‌تنظیم‌های `@dataclass` استفاده می‌کند** تا پیکربندی تمیز و نوع‌دار باشد:
```python
from dataclasses import dataclass

@dataclass
class StrategyPreset:
    symbol: str
    use_market: bool = True
    entry_price: float | None = None
    lots: float | None = None
    magic: int = 0
    deviation_pips: float = 2.0
    comment: str | None = None

@dataclass
class RiskPreset:
    risk_percent: float
    sl_pips: float
    tp_pips: float | None = None
    trailing_pips: float | None = None
    be_trigger_pips: float | None = None
    be_plus_pips: float | None = None
```

> داده‌های حساب (`account_summary`) به‌صورت یک **شیء protobuf** برمی‌گردند، نه یک dataclass.
> به فیلدهای نوع‌دار آن مستقیماً دسترسی پیدا کنید:

```python
summary = await service.account_summary()
print(summary.account_balance)       # float
print(summary.account_equity)        # float
print(summary.account_margin_free)   # float
```

**مزایای dataclassها:**

- راهنمای نوع برای تکمیل خودکار IDE
- دسترسی تمیز به ویژگی‌ها (بدون کلید دیکشنری)
- `__repr__` و `__eq__` خودکار

---

### مولدهای ناهمگام
روش Python برای جریان‌سازی ناهمگام داده.

**متدهای جریان‌سازی سطح‌پایین، مولدهای ناهمگام برمی‌گردانند:**
```python
# جریان‌سازی یک مولد ناهمگام برمی‌گرداند
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")

    # می‌توان هر زمان حلقه را شکست
    if some_condition:
        break

# پاک‌سازی خودکار هنگام خروج از حلقه
```

**قواعد حیاتی:**

- برای مصرف داده از `async for` استفاده کنید
- وقتی حلقه را می‌شکنید، مولد به‌طور خودکار متوقف می‌شود
- نیازی به پاک‌سازی دستی نیست

**نمونه با مهلت زمانی:**
```python
import asyncio

try:
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        tick = tick_data.symbol_tick
        await asyncio.wait_for(process_tick(tick), timeout=5.0)
except asyncio.TimeoutError:
    print("مهلت پردازش به پایان رسید")
```

---

### خواندن وضعیت حساب
MT4Sugar موجودی/ارزش خالص را به‌صورت ویژگی در دسترس **نمی‌گذارد**. وضعیت حساب از
`account_summary()` می‌آید (از طریق Service یا Account) که یک شیء protobuf برمی‌گرداند:

```python
summary = await service.account_summary()

balance      = summary.account_balance
equity       = summary.account_equity
margin        = summary.account_margin
free_margin   = summary.account_margin_free
margin_level  = summary.account_margin_level
```

برای قیمت‌های زنده، از کمک‌کننده‌های نقل‌قول Sugar استفاده کنید:

```python
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")    # (bid + ask) / 2
spr = await sugar.spread_pips("EURUSD")  # اسپرد بر حسب پیپ
```

---

### مدیرهای زمینه
الگوی Python برای پاک‌سازی خودکار منابع.

**MT4Sugar از `async with` پشتیبانی می‌کند:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)

service = MT4Service(account)

# استفاده از sugar با مدیر زمینه
async with MT4Sugar(service) as sugar:
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

# پاک‌سازی دستی کانال همچنان توصیه می‌شود
await account.channel.close()
```

**چرا مدیر زمینه؟**

- ساختار کد تمیزتر
- الگوی استاندارد Python
- استفاده محدود به دامنه از منابع

**مهم: پاک‌سازی دستی کانال**

`account.channel` اتصال gRPC به ترمینال MT4 است. `await account.channel.close()` را فراخوانی کنید تا:

- اتصال پایدار gRPC بسته شود
- منابع شبکه آزاد شوند
- از نشت اتصال جلوگیری شود

**الگوی توصیه‌شده با پاک‌سازی درست:**

```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )

    service = MT4Service(account)
    sugar = service.sugar

    # کار را اینجا انجام دهید
    q = await sugar.last_quote("EURUSD")
    ticket = await sugar.buy_market("EURUSD", lots=0.01)

finally:
    await account.channel.close()  # همیشه پاک‌سازی کنید
```

---

## 📦 مفاهیم فنی

### نرمال‌سازی
تنظیم پارامترهای معاملاتی مطابق الزامات کارگزار.

**چه چیزهایی نرمال می‌شوند:**

- **حجم‌ها (لات‌ها):** گرد شدن به گام حجم کارگزار (مثلاً 0.01)
- **قیمت‌ها:** گرد شدن به رقم‌ها/اندازه تیک نماد (مثلاً ۵ رقم اعشار برای EURUSD)

**در PyMT4:** MT4Sugar کمک‌کننده‌های صریح در دسترس می‌گذارد تا نیازی به حدس زدن نباشد:

```python
# گرد کردن اندازه لات به گام حجم کارگزار
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02

# گرد کردن قیمت به رقم‌های نماد
price = await sugar.normalize_price("EURUSD", 1.09876543)  # -> 1.09877

# اندازه پوینت / پیپ برای نماد
point = await sugar.point("EURUSD")       # مثلاً 0.00001 (کارگزار ۵رقمی)
pip   = await sugar.pip_size("EURUSD")    # مثلاً 0.0001
```

> `buy_market` / `buy_limit` / … لات‌ها و قیمت‌ها را در داخل نرمال می‌کنند، بنابراین
> نرمال‌سازی دستی فقط برای محاسبات خودتان لازم است.

---

### محاسبه لات بر اساس ریسک
محاسبه اندازه موقعیت بر اساس ریسک حساب به‌جای اندازه لات ثابت.

**متدها (MT4Sugar):**

```python
# اندازه لات برای درصد ریسک مشخص و فاصله SL بر حسب پیپ
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# باز کردن با لات مبتنی بر ریسک
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)

# ریسک پولی برای لات مشخص + فاصله SL
cash_risk = await sugar.calc_cash_risk("EURUSD", lots=0.10, stop_pips=50)
```

**کاربرد:** مدیریت ریسک یکنواخت در همه معاملات.

---

### پوینت در برابر پیپ
**پوینت:** کوچک‌ترین حرکت قیمت برای یک نماد (۱ تیک).

**پیپ:** واحد سنتی فارکس (0.0001 برای بیشتر جفت‌ها).

**رابطه:**

- **کارگزاران ۵رقمی:** ۱ پیپ = ۱۰ پوینت (EURUSD: 1.10000 → 1.10010 = ۱ پیپ)
- **کارگزاران ۳رقمی:** ۱ پیپ = ۱۰ پوینت (USDJPY: 110.000 → 110.010 = ۱ پیپ)

**در PyMT4:** MT4Sugar **اولویت را به پیپ می‌دهد** — با کمک‌کننده‌ها تبدیل کنید به‌جای محاسبه دستی:

```python
# اندازه پیپ / اندازه پوینت
pip   = await sugar.pip_size("EURUSD")              # 0.0001
point = await sugar.point("EURUSD")                 # 0.00001

# تبدیل پیپ <-> اختلاف مطلق قیمت
delta = await sugar.pips_to_price("EURUSD", 20)     # 20 pips -> 0.0020
pips  = await sugar.price_to_pips("EURUSD", 0.0020) # 0.0020  -> 20 pips
```

---

### ورود سفارش مبتنی بر پیپ
باز کردن سفارش‌ها با SL/TP بیان‌شده بر حسب پیپ (آشنا برای معامله‌گران فارکس).

**متدها (MT4Sugar):**

```python
# سفارش‌های بازار با SL/TP بر حسب پیپ
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=20, tp_pips=30)
ticket = await sugar.sell_market("GBPUSD", lots=0.01, sl_pips=20, tp_pips=30)

# سفارش‌های معلق: قیمت مطلق + SL/TP بر حسب پیپ
ask = (await sugar.last_quote("EURUSD"))["ask"]
ticket = await sugar.buy_limit("EURUSD", price=ask - 0.0020, lots=0.01, sl_pips=15, tp_pips=30)

bid = (await sugar.last_quote("EURUSD"))["bid"]
ticket = await sugar.sell_limit("EURUSD", price=bid + 0.0020, lots=0.01, sl_pips=15, tp_pips=30)
```

> می‌توانید به‌جای گونه‌های پیپی، `sl_price=` / `tp_price=` مطلق را هم بفرستید.

---

### حد ضرر متحرک
حد ضرر پویا که قیمت را در جهت سود دنبال می‌کند.

**در PyMT4:** MT4Sugar یک کارگر دنبال‌کننده پس‌زمینه را برای شما اجرا می‌کند:

```python
# شروع دنبال‌کردن: SL را حدود ۲۰ پیپ پشت قیمت نگه دارید، با گام‌های ۵ پیپی به‌روز کنید
await sugar.set_trailing_stop(ticket, distance_pips=20, step_pips=5)

# توقف دنبال‌کردن آن تیکت
await sugar.unset_trailing_stop(ticket)
```

**کاربرد:** قفل کردن سود در بازارهای رونددار.

---

### سربه‌سر
انتقال حد ضرر به قیمت ورود (یا فراتر از آن) برای حذف ریسک.

**متدها (MT4Sugar):**
```python
# محاسبه قیمت سربه‌سر از قیمت ورود (کمک‌کننده همگام — بدون await)
bp = sugar.breakeven_price(entry_price=1.10000, commission=0.0, swap=0.0)

# انتقال خودکار SL به سربه‌سر وقتی سفارش به‌اندازه کافی در سود باشد
await sugar.auto_breakeven(ticket, trigger_pips=40, plus_pips=1)

# یا انتقال دستی SL به یک قیمت مطلق
await sugar.modify_sl_tp_by_price(ticket, sl_price=bp)
```

---

### پوشش ریسک
باز کردن سفارش مخالف برای قفل کردن سطح فعلی سود/زیان.

**پیاده‌سازی:**
```python
# سفارش اصلی
buy_ticket = await sugar.buy_market("EURUSD", lots=0.10)

# ... قیمت برخلاف شما حرکت می‌کند ...

# پوشش ریسک
sell_ticket = await sugar.sell_market("EURUSD", lots=0.10)
```

**هشدار:** همه کارگزاران/مقررات پوشش ریسک را مجاز نمی‌دانند. کارگزاران آمریکا معمولاً از آن پشتیبانی نمی‌کنند.

---

### سفارش معلق
سفارشی که وقتی قیمت به سطح مشخصی برسد به‌طور خودکار اجرا می‌شود.

**انواع:**

- **BUY LIMIT:** خرید در قیمتی پایین‌تر از قیمت فعلی (انتظار اصلاح، سپس صعود)
- **SELL LIMIT:** فروش در قیمتی بالاتر از قیمت فعلی (انتظار رشد، سپس نزول)
- **BUY STOP:** خرید در قیمتی بالاتر از قیمت فعلی (شکست به بالا)
- **SELL STOP:** فروش در قیمتی پایین‌تر از قیمت فعلی (شکست به پایین)

**متدها (MT4Sugar):**
```python
# خرید محدود بدون SL/TP
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01)

# خرید محدود با SL/TP بر حسب پیپ
ticket = await sugar.buy_limit("EURUSD", price=1.09950, lots=0.01, sl_pips=15, tp_pips=30)

# فروش توقف با SL/TP مطلق
ticket = await sugar.sell_stop("EURUSD", price=1.09950, lots=0.01,
                               sl_price=1.10000, tp_price=1.09900)

# لغو سفارش‌های معلق (با فیلتر اختیاری نماد/magic)
await sugar.cancel_pendings(symbol="EURUSD")
```

---

## 🔌 اصطلاحات gRPC و پروتکل

### gRPC
چارچوب RPC (فراخوانی رویه از راه دور) با کارایی بالا که از HTTP/2 استفاده می‌کند.

**در PyMT4:**

- لایه MT4Account درخواست‌های gRPC را به درگاه MetaRPC می‌فرستد
- الگوی Request/Response برای همه عملیات
- Async/await برای فراخوانی‌های غیرمسدودکننده

**راه‌اندازی اتصال:**
```python
account = MT4Account(
    user=12345678,
    password="password",
    grpc_server="mt4.mrpc.pro:443",
)

await account.connect_by_server_name(
    server_name="EGlobal-Demo",
    base_chart_symbol="EURUSD",
)
```

**مستندات:** [gRPC Python](https://grpc.io/docs/languages/python/)

---

### Protobuf
Protocol Buffers - قالب سریال‌سازی داده گوگل که به زبان برنامه‌نویسی وابسته نیست.

**در PyMT4:**

- همه متدهای MT4Account از پیام‌های Request/Response مربوط به protobuf استفاده می‌کنند
- تولیدشده در ماژول‌های `MetaRpcMT4.mt4_term_api_*_pb2`
- سریال‌سازی دودویی کارآمد، ساختار پیام نوع‌ایمن

**نمونه:**

```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2

# مقادیر ENUM روی ماژول‌های pb2 تولیدشده قرار دارند
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY
```

> MT4Account اشیای Data مربوط به protobuf را برمی‌گرداند. MT4Service و MT4Sugar بخش‌هایی را
> که معمولاً لازم دارید به نوع‌های ساده Python باز می‌کنند (float، int، dict، تیکت int).

---

### کدهای بازگشتی و خطاها
نحوه نمایان شدن شکست معاملات در PyMT4.

- **MT4Account** وقتی سرور خطا برگرداند `ApiExceptionMT4` را پرتاب می‌کند، و
  اگر متدی را پیش از اتصال فراخوانی کنید `ConnectExceptionMT4` را پرتاب می‌کند.
- **MT4Sugar** زیرکلاس‌های `MT4Error` را (`OrderRejected`، `ModifyRejected`،
  `ConnectivityError`، `RateLimitExceeded`) با جزئیات ساخت‌یافته پرتاب می‌کند.
- کمک‌کننده‌های سفارش در صورت موفقیت **شماره تیکت** (`int`) را برمی‌گردانند.

**نمونه:**

```python
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from app.Helper.errors import OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"معامله موفق بود! تیکت: {ticket}")
except OrderRejected as e:
    print(f"سفارش رد شد: {e}")
except ApiExceptionMT4 as e:
    print(f"خطای سرور: {e}")
```

**مستندات:** [مرجع کدهای بازگشتی](RETURN_CODES_REFERENCE.md)

---

### 📡 الگوی جریان‌سازی
جریان‌های داده بلادرنگ.

**سطح‌پایین (مولدهای ناهمگام روی MT4Account):**
```python
# جریان داده تیک
async for tick_data in account.on_symbol_tick(["EURUSD"]):
    tick = tick_data.symbol_tick
    print(f"Bid: {tick.bid}, Ask: {tick.ask}")
    if should_stop:
        break  # پاک‌سازی خودکار

# جریان رویدادهای معامله
async for ev in account.on_trade():
    print(f"نوع: {ev.type}")

# جریان به‌روزرسانی سود/زیان سفارش‌های باز
async for ev in account.on_opened_orders_profit():
    for o in ev.opened_orders_with_profit_updated:
        print(o)
```

**سطح‌بالا (ناظرهای callback روی MT4Sugar):**
```python
# ثبت یک callback؛ یک شناسه نظارت برمی‌گرداند
def on_tick(t):
    print(t)

watch_id = await sugar.watch_ticks("EURUSD", on_tick)
# ... بعداً ...
await sugar.unwatch(watch_id)
```

**با مهلت زمانی (Python 3.11+):**
```python
import asyncio

async with asyncio.timeout(60):  # حداکثر ۶۰ ثانیه
    async for tick_data in account.on_symbol_tick(["EURUSD"]):
        process(tick_data.symbol_tick)
```

**مستندات:** [مدیریت جریان gRPC](GRPC_STREAM_MANAGEMENT.md)

---

## 🏛️ اصطلاحات معاملاتی

### اصطلاحات پایه معاملاتی

مفاهیم اصلی معاملاتی که هر معامله‌گر پیش از کار با MT4 باید بفهمد.

| اصطلاح | توضیح | مثال / جزئیات |
|------|-------------|-------------------|
| **Bid** | قیمتی که کارگزار با آن از شما **می‌خرد** (شما با Bid **می‌فروشید**) | EURUSD Bid: 1.10000 |
| **Ask** | قیمتی که کارگزار با آن به شما **می‌فروشد** (شما با Ask **می‌خرید**) | EURUSD Ask: 1.10002 |
| **Spread** | اختلاف Ask و Bid (کارمزد کارگزار) | Ask 1.10002 − Bid 1.10000 = اسپرد ۲ پیپ |
| **Long / Buy** | باز کردن سفارش BUY (سود وقتی قیمت بالا برود) | خرید EURUSD در 1.10000، بستن در 1.10050 = +۵۰ پیپ |
| **Short / Sell** | باز کردن سفارش SELL (سود وقتی قیمت پایین بیاید) | فروش EURUSD در 1.10000، بستن در 1.09950 = +۵۰ پیپ |
| **Order** | یک معامله روی حساب — بازار یا معلق (MT4 یک فهرست سفارش واحد دارد) | BUY 0.1 lot EURUSD at 1.10000 |
| **Market Order** | سفارشی که بلافاصله با قیمت فعلی اجرا می‌شود | خرید EURUSD با قیمت Ask فعلی |
| **Pending Order** | سفارشی که وقتی قیمت به یک سطح برسد به‌طور خودکار فعال می‌شود | BUY LIMIT at 1.09950 |
| **Lot / Volume** | اندازه موقعیت (۱ لات = ۱۰۰٬۰۰۰ واحد ارز پایه) | 0.01 lot = 1,000 units (micro lot) |
| **Stop Loss (SL)** | سطح قیمت برای خروج خودکار محدودکننده زیان | SL در 1.09950 زیان را به ۵۰ پیپ محدود می‌کند |
| **Take Profit (TP)** | سطح قیمت برای خروج خودکار برداشت سود | TP در 1.10050 سود ۵۰ پیپ را قفل می‌کند |
| **Pip** | واحد استاندارد حرکت قیمت (0.0001 برای بیشتر فارکس) | EURUSD: 1.10000 → 1.10010 = ۱ پیپ |
| **Point** | کوچک‌ترین حرکت قیمت (۱ تیک) | برای کارگزار ۵رقمی: ۱ پیپ = ۱۰ پوینت |
| **Leverage** | سرمایه قرض‌گرفته از کارگزار (مثلاً 1:100) | با 1:100، با ۱٬۰۰۰ دلار وجه تضمین، ۱۰۰٬۰۰۰ دلار را کنترل کنید |
| **Margin** | وجوه قفل‌شده به‌عنوان وثیقه سفارش‌های باز | ۱ لات EURUSD با 1:100 ≈ ۱٬۰۰۰ دلار وجه تضمین |
| **Free Margin** | وجوه در دسترس برای باز کردن سفارش‌های جدید | ارزش خالص − وجه تضمین |
| **Balance** | وجوه حساب بدون در نظر گرفتن سفارش‌های باز | واریز اولیه + سود/زیان معاملات بسته‌شده |
| **Equity** | ارزش جاری حساب (موجودی ± سود/زیان شناور) | موجودی ۱۰٬۰۰۰ دلار + شناور ۵۰۰ دلار = ارزش خالص ۱۰٬۵۰۰ دلار |
| **Floating P/L** | سود/زیان تحقق‌نیافته سفارش‌های باز | سفارش فعلاً +۵۰ دلار (هنوز بسته نشده) |
| **Margin Level** | نسبت ارزش خالص به وجه تضمین (٪) | ارزش خالص ۱۰٬۵۰۰ دلار / وجه تضمین ۱٬۰۰۰ دلار = ۱۰۵۰٪ |
| **Margin Call** | هشدار وقتی سطح وجه تضمین از آستانه پایین‌تر برود | کارگزار در سطح وجه تضمین ۱۰۰٪ هشدار می‌دهد |
| **Stop Out** | بستن اجباری وقتی سطح وجه تضمین به‌طور بحرانی پایین باشد | کارگزار سفارش‌ها را حدود سطح وجه تضمین ۵۰٪ می‌بندد |
| **Drawdown** | افت از اوج موجودی/ارزش خالص | اوج ۱۱٬۰۰۰ دلار → ۱۰٬۰۰۰ دلار = افت ۱٬۰۰۰ دلار |
| **Slippage** | اختلاف قیمت مورد انتظار و قیمت اجراشده | درخواست 1.10000، پر شدن 1.10003 = لغزش ۳ پوینت |

**حیاتی برای استفاده از API:**

```python
# قیمت‌ها
q   = await sugar.last_quote("EURUSD")   # {"bid": ..., "ask": ..., "time": ...}
mid = await sugar.mid_price("EURUSD")

# وضعیت حساب
summary = await service.account_summary()
balance = summary.account_balance
equity  = summary.account_equity

# سفارش‌های باز
buy_ticket  = await sugar.buy_market("EURUSD", lots=0.01)
sell_ticket = await sugar.sell_market("EURUSD", lots=0.01)

# بستن سفارش
await sugar.close(buy_ticket)

# تغییر SL/TP (قیمت‌های مطلق)
await sugar.modify_sl_tp_by_price(buy_ticket, sl_price=1.09950, tp_price=1.10050)
```

---

### مبلغ ریسک
مبلغ حساب که اگر حد ضرر فعال شود حاضرید به خطر بیندازید.

**استفاده در:**

```python
# اندازه لات برای ریسک ۲٪ با SL پنجاه‌پیپی
lots = await sugar.calc_lot_by_risk("EURUSD", risk_percent=2.0, stop_pips=50)

# باز کردن با لات مبتنی بر ریسک
ticket = await sugar.buy_market("EURUSD", lots=lots, sl_pips=50, tp_pips=100)
```

---

### معامله شبکه‌ای
استراتژی قرار دادن چند سفارش معلق با فاصله‌های برابر پیرامون قیمت فعلی.

**نحوه کار:**

1. سفارش‌های Buy Limit را زیر قیمت فعلی بگذارید (مثلاً هر ۲۰ پیپ)
2. سفارش‌های Sell Limit را بالای قیمت فعلی بگذارید (مثلاً هر ۲۰ پیپ)
3. با نوسان قیمت، سفارش‌ها فعال می‌شوند و در TP بسته می‌شوند
4. در بازارهای رنج بهترین عملکرد را دارد

**پیاده‌سازی:**
```python
grid_step_pips = 20
levels = 5

q   = await sugar.last_quote("EURUSD")
ask, bid = q["ask"], q["bid"]

for i in range(1, levels + 1):
    offset = await sugar.pips_to_price("EURUSD", i * grid_step_pips)

    # Buy Limit زیر Ask
    await sugar.buy_limit("EURUSD", price=ask - offset, lots=0.01, sl_pips=15, tp_pips=30)

    # Sell Limit بالای Bid
    await sugar.sell_limit("EURUSD", price=bid + offset, lots=0.01, sl_pips=15, tp_pips=30)
```

> پروژه یک ارکستراتور آماده `grid_dca` دارد — مستندات Strategies را ببینید.

**هشدار:** نوسان بالا می‌تواند سفارش‌های زیادی را فعال کند و مواجهه را افزایش دهد.

---

### اسکالپ
استراتژی سریع با سودهای کوچک (۵–۲۵ پیپ) و حد ضررهای تنگ (۱۰–۲۰ پیپ).

**پیاده‌سازی:**
```python
# اسکالپ با SL ده پیپی و TP پانزده پیپی
ticket = await sugar.buy_market("EURUSD", lots=0.01, sl_pips=10, tp_pips=15)
```

---

### معامله خبری (استرادل OCO)
گذاشتن سفارش‌های توقف در هر دو سوی قیمت پیش از یک رویداد خبری مهم.

**پیاده‌سازی:**
```python
q = await sugar.last_quote("EURUSD")
offset = await sugar.pips_to_price("EURUSD", 30)   # ۳۰ پیپ

buy_ticket  = await sugar.buy_stop("EURUSD", price=q["ask"] + offset, lots=0.01)
sell_ticket = await sugar.sell_stop("EURUSD", price=q["bid"] - offset, lots=0.01)

# ... پس از فعال شدن یک سمت، سفارش معلق باقی‌مانده را حذف کنید ...
await sugar.cancel_pendings(symbol="EURUSD")
```

> پروژه یک ارکستراتور آماده `oco_straddle` دارد — مستندات Strategies را ببینید.

**هشدار:** لغزش قیمت هنگام خبر می‌تواند هر دو سفارش را فعال کند.

---

### محدودیت‌های حجم
محدودیت‌های کارگزار روی اندازه سفارش (حداقل / حداکثر / گام).

**در PyMT4:** `normalize_lot` هر مقداری را به بازه و گام مجاز کارگزار می‌چسباند:

```python
lots = await sugar.normalize_lot("EURUSD", 0.0234)   # -> 0.02 (گام 0.01)
```

حداقل/حداکثر/گام خام از `symbol_params_many` در سطح MT4Account می‌آیند اگر
به آن‌ها به‌صورت صریح نیاز داشته باشید.

---

## 🔑 اصطلاحات پیکربندی

### فایل تنظیمات
نمونه‌ها تنظیمات اتصال را از `examples/0_common/settings.json` می‌خوانند:

```json
{
  "user": 12345678,
  "password": "YOUR_MT4_PASSWORD",
  "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo",
  "test_symbol": "EURUSD",
  "test_volume": 0.01,
  "api_key": "TRIAL"
}
```

`examples/0_common/demo_helpers.py` این فایل را بارگذاری می‌کند و دو متغیر محیطی را هم رعایت می‌کند
که در صورت تنظیم، فایل را بازنویسی می‌کنند:

```bash
MRPC_API_KEY=mrpc_live_...        # api_key را بازنویسی می‌کند
MRPC_GRPC_SERVER=mt4.mrpc.pro:443 # grpc_server را بازنویسی می‌کند
```

**بارگذاری در Python:**
```python
from demo_helpers import load_settings, create_and_connect_mt4

config  = load_settings()
account = await create_and_connect_mt4(config)
```

> **هرگز اعتبارنامه‌های واقعی را commit نکنید.** فایل `settings.json` ثبت‌شده با
> جای‌نگهدارها عرضه می‌شود؛ `.terminal_id` از git نادیده گرفته می‌شود.

---

## اصطلاحات میان‌اجزا

### عملیات دسته‌ای
اجرای یک اقدام روی چند سفارش به‌طور هم‌زمان.

**متدها (MT4Sugar):**
```python
# بستن همه سفارش‌های باز (با فیلتر اختیاری)
await sugar.close_all()                    # همه‌چیز
await sugar.close_all(symbol="EURUSD")     # بر اساس نماد
await sugar.close_all(only_profit=True)    # فقط سودده‌ها

# لغو سفارش‌های معلق
await sugar.cancel_pendings(symbol="EURUSD")
```

**کاربرد:** خروج‌های اضطراری، پاک‌سازی پایان نشست، بازنشانی استراتژی.

---

### 📝 پرس‌وجوهای تاریخچه
بازیابی سفارش‌های گذشته برای تحلیل.

**سطح‌پایین (MT4Account):**
```python
from datetime import datetime, timedelta, timezone
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

to_time = datetime.now(timezone.utc)
from_time = to_time - timedelta(days=30)

history = await account.orders_history(
    sort_mode=account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC,
    from_time=from_time,
    to_time=to_time,
    page_number=0,
    items_per_page=100,
)
```

**سطح‌بالا (MT4Sugar):**
```python
closed = await sugar.find_orders(state="closed", symbol="EURUSD")
```

**کاربرد:** تحلیل عملکرد، گزارش معاملات، اعتبارسنجی استراتژی.

---

### پروژه آموزشی

نمونه‌ها و کمک‌کننده‌های PyMT4 مواد آموزشی و نمایش API هستند، نه سامانه‌های معاملاتی تولیدی.

**پیامدها:**

- کد و الگوها را مطالعه کنید ✅
- برای نیازهای خود تغییر دهید ✅
- روی حساب‌های دمو آزمایش کنید ✅
- به‌عنوان قالب استراتژی‌های خود استفاده کنید ✅
- به‌صورت خام با پول واقعی استفاده نکنید ❌
- انتظار مدیریت ریسک در سطح تولید نداشته باشید ❌

**به یاد داشته باشید:** این‌ها نمونه‌های آموزشی هستند، نه سامانه‌های تولیدی آزموده در میدان.

---

## الگوهای ویژه Python

### مدیریت استثنا
سازوکار مدیریت خطای Python برای خطاهای API.

**استثناهای اتصال / API:**
```python
from MetaRpcMT4.mt4_account import ConnectExceptionMT4, ApiExceptionMT4

try:
    await account.connect_by_server_name(
        server_name="EGlobal-Demo",
        base_chart_symbol="EURUSD",
    )
except ConnectExceptionMT4 as e:
    print(f"اتصال ناموفق بود: {e}")
except ApiExceptionMT4 as e:
    print(f"خطای API: {e}")
```

**خطاهای عملیات معاملاتی (لایه Sugar):**
```python
from app.Helper.errors import MT4Error, OrderRejected

try:
    ticket = await sugar.buy_market("EURUSD", lots=0.01)
    print(f"سفارش باز شد: تیکت {ticket}")
except OrderRejected as e:
    print(f"سفارش رد شد: {e}")
except MT4Error as e:
    print(f"خطای SDK: {e}")
```

---

### راهنمای نوع
نوع‌دهی ایستای اختیاری Python برای پشتیبانی بهتر IDE.

**همه کد PyMT4 از راهنمای نوع استفاده می‌کند:**
```python
from typing import Optional

async def buy_market(
    self,
    symbol: str | None = None,
    *,
    lots: float | None = None,
    sl_pips: float | None = None,
    tp_pips: float | None = None,
) -> int:
    """یک سفارش بازار BUY باز می‌کند. شماره تیکت را برمی‌گرداند."""
    ...
```

**مزایا:**

- تکمیل خودکار IDE
- بررسی ایستای نوع (mypy)
- گرفتن خطاها پیش از زمان اجرا

---

### 🧱 Enumها
ثابت‌های نام‌دار برای مقادیر protobuf.

**enumهای PyMT4 روی ماژول‌های تولیدشده `mt4_term_api_*_pb2` قرار دارند:**
```python
from MetaRpcMT4 import mt4_term_api_trading_helper_pb2 as trading_helper_pb2
from MetaRpcMT4 import mt4_term_api_account_helper_pb2 as account_helper_pb2

# عملیات سفارش (مورد استفاده order_send)
op = trading_helper_pb2.OrderSendOperationType.OC_OP_BUY

# حالت مرتب‌سازی تاریخچه
sort = account_helper_pb2.EnumOrderHistorySortType.HISTORY_SORT_BY_CLOSE_TIME_DESC
```

> در سطح Sugar به‌ندرت مستقیماً با enumها سروکار دارید — `"buy"` / `"sell"`،
> فاصله‌های پیپ و قیمت‌ها را می‌فرستید و SDK آن‌ها را به مقادیر درست enum نگاشت می‌کند.

**مستندات:** [مرجع استفاده از Enumها](ENUMS_USAGE_REFERENCE.md)

---

## همچنین ببینید

- **[مرجع API مربوط به MT4Account](../MT4Account/MT4Account.Master.Overview.md)** - مرجع API سطح‌پایین
- **[نمای کلی MT4Service](../MT4Service/MT4Service.Overview.md)** - API نمای نوع‌دار
- **[مرجع MT4Sugar](../MT4Sugar/MT4Sugar.Master.Overview.md)** - API سطح‌بالای Sugar
- **[مدیریت جریان gRPC](GRPC_STREAM_MANAGEMENT.md)** - راهنمای اشتراک‌های جریان‌سازی
- **[مرجع کدهای بازگشتی](RETURN_CODES_REFERENCE.md)** - مرجع کدهای بازگشتی
- **[راهنمای سندباکس کد کاربر](USERCODE_SANDBOX_GUIDE.md)** - نحوه نوشتن کد سفارشی
- **[اولین پروژه شما](Your_First_Project.md)** - راهنمای راه‌اندازی و شروع سریع
- **[مرجع استفاده از Enumها](ENUMS_USAGE_REFERENCE.md)** - همه enumهای موجود
- **[راهنمای بازرس Protobuf](PROTOBUF_INSPECTOR_GUIDE.md)** - کاوش نوع‌های protobuf

---

«با احتیاط معامله کنید، تمیز کد بنویسید، و باشد که توابع async شما همیشه با وقار await شوند.»
