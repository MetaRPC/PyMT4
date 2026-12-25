# جریان وضعیت اتصال

> جریان async زنده از تغییرات وضعیت اتصال ترمینال.

**اطلاعات API:**

* **API سطح پایین:** `MT4Account.on_connect_state(...)` (تعریف‌شده در `package/MetaRpcMT4/mt4_account.py`)
* **سرویس gRPC:** `mt4_term_api.Connection`
* **RPC:** `OnConnectState(OnConnectStateRequest) -> stream of OnConnectStateReply`
* **محموله:** `ConnectStateData`

## 💬 فقط نکات ضروری

* **چیست.** یک مولد async که وضعیت اتصال ترمینال را می‌دهد — پرچم‌های متصل/زنده، سرور و حساب، همراه با مهر زمانی.
* **چرا به آن نیاز دارید.** برای واکنش به تغییرات اتصال (قطع و بازیابی) جهت پایش وضعیت اتصال و بازیابی خودکار.
* **چه زمانی استفاده کنید.** نظارت بر رباتی که مدت طولانی اجرا می‌شود. آن را با یک `cancellation_event` هدایت کنید.

---

## 🎯 هدف

* پرچم‌های متصل / زنده برای نشست ترمینال
* زمینه سرور و حساب
* مهرهای زمانی رویداد و هر پیام خطا

---

## امضای متد

```python
async def on_connect_state(
    self,
    terminal_ids: Optional[list[str]] = None,
    cancellation_event: Optional[asyncio.Event] = None,
)
```

**پیام درخواست:**

```protobuf
message OnConnectStateRequest {
  repeated string terminal_ids = 1;   // برای نشست جاری حذف کنید
}
```

**پیام محموله:**

```protobuf
message ConnectStateData {
  string id = 1;
  string state = 2;            // مثلاً "Connected"
  bool is_connected = 3;
  bool is_alive = 4;
  bool api_is_alive = 5;
  string server = 6;
  uint64 account = 7;
  string error_message = 8;
  Timestamp timestamp = 9;
}
```

---

## 🔽 ورودی

| پارامتر | نوع | توضیح |
|-----------|------|-------------|
| `terminal_ids` | list[str]، اختیاری | محدود به شناسه‌های ترمینال مشخص؛ برای نشست جاری حذف کنید. |
| `cancellation_event` | asyncio.Event، اختیاری | برای توقف جریان آن را set کنید. |

---

## ⬆️ خروجی — مولد async از `ConnectStateData`

| فیلد | نوع Python | توضیح |
|-------|-------------|-------------|
| `state` | `str` | برچسب وضعیت (مثلاً `"Connected"`) |
| `is_connected` | `bool` | نشست به سرور متصل است |
| `is_alive` | `bool` | ترمینال زنده است |
| `api_is_alive` | `bool` | لایه API زنده است |
| `server` | `str` | نام سرور |
| `account` | `int` | شماره ورود حساب |
| `error_message` | `str` | متن خطا، در صورت وجود |
| `timestamp` | `datetime` | زمان رویداد |
| `id` | `str` | شناسه ترمینال/نشست |

---

## 🧩 نکات و توصیه‌ها

* **`state` یک رشته است**، نه enum — با برچسب‌هایی مانند `"Connected"` مقایسه کنید، یا به مقادیر بولی `is_connected` / `is_alive` تکیه کنید.
* **سه پرچم زنده‌بودن.** `is_connected` (به کارگزار)، `is_alive` (ترمینال)، `api_is_alive` (درگاه) — یک نشست عادی هر سه را true دارد.
* **وقتی پرچمی false می‌شود `error_message` را بررسی کنید** — دلیل را حمل می‌کند.
* **صرف‌نظر از ساعات بازار کار می‌کند** — وضعیت نشست را گزارش می‌دهد، نه قیمت‌ها را.
* **همیشه یک `cancellation_event` بفرستید** و برای توقف `.set()` کنید — نگاه کنید به [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md).

---

## 🔗 نمونه‌های استفاده

### 1) پایش وضعیت اتصال

```python
import asyncio

async def watch_state(account, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            print(f"{ev.state} متصل={ev.is_connected} زنده={ev.is_alive} "
                  f"سرور={ev.server}")
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

### 2) انتظار تا اتصال

تا وقتی نشست وضعیت عادی گزارش دهد صبر کنید (با مهلت زمانی).

```python
import asyncio

async def wait_connected(account, timeout=30) -> bool:
    cancel = asyncio.Event()
    async def watch():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if ev.is_connected and ev.is_alive:
                return True
    try:
        return await asyncio.wait_for(watch(), timeout=timeout)
    except asyncio.TimeoutError:
        cancel.set()
        return False
```

### 3) هشدار هنگام قطع اتصال

به‌محض قطع اتصال، یک callback را اجرا کنید.

```python
import asyncio

async def on_disconnect(account, callback, stop: asyncio.Event):
    cancel = asyncio.Event()
    async def pump():
        async for ev in account.on_connect_state(cancellation_event=cancel):
            if not ev.is_connected or not ev.is_alive:
                callback(ev.state, ev.error_message)
    task = asyncio.create_task(pump())
    await stop.wait(); cancel.set(); await asyncio.sleep(0.3); task.cancel()
```

---

## ⚠️ دام‌ها

* **`state` متن آزاد است.** در صورت امکان پرچم‌های بولی را بر تطبیق رشته ترجیح دهید.
* **بدون لغو = نشت منابع.** با یک `cancellation_event` که `.set()` می‌کنید متوقف کنید.
* **رویدادها پراکنده‌اند.** وضعیت هنگام تغییر/ضربان گزارش می‌شود — جریان پیوسته انتظار نداشته باشید؛ هنگام انتظار از مهلت زمانی استفاده کنید.

---

## 🧪 پیشنهادهای آزمایش

* **نشست عادی.** کمی پس از اتصال، رویدادی با `state == "Connected"` و هر سه پرچم زنده‌بودن true دریافت می‌شود.
* **`wait_connected`.** روی نشست دموی زنده در مهلت زمانی True برمی‌گرداند.
* **توقف تمیز.** `cancellation_event.set()` حلقه را بدون نشت task پایان می‌دهد.

---

## 📚 همچنین ببینید

* [جریان رویدادهای معامله](on_trade.md)
* [جریان سود سفارش‌های باز](on_opened_orders_profit.md)
* [مدیریت جریان gRPC](../../All_Guides/GRPC_STREAM_MANAGEMENT.md)

* **بازگشت به:** [روش‌های جریانی — نمای کلی](Streaming_Methods.Overview.md) · [MT4Account — نمای کلی اصلی](../MT4Account.Master.Overview.md)
