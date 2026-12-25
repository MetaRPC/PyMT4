# جریان تیک نماد

> جریان async زنده از به‌روزرسانی‌های تیک (bid/ask) برای یک یا چند نماد.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.on_symbol_tick(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **محموله:** `OnSymbolTickData`

## 💬 فقط نکات ضروری

* **چیست.** یک مولد async که هر بار قیمت نماد مشترک تغییر کند یک تیک می‌دهد.
* **چرا به آن نیاز دارید.** برای واکنش بلادرنگ به قیمت، به‌جای پرس‌وجوی دوره‌ای [quote](../3. Symbols_Quotes/quote.md).
* **چه زمانی استفاده کنید.** استراتژی‌های زنده، داشبوردها، پایشگرهای اسپرد/قیمت. همیشه آن را با یک `cancellation_event` هدایت کنید.

---

## 🎯 هدف

* bid/ask زنده برای هر نماد
* اشتراک چند نماد در یک جریان
* توقف تمیز با رویداد لغو

---

## امضای متد

```python
async def on_symbol_tick(
    self,
    symbols: list[str],
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**پیام محموله:**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  Timestamp time_utc = 2;
  double bid = 3;
  double ask = 4;
  double last = 5;
  uint64 volume = 6;
  int64 time_msc = 7;
  int64 time_msc_utc = 8;
  string symbol = 9;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `symbols` | `list[str]` | نمادهایی که باید مشترک شوید. |
| `cancellation_event` | asyncio.Event، اختیاری | برای توقف جریان آن را set کنید. |

---

## ⬆️ خروجی — مولد async از `OnSymbolTickData`

هر مورد `symbol_tick` (`OnSymbolMqlTickInfo`) دارد:

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `symbol` | `str` | نماد |
| `bid` / `ask` | `float` | bid / ask فعلی |
| `last` | `float` | آخرین قیمت (اگر ارائه شود) |
| `volume` | `int` | حجم تیک |
| `time` / `time_utc` | `datetime` | زمان تیک (سرور / UTC) |

---

## 🧩 نکات و توصیه‌ها

* **با `async for` مصرف کنید.** هر تکرار یک تیک برای یکی از نمادهای مشترک است — برای تشخیص آن‌ها `tick.symbol` را بررسی کنید.
* **همیشه یک `cancellation_event` بفرستید** و برای توقف تمیز `.set()` کنید، وگرنه جریان (و حلقه اتصال مجدد آن) ادامه می‌یابد — نگاه کنید به [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).
* **اتصال مجدد خودکار.** قطع‌های گذرای gRPC در پس‌زمینه دوباره تلاش می‌شوند؛ `async for` شما پس از اتصال مجدد همچنان داده می‌دهد.
* **روی بازار بسته تیک نیست.** در آخر هفته/تعطیلات جریان باز می‌ماند اما چیزی نمی‌دهد — از مهلت زمانی استفاده کنید تا برای همیشه مسدود نشوید.
* **برای یک قیمت یک‌باره** از [quote](../3. Symbols_Quotes/quote.md) استفاده کنید؛ برای چند نماد هم‌زمان از [quote_many](../3. Symbols_Quotes/quote_many.md).

---

## 🔗 نمونه‌های استفاده

### 1) جریان N تیک سپس توقف

```python
import asyncio

async def first_ticks(account, symbol="EURUSD", n=5):
    cancel = asyncio.Event()
    count = 0
    async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
        t = td.symbol_tick
        print(f"{t.symbol}: bid={t.bid:.5f} ask={t.ask:.5f}")
        count += 1
        if count >= n:
            cancel.set()
            break
```

### 2) نگه داشتن آخرین قیمت هر نماد

یک دیکشنری تصویر لحظه‌ای زنده نگه دارید که از جای دیگر قابل خواندن باشد.

```python
import asyncio

async def live_prices(account, symbols, stop: asyncio.Event):
    latest = {}
    cancel = asyncio.Event()
    async def pump():
        async for td in account.on_symbol_tick(symbols, cancellation_event=cancel):
            t = td.symbol_tick
            latest[t.symbol] = (t.bid, t.ask)
    task = asyncio.create_task(pump())
    await stop.wait()          # تا وقتی فراخواننده سیگنال توقف بدهد اجرا شود
    cancel.set()
    await asyncio.sleep(0.3)
    task.cancel()
    return latest
```

### 3) هشدار روی سطح قیمت

به‌محض رسیدن به هدف، جریان را متوقف کنید.

```python
import asyncio

async def wait_for_price(account, symbol, target, above=True, timeout=60):
    cancel = asyncio.Event()
    async def watch():
        async for td in account.on_symbol_tick([symbol], cancellation_event=cancel):
            bid = td.symbol_tick.bid
            if (above and bid >= target) or (not above and bid <= target):
                print(f"{symbol} به {target} رسید (bid={bid:.5f})")
                cancel.set()
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

---

## ⚠️ دام‌ها

* **بدون لغو = نشت منابع.** بدون یک `cancellation_event` که set کنید، جریان و حلقه اتصال مجدد آن برای همیشه اجرا می‌شوند.
* **مسدود شدن روی بازار آرام.** نشست‌های بسته تیک نمی‌دهند — مصرف را در `asyncio.wait_for`/`asyncio.timeout` بپیچید.
* **کار هر تیک باید سریع باشد.** پردازش سنگین داخل حلقه جریان را عقب می‌اندازد — آن را به صف/task بسپارید.
* **نمادها را متمایز کنید.** با چند نماد، همیشه روی `tick.symbol` شاخه بزنید.

---

## 🧪 پیشنهادهای آزمایش

* **بازار باز.** اشتراک در یک نماد نقدشونده ظرف حدود یک ثانیه تیک می‌دهد؛ `ask >= bid`.
* **توقف تمیز.** پس از `cancellation_event.set()` حلقه `async for` به‌موقع خارج می‌شود و task نشت نمی‌کند.
* **مسیر مهلت.** روی بازار بسته، `wait_for(..., timeout=5)` برمی‌گردد یا استثنا برمی‌انگیزد و معلق نمی‌ماند.

---

## 📚 همچنین ببینید

* [قیمت لحظه‌ای](../3. Symbols_Quotes/quote.md)
* [جریان رویدادهای معامله](on_trade.md)
* [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **بازگشت به:** [روش‌های جریانی — نمای کلی](Streaming_Methods.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
