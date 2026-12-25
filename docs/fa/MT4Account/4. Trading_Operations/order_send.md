# ارسال سفارش

> ارسال سفارش بازار یا معلق — نقطه ورود سطح پایین برای باز کردن معاملات.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.order_send(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.TradingHelper`
* **RPC:** `OrderSend(OrderSendRequest) -> OrderSendReply`
* **Payload:** `OrderSendData`

## 💬 فقط نکات ضروری

* **چیست.** یک سفارش بازار باز می‌کند یا یک سفارش معلق می‌گذارد، با SL/TP، توضیح و magic اختیاری.
* **چرا لازم است.** کنترل کامل روی هر فیلد سفارش در پایین‌ترین سطح.
* **زمان استفاده.** وقتی به کنترل خام نیاز دارید. برای SL/TP بر حسب پیپ، نرمال‌سازی و اندازه‌گذاری بر اساس ریسک، MT4Sugar (`buy_market`، `buy_limit`، …) را ترجیح دهید که این متد را می‌پوشاند.

---

## 🎯 هدف

* باز کردن سفارش‌های بازار (BUY / SELL)
* گذاشتن سفارش‌های معلق (LIMIT / STOP)
* پیوست کردن SL / TP، توضیح و عدد magic
* تنظیم لغزش قیمت و زمان انقضای سفارش معلق

---

## امضای متد

```python
async def order_send(
    self,
    symbol: str,
    operation_type: OrderSendOperationType,
    volume: float,
    price: Optional[float] = None,
    slippage: Optional[int] = None,
    stoploss: Optional[float] = None,
    takeprofit: Optional[float] = None,
    comment: Optional[str] = None,
    magic_number: Optional[int] = None,
    expiration: Optional[datetime] = None,
    deadline: Optional[datetime] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OrderSendRequest {
  string symbol = 1;
  OrderSendOperationType operation_type = 2;
  double volume = 3;
  double price = 4;
  int32 slippage = 5;
  double stoploss = 6;
  double takeprofit = 7;
  string comment = 8;
  int32 magic_number = 9;
  Timestamp expiration = 10;      // (به‌علاوه expiration_utc)
}
```

**پیام Payload:**

```protobuf
message OrderSendData {
  int32 ticket = 1;
  double volume = 2;
  double price = 3;
  Timestamp open_time = 4;
  Timestamp open_time_utc = 5;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbol` | `str` | نام نماد. |
| `operation_type` | `OrderSendOperationType` | خرید/فروش، بازار یا معلق (enum را ببینید). |
| `volume` | `float` | لات. |
| `price` | float، اختیاری | قیمت ورود — **برای سفارش‌های معلق الزامی است**؛ برای سفارش‌های بازار می‌توان آن را حذف کرد. |
| `slippage` | int، اختیاری | حداکثر لغزش قیمت بر حسب پوینت (سفارش‌های بازار). |
| `stoploss` | float، اختیاری | قیمت حد ضرر (۰ / حذف برای نداشتن). |
| `takeprofit` | float، اختیاری | قیمت حد سود (۰ / حذف برای نداشتن). |
| `comment` | str، اختیاری | توضیح سفارش. |
| `magic_number` | int، اختیاری | شناسه اکسپرت/magic برای برچسب‌گذاری سفارش. |
| `expiration` | datetime، اختیاری | زمان انقضا برای سفارش‌های معلق. |
| `deadline` | datetime، اختیاری | مهلت مطلق UTC برای فراخوانی gRPC. |
| `cancellation_event` | asyncio.Event، اختیاری | برای لغو درخواست تنظیم شود. |

---

## ⬆️ خروجی — `OrderSendData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `ticket` | `int` | تیکت سفارش جدید |
| `volume` | `float` | حجم پرشده/گذاشته‌شده |
| `price` | `float` | قیمت پر شدن (بازار) یا قیمت معلق |
| `open_time` / `open_time_utc` | `datetime` | زمان باز شدن/گذاشتن (سرور / UTC) |

> در صورت شکست، فراخوانی استثنای `ApiExceptionMT4` ایجاد می‌کند — `e.error.mql_error_int_code` / `e.error.mql_error_description` را بررسی کنید (به [مرجع کدهای بازگشتی](../../All_Guides/RETURN_CODES_REFERENCE.md) مراجعه کنید).

---

## 🧱 enumهای مرتبط (از proto)

### `OrderSendOperationType` — ورودی `operation_type`

| ثابت | مقدار | معنا |
|----------|-------|---------|
| `OC_OP_BUY` | 0 | خرید بازار |
| `OC_OP_SELL` | 1 | فروش بازار |
| `OC_OP_BUYLIMIT` | 2 | خرید لیمیت (معلق، زیر قیمت) |
| `OC_OP_SELLLIMIT` | 3 | فروش لیمیت (معلق، بالای قیمت) |
| `OC_OP_BUYSTOP` | 4 | خرید استاپ (معلق، بالای قیمت) |
| `OC_OP_SELLSTOP` | 5 | فروش استاپ (معلق، زیر قیمت) |

> دسترسی از طریق `trading_helper_pb2.OrderSendOperationType.OC_OP_BUY`.

---

## 🧩 نکات و راهنما

* **بازار در برابر معلق.** `OC_OP_BUY`/`OC_OP_SELL` بلافاصله پر می‌شوند (قیمت اختیاری است)؛ گونه‌های `*LIMIT`/`*STOP` معلق هستند و **به** `price` **نیاز دارند**.
* **قیمت‌های مطلق SL/TP.** `stoploss`/`takeprofit` قیمت هستند، نه فاصله پیپ. `TradeStopsLevel` نماد را رعایت کنید ([symbol_params_many](../3. Symbols_Quotes/symbol_params_many.md)) وگرنه `ERR_INVALID_STOPS` (130) می‌گیرید.
* **ابتدا نرمال کنید.** `volume` را به `VolumeStep` و قیمت‌ها را به `Digits` گرد کنید؛ MT4Sugar این کار را خودکار انجام می‌دهد.
* **با `magic_number` برچسب بزنید.** این همان راهی است که بعداً سفارش‌های «خودتان» را در [opened_orders](../2. Orders_History/opened_orders.md) تشخیص می‌دهید.
* **در موفقیت یک تیکت برمی‌گرداند** — فیلد عددی `returned_code` وجود ندارد (آن مربوط به MT5 است)؛ خطاها استثنا هستند.

---

## 🔗 نمونه‌های استفاده

> ⚠️ این نمونه‌ها **سفارش‌های واقعی روی حساب متصل (دمو)** می‌گذارند. از ۰٫۰۱ لات استفاده کنید و پاکسازی کنید.

### 1) باز کردن BUY بازار

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy(account, symbol="EURUSD", lots=0.01):
    res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
    print(f"باز شد #{res.ticket} {res.volume} لات @ {res.price:.5f}")
    return res.ticket
```

### 2) SELL بازار با SL/TP، توضیح و magic

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def sell_with_stops(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    sl = round(q.bid + 0.0020, 5)   # ۲۰ پیپ بالاتر برای فروش
    tp = round(q.bid - 0.0030, 5)   # ۳۰ پیپ پایین‌تر
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_SELL, lots,
        stoploss=sl, takeprofit=tp, comment="فروش دمو", magic_number=777,
    )
    print(f"باز شد #{res.ticket} SL={sl} TP={tp}")
    return res.ticket
```

### 3) گذاشتن BUY LIMIT زیر بازار

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th

async def buy_limit(account, symbol="EURUSD", lots=0.01):
    q = await account.quote(symbol)
    price = round(q.ask - 0.0030, 5)   # ۳۰ پیپ زیر ask فعلی
    res = await account.order_send(
        symbol, th.OrderSendOperationType.OC_OP_BUYLIMIT, lots, price=price,
    )
    print(f"گذاشته شد BUY LIMIT #{res.ticket} @ {price}")
    return res.ticket
```

### 4) ارسال مقاوم با مدیریت خطا

```python
import MetaRpcMT4.mt4_term_api_trading_helper_pb2 as th
from MetaRpcMT4.mt4_account import ApiExceptionMT4
from MetaRpcMT4 import mrpc_mt4_error_pb2 as err

async def safe_buy(account, symbol="EURUSD", lots=0.01):
    try:
        res = await account.order_send(symbol, th.OrderSendOperationType.OC_OP_BUY, lots)
        return res.ticket
    except ApiExceptionMT4 as e:
        code = e.error.mql_error_int_code
        if code == err.MqlErrorCode.ERR_NOT_ENOUGH_MONEY:      # 134
            print("موجودی کافی نیست")
        elif code == err.MqlErrorCode.ERR_INVALID_STOPS:        # 130
            print("SL/TP خیلی نزدیک به قیمت است")
        else:
            print(f"رد شد: {e.error.mql_error_description} ({code})")
        return None
```

---

## ⚠️ دام‌ها

* **سفارش‌های معلق به `price` نیاز دارند.** حذف آن برای سفارش `*LIMIT`/`*STOP` شکست می‌خورد.
* **SL/TP قیمت هستند.** و باید `TradeStopsLevel` را رعایت کنند — حدهای خیلی نزدیک استثنای `ERR_INVALID_STOPS` (130) ایجاد می‌کنند.
* **حجم/قیمت نرمال‌نشده.** مقادیری که با گام/ارقام کارگزار جور نباشند رد می‌شوند (`ERR_INVALID_TRADE_VOLUME` 131 / `ERR_INVALID_PRICE` 129).
* **رد شدن‌ها استثنا هستند**، نه کد بازگشتی — همیشه فراخوانی‌های معاملاتی را در `try/except ApiExceptionMT4` بپیچید.
* **دموها را پاکسازی کنید.** آنچه باز می‌کنید را با [order_close_delete](order_close_delete.md) ببندید.

---

## 🧪 پیشنهادهای آزمایش

* **مسیر موفق (دمو).** یک BUY بازار ۰٫۰۱ لات یک `ticket` مثبت برمی‌گرداند؛ تیکت در [opened_orders](../2. Orders_History/opened_orders.md) ظاهر می‌شود.
* **رفت‌وبرگشت.** تیکت را باز کنید سپس با [order_close_delete](order_close_delete.md) ببندید؛ از `opened_orders` خارج می‌شود.
* **مسیر شکست.** حجم بیش از حد بفرستید و وجود `ApiExceptionMT4` با `mql_error_int_code` معقول را تأیید کنید.

---

## 📚 همچنین ببینید

* [ویرایش سفارش](order_modify.md)
* [بستن / حذف سفارش](order_close_delete.md)
* [بستن با سفارش مقابل](order_close_by.md)
* [سفارش‌های باز](../2. Orders_History/opened_orders.md)

* **بازگشت به:** [عملیات معاملاتی — نمای کلی](Trading_Operations.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
